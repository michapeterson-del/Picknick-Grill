# Picknick-Grill – Online-Bestellsystem

Eine schlanke Bestell-Website für den Picknick-Grill in Marienheide:
Kunden stellen sich online ihr Essen zusammen und bestellen zur Abholung.
Der Inhaber sieht neue Bestellungen im Admin-Bereich, bestätigt sie und
gibt eine Abholzeit vor – der Kunde sieht diese dann live auf seiner
Status-Seite ("Du kannst dein Essen um 18:30 Uhr abholen").

## Funktionen

- **Speisekarte** (`/`) – alle Gerichte aus der aktuellen Karte, nach Kategorien
  sortiert, mit Warenkorb und Bestellformular (Name, Telefonnummer,
  Wunsch-Abholzeit, Anmerkung).
- **Bestellstatus** (`/status.html`) – Kunden geben Bestellnummer + Code ein
  und sehen live: *"wartet auf Bestätigung"* → *"bestätigt, Abholung um
  HH:MM Uhr"* → *"fertig, bitte abholen"* → *"abgeholt"*. Die Seite aktualisiert
  sich automatisch alle paar Sekunden, solange die Bestellung offen ist.
- **Admin-Bereich** (`/admin`) – passwortgeschützt. Zeigt alle offenen
  Bestellungen mit Artikeln, Namen und Telefonnummer. Der Inhaber trägt eine
  Abholzeit ein und bestätigt die Bestellung, meldet sie später als "fertig"
  oder "abgeholt", oder storniert sie.

Bezahlt wird bar oder mit EC-Karte bei Abholung vor Ort – es ist keine
Online-Zahlung eingebaut.

## Lokal starten

```bash
npm install
cp .env.example .env
# .env öffnen und ADMIN_PASSWORD + SESSION_SECRET setzen
npm start
```

Danach:
- Speisekarte: http://localhost:3000
- Admin-Bereich: http://localhost:3000/admin/login.html

## Die Speisekarte anpassen

Alle Gerichte und Preise stehen in [`data/menu.json`](data/menu.json).
Einfach Einträge ändern, hinzufügen oder löschen – die Website übernimmt
das automatisch. Preise werden serverseitig aus dieser Datei berechnet,
Kunden können also keine falschen Preise übermitteln.

## Bestellungen (Daten)

Bestellungen werden in `data/orders.json` gespeichert (wird beim ersten
Start automatisch angelegt, ist nicht Teil von Git). Für den Betrieb auf
einem Server reicht das für ein Imbiss-Bestellaufkommen problemlos aus.

## Deployment (online stellen)

Läuft produktiv auf einem eigenen Server (Hetzner) über **Coolify**, erreichbar
unter `picknick-grill.micha-apps.de`:

- Coolify ist per GitHub App mit diesem Repo verbunden und baut automatisch
  neu, sobald auf den Branch `claude/icknick-grill-maps-rl9iua` gepusht wird.
  Änderungen auf anderen Branches gehen nicht live.
- Build über Railpack/Nixpacks (Node ≥ 20); `npm start` startet den Server auf
  `process.env.PORT` (Standard 3000).
- Umgebungsvariablen (`ADMIN_PASSWORD`, `SESSION_SECRET`, `DATA_DIR`) werden
  in Coolify gepflegt, nicht im Code oder in `.env`-Dateien.
- Bestellungen liegen dauerhaft in einem Coolify-Volume unter `/var/data`
  (siehe `DATA_DIR`). Pfad nicht ändern, ohne vorher Rücksprache zu halten.
- Läuft hinter einem Reverse-Proxy (Traefik) mit HTTPS; die App selbst sieht
  intern nur HTTP.

Der Server ist ein normales Node.js/Express-Programm und würde grundsätzlich
auch auf jedem anderen Node-fähigen Hoster laufen (z. B. Railway, ein anderer
vServer) – aktuell ist aber Coolify die einzig genutzte Umgebung.

## Mögliche Erweiterungen (nicht enthalten)

- SMS/WhatsApp-Benachrichtigung an den Kunden, sobald die Bestellung
  bestätigt ist (aktuell muss der Kunde die Status-Seite offen halten oder
  später erneut aufrufen).
- Online-Bezahlung.
- Mehrere Mitarbeiter-Logins im Admin-Bereich.
