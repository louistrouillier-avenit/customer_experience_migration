# Backlog Version 2.0 – Migrations-Dashboard

Version 1.0 ist der **lineare Migrationsbericht** (`prototyp/linearer-bericht.html`): löst das PDF ab, wird in Claude befüllt und gepusht, je Kunde auf einer eigenen, nicht erratbaren Subdomain, ohne Datenanbindungen. Alles, was darüber hinausgeht, sammelt dieses Backlog für Version 2.0. Ausgangspunkt für 2.0 ist der Prototyp `prototyp/migrations-dashboard.html` (Branch `claude/optimistic-davinci-4abgof`).

Stand: 03.12.2026

## Aus Version 1.0 bewusst ausgelassen

| Thema | In 2.0 vorhanden als | Warum nicht in 1.0 |
|---|---|---|
| Updates-Feed „Was zuletzt passiert ist“ (mit Filtern inkl. SEO / GEO) | Übersicht und eigener Screen „Updates“ | Ein Bericht braucht nur den aktuellen Stand; in 1.0 ersetzt durch „Aktueller Stand“ |
| Roadmap & Phasen | eigener Screen, Stepper-Link „Roadmap ansehen“ | Zu viel Tiefe für einen Abschlussbericht |
| Vorher / Nachher | eigener Screen | Inhalte stecken in Backend und Frontend |
| Fortschritt je Bereich (Kacheln) | Übersicht | Detailgrad noch nicht entschieden (siehe unten) |

## Neue Anforderungen aus dem Feedback

1. **Projektgesundheit über die Migration hinaus:** globale Dashboard-Ebene je Kunde (Wartung, Sicherheit, Performance, Laufzeiten), die Migration ist ein Projekt darin.
2. **ahrefs-Anbindung (Marketing):** Sichtbarkeit, Rankings und Backlinks automatisch statt per Auszug. Bis dahin liefert das Marketing Auszüge zur laufenden Migration CeramTec (erwartet in ca. 2,5 Wochen) für die SEO-/GEO-Seite in 1.0.
3. **Produkte platzieren:** z. B. KI-Kennzeichnung als Folgemaßnahme mit eigener Detailseite, ohne Werbewirkung im Fortschrittsteil.
4. **Detailgrad des Fortschritts:** Wer legt fest, wie genau Fortschritt gezeigt wird (Stufen, Meilensteine, Prozent)? Vorschlag: Die Projektleitung entscheidet je Projekt, UX gibt die Darstellungsstufen vor und nimmt ab.
5. **Nachrichten vom Kunden an avenit:** nur über Service-Desk-Integration oder Link, kein eigener Nachrichtenkanal im Dashboard.
6. **Infophase für Neukunden:** Vertrauensaufbau vor der Beauftragung (Referenzen, Ablauf, Ansprechpersonen, was den Kunden erwartet).
7. **Datenschutz:** Reportings aus Kanälen (Analytics, Search Console, Social) sind problematisch oder nicht möglich. Vor jeder Anbindung klären: Rechtsgrundlage, Auftragsverarbeitung, Speicherort, Löschfristen.
8. **Datenanbindungen allgemein:** Jira (Meilensteine), Lighthouse/CrUX (Performance), Service Desk (Tickets), ahrefs (SEO). Jede Anbindung ersetzt einen Pflegeschritt in Claude.

## Offene Fragen

- Hosting und Zugang: bleibt es bei nicht erratbaren Subdomains oder braucht 2.0 ein Login?
- Wer pflegt den „Aktuellen Stand“ bzw. die Updates, und wie oft?
- Wie wird aus mehreren Berichten (1.0) eine Kundenhistorie (2.0)?
