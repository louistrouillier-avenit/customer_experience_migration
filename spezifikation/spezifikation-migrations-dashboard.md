# Spezifikation: Migrations-Dashboard „TYPO3-Migration erlebbar machen“

| | |
|---|---|
| Version | 1.13 (Version 1.0 für Kunden: `prototyp/linearer-bericht.html`; Konzept 2.0: `prototyp/migrations-dashboard.html`; Pflege per Claude nach `REGELWERK.md`) |
| Stand | 07.12.2026 |
| Status | Stabile Grundlage für das KI-Coworking. Komponenten, Datenmodell und Erweiterungspunkte sind verbindlich; offene Fragen siehe Abschnitt 17 |
| Auftraggeber | Louis (Design, avenit AG) |
| Bezug | Jira-Epic [AVAP-811](https://avenit.atlassian.net/browse/AVAP-811) „Migrationen – Mehrwerte für Kunden sichtbar und erlebbar machen“ |
| Verbindliches Designsystem | **avenit Design System v1.0 – Styleguide** (Seite selbst: „Designsystem v1.6“): <https://claude.ai/artifact/5Nkf3S4R59sdB4T7tkFebG?sk=Ta_Rue6HIyruQiynDJ32Nw> |
| Plattform | Web, Desktop first (Referenzbreite 1440 px), Tablet/Mobil später |

**Changelog**

| Version | Datum | Änderung |
|---|---|---|
| 0.1 | 01.12.2026 | Erster Entwurf: Ziele, Phasen, Informationsarchitektur, Komponenten, Design-Tokens aus dem avenit Design System, Datenmodell, Beispielinhalte |
| 0.2 | 01.12.2026 | LTS-/ELTS-Daten TYPO3 10 bis 14 aus der offiziellen TYPO3-Roadmap eingetragen |
| 1.0 | 01.12.2026 | Neuer Abschnitt 6 „Gestaltungsprinzipien“ (Minimalismus, Gestaltgesetze), Komponenten und Navigation vereinfacht (Abschnitt 6.6), Wireframes und Layout-Skizzen entfernt (visuelle Gestaltung folgt im Designpart) |
| 1.13 | 07.12.2026 | Ansprache global je Kunde wählbar („Sie“ oder „du“, Einstellung `ANREDE`); Pilotkunde CeramTec im linearen Bericht auf „du“ |
| 1.12 | 07.12.2026 | Linearer Bericht als reiner Abschlussbericht: Hero einspaltig (Zeile 1 randlose 3D-Brücke im Endzustand mit 7 Phasen-Hotspots und Verbindungslinien, Abschluss-Abschnitt grün; Zeile 2 Text, Kundenlogo, Quick-Info „Auf einen Blick“); K-03 Stepper, Fortschrittsanzeige und Prototyp-Steuerung entfallen im Bericht |
| 1.11 | 03.12.2026 | **Version 1.0 „Linearer Bericht“** (`prototyp/linearer-bericht.html`, Branch `claude/abschlussbericht-v1`): löst das PDF ab; Seitenleiste Übersicht / Was sich verbessert (Backend & Redaktion, Frontend & Performance, SEO / GEO) / Ausblick (Empfehlungen); Übersicht mit Hero (3D unverändert), Stepper ohne Roadmap-Link, K-neu „Aktueller Stand“ (eine Nachricht bzw. ein Hinweis der PL) und Kontakt-Block (PL-E-Mail, Nachricht schreiben, Service Desk); entfallen: Updates, Roadmap, Vorher/Nachher, Fortschritt je Bereich; `noindex`, kein Druck-Layout. Weiteres in `BACKLOG-v2.md` |
| 1.10 | 03.12.2026 | Ersatzdarstellung ohne WebGL neu: isometrisches SVG des gewählten Motivs (10 Geschosse bzw. Brückenfelder = M1–M10, laufendes Element teal, offene gestrichelt), statt der früheren Schichten-Box |
| 1.9 | 02.12.2026 | Responsive: Stepper-Verweis „Roadmap ansehen“ füllt im 3-Spalten-Layout die freien Spalten; 3D-Szene (WebGL) wird nicht per CSS skaliert und füllt das Hero-Feld randlos |
| 1.8 | 02.12.2026 | Phasen-Stepper K-03: Statuszeile ohne Prozentwerte; Tooltips liegen wieder über den folgenden Stufen und Bereichen |
| 1.7 | 02.12.2026 | Updates-Feed (S-04): Filter-Reiter „SEO / GEO“ für Einträge aus T6, sichtbar ab dem ersten freigegebenen Eintrag |
| 1.6 | 01.12.2026 | Kontakt-Modal K-19 neu gestaltet (Headline, Beschreibung, Personen-Karte, Button zum Service-Desk-Ticket); Datenfeld `migration.service_desk_url` |
| 1.5 | 01.12.2026 | Test-Motiv „Brücke“ (Prototyp-Steuerung): Brücke von Ufer A (TYPO3 12) zu Ufer B (TYPO3 14) als Metapher der Migration, 10 Segmente mit derselben Meilenstein-Logik wie das Hochhaus, Pylon mit Schrägseilen ab 3 fertigen Segmenten, Teal-Vorbauwagen am laufenden Segment, Fahne am Ufer B beim Go-live. Zeigerbewegung schwenkt nur die Kamera, Sonne und Schatten bleiben fest |
| 1.4 | 01.12.2026 | 3D-Hochhaus realistisch statt flach: Glasfassade mit Beton-Deckenbändern und Lisenen, Rohbau mit Teal-Stützen und Gerüst, Stahlkran; Licht (Himmel + Sonne) und weicher Schattenwurf auf die Hero-Fläche. Ausnahme vom flachen DS nur für diese Illustration (Regelwerk 5.6) |
| 1.3 | 01.12.2026 | 3D-Körper im Hero als Hochhaus im Bau (three.js, WebGL): Geschosse 1–6 = Umsetzung, 7–9 = QA & Kundentest, 10 = Go-live mit Dachgeschoss und Antenne. Fertig = weiße Fassade mit Fensterband, in Arbeit = Rohbau mit Teal-Stützen und Gerüst, geplant = gestrichelte Hülle; ein Turmdrehkran hebt ein Teal-Bauteil, solange gebaut wird. Analyse-Ebene entfällt. Flach ohne Licht und Schatten (DS). Fallback ohne WebGL: CSS-Schichtkörper; bei reduzierter Bewegung statisch |
| 1.2 | 01.12.2026 | Interne Ansicht entfällt: Das Dashboard ist eine reine Kunden-Oberfläche (eigenes Hosting, Claude-Link oder Embed). Gepflegt wird es per Chat mit Claude nach dem verbindlichen `REGELWERK.md` (Prüfablauf mit Prüfprotokoll vor jeder Änderung); Anleitung und Prompt-Vorlagen in `prototyp/pflege-anleitung.html`. Neuer Bereich „Messbar schneller“ (K-20, große Zahlenwerte als Ringe) in S-06 |
| 1.1 | 01.12.2026 | Neuer Abschnitt 3.3 „Meilensteine der Migrationsphase“ (abgeleitet aus der realen Projektstruktur HAE-260), Stufen „Backend“ und „Frontend“ zur Stufe „Umsetzung“ zusammengefasst (laufen parallel), Fortschritt wird aus erreichten Meilensteinen berechnet (Abschnitt 10), neuer interner Screen I-05 „Meilensteine pflegen“, Ansprache der Kundenansicht auf „Sie“ festgelegt (offene Frage 17.6 entschieden), neue Regel M-12 „Querverweise“ |

**Legende:** „**zu verifizieren**“ markiert Werte oder Annahmen, die nicht sicher belegt sind. „**Ableitung**“ markiert Werte, die nicht im Designsystem stehen, sondern daraus für den Dashboard-Kontext abgeleitet wurden und mit Design abzustimmen sind.

---

## 1. Problem und Ziel

**Problem heute.** Bei TYPO3-Migrationen erlebt der Kunde drei Berührungspunkte: Projektstart, „ist fertig“, Livegang. Der bisherige Ablauf ist: Projektleitung (PL) gibt mündlich einen Hinweis → schaut mit dem Kunden die ELTS-/TYPO3-Roadmap an (wirkt wie Angstmache über Kosten) → Migration → Kunde testet → Rollout. Was technisch verbessert wird, bleibt unsichtbar. Bestandskunden haben teils das Gefühl, avenit koste „einfach nur viel Geld“, und wissen nicht, warum sie migrieren sollen, außer um ELTS-Kosten zu vermeiden.

**Ziel.** Eine Weboberfläche, die pro Kunde und Migration mitwächst und
1. vorab zeigt, **was zu erwarten ist** (Warum, Wann, wie aufwändig),
2. während der Migration **Fortschritt und nächste Schritte** transparent macht,
3. zum Abschluss **messbare Verbesserungen als Proof** liefert (nur Verbesserungen, projektspezifisch),
4. die Keyfrage beantwortet: **„Was macht Ihr TYPO3 besser als Standard-TYPO3?“**,
5. sinnvolle **Folgemaßnahmen** (SEO/GEO-Audit, Erweiterungen) anbietet.

Damit wird die Migration vom „Versionswechsel“ zur Investition mit sichtbarem Nutzen (AVAP-811).

**Nicht-Ziele (v1):** Kein Ticketsystem-Ersatz, keine Zeiterfassung, keine Abrechnung, kein Kunden-Login-Management jenseits eines geteilten Links (siehe offene Fragen).

**Erfolgsmessung (Vorschlag):** weniger Rückfragen „Wo stehen wir?“ an die PL; Anteil Migrationen mit beauftragter Folgemaßnahme; Anzahl freigegebener Success-Story-Zitate; Zufriedenheit Kunde im Abschluss-Feedback.

---

## 2. Zielgruppen und Rollen

### 2.1 Kundenseite (lesen)

| Rolle | Will wissen | Wichtigste Screens |
|---|---|---|
| **Redakteur:in** | Läuft danach alles stressfrei weiter? Was ändert sich in meiner täglichen Arbeit? Wann muss ich testen? | Übersicht, Backend & Redaktion, Updates, Kundentest |
| **Entscheider:in** (Marketing, Budget) | Warum jetzt? Was kostet Nichtstun (ELTS)? Was bekomme ich messbar zurück? Was ist der nächste sinnvolle Schritt? | Roadmap & Phasen, Performance, Vorher/Nachher, Nächste Schritte |

### 2.2 avenit intern (pflegen)

| Rolle | Kürzel | Pflegt |
|---|---|---|
| Projektleitung | PL | Migrationsstammdaten, Phasen und Termine, Empfehlung in der Informationsphase, Freigabe für Kundensicht, Folgemaßnahmen-Angebot |
| Backend-Entwicklung | BE | BE-Aufgaben und Fortschritt, Backend-Verbesserungen (z. B. entfernte Felder), Vorher/Nachher-Screenshots Backend, technische Kennzahlen (Extensions entfernt, Tests) |
| Frontend-Entwicklung | FE | FE-Aufgaben und Fortschritt, FE-Verbesserungen (Library-Switches, Layout Shifts, Fonts), Lighthouse-/PageSpeed-Messungen vorher/nachher |
| Marketing | MK | SEO/GEO-Kennwerte, frühere SEO-Audits, Audit-Empfehlung, Success Stories (Kundenbefragung, Zitatfreigabe) |
| Design | DS | Backend-Branding (Login-BG, Farben, Favicon), visuelle Vorher/Nachher-Beispiele, Bildauswahl |
| UX | UX | Konsistenz-Review aller Inhalte vor Freigabe, Auswahl „was nutzt der Kunde realistisch“, Tonalität |

Detaillierte Pflege-Matrix je Inhaltstyp: Abschnitt 9.3.

---

## 3. Phasen und Touchpoints

Das Dashboard hat **zwei Phasen**, die nacheinander freigeschaltet werden. Jede Phase hat Stufen, die im Phasen-Stepper (Komponente K-03) erscheinen.

| # | Stufe | Phase | Touchpoint mit dem Kunden | Was das Dashboard zeigt | Hauptpflege |
|---|---|---|---|---|---|
| 1 | Information | Informationsphase | PL-Termin, Mail mit Link | Warum migrieren (LTS-Roadmap, ELTS-Risiko neutral erklärt), Empfehlung „jede, mindestens jede 2. Version“, Aufwands-Einschätzung, Vorschau „Was wird besser“ | PL, BE |
| 2 | Beauftragung | Informationsphase → Migrationsphase | Angebot / Auftrag | Startdatum, geplanter Go-live, Ansprechpartner | PL |
| 3 | Analyse | Migrationsphase | Kickoff | Gefundene Altlasten, Umfang (Anzahl Inhaltselemente, Extensions) | BE, FE |
| 4 | Umsetzung (Backend und Frontend parallel) | Migrationsphase | Updates (Feed), je erreichtem Meilenstein | Fortschritt BE und FE, Backend- und Frontend-Verbesserungen | BE, FE |
| 5 | QA & Kundentest | Migrationsphase | Testeinladung, Testleitfaden | Testzugang, Checkliste, bekannte Punkte | PL, UX |
| 6 | Go-live | Migrationsphase | Livegang-Mail | Live-Datum, Vorher/Nachher-Proof | PL, FE |
| 7 | Abschluss & SEO/GEO-Audit | Abschluss | Abschlussgespräch | Kennzahlen, Success Story, Folgemaßnahmen, Audit-Empfehlung | MK, PL |

**Regel:** Der Stepper ist konfigurierbar (Stufen können pro Migration ausgeblendet oder ergänzt werden, z. B. „Content-Freeze“), Standard sind die sieben Stufen oben. Backend und Frontend laufen in der Praxis parallel (HAE-260: Backend- und Frontend-Stories starten gleichzeitig) und sind deshalb **eine** Stufe „Umsetzung“; getrennt werden sie nur in den Fortschritts-Kacheln (K-04).

### 3.1 Informationsphase im Detail

- **LTS-Roadmap (K-11):** horizontale Zeitachse mit TYPO3-Versionen, deren regulärem Support und ELTS-Zeitraum, einer „Heute“-Markierung und der aktuellen Version des Kunden. Überlappungen der Lebenszeiten sind sichtbar, damit klar wird, warum eine Migration in einem Zeitfenster empfohlen wird.
- **Empfehlung (Text der PL):** „Wir empfehlen, jede LTS-Version mitzunehmen (kleinere Schritte, kleinerer Aufwand), mindestens aber jede zweite.“
- **Aufwands-Indikator (K-12):** Einschätzung S / M / L mit Begründung (Anzahl individueller Inhaltselemente, eigene Extensions, Abhängigkeiten). Keine Euro-Beträge im Dashboard (offene Frage 17.4).
- **Tonalität:** sachlich statt Angst. Formulierung „Damit Ihre Website sicher bleibt und Updates günstig bleiben“ statt „sonst geht die Website offline“.
- **Daten zu TYPO3-Lebenszeiten** werden zentral im Baukasten gepflegt (`baukasten/typo3-versionen.yaml`, nicht pro Kunde). Quelle: [TYPO3 CMS Development Roadmap](https://typo3.com/typo3-cms/development-roadmap/roadmap) (Diagramm „Support Times“, abgerufen 01.12.2026):

| Version | LTS-Release | Reguläre Wartung | Priority Bugfixes (Sicherheit + kritische Fehler, kostenlos) | ELTS (optional, kostenpflichtig, TYPO3 GmbH) | Partner-ELTS (optional) | Status am 01.12.2026 |
|---|---|---|---|---|---|---|
| TYPO3 v10 | 21.04.2020 | bis 31.10.2021 | bis 30.04.2023 | bis 30.04.2026 | bis 30.04.2027 | nur noch Partner-ELTS |
| TYPO3 v11 | 05.10.2021 | bis 31.03.2023 | bis 31.10.2024 | bis 31.10.2027 | bis 31.10.2028 | ELTS |
| TYPO3 v12 | 25.04.2023 | bis 31.10.2024 | bis 30.04.2026 | bis 30.04.2029 | bis 30.04.2030 | ELTS |
| TYPO3 v13 | 15.10.2024 | bis 30.04.2026 | bis 31.12.2027 | bis 31.12.2030 | bis 30.09.2031 | Priority Bugfixes |
| TYPO3 v14 | 21.04.2026 (14.3, auf der Seite noch als „Estimated“ geführt) | bis 31.12.2027 | bis 30.06.2029 | bis 30.06.2032 | bis 31.03.2033 | reguläre Wartung |

  Was das für die Kommunikation heißt: Kostenlose Sicherheitsupdates gibt es bis zum Ende der Phase „Priority Bugfixes“, danach nur noch über ELTS. Ein Kunde auf TYPO3 12 ist seit dem 30.04.2026 in ELTS, ein Kunde auf TYPO3 13 hat kostenlose Sicherheitsupdates bis 31.12.2027. Die Überlappung zeigt das empfohlene Zeitfenster: Die nächste LTS ist jeweils rund ein Jahr verfügbar, bevor die kostenlose Phase der laufenden Version endet (v14 seit 21.04.2026, v13 kostenlos bis 31.12.2027).

### 3.2 Migrationsphase im Detail

- Fortschritt je Bereich (BE, FE, QA) als Kacheln und Prozentwert, automatisch aus den erreichten **Meilensteinen** berechnet (Abschnitt 3.3 und 10).
- Updates-Feed mit kurzen Texten und Bildern der Stakeholder.
- „Als Nächstes“-Hinweis im Hero: immer genau ein nächster Schritt mit Datum und, falls der Kunde etwas tun muss, ein Button.
- Zum Abschluss: Vorher/Nachher-Proof und **Empfehlung Marketing-SEO/GEO-Audit**, um die Sichtbarkeit der neuen Links und Umgebung sicherzustellen.

### 3.3 Meilensteine der Migrationsphase

Die Entwicklung pflegt den Fortschritt **nur über Meilensteine**: Ist ein Meilenstein erreicht, wird er im internen Screen I-05 abgehakt (mit Datum). Daraus berechnen sich Stepper, Fortschritts-Kacheln, Gesamtprozent und 3D-Körper; zusätzlich entsteht ein Feed-Eintrag vom Typ „Meilenstein“ mit dem Kundentext, der über die Review-Queue (I-03) freigegeben wird.

Abgeleitet aus der realen Projektstruktur [HAE-260](https://avenit.atlassian.net/browse/HAE-260) „Migration Haecky TYPO3 v.14“. Nicht berücksichtigt: Angebot und Schätzung (HAE-261/262), Sammel-Story HAE-263, Bugs (z. B. HAE-311). Projektspezifische Plugin-Stories (z. B. av_product, av_anura) gehen in M3 auf. Gewicht = geschätzte Stunden der zugehörigen Stories bei Haecky (**Ableitung**, pro Projekt aus der Schätzung übernehmen).

| # | Meilenstein (intern) | Erreicht, wenn … | Stories bei Haecky | Gewicht | Bereich | Kundentext (Feed) |
|---|---|---|---|---|---|---|
| M1 | Projekt aufgesetzt | Repository, Composer und Entwicklungsumgebung stehen auf TYPO3 14 | HAE-274 | 4 h | BE | „Die Arbeitsumgebung für Ihr TYPO3 14 steht.“ |
| M2 | TYPO3 14 lauffähig | Das System startet auf v14: Pakete, Site Sets, TypoScript, TCA und PHP-Code migriert | HAE-280, 275, 276, 277 | 24 h | BE | „Ihre Website läuft technisch auf TYPO3 14.“ |
| M3 | Funktionen & Schnittstellen migriert | Plugins, Importe, Scheduler und Commands funktionieren | HAE-279, 281, 282, 283 | 19 h | BE | „Produktdaten, Importe und Sonderfunktionen laufen wieder.“ |
| M4 | Inhalte & Redaktion migriert | Inhaltselemente, Fluid-Templates und Texteditor (RTE) umgestellt | HAE-284, 278, 296, 293 | 18 h | BE | „Alle Inhaltselemente und der Texteditor sind umgestellt.“ |
| M5 | Frontend modernisiert | Toolchain, jQuery-Ausbau, Sicherheitsupdates und Template-Umbau erledigt | HAE-290, 291, 292, 294 | 34,5 h | FE | „Ihre Seiten sind technisch erneuert und laden schneller.“ |
| M6 | Testmigration mit echten Daten | Migrationsserver mit aktuellem Datenstand ist erreichbar | HAE-286 | 3 h | BE | „Ihre neue Website ist mit Ihren echten Inhalten aufgebaut.“ |
| M7 | Interne Qualitätssicherung abgeschlossen | Code-Prüfung, Log-Analyse und QS-Timeboxes BE/FE durch | HAE-285, 295, 309, 310 | 22 h | QA | „Wir haben alles intern geprüft.“ |
| M8 | Übergabe zum Kundentest | Testzugang und Testleitfaden sind beim Kunden | Ereignis (PL) | 0 h | QA, Kunde aktiv | „Sie sind dran: Bitte testen Sie die neue Website.“ |
| M9 | Rückmeldungen umgesetzt, Livegang freigegeben | QA-Schleife abgeschlossen, Kunde hat freigegeben | HAE-312 | ca. 5 h | QA | „Ihre Rückmeldungen sind umgesetzt.“ |
| M10 | Livegang | Live-Migration erfolgt, Website ist live | HAE-289, AVIE-366 | 8 h | Go-live | „Ihre neue Website ist live.“ |

Optional nach dem Livegang (Abschlussphase): **M11 „Nacharbeiten abgeschlossen“** (HAE-332, HAE-333: DEV-Umgebung, SFTP-Umkonfiguration).

**Regeln**
- Ein Meilenstein ist binär (erreicht / nicht erreicht) und trägt das Datum, an dem er erreicht wurde. Zurücksetzen ist intern möglich und entfernt den zugehörigen Feed-Eintrag.
- Bereichszuordnung: Backend = M1–M4 + M6, Frontend = M5, QA & Kundentest = M7–M9, Go-live = M10.
- Stufe „Umsetzung“ ist erledigt, wenn alle Backend- und Frontend-Meilensteine erreicht sind; „QA & Kundentest“ wird mit M8 zum Zustand „wartet auf Sie“ und mit M9 erledigt; „Go-live“ mit M10.
- Meilensteine sind pro Migration konfigurierbar (z. B. eigener Meilenstein „Content-Migration“), Standard ist die Liste oben.
- v2 (Jira-Anbindung): Ein Meilenstein gilt als erreicht, wenn alle ihm zugeordneten Stories den Status „Fertig“ haben; die PL bestätigt nur noch.

---

## 4. Informationsarchitektur und Screens

### 4.1 Eine Kunden-Oberfläche, Pflege per Claude (ab Version 1.2)

Die gesamte Oberfläche ist Frontend für den Kunden (eigenes Hosting, Claude-Link oder Embed). Es gibt **keine interne Ansicht** im Dashboard. avenit pflegt Inhalte im Chat mit Claude; Claude prüft jede Änderung zuerst gegen `REGELWERK.md` (Themenfelder, Ausschlüsse, UI-Zielorte, Inhaltsregeln) und gibt ein Prüfprotokoll aus. Vorlagen für alle Eingänge (Meilenstein, Update, PageSpeed-Messung, Screenshots, Confluence, Dokumente, TYPO3-Zyklen, SEO/GEO, Jira, Ansprechpartner, Zitate) stehen in `prototyp/pflege-anleitung.html`. Die internen Screens I-01 bis I-05 unten beschreiben die Pflege-Logik, nicht mehr eigene Oberflächen.

### 4.1a Zwei Ansichten, ein Datenbestand (bis Version 1.1)

- **Kundenansicht** (geteilter Link pro Migration): zeigt nur freigegebene Inhalte (`sichtbarkeit: kunde`, `status: freigegeben`).
- **Interne Ansicht** (avenit): zusätzlich Entwürfe, ausgeblendete Kennzahlen, Review-Status, Portfolio aller Migrationen, Baukasten. Umschalter „Als Kunde ansehen“ in der internen Ansicht.

### 4.2 Navigation (Sidebar, Kundenansicht)

| Gruppe | Menüpunkt | Screen | Enthält |
|---|---|---|---|
| Migration TYPO3 12 → 14 | Übersicht | S-01 | Status, nächster Schritt, Stepper, Fortschritt je Bereich, letzte Updates |
| | Roadmap & Phasen | S-02 | LTS-Roadmap, Empfehlung, Aufwand |
| | Updates | S-04 | vollständiger Feed mit Filter Alle, Backend, Frontend, Projekt, SEO / GEO (Letzterer nur mit freigegebenem T6-Eintrag) |
| Was sich verbessert | Backend & Redaktion | S-05 | Backend-Verbesserungen, TYPO3-Neuerungen für die Redaktion |
| | Frontend & Performance | S-06 | FE-Verbesserungen, Performance-Kennzahlen |
| | SEO / GEO | S-08 | Kennwerte, Audit-Ergebnis |
| Ergebnis | Vorher / Nachher | S-09 | KPI-Vergleich, Bildvergleich, Success Story |
| | Nächste Schritte | S-11 | Folgemaßnahmen, Audit-Empfehlung |

Die Nummern S-03, S-07 und S-10 sind bewusst frei: Fortschritt, Performance und Success Stories sind in S-01, S-06 und S-09 aufgegangen (Abschnitt 6.6). Menüpunkte ohne freigegebene Inhalte werden in der Kundenansicht **ausgeblendet** (nicht leer angezeigt, M-10). In der Informationsphase sind nur S-01, S-02 und eine Vorschau von S-05/S-06 sichtbar.

### 4.3 Interne Screens

| ID | Screen | Zweck |
|---|---|---|
| I-01 | Portfolio | Alle Migrationen mit Phase, Fortschritt, nächstem Termin, Risiko-Flag |
| I-02 | Inhalte pflegen | Formular/Eingabefeld für Updates, Verbesserungen, Messungen (oder Upload einer Markdown-Datei, Abschnitt 9) |
| I-03 | Review-Queue | Alle Einträge im Status `review`, UX/PL geben frei |
| I-04 | Baukasten | Wiederverwendbare Verbesserungs-Bausteine und TYPO3-Feature-Texte je Version (aus AVAP-811) |
| I-05 | Meilensteine pflegen | Checkliste M1–M10 je Bereich mit Kriterium, Stories, Gewicht und Kundentext; Haken setzen = Meilenstein erreicht (Abschnitt 3.3). Zusammenfassung oben: Fortschritt BE/FE/QA und Gesamt. Der nächste offene Meilenstein ist markiert. |

### 4.4 Aufbau der Kern-Screens

Visuelle Gestaltung (Layouts, Wireframes, Mockups) folgt im Designpart. Hier ist nur die Reihenfolge der Inhalte festgelegt, jeweils nach dem Muster „Antwort, Erklärung, Detail“ (Abschnitt 6.4) und mit höchstens vier Blöcken unter dem Hero (M-4).

**S-01 Übersicht (Migrationsphase)**
1. **Header** (schwarz, `--av-header-h`), Bildmarke mittig, rechts Kundenname/Ansichtsmodus (K-01).
2. **Hero-Status (K-02):** Phase und Termine, Headline mit genau einem Highlight-Wort (Prozentwert), „Als Nächstes“-Satz, höchstens ein Button.
3. **Phasen-Stepper (K-03)** über die volle Breite.
4. **Fortschritt je Bereich (K-04)** als ein Kachelband.
5. **„Was Ihr TYPO3 besser macht“ (K-09)** mit höchstens drei Einträgen.
6. **Letzte Updates (K-08)** mit höchstens drei Einträgen, Link „Alle Updates“.

**S-02 Roadmap & Phasen (Informationsphase)**
1. **Hero-Status (K-02)** im Zustand Informationsphase, z. B. „Zeit für TYPO3 14.“ mit einem Satz zur Lage der aktuellen Version (Daten aus Abschnitt 3.1).
2. **LTS-Roadmap (K-11)** in der Kundenansicht: aktuelle, ggf. Zwischen- und Zielversion, Zustände „kostenlose Updates“ und „ELTS“, Marker „heute“ und „Ihre Version“. Balken in „Gedeckte Tiefen“, ELTS schraffiert oder 40 % Deckkraft, nicht in Rot.
3. **Empfehlung** (Text der PL, „jede LTS mitnehmen, mindestens jede zweite“) mit der primären Aktion „Termin vereinbaren“.
4. **Aufwands-Indikator (K-12)** und **Vorschau „Was wird besser“** (höchstens drei Einträge aus K-09).

**S-09 Vorher / Nachher (Abschluss)**
1. **Hero-Status (K-02)** im Zustand Abschluss, z. B. „Schneller als vorher.“
2. **KPI-Kachelband (K-06)** mit einer Meta-Zeile zur Messbasis, nur verbesserte Werte (Abschnitt 5.1).
3. **Bildvergleich (K-07)**, z. B. CeramTec „(Textbox) Media“.
4. **Success Story (K-13)** und **Audit-Teaser (K-15)** als Kachelband; der Audit-Teaser trägt die primäre Aktion.

---

## 5. Inhaltsregeln

### 5.1 „Nur Verbesserungen zeigen“

1. Eine **Kennzahl** erscheint in der Kundenansicht nur, wenn sie sich in die gewünschte Richtung verbessert hat (Feld `richtung: hoeher_besser | niedriger_besser`) **und** die Differenz mindestens die Schwelle erreicht (Standard: 3 Punkte bei Scores, 5 % bei Zeiten; **Ableitung**, mit PL/FE abzustimmen).
2. Unveränderte oder schlechtere Werte bleiben intern sichtbar (grau, Hinweis „nicht in Kundenansicht“), damit das Team sie kennt. Beispiel: SEO-Score Schneider und Lithofin blieb bei 69, wird also nicht gezeigt, kann aber ein Argument für das SEO/GEO-Audit sein.
3. **Ehrlich bleiben:** Jede gezeigte Kennzahl trägt ihre Messbasis (Tool, Seite, Gerät, Datum). Keine Werte aus unterschiedlichen Messbedingungen vergleichen.
4. **Allgemeine Änderungen** (TYPO3-Core-Features) werden vorher von UX/PL gefiltert: Nur was der Kunde realistisch nutzt, erscheint. Beispiel „Workspaces“: laut Confluence-Blog TYPO3 14 in avenit-Projekten seit TYPO3 8 nicht eingesetzt und vor produktivem Einsatz testbedürftig, also standardmäßig `relevanz: optional` und nur als Folgemaßnahme anbieten.

### 5.2 Keyfrage „Was macht Ihr TYPO3 besser als Standard-TYPO3?“

Eigene Box auf S-01 und eigener Abschnitt auf S-05/S-06. Sie listet **projektspezifische** Verbesserungen, die über das reine Core-Update hinausgehen. Quellen sind die Verbesserungs-Einträge mit `typ: avenit_mehrwert`. Beispielhafte Bausteine (aus Briefing und TYPO3-14.3-Hinweisen):

| Baustein | Kundensatz (Vorschlag) | Bereich |
|---|---|---|
| Aufgeräumte Eingabemasken | „Felder, die im Frontend nichts bewirkt haben, sind weg. Sie pflegen nur noch, was auch erscheint.“ | Backend |
| Bessere Vorschau | „Inhaltselemente zeigen im Backend eine aussagekräftige Vorschau.“ (Beispiel Oekotex) | Backend |
| Backend im Unternehmensbranding | „Login, Farben und Favicon im Backend tragen Ihre Marke.“ (Beispiel Oekotex) | Backend / Design |
| Weniger Ballast im Browser | „jQuery entfernt, Auswahlfelder und Slider erneuert (Choices.js, Swiper 14).“ | Frontend |
| Aufgeräumt | „Veraltete Erweiterungen, nie genutzte Einstellungen und überflüssige Felder entfernt. Weniger fehleranfällig, künftige Updates günstiger.“ | Technik |
| Fehler gleich mitbehoben | „Kleinere Fehler, die uns beim Testen aufgefallen sind, haben wir direkt behoben.“ | Qualität |
| Mehr automatische Tests | „Automatische Tests und Code-Prüfungen wurden erweitert.“ | Qualität |
| Typsicherer, klar strukturierter Code | „Fehler fallen schon bei der Entwicklung auf, Code folgt aktuellen TYPO3-Standards.“ | Architektur |
| Neueste Technik | „TYPO3 14.3, PHP 8.5 und MariaDB 11.8: schneller und lange unterstützt.“ | Architektur |

### 5.3 Tonalität (aus Designsystem und avenit.de)

- **Ansprache je Kunde wählbar** („Sie“ oder „du“, ab 1.13): global pro Bericht über die Einstellung `ANREDE`, Standard „Sie“. avenit.de nutzt „du“; Bestandskunden, die bisher gesiezt werden, behalten „Sie“. Pilotkunde CeramTec: „du“. Interne Screens (I-01 bis I-05) dürfen duzen.
- **Satzschreibung, keine Versalien** in Eyebrows/Kickern (DS: „Satzschreibung, KEINE Versalien“).
- Kurz, konkret, positiv. „Komplexes einfach und verständlich“ (avenit.de).
- Technische Begriffe nur mit Nutzen-Übersetzung („jQuery entfernt“ → „weniger Ballast, schnellere Seiten“).
- Keine Angst-Kommunikation, keine Superlative ohne Messwert.

---

## 6. Gestaltungsprinzipien (verbindlich)

Das UI ist **maximal aufgeräumt und minimalistisch** und folgt den Gestaltgesetzen. Referenz ist der Skill „design-principles“: `/cursor/stores/user/skills/design-principles/SKILL.md` mit `references/gestalt-principles.md`, `references/visual-hierarchy.md`, `references/composition-rules.md` und `assets/principles-checklist.md`. Die Regeln hier ergänzen die DS-Grundregeln (Abschnitt 8.1); bei Widerspruch gilt das Designsystem.

**Leitsatz:** Jeder Screen beantwortet genau eine Frage des Kunden. Was diese Frage nicht beantwortet, kommt auf eine Unterseite oder fällt weg.

### 6.1 Minimalismus-Regeln

| # | Regel | Prüffrage |
|---|---|---|
| M-1 | **Ein Fokuspunkt pro Screen:** die Hero-Headline mit dem einen Highlight-Wort. Nichts anderes darf gleich laut sein. | Sieht man im Unschärfe-Test sofort, wohin man schauen soll? |
| M-2 | **Eine primäre Aktion pro Screen** (gefüllter `.av-btn`). Alle anderen Aktionen sind sekundär (`.av-btn--secondary`), Pfeil-Button oder Textlink. Button und Pfeil-Button nie doppelt für dasselbe Ziel. | Gibt es mehr als einen gefüllten Button? |
| M-3 | **Drei Hierarchiestufen:** primär (Headline, KPI-Wert), sekundär (Abschnittstitel, Kachelwerte), tertiär (Meta, Hinweise). Braucht es eine vierte, wird neu gruppiert statt weiter gestylt. | Lässt sich die Lesereihenfolge in fünf Wörtern beschreiben? |
| M-4 | **Höchstens vier Inhaltsblöcke** unter dem Hero. | Lässt sich ein Block streichen, ohne dass die Kernfrage offen bleibt? |
| M-5 | **Höchstens drei Einträge** pro Liste auf Übersichtsseiten (Feed, „Was Ihr TYPO3 besser macht“, Folgemaßnahmen), danach Textlink „Alle ansehen“. | |
| M-6 | **Farbe hat Bedeutung oder fehlt:** eine Pastellfläche pro Section, gleiche Inhaltsart = gleiche Fläche, keine dekorativen Rollen- oder Kategorienfarben, Status nie nur über Farbe. | Bleibt die Hierarchie im Graustufen-Test erhalten? |
| M-7 | **Löschtest:** Jedes Element muss eine Kundenfrage beantworten. Wer es entfernt und nichts vermisst, streicht es. | |
| M-8 | **Ein Ornament:** Punkteraster nur im Hero, Muster gar nicht im Dashboard. | |
| M-9 | **Abstand vor Linie, Linie vor Box:** Gruppen werden zuerst über Weißraum getrennt, dann über eine Fläche, erst zuletzt über Hairline. Nie Box in Box. | |
| M-10 | **Ausblenden statt ausgrauen:** Leere, interne oder nicht relevante Inhalte erscheinen in der Kundenansicht gar nicht. | |
| M-11 | **Zahl statt Adjektiv:** Jede Kennzahl hat genau einen Satz Kontext; keine Superlative ohne Messwert. | |
| M-12 | **Querverweise:** Jeder Teilbereich ist zusätzlich zur Sidebar über einen Pfeil-Button an der inhaltlich passenden Stelle erreichbar (z. B. Stepper → Roadmap als letzte Spalte des Steppers, Kachel „Backend“ → Backend & Redaktion). Keine zusätzliche Weiter-Navigation am Seitenende. Ziele, die in der Kundenansicht ausgeblendet sind (M-10), werden nicht verlinkt; kein Ziel zweimal pro Screen. | Findet jemand ohne Sidebar jeden Teilbereich? |

### 6.2 Abstände als Gruppierungswerkzeug (Nähe)

Abstand innerhalb einer Gruppe ist immer mindestens halb so groß wie der Abstand zur nächsten Gruppe (Skill: Faktor ≥ 2). Feste Stufen aus der DS-Skala (**Ableitung** der Zuordnung):

| Stufe | Token | Wert | Einsatz |
|---|---|---|---|
| Mikro | `--av-space-2` | 8 px | Label ↔ Wert, Bild ↔ Bildunterschrift, Meta ↔ Text im Feed |
| Meso | `--av-space-5` | 24 px | Elemente derselben Gruppe (Einträge einer Liste, Kachel-Innenabstand) |
| Makro | `--av-space-7` | 48 px | zwischen Inhaltsblöcken eines Screens |
| Seite | `--av-space-8` | 64 px | Hero ↔ erster Block |

### 6.3 Gestaltgesetze angewendet

| Gesetz | Regel | Anwendung im Dashboard |
|---|---|---|
| **Nähe** | Was zusammengehört, steht dicht beieinander; Gruppen sind deutlich weiter getrennt. | Vorher-Wert steht direkt neben dem Nachher-Wert (K-06); Statuszeile hängt direkt unter der Stepper-Linie (K-03); Bildunterschrift klebt am Bild (K-07); Meta-Zeile direkt über dem Feed-Text (K-08). Abstände nach 6.2. |
| **Ähnlichkeit** | Gleiche Rolle = gleiche Optik; verschiedene Rollen sind klar verschieden. | Alle Fortschritts-Kacheln teilen eine Fläche, Unterschiede nur über den Wert (K-04). Gefüllter schwarzer Button heißt immer „die eine Hauptaktion“. Teal heißt immer „aktuell / verbessert“ und kommt sonst nicht vor. Navy-Tag = Nachher, heller Tag = Vorher (K-07). Verschiedene Kategorien dürfen verschieden aussehen: Audit-Teaser (Lavendel) vs. Success Story (Schwarz). |
| **Gemeinsame Region** | Eine gemeinsame Fläche gruppiert stärker als Nähe. Die leichteste Region wählen, die funktioniert. | Ein Kachelband auf einer Fläche ist eine Gruppe (K-04, K-06). „Was Ihr TYPO3 besser macht“ als einzige Hairline-Box auf S-01 (K-09). Sidebar-Gruppen nur über Label und Abstand, ohne Boxen (K-01). |
| **Verbundenheit** | Sichtbar verbundene Elemente werden als Einheit gelesen. | Stepper-Segmente bilden eine durchgehende Linie (K-03); jede Version ist eine durchgehende Bahn in der Roadmap (K-11); Pfeil verbindet Vorher und Nachher (K-06). |
| **Kontinuität** | Das Auge folgt Linien und Kanten. | Eine linke Textkante pro Spalte; Hero-Text, Stepper und Kachelband teilen dieselben Grid-Linien; Stepper und Roadmap laufen links nach rechts in Zeitrichtung. Keine Fast-Ausrichtungen. |
| **Geschlossenheit** | Das Auge ergänzt Formen; überflüssige Linien weglassen. | Kacheln ohne Rahmen, die Fläche schließt die Form (K-04); Stepper ohne Kreise, die Linie reicht (K-03); Haken-Icon mit offenem Strich; Drop-Zone gestrichelt (K-18). |
| **Figur-Grund** | Inhalt hebt sich klar vom Hintergrund ab; Klickbares ist eindeutig. | Pastellfläche = Grund, schwarzer Text = Figur. Backend-Screenshots stehen auf Weiß mit Hairline, damit das graue TYPO3-UI nicht mit dem Grund verschwimmt (K-07). Kein Text auf Fotos ohne DS-Frost-Panel. Lightbox-Overlay deckend genug, um die Seite zurückzudrängen. Klickbar sind Pille und Kreis; eckige Flächen sind Inhalt. |
| **Gemeinsames Schicksal** | Was sich gemeinsam ändert, gehört zusammen. | Ändert ein Update den Fortschritt, ändern sich Hero-Prozent (K-02), Kachelwert (K-04) und Stepper-Linie (K-03) gleichzeitig mit derselben Dauer (`--av-dur-slow`) und Kurve (`--av-ease-out`). Bei reduzierter Bewegung wechseln sie gleichzeitig ohne Animation. |
| **Symmetrie und Balance** | Symmetrie für Gleichwertiges, Asymmetrie für Gewichtung. | Vorher/Nachher-Paare symmetrisch (K-07); Hero asymmetrisch nach DS-Muster „Split“ (K-02); Übersicht asymmetrisch mit etwa 2:1 zwischen Inhalt und Feed. |
| **Prägnanz** | Die einfachste Lesart setzt sich durch. | Eine Containerart pro Ebene, ein Ausrichtungssystem, eine Abstandsskala. Keine Stelle erlaubt zwei Lesarten. |

### 6.4 Hierarchie: Antwort zuerst

Jeder Screen ist in derselben Reihenfolge aufgebaut (Skill: „Dashboard hierarchy“):
1. **Antwort:** Hero mit der einen Aussage („zu 68 % fertig“, „schneller als vorher“).
2. **Erklärung:** Stepper und Kachelband, die die Aussage begründen.
3. **Detail:** Feed, Belege, Tabellen, nur in Auszügen; alles Weitere auf Unterseiten.

Bei KPIs ist der Wert laut, alles andere leise: Label und Messbasis tertiär, Delta in 700, aber klein.

### 6.5 Prüfungen vor jeder Freigabe eines Screens

Durchgeführt von UX, ergänzend zur Checkliste `/cursor/stores/user/skills/design-principles/assets/principles-checklist.md`:
- **Unschärfe-Test:** Screenshot unscharf stellen. Fokuspunkt, Gruppen und Hauptaktion bleiben erkennbar.
- **Graustufen-Test:** Ohne Farbe bleibt die Hierarchie erhalten.
- **Erster-Blick-Test:** Nach fünf Sekunden kann eine fremde Person sagen, wozu die Seite da ist und was sie klicken würde.
- **Fünf-Wort-Test:** Die Lesereihenfolge passt in fünf Wörter, z. B. „Fortschritt, nächster Schritt, Bereiche, Updates“.
- **Löschtest (M-7)** für jedes Element.

### 6.6 Vereinfachungen gegenüber dem Entwurf 0.1

Die Überladungsprüfung hat zu diesen Streichungen geführt (in den betroffenen Abschnitten bereits eingearbeitet):

| Vorher | Jetzt | Grund |
|---|---|---|
| 11 Menüpunkte in der Sidebar | 8 Menüpunkte: Fortschritt in Übersicht, Performance in Frontend, Success Story in Vorher/Nachher integriert (4.2) | M-4, Prägnanz |
| Hero mit Button **und** Pfeil-Button | nur Button (K-02) | M-2 |
| Folgemaßnahmen-Kacheln mit je eigenem gefülltem Button | Pfeil-Button pro Kachel, gefüllter Button nur einmal pro Screen (K-14) | M-2 |
| Fortschritts- und KPI-Kacheln in verschiedenen Pastellen | eine Fläche pro Kachelband (K-04, K-06) | Ähnlichkeit, M-6, DS „eine Fläche pro Section“ |
| Rollenfarben (6 Pastelle) für Feed-Kreise | keine Rollenfarben; Rolle als Text, optional echtes Kreisfoto (K-08) | M-6 |
| Statuszeile „erledigt“ unter jeder erledigten Stufe | Haken-Icon, Text nur für aktuelle und kommende Stufen (K-03) | M-7 |
| Messbasis in jeder KPI-Kachel | einmal pro Kachelband (K-06) | M-7, Nähe |
| Bildvergleich wahlweise mit Schieberegler | nur nebeneinander (K-07) | Prägnanz |
| Meilenstein-Ticks im Fortschrittsbalken | entfernt (K-05) | M-7 |
| Roadmap mit vier Phasen, Partner-ELTS und Versionen v11 bis v14 | Kundenansicht: zwei Zustände (kostenlos / ELTS), nur aktuelle, Zwischen- und Zielversion; Detailphasen intern (K-11) | M-3, M-7 |
| „Was Ihr TYPO3 besser macht“-Box mit Bereichs-Tags in jeder Zeile | höchstens drei Einträge ohne Tags auf S-01, volle Liste auf S-05/S-06 (K-09) | M-5, Ähnlichkeit |

---

## 7. Komponentenkatalog

Alle Komponenten verwenden ausschließlich Tokens aus Abschnitt 8 und die DS-Präfixe `.av-*`. Neue Dashboard-Komponenten erhalten das Präfix `.avd-*` (**Ableitung**) und dürfen DS-Komponenten nur zusammensetzen, nicht umgestalten. Jede Komponente folgt den Gestaltungsprinzipien aus Abschnitt 6; die Verweise in den Beschreibungen nennen das jeweils tragende Gestaltgesetz oder die Minimalismus-Regel (M-1 bis M-11).

Für alle interaktiven Komponenten gelten die DS-Zustände: Fokus `outline: 3px solid var(--av-focus); outline-offset: 3px`, Hover laut jeweiliger DS-Komponente, `prefers-reduced-motion` schaltet Animationen ab.

### Übersicht

| ID | Komponente | Basis im DS | Reaktiv auf |
|---|---|---|---|
| K-01 | App-Shell (Header, Sidebar) | `.av-header`, `.av-logo` | Phase, Ansichtsmodus |
| K-02 | Hero-Status | `.av-hero-split`, `.av-dotgrid`, `.av-hl` | Phase, Gesamtfortschritt, nächster Schritt |
| K-03 | Phasen-Stepper | neu (`.avd-stepper`) | Status der Stufen |
| K-04 | Fortschritts-Kachel | `.av-tile`, `.av-stat` | Aufgaben je Bereich |
| K-05 | Fortschrittsbalken | neu (`.avd-progress`) | Aufgaben |
| K-06 | KPI Vorher/Nachher | `.av-tile`, `.av-stat` | Messungen |
| K-07 | Bildvergleich Vorher/Nachher | neu (`.avd-compare`), `.av-tag` | Medien |
| K-08 | Update-Feed-Eintrag | `.av-person` (Kreis), `.av-meta` | Updates |
| K-09 | Verbesserungs-Karte / Liste „Was Ihr TYPO3 besser macht“ | `.av-tag--ice`, Hairline-Box | Verbesserungen |
| K-10 | Feature-Highlight (TYPO3-Neuerung) | `.av-tile` | Baukasten-Features |
| K-11 | LTS-Roadmap | neu (`.avd-roadmap`) | Baukasten-Versionen, Kundenversion |
| K-12 | Aufwands-Indikator | `.av-stat` | Analyse-Eingaben |
| K-13 | Success Story | `.av-tile` auf Fläche Schwarz | Story-Freigabe |
| K-14 | Folgemaßnahmen-Kachel | `.av-tile`, `.av-btn`, `.av-arrow` | Folgemaßnahmen |
| K-15 | Audit-Teaser / SEO-GEO-Ergebnis | `.av-tile`, `.av-stat` | Audit-Daten |
| K-16 | Basis: Button, Pfeil-Button, Tag | `.av-btn`, `.av-arrow`, `.av-tag` | – |
| K-17 | Leer-, Lade-, Fehlerzustand | `.av-meta`, `.av-error` | Datenlage |
| K-18 | Eingabe-Panel (intern) | `.av-field`, `.av-input`, `.av-textarea`, `.av-select` | – |
| K-19 | Kontakt-Modal Projektleitung | Dialog, `.av-btn`, `.av-input` | Ansprechpartner der Migration |

### K-01 App-Shell
- **Header:** schwarz, sticky, Höhe `--av-header-h` (5rem). Bildmarke **mittig** (DS-Standard) oder oben rechts (`.av-header--logo-right`), **nie links**. Links „MENU“-Toggle, rechts Ansichtsmodus/Kundenname als Text. Kein Kundenlogo im Header (offene Frage 17.7).
- **Sidebar:** 240 px, weiß, rechts `--av-hairline`. Aktiver Punkt: Schriftgewicht 700, 4 px schwarze Kante links, Hintergrund `--av-grey-50`. Gruppenlabels in `--av-text-meta`, `--av-muted`.
- Zustände Sidebar-Eintrag: default, hover (Unterstrich), aktiv, fokus (DS-Fokus), ausgeblendet (keine Inhalte).

### K-02 Hero-Status
- Layout „Hero B: Split“: Farbfläche links (eine Pastellfläche je Phase, z. B. Lavendel = Migrationsphase, Eiscyan = Informationsphase, Mint = Abschluss; **Ableitung**), Punkteraster auf der Kante, Text rechts mit Abstand = doppelter Seitenrand.
- Inhalt: Meta-Zeile (Phase · Start · Go-live), Headline mit **genau einem** Highlight-Wort (`.av-hl`, Farbe `--av-teal-text` auf Weiß), Satz „Als Nächstes …“, optional **ein** Button (die primäre Aktion des Screens, kein zusätzlicher Pfeil-Button, M-2). Der Hero ist der einzige Fokuspunkt des Screens (M-1).
- Zustände: **Informationsphase** („Zeit für TYPO3 14.“), **Migrationsphase** („Ihre Migration ist zu 77 % fertig.“), **Wartet auf Kunde** (Button sichtbar, z. B. „Zum Testleitfaden“), **Live** („Live seit 26.01.2027.“), **Abschluss** (Verweis auf Vorher/Nachher).
- Reaktiv: Prozentwert zählt bei Änderung von alt auf neu hoch (`--av-dur-slow`, `--av-ease-out`), bei reduzierter Bewegung sofortiger Wechsel.

### K-03 Phasen-Stepper
- Horizontale Reihe gleich breiter Segmente, oben 4 px Linie, die über alle Segmente durchläuft (Verbundenheit, Abschnitt 6.3), darunter Label (600) und Status (500, `--av-muted`) mit Mikro-Abstand.
- Zustände je Stufe:

| Zustand | Linie | Label | Statuszeile |
|---|---|---|---|
| erledigt | Schwarz | Schwarz | keine, Haken-Icon vor dem Label (Text nur für Screenreader) |
| aktuell | `--av-teal-text` | `--av-teal-text`, 700 | „läuft“ (ohne Prozentwert, ab 1.8) |
| geplant | `--av-grey-300` | Schwarz | Datum („ab 12.01.“) |
| wartet auf Kunde | `--av-teal-text` gestrichelt | Schwarz | „wartet auf Sie“ + Icon |
| empfohlen (optional) | `--av-grey-300` gestrichelt | Schwarz | „empfohlen“ |
| ausgeblendet | – | – | nicht gerendert |

- Status nie nur über Farbe: Statustext ist immer sichtbar. ARIA: `<ol>` mit `aria-current="step"`.

### K-04 Fortschritts-Kachel
- `.av-tile`, Kacheln stoßen aneinander (`gap: 0`), keine Schatten, Radius 0. **Alle Kacheln eines Bandes teilen eine Pastellfläche** (gemeinsame Region und Ähnlichkeit, Abschnitt 6.3); getrennt werden sie nur durch eine 1-px-Linie in `rgb(0 0 0 / 12%)`. Höchstens vier Kacheln pro Band.
- Inhalt: Titel (Bereich), Kennzahl `.av-stat__value` mit „%“, eine Zeile Kontext („23 von 23 Inhaltselementen migriert“). Mehr nicht.
- Zustände (Fläche bleibt gleich, Unterschied nur über Wert, Text und Icon): **nicht gestartet** („0 %“, Kontext „startet mit …“), **in Arbeit**, **fertig** (Haken-Icon), **keine Daten** (Kachel ausgeblendet in Kundenansicht), **veraltet** (intern: Hinweis „letztes Update vor > 14 Tagen“).
- Reaktiv: Wert animiert wie K-02.

### K-05 Fortschrittsbalken
- Höhe 10 px, Radius Pille, Spur `rgb(0 0 0 / 12%)`, Füllung Schwarz (auf Pastell) bzw. `--av-teal-text` (auf Weiß). Keine Ticks, keine Beschriftung im Balken.
- Zustände: 0 %, Teilwert, 100 % (Füllung + Haken), unbestimmt (intern, gestreifte Spur, „Schätzung fehlt“).
- ARIA: `role="progressbar"` mit `aria-valuenow`, `aria-valuetext="55 Prozent, Frontend"`.

### K-06 KPI Vorher/Nachher
- Kachel mit Titel, rechts Vorher-Wert klein in `--av-muted` direkt neben Pfeil und Nachher-Wert groß (`.av-stat__value`, Nähe), darunter Delta („+27 Punkte“) in 700. Die Messbasis steht **einmal pro Kachelband** als Meta-Zeile, nicht in jeder Kachel. Alle KPI-Kacheln eines Bandes teilen eine Fläche (wie K-04).
- Beispielinhalte: **Schneider Performance 49 → 76 (+27)**, **Lithofin Performance 52 → 88 (+36)**; Lithofin Best Practices 96 → 100 (+4).
- Zustände: **verbessert** (sichtbar), **nicht verbessert** (nur intern, grau, Label „nicht in Kundenansicht“), **Messung ausstehend** (intern, „Nachher-Messung nach Go-live“), **Messbasis fehlt** (intern, blockiert Freigabe).
- Keine Lighthouse-Ampelfarben (Rot/Orange/Grün) übernehmen; die Marke zeigt Verbesserung über Größe und Delta, nicht über Ampeln.

### K-07 Bildvergleich Vorher/Nachher
- Zwei Bilder nebeneinander, symmetrisch und gleich groß (keine Schieberegler-Variante). Screenshots stehen auf Weiß mit Hairline (Figur-Grund, Abschnitt 6.3). Je Bild ein Tag („Vorher · TYPO3 12“ als `.av-tag--light` mit Rahmen, „Nachher · TYPO3 14“ als `.av-tag` Navy) und eine Bildunterschrift mit Nutzen.
- Beispiel CeramTec „(Textbox) Media“:
  - Vorher (TYPO3 12): mehrere Bilder pflegbar, im Frontend wurde nur das erste ausgegeben; Link und Titel in den Metadaten ohne Wirkung. Bild: `/cursor/stores/bc-bc1a0a3d-fd7f-49c5-92e9-3ed6655028cf/internal/briefing-media/ceramtec-media-typo3-12.png`
  - Nachher (TYPO3 14): genau ein Bild, Felder Link und Titel entfernt. Bild: `/cursor/stores/bc-bc1a0a3d-fd7f-49c5-92e9-3ed6655028cf/internal/briefing-media/ceramtec-media-typo3-14.png`
- Zustände: beide Bilder, nur Nachher (Vorher fehlt → intern Warnung, Kunde sieht Einzelbild mit Text), Laden (Fläche `--av-grey-100` im Seitenverhältnis), Fehler (Alt-Text sichtbar).
- Pflicht: Alt-Text je Bild. Klick öffnet Großansicht (Lightbox, Escape schließt, Fokus zurück).

### K-08 Update-Feed-Eintrag
- Zeile: Meta „Heute · Frontend“ direkt über dem Text (Nähe), Text (max. 280 Zeichen sichtbar, „mehr“), optional Bild (Thumbnail, Klick = Großansicht), optional Link. Einträge sind durch Abstand getrennt, nicht durch Linien (M-9).
- Keine Rollenfarben (M-6). Die Rolle steht als Text in der Meta-Zeile; optional ein echtes Kreisfoto der Person nach DS „Person“.
- Auf S-01 höchstens drei Einträge, dann Textlink „Alle Updates“ (M-5).
- Typen: Text, Text + Bild, Meilenstein (fett, Haken; entsteht automatisch aus I-05), Hinweis „Sie sind dran“ (Pastellfläche Eiscyan).
- Zustände: neu seit letztem Besuch (Punkt + „neu“), Entwurf (nur intern, gestrichelter Rahmen), in Review (intern, Tag „Review“), freigegeben.

### K-09 Verbesserungs-Karte / Liste „Was Ihr TYPO3 besser macht“
- Hairline-Box mit Titel der Keyfrage (die einzige Box auf S-01, gemeinsame Region); je Eintrag: Titel (600) und Kundensatz (`.av-meta`), optional Link „Vorher/Nachher ansehen“.
- Auf S-01 höchstens drei Einträge ohne Tags. Auf S-05/S-06 die volle Liste, gruppiert nach Bereich über Zwischenüberschriften statt Tags in jeder Zeile.
- Zustände: mit Beleg (Link zu K-07/K-06), ohne Beleg (nur Text), intern ausgeblendet.

### K-10 Feature-Highlight (TYPO3-Neuerung)
- Kachel aus Baukasten-Texten je Version (Quelle: Confluence-Blogs, Abschnitt 11.3), Tag „Neu in TYPO3 14“ und Relevanz-Label.
- Zustände/Relevanz: **für Sie aktiv** (wird genutzt), **können wir aktivieren** (→ Folgemaßnahme), **ausgeblendet** (nicht relevant).

### K-11 LTS-Roadmap
- **Kundenansicht:** Zeitachse Jahre, nur aktuelle Version, ggf. Zwischenversion und Zielversion (höchstens drei Bahnen). Je Version zwei Zustände: **kostenlose Updates** (reguläre Wartung + Priority Bugfixes, voll) und **ELTS, kostenpflichtig** (schraffiert/40 %). Marker „heute“ und „Ihre Version“, optional Marker „empfohlener Migrationszeitraum“ (Standard: von LTS-Release der Zielversion bis Ende Priority Bugfixes der aktuellen Version).
- **Interne Ansicht:** alle vier Phasen der TYPO3-Roadmap inkl. Partner-ELTS und weitere Versionen.
- Daten aus `baukasten/typo3-versionen.yaml` (Abschnitt 3.1).
- Farben: „Gedeckte Tiefen“ (Blauviolett, Petrol, Ocker) für Versionen, Kundenversion mit 2 px schwarzem Rahmen.
- Zustände: Kunde aktuell, Kunde im Support-Endspurt (Hinweistext), Kunde in ELTS (sachlicher Hinweis, kein Rot).
- Zugänglichkeit: zusätzlich Tabelle (Version, Support bis, ELTS bis) per „Als Tabelle anzeigen“.

### K-12 Aufwands-Indikator
- Großbuchstabe S / M / L als `.av-stat__value`, darunter Begründung als Liste (Anzahl eigener Inhaltselemente, eigene Extensions, Abhängigkeiten, Altlasten).
- Zustände: geschätzt, noch offen („Einschätzung nach Analyse“).

### K-13 Success Story
- Kachel auf Fläche Schwarz (Text weiß, `--av-highlight` Eiscyan), Zitat in 600, darunter Name, Rolle, Unternehmen, optional Kreisfoto.
- Zustände: **freigegeben** (sichtbar), **angefragt** (intern), **keine Zitatfreigabe** (nur anonymisiert oder ausgeblendet).
- Kursiv ist verboten (DS), Zitat wird über Anführungszeichen und Größe markiert.

### K-14 Folgemaßnahmen-Kachel
- Kachel mit Titel, Nutzen in einem Satz und Pfeil-Button „Anfragen“ (kein gefüllter Button je Kachel, M-2). Höchstens drei Kacheln pro Screen (M-5). Die eine primäre Aktion auf S-11 ist der Audit-Teaser (K-15).
- Status (intern sichtbar, Kunde sieht nur „offen“ oder „angefragt“): offen, angeboten, angefragt (Kunde hat geklickt), beauftragt, abgelehnt (ausgeblendet).
- Klick auf „Anfragen“ öffnet das Kontakt-Modal K-19 mit dem Thema der Kachel (offene Frage 17.9).

### K-15 Audit-Teaser / SEO-GEO-Ergebnis
- Vor dem Audit: Teaser-Kachel (Fläche Lavendel, Tinte Dunkelviolett) „Nächster Schritt: SEO/GEO-Audit“ mit Begründung und Button.
- Nach dem Audit: Kennzahlen-Kacheln (wie K-06) und Liste der Maßnahmen, Maßnahmen können als Folgemaßnahmen (K-14) übernommen werden.
- Verknüpfung frühere SEO-Audits: „Seit dem Audit 2025 umgesetzt: …“ (nur umgesetzte Punkte zeigen).

### K-16 Basis-Komponenten (aus DS, unverändert)

| Komponente | Default | Hover | Fokus | Disabled (**Ableitung**) |
|---|---|---|---|---|
| `.av-btn` | Schwarz, Text Weiß, Pille, min-height 3rem, Padding 0.75rem 1.75rem, 600, `--av-text-sm` | Weiß, Text Schwarz | 3px Outline, Offset 3px | 50 % Deckkraft, `cursor: not-allowed` |
| `.av-btn--secondary` | transparent, Rahmen currentColor | Fläche = Textfarbe | wie oben | wie oben |
| `.av-arrow` | Kreis 3rem, 2.5px Rahmen, Pfeil | Fläche gefüllt, Pfeil +3px nach rechts | wie oben | wie oben |
| `.av-tag` | Navy, Text Weiß, Pille, min-height 2rem, `--av-text-meta`, 600 | – | – | – |
| `.av-tag--light` / `--ice` | Weiß bzw. Eiscyan, Text Schwarz | – | – | – |

Auf Flächen Schwarz/Navy/Kapitel-Verlauf wird `.av-btn` weiß mit schwarzem Text (DS-Regel).

### K-17 Leer-, Lade-, Fehlerzustand
- **Leer:** in der Kundenansicht wird der Bereich ausgeblendet; intern Hinweis „Noch keine Einträge. Füge das erste Update hinzu.“ + Button.
- **Laden:** Skeleton-Flächen in `--av-grey-100`, keine Spinner auf ganzen Seiten.
- **Fehler:** Text in `#B3261E` (DS `.av-error`, 6.5:1 auf Weiß) mit Icon, Aktion „Erneut versuchen“.

### K-18 Eingabe-Panel (intern)
- DS-Formular: `.av-input`/`.av-textarea`/`.av-select`, 2px schwarzer Rahmen, Radius 0, min-height 3.25rem, Label 600 über dem Feld, Hinweis `.av-hint`, Fehler `.av-error` unter dem Feld und `aria-invalid`.
- Felder für ein Update: Rolle (vorbelegt), Bereich, Text, Bilder (Drag & Drop, Alt-Text Pflicht), Sichtbarkeit (intern/Kunde), „zur Freigabe senden“.
- Alternative: Freitext-Feld „Erzähl kurz, was passiert ist“, KI strukturiert daraus einen Eintrag im Format aus Abschnitt 9 und zeigt ihn zur Bestätigung.

---

### K-19 Kontakt-Modal Projektleitung
- **Aufbau (ab 1.6):** Kopfbereich in Eiscyan mit Anliegen als Pille, Headline („Lassen Sie uns das gemeinsam umsetzen.“) und Beschreibung (was die Projektleitung klärt, wie Kontakt möglich ist); Schließen-Kreis oben rechts. Darunter Personen-Karte (Initialen, Name, Rolle, E-Mail als Link mit „Adresse kopieren“), Nachrichtenfeld (optional), Fußleiste mit „Anfrage senden“ (primär) und „Zum Service-Desk-Ticket“ (Ghost, nur wenn ein Link eingepflegt ist, öffnet das Ticket im Kundenportal). Nach dem Senden: Headline „Danke, wir melden uns.“, Bestätigung in Mint, „Schließen“. Auf dem Smartphone als Sheet von unten mit Buttons in voller Breite.
- Öffnet sich bei jeder Kontakt-Aktion: „können wir aktivieren“ (K-10), „Anfragen“ (K-14), Audit-Teaser (K-15). Zeigt das Anliegen (Thema der auslösenden Kachel), Name und Rolle der Projektleitung mit Initialen-Kreis, die E-Mail-Adresse als markierbaren Text mit „Adresse kopieren“ und „E-Mail-Programm öffnen“ (Betreff vorbefüllt), ein optionales Nachrichtenfeld und die primäre Aktion „Anfrage senden“.
- Danach: Bestätigung im Modal („Ihre Anfrage ist vorgemerkt …“), die Kachel zeigt „angefragt“ (K-14-Status).
- **Datenquelle Ansprechpartner:** standardmäßig automatisch aus Jira (verantwortliche Person des Migrations-Epics, z. B. HAE-260). avenit kann den Ansprechpartner per Claude manuell überschreiben (Quelle `manuell`, Vorlage „Ansprechpartner ändern“); dann werden Jira-Änderungen ignoriert, bis wieder auf Jira umgestellt wird.
- Zugänglichkeit: echtes `dialog`-Element, Fokus beim Öffnen auf „Schließen“, Escape schließt, Fokus kehrt zum Auslöser zurück; E-Mail-Adresse immer als Text sichtbar (Mail-Links funktionieren nicht in jeder Umgebung).

---

### K-20 Große Zahlenwerte (Messbar schneller)
- Bereich in S-06 „Frontend & Performance“ für Lighthouse-/PageSpeed-Scores (0–100). Je verbessertem Wert eine Kachel (Grau 50) mit Ring: schwarzer Bogen = Stand vorher, Teal-Bogen = Verbesserung bis zum Nachher-Wert; in der Mitte der Nachher-Wert groß (`--avd-text-kpi`), daneben Kategorie, ein Satz Nutzen, „vorher x“ und das Delta in 700.
- Legende (Schwarz = vorher, Teal = Verbesserung) und **eine** Messbasis-Zeile pro Bereich (Tool, Seite, Gerät, Umgebung vorher/nachher). Nachher-Werte dürfen von der Migrationsumgebung stammen, wenn das in der Messbasis steht.
- Nur verbesserte Werte (Abschnitt 5.1); unveränderte Kategorien (z. B. SEO 69 → 69) erscheinen nicht. Keine Lighthouse-Ampelfarben.
- Animation: Ring läuft beim Sichtbarwerden erst bis „vorher“, dann teal bis „nachher“, die Zahl zählt mit; bei reduzierter Bewegung sofort im Endzustand. Screenreader lesen „Performance: vorher 52, nachher 88 von 100 Punkten, plus 36 Punkte“.
- Beispielwerte (Briefing): Lithofin Performance 52 → 88, Best Practices 96 → 100; Schneider Performance 49 → 76.

---

## 8. Design-Tokens

**Primäre Quelle:** avenit Design System (Link oben), CSS-Variablen mit Präfix `--av-`. Werte unten sind direkt aus dem Artefakt übernommen (Abruf 01.12.2026). avenit.de bestätigt ergänzend Poppins (400/600/700) als Webschrift und Schwarz/Weiß als Kernfarben.

### 8.1 Grundregeln aus dem Designsystem (verbindlich)

- **Schwarz und Weiß sind die Konstante.** Jede Section bekommt **genau eine** Fläche aus der Palette (`data-av-field="…"`): „Design adapts to you.“
- **Fließtext auf allen Pastellen ist Schwarz.** `--av-ink` ist nur Akzent für Headlines und Tags.
- **Echtes Schwarz** `#000000`, nie `#111`.
- **Formen: entweder voll rund oder eckig**, nichts dazwischen: Radius nur `0`, Pille, Kreis.
- **Keine Schlagschatten** („avenit ist flach“).
- **Keine Kursiven**, keine dünnen Schnitte (nur 400–800).
- **Highlight-Wort max. 1× pro Screen** (letztes Wort der Headline).
- **Vivid-Farben max. eine pro Viewport**, nur Kampagne/Hero/Motion; im Dashboard nicht für Daten.
- **Verläufe selten:** Kapitel-Verlauf nur für Kapitel/Titel.
- **Punkteraster** ist das Alltags-Ornament; Muster 1–7 im Web max. 1× pro Seite, nie hinter Fließtext.
- **Logo:** Bildmarke im Header mittig oder oben rechts, nie links; Bildmarke immer aus Original-SVG, nie nachzeichnen.
- **„Nicht so“ (DS):** abgerundete Karten mit Schatten, Eyebrow in Versalien mit dünner Kursiver, Weiß auf Pastell, mehrere Pastelle im Verlauf, alles zentriert mit mehreren Highlights.

### 8.2 Primitive Tokens: Farben

| Gruppe | Token | Wert |
|---|---|---|
| Kern | `--av-black` / `--av-white` | `#000000` / `#FFFFFF` |
| Tinten | `--av-navy` / `--av-dunkelviolett` | `#2E4B9A` / `#3A3170` |
| Pastell-Flächen | `--av-eiscyan` `#C4FDFF` · `--av-himmelblau` `#AFDBFF` · `--av-lavendel` `#C9C3FF` · `--av-lavendel-violett` `#A098E1` · `--av-flieder` `#EDB2EC` · `--av-altrosa` `#E9A6AC` · `--av-sand` `#EBCC87` · `--av-hellgruen` `#ADED9A` · `--av-mint` `#A0E5CF` | |
| Gedeckte Tiefen (Daten, Illustration) | `--av-blauviolett` `#556BB8` · `--av-petrol` `#459F9A` · `--av-ocker` `#BFA761` · `--av-beere` `#AE5094` · `--av-oliv` `#709D42` · `--av-ziegel` `#BF5151` · `--av-senf` `#C4C36F` | |
| Barrierefreie Highlights auf Weiß | `--av-teal-text` / `--av-pink-text` | `#0C847F` / `#CF3B7D` (≥ 4.5:1) |
| Neutrals | `--av-grey-50` `#F5F5F5` · `--av-grey-100` `#EBEBEB` · `--av-grey-300` `#CCCCCC` · `--av-grey-700` `#595959` (7:1, Meta-Text) | |
| Vivid (sparsam) | Teal `#11B8B1` · Pink `#E6428B` · Violett `#9A25B4` · Elektrikblau `#082BF6` · Limette `#BCCF37` · Gelb `#E6DD1E` (+ Rot `#E80027`, Orange `#DF5D05`, Neonmint `#5DF181` nur im CSS) | |
| Verlauf | `--av-gradient-chapter` | `linear-gradient(135deg, #8C52FF, #5CE1E6)` |
| Fehler | (in `.av-error`) | `#B3261E` |

### 8.3 Semantische Tokens

DS-Semantik (Default weiße Fläche): `--av-surface: white`, `--av-on-surface: black`, `--av-ink: black`, `--av-muted: grey-700`, `--av-highlight: teal-text`, `--av-focus: black`. Flächen-Overrides laut DS, z. B. Eiscyan → Ink Dunkelviolett, Highlight Navy; Himmelblau → Ink Navy; Schwarz → Text Weiß, Highlight Eiscyan, Focus Weiß; Navy → Text Weiß.

Dashboard-Semantik (**Ableitung**, das DS hat keine Status-Farben):

| Token | Wert | Verwendung |
|---|---|---|
| `--avd-status-done` | `var(--av-black)` | erledigte Stufen, volle Balken |
| `--avd-status-current` | `var(--av-teal-text)` | aktuelle Stufe, positives Delta auf Weiß |
| `--avd-status-planned` | `var(--av-grey-300)` | geplante Stufen, Spuren |
| `--avd-status-attention` | Fläche `var(--av-eiscyan)` + schwarzer Text + Icon | „Sie sind dran“ |
| `--avd-status-error` | `#B3261E` | nur echte Fehler (Formular, Laden) |
| `--avd-phase-info` / `-migration` / `-done` | Eiscyan / Lavendel / Mint | Hero-Fläche je Phase |
| `--avd-chart-1…4` | Blauviolett, Petrol, Ocker, Beere | Diagramme, Roadmap |

Rot wird bewusst nicht für „schlecht“ verwendet, weil das Dashboard nur Verbesserungen zeigt.

### 8.4 Typografie

Schrift: `--av-font: "Poppins", "Helvetica Neue", Arial, system-ui, sans-serif`. Gewichte 400/500/600/700/800.

| DS-Token | Wert |
|---|---|
| `--av-text-meta` | 0.8125rem (13 px) |
| `--av-text-sm` | 0.9375rem (15 px) |
| `--av-text-body` | 1.0625rem (17 px), Zeilenhöhe 1.65 |
| `--av-text-lead` | clamp(1.1875rem, 1.05rem + 0.5vw, 1.4375rem) |
| `--av-text-h4` | clamp(1.375rem, 1.15rem + 0.9vw, 1.875rem) |
| `--av-text-h3` | clamp(1.75rem, 1.3rem + 1.6vw, 2.75rem) |
| `--av-text-h2` | clamp(2.5rem, 1.6rem + 3.5vw, 5rem) |
| `--av-text-h1` | clamp(3.25rem, 1.8rem + 6vw, 8.5rem), Laufweite −0.045em, Zeilenhöhe 0.95 |

Die DS-Skala ist für Marketingseiten ausgelegt (H1 bis 136 px). Für das Dashboard gilt eine **verdichtete App-Skala (Ableitung)**, die nur DS-Gewichte, -Laufweiten und -Zeilenhöhen nutzt:

| Dashboard-Token | Wert | Einsatz |
|---|---|---|
| `--avd-text-h1` | 2.75rem (44 px), 700, −0.045em, 0.95 | Seitentitel / Hero |
| `--avd-text-h2` | 1.625rem (26 px), 700, −0.02em, 1.1 | Abschnittstitel |
| `--avd-text-h3` | `--av-text-body`, 700 | Kachel- und Kartentitel |
| `--avd-text-kpi` | 3.5rem (56 px), 700, −0.045em, 0.9 | `.av-stat__value` im Dashboard |
| Body / Meta | DS `--av-text-sm` / `--av-text-meta` | Fließtext in Karten / Metadaten |

### 8.5 Abstände, Layout, Formen, Bewegung (DS)

| Token | Wert |
|---|---|
| `--av-space-1…9` | 0.25 / 0.5 / 0.75 / 1 / 1.5 / 2 / 3 / 4 / 6 rem (4-px-Basis) |
| `--av-space-section` | clamp(5rem, 3rem + 8vw, 10rem) (Marketing; im Dashboard `--av-space-7`, **Ableitung**) |
| `--av-container` | 90rem (1440 px) |
| `--av-gutter` | clamp(1.25rem, 4vw, 4rem) |
| `--av-grid-gap` | clamp(1rem, 2vw, 2rem), 12-Spalten-Grid |
| `--av-measure` | 38rem (max. Zeilenlänge Fließtext) |
| `--av-header-h` | 5rem |
| `--av-radius-none` / `-pill` / `-circle` | 0 / 999px / 50% |
| `--av-border` / `--av-hairline` | 2px solid currentColor / 1px solid grey-300 |
| `--av-shadow` | none |
| `--av-ease-out` / `--av-ease-in-out` | cubic-bezier(0.2, 0.8, 0.2, 1) / cubic-bezier(0.65, 0, 0.35, 1) |
| `--av-dur-fast` / `-base` / `-slow` / `-reveal` | 150 / 300 / 600 / 900 ms |

Dashboard-Layout (**Ableitung**): Sidebar 240 px, Content-Padding 32/40 px, rechte Spalte (Feed) 340 px, Kacheln `gap: 0`, Karten-Innenabstand `--av-space-5`.

### 8.6 Komponenten-Tokens (Beispiel, Ableitung)

```css
.avd-progress { --track: rgb(0 0 0 / .12); --fill: var(--avd-status-done); --h: 10px; border-radius: var(--av-radius-pill); }
.avd-stepper  { --line: 4px; --done: var(--avd-status-done); --current: var(--avd-status-current); --planned: var(--avd-status-planned); }
.avd-kpi      { --value-size: var(--avd-text-kpi); --from-color: var(--av-muted); --delta-weight: var(--av-weight-bold); }
```

---

## 9. Datenmodell und Eingabeformat

### 9.1 Prinzipien

- **Einfach und KI-pflegbar:** Jeder Inhalt ist eine kleine Markdown-Datei mit YAML-Kopf (Frontmatter). Menschen schreiben Text, die KI kann aus Freitext einen Eintrag erzeugen, prüfen und ergänzen.
- **Ein Eintrag = eine Datei**, damit mehrere Kolleg:innen parallel arbeiten können, ohne sich zu überschreiben.
- **Freigabe-Workflow** für alles, was der Kunde sieht: `entwurf → review → freigegeben` (oder `abgelehnt`).
- **Wiederverwendung:** Bausteine aus dem Baukasten werden pro Migration referenziert und nur angepasst (AVAP-811: „Baukasten für künftige Migrationen“).

### 9.2 Ordnerstruktur (Vorschlag)

```
migrations-dashboard/
  baukasten/
    typo3-versionen.yaml            # LTS-Daten (zentral, PL pflegt)
    features/v14/*.md               # TYPO3-Neuerungen je Version (BE pflegt)
    verbesserungen/*.md             # wiederverwendbare avenit-Mehrwerte
    folgemassnahmen/*.md            # Angebotsbausteine (PL/MK)
  migrationen/
    ceramtec-t14/
      migration.yaml                # Stammdaten, Phasen, Termine
      meilensteine.yaml             # M1–M10, erreicht/Datum (Abschnitt 3.3)
      aufgaben.yaml                 # oder Jira-Import (Abschnitt 10)
      updates/2026-11-30-be-stage-galerie.md
      verbesserungen/textbox-media.md
      messungen/lighthouse.yaml
      stories/zitat.md
      medien/*.png
```

### 9.3 Entitäten und wer sie pflegt

| Entität | Wichtige Felder | Pflegt (verantwortlich) | Prüft / gibt frei |
|---|---|---|---|
| **Migration** | kunde, von_version, nach_version, phase, start, golive_geplant, ansprechpartner {name, rolle, email, quelle: jira \| manuell, jira_epic}, service_desk_url, link_token | PL | PL |
| **Phase/Stufe** | id, label, status, datum, sichtbar | PL | PL |
| **Meilenstein** | id (M1…), titel, kriterium, bereich (BE/FE/QA/Go-live), gewicht_h, stories[] (Jira-Keys), kundentext, erreicht (ja/nein), datum, kunde_aktiv | BE, FE, PL | PL (Feed-Eintrag über Review-Queue) |
| **Aufgabe** | bereich (BE/FE/QA/Content), titel, aufwand_h, status, jira_key | BE, FE, PL | PL |
| **Update** (Feed) | datum, rolle, bereich, text, bilder[], sichtbarkeit, status | alle Rollen | UX (Ton), PL (Inhalt) |
| **Verbesserung** | titel, typ (core / avenit_mehrwert), bereich, kundensatz, vorher, nachher, beleg (Bild/Messung), relevanz | BE, FE, DS | UX |
| **Messung** | metrik, seite, tool, geraet, vorher{wert, datum}, nachher{wert, datum}, richtung | FE, MK | FE, PL |
| **TYPO3-Feature** (Baukasten) | version, titel, nutzen, relevanz_default, quelle | BE | UX |
| **Aufwands-Einschätzung** | stufe S/M/L, gruende[] | BE, PL | PL |
| **SEO/GEO-Audit** | datum, kennwerte[], massnahmen[], umgesetzt[] | MK | MK |
| **Success Story** | zitat, person, rolle, freigabe (ja/angefragt/nein), datum | MK | MK + Kunde |
| **Folgemaßnahme** | titel, nutzen, aufwand, status, quelle (Audit/Feature/Analyse) | PL, MK, BE | PL |

UX sieht in der Review-Queue (I-03) alle Einträge vor Freigabe und achtet auf Konsistenz von Ton, Bildsprache und Regeln aus Abschnitt 5 und 6.

### 9.4 Beispiele

**Update (BE, mit Bild)** – `updates/2026-11-10-be-ce-migration.md`
```markdown
---
typ: update
datum: 2026-11-10
rolle: BE
autor: Lukas F.
bereich: backend
jira: CT-1990
bilder:
  - datei: medien/ceramtec-media-typo3-14.png
    alt: Eingabemaske „(Textbox) Media“ in TYPO3 14 mit nur einem Bildfeld
sichtbarkeit: kunde
status: review
---
Stage, Banner, Textbox-Media, Galerie und Slider laufen auf TYPO3 14.
Dabei haben wir Felder entfernt, die im Frontend nie etwas bewirkt haben.
```

**Verbesserung (avenit-Mehrwert)** – `verbesserungen/textbox-media.md`
```markdown
---
typ: verbesserung
art: avenit_mehrwert
bereich: backend
titel: Aufgeräumte Eingabemaske „(Textbox) Media“
kundensatz: Sie pflegen nur noch, was auch auf der Website erscheint.
vorher:
  text: Mehrere Bilder pflegbar, ausgegeben wurde nur das erste. Link und Titel ohne Wirkung.
  bild: medien/ceramtec-media-typo3-12.png
nachher:
  text: Genau ein Bild, wirkungslose Felder entfernt.
  bild: medien/ceramtec-media-typo3-14.png
baustein: baukasten/verbesserungen/aufgeraeumte-masken.md
sichtbarkeit: kunde
status: freigegeben
---
```

**Messung** – `messungen/lighthouse.yaml`
```yaml
- metrik: lighthouse_performance
  projekt: schneider
  tool: Lighthouse
  seite: Startseite
  geraet: zu verifizieren   # mobil oder desktop
  richtung: hoeher_besser
  vorher:  { wert: 49, datum: zu verifizieren, url: schneider.avenit-prod.de }
  nachher: { wert: 76, datum: zu verifizieren, url: migration.schneider.avenit-prod.de }
- metrik: lighthouse_seo
  projekt: schneider
  richtung: hoeher_besser
  vorher:  { wert: 69 }
  nachher: { wert: 69 }      # keine Verbesserung → nur intern
```

**Meilensteine** – `meilensteine.yaml`
```yaml
- id: M2
  titel: TYPO3 14 lauffähig
  bereich: backend
  gewicht_h: 24
  stories: [HAE-280, HAE-275, HAE-276, HAE-277]
  kundentext: Ihre Website läuft technisch auf TYPO3 14.
  erreicht: true
  datum: 2026-10-28
- id: M5
  titel: Frontend modernisiert
  bereich: frontend
  gewicht_h: 34.5
  stories: [HAE-290, HAE-291, HAE-292, HAE-294]
  kundentext: Ihre Seiten sind technisch erneuert und laden schneller.
  erreicht: false
```

**TYPO3-Versionen (Baukasten)** – `baukasten/typo3-versionen.yaml`
```yaml
quelle: https://typo3.com/typo3-cms/development-roadmap/roadmap
abgerufen: 2026-12-01
versionen:
  - version: 13
    lts_release: 2024-10-15
    regulaer_bis: 2026-04-30
    priority_bugfixes_bis: 2027-12-31   # Ende kostenloser Sicherheitsupdates
    elts_bis: 2030-12-31
    partner_elts_bis: 2031-09-30
  - version: 14
    lts_release: 2026-04-21
    regulaer_bis: 2027-12-31
    priority_bugfixes_bis: 2029-06-30
    elts_bis: 2032-06-30
    partner_elts_bis: 2033-03-31
```

**Freitext-Eingabe für die KI** (z. B. im Coworking-Chat):
> „FE Lithofin: Performance vorher 52, nachher 88, Best Practices 96 → 100, gemessen auf der Startseite. Bitte als Messung anlegen.“

Die KI legt daraus die Messungen an, setzt `status: entwurf`, ergänzt fehlende Pflichtfelder als Rückfrage (z. B. Gerät, Datum) und berechnet, was in die Kundenansicht darf.

### 9.5 Validierungsregeln

- Pflichtfelder je Typ (siehe 8.3); Bilder ohne Alt-Text werden nicht freigegeben.
- `sichtbarkeit: kunde` nur mit `status: freigegeben` sichtbar.
- Messungen ohne `tool`, `seite` und beide Werte werden nicht angezeigt.
- Texte für Kunden: max. 280 Zeichen pro Update-Absatz, keine internen Ticket-Nummern im Kundentext (Jira-Key nur als Feld).

---

## 10. Reaktivität und Berechnungslogik

- **Fortschritt je Bereich** = Summe Gewicht erreichter Meilensteine ÷ Summe Gewicht aller Meilensteine des Bereichs (Abschnitt 3.3). Ohne Gewichte: Anzahl erreicht ÷ Anzahl gesamt. Beispiel Haecky: M1–M4 erreicht = 65 von 68 h = Backend 96 %.
- **Gesamtfortschritt** = Summe Gewicht aller erreichten Meilensteine (BE, FE, QA) ÷ Summe aller Gewichte. Der Fortschritt der Stufe „Umsetzung“ im Stepper = erreichtes Gewicht BE + FE ÷ Gesamtgewicht BE + FE. Manuelle Übersteuerung durch PL möglich, nur mit Begründung (intern sichtbar).
- **Stufen-Status** ergibt sich aus den Meilensteinen (Regeln in Abschnitt 3.3) oder wird von der PL gesetzt.
- **Nächster Schritt** = nächste Stufe oder nächster Termin mit `kunde_aktiv: true`, sonst nächste geplante Stufe.
- **Datenquellen v1:** Dateien/Formular. **v2:** Jira-Import per JQL (z. B. `labels = Migration-T14 AND project = CT`), Feld `Workstream` bzw. Label BE/FE → Bereich, Statuskategorie „Fertig“ → erledigt; PageSpeed-Insights-API für Messungen.
- **Aktualisierung:** Kundenansicht lädt bei Aufruf; Änderung von Werten wird mit Zähl-Animation dargestellt, „neu seit letztem Besuch“ per lokal gespeichertem Zeitstempel.

---

## 11. Beispielinhalte (zum Befüllen)

### 11.1 Performance (Lighthouse, aus Briefing)

| Projekt | Kategorie | Vorher | Nachher | Delta | Kundensicht |
|---|---|---|---|---|---|
| Schneider | Performance | 49 | 76 | +27 | ja |
| Schneider | Accessibility | 88 | 88 | 0 | nein |
| Schneider | Best Practices | 100 | 100 | 0 | nein |
| Schneider | SEO | 69 | 69 | 0 | nein (Argument für Audit) |
| Lithofin | Performance | 52 | 88 | +36 | ja |
| Lithofin | Accessibility | 76 | 76 | 0 | nein |
| Lithofin | Best Practices | 96 | 100 | +4 | ja |
| Lithofin | SEO | 69 | 69 | 0 | nein (Argument für Audit) |

Quelle: `/cursor/stores/bc-bc1a0a3d-fd7f-49c5-92e9-3ed6655028cf/internal/briefing-media/lighthouse-vorher-nachher-schneider-lithofin.png`. Messgerät, Datum und Seite **zu verifizieren**. Louis: „Dank der Migrationen sind die Performance Scores von Schneider + Lithofin um 25–35 Punkte erhöht worden.“

### 11.2 Backend-Beispiel CeramTec

Siehe K-07. Live-Belege intern: Migrationsumgebung `migration.ceramtec.avenit-prod.de` (Seite 120) und `group.ceramtec.avenit-prod.de` (Seite 1923). CT-1990 umfasst Core-Elemente sowie `avsite_stage`, `avsite_banner`, `avsite_textboxmedia`, `avsite_textvideo`, `avsite_gallery`, `avsite_frontpageslider`, `avsite_trademarkslider` (laut Ticket hauptsächlich Probleme, die schon in der alten Version bestanden).

### 11.3 TYPO3-Neuerungen für den Baukasten (aus den Confluence-Blogs)

Relevanz-Vorschlag: **A** = für Redaktion direkt spürbar, standardmäßig zeigen; **B** = zeigen, wenn im Projekt aktiv; **C** = nur als Folgemaßnahme oder intern.

| Version | Neuerung | Kundennutzen (Kurzsatz) | Relevanz |
|---|---|---|---|
| 14 | Backend-Theme „Fresh“ | moderneres, klareres Backend | A |
| 14 | Module verständlicher benannt (Web → Content, Page → Layout, List → Records, Files → Media …) | Begriffe auf Anhieb verständlich | A (Hinweis für Umgewöhnung) |
| 14 | Context Panel beim Bearbeiten | Inhalt bearbeiten, ohne die Seite zu verlassen | A |
| 14 | Page Creation Wizard | neue Seiten Schritt für Schritt, keine unvollständigen Seiten | A |
| 14 | Übersetzungs-Wizard (Übersetzen/Kopieren), erweiterbar z. B. mit avenit-Extension av_deepl | Übersetzen geführt, optional mit DeepL | B / Folgemaßnahme |
| 14 | Multi-Sprach-Auswahl, Seitenbaum-Suche findet Übersetzungen | schneller in mehrsprachigen Seiten | B |
| 14 | QR-Code-Modul, Short-URL-Modul | Kampagnen-Links und QR-Codes ohne externe Tools | B |
| 14 | Zentrale Lesezeichen | häufige Seiten schneller erreichen | B |
| 14 | Workspaces überarbeitet (Freigabe-Workflows, Vorschau-Links) | Inhalte vorab prüfen und freigeben, interessant mit KI | C (Testphase nötig) |
| 14 | Frontend-Theme „Camino“ | betrifft Neuinstallationen | intern |
| 13 | Neuer Seitenbaum mit Drag & Drop, Inhalte per Drag & Drop auf andere Seiten | Inhalte schneller umsortieren | A |
| 13 | Dark Mode im Backend | angenehmer bei langer Arbeit | B |
| 13 | Massenbearbeitung | viele Inhalte auf einmal ändern | B |
| 13 | Online-Medien-Metadaten aktualisieren (YouTube/Vimeo) | Videodaten aktuell halten | B |
| 13 | Download Presets (CSV/JSON) | Daten mit einem Klick exportieren | B |
| 13 | Site Sets / Site Settings | Konfiguration einfacher, im Backend pflegbar | intern / B |
| 13 | Backend-Suche findet auch Module | schneller ans Ziel | A |
| 12 | Neue Suche (Strg/Cmd + K) | alles schnell finden | A |
| 12 | Dateiliste und Element-Browser mit Kachelansicht und Drag & Drop | Bilder schneller finden und sortieren | A |
| 12 | CKEditor 5 | modernerer Texteditor | A |
| 12 | ES6-Module, neue Modul-API | technische Zukunftssicherheit | intern |

Bei einem Sprung über mehrere Versionen (z. B. 12 → 14) zeigt S-05 die kumulierten Neuerungen von 13 und 14.

### 11.4 Technik-Hinweise TYPO3 14.3 (aus Briefing)

Neueste Technik (TYPO3 14.3, PHP 8.5, MariaDB 11.8), jQuery entfernt, Choices.js und Swiper 14, ungenutzte Funktionen entfernt, kleinere Fehler mitbehoben, automatische Tests erweitert, typsicherer Code, klarere Struktur, bessere Backend-Vorschau, Backend-Branding, aufgeräumte Masken. Alle als Bausteine in `baukasten/verbesserungen/` anlegen.

---

## 12. Success Stories

- **Ablauf:** Nach Go-live fragt Marketing den Kunden mit 2–3 kurzen Fragen (z. B. „Wie war die Zusammenarbeit mit avenit?“, „Was ist im Alltag besser?“, „Dürfen wir Sie zitieren?“).
- **Freigabe:** Zitat erscheint nur mit `freigabe: ja`. Ohne Freigabe optional anonymisiert („Redakteurin, Industrieunternehmen“).
- **Verwendung:** im Abschluss-Screen der eigenen Migration und, mit Freigabe, in der Informationsphase anderer Kunden („So lief es bei …“). Das zweite braucht eine eigene Freigabe-Option (`freigabe_extern`).

---

## 13. Folgemaßnahmen und Upsell

Quelle sind Erkenntnisse aus Analyse, Audit und Feature-Liste. In AVAP-811 sollen Folgemaßnahmen als eigene Stories gekennzeichnet werden; das Dashboard übernimmt sie als K-14-Kacheln.

| Folgemaßnahme | Auslöser | Verantwortlich |
|---|---|---|
| **Marketing-SEO/GEO-Audit** (Standard zum Abschluss) | jede Migration; besonders wenn SEO-Score unverändert | MK |
| GEO-Sichtbarkeits-Check (avenit-Angebot „Unsichtbar für KI?“) | Kunde will in ChatGPT, Perplexity, Gemini erscheinen | MK |
| Workspaces / Freigabe-Workflow einführen | mehrere Redakteur:innen, Freigabebedarf | BE, PL |
| DeepL-Übersetzung (av_deepl) | mehrsprachige Website | BE |
| Backend-Branding | noch nicht umgesetzt | DS, BE |
| Performance-Feinschliff (Fonts, Layout Shifts, Bilder) | Performance noch unter Zielwert | FE |
| Barrierefreiheit verbessern | Accessibility-Score unverändert oder niedrig | FE, UX |
| Redaktionsschulung TYPO3 14 | neue Modulnamen, neue Werkzeuge | PL, UX |

Regel: max. drei Folgemaßnahmen gleichzeitig in der Kundenansicht, sortiert nach Nutzen für den Kunden.

---

## 14. Erweiterungspunkte

Das Dashboard soll im KI-Coworking-Projekt wachsen. Dafür sind folgende Stellen ausdrücklich erweiterbar:

1. **Neue Inhaltstypen:** neuer Ordner + Frontmatter-Schema + Renderer-Komponente. Registrierung in einer Liste `inhaltstypen` (Typ → Komponente → Screen).
2. **Neue Bereiche / Fachbereiche:** Liste `bereiche` (z. B. „Content-Migration“, „Barrierefreiheit“) mit Label und Screen (keine eigene Farbe, M-6). Erscheint automatisch in K-04, Sidebar und Feed-Filter.
3. **Neue Stufen im Stepper:** pro Migration in `migration.yaml`.
4. **Neue Metriken:** Liste `metriken` mit Name, Einheit, Richtung, Schwelle. K-06 rendert generisch.
5. **Datenquellen-Adapter:** Jira (Aufgaben), PageSpeed Insights (Messungen), SEO-Tool-Export (Audit). Jeder Adapter schreibt dieselben Dateiformate wie die manuelle Pflege.
6. **Baukasten-Bausteine:** neue Verbesserungen, Features, Folgemaßnahmen als Dateien; Migrationen referenzieren sie.
7. **Neue Screens:** nur aus bestehenden Komponenten zusammensetzen; neue Komponenten brauchen einen Eintrag in Abschnitt 7 mit Zuständen und Review durch Design/UX.
8. **Mobile/Tablet:** Grid fällt laut DS auf volle Breite; Sidebar wird zum MENU-Overlay.

**Leitplanken für Erweiterungen:** keine neuen Farben außerhalb des DS, keine Schatten, Radius nur 0/Pille/Kreis, Highlight-Wort max. 1× pro Screen, Kundentexte nach Abschnitt 5, Gestaltungsprinzipien und Prüfungen nach Abschnitt 6. Jede Erweiterung muss den Löschtest (M-7) bestehen; was hinzukommt, darf die Grenzen aus M-4 und M-5 nicht sprengen, sonst gehört es auf eine Unterseite.

---

## 15. KI-Coworking-Workflow

1. **Einladen:** Kolleg:innen aus BE, FE, PL, Marketing, Design, UX werden ins Projekt eingeladen und erhalten diese Spezifikation als Kontext.
2. **Pflegen:** Jede Rolle schreibt Freitext oder lädt Screenshots hoch; die KI erzeugt Einträge im Format aus Abschnitt 9 mit `status: entwurf`.
3. **Prüfen:** Die KI prüft automatisch: Pflichtfelder, Alt-Texte, Regel „nur Verbesserungen“, Tonalität (Sie, kein Fachjargon ohne Nutzen), DS-Regeln, Mengengrenzen aus M-4/M-5.
4. **Review:** UX und PL geben in der Review-Queue frei; UX achtet auf Konsistenz über alle Bereiche.
5. **Teilen:** PL verschickt den Kunden-Link an den Touchpoints aus Abschnitt 3.
6. **Lernen:** Gute Einträge werden in den Baukasten übernommen.

Prompt-Bausteine, die im Projekt hinterlegt werden sollten: „Erstelle ein Update aus diesem Text“, „Lege Messungen aus diesem Lighthouse-Screenshot an“, „Formuliere den Kundensatz für diese Verbesserung“, „Prüfe diesen Eintrag gegen Abschnitt 5, 6 und 8“.

---

## 16. Qualität, Barrierefreiheit, Abnahme

**Barrierefreiheit** (DS + ui-ux-pro-max):
- Kontrast Text ≥ 4.5:1, große Schrift und UI ≥ 3:1. Fließtext auf Pastell immer Schwarz (≥ 8:1 laut DS); Highlights auf Weiß nur in `--av-teal-text`/`--av-pink-text`.
- Status nie nur über Farbe (Text + Icon), sichtbarer Fokus (3 px), vollständige Tastaturbedienung, ARIA für Stepper und Progressbars, Alt-Texte für alle Bilder, Diagramme mit Tabellen-Alternative.
- `prefers-reduced-motion` respektieren (DS setzt Animationen dann auf 0.01 ms).
- Klickflächen min. 44 × 44 px (DS-Buttons 48 px hoch).

**Performance:** Das Dashboard selbst soll in Lighthouse Performance ≥ 90 erreichen (Glaubwürdigkeit beim Thema Performance). Poppins nur in den genutzten Schnitten laden, Bilder als WebP/AVIF mit festen Seitenverhältnissen (keine Layout Shifts).

**Abnahmekriterien v1 (MVP):**
- [ ] S-01, S-02, S-04, S-05, S-06, S-09, S-11 in Kundenansicht; I-01, I-02, I-03 intern.
- [ ] Jeder Kunden-Screen besteht die Prüfungen aus Abschnitt 6.5 (Unschärfe-, Graustufen-, Erster-Blick-, Fünf-Wort- und Löschtest).
- [ ] Alle Komponenten K-01 bis K-18 mit den beschriebenen Zuständen.
- [ ] Inhalte werden aus Dateien im Format aus Abschnitt 9 gerendert; Fortschritt nach Abschnitt 10 berechnet.
- [ ] Regel „nur Verbesserungen“ technisch umgesetzt und intern nachvollziehbar.
- [ ] Beispielmigration mit den Inhalten aus Abschnitt 11 befüllt.
- [ ] Design-Review gegen das verlinkte avenit Design System bestanden.

---

## 17. Offene Fragen

1. **Zugang Kunde:** Reicht ein geheimer Link pro Migration, oder braucht es Login (z. B. wegen interner Screenshots und Staging-URLs)?
2. **Technische Basis:** Eigenständige Web-App, Seite im TYPO3 selbst (Dogfooding) oder Lösung im KI-Tool? Beeinflusst Pflegeweg und Hosting.
3. **Jira-Anbindung:** Sollen Aufgaben und Fortschritt automatisch aus Jira kommen (Labels wie `Migration-T14`, Workstream BE/FE), oder bleibt die Pflege manuell?
4. **Aufwand und Kosten:** Zeigt die Informationsphase nur S/M/L oder auch Budgetrahmen? Wie wird ELTS-Kostenvergleich ohne „Angstmache“ dargestellt?
5. **Messstandard:** Welches Tool, Gerät (mobil/desktop), welche Seiten und Zeitpunkte gelten verbindlich für Vorher/Nachher? Schwellenwerte für „Verbesserung“?
6. ~~**Ansprache:** Du-Form wie auf avenit.de auch für Bestandskunden, die bisher gesiezt werden?~~ Entschieden: Ansprache je Kunde wählbar, Standard „Sie“, Pilotkunde CeramTec „du“ (Abschnitt 5.3, ab 1.13).
7. **Co-Branding:** Darf das Kundenlogo erscheinen, und wo, wenn der Header nach DS nur die avenit-Bildmarke trägt?
8. **Freigabe-Verantwortung:** Gibt immer die PL frei, oder je nach Inhalt Fachrolle + UX?
9. **Folgemaßnahmen-Anfrage:** Im Prototyp gelöst über das Kontakt-Modal K-19 (E-Mail-Adresse + Nachricht an die PL). Offen: Wohin geht „Anfrage senden“ technisch (Mail an PL, Jira-Story oder beides)?
10. **Success Stories extern:** Dürfen Zitate und Kennzahlen eines Kunden in der Informationsphase anderer Kunden gezeigt werden?
11. **LTS-Daten:** Wer pflegt `typo3-versionen.yaml` und wie oft wird sie gegen die [TYPO3-Roadmap](https://typo3.com/typo3-cms/development-roadmap/roadmap) abgeglichen? Sollen Partner-ELTS-Zeiträume dem Kunden überhaupt gezeigt werden?
12. **Dashboard-Typoskala und Status-Tokens:** Die verdichtete App-Skala und Status-Farben (Abschnitt 8.3/8.4) sind Ableitungen; braucht das Designsystem eine offizielle „App/Dashboard“-Erweiterung?
13. **Bestandsmigrationen:** Sollen Schneider, Lithofin und CeramTec rückwirkend als erste Fälle angelegt werden?
14. **Epic AVAP-811:** Aktuell ohne Child-Stories. Sollen die Komponenten/Screens dieser Spezifikation dort als Stories angelegt werden?

---

## 18. Quellen

- Briefing Louis: `/cursor/stores/bc-bc1a0a3d-fd7f-49c5-92e9-3ed6655028cf/internal/briefing-migrations-dashboard.md` mit Medien in `/cursor/stores/bc-bc1a0a3d-fd7f-49c5-92e9-3ed6655028cf/internal/briefing-media/`
- **avenit Design System v1.0 – Styleguide (verbindlich):** <https://claude.ai/artifact/5Nkf3S4R59sdB4T7tkFebG?sk=Ta_Rue6HIyruQiynDJ32Nw>, abgerufen 01.12.2026 (Tokens aus dem eingebetteten CSS übernommen)
- Gestaltungsprinzipien: Skill „design-principles“ (`/cursor/stores/user/skills/design-principles/SKILL.md`, mit `references/gestalt-principles.md`, `references/visual-hierarchy.md`, `references/composition-rules.md`, `assets/principles-checklist.md`)
- TYPO3-Support-Zeiten: [TYPO3 CMS Development Roadmap](https://typo3.com/typo3-cms/development-roadmap/roadmap), abgerufen 01.12.2026 (Werte aus den Daten des Diagramms „Support Times“)
- avenit.de (ergänzend): Tonalität (Du-Ansprache, „Komplexes einfach und verständlich“), Poppins 400/600/700 im Website-CSS, Angebot GEO-Sichtbarkeits-Check
- Jira: [AVAP-811](https://avenit.atlassian.net/browse/AVAP-811) (Status „Zur Bearbeitung ausgewählt“, keine Child-Stories zum Abrufzeitpunkt), [CT-1990](https://avenit.atlassian.net/browse/CT-1990) (Fertig, 3,5 h, BE)
- Confluence-Blogs: [TYPO3 14 – Neuerungen im Backend](https://avenit.atlassian.net/wiki/spaces/TYPO3/blog/2026/05/04/1805418497/TYPO3+14+-+Neuerungen+im+Backend), [TYPO3 13 – Neuerungen im Backend](https://avenit.atlassian.net/wiki/spaces/TYPO3/blog/2024/10/30/710836241/TYPO3+13+-+Neuerungen+im+Backend), [TYPO3 12 – Neuerungen im Backend](https://avenit.atlassian.net/wiki/spaces/TYPO3/blog/2023/06/19/70484105/TYPO3+12+-+Neuerungen+im+Backend)
- Dribbble-Inspiration: [Construction Progress Tracking App](https://dribbble.com/shots/27624233-Construction-Progress-Tracking-App-UI-UX-Design) (nur Beschreibung abrufbar: Projektübersicht, Fortschrittsvisualisierung, Timeline, Performance-Analytics, datengetriebene Dashboards), [Construction Management Mobile App](https://dribbble.com/shots/27203980-Construction-Management-Mobile-App-Concept) (nur Beschreibung: Arbeitsfortschritt, Aufgabenerledigung und Bauphasen als Kennzahlen, ruhige Farbpalette), [Construction Planning Tracking App](https://dribbble.com/shots/27321611-Construction-Planning-Tracking-App-UI-Design) (nicht abrufbar, Zeitüberschreitung). Übernommene Muster: Phasen-Timeline, Fortschrittskacheln je Gewerk (hier: Bereich), Aktivitäts-Feed, Vorher/Nachher-Dokumentation. Bildlich nicht ausgewertet.