<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">Musik</h1>

<p align="center">
  <img src="https://img.shields.io/badge/modul-Musik-7c3aed?style=flat-square" alt="Musik">
  <img src="https://img.shields.io/badge/key-module__music-00bcd4?style=flat-square" alt="module_music">
  <img src="https://img.shields.io/badge/neu-3.x-22c55e?style=flat-square" alt="Neu">
</p>

<p align="center"><a href="Home">Home</a> · <a href="Einstellungen">Einstellungen</a></p>

---

Songwünsche und Wiedergabe-Warteschlange – z. B. für Events und Parties.

## Funktionen

- **Wunschliste** und **Queue**  
- „Gespielt“-Historie  
- Provider: Spotify, YouTube, Deezer, MusicBrainz (je nach Konfiguration/OAuth)  
- **Öffentliche Wishlist** (`/music/wishlist`) inkl. QR/PDF für Gäste  
- Live-Updates (SSE)  
- Tokens verschlüsselt mit `MUSIC_ENCRYPTION_KEY`  

## Routen

| Pfad | Beschreibung |
|------|--------------|
| `/music/` | Team-UI |
| `/music/wishlist` | Öffentlich |
| `/music/connect/*` | OAuth |
| `/music/api/*` | API |

## Admin

**Einstellungen → Admin → Musik** – Provider, API-Keys, öffentliche Links.

## Rechte

Modul: `module_music`.

---

<p align="center"><sub>Prismateams 3.0.1</sub></p>
