<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">Installation MiroTalk (Meetings)</h1>

<p align="center">
  <img src="https://img.shields.io/badge/optional-MiroTalk%20SFU-00bcd4?style=flat-square" alt="Optional">
  <img src="https://img.shields.io/badge/modul-Meetings-7c3aed?style=flat-square" alt="Meetings">
</p>

<p align="center">
  <a href="Home">Home</a> ·
  <a href="Installation">Installation</a> ·
  <a href="Meetings">Meetings</a> ·
  <a href="Deployment">Deployment</a>
</p>

---

**MiroTalk SFU** ist die Video-Backend-Integration für das [Meetings](Meetings)-Modul (auch Start aus dem [Chat](Chat)). **Optional** – ohne MiroTalk bleibt das Portal voll nutzbar, das Meetings-Modul bleibt ausgeblendet.

> **Kein Path-Prefix** unter dem Portal (`/mirotalk/` ist mit Socket.IO/WebRTC unzuverlässig). Stattdessen eigener Host: `meet.example.com`.

---

## Voraussetzungen

| | |
|---|---|
| Docker | Container `mirotalk/sfu` |
| DNS | A/AAAA `meet.IHRE-DOMAIN` → Server |
| Firewall | **UDP und TCP 40000–40100** (WebRTC-Medien) |
| HTTPS | Kamera/Mikrofon brauchen Secure Context (sonst Blackscreen) |
| Portal | `module_meetings` + `MIROTALK_*` in `.env` |

HTTP auf Port **3010** bleibt typischerweise auf Loopback; Nginx proxyt HTTPS auf `meet.`.

---

## Ubuntu-Installer

```bash
sudo bash scripts/install_ubuntu.sh --mirotalk
# oder interaktiv MiroTalk wählen
```

Flags: `--mirotalk` / `--skip-mirotalk` – siehe `docs/INSTALLATION_SCRIPT.md`.

Das Skript legt u. a. an:

- `/var/lib/mirotalk-sfu/.env`
- Docker-Container `mirotalksfu` (`network_mode: host`)
- Nginx/Apache-vHost `meet.${DOMAIN}`
- schreibt alle `MIROTALK_*`-Werte in die Portal-`.env`

---

## Manuell (Kurz)

### 1. MiroTalk-Env

```bash
sudo mkdir -p /var/lib/mirotalk-sfu
# .env anlegen – siehe docs/INSTALLATION.md Schritt 6d
# Wichtig: SFU_ANNOUNCED_IP = öffentliche IPv4
#          SERVER_HOST_URL = https://meet.example.com
#          API_KEY_SECRET, HOST_USERS, JWT_SECRET
```

### 2. Container

```bash
sudo docker pull mirotalk/sfu:latest
sudo docker run -d --restart=always \
  --name mirotalksfu --hostname mirotalksfu \
  --network host --user 1000:1000 \
  -v /var/lib/mirotalk-sfu/.env:/src/.env:ro \
  mirotalk/sfu:latest

curl -I http://127.0.0.1:3010/
```

### 3. Nginx – eigene Site (nicht `location /` des Portals)

```nginx
server {
    listen 80;
    server_name meet.example.com;
    client_max_body_size 50M;

    location / {
        proxy_pass http://127.0.0.1:3010;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        # Schema der öffentlichen Meet-URL (nicht blind Client-Header)
        proxy_set_header X-Forwarded-Proto https;
        proxy_read_timeout 86400s;
        proxy_buffering off;
    }
}
```

```bash
sudo ln -sf /etc/nginx/sites-available/teamportal-meet /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
sudo certbot --nginx -d meet.example.com
```

Kein `X-Frame-Options SAMEORIGIN` auf dem Meet-vHost (Iframe im Portal).

### 4. Portal-`.env`

Secrets müssen **1:1** zu `/var/lib/mirotalk-sfu/.env` passen:

```env
MIROTALK_ENABLED=True
MIROTALK_URL=https://meet.example.com
MIROTALK_API_URL=http://127.0.0.1:3010
MIROTALK_API_KEY=…          # = API_KEY_SECRET
MIROTALK_HOST_USER=portal   # = erster Teil von HOST_USERS
MIROTALK_HOST_PASSWORD=…    # = Passwort in HOST_USERS
```

```bash
sudo systemctl restart teamportal
```

`ALLOWED_EMBED_ORIGINS` in der MiroTalk-`.env` = Portal-Origin (z. B. `https://portal.example.com`).

---

## LAN / nur IP (Dev)

- **Kein** `meet.192.168.…`-vHost ohne Hosts-Datei  
- `MIROTALK_URL` / `SERVER_HOST_URL` = `http://SERVER-IP:3010`  
- Container auf `0.0.0.0:3010`, Firewall `3010/tcp` + Medienports  
- Unter `http://IP` oft **kein** getUserMedia → Blackscreen; Produktion: Domain + HTTPS  

---

## Prüfen

1. Admin → Module: `module_meetings` an  
2. Navigation zeigt **Meetings** (sonst Runtime nicht ready)  
3. Meeting starten → Call im Iframe / Join-URL  
4. Bei „Waiting for host…“: Secrets Portal ↔ MiroTalk prüfen  

Logs: `docker logs mirotalksfu` · `docs/WARTUNG.md`

Ausführlich: `docs/INSTALLATION.md` (Schritt 6d), `docs/INSTALLATION_SCRIPT.md`, `docs/env.example`.

## Deaktivieren

```env
MIROTALK_ENABLED=False
```

Optional Modul `module_meetings` aus, Container stoppen, Meet-vHost entfernen.

---

<p align="center">
  <sub>Prismateams 3.4.0 · MiroTalk optional · Video über <a href="Meetings">Meetings</a></sub>
</p>
