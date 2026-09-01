<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">Kanban</h1>

<p align="center">
  <img src="https://img.shields.io/badge/modul-Kanban-7c3aed?style=flat-square" alt="Kanban">
  <img src="https://img.shields.io/badge/key-module__kanban-00bcd4?style=flat-square" alt="module_kanban">
</p>

<p align="center"><a href="Home">Home</a> · <a href="Einstellungen">Einstellungen</a></p>

---

Trello-ähnliche Boards für Aufgaben, Projekte und Teamarbeit.

## Funktionen

| Feature | Beschreibung |
|---------|--------------|
| Boards | Privat, Team oder öffentlich; Vorlagen und Hintergründe |
| Listen & Karten | Drag & Drop, Beschreibungen, Fälligkeiten, Labels |
| Checklisten | Aufgaben mit Fortschrittsanzeige |
| Zuweisungen | Karten an Teammitglieder zuweisen |
| Anhänge | Dateien an Karten anhängen |
| Kommentare | Threading an Karten (gemeinsames Kommentarsystem) |
| Freigaben | Öffentliche Links mit optional Passwort (Ansehen/Bearbeiten) |
| Live-Sync | Echtzeit-Updates über Socket.IO |
| Kürzlich angesehen | Schnellzugriff auf zuletzt geöffnete Boards |
| OnlyOffice | Office-Anhänge optional im Browser bearbeiten |

## Sichtbarkeit

- **Privat** – nur Ersteller und eingeladene Mitglieder  
- **Team** – für ein bestimmtes Team sichtbar  
- **Öffentlich** – alle Portal-Nutzer mit Modulzugriff  

## Routen (Auswahl)

| Pfad | Beschreibung |
|------|--------------|
| `/kanban/` | Board-Übersicht |
| `/kanban/board/<id>` | Board-Ansicht |
| `/kanban/board/<id>/settings` | Einstellungen |

## Rechte

- Modul: `module_kanban`  
- Board-Mitglieder mit Rollen (Ansehen / Bearbeiten / Verwalten)  
- **Gäste:** kein Zugriff  

---

<p align="center"><sub>Prismateams 3.3.0</sub></p>
