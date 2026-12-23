---
id: runnz
title: "Runnz"
sidebar_label: "Runnz"
sidebar_position: 4
description: "Multi-tenant SaaS for companies that build trade-fair stands: every deadline derived from the setup date, e-invoices checked before they get a number and locked by the database, and a read-only MCP server with its own OAuth. Including what this page claimed before and got wrong."
keywords: [multi-tenant saas, tenant isolation, nestjs, postgresql, mcp server, oauth, e-invoicing, zugferd, access control, ai platform engineering]
---

# Runnz

**A SaaS for companies that build trade-fair stands:** calendar, projects and
deadlines, offers and invoices, stock, crews and timesheets. It is built so
that many companies share one installation and each sees only its own data.

:::info[Status · live, login required, private repository]
[runnz.de](https://runnz.de). Version 2 went live on 22 December 2026 and is
new; what has not been proven in daily use yet is under
[Known gaps](#known-gaps). The article
[The tenant filter was there. Null switched it off.](/blog/null-is-not-a-tenant)
covers how the separation between companies failed for one kind of account,
and how I measured it.
:::

![Year calendar for 2027 in version 2: for each project the official setup window, the company's own setup, the days of the fair and the dismantling as separate bars, with overlapping projects in February, March and April.](../assets/images/runnz/01-year-calendar.png)

## The problem

Trade-fair construction runs backwards from a date that cannot move. The hall
opens on a Tuesday, so the stand has to be built by Monday, which means the
freight leaves Thursday, which means the print files are locked the Friday
before, which means the customer approval has to land two weeks earlier. Miss
one link and the whole chain slips onto a fair that will not wait.

Most of the companies doing this plan it in a spreadsheet per project, and
rebuild the same chain every time. The chain is nearly identical between
projects. What differs is the date.

## Architecture

```
Browser ──HTTPS──▶ nginx ─┬─▶ React app
                          └─▶ NestJS API
Claude ──OAuth, read only───▶ NestJS API

NestJS API ─┬─▶ PostgreSQL 17     triggers lock finalised documents
            ├─▶ document service  Java 21: e-invoice, KoSIT check, PDF
            ├─▶ Microsoft 365     calendar, both ways
            └─▶ OpenAI            reads fair times, a person confirms
```

## What is built

**Deadlines from one date.** A workflow block is a piece of work with a lead
time and its own chain of states. Technical registration is 56 days before
setup and moves through `prüfen → anmelden → freigegeben → erledigt`; booking
the freight is 21 days before. The lead time holds the planning rule, the
chain holds what "done" means for this kind of work.

![Six reusable workflow blocks, each with its lead time in days before setup, marked as automatic, and with its own chain of states.](../assets/images/runnz/02-workflow-blocks.png)

A new project gets its tasks from these blocks by itself. Move the start of
setup, and the open tasks move with it. Finished tasks and dates somebody set
by hand stay where they are: the model is a default that is right most of the
time, not a constraint that fights the planner. Every task also has a hard
deadline, and an overdue one moves to today and says when it was due.

![A week in the deadline calendar: on 22 December two orange tasks with a hard deadline of 31 December, originally due on the 10th and 17th, next to green tasks with more time.](../assets/images/runnz/03-deadline-week.png)

**From offer to payment.** Offers, order confirmations, delivery notes,
invoices, credit notes, incoming invoices, reminders, bank statements, payment
runs and a DATEV export for the tax adviser.

**Stock and crews.** Inventory, reservations, parts lists and plans per stand,
purchasing, packing lists, vacations and timesheets.

**Official fair times.** Organisers publish setup and dismantling times
somewhere on their website. A model reads the page and proposes the times in a
strict JSON schema. The fetch is guarded against requests to internal
addresses, and nothing counts as confirmed until a person has looked at it. If
the times change, the confirmation is gone.

**Roles.** Six roles plus custom ones, each right a checkbox. Every route
declares the right it needs or stands on a written list of exceptions that a
test compares. The role is read from the database on every request, not from
the token, so a change applies with the next click.

![The matrix of roles and rights: one row per right, one column per role, the admin column locked.](../assets/images/runnz/05-roles.png)

## An invoice nobody can change

From 1 January 2027, German companies with more than €800,000 in turnover the
year before have to invoice each other electronically, with a few exceptions;
smaller ones have
[until the end of 2027](https://www.bundesfinanzministerium.de/Content/DE/FAQ/e-rechnung.html).
Two decisions carry this part.

**The check comes before the number.** When somebody finalises an invoice,
Runnz first builds the e-invoice and has it checked by the validator that
KoSIT, the German administration's office for IT standards, publishes. Not
valid: the invoice stays a draft, and no number is used. Checking service
down: the same. Only then does a transaction assign the number and lock the
document. The document service adds up the invoice on its own and refuses if
its total differs from Runnz's.

**The lock sits in the database.** PostgreSQL triggers let only a short list
of columns change after that. A mistake is corrected by a cancellation or a
credit note, never by an edit. I tried it on a finalised invoice, logged in as
the database superuser: change the total, change the number, change a line,
delete the invoice, delete its history. Five attempts, five times
`runnz_document_locked`. That login could switch the trigger off, but not by
accident, and the application has no path that does. The one exception: documents
imported from an older system can be taken back.

![A finalised invoice: format ZUGFeRD with the EN 16931 profile, the KoSIT check passed, the original archived, and the history with created, finalised and archived.](../assets/images/runnz/04-e-invoice.png)

The document service runs in its own container without internet access, with a
read-only file system and without privileges.

## Claude may read, and nothing else

Runnz has an MCP server, so a planner can ask Claude what is due this week or
which project profiles still have gaps. Eight tools, all read-only, none of
them about money. Behind it sits an OAuth server of its own, because a chat
assistant should never hold the same key as the browser.

<img src="/img/blog/runnz/claude-consent.png" alt={`The consent page: "Zugriff auf Runnz erlauben?" Claude wants to read calendar, projects, profiles and absences and cannot change anything. Buttons to allow and to refuse.`} width="560" height="440" style={{height: 'auto'}} loading="lazy" />

I walked through it on a local copy of today's version and tried what should
not work:

| Attempt | Answer |
|---|---|
| Register a client with a foreign redirect address | 400 |
| Redeem the code with the wrong PKCE verifier | 400 |
| Use the normal app login on the MCP endpoint | 401 |
| Use the MCP token on the normal API | 401 |
| Give consent as an account without a company | 403 |
| Use a refresh token twice | 400, and the token issued in between stops working |

The user's rights are loaded again on every call, so Claude never sees more
than the person asking. Each user gets 120 calls a minute, and the log keeps
the name of the tool, not the question or the answer.

## Where each decision is enforced

| Decision | Enforced by |
|---|---|
| An account without a company gets nothing | One interceptor for all routes; exceptions are a written list that a test compares |
| Which company's data a query returns | A filter in the code. A `null` in it is an error since September, no longer "all" |
| What a role may do | A table of rights, refused by default, role from the database |
| A finalised document stays as it is | PostgreSQL triggers |
| An e-invoice is valid | The KoSIT check, before the number exists |
| What Claude may see | A separate read-only token, eight tools, the user's own rights |

## What this page got wrong

This page described Runnz from August until December 2026. When I checked its
sentences against the code, four did not hold, and one promise was still open.

- **"Every service method takes a `tenantId` and every query filters on it."**
  Four routes did not. On 23 others an account without a company made the
  filter disappear. Both are fixed, [the article](/blog/null-is-not-a-tenant)
  has the measurement.
- **A secret scan "so only new findings fail".** Nothing could fail there. The
  step ran `detect-secrets scan --baseline`, which adds what it finds to the
  baseline and exits with 0. It was green 452 times. Since 23 December it runs
  `detect-secrets-hook`, which blocks. The story is in
  [its own article](/blog/the-scan-that-could-not-fail).
- **"A credential has to get past a hook that runs on the developer's
  machine."** The hook is configured in the repository. On my own machine it
  was not installed.
- **"GitHub's dependency review on pull requests."** It needs GitHub's paid
  security licence on private repositories, so it has been skipped on every
  run since June.
- **"A one-word fix"** for the audit step that was called "HIGH+" and only
  failed on critical. That was true in August, and it took until 23 December.
  Now it fails on high.

## Measured

| | |
|---|---|
| Backend modules | 47 |
| API routes | 628 |
| Database tables / migrations | 122 / 124 |
| Test files: backend, frontend, document service | 482, 326, 41 |
| End-to-end scripts against a real PostgreSQL in the pipeline | 24 |
| Commits on `main`, total / in December 2026 | 1,984 / 1,257 |

Counted on 22 December 2026.

## How AI agents were used

Most of version 2 was written in December, with Claude Code: 1,195 of that
month's 1,198 commits without merges carry it as co-author. The work is split
into roles. A planner writes the plan and changes no code. Builders for
backend and frontend work through the plan. A verifier runs it and repairs
nothing. The reviewer gets the plan and the diff, but not the reasons of
whoever built it, so it judges the result and not the story.

Most of that is instruction: the reviewer has no editor, but it has a shell.
What holds without anybody reading instructions is in the code, the interceptor
and the triggers. The rule that taught me the difference is in
[the article](/blog/null-is-not-a-tenant).

## Built on

NestJS, TypeORM and PostgreSQL 17; React 18, Vite, Tailwind and Zustand; a
Java 21 document service with Spring Boot, Mustang and the KoSIT validator; an
MCP server with its own OAuth; Microsoft Graph; Docker images from GitHub
Actions, with staging and production as separate deployments.

## Known gaps

- **No row-level security yet.** The separation between companies is
  application code, central now, but still code.
- **The pipeline still has gaps.** Since 23 December it runs the backend's unit
  tests too, and a deployment waits until the checks on the merged pull request
  were green; a deployment started by hand skips that. Still open: the actions
  are pinned to tags and not to commits, and the secret scan does not look into
  the history.
- **Version 2 is new.** The flow above ran with invented data. On the live
  system no invoice has been finalised yet, the bank connection is tested
  against a stand-in, and no tax adviser has imported a DATEV export.
- **Calendar text reaches the assistant as it is written.** The tools cannot
  change anything in Runnz. What else is connected in the same chat is outside
  its control.

Screenshots: version 2 on a local copy, with invented companies and projects.
