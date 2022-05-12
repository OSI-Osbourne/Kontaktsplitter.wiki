# Testkonzept und Dokumentation

In diesem Teil der Wiki wird sowohl auf die Unit-Tests sowie dessen Ausführung, als auch auf die UI-Tests / Frontend-Test eingegangen.

## CI/CD
Die Unit-Test werden im Repository automatisch bei jedem neuen Push ausgeführt.
Dabei wird automatisch ausgewertet, ob ein Test erfolgreich war oder ob welche Fehlgeschlagen sind. Sollte ein Test fehlschlagen, so wird dem Nutzer automatisch eine Mail gesendet, dass dieser sich um das Problem kümmern kann.

Ob ein Test nach einem Commit erfolgreich war oder fehlgeschlagen ist, lässt sich direkt am Commit erkennen. Sollte dieser einen grünen Haken besitzen, so waren die Tests erfolgreich. Bei einem Roten Kreuz sind sie fehlgeschlagen. Sollte der Test noch bei der Ausführung sein, so erscheint lediglich ein Kreis. Durch klick auf dieses Symbol lässt sich direkt zu der automatischen Protokollierung der Tests springen und diese näher betrachten.

Jegliche Tests, die durch Commits ausgelöst werden, lassen sich zusätzlich hier überblicken: https://github.com/OSI-Osbourne/Kontaktsplitter/actions/workflows/python-app.yml

## Unit-Test

## UI-Test / Frontend-Test


# Anhang: Dokumentation der Tests
## Unit-Tests


## UI-Test / Frontend-Test