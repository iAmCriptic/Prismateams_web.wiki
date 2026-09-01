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

Medien-Downloads (z. B. YouTube) – optional über **yt-dlp** / **FFmpeg** oder **clientseitig im Browser**.

## Funktionen

- Einzelvideos, Batches, Playlists  
- **Clientseitiger Download** – läuft auch in Rechenzentren ohne Server-yt-dlp  
- Job-Queue mit Statusanzeige  
- Retention (`MEDIA_DOWNLOADER_RETENTION_HOURS`)  
- Parallelität (`MEDIA_DOWNLOADER_MAX_CONCURRENT`)  
- Optional YouTube-Suche (API-Key aus Musik-Einstellungen)  
- Cookies-Datei für hartnäckige Bot-Checks möglich  

## Env (Auszug)

```env
MEDIA_DOWNLOADER_RETENTION_HOURS=1
MEDIA_DOWNLOADER_MAX_CONCURRENT=2
FFMPEG_PATH=
# MEDIA_DOWNLOADER_COOKIES_FILE=/etc/prismateams/yt-cookies.txt
```

## Routen

| Pfad | Beschreibung |
|------|--------------|
| `/media-downloader/` | UI |
| `/media-downloader/download` | Start |
| `/media-downloader/status/<job_id>` | Status |

## Rechte & Hinweise

- Modul: `module_media_downloader`  
- Nur freigegebene / rechtlich zulässige Nutzung beachten  
- Server braucht ausreichend Speicher und CPU (bei Server-Download)  

---

<p align="center"><sub>Prismateams 3.3.0</sub></p>
