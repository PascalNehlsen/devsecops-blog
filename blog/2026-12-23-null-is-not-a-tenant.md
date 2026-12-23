---
title: "The tenant filter was there. Null switched it off."
slug: null-is-not-a-tenant
date: "2026-12-23"
authors: [pascal]
description: "My SaaS filters every query by company. For an account without a company, the ORM silently dropped that filter from reads and kept it for deletes. I replayed the product before the fix, after it and today, found four routes that never had a filter at all, and then asked nine other libraries what they do when the tenant is missing."
keywords: [multi-tenant saas, tenant isolation, broken access control, typeorm, prisma, gorm, null handling, row level security, nestjs, application security]
tags: [devsecops, agents]
image: /img/og/null-is-not-a-tenant.png
---

# The tenant filter was there. Null switched it off.

[Runnz](/docs/projects/runnz) is a SaaS for companies that build trade-fair stands. It is built so that many companies share one database, and each may see only its own projects, customers and invoices. From August until now, its project page on this site explained how:

> Every service method takes a `tenantId` and every query filters on it. It works, and it is readable, but the guarantee is only as strong as the discipline: one query written without the filter is a cross-tenant read, and nothing structural stops it.

I was worried about the query somebody forgets to filter. When I measured it, that was the smaller half of the problem. In four routes the filter was missing. In 23 others it was in the code, reviewed and readable, and for one kind of account the ORM removed it before the query reached the database.

Both are fixed and live, the first since 28 September, the second since 21 October. This is about how a filter that everybody can see in the code can be missing from the query, why it stayed that way for 291 days, and which other libraries do the same.

<!-- truncate -->

## Three people send the same request

Runnz has one account that belongs to no company: the platform administrator, which is me. A script creates it at startup, its `tenantId` is `null`, and it has a handful of routes of its own to approve users and manage companies.

To see what that account could really do, I ran the product in three versions: right before the fix, right after it (both 28 September), and the current one from 22 December. The real backend, a throwaway PostgreSQL 17, two invented companies, no internet. A script takes every route it can fill with valid IDs and sends the same request three times: as a user of the company that owns the data, as a user of the other company, and as the account without a company. Before and after every call it compares all tables.

The owner's request is the control. If it fails, a refusal for the other two proves nothing.

| | Before the fix | After the fix | 22 December |
|---|---|---|---|
| Routes in the product | 119 | 120 | 628 |
| Reads tried / worked for the owner | 36 / 31 | 37 / 32 | 218 / 148 |
| Writes tried / worked for the owner | 64 / 49 | 64 / 49 | 354 / 133 |
| **Account without a company** reads company data | **18** | 0 | 0 |
| **Account without a company** changes company data | **9** | 0 | 0 |
| **User of another company** reads it | 0 | 0 | 0 |
| **User of another company** changes it | **4** | **4** | 0 |

The administrator's own routes are not counted.

The 18 reads were the lists of users, customers, employees, suppliers, subcontractors, agencies, projects and tasks of all companies at once, the calendar, and the single records behind them. Asking for "my company" returned a company: with no condition left in the query, simply the first one in the table.

One thing belongs next to that number. In normal operation, this half of the problem was open to exactly one account, mine. Registration always assigns a company, a user created by a colleague inherits theirs, and deleting a company deletes its users, so the code leaves no customer account without one. And I can read the database anyway. But that is luck in the data model, not protection. The first support login, or the first import script that leaves the column empty, would have had the same view.

## Where the filter went

The query in the code:

```ts
this.projectRepository.findOne({ where: { id, tenantId } });
```

The query in the database, first with a company, then with `tenantId = null`, shortened:

```sql
SELECT ... FROM projects WHERE id = $1 AND "tenantId" = $2
SELECT ... FROM projects WHERE id = $1
```

For a list, there is no `WHERE` left at all.

TypeORM 0.3 reads a `null` in a find condition as "no opinion on this field" and drops the field. That is [documented](https://v0.typeorm.io/docs/data-source/null-and-undefined-handling), and it is the default. For a search form it is even practical: an empty field does not narrow the search.

Plain SQL would have been safe. `"tenantId" = NULL` is never true, so the same query with a null tenant finds nothing. SQL fails closed here. The ORM replaced a condition that matches nothing with no condition.

## The same null, two meanings

In the same library, `update` and `delete` do not drop the null. They compare it and match nothing. The method that deleted a project used both, and the comments are mine:

```ts
async delete(id: string, tenantId: string): Promise<void> {
  await this.findOne(id, tenantId);                           // null dropped: finds the foreign project
  await this.projectTaskRepository.delete({ projectId: id }); // deletes its tasks
  await this.projectRepository.delete({ id, tenantId });      // null compared: deletes nothing
}
```

With a null tenant the answer was 200, the project was still there, and its tasks were gone.

Customers had it the other way round. The update matched nothing, then the method loaded the record again, without the filter, and answered 200 with another company's customer in the body. Nothing changed, everything shown. And routes that load a record, change it and save it changed the foreign record for real, because `save` goes by primary key.

Three different outcomes, all with status 200. That is why the script compares the database. From status codes alone it would have reported a deleted project that still exists, and missed the tasks that do not.

## 291 days

The first account without a company was created on 11 December 2025. The fix is from 28 September 2026. In between, the bug was not invisible. It was found again and again.

- **In March**, the first handler got its own check, `if (!user.tenantId) throw`. More followed whenever somebody worked on a handler.
- **On 25 September**, while the trade-fair endpoints were being built, the mechanism was understood, and 13 routes got the check. Two days later six more, with a code comment that explains the whole bug correctly.
- The pull request listed the rest as known and left open: **six** read endpoints. Measured, it was **18 reads and 9 writes**.
- **On 28 September, three minutes after midnight**, the rule went into the instructions for my coding agents: a tenant check on every handler, also for a null tenant, with the reason and a file to copy from.

All of that was correct, and all of it protected only the handlers somebody had thought of. The rule for the agents is the best example. It is well written and true, and it helps exactly as long as whoever writes the next handler, person or model, reads it and applies it.

Two checks should have caught the bug much earlier. Both were looking the other way.

**The type lied.** TypeORM's types reject a known `null` in a `where` at compile time when `strictNullChecks` is on. It was on. But the session type said `tenantId: string`, while the database column is nullable. The compiler had been told that null cannot happen, and believed it. When I put the truth in, `string | null`, and compiled the version from before the fix, I got **60 errors in 13 files**. Not each of them is a leak, but each is a place where a null could walk in.

**The isolation test knew two identities.** It creates company A and company B and proves that neither can see the other. It is a good test, it runs in the pipeline, and it was green the whole time. Nobody had thought of "no company" as a third identity.

## The fix: refuse first, then list the exceptions

Eight hours after the rule came the thing that makes it unnecessary. Shortened:

```ts
intercept(context, next) {
  const { user } = context.switchToHttp().getRequest();
  if (user && !user.tenantId && !isMarkedAllowWithoutTenant(context)) {
    throw new ForbiddenException();
  }
  return next.handle();
}
```

- **One interceptor for every route.** No company, no access, unless the route carries `@AllowWithoutTenant()`. A new handler is protected without anybody thinking of it. It is an interceptor and not a guard because the login check sits on the controllers: a global guard would run before anybody knows who the user is.
- **A test that walks all controllers** and compares the marked routes with a written list. A new exception breaks the test until somebody adds it to the list, and that line is what a reviewer sees.
- **`invalidWhereValuesBehavior: { null: 'throw' }`** in the database configuration. If a null gets through anyway, the query fails instead of returning everybody's data.

The interceptor is the rule, the ORM option is the net under it. In the replay after the fix, the account without a company is refused everywhere except on its own routes.

## The four routes that never had a filter

The last row of the table stayed at four, because it has nothing to do with null. Four task routes (create, set the status, reorder, delete) took an ID and never asked whose it was. That is exactly the case my project page warned about, and it was already there when I wrote the warning.

Any logged-in user who had the ID of another company's task could change its status, move it or delete it, and with a project ID they could add tasks to it. The IDs are random UUIDs, so you would have to get one from somewhere first. That makes it hard, not forbidden. The routes had been like that since 4 December 2025, and they check the company since 21 October 2026.

The interceptor could not have helped. This user has a company, just the wrong one. What finds it is the second identity in the replay: same request, other company, compare the database.

## It is not only TypeORM

I took this for a quirk of one library, so I asked nine others. The same four operations each time, on a column that must not be empty: list by tenant, then read, update and delete one row by ID and tenant. Every one of them was correct with a valid tenant. The table shows what happens when it is missing.

| Library | tenant is `null` | tenant is `undefined` |
|---|---|---|
| Plain SQL (`pg`) | nothing found | nothing found |
| TypeORM 0.3.31 | **filter gone for reads**, update and delete match nothing | **filter gone for reads**, update and delete match nothing |
| TypeORM 1.1.4 | error | error |
| Prisma 7.10.1 | error | **filter gone for reads, update and delete** |
| Prisma 7.10.1 with `strictUndefinedChecks` | error | error |
| GORM 1.31.2, struct condition | **filter gone for reads, update and delete** | Go has no undefined |
| GORM 1.31.2, SQL condition | nothing found | Go has no undefined |
| Sequelize 6.37.8, Knex 3.3.0 | nothing found | error |
| Drizzle 0.45.4, Kysely 0.29.10, MikroORM 7.2.16 | nothing found | nothing found |
| Django 6.1.4, SQLAlchemy 2.1.10 | nothing found | Python has no undefined |

- **TypeORM** changed its mind: since 1.0 it [throws for both](https://typeorm.io/docs/data-source/null-and-undefined-handling). If you are still on 0.3, you have the old default.
- **Prisma** is strict with `null` and generous with `undefined`. In my test, `deleteMany({ where: { tenantId: undefined } })` emptied the table. Prisma's [own documentation](https://www.prisma.io/docs/orm/v7/prisma-client/special-fields-and-types/null-and-undefined) uses nearly the same line as the reason for its preview feature `strictUndefinedChecks`. And `undefined` is what JavaScript hands you for a typo in a property name or a claim that is missing from a token.
- **GORM** leaves zero values out of struct conditions, which its [documentation](https://gorm.io/docs/query.html) says in a note. An empty string is a zero value, so a tenant that was never set removes the filter. The same condition written as `Where("tenant_id = ?", id)` is safe.

Behind all three is the same decision: an API that takes an object and reads a missing value as "no opinion". For a search form that is convenient. For access control it is the wrong default, and it is the same feature.

## Check your own code

1. **Send every request as a third person.** Not only user A and user B, but also an account without a company, one whose company was deleted, a support login. Let the owner make the same request first. A zero is only worth something if the owner's call works.
2. **Compare the database, not the status code.**
3. **Give the session type its null back** and let the compiler write the list for you.
4. **Make the ORM refuse.** TypeORM 0.3: `invalidWhereValuesBehavior` with `throw` for both values, or the step to 1.x. Prisma: `strictUndefinedChecks`. GORM: no struct condition for the tenant.
5. **Put a second lock into the database, and test it with the app's own login.** With row-level security in PostgreSQL, the same query without its filter returned nothing or only the own company's rows. Logged in as a superuser or as the owner of the table, it returned all of them, because PostgreSQL [lets both past the policies](https://www.postgresql.org/docs/17/ddl-rowsecurity.html). An app that connects as the owner of its tables has row-level security on paper only.

## Known gaps

- **Runnz has no row-level security yet.** Isolation is still application code. It is central now, but a raw SQL query without a filter is stopped by nothing described here.
- **`undefined` is still ignored**, on purpose: optional filters are passed as `undefined` in many places. A session without a company is refused by the interceptor either way, so what remains is code that hands over the wrong variable.
- **The session type still says `string`.** In the current version the truth costs 299 errors in 31 files. In September it would have been 60.
- **The tests for the interceptor are unit tests, and the pipeline does not run the backend's unit tests yet.** It does run the test with the two companies, still without a third identity.

## Scope

All data in the replay is invented, and nothing ran against production. The script reaches what it can fill in: in the current version 572 of 628 routes, and on 281 of them the owner's request worked, so only those say something. File uploads, public links and token routes are not in it. I have not searched the production logs for misuse of the four task routes, so I cannot say that it never happened. The repository is private, so the code above is quoted from it. The library versions are the ones current in December 2026.

What else changed in Runnz since August, including the sentences on its page that turned out to be wrong, is on the [project page](/docs/projects/runnz).
