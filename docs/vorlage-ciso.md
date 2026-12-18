# Vorlage CISO: Pilot Workshop-Plattform

Dec 18, 2026 · @Moritz Engelbrecht

## Anliegen

Diese Vorlage bereitet unseren Termin vor. Du kennst die IT-Bootcamps in Grundzügen; hier steht, wie sie technisch liefen, was wir daraus bauen wollen und welche Fragen ich mit dir klären möchte. Eine Entscheidung vorab brauche ich nicht.

Das Vorhaben ist ein System für den ganzen Workshop, von der Entscheidung bis zur Abrechnung. Talent Acquisition plant darin statt in Planner und Excel, Referenten legen ihren Workshop an, Studierende arbeiten am Stichtag in einer Umgebung im Browser. Das betrifft auch deinen Cybersecurity-Workshop. Gebaut ist davon noch nichts.

## Die bisherigen Workshops

Das IT-Bootcamp lief dreimal in einer eigenen, extern gehosteten Arbeitsumgebung und hat technisch funktioniert. Der Aufbau war mit Amit Kumar (Head of IT & BRM DACH) abgestimmt; Cybersecurity hat ihn nicht formal geprüft. Deshalb lege ich ihn hier offen.

| Punkt | So liefen die Workshops |
| --- | --- |
| Inhalt | „Vibe Coding am Schadenfall“: Gruppen bauen eine Schadensabwicklung als Mockup |
| Daten | Ausschließlich erfundene Schadenakten und Verträge |
| Hosting | Ein angemieteter Server bei Hetzner Cloud unter eigener Domain, ohne Verbindung ins Firmennetz |
| Arbeitsumgebung | Je Gruppe ein abgeschotteter Container mit VS Code im Browser |
| Zugang | Ein Passwort je Gruppe; im System gaben die Teilnehmenden nur ihren Vornamen an |
| KI | Claude Code über die externe API von Anthropic; angemeldet war der Server, die Teilnehmenden hatten keine eigenen Konten oder Schlüssel |
| Quellcode | Ein privates Repository auf GitHub |
| Verwaltung | Zugriff der Workshop-Leitung auf den Server per SSH |

## Was sich mit der Plattform ändert

Aus dem Aufbau für einen Workshop wird ein dauerhaftes System mit zwei getrennten Bereichen: der Planung für das Team und der Arbeitsumgebung für die Studierenden. Die Spalte „Plattform“ ist Planung.

| Thema | Bisher | Plattform |
| --- | --- | --- |
| Zweck | Arbeitsumgebung für das IT-Bootcamp | Ganzer Workshop von der Entscheidung bis zur Abrechnung |
| Planung | Planner, Excel, Mail | Ein Vorgang je Workshop: Partner, Thema, Abstract, Raum, Termin, Catering, Betreuung, Kosten |
| Betrieb | Server je Workshop | Dauerhaft, mit Lastspitze am Workshop-Tag |
| Nutzer | Studierende und Workshop-Leitung | Zusätzlich das Team Talent Acquisition und alle Referenten |
| Gleichzeitig | Wenige Gruppen | Bis zu 40 Personen |
| Zugang | Passwort je Gruppe, nur Vorname | Anmeldelink an den Vorstand des Kooperationspartners, Selbsteintragung mit Name und E-Mail |
| Workshops | Ein Entwicklungs-Workshop | Alle Formate: Entwicklung, Cybersecurity, Akquise-Training, Konzeptarbeit |
| Werkzeuge | VS Code und Terminal | Je Workshop: quelloffenes Office im Browser für Tabellen und Folien, bei Bedarf Entwicklungsumgebung |
| KI | Externe API | Externe API, dazu möglichst die Firmen-KI; lokale Modelle als Rückfallebene |
| Hosting | Hetzner | Offen: Konzern-Infrastruktur, AWS oder Hetzner |
| Weiterentwicklung | SSH | Entwicklungsterminal im Browser |
| Reise, Arbeitszeit, Belege | Bestandssysteme | Bleiben dort; die Plattform hält nur Status, Link und eine Kostenübersicht |

## Daten und Schutzbedarf

Personenbezogen sind die Kontodaten und Nutzungsprotokolle der Studierenden sowie die Kontakte in der Planung. Planung und Arbeitsumgebung sind getrennte Bereiche, Studierende kommen technisch nicht an Planungsdaten. Der Schutzbedarf ist meine Einschätzung; deine Einordnung ist eine der Fragen für den Termin.

| Datenart | Inhalt | Schutzbedarf | Umgang |
| --- | --- | --- | --- |
| Planungsdaten | Ansprechpersonen der Partner, Termine, Zuständige im Team, geplante und tatsächliche Kosten | personenbezogen, intern | Nur im Planungsbereich, Zugriff nur für Talent Acquisition |
| Kontodaten der Studierenden | Name, E-Mail-Adresse | personenbezogen | Einwilligung bei der Eintragung, Löschung 30 Tage nach dem Workshop |
| Nutzungsprotokolle | Anmeldezeiten, Fortschritt im Workshop | personenbezogen | Nur für den Betrieb des Workshops, keine Auswertung fürs Recruiting |
| Arbeitsergebnisse | Code, Tabellen, Folien und Texte zu erfundenen Fällen | gering | Download am Ende, danach Löschung |
| KI-Anfragen | Freie Eingaben der Teilnehmenden; Entwürfe für Abstract und Agenda | gering bis intern | Arbeitsumgebung: Hinweis, keine persönlichen Daten einzugeben. Planung: Weg je nach Datenklasse |
| Workshop-Material | Folien, Aufgaben, Musterfälle | intern, erfunden | Liegt im Repository und im Bereich der Referenten |

Nicht verarbeitet werden Kunden- und Vertragsdaten, Daten aus HR-, Reise- oder Zeiterfassungssystemen und Zugangsdaten von Firmenkonten.

## Geplante Schutzmaßnahmen

Die Plattform läuft getrennt vom Firmennetz, und jede Person arbeitet in einer abgeschotteten Umgebung. Im Einzelnen ist geplant:

- **Netz:** Keine Verbindung ins Firmennetz. Zugriff nur verschlüsselt über den Browser. Ausgehende Verbindungen aus den Arbeitsumgebungen sind auf eine feste Liste beschränkt.
- **Trennung:** Je Person eine eigene Umgebung. Niemand sieht Daten anderer außerhalb der eigenen Gruppe.
- **Konten und Rollen:** Getrennte Rollen für Teilnehmende, Referenten, Talent Acquisition und Projektleitung. Verwaltende Konten mit zweitem Faktor.
- **KI-Zugang:** Der Schlüssel zur externen API liegt nur in der zentralen Schaltstelle, nie in den Umgebungen der Teilnehmenden. Kontingent je Person und Workshop.
- **Entwicklungsterminal:** Zugriff im Browser nur für die Projektleitung, mit zweitem Faktor und Protokoll.
- **Sicherung und Protokolle:** Verschlüsselte Sicherung, Protokoll der Anmeldungen und Verwaltungszugriffe.
- **Abbau:** Umgebungen werden nach dem Workshop abgebaut, Konten nach der Frist gelöscht, mit Nachweis.
- **Prüfung vor dem Start:** Lasttest mit 40 Umgebungen und eine Sicherheitsprüfung nach deiner Vorgabe.

## Fragen für den Termin

Zehn Fragen möchte ich mit dir durchgehen. Die Spalte rechts ist mein Ausgangspunkt, keine Festlegung.

| Nr. | Frage | Mein Ausgangspunkt |
| --- | --- | --- |
| 1 | Wie ordnest du den bisherigen Aufbau ein, und ist dazu nachträglich etwas zu tun? | Offen |
| 2 | Unter welchen Bedingungen dürfen externe Studierende dauerhaft auf eine von uns betriebene Plattform außerhalb des Firmennetzes? | Getrennt vom Firmennetz, nur erfundene Daten |
| 3 | Dürfen Planungsdaten auf derselben Plattform liegen, wenn der Bereich getrennt ist? | Ja, als getrennter Bereich; alternativ Planung auf Konzern-Infrastruktur |
| 4 | Welches Hosting kommt in Frage: Konzern-Infrastruktur, AWS oder Hetzner? | AWS, falls ein Rahmenvertrag nutzbar ist; sonst Hetzner |
| 5 | Welche Daten dürfen an eine externe KI-API, welche nur an die Firmen-KI oder an lokale Modelle? | Erfundene Workshop-Daten extern, Planungsdaten intern |
| 6 | Lässt sich die Firmen-KI anbinden, und wer entscheidet das? | Anbinden, wenn eine Schnittstelle besteht |
| 7 | Welche Einwilligung und Löschfrist gelten für die Selbsteintragung mit Name und E-Mail? | Einwilligung bei der Eintragung, Löschung nach 30 Tagen |
| 8 | Ist ein Entwicklungsterminal im Browser mit Zugriff auf den Server zulässig? | Nur Projektleitung, zweiter Faktor, protokolliert |
| 9 | Was braucht dein Cybersecurity-Workshop an Abschottung, und welche Prüfungen verlangst du vor dem Dauerbetrieb? | Eigene virtuelle Maschinen für diesen Workshop; Prüfung der Konfiguration und Penetrationstest |
| 10 | Wie läuft der Weg über Procurement und Cybersecurity, und wie lange dauert er? | Offen |

## Nächste Schritte

- [ ] Termin mit Martin zu den zehn Fragen
- [ ] Klärung mit Procurement nach dem Termin
- [ ] Festlegung von Hosting und KI-Zugang, danach Start der Umsetzung

Der vollständige Projektentwurf mit Scope, Bausteinen und Fahrplan liegt separat vor.
