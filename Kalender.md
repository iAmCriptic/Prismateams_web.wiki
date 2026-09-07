<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">Kalender</h1>

<p align="center">
  <img src="https://img.shields.io/badge/modul-Kalender-7c3aed?style=flat-square" alt="Kalender">
  <img src="https://img.shields.io/badge/key-module__calendar-00bcd4?style=flat-square" alt="module_calendar">
</p>

<p align="center"><a href="Home">Home</a> · <a href="Veranstaltungen">Veranstaltungen</a></p>

---

Terminplanung mit Multi-Kalender, Einladungen, Sync und iCal-Feeds.

## Ansichten

- **Monat** – klassische Monatsübersicht
- **Woche** – Wochenansicht mit Zeitraster
- **Tag** – Tagesansicht für schnellen Überblick
- **Liste** – chronologische Terminliste

---

## Termin erstellen

1. **Neuer Termin** klicken oder per **Kontextmenü** direkt in der Kalenderansicht anlegen
2. Felder ausfüllen:
   - **Titel** (Pflicht)
   - **Start** und **Ende** (Datum + Uhrzeit)
   - **Ort** und **Beschreibung**
   - **Farbe** und **Kalender** (bei Multi-Modus)
3. Optional:
   - **Wiederholung** (täglich, wöchentlich, monatlich, …) mit Enddatum
   - **Personen einladen** → Benachrichtigung + Zusage/Absage
4. **Speichern**

### Teilnahme

Eingeladene Personen können antworten:
- **Ja** · **Nein** · **Vielleicht**

Der Status ist im Termin und in der Kalenderansicht sichtbar.

---

## Multi-Kalender-Modus

Wenn aktiviert (Admin-Einstellung), gibt es mehrere Kalender-Typen:

| Kalender | Beschreibung |
|----------|--------------|
| **Persönlich** | Nur für dich sichtbar |
| **Team** | Für ein bestimmtes Team |
| **Public** | Teamweit sichtbar |
| **Import/Sync** | Extern eingebundene Kalender |

Beim Erstellen eines Termins wählst du den Zielkalender.

---

## Externe Kalender einbinden

### iCal-Import

1. Menü → **Kalender importieren**
2. `.ics`-Datei hochladen
3. Termine erscheinen als importierter Kalender

### Sync per URL

1. **Sync-URL hinzufügen** (z. B. Google Calendar iCal-Link)
2. Kalender wird periodisch synchronisiert
3. Manuell: **Jetzt synchronisieren**

### Eigener Abo-Feed

1. Persönlichen `webcal://`-Link kopieren
2. In Google Calendar, Outlook oder Apple Calendar einbinden
3. Deine Portal-Termine erscheinen extern

---

## Export

- Einzelne Termine oder ganze Kalender als **iCal** exportieren
- Öffentliche Feeds unter `/calendar/feed/*`

---

## Benachrichtigungen

Anstehende Termine können Push- und In-App-Benachrichtigungen auslösen (Einstellungen → Benachrichtigungen).

---

## Admin

**Einstellungen → Admin → Kalender:**
- Multi-Kalender-Modus aktivieren
- Import/Export-Einstellungen

## API

`GET /api/events`, Event-Details, Upcoming-Count – siehe [API](API).

---

<p align="center"><sub>Prismateams 3.4.0</sub></p>
