<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">Installation</h1>

<p align="center">
  <img src="https://img.shields.io/badge/version-3.4.0-7c3aed?style=flat-square" alt="Version 3.4.0">
  <img src="https://img.shields.io/badge/Python-3.8%2B-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Ubuntu-24.04%2F26.04-E95420?style=flat-square&logo=ubuntu&logoColor=white" alt="Ubuntu">
</p>

<p align="center">
  <a href="Home">Home</a> ·
  <a href="Installation-OnlyOffice">OnlyOffice</a> ·
  <a href="Installation-MiroTalk">MiroTalk / Meetings</a> ·
  <a href="Einrichtung">Einrichtung</a> ·
  <a href="Deployment">Deployment</a>
</p>

---

## Empfohlen: Ubuntu-Installer

Für Produktion auf **Ubuntu 24.04 / 26.04 LTS**:

```bash
sudo bash scripts/install_ubuntu.sh
```

Das Skript richtet u. a. Python-venv, MariaDB, Nginx, systemd (`teamportal`), optionale Module und Keys ein. Details und Flags: `docs/INSTALLATION_SCRIPT.md` im Repository.

Nach dem Lauf: [Einrichtung](Einrichtung) und ggf. [Deployment](Deployment).

---

## Systemanforderungen

| | Minimal | Empfohlen |
|---|---|---|
| Python | 3.8+ | 3.12+ |
| RAM | 2 GB | 4 GB+ |
| Speicher | 10 GB | mehr bei Uploads/Media |
| DB | SQLite (Dev) | MySQL / MariaDB |
| Multi-Worker | — | Redis |

---

## Entwicklung (lokal)

```bash
git clone https://github.com/iAmCriptic/Prismateams_web.git
cd Prismateams_web
python -m venv .venv

# Windows PowerShell
.\.venv\Scripts\Activate.ps1
# Linux / macOS
# source .venv/bin/activate

pip install -r requirements.txt
cp docs/env.example .env
# SECRET_KEY und Encryption-/VAPID-Keys setzen (siehe unten)
python app.py
```

App öffnen: `http://localhost:5000` (empfohlen für Passkeys) oder `http://127.0.0.1:5000` – beim ersten Start erscheint der **Setup-Assistent**.

---

## Keys erzeugen

```bash
python scripts/generate_encryption_keys.py
python scripts/generate_vapid_keys.py
```

In `.env` eintragen (Auszug):

```env
SECRET_KEY=…
SESSION_COOKIE_SECURE=False   # True nur bei HTTPS
DATABASE_URI=mysql+pymysql://user:pass@localhost/teamportal
CREDENTIAL_ENCRYPTION_KEY=…
MUSIC_ENCRYPTION_KEY=…
TOTP_ENCRYPTION_KEY=…
VAPID_PUBLIC_KEY=…
VAPID_PRIVATE_KEY=…
VAPID_CLAIM_EMAIL=admin@example.com
```

Vollständige Vorlage: `docs/env.example`.

---

## Manuelle Produktion (Kurz)

1. Systempakete: Python3, venv, Nginx, MariaDB, git, certbot  
2. Leere DB anlegen (Tabellen erstellt die App beim Start)  
3. Repo nach `/var/www/teamportal` (oder ähnlich), venv, `pip install -r requirements.txt`  
4. `.env` aus `docs/env.example`  
5. Gunicorn + systemd + Nginx Reverse-Proxy  
6. Optional: Redis (`REDIS_ENABLED=True`), OnlyOffice, **MiroTalk SFU** (Meetings), Media Downloader (FFmpeg)

Ausführlich: `docs/INSTALLATION.md`.

### Optionale Integrationen

| Feature | Wiki |
|---------|------|
| OnlyOffice | [Installation-OnlyOffice](Installation-OnlyOffice) |
| **MiroTalk / Video-Meetings** | [Installation-MiroTalk](Installation-MiroTalk) · Nutzung: [Meetings](Meetings) |
| Media Downloader | Modul aus + FFmpeg nicht nötig |
| Dateikonverter | Modul aus + LibreOffice nicht nötig |
| Redis | `REDIS_ENABLED=False` (bei einem Worker ok) |

### Optional deaktivieren

| Feature | Env / Hinweis |
|---------|----------------|
| OnlyOffice | `ONLYOFFICE_ENABLED=False` |
| Meetings / MiroTalk | `MIROTALK_ENABLED=False` + ggf. `module_meetings` aus |
| Media Downloader | Modul aus + FFmpeg nicht nötig |
| Dateikonverter | Modul aus + LibreOffice nicht nötig |
| Redis | `REDIS_ENABLED=False` (bei einem Worker ok) |

---

## Nach der Installation

1. [Einrichtung](Einrichtung) – Admin, Module, E-Mail  
2. [Sicherheit](Sicherheit) – HTTPS, 2FA, Keys  
3. Bei Update von älterer Version: Migrationen unter `migrations/` und `docs/WARTUNG.md`

---

<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="" width="40"><br>
  <sub>Prismateams 3.4.0</sub>
</p>
