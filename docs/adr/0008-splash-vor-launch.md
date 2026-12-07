# 0008 – Splash Page vor dem Launch nur gezielt teilen

- **Status:** vorläufig
- **Datum:** 07.12.2026

## Kontext

Für eine öffentliche, geschäftsmäßige Website ist ein Impressum mit ladungsfähiger Anschrift Pflicht (§ 5 DDG). Eine Geschäftsanschrift steht noch nicht fest.

## Entscheidung

- `staycare.app` zeigt eine Splash Page mit Live-Demo und Kontakt per E-Mail, ohne Formular.
- Die Seite wird nur gezielt verschickt und nicht öffentlich beworben.
- Die volle Website liegt bis dahin in `entwurf/website/`.

## Konsequenzen

Vor dem öffentlichen Start:

1. Geschäftsanschrift klären (eigene Adresse, c/o-Service oder Coworking).
2. Impressum aus `entwurf/impressum.html` fertigstellen und nach `public/` verschieben, im Footer verlinken.
3. Anschrift in der Datenschutzerklärung ergänzen.
4. Diese ADR auf „ersetzt“ setzen.
