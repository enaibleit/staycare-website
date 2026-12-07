# 0003 – Website über Cloudflare Workers, Deploy über GitHub

- **Status:** angenommen
- **Datum:** 07.12.2026

## Kontext

Website, Splash Page und Live-Demo sind statische Dateien. Bisher wurden sie als ZIP von Hand in Cloudflare hochgeladen. Das ist fehleranfällig, besonders vom Handy aus, und hinterlässt keine Versionsgeschichte.

## Entscheidung

- Die Dateien liegen im Repository `enaibleit/staycare-website`.
- Cloudflare Workers (Worker `staycare-website`) ist mit dem Repository verbunden und veröffentlicht jede Änderung auf `main` automatisch.
- Ausgeliefert wird nur der Ordner `public/` (siehe `wrangler.jsonc`). Entwürfe liegen in `entwurf/` und gehen nicht online.
- Domain: `staycare.app` als benutzerdefinierte Domain am Worker.

## Alternativen

- Manueller Upload per ZIP: bleibt als Notfallweg (siehe [Betrieb](../betrieb.md)).
- Cloudflare Pages: gleichwertig, Workers mit statischen Assets ist der aktuelle Weg von Cloudflare.

## Konsequenzen

- Jede Fassung ist in GitHub nachvollziehbar und mit einem Klick wiederherstellbar.
- Die Website enthält keine Patientendaten. Diese Entscheidung gilt nicht für das Hosting der produktiven App (offen, siehe [Architektur](../architektur.md)).
