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

Terminplanung mit optionalem Multi-Kalender-Modus.

## Funktionen

- Monats-, Tages- und Listenansicht  
- Termine mit Teilnahmestatus (Ja / Nein / Vielleicht)  
- Wiederkehrende Termine  
- **Multi-Kalender** (`calendar_multi_enabled`): z. B. öffentlich, privat, Import, Veranstaltungen  
- iCal-Feeds, Import/Export  
- Externe Sync-Quellen  
- Benachrichtigungen für anstehende Termine  

## Routen (Auswahl)

| Pfad | Beschreibung |
|------|--------------|
| `/calendar/` | Kalender |
| `/calendar/create` | Termin anlegen |
| `/calendar/event/<id>` | Details |
| `/calendar/feed/*` | Feeds |
| `/calendar/import` · `/export` | Austausch |

## Admin

**Einstellungen → Admin → Kalender** – Multi-Mode, Import/Export.

## API

`GET /api/events`, Event-Details, Upcoming-Count – siehe [API](API).

---

<p align="center"><sub>Prismateams 3.0.1</sub></p>
