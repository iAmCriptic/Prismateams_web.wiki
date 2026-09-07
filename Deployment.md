<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">Deployment</h1>

<p align="center">
  <img src="https://img.shields.io/badge/version-3.4.0-7c3aed?style=flat-square" alt="Version 3.4.0">
  <img src="https://img.shields.io/badge/Gunicorn-Nginx-009639?style=flat-square" alt="Gunicorn Nginx">
</p>

<p align="center">
  <a href="Home">Home</a> ·
  <a href="Installation">Installation</a> ·
  <a href="Troubleshooting">Troubleshooting</a>
</p>

---

## Typische Produktionsarchitektur

```
Browser → Nginx (TLS) → Gunicorn (WSGI / Socket.IO)
                ↘ optional Redis
                ↘ MariaDB
                ↘ OnlyOffice / Excalidraw / MiroTalk SFU (optional)
```

Standard nach Skript-Installation oft: Installationsverzeichnis `/var/www/teamportal`, Service `teamportal`. Abweichungen stehen in `install-report.txt`.

## systemd

```bash
sudo systemctl status teamportal
sudo systemctl restart teamportal
sudo journalctl -u teamportal -f
```

Einstieg Produktion: `wsgi.py`.

## Redis

Bei **mehreren Gunicorn-Workern** empfohlen:

```env
REDIS_ENABLED=True
REDIS_URL=redis://localhost:6379/0
```

Sonst Socket.IO / Rate-Limits nur im Speicher des jeweiligen Workers – Inkonsistenzen möglich.

## Nginx-Hinweise

- Proxy auf Gunicorn-Socket/Port  
- WebSocket-Upgrade für `/socket.io/`  
- Statische Uploads ggf. mit Größenlimits (`client_max_body_size`)  
- OnlyOffice-Location nur wenn aktiv  
- Optional: `/webdav` für Explorer-Zugriff (siehe `docs/WEBDAV.md`)  
- MiroTalk meist eigener Host (`meet.example.com`), kein Path-Prefix  

TLS: Certbot (`python3-certbot-nginx`). Dann `SESSION_COOKIE_SECURE=True`.

## Updates

1. Backup DB + `uploads/`  
2. `git fetch` + Reset/Pull auf gewünschten Branch  
3. `pip install -r requirements.txt` im venv  
4. Bei Versionswechsel: Migrationen in `migrations/` (z. B. `migrate_to_3_4_*.py`; siehe `docs/WARTUNG.md`)  
5. `systemctl restart teamportal`  

## Meetings / MiroTalk

Separater MiroTalk-SFU-Dienst + `MIROTALK_*` in der Portal-`.env`. Secrets müssen 1:1 zur MiroTalk-Konfiguration passen.

Vollständige Installationsanleitung: **[Installation-MiroTalk](Installation-MiroTalk)** · Nutzung: [Meetings](Meetings) · Keys: [Einrichtung](Einrichtung).

## Backups

- Datenbank-Dump (mysqldump / MariaDB)  
- Verzeichnis `uploads/`  
- `.env` und Keys sicher ablegen (nicht öffentlich committen)  

Admin-Backup-Funktionen können ergänzend existieren – nicht als einziges Backup nutzen.

---

<p align="center">
  <sub>Prismateams 3.4.0</sub>
</p>
