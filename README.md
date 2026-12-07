# Staycare – Website

Patienten-App & Klinik-Cockpit für Privatkliniken. Ein Produkt von enaible.

## Aufbau

| Ordner | Inhalt | Online? |
|---|---|---|
| `public/` | Splash Page, Datenschutzerklärung, Live-Demo | Ja, wird von Cloudflare ausgeliefert |
| `entwurf/` | Volle Website und Impressum (noch mit Platzhaltern) | Nein |

## Dokumentation

Alles Weitere steht in [`docs/`](docs/README.md): Entscheidungen, Architektur, Betrieb und Datenschutz. Änderungen im [`CHANGELOG.md`](CHANGELOG.md).

## Veröffentlichen

Cloudflare Workers ist mit diesem Repository verbunden. Jede Änderung auf `main` wird automatisch gebaut und auf staycare.app veröffentlicht. Die Einstellungen stehen in `wrangler.jsonc`.

Vor dem öffentlichen Start: Impressum mit ladungsfähiger Anschrift ergänzen und nach `public/` verschieben.
