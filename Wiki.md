<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">Wiki (In-App)</h1>

<p align="center">
  <img src="https://img.shields.io/badge/modul-Wiki-7c3aed?style=flat-square" alt="Wiki">
  <img src="https://img.shields.io/badge/key-module__wiki-00bcd4?style=flat-square" alt="module_wiki">
</p>

<p align="center"><a href="Home">Home</a></p>

---

Internes Team-Wiki mit Markdown – nicht zu verwechseln mit diesem GitHub-Wiki.

## Funktionen

- Seiten erstellen / bearbeiten (Markdown)  
- Slugs, Kategorien, Tags, Suche  
- Sichtbarkeit: **privat**, **Team** oder **öffentlich**  
- **Versionierung** / Historie (max. 3 Versionen)  
- Favoriten  
- **Kommentare** mit Mentions (gemeinsames Kommentar-System wie bei Dateien)  

## Routen

| Pfad | Beschreibung |
|------|--------------|
| `/wiki/` | Start |
| `/wiki/view/<slug>` | Seite |
| `/wiki/create` · `/wiki/edit/<slug>` | Bearbeiten |
| `/wiki/history/<slug>` | Versionen |

## Rechte

Modul: `module_wiki`.

---

<p align="center"><sub>Prismateams 3.3.0</sub></p>
