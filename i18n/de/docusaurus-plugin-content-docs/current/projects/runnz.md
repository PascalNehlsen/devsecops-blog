---
id: runnz
title: "Runnz"
sidebar_label: "Runnz"
sidebar_position: 4
description: "Multi-Tenant-SaaS für Messebauunternehmen: jede Frist aus dem Aufbaubeginn abgeleitet, E-Rechnungen, die geprüft werden, bevor sie eine Nummer bekommen, und die die Datenbank danach sperrt, dazu ein MCP-Server nur zum Lesen mit eigenem OAuth. Samt dem, was diese Seite vorher behauptet hat und was nicht stimmte."
keywords: [multi-tenant saas, tenant isolation, nestjs, postgresql, mcp server, oauth, e-invoicing, zugferd, access control, ai platform engineering]
---

# Runnz

**Ein SaaS für Messebauunternehmen:** Kalender, Projekte und Fristen, Angebote
und Rechnungen, Lager, Personal und Stundenzettel. Es ist so gebaut, dass sich
viele Firmen eine Installation teilen und jede nur ihre eigenen Daten sieht.

:::info[Status · live, Login erforderlich, privates Repository]
[runnz.de](https://runnz.de). Version 2 ist seit dem 22. Dezember 2026 live und
neu; was sich im Alltag noch nicht bewiesen hat, steht unter
[Bekannte Lücken](#bekannte-lücken). Der Artikel
[Der Mandantenfilter war da. Null hat ihn abgeschaltet.](/blog/null-is-not-a-tenant)
beschreibt, wie die Trennung zwischen den Firmen für eine Sorte Konto versagt
hat und wie ich das gemessen habe.
:::

![Jahreskalender 2027 in Version 2: je Projekt das offizielle Aufbaufenster, der eigene Aufbau, die Messetage und der Abbau als getrennte Balken, mit überlappenden Projekten im Februar, März und April.](../../../../../docs/assets/images/runnz/01-year-calendar.png)

## Das Problem

Messebau läuft rückwärts von einem Datum, das sich nicht verschieben lässt. Die
Halle öffnet am Dienstag, also muss der Stand am Montag stehen, also geht die
Fracht am Donnerstag raus, also sind die Druckdaten am Freitag davor fix, also
muss die Kundenfreigabe zwei Wochen früher da sein. Reißt ein Glied, rutscht
die ganze Kette auf eine Messe, die nicht wartet.

Die meisten Betriebe planen das in einer Tabelle pro Projekt und bauen dieselbe
Kette jedes Mal neu. Zwischen Projekten ist die Kette fast identisch. Was sich
unterscheidet, ist das Datum.

## Architektur

```
Browser ──HTTPS──▶ nginx ─┬─▶ React-App
                          └─▶ NestJS-API
Claude ──OAuth, nur lesen───▶ NestJS-API

NestJS-API ─┬─▶ PostgreSQL 17   Trigger sperren festgeschriebene Belege
            ├─▶ Dokumentdienst  Java 21: E-Rechnung, KoSIT-Prüfung, PDF
            ├─▶ Microsoft 365   Kalender, in beide Richtungen
            └─▶ OpenAI          liest Messezeiten, ein Mensch bestätigt
```

## Was gebaut ist

**Fristen aus einem Datum.** Ein Workflow-Block ist ein Stück Arbeit mit
Vorlaufzeit und eigener Statuskette. Die technische Anmeldung liegt 56 Tage vor
dem Aufbau und läuft durch `prüfen → anmelden → freigegeben → erledigt`, die
Spedition wird 21 Tage vorher gebucht. Die Vorlaufzeit hält die Planungsregel
fest, die Kette hält fest, was „fertig" für diese Art Arbeit bedeutet.

![Sechs wiederverwendbare Workflow-Blöcke, jeder mit seiner Vorlaufzeit in Tagen vor dem Aufbau, als automatisch markiert und mit eigener Statuskette.](../../../../../docs/assets/images/runnz/02-workflow-blocks.png)

Ein neues Projekt bekommt seine Aufgaben aus diesen Blöcken von selbst.
Verschiebt sich der Aufbaubeginn, wandern die offenen Aufgaben mit. Erledigte
Aufgaben und von Hand gesetzte Termine bleiben, wo sie sind: Das Modell ist ein
Standard, der meistens stimmt, keine Fessel, die gegen die Planerin arbeitet.
Jede Aufgabe hat zusätzlich eine harte Deadline, und eine überfällige rückt auf
heute und sagt dazu, wann sie fällig war.

![Eine Woche im Fristenkalender: am 22. Dezember zwei orange Aufgaben mit harter Deadline am 31. Dezember, ursprünglich fällig am 10. und 17., daneben grüne Aufgaben mit mehr Zeit.](../../../../../docs/assets/images/runnz/03-deadline-week.png)

**Vom Angebot bis zur Zahlung.** Angebote, Auftragsbestätigungen,
Lieferscheine, Rechnungen, Gutschriften, Eingangsrechnungen, Mahnwesen,
Kontoauszüge, Zahlungsläufe und ein DATEV-Export für die Steuerberatung.

**Lager und Personal.** Inventar, Reservierungen, Stücklisten und Baupläne je
Stand, Einkauf, Packlisten, Urlaub und Stundenzettel.

**Offizielle Messezeiten.** Veranstalter veröffentlichen ihre Auf- und
Abbauzeiten irgendwo auf der Website. Ein Modell liest die Seite und schlägt die
Zeiten in einem strikten JSON-Schema vor. Der Abruf ist gegen Anfragen an
interne Adressen gesichert, und nichts gilt als bestätigt, bevor ein Mensch es
angesehen hat. Ändern sich die Zeiten, ist die Bestätigung weg.

**Rollen.** Sechs Rollen plus eigene, jedes Recht ein Häkchen. Jede Route nennt
das Recht, das sie braucht, oder steht auf einer geschriebenen Liste von
Ausnahmen, die ein Test vergleicht. Die Rolle kommt bei jeder Anfrage aus der
Datenbank und nicht aus dem Token, eine Änderung gilt also ab dem nächsten
Klick.

![Die Matrix aus Rollen und Rechten: eine Zeile je Recht, eine Spalte je Rolle, die Spalte des Admins gesperrt.](../../../../../docs/assets/images/runnz/05-roles.png)

## Eine Rechnung, die niemand mehr ändert

Ab dem 1. Januar 2027 müssen sich deutsche Unternehmen mit mehr als
800.000 Euro Vorjahresumsatz bis auf wenige Ausnahmen gegenseitig E-Rechnungen
stellen, kleinere haben
[bis Ende 2027](https://www.bundesfinanzministerium.de/Content/DE/FAQ/e-rechnung.html)
Zeit. Zwei Entscheidungen tragen diesen Teil.

**Die Prüfung kommt vor der Nummer.** Wenn jemand eine Rechnung festschreibt,
baut Runnz zuerst die E-Rechnung und lässt sie vom Validator prüfen, den die
KoSIT veröffentlicht, die Koordinierungsstelle für IT-Standards der deutschen
Verwaltung. Nicht gültig: Die Rechnung bleibt ein Entwurf, und keine Nummer ist
verbraucht. Prüfdienst nicht erreichbar: dasselbe. Erst danach vergibt eine
Transaktion die Nummer und sperrt den Beleg. Der Dokumentdienst rechnet die
Rechnung selbst noch einmal und verweigert sie, wenn seine Summe von der in
Runnz abweicht.

**Das Schloss sitzt in der Datenbank.** Trigger in PostgreSQL lassen danach nur
noch eine kurze Liste von Spalten zu. Ein Fehler wird mit einer Stornierung oder
einer Gutschrift korrigiert, nie durch Bearbeiten. Ich habe es an einer
festgeschriebenen Rechnung versucht, angemeldet als Superuser der Datenbank:
Summe ändern, Nummer ändern, Position ändern, Rechnung löschen, Verlauf löschen.
Fünf Versuche, fünfmal `runnz_document_locked`. Mit dieser Anmeldung ließe sich
der Trigger abschalten, aber nicht aus Versehen, und die Anwendung hat keinen
Weg, der das tut. Die eine Ausnahme: Belege, die aus einem älteren System
importiert wurden, lassen sich zurücknehmen.

![Eine festgeschriebene Rechnung: Format ZUGFeRD mit dem Profil EN 16931, KoSIT-Prüfung bestanden, Original archiviert, dazu der Verlauf mit angelegt, festgeschrieben und archiviert.](../../../../../docs/assets/images/runnz/04-e-invoice.png)

Der Dokumentdienst läuft in einem eigenen Container ohne Zugang zum Internet,
mit schreibgeschütztem Dateisystem und ohne Privilegien.

## Claude darf lesen und sonst nichts

Runnz hat einen MCP-Server. Eine Planerin kann Claude also fragen, was diese
Woche ansteht oder in welchen Steckbriefen noch etwas fehlt. Acht Werkzeuge,
alle nur zum Lesen, keines davon rund ums Geld. Dahinter steht ein eigener
OAuth-Server, denn ein Chat-Assistent soll nie denselben Schlüssel haben wie der
Browser.

<img src="/img/blog/runnz/claude-consent.png" alt={`Die Zustimmungsseite: „Zugriff auf Runnz erlauben?" Claude möchte Kalender, Projekte, Steckbriefe und Abwesenheiten lesen und kann nichts ändern. Darunter Knöpfe zum Zulassen und Ablehnen.`} width="560" height="440" style={{height: 'auto'}} loading="lazy" />

Ich bin den Weg auf einer lokalen Kopie der aktuellen Version abgelaufen und
habe versucht, was nicht gehen darf:

| Versuch | Antwort |
|---|---|
| Einen Client mit fremder Rücksprungadresse registrieren | 400 |
| Den Code mit dem falschen PKCE-Verifier einlösen | 400 |
| Mit dem normalen Login der App an den MCP-Endpunkt | 401 |
| Mit dem MCP-Token an die normale API | 401 |
| Als Konto ohne Firma zustimmen | 403 |
| Ein Refresh-Token zweimal benutzen | 400, und das zwischendurch ausgestellte Token gilt nicht mehr |

Die Rechte werden bei jedem Aufruf neu geladen, Claude sieht also nie mehr als
die Person, die fragt. Pro Benutzer sind 120 Aufrufe in der Minute erlaubt, und
im Log steht der Name des Werkzeugs, nicht die Frage oder die Antwort.

## Wo jede Entscheidung erzwungen wird

| Entscheidung | Erzwungen durch |
|---|---|
| Ein Konto ohne Firma bekommt nichts | Ein Interceptor für alle Routen; Ausnahmen stehen auf einer geschriebenen Liste, die ein Test vergleicht |
| Wessen Daten eine Abfrage liefert | Ein Filter im Code. Ein `null` darin ist seit September ein Fehler und heißt nicht mehr „alle" |
| Was eine Rolle darf | Eine Tabelle der Rechte, im Zweifel abgelehnt, Rolle aus der Datenbank |
| Ein festgeschriebener Beleg bleibt, wie er ist | Trigger in PostgreSQL |
| Eine E-Rechnung ist gültig | Die KoSIT-Prüfung, bevor es die Nummer gibt |
| Was Claude sieht | Ein eigenes Token nur zum Lesen, acht Werkzeuge, die Rechte der Person |

## Was auf dieser Seite falsch war

Diese Seite hat Runnz von August bis Dezember 2026 beschrieben. Als ich ihre
Sätze gegen den Code geprüft habe, stimmten vier nicht, und ein Versprechen war
noch offen.

- **„Jede Service-Methode nimmt eine `tenantId`, und jede Query filtert
  darauf."** Vier Routen taten das nicht. Bei 23 weiteren hat ein Konto ohne
  Firma den Filter verschwinden lassen. Beides ist behoben, die Messung steht
  im [Artikel](/blog/null-is-not-a-tenant).
- **Ein Secret-Scan, „sodass nur neue Findings fehlschlagen".** Dort konnte
  nichts fehlschlagen. Der Schritt führte `detect-secrets scan --baseline` aus,
  und das trägt neue Funde in die Baseline ein und endet mit 0. Er war 452-mal
  grün. Seit dem 23. Dezember läuft `detect-secrets-hook`, und der blockiert.
  Die Geschichte steht in einem
  [eigenen Artikel](/blog/the-scan-that-could-not-fail).
- **„Ein Credential muss erst an einem Hook auf der Entwicklermaschine
  vorbei."** Der Hook ist im Repository eingerichtet. Auf meinem eigenen Rechner
  war er nicht installiert.
- **„GitHubs Dependency Review bei Pull Requests."** Bei privaten Repositories
  braucht das GitHubs kostenpflichtige Security-Lizenz, deshalb wird es seit
  Juni bei jedem Lauf übersprungen.
- **„Eine Ein-Wort-Korrektur"** für den Audit-Schritt, der „HIGH+" hieß und nur
  bei critical fehlschlug. Das stimmte im August, und es hat bis zum
  23. Dezember gedauert. Jetzt schlägt er ab high fehl.

## Gemessen

| | |
|---|---|
| Backend-Module | 47 |
| API-Routen | 628 |
| Datenbanktabellen / Migrationen | 122 / 124 |
| Testdateien: Backend, Frontend, Dokumentdienst | 482, 326, 41 |
| End-to-End-Skripte gegen ein echtes PostgreSQL in der Pipeline | 24 |
| Commits auf `main`, gesamt / im Dezember 2026 | 1.984 / 1.257 |

Gezählt am 22. Dezember 2026.

## Wie KI-Agents beteiligt waren

Der größte Teil von Version 2 entstand im Dezember mit Claude Code: 1.195 der
1.198 Commits dieses Monats (ohne Merges) nennen es als Mitautor. Die Arbeit ist
in Rollen geteilt. Ein Planer schreibt den Plan und ändert keinen Code. Builder
für Backend und Frontend arbeiten den Plan ab. Ein Verifier führt es aus und
repariert nichts. Der Reviewer bekommt den Plan und den Diff, aber nicht die
Begründungen derer, die gebaut haben. So beurteilt er das Ergebnis und nicht die
Erzählung dazu.

Das meiste davon ist Anweisung: Der Reviewer hat keinen Editor, aber er hat eine
Shell. Was hält, ohne dass jemand Anweisungen liest, steht im Code, nämlich der
Interceptor und die Trigger. Die Regel, an der ich den Unterschied gelernt habe,
steht im [Artikel](/blog/null-is-not-a-tenant).

## Gebaut mit

NestJS, TypeORM und PostgreSQL 17; React 18, Vite, Tailwind und Zustand; ein
Dokumentdienst in Java 21 mit Spring Boot, Mustang und dem KoSIT-Validator; ein
MCP-Server mit eigenem OAuth; Microsoft Graph; Docker-Images aus GitHub Actions,
Staging und Produktion als getrennte Deployments.

## Bekannte Lücken

- **Noch keine Row-Level Security.** Die Trennung zwischen den Firmen ist
  Anwendungscode, inzwischen an einer zentralen Stelle, aber eben Code.
- **Die Pipeline hat noch Lücken.** Seit dem 23. Dezember führt sie auch die
  Unit-Tests des Backends aus, und ein Deployment wartet, bis die Checks am
  gemergten Pull Request grün waren; ein von Hand gestartetes überspringt das.
  Noch offen: Die Actions sind auf Tags festgelegt und nicht auf Commits, und
  der Secret-Scan schaut nicht in die Historie.
- **Version 2 ist neu.** Der Ablauf oben lief mit erfundenen Daten. Auf dem
  Live-System wurde noch keine Rechnung festgeschrieben, die Bankanbindung ist
  gegen einen Platzhalter getestet, und noch keine Steuerberatung hat einen
  DATEV-Export eingelesen.
- **Kalendertexte erreichen den Assistenten so, wie sie geschrieben sind.** Die
  Werkzeuge können in Runnz nichts ändern. Was im selben Chat sonst noch
  verbunden ist, liegt außerhalb seiner Kontrolle.

Screenshots: Version 2 auf einer lokalen Kopie, mit erfundenen Firmen und
Projekten.
