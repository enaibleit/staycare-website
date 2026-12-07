# 0001 – Dokumentation als Markdown im Repository

- **Status:** angenommen
- **Datum:** 07.12.2026

## Kontext

Kliniken und ihre Datenschutzbeauftragten verlangen vor einem Vertrag Unterlagen zu Architektur, Datenschutz und Sicherheit. Staycare wird derzeit von einer Person mit KI-Unterstützung entwickelt. Entscheidungen und Betriebswissen dürfen nicht nur im Kopf oder in Chatverläufen liegen.

## Entscheidung

Die Dokumentation liegt als Markdown im Ordner `docs/` desselben Repositorys wie der Code. Änderungen am Produkt und an der Doku werden gemeinsam gespeichert. Entscheidungen werden als ADRs festgehalten, Änderungen im `CHANGELOG.md`.

## Alternativen

- Word- oder Google-Dokumente: schwer zu versionieren, verstreut, veralten unbemerkt.
- Wiki-Werkzeug (z. B. Notion, Confluence): zusätzliches Werkzeug und Konto, nicht an Codeänderungen gekoppelt.

## Konsequenzen

- Jede Fassung ist nachvollziehbar und wiederherstellbar.
- Für Kliniken wird bei Bedarf ein PDF aus den Markdown-Dateien erzeugt.
- Das Repository ist privat. Dokumente, die nach außen gehen, enthalten keine Namen der Pilotklinik und keine personenbezogenen Daten.
