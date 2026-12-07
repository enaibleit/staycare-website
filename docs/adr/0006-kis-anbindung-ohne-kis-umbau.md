# 0006 – KIS-Anbindung ohne Eingriff ins KIS

- **Status:** angenommen
- **Datum:** 11/2026

## Kontext

Therapiepläne entstehen im Krankenhausinformationssystem (in der Pilotklinik CGM). Eine direkte Schnittstelle ist teuer, langsam zu bekommen und macht Staycare vom KIS-Hersteller abhängig.

## Entscheidung

Staycare greift nicht ins KIS ein. Daten kommen stufenweise:

1. **Pilot:** Der ausgedruckte Plan wird fotografiert oder als PDF hochgeladen und per Texterkennung (OCR) übernommen.
2. **Ausbau:** „Bridge“: regelmäßiger Export aus dem KIS (Datei oder Datenbank-Lesezugriff) wird von einer kleinen Middleware gelesen und abgeglichen.
3. **Später:** offizielle Schnittstelle, wenn eine Klinikgruppe sie wünscht (einmalig je Gruppe).

Änderungen und Wünsche aus der App gehen nicht automatisch ins KIS, sondern landen im Cockpit und werden dort vom Team bestätigt und im KIS nachgetragen.

## Konsequenzen

- Schneller Start ohne IT-Projekt in der Klinik („ohne KIS-Umbau“).
- Die Texterkennung muss auf die Ausdrucke der jeweiligen Klinik abgestimmt werden.
- Doppelte Pflege bleibt für Wünsche aus der App, bis Stufe 2 oder 3 läuft.
