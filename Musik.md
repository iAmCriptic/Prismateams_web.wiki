<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">Musik</h1>

<p align="center">
  <img src="https://img.shields.io/badge/modul-Musik-7c3aed?style=flat-square" alt="Musik">
  <img src="https://img.shields.io/badge/key-module__music-00bcd4?style=flat-square" alt="module_music">
</p>

<p align="center"><a href="Home">Home</a> · <a href="Einstellungen">Einstellungen</a></p>

---

Musikwünsche, Warteschlange und öffentliche Wishlist-Seiten für Events.

---

## Wunschliste verwalten (intern)

Das Modul hat drei Tabs:

| Tab | Beschreibung |
|-----|--------------|
| **Wunschliste** | Eingegangene Wünsche (noch nicht gespielt) |
| **Warteschlange** | Als Nächstes zu spielende Lieder |
| **Bereits gespielt** | Historie |

### Wünsche bearbeiten

1. Lied in der Wunschliste auswählen
2. Aktionen:
   - **Als Nächstes** → an den Anfang der Queue
   - **Ans Ende** → in die Queue einreihen
   - **Als gespielt markieren** → in Historie
3. Queue per Drag & Drop sortieren
4. **Queue leeren** oder **Alles zurücksetzen**

---

## Öffentliche Musikwünsche

Gäste können ohne Login Lieder wünschen:

1. **Public URL Abrufen** (QR-Code oder Link)
2. Link an Gäste verteilen (z. B. am Event)
3. Gäste suchen Lieder über:
   - **Spotify**
   - **YouTube**
   - **Deezer**
   - **MusicBrainz**
4. Lied zur Wunschliste hinzufügen
5. Team sieht den Wunsch in der internen Wunschliste

---

## Admin-Einstellungen

1. **Einstellungen → Admin → Musikmodul**
2. Provider aktivieren/deaktivieren
3. **OAuth-Verknüpfungen** unter Einstellungen → Verknüpfungen (Spotify, YouTube, …)

---

## Rechte

- Modul: `module_music`
- Intern: alle Nutzer mit Modulzugriff
- Öffentlich: nur Wunschfunktion über Public URL

---

<p align="center"><sub>Prismateams 3.3.0</sub></p>
