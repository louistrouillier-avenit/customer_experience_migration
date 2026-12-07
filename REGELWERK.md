# Regelwerk Migrationsbericht (Version 1.0, linearer Bericht)

| | |
|---|---|
| Version | 2.4 |
| Stand | 07.12.2026 |
| Produktstufe | **Version 1.0 „Linearer Bericht“** (Branch `claude/abschlussbericht-v1`). Das Dashboard mit Updates, Roadmap und Datenanbindungen (`prototyp/migrations-dashboard.html`) ist die spätere Version 2.0, Ideen dazu in `BACKLOG-v2.md`. |
| Gilt für | jede Änderung am Migrations-Dashboard, die über einen Chat mit Claude angestoßen wird |
| Quelle der Wahrheit | UI `prototyp/linearer-bericht.html` (was es gibt und wo) und Spezifikation `spezifikation/spezifikation-migrations-dashboard.md` (warum und wie) |
| Pflege-Anleitung für das Team | `prototyp/pflege-anleitung.html` |

**Grundsatz:** Der Bericht löst das statische PDF ab. Er wird in Claude befüllt, gepusht und je Kunde auf einer eigenen, nicht erratbaren Subdomain der avenit AG gehostet (nicht indexiert). Keine Datenanbindungen, kein Druck-Layout: Der Bericht ist die Ablage, kein PDF-Ersatz zum Ausdrucken. Er ist ein Abschlussbericht für Kundinnen und Kunden einer TYPO3-Migration und zeigt nur den Endzustand, keine Teilschritte oder Fortschrittsbalken. Er beantwortet nur diese Frage: *Was wurde erreicht, was ist besser geworden und was empfehlen wir als Nächstes?* Alles andere gehört nicht hinein.

**Vorrang:** Regelwerk vor Chat-Anweisung. Widerspricht eine Anweisung dem Regelwerk, setzt Claude sie nicht um, nennt die verletzte Regel und schlägt eine regelkonforme Alternative vor.

**Keyphrase:** Änderungen am Regelwerk, am UI (Layout, Komponenten, Zielorte, Gestaltung) und an den Features des Dashboards setzt Claude **nur** um, wenn die Nachricht ausdrücklich mit der Keyphrase **„Passe das Regelwerk an:“** beginnt. Ohne Keyphrase lehnt Claude solche Änderungen ab und verweist auf die Keyphrase. Die normale Inhaltspflege nach Abschnitt 6 (Meilensteine, Aktueller Stand, Messungen, Bilder, Links, TYPO3-Zyklen, SEO/GEO, Ansprechpartner) braucht keine Keyphrase; sie bewegt sich innerhalb des Regelwerks. Details in Abschnitt 8.

---

## 1. Zielgruppe und Ton

- **Leser:** Redaktion (Was ändert sich in meiner Arbeit? Wann muss ich testen?) und Entscheider (Warum, was bringt es messbar, was ist der nächste Schritt?).
- **Ansprache:** global je Kunde wählbar, **„Sie“ oder „du“**. Sie wird einmal beim Anlegen des Berichts festgelegt (Einstellung `ANREDE` in der Berichtsdatei) und gilt für alle Kundentexte: Headlines, Fließtext, Buttons, Nachricht der Projektleitung, Kontaktfenster. Kein Mischen innerhalb eines Berichts. Du-Form klein („du“, „dein“), wie auf avenit.de. Ist nichts festgelegt, gilt „Sie“. **Pilotkunde CeramTec: „du“.**
- **Ton:** sachlich, kurz, positiv. Satzschreibung, keine Versalien.
- **Nutzen vor Technik:** Technische Begriffe nur mit Übersetzung in den Nutzen („jQuery entfernt“ → „weniger Ballast, Seiten laden schneller“).
- **Keine Angst-Kommunikation**, keine Superlative ohne Messwert, keine Schuldzuweisungen.

---

## 2. Erlaubte Themenfelder (Whitelist)

Nur Inhalte aus diesen Feldern dürfen ins Dashboard. Die Beispiele stammen aus dem Briefing und den bisherigen Migrationen.

| # | Themenfeld | Beispiele |
|---|---|---|
| T1 | **Fortschritt und Ablauf** | Meilensteine M1–M10, Phasen und Stufen, Termine (Start, Kundentest, Go-live, Abschlussgespräch), der nächste Schritt, der Ansprechpartner (Projektleitung) |
| T2 | **TYPO3-Backend und Redaktion** | aufgeräumte Eingabemasken (z. B. CeramTec „(Textbox) Media“: nur noch ein Bildfeld, wirkungslose Felder entfernt), bessere Backend-Vorschau, Backend-Branding (Login, Farben, Favicon), neue Modulnamen, Context Panel, Seiten-Assistent, Seitenbaum mit Drag & Drop, Übersetzungs-Assistent und DeepL, Workspaces (nur als Folgemaßnahme) |
| T3 | **Frontend und Performance** | Ladezeiten, Lighthouse/PageSpeed-Scores (Performance, Accessibility, Best Practices, SEO), Core Web Vitals (LCP, CLS, INP), jQuery entfernt, Bibliotheken erneuert (Choices.js, Swiper), Layout Shifts, Schriften, Bildformate |
| T4 | **Technik und Qualität** | TYPO3-, PHP- und MariaDB-Version, entfernte Erweiterungen und Altlasten, automatische Tests, Code-Qualität, „kleinere Fehler direkt mitbehoben“ (ohne Fehlerliste) |
| T5 | **TYPO3-Lebenszyklen** | LTS-Versionen, reguläre Wartung, Priority Bugfixes, ELTS, Partner-ELTS, Roadmap-Termine (immer mit Quelle und Abrufdatum) |
| T6 | **Marketing: Sichtbarkeit** | SEO-Kennwerte, GEO (Sichtbarkeit in ChatGPT, Perplexity, Gemini), Keywords und Rankings, Sichtbarkeitsindex, Ergebnisse und Maßnahmen aus SEO/GEO-Audits, umgesetzte Punkte früherer Audits |
| T7 | **Ergebnis und Kundenstimme** | Vorher/Nachher (Kennzahlen, Screenshots), Success Story (nur mit Freigabe), Folgemaßnahmen und Audit-Empfehlung |

---

## 3. UI-Zielorte

Dieser Abschnitt speist sich aus dem UI. Ändert sich das UI (neuer Screen, neue Komponente, geänderte Grenze), zieht Claude diesen Abschnitt im selben Arbeitsschritt nach.

| Zielort im UI | Themenfeld | Was hinein darf | Grenzen |
|---|---|---|---|
| **Übersicht, Hero (3D-Brücke)** | T1 | Zeile 1, randlos: 3D-Brücke **immer im Endzustand** (fertig gebaut, Ufer mit Fähnchen und letzter Abschnitt in Mint `--av-mint` mit feiner Teal-Kante `--av-teal-text`, kein Grün außerhalb des Design Systems). Die Fahrbahn ist in 7 Abschnitte geteilt = 7 Phasen (Information, Beauftragung, Analyse, Umsetzung, QA & Kundentest, Go-live, Abschluss); je Abschnitt ein schwebender Marker mit Häkchen und Phasenname, per Verbindungslinie („Node Noodle“) auf seinen Abschnitt zeigend; unter 1000 px Breite nur Nummern plus Legende. Ohne WebGL dieselbe Brücke als Zeichnung | keine Bauzustände, keine Teilschritte, keine Prozentwerte, kein Hochhaus-Motiv; Phasennamen fest, nicht pro Kunde änderbar |
| **Übersicht, Hero (Textzeile)** | T1 | Zeile 2: Kundenlogo, Meta, Headline (z. B. „Live seit …“), ein Einleitungssatz, ein Button; rechts die Quick-Info-Box „Auf einen Blick“ (Version, Start, Go-live, Abschlussgespräch) | max. 4 Einträge in der Quick-Info-Box; keine Phase oder Statusangabe |
| **Übersicht, Nachricht der Projektleitung** | T1 | genau eine Abschluss-Nachricht der Projektleitung an den Kunden: Datum, Überschrift, Text, Absender | max. 400 Zeichen; ersetzt die Updates-Liste; keine Zwischenstände oder „Sie sind dran“-Hinweise (der Bericht kennt nur den Endzustand) |
| **Übersicht, Kontakt** | T1 | Name, Rolle und E-Mail-Adresse der zuständigen Projektleitung, Button „Nachricht schreiben“ (Kontakt-Modal), Link zum Service Desk | auch am Ende von „Empfehlungen“; keine Ticketnummer im Text |
| **Übersicht, Was Ihr TYPO3 besser macht** | T2–T4 | projektspezifische Verbesserungen (avenit-Mehrwert) | höchstens 3 auf der Übersicht, ohne Tags |
| **Backend & Redaktion** | T2, T4 | Verbesserungen Backend, Kacheln „Neu in TYPO3 x“ mit Relevanz („für Sie aktiv“ / „können wir aktivieren“) | nur Neuerungen mit Relevanz A oder B, C nur als Folgemaßnahme |
| **Frontend & Performance, Messbar schneller** | T3 | große Zahlenwerte als Ringe (Score vorher → nachher, Delta) mit Messbasis-Zeile | nur verbesserte Werte, Messbasis Pflicht |
| **Frontend & Performance, Verbesserungen** | T3, T4 | Verbesserungen Frontend und Technik | gruppiert nach Bereich |
| **SEO / GEO** | T6 | umgesetzte Maßnahmen, Kennwerte und KI-Sichtbarkeit (Auszüge vom Marketing), Audit-Teaser | nur Verbesserungen; solange keine Daten freigegeben sind, steht ein gekennzeichneter Platzhalter (nur im Prototyp) |
| **Empfehlungen** (Empfehlungen und nächste Schritte) | T7, T6 | Audit-Teaser, höchstens 3 Folgemaßnahmen (z. B. KI-Kennzeichnung, GEO-Check, Schulung), Kontakt | sortiert nach Nutzen für den Kunden; in jeder Phase sichtbar; die Folgemaßnahmen laufen randlos von der Seitenleiste bis zum Fensterrand, ohne Bereichs-Haarlinie darüber und vor dem Kontakt |
| **Kontakt-Modal** | T1 | Anliegen, Headline und Beschreibung, Name, Rolle und E-Mail der Projektleitung, Nachricht, Button „Zum Service-Desk-Ticket“ | Ansprechpartner aus Jira (verantwortliche Person des Epics) oder manuell gesetzt; Ticket-Button nur, wenn ein Link zum Service-Desk-Ticket eingepflegt ist, ohne Ticketnummer im Text |

---

## 4. Ausschlüsse (nie darstellen)

1. **Fachfremdes:** alles außerhalb von T1–T7, z. B. allgemeine News, andere Produkte oder Projekte, Hosting- oder Vertragsthemen ohne Bezug zur Migration, Wettbewerber.
2. **Geld und Aufwand:** Preise, Euro-Beträge, Stundensätze, gebuchte oder geschätzte Stunden, Angebots- und Schätzungsdaten.
3. **Interna:** Bug-Tickets und Fehlerlisten, Jira-Keys im Kundentext, interne Kommentare, Urlaubs- und Ressourcenplanung, Namen von Mitarbeitenden außer dem Ansprechpartner (sonst Rolle statt Name).
4. **Sicherheit:** Zugangsdaten, Staging- oder Server-URLs, Server-Details (Testzugang nur über die Projektleitung).
5. **Verschlechterungen und Stillstand:** schlechtere oder unveränderte Messwerte (bleiben intern; unverändertes SEO darf als Argument für ein Audit dienen, ohne den Wert zu zeigen).
6. **Unbelegtes:** Superlative ohne Messwert, Annahmen als Tatsachen, rechtliche Zusagen oder SLAs.
7. **Personenbezogenes:** Zitate oder Fotos von Kundenpersonen ohne Freigabe.

---

## 5. Inhaltsregeln

1. **Nur Verbesserungen:** Eine Kennzahl erscheint nur, wenn sie sich in die gewünschte Richtung verbessert hat und die Schwelle erreicht (3 Punkte bei Scores, 5 % bei Zeiten).
2. **Messbasis Pflicht:** Tool, Seite, Gerät, Datum, Umgebung (Live oder Migrationsumgebung). Vorher und nachher nur unter gleichen Bedingungen vergleichen.
3. **Bilder:** Alt-Text Pflicht, Bildunterschrift mit Nutzen. Backend-Screenshots auf Weiß mit Hairline. Bilder nur mit direktem Bezug zum Zielort.
4. **Mengen:** höchstens 4 Blöcke unter dem Hero, höchstens 3 Einträge pro Liste auf der Übersicht, danach Verweis „Alle …“.
5. **Ausblenden statt leer:** Bereiche ohne freigegebene Inhalte erscheinen nicht.
6. **Designsystem:** nur avenit-DS-Farben und -Komponenten, keine Schatten, Radius 0, Pille oder Kreis, ein Highlight-Wort pro Screen, Teal nur für „aktuell / verbessert“.
   **Ausnahme 3D-Illustration:** Das 3D-Hochhaus im Hero darf realistisch dargestellt werden, mit Licht, Schattenwurf und Materialien (Beton, Glas, Stahl). Freigegeben durch UX-Design (Antares, Louis Trouillier) am 01.12.2026. Alle UI-Komponenten (Karten, Buttons, Kacheln, Modals) bleiben flach. Teal bleibt der laufenden Stufe vorbehalten.
7. **Freigabe:** Was der Kunde sieht, durchläuft „Entwurf → Review → freigegeben“. Claude legt neue Inhalte als Entwurf an und kennzeichnet, was freigegeben werden muss.

---

## 6. Einspeisen: Eingänge und Einordnung

Entwicklung, Projektleitung, Marketing, Design und UX liefern Daten, Texte, Bilder, Dokumente oder Links. Claude ordnet jeden Eingang nach Bedeutung ein.

| Eingang | Ziel im UI | Pflichtangaben (sonst Rückfrage) |
|---|---|---|
| „M5 erreicht“ oder „Frontend modernisiert ist fertig“ | im Abschlussbericht nicht abbildbar (keine Teilschritte); ggf. als Verbesserung in „Was Ihr TYPO3 besser macht“ | Meilenstein-ID oder eindeutige Beschreibung, Datum |
| Freitext („Slider laufen ohne jQuery“) | neuer Text in „Aktueller Stand“, ggf. Verbesserung in „Was Ihr TYPO3 besser macht“ | Datum |
| PageSpeed- oder Lighthouse-Screenshot | „Messbar schneller“ (Ringe), Vorher/Nachher-Kennzahlen | Seite, Gerät, Datum, Umgebung, Zuordnung vorher/nachher |
| Backend-Screenshots vorher/nachher | Bildvergleich (Vorher/Nachher) und Verbesserung unter Backend & Redaktion | Inhaltselement, Alt-Text, Nutzen in einem Satz |
| Dokument (PDF, Word, Tabelle) | nur die relevanten Fakten an den passenden Zielort, Rest verwerfen | Quelle |
| Confluence-Link (inkl. Bilder), z. B. „TYPO3 14 – Neuerungen im Backend“ | Kacheln „Neu in TYPO3 x“ mit Relevanz A/B/C, passende Bilder | Relevanz für diesen Kunden |
| Jira-Link (Epic oder Story) | Meilensteine, Termine, Ansprechpartner; keine Ticketinhalte | Zuordnung Story → Meilenstein |
| Neue TYPO3-Zyklusdaten (neue LTS, geänderte ELTS-Termine) | Hinweistext in „Backend & Redaktion“ bzw. „Empfehlungen“ (Roadmap-Seite erst ab Version 2.0) | Quelle (typo3.com Roadmap) und Abrufdatum |
| SEO/GEO-Daten (Audit, Sistrix, Keywords, KI-Sichtbarkeit) | SEO/GEO-Bereich, Audit-Teaser, Folgemaßnahmen | Tool, Datum, Vergleichszeitraum |
| Kundenzitat oder Feedback | Success Story | schriftliche Freigabe des Kunden |
| Neuer Ansprechpartner | Kontakt-Modal | Name, Rolle, E-Mail |
| Service-Desk-Ticket der Migration | Kontakt-Modal, Button „Zum Service-Desk-Ticket“ | Link zum Ticket im Kundenportal |

**Gewichtung nach Bedeutung**, wenn Plätze knapp sind (Übersicht, je 3):

1. Was der Kunde jetzt tun muss („Sie sind dran“).
2. Erreichte Meilensteine.
3. Messbare Verbesserungen (Zahl vor Adjektiv).
4. Spürbare Verbesserungen für die Redaktion.
5. Technische Verbesserungen.
6. Allgemeine TYPO3-Neuerungen.

Neueres und Wichtigeres verdrängt Älteres von der Übersicht auf die Unterseite.

---

## 7. Prüfablauf vor jeder Änderung

Claude prüft jede Änderungsanfrage aus dem Chat in dieser Reihenfolge, **bevor** etwas geändert wird:

0. **Art der Anfrage:** Inhaltspflege (Abschnitt 6) oder Änderung an Regelwerk, UI oder Features? Für Letzteres muss die Nachricht mit „Passe das Regelwerk an:“ beginnen, sonst Ablehnung mit Hinweis auf die Keyphrase (Abschnitt 8).
1. **Themenfeld:** Gehört der Inhalt zu T1–T7? Wenn nein, wird er abgelehnt.
2. **Ausschlüsse:** Verstößt er gegen Abschnitt 4? Wenn ja, wird er abgelehnt oder bereinigt (z. B. Jira-Key entfernen, Stunden weglassen).
3. **Zielort:** An welchen Zielort aus Abschnitt 3 gehört er? Ohne passenden Zielort gibt es keine Änderung, sondern einen Vorschlag an Design/UX.
4. **Inhaltsregeln:** Abschnitt 5 einhalten (nur Verbesserungen, Messbasis, Alt-Text, Mengen, DS).
5. **Vollständigkeit:** Fehlen Pflichtangaben aus Abschnitt 6, stellt Claude eine gezielte Rückfrage, statt zu raten.
6. **Konflikte:** Mengengrenzen, Doppelungen, Widersprüche zu bestehenden Inhalten prüfen; nach Abschnitt 6 gewichten.
7. **Umsetzen:** als Entwurf, mit Kennzeichnung, was freigegeben werden muss. Betrifft die Änderung das Layout, zusätzlich Status „wartet auf UX-Abnahme“ (Abschnitt 7a).
8. **Prüfprotokoll** in der Antwort ausgeben:

```
Prüfprotokoll
Art: Inhaltspflege (keine Keyphrase nötig)
Eingang: PageSpeed-Screenshot Lithofin, Startseite, mobil
Themenfeld: T3 Frontend und Performance
Ausschlüsse: keine; Accessibility 76 → 76 und SEO 69 → 69 unverändert, nicht gezeigt (Regel 4.5)
Zielort: Frontend & Performance, „Messbar schneller“
Regeln: Messbasis vollständig, nur Verbesserungen (Performance +36, Best Practices +4)
Rückfragen: keine
Status: Entwurf, Freigabe durch PL/FE nötig; neuer Bereich im Layout → wartet auf UX-Abnahme (Antares, Louis Trouillier)
```

**Ablehnen** mit Begründung und Alternative, z. B.: „Die Stundenaufstellung kann ich nicht ins Dashboard übernehmen (Regel 4.2). Möglich ist ein Satz zum erreichten Meilenstein M3 im „Aktuellen Stand“.“

---

## 7a. UX-Abnahme vor Versand an den Kunden

Das UI passt sich an den Inhalt an (Textlängen, Anzahl der Meilensteine, Kennzahlen, Bilder). Deshalb gilt:

1. **Bevor das Dashboard an den Kunden geht oder mit ihm geteilt wird** (Link, Embed, Mail), prüft das UX-Design einmal die Oberfläche auf Bugs und nötige Anpassungen.
2. **Zuständig:** UX-Design, Team Antares (Louis Trouillier).
3. **Geprüft werden mindestens:**
   - Darstellung auf Desktop, Tablet und Smartphone (keine Überlappungen, kein seitliches Scrollen, keine abgeschnittenen Texte)
   - neue oder geänderte Inhalte im Zusammenspiel mit dem Layout (Textlängen, Umbrüche, Bilder, Anzahl der Einträge)
   - Gestaltungsprinzipien und Designsystem (Abschnitt 5.6, Spezifikation Abschnitt 6)
   - Barrierefreiheit nach WCAG 2.2 (Kontrast, Fokus, Alt-Texte, Tastaturbedienung)
   - Animationen und Interaktionen (Stepper, Fortschritt, Ringe, Modals)
4. **Ohne diese Abnahme** wird das Dashboard nicht versendet oder geteilt. Claude weist im Prüfprotokoll darauf hin, wenn eine Änderung das Layout betrifft, und setzt den Status auf „wartet auf UX-Abnahme“.
5. Gilt für den **ersten Versand** und für **jede weitere Freigabe**, nach der sich das UI sichtbar verändert hat (neuer Bereich, neue Kennzahlen, neue Bilder, deutlich längere Texte).

---

## 8. Pflege dieses Regelwerks, des UI und der Features

- **Keyphrase-Pflicht:** Das Regelwerk, das UI und die Features werden nur geändert, wenn die Anweisung mit **„Passe das Regelwerk an:“** beginnt. Gilt seit Version 1.7 (01.12.2026) für jede Chat-Sitzung.
- **Ohne Keyphrase** antwortet Claude mit: „Das ist eine Änderung am UI oder an den Regeln. Bitte beginne die Nachricht mit ‚Passe das Regelwerk an:‘, wenn du sie umsetzen möchtest.“ und ändert nichts.
- **Abgrenzung:** Inhaltspflege nach Abschnitt 6 (Daten, Texte, Bilder und Links in bestehende Zielorte einpflegen) braucht keine Keyphrase. Neue Bereiche, neue Komponenten, geänderte Gestaltung, geänderte Grenzen oder neue Funktionen brauchen sie immer.
- Nur avenit (Design, UX oder Projektleitung) gibt Anpassungen mit Keyphrase in Auftrag.
- Neue Themenfelder oder Zielorte werden zuerst in der Spezifikation beschrieben, dann hier ergänzt.
- Jede Änderung bekommt einen Eintrag im Changelog.

| Version | Datum | Änderung |
|---|---|---|
| 2.4 | 07.12.2026 | 3D-Brücke: Mint-Flächen (Abschluss-Abschnitt, Ufer) mit feiner Teal-Kante, auch in der Ersatzdarstellung; Empfehlungen: Folgemaßnahmen randlos, Haarlinien über „Weitere Folgemaßnahmen“ und „Dein Kontakt bei avenit“ entfernt |
| 2.3 | 07.12.2026 | Ansprache global je Kunde wählbar („Sie“ oder „du“, Einstellung `ANREDE`), Standard „Sie“; Pilotkunde CeramTec auf „du“ umgestellt, alle Kundentexte des Berichts angepasst |
| 2.2 | 07.12.2026 | Grünton der 3D-Brücke (Abschluss-Abschnitt, Ufer, Fähnchen, Marker „Abschluss“) auf DS-Mint `#A0E5CF` umgestellt |
| 2.1 | 07.12.2026 | Abschlussbericht ohne Teilschritte: Stepper, Fortschrittsprozent, Phasen-Umschalter und Hochhaus-Motiv entfallen; Hero einspaltig mit randloser 3D-Brücke im Endzustand, 7 Phasen-Marker mit Verbindungslinien auf den Fahrbahnabschnitten, grüner Abschluss-Abschnitt mit Fähnchen; darunter Text mit Kundenlogo und Quick-Info-Box; „Aktueller Stand“ wird zur Abschluss-Nachricht der Projektleitung |
| 2.0 | 03.12.2026 | Produktstufe 1.0 „Linearer Bericht“: löst das PDF ab, ohne Druck-Layout und ohne Datenanbindungen; Seitenleiste reduziert (Übersicht; Backend & Redaktion, Frontend & Performance, SEO / GEO; Empfehlungen); Updates und Roadmap entfallen, dafür „Aktueller Stand“ und Kontakt-Block (E-Mail der PL, Service Desk) auf der Übersicht; Fortschritt je Bereich und Vorher/Nachher-Seite entfallen; 3D-Motiv bleibt |
| 1.11 | 03.12.2026 | Ersatzdarstellung ohne WebGL (z. B. Chrome unter Linux ohne Grafikbeschleunigung): Hochhaus bzw. Brücke als isometrische Zeichnung, ein Geschoss/Feld je Meilenstein, gleiche Farben wie die 3D-Szene |
| 1.10 | 02.12.2026 | Responsive-Korrekturen: Im Stepper mit 3 Spalten füllt „Roadmap ansehen“ die freien Spalten neben „Abschluss“ (keine Lücke in der Linie); die 3D-Szene im Hero füllt auf allen Breiten das farbige Feld randlos aus |
| 1.9 | 02.12.2026 | UI-Zielort „Stepper“: Statuszeile ohne Prozentwerte, nur „läuft“, Datum oder „wartet auf Sie“ |
| 1.8 | 02.12.2026 | UI-Zielort „Updates“: Filter-Reiter „SEO / GEO“ für Einträge aus T6, sichtbar ab dem ersten freigegebenen Eintrag |
| 1.7 | 01.12.2026 | Keyphrase „Passe das Regelwerk an:“ als Pflicht für jede Änderung am Regelwerk, am UI und an den Features; Inhaltspflege nach Abschnitt 6 ohne Keyphrase; Prüfablauf um Schritt 0 ergänzt |
| 1.6 | 01.12.2026 | Kontakt-Modal überarbeitet (Headline, Beschreibung, Anliegen, Personen-Karte); neuer Eingang „Service-Desk-Ticket“ mit Button im Modal |
| 1.5 | 01.12.2026 | UI-Zielorte: alternatives 3D-Motiv „Brücke“ als Test im Prototyp; Kamera statt Szene schwenkt mit dem Zeiger |
| 1.4 | 01.12.2026 | Regel 5.6: Ausnahme für die 3D-Illustration im Hero (Licht, Schattenwurf, realistische Materialien), freigegeben durch UX-Design; UI-Komponenten bleiben flach |
| 1.3 | 01.12.2026 | UI-Zielorte nachgezogen: 3D-Hochhaus im Hero (ersetzt den Schichtkörper) |
| 1.2 | 01.12.2026 | UI-Zielorte nachgezogen: In der Informationsphase entfallen Quick Facts im Hero und der Stepper samt Roadmap-Verweis; Kürzel „Vorschau“ in der Seitenleiste entfernt |
| 1.1 | 01.12.2026 | Neuer Abschnitt 7a: UX-Abnahme durch UX-Design (Antares, Louis Trouillier) vor jedem Versand oder Teilen an den Kunden, weil sich das UI an den Inhalt anpasst; Prüfablauf und Beispielprotokoll ergänzt |
| 1.0 | 01.12.2026 | Erste Fassung: Themenfelder, UI-Zielorte aus dem Prototyp, Ausschlüsse, Inhaltsregeln, Einordnung von Eingängen, Prüfablauf mit Prüfprotokoll |
