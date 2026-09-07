<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">Media Downloader</h1>

<p align="center">
  <img src="https://img.shields.io/badge/modul-Media%20Downloader-7c3aed?style=flat-square" alt="Media Downloader">
  <img src="https://img.shields.io/badge/key-module__media__downloader-00bcd4?style=flat-square" alt="module_media_downloader">
  <img src="https://img.shields.io/badge/optional-FFmpeg-f59e0b?style=flat-square" alt="Optional">
</p>

<p align="center"><a href="Home">Home</a> · <a href="Installation">Installation</a></p>

---

Medien-Downloads (z. B. YouTube) – optional über yt-dlp/FFmpeg oder **clientseitig im Browser**.

---

## Einzelvideo herunterladen

1. Modul **Media Download** öffnen
2. **YouTube- oder YouTube-Music-URL** einfügen
   - Oder: **Suche** nutzen (YouTube-API-Key in Musik-Einstellungen nötig)
3. **Format** wählen: MP3 oder MP4
4. Optional: **Zeitabschnitt** (Start/Ende in Sekunden)
5. **Download starten**
6. Fortschritt in der **Job-Liste** verfolgen
7. Fertige Datei **herunterladen**

> Dateien werden nach `MEDIA_DOWNLOADER_RETENTION_HOURS` (Standard: 1 h) automatisch gelöscht.

---

## Playlist herunterladen

1. **Playlist-URL** einfügen
2. **Vorschau-Modal** zeigt alle Songs
3. Optionen:
   - Alle Songs herunterladen
   - Pro Song Zeitstempel setzen (Start/Ende)
4. **Batch-Download** starten
5. Jobs erscheinen in der Liste (Einzelvideos und Playlists teilen sich das Parallelitätslimit)

---

## Clientseitiger Download

In Rechenzentren ohne Server-yt-dlp:

- Download läuft **direkt im Browser**
- Server konvertiert nur, wenn nötig
- Funktioniert auch ohne yt-dlp auf dem Server

---

## YouTube-Anmeldung

Bei Bot-Check oder blockierten Downloads:

1. **Bei YouTube anmelden** klicken
2. OAuth-Flow durchlaufen
3. Download erneut versuchen

---

## Job-Liste

| Status | Bedeutung |
|--------|-----------|
| **Wartend** | In Queue |
| **Läuft** | Download/Konvertierung aktiv |
| **Fertig** | Herunterladen möglich |
| **Fehler** | Fehlermeldung mit Details |

Jobs können **abgebrochen** werden. Die Liste kann geleert werden.

---

## Env (Server-Admin)

```env
MEDIA_DOWNLOADER_RETENTION_HOURS=1
MEDIA_DOWNLOADER_MAX_CONCURRENT=2
FFMPEG_PATH=
# MEDIA_DOWNLOADER_COOKIES_FILE=/etc/prismateams/yt-cookies.txt
```

---

## Rechte & Hinweise

- Modul: `module_media_downloader`
- Nur freigegebene / rechtlich zulässige Nutzung beachten
- Server braucht ausreichend Speicher und CPU (bei Server-Download)

---

<p align="center"><sub>Prismateams 3.4.0</sub></p>
