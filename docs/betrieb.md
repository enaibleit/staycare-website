# Betrieb

## Zugänge

| Dienst | Konto | Wofür |
|---|---|---|
| GitHub | `enaibleit` | Code und Doku, löst Deploys aus |
| Cloudflare | Konto von Elias Lin | Worker `staycare-website`, Push-Worker, DNS |
| united-domains | Konto von Elias Lin | Registrar für `staycare.app` und `enaible.it`, Postfächer |

Zugangsdaten stehen nie im Repository. Zwei-Faktor-Anmeldung bei allen Diensten einschalten. Bei allen Konten muss eine funktionierende E-Mail-Adresse hinterlegt sein.

## Website veröffentlichen

1. Änderung in `public/` speichern und auf `main` pushen.
2. Cloudflare baut und veröffentlicht automatisch, meist innerhalb einer Minute.
3. Prüfen: `https://staycare.app` und `https://staycare.app/demo/` im Browser öffnen.

**Zurückrollen:** In Cloudflare unter *Workers & Pages → staycare-website → Bereitstellungen* eine frühere Version wählen und „Rollback“ ausführen. Alternativ in GitHub den Commit rückgängig machen (*Revert*).

**Notfallweg ohne GitHub:** Inhalt von `public/` als ZIP packen und im Worker manuell hochladen.

## Domains und E-Mail

- `staycare.app` und `enaible.it` laufen über Cloudflare-DNS.
- MX-Einträge für E-Mail stehen auf „DNS only“ (graue Wolke), sonst kommen keine Mails an.
- `.app`-Domains funktionieren nur über HTTPS. Das Zertifikat stellt Cloudflare automatisch aus.

## Störungen

| Symptom | Erste Prüfung |
|---|---|
| Seite lädt nicht | Cloudflare-Status, letzte Bereitstellung fehlgeschlagen? Dann Rollback |
| Zertifikatsfehler | Domain im Worker als benutzerdefinierte Domain eingetragen? |
| Keine Mails | MX-Einträge vorhanden und auf „DNS only“? |
| Push-Erinnerungen kommen nicht | Push-Worker in Cloudflare aktiv? Benachrichtigungen auf dem Gerät erlaubt? |

## Offen

- [ ] `www.staycare.app` als zweite Domain am Worker eintragen
- [ ] Zweite Person mit Notfallzugang festlegen
