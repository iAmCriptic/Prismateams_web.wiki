<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">Kontakte</h1>

<p align="center">
  <img src="https://img.shields.io/badge/modul-Kontakte-7c3aed?style=flat-square" alt="Kontakte">
  <img src="https://img.shields.io/badge/key-module__contacts-00bcd4?style=flat-square" alt="module_contacts">
  <img src="https://img.shields.io/badge/neu-3.x-22c55e?style=flat-square" alt="Neu">
</p>

<p align="center"><a href="Home">Home</a> · <a href="Veranstaltungen">Veranstaltungen</a> · <a href="Email">E-Mail</a></p>

---

Zentrale Kontaktverwaltung für das Team.

## Funktionen

- Kontakte anlegen, bearbeiten, suchen, filtern  
- **Favoriten** (`?view=favorites`)  
- Verknüpfung mit Veranstaltungen  
- Bei E-Mail-Modul: Direkt aus dem Kontakt schreiben (wenn Rechte vorhanden)  
- API-Suche für andere Module  

## Routen

| Pfad | Beschreibung |
|------|--------------|
| `/contacts/` | Liste |
| `/contacts/create` | Neu |
| `/contacts/<id>/edit` | Bearbeiten |
| `/contacts/favorite/<id>` | Favorit |
| `/contacts/api/search` | Suche |

## Rechte

Modul: `module_contacts` (auch für Gäste freigebbar).

---

<p align="center"><sub>Prismateams 3.0.1</sub></p>
