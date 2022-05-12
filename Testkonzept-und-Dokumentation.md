# Testkonzept und Dokumentation

In diesem Teil der Wiki wird sowohl auf die Unit-Tests sowie deren Ausführung, als auch auf die UI-Tests / Frontend-Test eingegangen.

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
Die Frontend-Tests stellen die Funktionalität der GUI in Zusammenarbeit mit den Controllern fest. Sie sind manuell durchzuführen, nicht automatisch.
Für jeden Test ist neben der Durchführung ein erwarteter sowie ein tatsächlicher Ausgang zu definieren. Dabei muss die Durchführung und der erwartete Ausgang festgelegt werden bevor der Test ausgeführt wird. Ein Test gilt als erfolgreich, wenn der tatsächliche Ausgang dem erwarteten entspricht. In diesem Fall ist der Status auf "erfolgreich" zu setzen und der Test beendet.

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
<table border=0 cellpadding=0 cellspacing=0 width=465 style='border-collapse:
 collapse;table-layout:fixed;width:349pt'>
 <col width=96 style='mso-width-source:userset;mso-width-alt:3510;width:72pt'>
 <col class=xl6630242 width=369 style='mso-width-source:userset;mso-width-alt:
 13494;width:277pt'>
 <tr class=xl6530242 height=60 style='mso-height-source:userset;height:45.0pt'>
  <td colspan=2 height=60 class=xl7030242 width=465 style='border-right:1.0pt solid #CCCCCC;
  height:45.0pt;width:349pt'>Frontend Test 1: Titelliste erweitern</td>
 </tr>
 <tr height=21 style='height:15.75pt'>
  <td height=21 class=xl6930242 width=96 style='height:15.75pt;width:72pt'>Status:</td>
  <td class=xl6830242 width=369 style='border-top:none;border-left:none;
  width:277pt'>Erfolgreich</td>
 </tr>
 <tr height=61 style='height:45.75pt'>
  <td height=61 class=xl6730242 width=96 style='height:45.75pt;width:72pt'>Durchführung:</td>
  <td class=xl6830242 width=369 style='border-top:none;border-left:none;
  width:277pt'>Im Dialogfenster &quot;Titel bearbeiten&quot; eine neue Zeile
  mit Werten einfügen. Anschließend einen Namen eingeben und splitten.</td>
 </tr>
 <tr height=41 style='height:30.75pt'>
  <td height=41 class=xl6730242 width=96 style='height:30.75pt;width:72pt'>Erwarteter
  Ausgang:</td>
  <td class=xl6830242 width=369 style='border-top:none;border-left:none;
  width:277pt'>Neu eingefügter Titel wird erkannt und in das korrekte Textfeld
  eingetragen.</td>
 </tr>
 <tr height=41 style='height:30.75pt'>
  <td height=41 class=xl6730242 width=96 style='height:30.75pt;width:72pt'>Tatsächlicher
  Ausgang:</td>
  <td class=xl6830242 width=369 style='border-top:none;border-left:none;
  width:277pt'>Neuer Titel steht im Textfeld eingetragen.</td>
 </tr>
 <![if supportMisalignedColumns]>
 <tr height=0 style='display:none'>
  <td width=96 style='width:72pt'></td>
  <td width=369 style='width:277pt'></td>
 </tr>
 <![endif]>
</table>

<table border=0 cellpadding=0 cellspacing=0 width=465 style='border-collapse:
 collapse;table-layout:fixed;width:349pt'>
 <col width=96 style='mso-width-source:userset;mso-width-alt:3510;width:72pt'>
 <col class=xl66117 width=369 style='mso-width-source:userset;mso-width-alt:
 13494;width:277pt'>
 <tr class=xl65117 height=60 style='mso-height-source:userset;height:45.0pt'>
  <td colspan=2 height=60 class=xl70117 width=465 style='border-right:1.0pt solid #CCCCCC;
  height:45.0pt;width:349pt'>Frontend Test 2: Titelliste speichern</td>
 </tr>
 <tr height=21 style='height:15.75pt'>
  <td height=21 class=xl69117 width=96 style='height:15.75pt;width:72pt'>Status:</td>
  <td class=xl68117 width=369 style='border-top:none;border-left:none;
  width:277pt'>Erfolgreich</td>
 </tr>
 <tr height=61 style='height:45.75pt'>
  <td height=61 class=xl67117 width=96 style='height:45.75pt;width:72pt'>Durchführung:</td>
  <td class=xl68117 width=369 style='border-top:none;border-left:none;
  width:277pt'>Im Dialogfenster &quot;Titel bearbeiten&quot; eine neue Zeile
  mit Werten einfügen. Anschließend speichern und die Anwendung neustarten.</td>
 </tr>
 <tr height=41 style='height:30.75pt'>
  <td height=41 class=xl67117 width=96 style='height:30.75pt;width:72pt'>Erwarteter
  Ausgang:</td>
  <td class=xl68117 width=369 style='border-top:none;border-left:none;
  width:277pt'>Neu eingefügter Titel bleibt nach dem Neustart erhalten und
  steht in der Liste.</td>
 </tr>
 <tr height=41 style='height:30.75pt'>
  <td height=41 class=xl67117 width=96 style='height:30.75pt;width:72pt'>Tatsächlicher
  Ausgang:</td>
  <td class=xl68117 width=369 style='border-top:none;border-left:none;
  width:277pt'>Neuer Titel steht nach Neustart der Anwendung an gleicher
  Position wie zuvor.</td>
 </tr>
 <![if supportMisalignedColumns]>
 <tr height=0 style='display:none'>
  <td width=96 style='width:72pt'></td>
  <td width=369 style='width:277pt'></td>
 </tr>
 <![endif]>
</table>

<table border=0 cellpadding=0 cellspacing=0 width=465 style='border-collapse:
 collapse;table-layout:fixed;width:349pt'>
 <col width=96 style='mso-width-source:userset;mso-width-alt:3510;width:72pt'>
 <col class=xl661180 width=369 style='mso-width-source:userset;mso-width-alt:
 13494;width:277pt'>
 <tr class=xl651180 height=60 style='mso-height-source:userset;height:45.0pt'>
  <td colspan=2 height=60 class=xl701180 width=465 style='border-right:1.0pt solid #CCCCCC;
  height:45.0pt;width:349pt'>Frontend Test 3: Männliche Anreden erweitern</td>
 </tr>
 <tr height=21 style='height:15.75pt'>
  <td height=21 class=xl691180 width=96 style='height:15.75pt;width:72pt'>Status:</td>
  <td class=xl681180 width=369 style='border-top:none;border-left:none;
  width:277pt'>Erfolgreich</td>
 </tr>
 <tr height=61 style='height:45.75pt'>
  <td height=61 class=xl671180 width=96 style='height:45.75pt;width:72pt'>Durchführung:</td>
  <td class=xl681180 width=369 style='border-top:none;border-left:none;
  width:277pt'>Im Dialogfenster &quot;Männliche Anreden bearbeiten&quot; eine
  neue Zeile mit Werten einfügen. Anschließend einen Namen mit männlicher
  Anrede eingeben und splitten.</td>
 </tr>
 <tr height=41 style='height:30.75pt'>
  <td height=41 class=xl671180 width=96 style='height:30.75pt;width:72pt'>Erwarteter
  Ausgang:</td>
  <td class=xl681180 width=369 style='border-top:none;border-left:none;
  width:277pt'>Neu eingefügte Anrede wird erkannt und Geschlecht richtig
  gesetzt.</td>
 </tr>
 <tr height=41 style='height:30.75pt'>
  <td height=41 class=xl671180 width=96 style='height:30.75pt;width:72pt'>Tatsächlicher
  Ausgang:</td>
  <td class=xl681180 width=369 style='border-top:none;border-left:none;
  width:277pt'>Die Anrede der Eingabe wird erkannt und eingetragen. Außerdem
  wird das korrekte Geschlecht gesetzt.</td>
 </tr>
 <![if supportMisalignedColumns]>
 <tr height=0 style='display:none'>
  <td width=96 style='width:72pt'></td>
  <td width=369 style='width:277pt'></td>
 </tr>
 <![endif]>
</table>

<table border=0 cellpadding=0 cellspacing=0 width=465 style='border-collapse:
 collapse;table-layout:fixed;width:349pt'>
 <col width=96 style='mso-width-source:userset;mso-width-alt:3510;width:72pt'>
 <col class=xl662209 width=369 style='mso-width-source:userset;mso-width-alt:
 13494;width:277pt'>
 <tr class=xl652209 height=60 style='mso-height-source:userset;height:45.0pt'>
  <td colspan=2 height=60 class=xl702209 width=465 style='border-right:1.0pt solid #CCCCCC;
  height:45.0pt;width:349pt'>Frontend Test 4: Männliche Anreden speichern</td>
 </tr>
 <tr height=21 style='height:15.75pt'>
  <td height=21 class=xl692209 width=96 style='height:15.75pt;width:72pt'>Status:</td>
  <td class=xl682209 width=369 style='border-top:none;border-left:none;
  width:277pt'>Erfolgreich</td>
 </tr>
 <tr height=61 style='height:45.75pt'>
  <td height=61 class=xl672209 width=96 style='height:45.75pt;width:72pt'>Durchführung:</td>
  <td class=xl682209 width=369 style='border-top:none;border-left:none;
  width:277pt'>Im Dialogfenster &quot;Männliche Anreden bearbeiten&quot; eine
  neue Zeile mit Werten einfügen. Anschließend speichern und die Anwendung
  neustarten.</td>
 </tr>
 <tr height=41 style='height:30.75pt'>
  <td height=41 class=xl672209 width=96 style='height:30.75pt;width:72pt'>Erwarteter
  Ausgang:</td>
  <td class=xl682209 width=369 style='border-top:none;border-left:none;
  width:277pt'>Neu eingefügte Anrede bleibt nach dem Neustart erhalten und
  steht in der Liste.</td>
 </tr>
 <tr height=41 style='height:30.75pt'>
  <td height=41 class=xl672209 width=96 style='height:30.75pt;width:72pt'>Tatsächlicher
  Ausgang:</td>
  <td class=xl682209 width=369 style='border-top:none;border-left:none;
  width:277pt'>Neue Anrede steht nach Neustart der Anwendung wieder in der
  Liste männlicher Anreden.</td>
 </tr>
 <![if supportMisalignedColumns]>
 <tr height=0 style='display:none'>
  <td width=96 style='width:72pt'></td>
  <td width=369 style='width:277pt'></td>
 </tr>
 <![endif]>
</table>

<table border=0 cellpadding=0 cellspacing=0 width=465 style='border-collapse:
 collapse;table-layout:fixed;width:349pt'>
 <col width=96 style='mso-width-source:userset;mso-width-alt:3510;width:72pt'>
 <col class=xl663184 width=369 style='mso-width-source:userset;mso-width-alt:
 13494;width:277pt'>
 <tr class=xl653184 height=60 style='mso-height-source:userset;height:45.0pt'>
  <td colspan=2 height=60 class=xl703184 width=465 style='border-right:1.0pt solid #CCCCCC;
  height:45.0pt;width:349pt'>Frontend Test 5: Weibliche Anreden erweitern</td>
 </tr>
 <tr height=21 style='height:15.75pt'>
  <td height=21 class=xl693184 width=96 style='height:15.75pt;width:72pt'>Status:</td>
  <td class=xl683184 width=369 style='border-top:none;border-left:none;
  width:277pt'>Erfolgreich</td>
 </tr>
 <tr height=61 style='height:45.75pt'>
  <td height=61 class=xl673184 width=96 style='height:45.75pt;width:72pt'>Durchführung:</td>
  <td class=xl683184 width=369 style='border-top:none;border-left:none;
  width:277pt'>Im Dialogfenster &quot;Weibliche Anreden bearbeiten&quot; eine
  neue Zeile mit Werten einfügen. Anschließend einen Namen mit weiblicher
  Anrede eingeben und splitten.</td>
 </tr>
 <tr height=41 style='height:30.75pt'>
  <td height=41 class=xl673184 width=96 style='height:30.75pt;width:72pt'>Erwarteter
  Ausgang:</td>
  <td class=xl683184 width=369 style='border-top:none;border-left:none;
  width:277pt'>Neu eingefügte Anrede wird erkannt und das Geschlecht richtig
  gesetzt.</td>
 </tr>
 <tr height=41 style='height:30.75pt'>
  <td height=41 class=xl673184 width=96 style='height:30.75pt;width:72pt'>Tatsächlicher
  Ausgang:</td>
  <td class=xl683184 width=369 style='border-top:none;border-left:none;
  width:277pt'>Die Anrede der Eingabe wird erkannt und eingetragen. Außerdem
  wird das korrekte Geschlecht gesetzt.</td>
 </tr>
 <![if supportMisalignedColumns]>
 <tr height=0 style='display:none'>
  <td width=96 style='width:72pt'></td>
  <td width=369 style='width:277pt'></td>
 </tr>
 <![endif]>
</table>

<table border=0 cellpadding=0 cellspacing=0 width=465 style='border-collapse:
 collapse;table-layout:fixed;width:349pt'>
 <col width=96 style='mso-width-source:userset;mso-width-alt:3510;width:72pt'>
 <col class=xl6611778 width=369 style='mso-width-source:userset;mso-width-alt:
 13494;width:277pt'>
 <tr class=xl6511778 height=60 style='mso-height-source:userset;height:45.0pt'>
  <td colspan=2 height=60 class=xl7011778 width=465 style='border-right:1.0pt solid #CCCCCC;
  height:45.0pt;width:349pt'>Frontend Test 6: Weibliche Anreden speichern</td>
 </tr>
 <tr height=21 style='height:15.75pt'>
  <td height=21 class=xl6911778 width=96 style='height:15.75pt;width:72pt'>Status:</td>
  <td class=xl6811778 width=369 style='border-top:none;border-left:none;
  width:277pt'>Erfolgreich</td>
 </tr>
 <tr height=61 style='height:45.75pt'>
  <td height=61 class=xl6711778 width=96 style='height:45.75pt;width:72pt'>Durchführung:</td>
  <td class=xl6811778 width=369 style='border-top:none;border-left:none;
  width:277pt'>Im Dialogfenster &quot;Weibliche Anreden bearbeiten&quot; eine
  neue Zeile mit Werten einfügen. Anschließend speichern und die Anwendung
  neustarten.</td>
 </tr>
 <tr height=41 style='height:30.75pt'>
  <td height=41 class=xl6711778 width=96 style='height:30.75pt;width:72pt'>Erwarteter
  Ausgang:</td>
  <td class=xl6811778 width=369 style='border-top:none;border-left:none;
  width:277pt'>Neu eingefügte Anrede bleibt nach dem Neustart erhalten und ist
  in der Liste vorhanden.</td>
 </tr>
 <tr height=41 style='height:30.75pt'>
  <td height=41 class=xl6711778 width=96 style='height:30.75pt;width:72pt'>Tatsächlicher
  Ausgang:</td>
  <td class=xl6811778 width=369 style='border-top:none;border-left:none;
  width:277pt'>Neue Anrede steht nach einem Neustart der Anwendung wieder in
  der Liste weiblicher Anreden.</td>
 </tr>
 <![if supportMisalignedColumns]>
 <tr height=0 style='display:none'>
  <td width=96 style='width:72pt'></td>
  <td width=369 style='width:277pt'></td>
 </tr>
 <![endif]>
</table>

<table border=0 cellpadding=0 cellspacing=0 width=465 style='border-collapse:
 collapse;table-layout:fixed;width:349pt'>
 <col width=96 style='mso-width-source:userset;mso-width-alt:3510;width:72pt'>
 <col class=xl6612951 width=369 style='mso-width-source:userset;mso-width-alt:
 13494;width:277pt'>
 <tr class=xl6512951 height=60 style='mso-height-source:userset;height:45.0pt'>
  <td colspan=2 height=60 class=xl7012951 width=465 style='border-right:1.0pt solid #CCCCCC;
  height:45.0pt;width:349pt'>Frontend Test 7: Eintrag in Titelliste bearbeiten</td>
 </tr>
 <tr height=21 style='height:15.75pt'>
  <td height=21 class=xl6912951 width=96 style='height:15.75pt;width:72pt'>Status:</td>
  <td class=xl6812951 width=369 style='border-top:none;border-left:none;
  width:277pt'>Erfolgreich</td>
 </tr>
 <tr height=41 style='height:30.75pt'>
  <td height=41 class=xl6712951 width=96 style='height:30.75pt;width:72pt'>Durchführung:</td>
  <td class=xl6812951 width=369 style='border-top:none;border-left:none;
  width:277pt'>Im Dialogfenster &quot;Titel bearbeiten&quot; einen bestehenden
  Eintrag abändern und speichern.</td>
 </tr>
 <tr height=41 style='height:30.75pt'>
  <td height=41 class=xl6712951 width=96 style='height:30.75pt;width:72pt'>Erwarteter
  Ausgang:</td>
  <td class=xl6812951 width=369 style='border-top:none;border-left:none;
  width:277pt'>Der bearbeitete Eintrag wird im Hintergrund ohne Fehlermeldung
  gespeichert.</td>
 </tr>
 <tr height=41 style='height:30.75pt'>
  <td height=41 class=xl6712951 width=96 style='height:30.75pt;width:72pt'>Tatsächlicher
  Ausgang:</td>
  <td class=xl6812951 width=369 style='border-top:none;border-left:none;
  width:277pt'>Die Bearbeitung bleibt nach erneutem Öffnen des Dialogfensters
  erhalten.</td>
 </tr>
 <![if supportMisalignedColumns]>
 <tr height=0 style='display:none'>
  <td width=96 style='width:72pt'></td>
  <td width=369 style='width:277pt'></td>
 </tr>
 <![endif]>
</table>

<table border=0 cellpadding=0 cellspacing=0 width=465 style='border-collapse:
 collapse;table-layout:fixed;width:349pt'>
 <col width=96 style='mso-width-source:userset;mso-width-alt:3510;width:72pt'>
 <col class=xl6613986 width=369 style='mso-width-source:userset;mso-width-alt:
 13494;width:277pt'>
 <tr class=xl6513986 height=60 style='mso-height-source:userset;height:45.0pt'>
  <td colspan=2 height=60 class=xl7013986 width=465 style='border-right:1.0pt solid #CCCCCC;
  height:45.0pt;width:349pt'>Frontend Test 8: Eintrag in Männlicher
  Anredenliste bearbeiten</td>
 </tr>
 <tr height=21 style='height:15.75pt'>
  <td height=21 class=xl6913986 width=96 style='height:15.75pt;width:72pt'>Status:</td>
  <td class=xl6813986 width=369 style='border-top:none;border-left:none;
  width:277pt'>Erfolgreich</td>
 </tr>
 <tr height=41 style='height:30.75pt'>
  <td height=41 class=xl6713986 width=96 style='height:30.75pt;width:72pt'>Durchführung:</td>
  <td class=xl6813986 width=369 style='border-top:none;border-left:none;
  width:277pt'>Im Dialogfenster &quot;Männliche Anreden bearbeiten&quot; einen
  bestehenden Eintrag abändern und speichern.</td>
 </tr>
 <tr height=41 style='height:30.75pt'>
  <td height=41 class=xl6713986 width=96 style='height:30.75pt;width:72pt'>Erwarteter
  Ausgang:</td>
  <td class=xl6813986 width=369 style='border-top:none;border-left:none;
  width:277pt'>Der bearbeitete Eintrag wird im Hintergrund ohne Fehlermeldung
  gespeichert.</td>
 </tr>
 <tr height=41 style='height:30.75pt'>
  <td height=41 class=xl6713986 width=96 style='height:30.75pt;width:72pt'>Tatsächlicher
  Ausgang:</td>
  <td class=xl6813986 width=369 style='border-top:none;border-left:none;
  width:277pt'>Die Bearbeitung bleibt nach erneutem Öffnen des Dialogfensters
  erhalten.</td>
 </tr>
 <![if supportMisalignedColumns]>
 <tr height=0 style='display:none'>
  <td width=96 style='width:72pt'></td>
  <td width=369 style='width:277pt'></td>
 </tr>
 <![endif]>
</table>

<table border=0 cellpadding=0 cellspacing=0 width=465 style='border-collapse:
 collapse;table-layout:fixed;width:349pt'>
 <col width=96 style='mso-width-source:userset;mso-width-alt:3510;width:72pt'>
 <col class=xl6617307 width=369 style='mso-width-source:userset;mso-width-alt:
 13494;width:277pt'>
 <tr class=xl6517307 height=60 style='mso-height-source:userset;height:45.0pt'>
  <td colspan=2 height=60 class=xl7017307 width=465 style='border-right:1.0pt solid #CCCCCC;
  height:45.0pt;width:349pt'>Frontend Test 9: Eintrag in Weiblicher
  Anredenliste bearbeiten</td>
 </tr>
 <tr height=21 style='height:15.75pt'>
  <td height=21 class=xl6917307 width=96 style='height:15.75pt;width:72pt'>Status:</td>
  <td class=xl6817307 width=369 style='border-top:none;border-left:none;
  width:277pt'>Erfolgreich</td>
 </tr>
 <tr height=41 style='height:30.75pt'>
  <td height=41 class=xl6717307 width=96 style='height:30.75pt;width:72pt'>Durchführung:</td>
  <td class=xl6817307 width=369 style='border-top:none;border-left:none;
  width:277pt'>Im Dialogfenster &quot;Weibliche Anreden bearbeiten&quot; einen
  bestehenden Eintrag abändern und speichern.</td>
 </tr>
 <tr height=41 style='height:30.75pt'>
  <td height=41 class=xl6717307 width=96 style='height:30.75pt;width:72pt'>Erwarteter
  Ausgang:</td>
  <td class=xl6817307 width=369 style='border-top:none;border-left:none;
  width:277pt'>Der bearbeitete Eintrag wird im Hintergrund ohne Fehlermeldung
  gespeichert.</td>
 </tr>
 <tr height=41 style='height:30.75pt'>
  <td height=41 class=xl6717307 width=96 style='height:30.75pt;width:72pt'>Tatsächlicher
  Ausgang:</td>
  <td class=xl6817307 width=369 style='border-top:none;border-left:none;
  width:277pt'>Die Bearbeitung bleibt nach erneutem Öffnen des Dialogfensters
  erhalten.</td>
 </tr>
 <![if supportMisalignedColumns]>
 <tr height=0 style='display:none'>
  <td width=96 style='width:72pt'></td>
  <td width=369 style='width:277pt'></td>
 </tr>
 <![endif]>
</table>

<table border=0 cellpadding=0 cellspacing=0 width=465 style='border-collapse:
 collapse;table-layout:fixed;width:349pt'>
 <col width=96 style='mso-width-source:userset;mso-width-alt:3510;width:72pt'>
 <col class=xl6619454 width=369 style='mso-width-source:userset;mso-width-alt:
 13494;width:277pt'>
 <tr class=xl6519454 height=60 style='mso-height-source:userset;height:45.0pt'>
  <td colspan=2 height=60 class=xl7019454 width=465 style='border-right:1.0pt solid #CCCCCC;
  height:45.0pt;width:349pt'>Frontend Test 10: Eintrag in Titelliste löschen</td>
 </tr>
 <tr height=21 style='height:15.75pt'>
  <td height=21 class=xl6919454 width=96 style='height:15.75pt;width:72pt'>Status:</td>
  <td class=xl6819454 width=369 style='border-top:none;border-left:none;
  width:277pt'>Erfolgreich</td>
 </tr>
 <tr height=41 style='height:30.75pt'>
  <td height=41 class=xl6719454 width=96 style='height:30.75pt;width:72pt'>Durchführung:</td>
  <td class=xl6819454 width=369 style='border-top:none;border-left:none;
  width:277pt'>Im Dialogfenster &quot;Titel bearbeiten&quot; einen bestehenden
  Eintrag herauslöschen und speichern.</td>
 </tr>
 <tr height=41 style='height:30.75pt'>
  <td height=41 class=xl6719454 width=96 style='height:30.75pt;width:72pt'>Erwarteter
  Ausgang:</td>
  <td class=xl6819454 width=369 style='border-top:none;border-left:none;
  width:277pt'>Der gelöschte Eintrag wird im Hintergrund ohne Fehlermeldung
  entfernt.</td>
 </tr>
 <tr height=41 style='height:30.75pt'>
  <td height=41 class=xl6719454 width=96 style='height:30.75pt;width:72pt'>Tatsächlicher
  Ausgang:</td>
  <td class=xl6819454 width=369 style='border-top:none;border-left:none;
  width:277pt'>Der gelöschte Eintrag ist nach erneutem Öffnen des
  Dialogfensters nicht wieder vorhanden.</td>
 </tr>
 <![if supportMisalignedColumns]>
 <tr height=0 style='display:none'>
  <td width=96 style='width:72pt'></td>
  <td width=369 style='width:277pt'></td>
 </tr>
 <![endif]>
</table>

<table border=0 cellpadding=0 cellspacing=0 width=465 style='border-collapse:
 collapse;table-layout:fixed;width:349pt'>
 <col width=96 style='mso-width-source:userset;mso-width-alt:3510;width:72pt'>
 <col class=xl6620748 width=369 style='mso-width-source:userset;mso-width-alt:
 13494;width:277pt'>
 <tr class=xl6520748 height=60 style='mso-height-source:userset;height:45.0pt'>
  <td colspan=2 height=60 class=xl7020748 width=465 style='border-right:1.0pt solid #CCCCCC;
  height:45.0pt;width:349pt'>Frontend Test 11: Eintrag in Männlicher
  Anredenliste löschen</td>
 </tr>
 <tr height=21 style='height:15.75pt'>
  <td height=21 class=xl6920748 width=96 style='height:15.75pt;width:72pt'>Status:</td>
  <td class=xl6820748 width=369 style='border-top:none;border-left:none;
  width:277pt'>Erfolgreich</td>
 </tr>
 <tr height=41 style='height:30.75pt'>
  <td height=41 class=xl6720748 width=96 style='height:30.75pt;width:72pt'>Durchführung:</td>
  <td class=xl6820748 width=369 style='border-top:none;border-left:none;
  width:277pt'>Im Dialogfenster &quot;Männliche Anreden bearbeiten&quot; einen
  bestehenden Eintrag herauslöschen und speichern.</td>
 </tr>
 <tr height=41 style='height:30.75pt'>
  <td height=41 class=xl6720748 width=96 style='height:30.75pt;width:72pt'>Erwarteter
  Ausgang:</td>
  <td class=xl6820748 width=369 style='border-top:none;border-left:none;
  width:277pt'>Der gelöschte Eintrag wird im Hintergrund ohne Fehlermeldung
  entfernt.</td>
 </tr>
 <tr height=41 style='height:30.75pt'>
  <td height=41 class=xl6720748 width=96 style='height:30.75pt;width:72pt'>Tatsächlicher
  Ausgang:</td>
  <td class=xl6820748 width=369 style='border-top:none;border-left:none;
  width:277pt'>Der gelöschte Eintrag ist nach erneutem Öffnen des
  Dialogfensters nicht wieder vorhanden.</td>
 </tr>
 <![if supportMisalignedColumns]>
 <tr height=0 style='display:none'>
  <td width=96 style='width:72pt'></td>
  <td width=369 style='width:277pt'></td>
 </tr>
 <![endif]>
</table>

<table border=0 cellpadding=0 cellspacing=0 width=465 style='border-collapse:
 collapse;table-layout:fixed;width:349pt'>
 <col width=96 style='mso-width-source:userset;mso-width-alt:3510;width:72pt'>
 <col class=xl6622247 width=369 style='mso-width-source:userset;mso-width-alt:
 13494;width:277pt'>
 <tr class=xl6522247 height=60 style='mso-height-source:userset;height:45.0pt'>
  <td colspan=2 height=60 class=xl7022247 width=465 style='border-right:1.0pt solid #CCCCCC;
  height:45.0pt;width:349pt'>Frontend Test 12: Eintrag in Weiblicher
  Anredenliste löschen</td>
 </tr>
 <tr height=21 style='height:15.75pt'>
  <td height=21 class=xl6922247 width=96 style='height:15.75pt;width:72pt'>Status:</td>
  <td class=xl6822247 width=369 style='border-top:none;border-left:none;
  width:277pt'>Erfolgreich</td>
 </tr>
 <tr height=41 style='height:30.75pt'>
  <td height=41 class=xl6722247 width=96 style='height:30.75pt;width:72pt'>Durchführung:</td>
  <td class=xl6822247 width=369 style='border-top:none;border-left:none;
  width:277pt'>Im Dialogfenster &quot;Weibliche Anreden bearbeiten&quot; einen
  bestehenden Eintrag herauslöschen und speichern.</td>
 </tr>
 <tr height=41 style='height:30.75pt'>
  <td height=41 class=xl6722247 width=96 style='height:30.75pt;width:72pt'>Erwarteter
  Ausgang:</td>
  <td class=xl6822247 width=369 style='border-top:none;border-left:none;
  width:277pt'>Der gelöschte Eintrag wird im Hintergrund ohne Fehlermeldung
  entfernt.</td>
 </tr>
 <tr height=41 style='height:30.75pt'>
  <td height=41 class=xl6722247 width=96 style='height:30.75pt;width:72pt'>Tatsächlicher
  Ausgang:</td>
  <td class=xl6822247 width=369 style='border-top:none;border-left:none;
  width:277pt'>Der gelöschte Eintrag ist nach erneutem Öffnen des
  Dialogfensters nicht wieder vorhanden.</td>
 </tr>
 <![if supportMisalignedColumns]>
 <tr height=0 style='display:none'>
  <td width=96 style='width:72pt'></td>
  <td width=369 style='width:277pt'></td>
 </tr>
 <![endif]>
</table>

<table border=0 cellpadding=0 cellspacing=0 width=465 style='border-collapse:
 collapse;table-layout:fixed;width:349pt'>
 <col width=96 style='mso-width-source:userset;mso-width-alt:3510;width:72pt'>
 <col class=xl6623364 width=369 style='mso-width-source:userset;mso-width-alt:
 13494;width:277pt'>
 <tr class=xl6523364 height=60 style='mso-height-source:userset;height:45.0pt'>
  <td colspan=2 height=60 class=xl7023364 width=465 style='border-right:1.0pt solid #CCCCCC;
  height:45.0pt;width:349pt'>Frontend Test 13: Textfelder manuell bearbeiten</td>
 </tr>
 <tr height=21 style='height:15.75pt'>
  <td height=21 class=xl6923364 width=96 style='height:15.75pt;width:72pt'>Status:</td>
  <td class=xl6823364 width=369 style='border-top:none;border-left:none;
  width:277pt'>Erfolgreich</td>
 </tr>
 <tr height=41 style='height:30.75pt'>
  <td height=41 class=xl6723364 width=96 style='height:30.75pt;width:72pt'>Durchführung:</td>
  <td class=xl6823364 width=369 style='border-top:none;border-left:none;
  width:277pt'>Inhalt eines oder mehrerer Textfelder der Namensteile manuell
  bearbeiten und eine Briefanrede generieren.</td>
 </tr>
 <tr height=41 style='height:30.75pt'>
  <td height=41 class=xl6723364 width=96 style='height:30.75pt;width:72pt'>Erwarteter
  Ausgang:</td>
  <td class=xl6823364 width=369 style='border-top:none;border-left:none;
  width:277pt'>Die Briefanrede wird mit den geänderten Werten generiert.</td>
 </tr>
 <tr height=41 style='height:30.75pt'>
  <td height=41 class=xl6723364 width=96 style='height:30.75pt;width:72pt'>Tatsächlicher
  Ausgang:</td>
  <td class=xl6823364 width=369 style='border-top:none;border-left:none;
  width:277pt'>Die generierte Briefanrede enthält alle Namensteile, inklusive
  der manuell geänderten.</td>
 </tr>
 <![if supportMisalignedColumns]>
 <tr height=0 style='display:none'>
  <td width=96 style='width:72pt'></td>
  <td width=369 style='width:277pt'></td>
 </tr>
 <![endif]>
</table>

<table border=0 cellpadding=0 cellspacing=0 width=465 style='border-collapse:
 collapse;table-layout:fixed;width:349pt'>
 <col width=96 style='mso-width-source:userset;mso-width-alt:3510;width:72pt'>
 <col class=xl6624196 width=369 style='mso-width-source:userset;mso-width-alt:
 13494;width:277pt'>
 <tr class=xl6524196 height=60 style='mso-height-source:userset;height:45.0pt'>
  <td colspan=2 height=60 class=xl7024196 width=465 style='border-right:1.0pt solid #CCCCCC;
  height:45.0pt;width:349pt'>Frontend Test 14: Briefanrede in verschiedenen
  Sprachen generieren</td>
 </tr>
 <tr height=21 style='height:15.75pt'>
  <td height=21 class=xl6924196 width=96 style='height:15.75pt;width:72pt'>Status:</td>
  <td class=xl6824196 width=369 style='border-top:none;border-left:none;
  width:277pt'>Erfolgreich</td>
 </tr>
 <tr height=61 style='height:45.75pt'>
  <td height=61 class=xl6724196 width=96 style='height:45.75pt;width:72pt'>Durchführung:</td>
  <td class=xl6824196 width=369 style='border-top:none;border-left:none;
  width:277pt'>Briefanrede basierend auf gesplittenen Namen in verschiedenen
  Sprachen generieren ohne Eingabe abzuändern.</td>
 </tr>
 <tr height=41 style='height:30.75pt'>
  <td height=41 class=xl6724196 width=96 style='height:30.75pt;width:72pt'>Erwarteter
  Ausgang:</td>
  <td class=xl6824196 width=369 style='border-top:none;border-left:none;
  width:277pt'>Die Briefanrede wird in der jeweils ausgewählten Sprache
  dynamisch abgeändert generiert.</td>
 </tr>
 <tr height=41 style='height:30.75pt'>
  <td height=41 class=xl6724196 width=96 style='height:30.75pt;width:72pt'>Tatsächlicher
  Ausgang:</td>
  <td class=xl6824196 width=369 style='border-top:none;border-left:none;
  width:277pt'>Briefanrede wird bei gleicher Eingabe in unterschiedlichen
  Sprachen generiert.</td>
 </tr>
 <![if supportMisalignedColumns]>
 <tr height=0 style='display:none'>
  <td width=96 style='width:72pt'></td>
  <td width=369 style='width:277pt'></td>
 </tr>
 <![endif]>
</table>