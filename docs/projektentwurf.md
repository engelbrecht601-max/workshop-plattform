# Workshop-Plattform: Projektentwurf

Stand: 18.12.2026 · Entwurf v0.6 · Arbeitstitel

Ein System für den ganzen Workshop, von der Entscheidung bis zur Abrechnung. Talent Acquisition plant darin, Referenten legen ihren Workshop an, Studierende arbeiten am Stichtag in einer fertigen Umgebung im Browser. KI unterstützt auf jeder Stufe. Dass wir externe Workshops in einer eigenen Arbeitsumgebung ausrichten können, ist mit drei durchgeführten IT-Bootcamps belegt.

## Das Problem

Die Planung eines Workshops beginnt rund ein halbes Jahr vorher und besteht aus vielen kleinen Abstimmungen. Die Informationen dazu liegen verteilt in Planner-Boards und Excel-Dateien, die Abrechnung eingeschlossen. Es gibt keinen Ort, an dem der Stand eines Workshops vollständig steht.

Dazu braucht jeder Workshop seine eigene Arbeitsumgebung: Entwicklung, Akquise-Training, Cybersecurity und Konzeptarbeit zur Regulatorik stellen ganz unterschiedliche Anforderungen.

## Die Prozesskette

Die Plattform bildet diese acht Schritte in einem Vorgang je Workshop ab.

| Nr. | Schritt | Wer | Auf der Plattform |
|---|---|---|---|
| 1 | Entscheidung für einen Workshop mit einem Kooperationspartner | Talent Acquisition | Vorgang anlegen: Partner, Ansprechperson, Zeitraum |
| 2 | Thema festlegen | Talent Acquisition, Partner | Thema und Format aus dem Katalog der Workshops wählen |
| 3 | Abstract für die Ausschreibung | Talent Acquisition | KI entwirft den Abstract, der Partner erhält ihn zusammen mit dem Anmeldelink |
| 4 | Anmeldung der Studierenden | Studierende | Selbsteintragung über den Link, Platzzahl und Warteliste |
| 5 | Raum, Termin, Catering, Betreuung, Reise | Talent Acquisition | Checkliste mit Zuständigen, Fristen und Status; Reise und Arbeitszeit als Link ins Bestandssystem |
| 6 | Workshop anlegen | Referenten | Eigener Zugang: Material, Aufgaben, Werkzeuge und Regeln des Workshops festlegen |
| 7 | Durchführung am Stichtag | Studierende, Referenten | Arbeitsumgebung im Browser mit den Werkzeugen des Workshops und KI; Live-Sicht für Referenten |
| 8 | Abschluss | Talent Acquisition | Kostenübersicht, Ergebnisse sichern, Umgebungen abbauen, Daten löschen |

## Nutzen je Rolle

**Talent Acquisition**

Heute: ein halbes Jahr Vorlauf, Stand verteilt über Planner, Excel und Mail.

Ein Vorgang je Workshop mit allem, was anfällt. Jeder sieht, was offen ist und wer dran ist. KI entwirft Abstract, Agenda und Nachbereitung.

**Referenten**

Heute: Material und Umgebung entstehen je Workshop neu.

Ein eigener Zugang, in dem der Workshop angelegt wird. Einmal gebaut, ist er für den nächsten Termin wiederverwendbar.

**Studierende · bis 40 gleichzeitig**

Heute: Umgebung nur für das IT-Bootcamp.

Eine Umgebung für jede Art von Workshop: Tabellen und Folien, KI-Unterstützung und, wo es passt, eigene Apps bauen.

**Projektleitung**

Heute: Entwicklung nur über Claude Code.

Eigenes Cockpit im Browser mit Entwicklungsterminal zum Steuern und Weiterentwickeln.

## Scope

**Drin**

- Planung je Workshop über die ganze Prozesskette, als Ersatz für Planner und Excel
- Abstract und Anmeldelink für den Kooperationspartner, Selbsteintragung der Studierenden
- Zugang für Referenten zum Anlegen ihres Workshops
- Arbeitsumgebung im Browser: Tabellen, Folien, Dokumente, KI und bei Bedarf Entwicklung
- Kostenübersicht je Workshop mit Export
- KI auf jeder Stufe: als Unterstützung oder mit eigenen Aufgaben, je nach Workshop

**Nicht drin in der ersten Version**

- Schnittstellen zu Reisebuchung, Zeiterfassung und HR-Systemen (nur Status und Link)
- Buchhaltung und Belege (bleiben in den Bestandssystemen)
- Bewerbermanagement und Auswertung der Studierenden fürs Recruiting
- Originales Microsoft Office für Externe

## Bausteine

Die Plattform besteht aus zwei getrennten Bereichen: der Planung für das Team und der Arbeitsumgebung für die Studierenden. Externe kommen technisch nie an Planungsdaten. Selbst gebaut wird nur, was uns ausmacht; alles andere sind fertige, überwiegend quelloffene Bausteine.

| Bereich | Baustein | Aufgabe | Bauweise |
|---|---|---|---|
| Planung | Workshop-Vorgang | Prozesskette, Checkliste, Zuständige, Fristen, Kostenübersicht | Eigenbau |
| Planung | Katalog der Workshops | Themen und Formate mit Abstract, Dauer und Bedarf | Eigenbau |
| Beide | Portal | Einstieg mit Ansichten je Rolle | Eigenbau |
| Beide | Anmeldung | Konten, Rollen, Anmeldelink, Selbsteintragung | fertig, z. B. Keycloak |
| Beide | KI-Schaltstelle | Leitet Anfragen je nach Datenklasse an externe API, Firmen-KI oder lokales Modell; Kontingente | fertig, z. B. LiteLLM |
| Arbeitsumgebung | Workshop-Profil | Material, Aufgaben, Werkzeuge und Regeln eines Workshops | Eigenbau |
| Arbeitsumgebung | Office im Browser | Tabellen, Folien und Dokumente; liest und schreibt Excel- und PowerPoint-Dateien | fertig, z. B. Collabora oder OnlyOffice |
| Arbeitsumgebung | Entwicklungsumgebung | Editor und Terminal je Person, für Workshops mit App-Bau | fertig, aus dem IT-Bootcamp vorhanden |
| Betrieb | Cockpit | Browser-IDE mit Terminal für die Weiterentwicklung | fertig |
| Betrieb | Überwachung und Sicherung | Protokolle, Sicherung, Abbau | fertig |

## Das Workshop-Profil

Jeder Workshop legt in einem Profil fest, welche Werkzeuge die Studierenden sehen und was die KI tun darf. Die Zuordnung ist ein Vorschlag zur Abstimmung mit den Referenten.

| Workshop | Tabellen und Folien | KI | Entwicklung | Gruppenarbeit | Live-Sicht Referent |
|---|---|---|---|---|---|
| Vibe Coding am Schadenfall | nein | übernimmt Aufgaben, baut Code | ja | gemeinsamer Stand | Fortschritt, festgefahren, Zurücksetzen |
| Cybersecurity | je Aufgabe | unterstützt | ja, stärker abgeschottet | je Aufgabe | Fortschritt, Zurücksetzen |
| Requirements Engineering | ja | als Fachperson im Interview | nein | gemeinsames Dokument | Fortschritt, Abgaben |
| Gen AI Business Transformation | ja | unterstützt und übernimmt Aufgaben | nein | gemeinsame Folien | Fortschritt, Abgaben |
| Consultative Selling, Akquise-Training | ja | als Gesprächspartner | nein | je Aufgabe | Fortschritt |
| Digitaler Euro, Regulatorik | ja | unterstützt | nein | gemeinsame Folien | Fortschritt, Abgaben |

## Getroffene Entscheidungen

| Thema | Entscheidung | Status |
|---|---|---|
| Ausgangslage | Proof of Concept liegt vor: drei IT-Bootcamps in einer eigenen, extern gehosteten Arbeitsumgebung | belegt |
| Erster Schritt | Ein echter Workshop läuft komplett über die Plattform, von der Planung bis zum Abschluss | entschieden |
| Planung | Ersetzt Planner und Excel. Reise und Arbeitszeit bleiben in den Bestandssystemen, die Plattform hält Status und Link. | entschieden |
| Abrechnung | Kostenübersicht je Workshop mit Export, ohne Belege | entschieden |
| Trennung | Planung und Arbeitsumgebung sind getrennte Bereiche derselben Plattform | entschieden |
| Office-Werkzeuge | Quelloffenes Office im Browser, liest und schreibt Excel- und PowerPoint-Dateien | entschieden |
| Arbeitsplatz der Studierenden | Geführte Ansicht: Material und Aufgabe links, Arbeitsfläche rechts | entschieden |
| Zugang | Der Vorstand des Kooperationspartners bekommt einen Anmeldelink, Studierende tragen sich selbst ein | entschieden |
| Zusammenarbeit | Einzeln und in Gruppen, je nach Workshop | entschieden |
| Regeln im Workshop | Legt das Workshop-Profil fest | entschieden |
| KI-Betrieb | Hybrid: sensible Daten bleiben intern, anspruchsvolle Aufgaben über eine externe API. Lokale Modelle nur als Rückfallebene. | entschieden |
| Bauweise | Fertige Bausteine plus eigenes Portal, eigenes Repository | entschieden |
| Größe | 3 Personen in Talent Acquisition plus Referenten im Wochenbetrieb, bis 40 Personen gleichzeitig am Workshop-Tag | entschieden |

## Offene Designentscheidungen

| Nr. | Entscheidung | Optionen | Empfehlung | Wer |
|---|---|---|---|---|
| D1 | Hosting | AWS · Hetzner · Konzern-Infrastruktur | Start bei Hetzner, weil dort dreimal erprobt und am günstigsten. So bauen, dass ein Umzug möglich bleibt. Siehe Hosting-Vergleich. | CISO, Procurement |
| D2 | Firmen-KI anbinden | Ja, als Standard für sensible Daten · Nein, nur lokal | Anbinden, wenn eine Schnittstelle existiert | CISO, KI-Verantwortliche |
| D3 | Erster Workshop auf der Plattform | Nächstes IT-Bootcamp · ein konzeptioneller Workshop | Ein Workshop mit Termin in vier bis fünf Monaten, damit die Planung von Anfang an mitläuft | Talent Acquisition |
| D4 | Übernahme aus Planner und Excel | Nur neue Workshops · laufende Workshops übertragen | Nur neue Workshops, laufende enden im alten System | Talent Acquisition |
| D5 | Anmeldung intern | Firmen-Login · eigene Konten | Firmen-Login, sobald die IT es freigibt | IT, CISO |
| D6 | Lebensdauer der Konten von Studierenden | Ende mit dem Workshop · 30 Tage danach · dauerhaft | 30 Tage, dann löschen | Datenschutz |
| D7 | Angaben bei der Eintragung | Nur Name · Name und E-Mail · zusätzlich Studiengang und Semester | Name und E-Mail mit Einwilligung | Datenschutz, Talent Acquisition |
| D8 | Daten der Studierenden | Nach dem Workshop löschen · fürs Recruiting nutzen | Löschen. Nutzung nur mit Einwilligung und als eigenes Thema. | Datenschutz, Betriebsrat |
| D9 | Trennung der Umgebungen | Container · virtuelle Maschinen | Container; virtuelle Maschinen für Cybersecurity-Workshops | CISO |
| D10 | Folien der Referenten | Im Office der Plattform bauen · fertige PowerPoint hochladen | Beides zulassen | Referenten |
| D11 | Ergebnisse mitnehmen | Download am Ende · gar nicht · dauerhaftes Portfolio | Download am Ende | Referenten |
| D12 | Lokale Modelle | Grafikkarte dauerhaft · stundenweise · Auslagerung auf SSD als Experiment | Erst nach D2 entscheiden; SSD-Auslagerung nur für Hintergrundaufgaben | Projektleitung |

## Fahrplan über sechs Monate

| Phase | Monat | Inhalt |
|---|---|---|
| 0 · Klärung und Freigaben | 1 | Ergebnis: Hosting und KI-Zugang geklärt, Repository und Grundgerüst stehen |
| 1 · Ein Workshop komplett | 1 bis 4 | Ergebnis: ein echter Workshop läuft von der Entscheidung bis zum Abschluss über die Plattform |
| 2 · Cockpit | 2 bis 3 | Ergebnis: Weiterentwicklung im Browser, Auslieferung per Knopfdruck |
| 3 · Planung in der Breite | 4 bis 5 | Ergebnis: alle neuen Workshops werden hier geplant, Planner und Excel sind abgelöst |
| 4 · Weitere Workshop-Arten | 4 bis 6 | Ergebnis: je ein Entwicklungs-, Konzept- und Trainings-Workshop angelegt |
| 5 · KI intern, Härtung | 5 bis 6 | Ergebnis: Firmen-KI oder lokale Modelle angebunden, Abnahme durch Cybersecurity |

Umrandet: der erste Schritt. Er dauert vier Monate, weil die Planung eines Workshops lange vor dem Stichtag beginnt.

## Der erste Schritt im Detail

Ein echter Workshop wird vollständig über die Plattform geführt. Jede Stufe ist zunächst schmal und wird danach ausgebaut.

| Phase | Woche | Inhalt |
|---|---|---|
| A · Grundgerüst und Hosting | 1 bis 2 | Server, Auslieferung, Sicherung, zwei getrennte Bereiche |
| B · Workshop-Vorgang | 2 bis 5 | Schritte 1, 2 und 5: Vorgang, Checkliste, Zuständige, Fristen |
| C · Abstract und Anmeldung | 4 bis 6 | Schritte 3 und 4: Abstract mit KI, Anmeldelink, Selbsteintragung, Warteliste |
| D · Zugang für Referenten | 5 bis 8 | Schritt 6: Material, Aufgaben und Workshop-Profil anlegen |
| E · Arbeitsumgebung | 5 bis 9 | Schritt 7: geführte Ansicht, Office im Browser, Entwicklungsumgebung aus dem Bootcamp |
| F · KI-Schaltstelle | 6 bis 8 | Zugang ohne eigene Schlüssel, Kontingent je Person und Workshop |
| G · Live-Sicht und Gruppen | 8 bis 10 | Übersicht für Referenten, gemeinsamer Stand je Gruppe |
| H · Kostenübersicht, Abschluss | 9 bis 10 | Schritt 8: Kosten, Export, Abbau, Löschung |
| I · Probelauf | 11 bis 12 | Lasttest mit 40 Umgebungen, Sicherheitsprüfung; der Workshop selbst folgt in Monat 4 |

Spalten sind Wochen. Die Dauer ist geschätzt und setzt voraus, dass das Hosting in den ersten beiden Wochen geklärt ist.

**Abnahme**

- Der Workshop wurde ohne Planner und Excel geplant
- Jede offene Aufgabe hat eine zuständige Person und eine Frist
- 40 Personen arbeiten gleichzeitig ohne spürbare Wartezeit
- Niemand sieht Daten anderer außerhalb der eigenen Gruppe, Studierende sehen keine Planungsdaten
- Das KI-Kontingent je Person und Workshop wird eingehalten
- Die Kosten des Workshops stehen an einer Stelle
- Nach der Frist sind Konten und Umgebungen nachweislich gelöscht

**Bewusst erst danach**

- Übersicht über alle Workshops und Auswertungen
- Katalog aller Workshop-Themen
- Weitere Workshop-Arten über den ersten hinaus
- Firmen-KI, lokale Modelle, Firmen-Login

## Grobe Größenordnung

Schätzung zur Orientierung, vor einer Bestellung zu messen.

- Workshop-Tag: 40 Umgebungen mit je 1 bis 2 Rechenkernen und 2 bis 4 GB Arbeitsspeicher, also rund 48 bis 64 Kerne und 128 bis 192 GB
- Wochenbetrieb für Planung und Referenten: ein kleiner Server genügt
- Lokale Modelle als Rückfallebene: eine Grafikkarte mit 24 bis 48 GB Speicher
- Folge: Die große Maschine wird nur für die Workshop-Tage gebraucht. AWS und Hetzner Cloud rechnen beide stundenweise ab.

## Hosting-Vergleich

Bei den Kosten liegt Hetzner im Beispiel bei rund der Hälfte von AWS. Für AWS sprechen Zertifikate, ein möglicher Rahmenvertrag und Grafikkarten auf Stundenbasis; für die Konzern-Infrastruktur der Datenschutz. Die Entscheidung liegt bei CISO und Procurement.

| Kriterium | Hetzner Cloud | AWS (Frankfurt) | Konzern-Infrastruktur |
|---|---|---|---|
| Erfahrung | Drei Workshops dort gelaufen, Aufbau vorhanden | Keine, Aufbau neu | Keine, Aufbau neu |
| Standort und Anbieter | Deutschland, deutscher Anbieter | Deutschland, US-Anbieter | Intern |
| Abrechnung | Stundenweise, Server nach dem Workshop löschen | Stundenweise | Unbekannt, vermutlich interne Verrechnung |
| Dauerbetrieb, 4 Kerne und 16 GB | 86 € im Monat | rund 176 $ im Monat | offen |
| Workshop-Maschine, 48 Kerne und 192 GB | 1,37 € je Stunde | rund 2,90 $ je Stunde | offen |
| Beispielmonat mit zwei Workshops | rund 220 € | rund 455 $ | offen |
| Grafikkarte für lokale Modelle | Nur als gemieteter Server im Monat, ab etwa 184 bis 232 € plus Einrichtung, 20 GB | Stundenweise, rund 1 $ je Stunde für 24 GB | Abhängig vom Bestand |
| Fertige Dienste (Datenbank, Sicherung, Anmeldung) | Wenige, das meiste selbst betreiben | Viele, weniger Betriebsaufwand | Abhängig von der internen IT |
| Zugang für externe Studierende | Einfach, liegt außerhalb des Firmennetzes | Einfach, liegt außerhalb des Firmennetzes | Schwierig: Externe müssten in eine interne Umgebung |
| Nähe zur Firmen-KI und zum Firmen-Login | Über eine freigegebene Verbindung | Über eine freigegebene Verbindung, einfacher bei bestehendem Rahmenvertrag | Am einfachsten |
| Freigabe und Beschaffung | Neuer Anbieter, Vertrag zur Auftragsverarbeitung nötig | Schnell, falls ein Rahmenvertrag besteht | Kein Einkauf, aber Kapazität und Zeit der internen IT |
| Abhängigkeit | Gering, einfache Server | Höher, wenn fertige Dienste genutzt werden | Hoch, von der internen IT |

Annahmen des Beispielmonats: ein kleiner Server durchgehend, dazu die große Maschine für zwei Workshops zu je 48 Stunden; ohne Speicher, Datenverkehr und Grafikkarte, Preise ohne Mehrwertsteuer. Hetzner-Preise aus der Hetzner-Preisliste vom 18.12.2026. AWS-Preise aus Vergleichsportalen und nicht gegen die AWS-Preisliste geprüft. Preise für Grafikkarten-Server bei Hetzner sind unsicher.

- **Weg A · Hetzner:** Weiter wie bisher, nur dauerhaft. Am günstigsten und am schnellsten startklar. Lokale Modelle bräuchten einen fest gemieteten Server.
- **Weg B · AWS:** Sinnvoll, wenn ein Rahmenvertrag besteht oder Cybersecurity es verlangt. Etwa doppelte Kosten, dafür weniger Eigenbetrieb und Grafikkarten nach Bedarf.
- **Weg C · Geteilt:** Planung auf Konzern-Infrastruktur, Arbeitsumgebung extern. Beste Trennung der Daten, aber zwei Betriebsorte und Abhängigkeit von der internen IT.

Empfehlung: Mit Weg A starten und alles in Containern bauen, damit ein späterer Umzug zu B oder C ohne Neubau möglich bleibt.

## Fragen zur Klärung

**CISO · Martin Witkowski**

- Unter welchen Bedingungen dürfen externe Studierende dauerhaft auf eine von uns betriebene Plattform?
- Dürfen Planungsdaten (Kontakte der Partner, Kosten) auf derselben Plattform liegen, wenn der Bereich getrennt ist?
- Welche Daten dürfen an eine externe KI-API, welche nur an Firmen-KI oder lokale Modelle?
- Welche Auflagen gelten für AWS oder Hetzner?
- Ist ein Entwicklungsterminal im Browser mit Zugriff auf den Server zulässig?
- Welche Einwilligung braucht die Selbsteintragung der Studierenden?

**Leitung P&C Talent Acquisition · Thomas Gläser**

- Budgetrahmen für Betrieb und KI-Nutzung
- Kapazität für 5 bis 6 Monate
- Wer betreibt die Plattform nach Projektende?
- Welcher Workshop läuft als erster über die Plattform?

**Procurement**

- Gibt es einen Rahmenvertrag mit AWS, und dürfen wir ihn nutzen?
- Vertrag zur Auftragsverarbeitung mit Hoster und KI-Anbieter
- Lizenzen der Bausteine im Einzelfall prüfen

## Risiken

| Risiko | Gegenmaßnahme |
|---|---|
| Das Team plant weiter in Planner und Excel | Erster Workshop ausschließlich auf der Plattform, altes System nur für laufende Workshops |
| Freigaben dauern länger als die Entwicklung | Phase 0 sofort starten, Termin mit dem CISO früh ansetzen |
| Betrieb hängt an einer Person | Betriebshandbuch, automatisierte Auslieferung, Vertretung im Team benennen, bevor der Dauerbetrieb startet |
| Office im Browser stellt Dateien anders dar als das Original | Vorlagen der Referenten vorab prüfen, Export testen |
| KI-Kosten am Workshop-Tag laufen davon | Kontingent je Workshop und Person in der KI-Schaltstelle |
| Ausfall am Workshop-Tag | Probelauf mit Lasttest, Ersatzserver vorbereitet |
| Scope wächst | Je Phase ein prüfbares Ergebnis, weitere Ideen in eine Liste |

Entwurf zur Abstimmung. Zahlen sind Schätzungen, Produktnamen sind Beispiele und keine Festlegung.
