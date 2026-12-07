# Staycare – Dokumentation

Staycare ist eine Patienten-App mit Klinik-Cockpit für Privatkliniken. Ein Produkt von enaible.

Diese Dokumentation liegt bewusst im Repository („Docs as Code“, siehe [ADR 0001](adr/0001-docs-as-code.md)). Jede Änderung am Produkt bringt die passende Änderung an der Doku mit.

## Inhalt

| Bereich | Wofür | Stand |
|---|---|---|
| [Entscheidungen (ADRs)](adr/README.md) | Was wir entschieden haben und warum | laufend |
| [Architektur](architektur.md) | Bausteine, Datenflüsse, wo welche Daten liegen | Pilotstand |
| [Betrieb](betrieb.md) | Deployen, Zugänge, was bei Störungen zu tun ist | Grundgerüst |
| [Datenschutz & Sicherheit](datenschutz/README.md) | Unterlagen für Kliniken und Datenschutzbeauftragte | in Arbeit |
| [Änderungsprotokoll](../CHANGELOG.md) | Was sich wann geändert hat | laufend |

## Begriffe

- **Patienten-App**: Web-App (PWA) für Patient:innen während des Aufenthalts: Therapieplan, Änderungen, Essenswahl, Anliegen, Nachrichten.
- **Klinik-Cockpit**: Oberfläche für das Team der Klinik: Plan- und Ausfallsteuerung, Anliegen, Mitteilungen, Küche, Inhalte.
- **Anliegen**: Beschwerden, Hinweise und Lob von Patient:innen oder Zuweisern, die im Cockpit an zuständige Stellen verteilt und nachverfolgt werden.
- **Pilotklinik**: die erste Klinik, in der Staycare im Pilotbetrieb läuft. Wird in Unterlagen für Dritte nicht namentlich genannt.
- **Live-Demo**: öffentlich zugängliche Fassung von App und Cockpit mit ausschließlich erfundenen Daten („Klinik am See“).
