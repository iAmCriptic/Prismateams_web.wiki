<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">Shortlinks</h1>

<p align="center">
  <img src="https://img.shields.io/badge/modul-Shortlinks-7c3aed?style=flat-square" alt="Shortlinks">
  <img src="https://img.shields.io/badge/key-module__shortlinks-00bcd4?style=flat-square" alt="module_shortlinks">
  <img src="https://img.shields.io/badge/neu-3.x-22c55e?style=flat-square" alt="Neu">
</p>

<p align="center"><a href="Home">Home</a></p>

---

URL-Verkürzer fürs Team mit optionalem Schutz.

## Funktionen

- Eigenes Kürzel oder Zufalls-Slug (3–64 Zeichen: Buchstaben, Zahlen, `-`, `_`)  
- Ablaufdatum, Klick-Limit  
- Optionaler **Passwortschutz**  
- Filter & Sortierung (Status, Ablauf, Klicks)  
- Redirect unter `/fw-<slug>`  

## Routen

| Pfad | Beschreibung |
|------|--------------|
| `/shortlinks` | Verwaltung |
| `/shortlinks/create` | Neu |
| `/fw-<slug>` | Weiterleitung |

## Rechte

Modul: `module_shortlinks`.

---

<p align="center"><sub>Prismateams 3.0.1</sub></p>
