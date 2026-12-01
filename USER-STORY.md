# User Story: Migrations-Dashboard als lebendes Kunden-UI

| | |
|---|---|
| Epic | [AVAP-811](https://avenit.atlassian.net/browse/AVAP-811) „Migrationen – Mehrwerte für Kunden sichtbar und erlebbar machen“ |
| Stand | 01.12.2026 |
| Verantwortlich UX/UI | Louis Trouillier (Team Antares) |
| Prototyp (Kundenansicht) | https://claude.ai/artifact/2QXmXYbMEd3PqwWg26aMLt |
| Pflege-Anleitung (intern) | https://claude.ai/artifact/1Kmmbc7dwss51VvoPYR62a |
| Repository | `louistrouillier-avenit/customer_experience_migration`, Branch `claude/optimistic-davinci-4abgof` |

---

## Story

**Als** Kundin oder Kunde einer TYPO3-Migration (Redaktion oder Entscheider)
**möchte ich** jederzeit sehen, wo meine Migration steht, was dadurch besser wird und was als Nächstes passiert,
**damit** ich die Migration als Investition mit messbarem Nutzen erlebe und nicht als reinen Versionswechsel, der „einfach Geld kostet“.

**Als** avenit-Team (Projektleitung, Backend, Frontend, Marketing, Design, UX)
**möchten wir** dieses Dashboard ohne eigene Pflegeoberfläche einfach per Chat mit Claude befüllen,
**damit** der Kunde ohne Zusatzaufwand einen aktuellen, verlässlichen und regelkonformen Stand bekommt.

---

## Problem heute

Der Kunde erlebt drei Berührungspunkte: Projektstart, „ist fertig“, Livegang. Was technisch besser wird, bleibt unsichtbar. Die Begründung „ELTS wird teuer“ wirkt wie Angstmache. Bestandskunden fragen, warum sie überhaupt migrieren sollen.

---

## Lösung: ein lebendes UI

Das Dashboard ist eine **reine Kunden-Oberfläche** (eigenes Hosting, Claude-Link oder Embed). Es gibt keine interne Ansicht und kein Pflege-Backend. Stattdessen:

1. **Das Team befüllt das UI im Chat mit Claude.** Entwickler melden „M5 erreicht“, Frontend liefert PageSpeed-Screenshots, Marketing SEO/GEO-Werte, die Projektleitung den Service-Desk-Link oder einen Confluence-Beitrag. Kopierbare Vorlagen dafür stehen in der Pflege-Anleitung.
2. **Claude ordnet jeden Eingang ein:** Zu welchem Themenfeld gehört er? Wohin im UI? Fehlen Angaben? Ist er kundentauglich? Dann wird er als Entwurf eingepflegt.
3. **Das UI passt sich dem Inhalt an.** Fortschritt, Stepper, 3D-Objekt und Kacheln rechnen sich aus den Meilensteinen neu. Leere Bereiche werden ausgeblendet, neue Inhalte verdrängen ältere von der Übersicht auf die Unterseite.
4. **Leitplanken sorgen dafür, dass es dabei nicht ausfranst:** das Regelwerk, die Freigabe und die UX-Abnahme vor jedem Versand.

„Lebend“ heißt also: Das UI wächst mit dem Projekt und mit den Beiträgen des Teams, bleibt aber immer im festen Rahmen von Regelwerk und Designsystem.

---

## Das Regelwerk (`REGELWERK.md`)

Das Regelwerk ist das Herzstück. Es ist die verbindliche Grundlage, gegen die Claude **jede** Änderung prüft, bevor sie umgesetzt wird. Es speist sich aus dem UI: Jeder Bereich des Dashboards ist dort als Zielort mit Grenzen beschrieben.

**Warum es wichtig ist:**
- Das Dashboard bleibt fokussiert. Es beantwortet nur: *Wo steht meine Migration, was wird besser, was kommt als Nächstes?*
- Kein Teammitglied muss Gestaltungs- oder Formulierungsregeln kennen. Claude wendet sie an und erklärt Ablehnungen.
- Interna und Fehler landen nicht beim Kunden.
- Das Ergebnis ist nachvollziehbar, weil zu jeder Änderung ein Prüfprotokoll entsteht.

**Inhalt des Regelwerks:**

| Abschnitt | Inhalt |
|---|---|
| Themenfelder (Whitelist) | T1 Fortschritt, T2 TYPO3-Backend und Redaktion, T3 Frontend und Performance, T4 Technik und Qualität, T5 TYPO3-Lebenszyklen, T6 SEO/GEO und Sichtbarkeit, T7 Ergebnis und Kundenstimme |
| UI-Zielorte | was in welchen Bereich darf und mit welchen Grenzen (z. B. höchstens 3 Updates auf der Übersicht, Fortschritt nur aus Meilensteinen) |
| Ausschlüsse | keine Preise und Stunden, keine Bugs und Jira-Keys, keine Verschlechterungen, keine Zugangsdaten, nichts Fachfremdes, keine Zitate ohne Freigabe |
| Inhaltsregeln | nur Verbesserungen mit Messbasis, Alt-Texte, Mengengrenzen, Designsystem (mit Ausnahme für die 3D-Illustration) |
| Einspeisen | welcher Eingang wohin gehört und welche Pflichtangaben nötig sind; Gewichtung nach Bedeutung |
| Prüfablauf | Schritt 0 bis 8 mit Prüfprotokoll in jeder Antwort |
| UX-Abnahme | vor jedem Versand an den Kunden prüft UX-Design (Antares, Louis Trouillier) die Oberfläche |

**Keyphrase:** Das Regelwerk, das UI und die Features ändern sich **nur**, wenn eine Nachricht mit **„Passe das Regelwerk an:“** beginnt. Die normale Inhaltspflege (Meilensteine, Updates, Messungen, Bilder, Links) braucht keine Keyphrase. So kann das ganze Team befüllen, aber nur bewusst und ausdrücklich am Rahmen gedreht werden. Claude liest das Regelwerk über `CLAUDE.md` in jeder Sitzung automatisch.

---

## Was das UI kann (Prototyp)

| Bereich | Funktion |
|---|---|
| Übersicht | Hero mit Gesamtfortschritt und „Als Nächstes“, Quick Facts, Platz für das Kundenlogo, 3D-Objekt (Hochhaus im Bau, alternativ Brücke von TYPO3 12 zu 14); Stepper mit 7 Stufen und Info-Tooltips; Fortschritt je Bereich; letzte Updates; „Was Ihr TYPO3 besser macht“ |
| Roadmap & Phasen | LTS/ELTS-Zeitachse mit Tabellenalternative, Aufwand S/M/L, Empfehlung der Projektleitung |
| Updates | vollständiger Feed mit Filter |
| Backend & Redaktion | Verbesserungen und TYPO3-Neuerungen mit Relevanz |
| Frontend & Performance | große Zahlenwerte (Lighthouse-Ringe vorher → nachher) und Verbesserungen |
| Vorher / Nachher | Kennzahlen, Bildvergleich, Success Story, Audit-Teaser |
| Nächste Schritte | SEO/GEO-Audit und bis zu 3 Folgemaßnahmen |
| Kontakt-Modal | Projektleitung (aus Jira oder manuell), Nachricht, Button zum Service-Desk-Ticket |

**Querschnitt:**
- Meilenstein-Logik M1–M10 nach der realen Struktur von HAE-260.
- Sie-Ansprache.
- avenit Design System.
- Fluid und responsiv mit Skalierung ab 1600 px.
- Barrierefreiheit nach WCAG 2.2.
- Weiche, gestaffelte Animationen; bei „Bewegung reduzieren“ statisch.

**Meilensteine (Migrationsphase):**

| | Meilenstein | Bereich |
|---|---|---|
| M1 | Projekt aufgesetzt | Backend |
| M2 | TYPO3 14 lauffähig | Backend |
| M3 | Funktionen & Schnittstellen migriert | Backend |
| M4 | Inhalte & Redaktion migriert | Backend |
| M5 | Frontend modernisiert | Frontend |
| M6 | Testmigration mit echten Daten | Backend |
| M7 | Interne Qualitätssicherung abgeschlossen | QA |
| M8 | Übergabe zum Kundentest | QA (Kunde aktiv) |
| M9 | Rückmeldungen umgesetzt, Livegang freigegeben | QA |
| M10 | Livegang | Go-live |

---

## Rollen und Ablauf

| Rolle | Liefert |
|---|---|
| Backend / Frontend | erreichte Meilensteine, Updates, Backend-Screenshots vorher/nachher, PageSpeed-Messungen |
| Projektleitung | Termine, Jira-Epic, Ansprechpartner, Service-Desk-Link, Freigaben |
| Marketing | SEO/GEO-Werte, Audit-Ergebnisse, Success Stories mit Freigabe |
| Design / UX | Gestaltung, Änderungen am Rahmen (mit Keyphrase), UX-Abnahme vor Versand |

**Ablauf:**
1. Eingang im Chat (Vorlage aus der Pflege-Anleitung).
2. Claude prüft nach dem Regelwerk und gibt ein Prüfprotokoll aus.
3. Der Inhalt wird als Entwurf eingepflegt.
4. Projektleitung oder UX geben frei.
5. Bei Layout-Änderungen folgt die UX-Abnahme.
6. Versand oder Teilen an den Kunden.

---

## Akzeptanzkriterien

- [ ] Die Kundenansicht zeigt alle Screens oben; leere Bereiche werden ausgeblendet.
- [ ] Fortschritt, Stepper, Kacheln und 3D-Objekt berechnen sich ausschließlich aus den Meilensteinen M1–M10.
- [ ] Jede Chat-Änderung wird gegen `REGELWERK.md` geprüft und mit Prüfprotokoll beantwortet.
- [ ] Änderungen an Regelwerk, UI oder Features erfolgen nur mit der Keyphrase „Passe das Regelwerk an:“.
- [ ] Inhalte außerhalb der Themenfelder T1–T7 und alle Ausschlüsse werden abgelehnt, mit Begründung und Alternative.
- [ ] Kennzahlen erscheinen nur bei Verbesserung und mit vollständiger Messbasis.
- [ ] Vor jedem Versand an den Kunden liegt die UX-Abnahme vor.
- [ ] Das UI erfüllt WCAG 2.2 AA und funktioniert von 320 px bis Großbildschirm ohne seitliches Scrollen.
- [ ] Das Kontakt-Modal zeigt die Projektleitung aus Jira oder den manuell gesetzten Kontakt; der Service-Desk-Button erscheint nur mit hinterlegtem Link.
- [ ] Die Pflege-Anleitung enthält Vorlagen für alle Eingänge aus Regelwerk Abschnitt 6.

---

## Offene Punkte

1. **Technische Basis und Hosting:** eigenes Hosting, Claude-Link oder Embed im Kundenportal?
2. **Datenhaltung:** Wo liegen Inhalte und Meilensteine dauerhaft? Im Prototyp sind sie Beispieldaten im Code.
3. **Jira-Anbindung:** Sollen Meilensteine automatisch „erreicht“ sein, wenn alle zugeordneten Stories fertig sind? Und soll der Ansprechpartner automatisch aus dem Epic kommen?
4. **„Anfrage senden“:** Geht die Anfrage per Mail an die Projektleitung, als Jira- oder Service-Desk-Eintrag oder beides?
5. **Messstandard Performance:** Tool, Gerät, Seiten und Zeitpunkt verbindlich festlegen.
6. **3D-Motiv:** Hochhaus oder Brücke als Standard? Die Brücke ist als Test umschaltbar.
7. **Echte Inhalte:** Kundenlogo, Backend-Screenshots (aktuell schematisch), echte Kennzahlen und Zitat für CeramTec oder den ersten Pilotkunden.
8. **Freigabe-Workflow:** Wie wird „Entwurf → Review → freigegeben“ technisch abgebildet?

---

## Artefakte im Repository

| Datei | Zweck |
|---|---|
| `prototyp/migrations-dashboard.html` | Kunden-Oberfläche (Prototyp) |
| `prototyp/pflege-anleitung.html` | Anleitung und Prompt-Vorlagen für das Team |
| `REGELWERK.md` | verbindliche Regeln, Prüfablauf, Keyphrase |
| `CLAUDE.md` | sorgt dafür, dass Claude das Regelwerk in jeder Sitzung anwendet |
| `spezifikation/spezifikation-migrations-dashboard.md` | Spezifikation (Komponenten, Datenmodell, Gestaltungsprinzipien) |
