<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">Buchungen</h1>

<p align="center">
  <img src="https://img.shields.io/badge/modul-Buchungen-7c3aed?style=flat-square" alt="Buchungen">
  <img src="https://img.shields.io/badge/key-module__booking-00bcd4?style=flat-square" alt="module_booking">
  <img src="https://img.shields.io/badge/neu-3.x-22c55e?style=flat-square" alt="Neu">
</p>

<p align="center"><a href="Home">Home</a> · <a href="Kalender">Kalender</a></p>

---

Formularbasierte Buchungsanfragen mit Freigabe-Workflow.

## Funktionen

- Admin definiert **Formulare** (Felder, Bilder, Rollen)  
- **Öffentliche** Formulare ohne Login (`/booking/form/<id>`)  
- Anfragen: neu → angenommen / abgelehnt → archiviert  
- Mehrstufige Freigabe über Formular-Rollen  
- Nachrichten-Thread, Dateianhänge, PDF  
- Bei Annahme: optional **Kalender**-Eintrag  
- Token-Ansicht für externe Beteiligte  

## Routen (Auswahl)

| Pfad | Beschreibung |
|------|--------------|
| `/booking/` | Team-Übersicht |
| `/booking/form/<id>` | Öffentliches Formular |
| `/booking/requests` | Anfragen |
| `/booking/request/<id>` | Detail / Freigabe |
| `/booking/view/<token>` | Token-Ansicht |

## Admin

**Einstellungen → Admin → Booking-Formulare**.

## Rechte

Team-Workflow: `module_booking`. Formularverwaltung: Portal-Admin.

---

<p align="center"><sub>Prismateams 3.3.0</sub></p>
