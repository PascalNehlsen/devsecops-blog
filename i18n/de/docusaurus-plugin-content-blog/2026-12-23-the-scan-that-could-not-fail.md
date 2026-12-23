---
title: "Drei Secrets versteckt. Mein Secret-Scan blieb grün."
slug: the-scan-that-could-not-fail
date: "2026-12-23"
authors: [pascal]
description: "Sieben Monate lang lief jeder Pull Request in meinem SaaS durch einen Secret-Scan, der gar nicht fehlschlagen konnte. 452 grüne Läufe, ein falscher Unterbefehl. Was detect-secrets mit einer Baseline wirklich macht, welche der üblichen Reparaturen blockieren und welche nur so aussehen, und wie viele öffentliche Pipelines denselben Schritt haben."
keywords: [secret scanning, detect-secrets, detect-secrets-hook, secrets baseline, github actions, ci security, pre-commit, gitleaks, devsecops]
tags: [devsecops, cicd, secrets]
image: /img/og/de/the-scan-that-could-not-fail.png
---

# Drei Secrets versteckt. Mein Secret-Scan blieb grün.

Ein AWS-Schlüssel, ein GitHub-Token und ein Datenbankpasswort, alle erfunden, committet in eine Kopie von [Runnz](/docs/projects/runnz), meinem SaaS für Messebauunternehmen. Danach habe ich genau den Befehl aus der Pipeline ausgeführt, der hinter dem Check „Secret scan" steckt:

```bash
detect-secrets scan --baseline .secrets.baseline
```

Exit-Code 0. Der Check wäre grün gewesen. Und die drei Secrets standen jetzt in der Baseline, also in der Datei, die festhält, was der Scan ab sofort ignorieren soll.

Dieser Schritt war seit Mai in der Pipeline. Er ist 452-mal bis zum Ende gelaufen und war 452-mal grün. Hier geht es darum, warum er gar nichts anderes sein konnte, welche Reparaturen helfen und warum ich denselben Schritt in Hunderten öffentlichen Repositories gefunden habe.

<!-- truncate -->

## Ein Werkzeug, zwei Befehle

[detect-secrets](https://github.com/Yelp/detect-secrets) arbeitet mit einer Baseline: einer Datei mit den Funden, die man schon kennt, damit ein Scan nur noch neue meldet. Zwei Befehle nehmen diese Datei entgegen, und mit einem neuen Fund machen sie das Gegenteil voneinander.

| | `detect-secrets scan --baseline` | `detect-secrets-hook --baseline` |
|---|---|---|
| Ein neuer Fund | kommt in die Baseline | wird gemeldet |
| Exit-Code | 0 | 1 |
| Gedacht zum | Aktualisieren der Liste | Blockieren |

Versteckt ist das nicht. Im README stehen dazu zwei Zeilen:

> Do you want to add secrets to your baseline? If so, use **`detect-secrets scan`**.
> Do you want to alert off new secrets not in the baseline? If so, use **`detect-secrets-hook`**.

Und ein Kommentar im Quellcode erklärt die Absicht: Der Scan soll die Secrets im Repository neu erfassen („re-catalog") und neu gefundene deshalb bevorzugen und zulassen („favor (and allow) the newly found secrets").

Das Werkzeug macht also alles richtig. Ich habe `scan --baseline` als „scanne und vergleiche mit der Baseline" gelesen, gemeint ist „scanne und schreibe die Baseline". In einer Pipeline ist das ein sehr leiser Fehler: Der Runner schreibt die neuen Funde in eine Datei auf einer Maschine, die eine Minute später gelöscht wird.

## Was mir 452 grüne Läufe nicht gesagt haben

Den Befehl, der blockiert, habe ich auf der aktuellen Fassung von Runnz ausgeführt. Er meldete **137 Funde**, die nicht in der Baseline standen. Die Baseline hatte 15 Einträge und war seit dem Tag, an dem sie entstanden ist, dem 26. Mai, nicht mehr angefasst worden.

Alle 137 wurden mit Claude Code einzeln durchgesehen. Jeder war Testmaterial: erfundene Bankdaten und USt-IDs in Beispielrechnungen, Passwörter von Testbenutzern. Zwei andere Scanner über die gesamte Historie, gitleaks und trufflehog, haben auch kein echtes Secret gefunden. Es ist also nichts durchgerutscht. Das weiß ich aber erst seit Dezember, und der grüne Haken hatte es mir vorher zu keinem Zeitpunkt gesagt.

Drei Dinge hätten mich stutzig machen können.

**Der Scan hat nie etwas gesagt.** 137 neue Zeichenketten, die wie Secrets aussehen, sind hindurchgelaufen, und nie musste jemand eine davon erklären. Ein Scanner, der in einer wachsenden Codebasis nie falschen Alarm gibt, ist nicht genau. Er ist aus.

**Die einzigen roten Läufe waren keine Funde.** Im Verlauf stehen 39 fehlgeschlagene Läufe, alle aus einer Nacht im Dezember. Kurz dachte ich, ich liege falsch. Sie waren nie gestartet: GitHub hatte die Jobs wegen eines Abrechnungsproblems abgelehnt. In sieben Monaten war das Einzige, was diesen Check rot gemacht hat, eine Rechnung.

**Ich hatte den Fall sogar vorgesehen.** Der Schritt hatte eine Fehlermeldung für neue Secrets und ein `exit 1`. Beides stand im Zweig für den Fall, dass die Baseline fehlt. Sie war da, also lief dieser Zweig nie.

## Das zweite Schloss war auch offen

Dasselbe Werkzeug war als Pre-Commit-Hook eingerichtet, dort mit dem richtigen Befehl. Auf der Projektseite hier stand, ein Credential müsse erst an diesem Hook vorbei.

Auf meinem eigenen Rechner war er nicht installiert. Die Konfiguration lag im Repository, `.git/hooks` war leer. Dazu war in der lokalen Git-Konfiguration `core.hooksPath` gesetzt, und dann weigert sich `pre-commit install`, überhaupt etwas zu installieren.

Es gab also zwei Prüfungen für dasselbe Risiko, beide im Repository, beide auf dieser Website beschrieben, und keine von beiden konnte einen Commit aufhalten.

## Welche Reparaturen blockieren

Für diesen Schritt gibt es mehrere Reparaturen, und manche sehen nur so aus. Ich habe sie an einem kleinen, erfundenen Repository mit detect-secrets 1.5.0 ausprobiert, in drei Zuständen: nichts geändert, ein bekanntes Testpasswort um eine Zeile verschoben, und die drei versteckten Secrets. Brauchbar ist ein Check, der bei den ersten beiden grün bleibt und beim dritten rot wird.

| Schritt in der Pipeline | Unverändert | Zeile verschoben | Secrets versteckt |
|---|---|---|---|
| `scan --baseline` | grün | grün | **grün** |
| `if ! scan --baseline …; then exit 1` | grün | grün | **grün** |
| `scan --baseline`, dann `audit --report` | grün | grün | **grün** |
| `detect-secrets-hook --baseline` ohne Dateinamen | grün | grün | **grün** |
| `scan --baseline`, dann `git diff --exit-code` | **rot** | rot | rot |
| `scan --baseline`, dann der Hook | **rot** | rot | rot |
| `git ls-files -z \| xargs -0 detect-secrets-hook …` | grün | **rot** (123) | rot (123) |
| `detect-secrets-hook … $(git ls-files)` | grün | **rot** (3) | rot (1) |

- **Die ersten vier können wegen eines Secrets nie fehlschlagen.** Das `if` wartet auf einen Exit-Code, der nur kommt, wenn das Werkzeug abstürzt. `audit --report` druckt einen Bericht und ist damit zufrieden. Der Hook ohne Dateinamen prüft keine Dateien.
- **Die nächsten beiden sind immer rot.** Jeder Scan schreibt einen neuen Zeitstempel in die Baseline. `git diff` findet also immer eine Änderung, und der Hook weigert sich, mit einer Baseline zu arbeiten, die ungestagte Änderungen hat. Ein Check, der immer rot ist, wird abgeschaltet, und dann ist man wieder in der ersten Gruppe.
- **Die letzten beiden blockieren, werden aber auch bei einer verschobenen Zeile rot.** Bei der zweiten lässt sich das beheben: Der Hook endet mit 3, wenn nichts neu ist und sich nur Zeilennummern verschoben haben. Hinter `xargs` wird aus jedem Fehler eine 123, die beiden Fälle lassen sich dann nicht mehr unterscheiden. Die Variante mit `xargs` steht im README, und für einen Commit auf dem eigenen Rechner ist sie in Ordnung.

Das läuft jetzt in Runnz, gekürzt:

```bash
mapfile -d '' files < <(git ls-files -z)
code=0
detect-secrets-hook --baseline .secrets.baseline "${files[@]}" || code=$?
if [ "$code" -eq 3 ]; then
  echo "::notice::Nichts Neues, nur Zeilennummern haben sich verschoben."
  exit 0
fi
exit "$code"
```

Bevor das live gehen konnte, mussten die 137 Funde sortiert werden. Die durchgesehenen Testdaten kamen in die Baseline. Für IBANs und USt-IDs gibt es jetzt ein Muster, das den Wert selbst ausnimmt und nicht die Zeile oder die Datei. Dass ein versteckter Schlüssel in derselben Zeile wie eine IBAN trotzdem auffällt, habe ich geprüft.

## Nicht nur meine Pipeline

Ich habe die Codesuche von GitHub nach öffentlichen Workflows gefragt, die `detect-secrets scan` mit `--baseline` aufrufen, und die Treffer mit einem Skript sortiert: **768 Jobs in 724 Repositories**. Die Frage war, was im Job wegen eines neuen Secrets rot werden könnte.

| Was der Job macht | Jobs | Repositories |
|---|---|---|
| Führt den Scan aus, sieht nach Prüfung aus, und danach kann nichts fehlschlagen | 201 | 193 |
| `if ! detect-secrets scan --baseline …`, ein Zweig, der nie läuft | 131 | 130 |
| Scan plus `audit --report` | 26 | 24 |
| Ausdrücklich nicht blockierend, mit `\|\| true` oder `continue-on-error` | 99 | 97 |

Die ersten drei Zeilen sind 358 Jobs, fast die Hälfte, die wie eine Schranke aussehen und keine sind. Die zweite Zeile ist fast vollständig ein einziger Schritt, von Projekt zu Projekt kopiert. Hängen geblieben sind bei mir die Namen: „Verify no secrets introduced", „fail on new secrets", und Skripte, die direkt nach dem Befehl „No new secrets detected" ausgeben, egal was er gefunden hat.

Die übrigen Jobs haben etwas, das durchaus funktionieren kann, zum Beispiel einen eigenen Vergleich zwischen alter und neuer Baseline. Ob das bei jedem wirklich so ist, habe ich nicht geprüft.

Eine Liste der Repositories veröffentliche ich nicht. Manche haben sicher einen zweiten Scanner oder GitHubs eigene Push Protection. Ein seltener Ausrutscher ist es aber nicht. So etwas passiert, wenn ein Befehl etwas anderes tut, als sein Name vermuten lässt, und der Check in beiden Fällen gleich aussieht.

## Den Check testen, nicht nur den Code

Ein Test, der nicht fehlschlagen kann, würde den meisten von uns im Code-Review auffallen. Ein Schritt in der Pipeline bekommt weniger Aufmerksamkeit, denn er ist grün, und grün wollen wir ja sehen. Die Prüfung, die mir gefehlt hat, dauert zwei Minuten:

1. **Einen Pull Request mit einem erfundenen Secret öffnen** und nachsehen, ob er rot wird. Dasselbe für jeden anderen Check, der etwas blockieren soll: ein fehlschlagender Test, ein verwundbares Paket, ein Typfehler. Der erfundene Wert muss zum Muster passen und darf niemandem gehören.
2. **Den Verlauf ansehen.** Ein Check, der monatelang nie rot war, wurde entweder nie gebraucht oder hat nie funktioniert. Von außen sieht beides gleich aus. War er rot, dann nachlesen, warum.
3. **Beide Richtungen ausprobieren.** Ein Check muss auch grün bleiben, wenn alles in Ordnung ist, sonst schaltet ihn jemand ab.
4. **Den Rechner prüfen, nicht das Repository.** `ls .git/hooks` zeigt, ob ein Hook installiert ist. Eine Konfigurationsdatei zeigt nur, dass es jemand vorhatte.
5. **Nach Änderungen an der Pipeline wiederholen.** Der Test beweist genau eine Fassung der Datei.

Bei Produktcode mache ich das ständig, bei der Pipeline, die ihn bewacht, hatte ich es nicht getan. Über [eine Regel, die nur ein Rat war, wo ich eine Schranke vermutet hatte](/blog/noticing-is-not-a-control), habe ich schon geschrieben. Das hier war nicht einmal ein Rat. Es war ein grüner Haken.

## Bekannte Lücken

- **Ein Secret, das zusammen mit einer neuen Baseline kommt, geht durch.** Ich habe es ausprobiert: Der Hook vergleicht mit der Datei aus demselben Pull Request. Dagegen hilft nur ein Mensch, der Änderungen an der Baseline liest, und das bin bei Runnz ich.
- **Der Hook sieht Dateien, nicht die Historie.** Ein Secret, das in einem Commit dazukommt und im nächsten verschwindet, geht ebenfalls durch und bleibt in der Historie. gitleaks über die Historie hat es im Versuch gefunden. In der Pipeline von Runnz läuft das noch nicht.
- **Der lokale Hook ist Disziplin.** Ob er installiert ist, sieht die Pipeline nicht.

## Umfang

Die versteckten Secrets waren erfunden und lagen nur in lokalen Kopien. Gepusht habe ich sie nicht: Der Versuch mit dem alten Befehl ist also derselbe Befehl auf demselben Code, aber kein Lauf bei GitHub. Die 452 Läufe stammen aus der Zeit vom 27. Mai bis zum 23. Dezember 2026. Die Zahlen zu anderen Repositories sind eine Momentaufnahme vom 22. Dezember: die Workflow-Dateien, die GitHubs Codesuche geliefert hat, per Skript sortiert, mit einer zufälligen Stichprobe zur Kontrolle. Private Repositories, wiederverwendbare Workflows und Skripte außerhalb der Workflow-Datei sind nicht dabei, ein einzelner Job kann also besser sein, als er aussieht. Runnz ist privat, deshalb ist der Code aus dem Repository zitiert.
