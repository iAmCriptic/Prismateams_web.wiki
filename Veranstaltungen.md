<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">Veranstaltungen</h1>

<p align="center">
  <img src="https://img.shields.io/badge/modul-Events-7c3aed?style=flat-square" alt="Events">
  <img src="https://img.shields.io/badge/key-module__events-00bcd4?style=flat-square" alt="module_events">
  <img src="https://img.shields.io/badge/neu-3.x-22c55e?style=flat-square" alt="Neu">
</p>

<p align="center"><a href="Home">Home</a> · <a href="Kalender">Kalender</a> · <a href="Inventar">Inventar</a></p>

---

Operatives Event-Management: Termine, Personal, Inventarbedarf und Konflikte.

## Funktionen

- Veranstaltungen anlegen, bearbeiten, archivieren  
- Mehrere **Termine** pro Event  
- **Zuweisungen** (Personen) und Event-Kontakte  
- **Inventarbedarf** mit Konfliktprüfung (Personen & Material)  
- Personenübersicht, „Meine Termine“  
- **PDF-Export** (Einzel- und Übersichts-PDFs)  
- Appointment-**Scanner**  
- Anbindung an den Kalender (Zielkalender abhängig vom Multi-Modus)  

## Routen (Auswahl)

| Pfad | Beschreibung |
|------|--------------|
| `/events/` | Einstieg |
| `/events/overview` | Übersicht |
| `/events/mine` | Meine Termine |
| `/events/archive` | Archiv |
| `/events/people` | Personen |
| `/events/create` | Neu |
| `/events/<id>` | Detail |

## Rechte

Modul: `module_events`. Verknüpfung mit [Inventar](Inventar)-Checkout und [Kontakte](Kontakte) möglich.

---

<p align="center"><sub>Prismateams 3.0.1</sub></p>
