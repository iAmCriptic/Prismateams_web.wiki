<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">Troubleshooting</h1>

<p align="center">
  <img src="https://img.shields.io/badge/help-Troubleshooting-7c3aed?style=flat-square" alt="Troubleshooting">
  <img src="https://img.shields.io/badge/version-3.3.0-00bcd4?style=flat-square" alt="3.3.0">
</p>

<p align="center"><a href="Home">Home</a> · <a href="Deployment">Deployment</a> · <a href="Q&A">Q&A</a></p>

---

Ausführlich auch: `docs/ERROR_HANDLING.md`, `docs/WARTUNG.md`.

## Logs

```bash
sudo journalctl -u teamportal -n 100 -f
sudo tail -f /var/log/nginx/error.log
# optional
sudo docker logs -f onlyoffice-documentserver
```

## Häufige Probleme

| Symptom | Typische Ursache / Fix |
|---------|-------------------------|
| Setup/Login speichert Session nicht | `SESSION_COOKIE_SECURE=True` ohne HTTPS → auf `False` oder TLS aktivieren |
| Passkeys funktionieren nicht lokal | `127.0.0.1` statt `localhost` → `http://localhost:5000` verwenden |
| Passkeys in Produktion fehlen | HTTPS erforderlich; ggf. `WEBAUTHN_RP_ID` setzen |
| Socket.IO nur sporadisch | Mehrere Worker ohne Redis → `REDIS_ENABLED=True` |
| Push kommt nicht | VAPID-Keys, HTTPS, Browser-Permission, `/api/push/test` |
| Zugangsdaten nicht lesbar | Falscher/gewechselter `CREDENTIAL_ENCRYPTION_KEY` |
| OnlyOffice lädt nicht | JWT-Mismatch, Nginx-Proxy, `ONLYOFFICE_*` URLs |
| E-Mail-Sync leer | IMAP-Platzhalter in `.env`, Rechte, Leader-Lock |
| 429 / Login gesperrt | Rate-Limit / Brute-Force-Schutz abwarten |
| Modul fehlt in Nav | Modul global aus oder keine Modulrolle |
| Upload zu groß | Nginx `client_max_body_size`, Datei-Limits in Admin |
| Media Downloader failt | FFmpeg, yt-dlp, Cookies, Speicherplatz; ggf. Client-Download nutzen |
| Dateikonverter hängt | LibreOffice installiert? `LIBREOFFICE_PATH` gesetzt? |

## Service neu starten

```bash
sudo systemctl restart teamportal
sudo systemctl status teamportal
```

## Nach Update

1. Backup prüfen  
2. `pip install -r requirements.txt`  
3. Migrationen aus `migrations/` (z. B. `migrate_to_3_3_*.py`)  
4. Restart  

Hilfe: [GitHub Issues](https://github.com/iAmCriptic/Prismateams_web/issues).

---

<p align="center"><sub>Prismateams 3.3.0</sub></p>
