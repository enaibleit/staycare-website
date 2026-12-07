# 0005 – Im Pilot bleiben Patientendaten auf dem Gerät

- **Status:** angenommen
- **Datum:** 11/2026

## Kontext

Für den Pilot sollte Staycare schnell bei echten Patient:innen laufen, ohne dass vorab eine vollständige Server-Infrastruktur mit Auftragsverarbeitung für Gesundheitsdaten steht.

## Entscheidung

Die Pilot-App speichert Profil, Plan, Tagebuch und Notizen ausschließlich lokal im Browser des Geräts (Local Storage, IndexedDB). Einzige Server-Komponente ist ein Push-Dienst (Cloudflare Worker) für Erinnerungen, der keine Inhalte aus Plan oder Tagebuch speichert.

## Konsequenzen

- Kein zentraler Datenbestand, also geringes Risiko im Pilot.
- Keine Synchronisation zwischen Geräten und kein echter Datenaustausch mit dem Cockpit. Das Cockpit läuft im Pilot mit Beispieldaten.
- Für den Echtbetrieb wird eine Server-Lösung mit Hosting in Deutschland, Verschlüsselung und Rollenrechten gebraucht (siehe Sicherheitskonzept). Diese ADR wird dann ersetzt.
