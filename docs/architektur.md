# Architektur

Stand: Pilotbetrieb, Dezember 2026. Aufbau angelehnt an arc42, auf das Nötige gekürzt.

## 1. Ziel und Rahmen

Staycare begleitet Patient:innen digital durch den Aufenthalt in einer Privatklinik und entlastet das Team bei Planänderungen, Ausfällen, Essenswahl, Rückfragen und Anliegen.

Rahmenbedingungen:

- Zielgruppe: private Kliniken, Schwerpunkt Psychosomatik und Reha, 30 bis 150 Betten
- kein Eingriff ins KIS ([ADR 0006](adr/0006-kis-anbindung-ohne-kis-umbau.md))
- White Label: App im Design der Klinik
- kein Medizinprodukt: keine Diagnosen, keine Therapieempfehlungen

## 2. Bausteine heute

```mermaid
flowchart LR
  subgraph Klinik
    KIS[(KIS, z. B. CGM)]
    Druck[Planausdruck]
    Team[Klinik-Cockpit<br/>Browser]
  end
  subgraph Patient:in
    App[Patienten-App<br/>PWA im Browser]
    Lokal[(Speicher auf dem Gerät)]
  end
  subgraph Cloudflare
    Push[Push-Worker]
    Web[Website staycare.app<br/>+ Live-Demo]
  end
  KIS --> Druck -->|Foto / PDF, OCR| App
  App <--> Lokal
  App -->|Push-Abo| Push -->|Erinnerung| App
  GitHub[(GitHub<br/>enaibleit/staycare-website)] -->|automatischer Deploy| Web
```

| Baustein | Technik | Daten |
|---|---|---|
| Patienten-App | eine HTML-Datei als PWA, läuft im Browser | Profil, Plan, Tagebuch, Notizen: nur lokal auf dem Gerät ([ADR 0005](adr/0005-pilot-daten-auf-dem-geraet.md)) |
| Klinik-Cockpit | im selben Code wie die App, eigene Ansicht | im Pilot Beispieldaten, Anliegen lokal im Browser |
| Plan-Import | Texterkennung im Browser für Planausdrucke | Bild verlässt das Gerät nicht |
| Push-Worker | Cloudflare Worker, Web Push | Push-Abonnement und Erinnerungszeitpunkte, keine Plan- oder Tagebuchinhalte |
| Website, Splash Page, Live-Demo | statische Dateien, Cloudflare Workers ([ADR 0003](adr/0003-website-hosting-cloudflare.md)) | keine Patientendaten; Demo-Eingaben bleiben im Browser |
| Anliegen extern | Formular für Patient:innen und Zuweiser, per Link erreichbar | im Pilot lokal; im Echtbetrieb serverseitig |

## 3. Zielbild Echtbetrieb (offen)

Noch nicht umgesetzt, Grundlage ist das Datenschutz-, Hosting- und Sicherheitskonzept:

- Server und Datenbank in Rechenzentren in Deutschland, Anbieter mit C5- oder ISO-27001-Nachweis
- Verschlüsselung bei Übertragung und Speicherung, Mandantentrennung je Klinik
- Rollen und Rechte im Cockpit (Klinikleitung, Empfang, Therapieplanung, Küche, Haustechnik, Pflege)
- Abgleich mit dem KIS über die „Bridge“ (Stufe 2 in ADR 0006)
- Protokollierung von Zugriffen, Backups, Löschkonzept nach Abreise

Offene Entscheidungen, jeweils als eigene ADR:

- [ ] Hosting-Anbieter für den Echtbetrieb
- [ ] Datenbank und Authentifizierung
- [ ] Anmeldung der Patient:innen (Einladungslink, Code, Zimmer)
- [ ] Aufbewahrungs- und Löschfristen

## 4. Qualitätsziele

1. **Datenschutz:** so wenige Daten wie möglich, möglichst nah am Gerät
2. **Bedienbarkeit:** ohne Schulung nutzbar, auch für ältere Patient:innen
3. **Einführung:** Pilot in acht Wochen, ohne IT-Projekt in der Klinik
