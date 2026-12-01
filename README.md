# avenit-migrations-dashboard

Migrations-Dashboard der avenit AG: macht TYPO3-Migrationen für Kunden sichtbar und nachvollziehbar, von der Informationsphase (LTS/ELTS-Roadmap) über den Fortschritt bis zum Vorher/Nachher-Nachweis (Performance, Backend, SEO/GEO). Im avenit Corporate Design, gemeinsam und KI-gestützt pflegbar.

Die verbindliche Grundlage ist die [Spezifikation v1.0](docs/spezifikation-migrations-dashboard.md). Diese README fasst sie zusammen; bei Abweichungen gilt die Spezifikation.

## Problem und Ziel

Bei TYPO3-Migrationen erlebt der Kunde heute drei Momente: Projektstart, „ist fertig“, Livegang. Was technisch besser wird, bleibt unsichtbar, und die Migration wirkt wie eine Pflichtaufgabe, die vor allem Geld kostet.

Das Dashboard ändert das. Pro Kunde und Migration zeigt es,
- **was zu erwarten ist:** warum und wann migrieren, wie aufwändig,
- **wo die Migration steht:** Fortschritt und der nächste Schritt,
- **was messbar besser geworden ist:** nur Verbesserungen, mit Messbasis,
- **warum das eigene TYPO3 besser ist als Standard-TYPO3,**
- **was sinnvoll als Nächstes kommt:** z. B. ein SEO/GEO-Audit.

Bezug: Jira-Epic [AVAP-811](https://avenit.atlassian.net/browse/AVAP-811).

## Phasen

| Phase | Inhalt |
|---|---|
| **Information** | LTS/ELTS-Roadmap aus der [offiziellen TYPO3-Roadmap](https://typo3.com/typo3-cms/development-roadmap/roadmap), Empfehlung „jede LTS mitnehmen, mindestens jede zweite“, Aufwand S/M/L, Vorschau auf die Verbesserungen |
| **Migration** | Stufen Analyse → Backend → Frontend → QA und Kundentest → Go-live; Fortschritt je Bereich, Update-Feed, immer genau ein nächster Schritt |
| **Abschluss** | Vorher/Nachher-Nachweis (z. B. Lighthouse Performance Schneider 49 → 76, Lithofin 52 → 88; aufgeräumte Backend-Masken bei CeramTec), Success Story, Folgemaßnahmen, Empfehlung SEO/GEO-Audit |

## Zielgruppen und Rollen

**Kunde (liest):** Redakteur:innen wollen wissen, ob danach alles stressfrei läuft und was sich im Alltag ändert. Entscheider:innen (Marketing, Budget) wollen wissen, warum jetzt und was es messbar bringt.

**avenit (pflegt):**

| Rolle | Pflegt |
|---|---|
| Projektleitung (PL) | Stammdaten, Phasen, Termine, Empfehlung, Folgemaßnahmen; Freigabe für die Kundensicht |
| Backend (BE) | BE-Aufgaben, Backend-Verbesserungen, Vorher/Nachher-Screenshots, TYPO3-Neuerungen im Baukasten |
| Frontend (FE) | FE-Aufgaben, FE-Verbesserungen, Performance-Messungen |
| Marketing (MK) | SEO/GEO-Kennwerte und Audits, Success Stories inkl. Zitatfreigabe |
| Design | Backend-Branding, visuelle Beispiele |
| UX | Konsistenz- und Ton-Review vor jeder Freigabe, Auswahl dessen, was der Kunde realistisch nutzt |

## Projektstruktur

Inhalte liegen als kleine Dateien im Repo: **ein Eintrag = eine Datei**, Markdown mit YAML-Kopf oder reines YAML. So können mehrere Personen und die KI parallel pflegen.

```
avenit-migrations-dashboard/
  README.md
  docs/
    spezifikation-migrations-dashboard.md   # verbindliche Spezifikation v1.0
  baukasten/                                # projektübergreifend, wiederverwendbar
    typo3-versionen.yaml                    # LTS/ELTS-Daten je Version
    features/v14/*.md                       # TYPO3-Neuerungen je Version
    verbesserungen/*.md                     # avenit-Mehrwerte als Bausteine
    folgemassnahmen/*.md                    # Angebotsbausteine
  migrationen/
    <kunde>-<zielversion>/                  # z. B. ceramtec-t14
      migration.yaml                        # Stammdaten, Phasen, Termine
      aufgaben.yaml                         # Aufgaben je Bereich (alternativ Jira-Import)
      updates/<datum>-<thema>.md            # Feed-Einträge mit Text und Bildern
      verbesserungen/*.md                   # Vorher/Nachher, Kundensatz, Beleg
      messungen/*.yaml                      # Kennzahlen vorher/nachher mit Messbasis
      stories/*.md                          # Success Stories
      medien/                               # Screenshots, Bilder
```

Wo der Anwendungscode liegt, ist offen (siehe Status). Beispiel für einen Update-Eintrag:

```markdown
---
typ: update
datum: 2026-11-10
rolle: BE
bereich: backend
bilder:
  - datei: medien/ceramtec-media-typo3-14.png
    alt: Eingabemaske „(Textbox) Media“ in TYPO3 14 mit nur einem Bildfeld
sichtbarkeit: kunde
status: review
---
Stage, Banner, Textbox-Media, Galerie und Slider laufen auf TYPO3 14.
Felder, die im Frontend nie etwas bewirkt haben, sind entfernt.
```

Alle Entitäten, Pflichtfelder und Validierungsregeln stehen in Abschnitt 9 der Spezifikation.

## Pflege-Workflow

1. **Erfassen:** Jede Rolle legt Einträge an, entweder direkt als Datei oder als Freitext bzw. Screenshot an die KI im Coworking-Projekt. Die KI erzeugt daraus einen Eintrag mit `status: entwurf` und fragt fehlende Pflichtfelder nach.
2. **Prüfen:** Automatisch geprüft werden Pflichtfelder, Alt-Texte, die Regel „nur Verbesserungen zeigen“, Ton und die Gestaltungsregeln.
3. **Freigeben:** UX prüft Konsistenz und Ton, PL gibt frei (`status: freigegeben`). Kunden sehen nur Einträge mit `sichtbarkeit: kunde` **und** `status: freigegeben`.
4. **Teilen:** PL schickt den Kunden-Link an den Touchpoints der Phasen.
5. **Wiederverwenden:** Gute Einträge wandern in den `baukasten/`.

**Nur Verbesserungen zeigen:** Kennzahlen erscheinen beim Kunden nur, wenn sie sich messbar verbessert haben; unveränderte Werte bleiben intern sichtbar. Jede gezeigte Zahl nennt ihre Messbasis.

## Gestaltung

Verbindlich ist das **avenit Design System** ([Styleguide](https://claude.ai/artifact/5Nkf3S4R59sdB4T7tkFebG?sk=Ta_Rue6HIyruQiynDJ32Nw)): Schwarz/Weiß als Konstante, eine Pastellfläche pro Section, Poppins, keine Schatten, Radius nur eckig, Pille oder Kreis, keine Kursiven.

Das UI ist maximal aufgeräumt und folgt den Gestaltgesetzen:
- ein Fokuspunkt und eine primäre Aktion pro Screen,
- höchstens vier Inhaltsblöcke und drei Listeneinträge auf Übersichten,
- Farbe nur mit Bedeutung,
- Gruppierung über Abstand vor Linie vor Box.

Jeder Screen besteht vor der Freigabe den Unschärfe-, Graustufen- und Löschtest. Details stehen in Abschnitt 6 (Gestaltungsprinzipien) und 8 (Design-Tokens) der Spezifikation.

## Status

- **Spezifikation v1.0:** Informationsarchitektur, Komponentenkatalog, Datenmodell, Gestaltungsprinzipien und Erweiterungspunkte stehen.
- **Designpart folgt:** Layouts, Wireframes und Mockups entstehen in einem eigenen Schritt.
- **Technische Basis offen:** Ob das Dashboard eine eigenständige Web-App, eine Seite im TYPO3 oder eine Lösung im KI-Tool wird, ist noch nicht entschieden. Ebenso offen sind der Kundenzugang (Link oder Login) und eine Jira-Anbindung. Deshalb gibt es hier noch keine Installations- oder Build-Anleitung.
- Alle offenen Fragen: Abschnitt 17 der Spezifikation.

## Mitwirken

- Inhalte im Format aus Abschnitt 9 anlegen, immer zuerst als `status: entwurf`; Bilder nur mit Alt-Text.
- Kundentexte: Du-Ansprache, kurz, konkret, Nutzen statt Fachbegriff, keine Angst-Kommunikation (Abschnitt 5).
- Neue Komponenten oder Screens nur mit Eintrag im Komponentenkatalog (Abschnitt 7), inklusive Zuständen, und nach Review durch Design und UX.
- Erweiterungen nach Abschnitt 14: keine neuen Farben außerhalb des Designsystems, Löschtest bestehen, Mengengrenzen einhalten.
- Keine internen Ticketnummern oder Staging-URLs in Kundentexten.
