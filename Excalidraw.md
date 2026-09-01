<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">Excalidraw</h1>

<p align="center">
  <img src="https://img.shields.io/badge/modul-Excalidraw-7c3aed?style=flat-square" alt="Excalidraw">
  <img src="https://img.shields.io/badge/key-module__excalidraw-00bcd4?style=flat-square" alt="module_excalidraw">
</p>

<p align="center"><a href="Home">Home</a> · <a href="Canvas">Canvas (Vorgänger)</a></p>

---

Zeichenmodul mit integriertem **Excalidraw**-Editor – Nachfolger des früheren Canvas-Moduls.

## Funktionen

| Feature | Beschreibung |
|---------|--------------|
| Zeichnungen | Freihand, Formen, Text, Pfeile, Sticky Notes |
| Sichtbarkeit | Privat, Team oder öffentlich (wie Wiki, Umfragen) |
| Live-Kollaboration | Gemeinsames Zeichnen in Echtzeit (wenn aktiviert) |
| Versionen | Automatisches Speichern, Versionsverlauf (max. 3) |
| Freigaben | Öffentliche Links mit optional Passwort |
| Thumbnails | Vorschau in der Übersicht |

## Routen (Auswahl)

| Pfad | Beschreibung |
|------|--------------|
| `/excalidraw/` | Übersicht |
| `/excalidraw/drawing/<id>` | Editor |
| `/excalidraw/create` | Neue Zeichnung |

## Admin / Betrieb

Optional kann ein eigener Excalidraw-Collab-Server angebunden werden (`EXCALIDRAW_*` in `.env`). Ohne Collab-Server funktioniert das Modul im Einzelbearbeitungsmodus.

## Rechte

- Modul: `module_excalidraw`  
- Sichtbarkeitsmodell wie bei Wiki und Umfragen (privat / Team / öffentlich)  

---

<p align="center"><sub>Prismateams 3.3.0</sub></p>
