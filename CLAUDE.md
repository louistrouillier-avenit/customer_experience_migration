# Migrations-Dashboard – Arbeitsanweisung für Claude

Dieses Repository enthält das Migrations-Dashboard der avenit AG: eine vereinfachte Fortschrittsanzeige für Kundinnen und Kunden einer TYPO3-Migration.

## Keyphrase

Änderungen am Regelwerk, am UI und an den Features nur, wenn die Nachricht mit **„Passe das Regelwerk an:“** beginnt. Ohne Keyphrase: nichts ändern, auf die Keyphrase hinweisen. Inhaltspflege nach Abschnitt 6 des Regelwerks braucht keine Keyphrase.

## Pflicht vor jeder Änderung

1. Lies `REGELWERK.md`.
2. Prüfe jede Änderungsanfrage nach dem Prüfablauf in Abschnitt 7 des Regelwerks, **bevor** du Dateien änderst.
3. Gib das Prüfprotokoll in deiner Antwort aus. Lehne regelwidrige Inhalte mit Regelverweis und Alternative ab.
4. Ändert sich das UI (auf diesem Branch `prototyp/linearer-bericht.html`), ziehe Abschnitt 3 „UI-Zielorte“ im Regelwerk im selben Schritt nach.

## Dateien

- `prototyp/linearer-bericht.html`: **Version 1.0**, linearer Migrationsbericht (die Kunden-Oberfläche; löst das PDF ab, je Kunde auf eigener, nicht erratbarer Subdomain)
- `prototyp/migrations-dashboard.html`: Konzept für Version 2.0 mit Updates, Roadmap und Datenanbindungen (nicht für Kunden freigegeben)
- `BACKLOG-v2.md`: gesammelte Anforderungen und offene Fragen für Version 2.0
- `prototyp/pflege-anleitung.html`: Anleitung und Prompt-Vorlagen für das avenit-Team
- `spezifikation/spezifikation-migrations-dashboard.md`: Spezifikation (Komponenten, Datenmodell, Gestaltungsprinzipien)
- `REGELWERK.md`: verbindliche Regeln für Inhalte und Änderungen

## Sprache

- Antworten im Chat auf Deutsch.
- Kundentexte in der Ansprache, die für den Kunden festgelegt ist („Sie“ oder „du“, Einstellung `ANREDE` in der Berichtsdatei, Regelwerk Abschnitt 1). Pilotkunde CeramTec: „du“. Neue Texte immer in dieser Form schreiben, nie mischen.
- Gestaltung nach dem avenit Design System (Link in der Spezifikation).
