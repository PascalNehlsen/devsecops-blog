---
title: "Der Mandantenfilter war da. Null hat ihn abgeschaltet."
slug: null-is-not-a-tenant
date: "2026-12-23"
authors: [pascal]
description: "Mein SaaS filtert jede Abfrage nach Firma. Für ein Konto ohne Firma hat das ORM den Filter beim Lesen still weggelassen und beim Löschen behalten. Ich habe das Produkt vor dem Fix, danach und heute nachgestellt, vier Routen gefunden, die nie einen Filter hatten, und dann neun andere Bibliotheken gefragt, was sie tun, wenn die Firma fehlt."
keywords: [multi-tenant saas, tenant isolation, broken access control, typeorm, prisma, gorm, null handling, row level security, nestjs, application security]
tags: [devsecops, agents]
image: /img/og/de/null-is-not-a-tenant.png
---

# Der Mandantenfilter war da. Null hat ihn abgeschaltet.

[Runnz](/docs/projects/runnz) ist ein SaaS für Messebauunternehmen. Es ist so gebaut, dass sich viele Firmen eine Datenbank teilen, und jede darf nur ihre eigenen Projekte, Kunden und Rechnungen sehen. Seit August stand auf der Projektseite hier, wie das geht:

> Jede Service-Methode nimmt eine `tenantId`, und jede Query filtert darauf. Es funktioniert und es liest sich gut, aber die Garantie ist nur so stark wie die Disziplin: eine einzige Query ohne den Filter ist ein Lesezugriff über Tenant-Grenzen hinweg, und strukturell hält das nichts auf.

Meine Sorge war die Abfrage, bei der jemand den Filter vergisst. Als ich nachgemessen habe, war das der kleinere Teil des Problems. In vier Routen fehlte der Filter. In 23 weiteren stand er im Code, geprüft und gut lesbar, und für eine Sorte Konto hat das ORM ihn entfernt, bevor die Abfrage bei der Datenbank ankam.

Beides ist behoben und live, das eine seit dem 28. September, das andere seit dem 21. Oktober. Hier geht es darum, wie ein Filter, den jeder im Code sieht, in der Abfrage fehlen kann, warum das 291 Tage so blieb und welche anderen Bibliotheken dasselbe tun.

<!-- truncate -->

## Drei Personen schicken dieselbe Anfrage

In Runnz gibt es ein Konto, das zu keiner Firma gehört: den Plattform-Admin, und das bin ich. Ein Skript legt es beim Start an, seine `tenantId` ist `null`, und es hat eine Handvoll eigener Routen, um Benutzer freizugeben und Firmen zu verwalten.

Um zu sehen, was dieses Konto wirklich konnte, habe ich das Produkt in drei Fassungen laufen lassen: direkt vor dem Fix, direkt danach (beide vom 28. September) und in der aktuellen vom 22. Dezember. Das echte Backend, ein PostgreSQL 17 zum Wegwerfen, zwei erfundene Firmen, kein Internet. Ein Skript nimmt jede Route, die es mit gültigen IDs füllen kann, und schickt dieselbe Anfrage dreimal: als Benutzer der Firma, der die Daten gehören, als Benutzer der anderen Firma und als das Konto ohne Firma. Vor und nach jedem Aufruf vergleicht es alle Tabellen.

Die Anfrage des Eigentümers ist die Kontrolle. Scheitert sie, beweist eine Ablehnung bei den anderen beiden nichts.

| | Vor dem Fix | Nach dem Fix | 22. Dezember |
|---|---|---|---|
| Routen im Produkt | 119 | 120 | 628 |
| Lesen: versucht / ging beim Eigentümer | 36 / 31 | 37 / 32 | 218 / 148 |
| Schreiben: versucht / ging beim Eigentümer | 64 / 49 | 64 / 49 | 354 / 133 |
| **Konto ohne Firma** liest Firmendaten | **18** | 0 | 0 |
| **Konto ohne Firma** ändert Firmendaten | **9** | 0 | 0 |
| **Benutzer einer anderen Firma** liest sie | 0 | 0 | 0 |
| **Benutzer einer anderen Firma** ändert sie | **4** | **4** | 0 |

Die eigenen Routen des Admins sind nicht mitgezählt.

Die 18 Lesezugriffe waren die Listen der Benutzer, Kunden, Mitarbeitenden, Lieferanten, Subunternehmen, Agenturen, Projekte und Aufgaben aller Firmen auf einmal, der Kalender und die einzelnen Datensätze dahinter. Die Frage nach „meiner Firma" lieferte eine Firma: Ohne Bedingung in der Abfrage war es einfach die erste in der Tabelle.

Neben diese Zahl gehört ein Satz. Im normalen Betrieb stand dieser Teil des Problems genau einem Konto offen, meinem. Die Registrierung vergibt immer eine Firma, wer von Kollegen angelegt wird, erbt deren Firma, und wer eine Firma löscht, löscht auch ihre Benutzer. Der Code lässt also kein Kundenkonto ohne Firma zurück. Und die Datenbank kann ich ohnehin lesen. Aber das ist Glück im Datenmodell und kein Schutz. Der erste Support-Zugang oder das erste Import-Skript, das die Spalte leer lässt, hätte dieselbe Sicht gehabt.

## Wo der Filter geblieben ist

Die Abfrage im Code:

```ts
this.projectRepository.findOne({ where: { id, tenantId } });
```

Die Abfrage in der Datenbank, erst mit Firma, dann mit `tenantId = null`, gekürzt:

```sql
SELECT ... FROM projects WHERE id = $1 AND "tenantId" = $2
SELECT ... FROM projects WHERE id = $1
```

Bei einer Liste bleibt gar kein `WHERE` übrig.

TypeORM 0.3 liest ein `null` in einer Suchbedingung als „zu diesem Feld keine Meinung" und lässt das Feld weg. Das ist [dokumentiert](https://v0.typeorm.io/docs/data-source/null-and-undefined-handling), und es ist die Voreinstellung. Für ein Suchformular ist es sogar praktisch: Ein leeres Feld schränkt die Suche nicht ein.

Reines SQL wäre sicher gewesen. `"tenantId" = NULL` ist nie wahr, also findet dieselbe Abfrage mit leerer Firma nichts. SQL geht hier im Zweifel zu. Das ORM hat eine Bedingung, auf die nichts passt, durch gar keine Bedingung ersetzt.

## Dasselbe Null, zwei Bedeutungen

In derselben Bibliothek lassen `update` und `delete` das Null nicht weg. Sie vergleichen damit und treffen nichts. Die Methode, die ein Projekt löscht, hat beides benutzt, die Kommentare sind von mir:

```ts
async delete(id: string, tenantId: string): Promise<void> {
  await this.findOne(id, tenantId);                           // Null fällt weg: findet das fremde Projekt
  await this.projectTaskRepository.delete({ projectId: id }); // löscht dessen Aufgaben
  await this.projectRepository.delete({ id, tenantId });      // Null wird verglichen: löscht nichts
}
```

Mit leerer Firma war die Antwort 200, das Projekt stand noch da, und seine Aufgaben waren weg.

Bei Kunden war es andersherum. Das Update traf nichts, danach lud die Methode den Datensatz noch einmal, ohne Filter, und antwortete mit 200 und dem Kunden einer anderen Firma. Nichts geändert, alles gezeigt. Und Routen, die einen Datensatz laden, ändern und speichern, haben den fremden Datensatz wirklich geändert, denn `save` geht über den Primärschlüssel.

Drei verschiedene Ergebnisse, alle mit Status 200. Deshalb vergleicht das Skript die Datenbank. Nur nach Statuscodes hätte es ein gelöschtes Projekt gemeldet, das noch existiert, und die Aufgaben übersehen, die es nicht mehr gibt.

## 291 Tage

Das erste Konto ohne Firma entstand am 11. Dezember 2025. Der Fix ist vom 28. September 2026. Dazwischen war der Fehler nicht unsichtbar. Er wurde immer wieder gefunden.

- **Im März** bekam der erste Handler seine eigene Prüfung, `if (!user.tenantId) throw`. Weitere kamen dazu, wenn gerade jemand an einem Handler arbeitete.
- **Am 25. September**, beim Bau der Messe-Endpunkte, war der Mechanismus verstanden, und 13 Routen bekamen die Prüfung. Zwei Tage später sechs weitere, mit einem Kommentar im Code, der den ganzen Fehler richtig erklärt.
- Der Pull Request führte den Rest als bekannt und bewusst offen auf: **sechs** Lese-Endpunkte. Gemessen waren es **18 Lese- und 9 Schreibzugriffe**.
- **Am 28. September, drei Minuten nach Mitternacht**, kam die Regel in die Anweisungen für meine Coding-Agents: eine Firmenprüfung an jedem Handler, auch für eine leere Firma, mit Begründung und einer Datei zum Abschauen.

All das war richtig, und all das schützte nur die Handler, an die jemand gedacht hatte. Die Regel für die Agents ist das beste Beispiel. Sie ist gut geschrieben und stimmt, und sie hilft genau so lange, wie derjenige, der den nächsten Handler schreibt, ob Mensch oder Modell, sie liest und anwendet.

Zwei Prüfungen hätten den Fehler viel früher finden müssen. Beide haben in die falsche Richtung geschaut.

**Der Typ hat gelogen.** Die Typen von TypeORM lehnen ein bekanntes `null` in einem `where` schon beim Kompilieren ab, wenn `strictNullChecks` an ist. Es war an. Aber der Session-Typ sagte `tenantId: string`, während die Spalte in der Datenbank leer sein darf. Dem Compiler war gesagt worden, dass Null nicht vorkommt, und er hat es geglaubt. Als ich die Wahrheit eingetragen habe, `string | null`, und die Fassung von vor dem Fix kompiliert habe, kamen **60 Fehler in 13 Dateien**. Nicht jeder davon ist ein Leck, aber jeder ist eine Stelle, an der ein Null hineinlaufen konnte.

**Der Isolationstest kannte zwei Identitäten.** Er legt Firma A und Firma B an und beweist, dass keine die andere sieht. Es ist ein guter Test, er läuft in der Pipeline, und er war die ganze Zeit grün. An „keine Firma" als dritte Identität hatte niemand gedacht.

## Der Fix: erst ablehnen, dann die Ausnahmen aufschreiben

Acht Stunden nach der Regel kam das, was sie überflüssig macht. Gekürzt:

```ts
intercept(context, next) {
  const { user } = context.switchToHttp().getRequest();
  if (user && !user.tenantId && !isMarkedAllowWithoutTenant(context)) {
    throw new ForbiddenException();
  }
  return next.handle();
}
```

- **Ein Interceptor für alle Routen.** Keine Firma, kein Zugriff, außer die Route trägt `@AllowWithoutTenant()`. Ein neuer Handler ist geschützt, ohne dass jemand daran denkt. Es ist ein Interceptor und kein Guard, weil die Login-Prüfung an den Controllern sitzt: Ein globaler Guard liefe, bevor irgendjemand weiß, wer der Benutzer ist.
- **Ein Test, der alle Controller abläuft** und die markierten Routen mit einer geschriebenen Liste vergleicht. Eine neue Ausnahme bricht den Test, bis jemand sie in die Liste einträgt, und genau diese Zeile sieht der Reviewer.
- **`invalidWhereValuesBehavior: { null: 'throw' }`** in der Datenbank-Konfiguration. Kommt trotzdem ein Null durch, scheitert die Abfrage, statt die Daten aller zu liefern.

Der Interceptor ist die Regel, die ORM-Option ist das Netz darunter. In der Fassung nach dem Fix wird das Konto ohne Firma überall abgelehnt, außer auf seinen eigenen Routen.

## Die vier Routen, die nie einen Filter hatten

Die letzte Zeile der Tabelle blieb bei vier, weil sie mit Null nichts zu tun hat. Vier Routen für Aufgaben (anlegen, Status setzen, umsortieren, löschen) nahmen eine ID und haben nie gefragt, wem sie gehört. Genau davor hat meine Projektseite gewarnt, und genau das gab es schon, als ich die Warnung geschrieben habe.

Wer eingeloggt war und die ID einer Aufgabe einer anderen Firma hatte, konnte ihren Status ändern, sie verschieben oder löschen, und mit einer Projekt-ID konnte er Aufgaben hinzufügen. Die IDs sind zufällige UUIDs, man müsste also erst an eine herankommen. Das macht es schwer, aber nicht verboten. Die Routen waren seit dem 4. Dezember 2025 so, und seit dem 21. Oktober 2026 prüfen sie die Firma.

Der Interceptor hätte hier nicht geholfen. Dieser Benutzer hat eine Firma, nur die falsche. Was es findet, ist die zweite Identität im Skript: dieselbe Anfrage, andere Firma, Datenbank vergleichen.

## Es ist nicht nur TypeORM

Ich hielt das für eine Eigenheit einer Bibliothek, also habe ich neun andere gefragt. Immer dieselben vier Operationen, auf einer Spalte, die nicht leer sein darf: Liste nach Firma, dann eine Zeile nach ID und Firma lesen, ändern und löschen. Mit gültiger Firma lagen alle richtig. Die Tabelle zeigt, was passiert, wenn sie fehlt.

| Bibliothek | Firma ist `null` | Firma ist `undefined` |
|---|---|---|
| Reines SQL (`pg`) | nichts gefunden | nichts gefunden |
| TypeORM 0.3.31 | **Filter weg beim Lesen**, Ändern und Löschen treffen nichts | **Filter weg beim Lesen**, Ändern und Löschen treffen nichts |
| TypeORM 1.1.4 | Fehler | Fehler |
| Prisma 7.10.1 | Fehler | **Filter weg beim Lesen, Ändern und Löschen** |
| Prisma 7.10.1 mit `strictUndefinedChecks` | Fehler | Fehler |
| GORM 1.31.2, Struct-Bedingung | **Filter weg beim Lesen, Ändern und Löschen** | Go kennt kein undefined |
| GORM 1.31.2, SQL-Bedingung | nichts gefunden | Go kennt kein undefined |
| Sequelize 6.37.8, Knex 3.3.0 | nichts gefunden | Fehler |
| Drizzle 0.45.4, Kysely 0.29.10, MikroORM 7.2.16 | nichts gefunden | nichts gefunden |
| Django 6.1.4, SQLAlchemy 2.1.10 | nichts gefunden | Python kennt kein undefined |

- **TypeORM** hat seine Meinung geändert: Seit 1.0 gibt es [bei beiden einen Fehler](https://typeorm.io/docs/data-source/null-and-undefined-handling). Wer noch auf 0.3 ist, hat die alte Voreinstellung.
- **Prisma** ist streng bei `null` und großzügig bei `undefined`. In meinem Test hat `deleteMany({ where: { tenantId: undefined } })` die Tabelle geleert. Die [eigene Dokumentation](https://www.prisma.io/docs/orm/v7/prisma-client/special-fields-and-types/null-and-undefined) von Prisma nimmt fast dieselbe Zeile als Grund für die Vorschaufunktion `strictUndefinedChecks`. Und `undefined` ist das, was JavaScript für einen Tippfehler im Feldnamen liefert oder für eine Angabe, die im Token fehlt.
- **GORM** lässt Felder mit dem Startwert ihres Typs (leerer String, `0`, `false`) in Struct-Bedingungen weg, das steht als Hinweis in der [Dokumentation](https://gorm.io/docs/query.html). Eine nie gesetzte Firma ist so ein leerer String und entfernt also den Filter. Dieselbe Bedingung als `Where("tenant_id = ?", id)` ist sicher.

Hinter allen dreien steckt dieselbe Entscheidung: eine Schnittstelle, die ein Objekt annimmt und einen fehlenden Wert als „keine Meinung" liest. Für ein Suchformular ist das bequem. Für eine Zugriffskontrolle ist es die falsche Voreinstellung, und es ist dieselbe Funktion.

## Den eigenen Code prüfen

1. **Jede Anfrage auch als dritte Person schicken.** Nicht nur Benutzer A und Benutzer B, sondern auch ein Konto ohne Firma, eines, dessen Firma gelöscht wurde, ein Support-Zugang. Der Eigentümer schickt dieselbe Anfrage zuerst. Eine 0 im Ergebnis ist nur etwas wert, wenn der Aufruf des Eigentümers funktioniert.
2. **Die Datenbank vergleichen, nicht den Statuscode.**
3. **Dem Session-Typ sein Null zurückgeben** und die Liste vom Compiler schreiben lassen.
4. **Das ORM ablehnen lassen.** TypeORM 0.3: `invalidWhereValuesBehavior` mit `throw` für beide Werte, oder der Schritt auf 1.x. Prisma: `strictUndefinedChecks`. GORM: keine Struct-Bedingung für die Firma.
5. **Ein zweites Schloss in die Datenbank setzen und es mit dem Login der App testen.** Mit Row-Level Security in PostgreSQL lieferte dieselbe Abfrage ohne Filter nichts oder nur die Zeilen der eigenen Firma. Als Superuser oder als Eigentümer der Tabelle angemeldet lieferte sie alle, denn PostgreSQL [lässt beide an den Regeln vorbei](https://www.postgresql.org/docs/17/ddl-rowsecurity.html). Eine App, die sich als Eigentümer ihrer Tabellen anmeldet, hat Row-Level Security nur auf dem Papier.

## Bekannte Lücken

- **Runnz hat noch keine Row-Level Security.** Die Isolation bleibt Anwendungscode. Sie sitzt jetzt an einer zentralen Stelle, aber eine rohe SQL-Abfrage ohne Filter hält nichts von dem auf, was hier steht.
- **`undefined` wird weiter ignoriert**, mit Absicht: Optionale Filter werden an vielen Stellen als `undefined` übergeben. Eine Sitzung ohne Firma lehnt der Interceptor in jedem Fall ab. Übrig bleibt Code, der die falsche Variable übergibt.
- **Der Session-Typ sagt immer noch `string`.** In der aktuellen Fassung kostet die Wahrheit 299 Fehler in 31 Dateien. Im September wären es 60 gewesen.
- **Die Tests für den Interceptor sind Unit-Tests, und die Pipeline führt die Unit-Tests des Backends noch nicht aus.** Den Test mit den zwei Firmen führt sie aus, weiterhin ohne dritte Identität.

## Umfang

Alle Daten im Versuch sind erfunden, und nichts lief gegen die Produktion. Das Skript erreicht, was es füllen kann: in der aktuellen Fassung 572 von 628 Routen, und bei 281 davon ging die Anfrage des Eigentümers durch, nur diese sagen also etwas aus. Datei-Uploads, öffentliche Links und Token-Routen sind nicht dabei. Die Logs der Produktion habe ich nicht nach Missbrauch der vier Aufgaben-Routen durchsucht, ich kann also nicht sagen, dass es nie passiert ist. Das Repository ist privat, deshalb ist der Code oben daraus zitiert. Die Versionen der Bibliotheken sind die aktuellen vom Dezember 2026.

Was sich in Runnz seit August noch geändert hat, samt der Sätze, die sich auf der Seite als falsch herausgestellt haben, steht auf der [Projektseite](/docs/projects/runnz).
