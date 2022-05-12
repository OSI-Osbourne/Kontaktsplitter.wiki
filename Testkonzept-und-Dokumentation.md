# Testkonzept und Dokumentation

In diesem Teil der Wiki wird sowohl auf die Unit-Tests sowie dessen Ausführung, als auch auf die UI-Tests / Frontend-Test eingegangen.

## CI/CD
Die Unit-Test werden im Repository automatisch bei jedem neuen Push ausgeführt.
Dabei wird automatisch ausgewertet, ob ein Test erfolgreich war oder ob welche Fehlgeschlagen sind. Sollte ein Test fehlschlagen, so wird dem Nutzer automatisch eine Mail gesendet, dass dieser sich um das Problem kümmern kann.

Ob ein Test nach einem Commit erfolgreich war oder fehlgeschlagen ist, lässt sich direkt am Commit erkennen. Sollte dieser einen grünen Haken besitzen, so waren die Tests erfolgreich. Bei einem Roten Kreuz sind sie fehlgeschlagen. Sollte der Test noch bei der Ausführung sein, so erscheint lediglich ein Kreis. Durch klick auf dieses Symbol lässt sich direkt zu der automatischen Protokollierung der Tests springen und diese näher betrachten.

Jegliche Tests, die durch Commits ausgelöst werden, lassen sich zusätzlich hier überblicken: https://github.com/OSI-Osbourne/Kontaktsplitter/actions/workflows/python-app.yml

## Unit-Test

Unit Tests sind sogenannte White Box Tests, das heißt das "Innere" des getesteten Codes ist bekannt und wird gezielt getestet. Deshalb ist auch jeder Entwickler für Unit Tests seines eigenen Codes verantwortlich. Es sollen möglichst alle nichttriviale Methoden und Funktionalitäten jeder Klasse getestet werden. 
Die Unit-Tests werden wie bereits erwähnt automatisch bei jedem Commit automatisch ausgeführt.
Für die Tests wird dabei das Python Package unittest genutzt, was ein Unit testing framework inspiriert bei JUnit bietet.

## UI-Test / Frontend-Test



# Anhang: Dokumentation der Tests
## Unit-Tests
| Eingabe                                                       | Vorname (erwartet) | Nachname (erwartet)        | Name_Extra (erwartet) | Geschlecht (erwartet) | Anrede (erwartet) | Titel (erwartet)                      | Status  |
|---------------------------------------------------------------|--------------------|----------------------------|-----------------------|-----------------------|-------------------|---------------------------------------|---------|
| Frau Sandra Berger                                            | Sandra             | Berger                     | -                     | weiblich              | Frau              | None                                  | &check; |
| Herr Dr. Sandro Gutmensch                                     | Sandro             | Gutmensch                  | -                     | männlich              | Herr              | Dr.                                   | &check; |
| Professor Heinreich Freiherr vom Wald                         | Heinreich          | Wald                       | Freiherr vom          | -                     | -                 | Professor                             | &check; |
| Mrs. Doreen Faber                                             | Doreen             | Faber                      | -                     | weiblich              | Mrs.              | -                                     | &check; |
| Mme. Charlotte Noir                                           | Charlotte          | Noir                       | -                     | weiblich              | Mme.              | -                                     | &check; |
| Estobar y Gonzales                                            | y                  | Gonzales                   | -                     | -                     | -                 | -                                     | &check; |
| Frau Prof. Dr. rer. nat. Maria von Leuthäuser-Schnarrenberger | Maria              | Leuthäuser-Schnarrenberger | von                   | weiblich              | Frau              | Prof. Dr. rer. nat.                   | &check; |
| Herr Dipl. Ing. Max von Müller                                | Max                | Müller                     | von                   | männlich              | Herr              | Dipl. Ing.                            | &check; |
| Dr. Russwurm, Winfried                                        | Winfried           | Russwurm                   | -                     | -                     | -                 | Dr.                                   | &check; |
| Dr. von Russwurm, Winfried                                    | Winfried           | Russwurm                   | von                   | -                     | -                 | Dr.                                   | &check; |
| Herr Dr.-Ing. Dr. rer. nat. Dr. h.c. mult. Paul Steffens      | Paul               | Steffens                   | -                     | männlich              | Herr              | Dr.-Ing. Dr. rer. nat. Dr. h.c. mult. | &check; |

## UI-Test / Frontend-Test
