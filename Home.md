<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="140">
</p>

<h1 align="center">Prismateams Wiki</h1>

<p align="center">
  <strong>Team-Portal · Version 3.4.0</strong><br>
  Modernes, modulares Web-Portal für Teams
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-3.4.0-7c3aed?style=for-the-badge" alt="Version 3.4.0">
  <img src="https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Flask-3.x-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask">
  <img src="https://img.shields.io/badge/Bootstrap-5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white" alt="Bootstrap">
  <img src="https://img.shields.io/badge/wiki-aktuell-00bcd4?style=for-the-badge" alt="Wiki aktuell">
</p>

<p align="center">
  <a href="#-schnellstart">Schnellstart</a> ·
  <a href="#-module">Module</a> ·
  <a href="#-technik--betrieb">Technik</a> ·
  <a href="#-hilfe">Hilfe</a>
</p>

---

> **Schulprojekt / Disclaimer**  
> Portal und Dokumentation wurden teilweise mit Cursor und KI-Tools erstellt. Fehlerhafte Doku oder Bugs können vorkommen. Keine Haftung für Sicherheitslücken, Fehlverhalten oder Datenverlust – Nutzung auf eigene Gefahr. Feedback gerne über [Issues](https://github.com/iAmCriptic/Prismateams_web/issues) oder Discussions.

---

## Was ist Prismateams?

Prismateams ist ein webbasiertes Team-Portal mit einheitlicher Designsprache, modularem Aufbau und starker Mobile-Unterstützung. Module lassen sich gezielt aktivieren – von Chat und Dateien über Kalender und Kanban bis zu Umfragen, Protokollen, Meetings und Bewertung.

| | |
|---|---|
| **Stack** | Flask · Bootstrap 5 · SQLAlchemy · Socket.IO |
| **Datenbank** | MySQL / MariaDB oder SQLite |
| **Deploy** | Gunicorn · Nginx · Ubuntu-Installer |
| **Sicherheit** | Argon2 · Fernet · 2FA (TOTP) · **Passkeys** · gehashte API-Tokens · Modulrechte · Gäste |

---

## Neu in 3.4.0

| Bereich | Highlights |
|--------|------------|
| **Protokollführung** | [Protokollführung](Protokollführung) – Sitzungsprotokolle, TOPs, Abschluss, PDF (seit 3.3.7) |
| **Meetings** | [Meetings](Meetings) – Video via MiroTalk SFU, Einladungen, Start aus dem Chat (seit 3.3.9) |
| **Sicherheit** | Passwort-Reset/Recovery gehasht · **API-Tokens nur noch als Hash** in der DB · `MAILBOX_ENCRYPTION_KEY` |
| **Inventar** | Produkt-Owner (`owner_user_id` / Label) · erweiterte Stock-/Wartungs-APIs |
| **Dateien** | **WebDAV** (Explorer) · Cloud-Import (Google Drive / Nextcloud) |
| **Design** | Einheitliche Pill-Navigation (`mod-*`), Modul-Shell wie Dateien |

Ältere Highlights (3.3.x): Umfragen, Excalidraw, Kanban, Dateikonverter, Passkeys, Onboarding, Media-Downloader Client-Download, 2FA, private Dateibereiche, Multi-Kalender, Veranstaltungen, Inventar-Checkout, Buchungen, Musik, Shortlinks, Bewertung, Gast-Accounts.

---

## Schnellstart

1. **[Installation](Installation)** – Ubuntu-Installer (empfohlen) oder manuell  
2. **[OnlyOffice](Installation-OnlyOffice)** – optionaler Dokumenteneditor  
3. **[MiroTalk / Meetings](Installation-MiroTalk)** – optional Videoanrufe (SFU)  
4. **[Einrichtung](Einrichtung)** – Setup-Assistent, Keys, Module  
5. **[Deployment](Deployment)** – Produktion, Nginx, TLS  

Entwicklung lokal:

```bash
python -m venv .venv
# Windows: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
cp docs/env.example .env
python app.py
```

> **Passkeys lokal:** `http://localhost:5000` verwenden – `127.0.0.1` wird von Browsern für WebAuthn abgelehnt.

---

## Module

| Modul | Beschreibung |
|-------|--------------|
| [Dashboard](Dashboard) | Widgets, Schnellzugriff, Onboarding, What's New |
| [Chat](Chat) | Team-/Gruppen-/Direktchats, Pins, Push, Meeting-Start |
| [Dateiverwaltung](Dateiverwaltung) | Ordner, Versionen, Quotas, OnlyOffice, WebDAV, Cloud-Import |
| [Kalender](Kalender) | Multi-Kalender, Sync, iCal |
| [Veranstaltungen](Veranstaltungen) | Termine, Zuweisungen, Inventarbedarf, PDF |
| [E-Mail](Email) | IMAP/SMTP, Multi-Postfächer, Rechte pro User |
| [Kontakte](Kontakte) | Team-Kontakte mit Favoriten |
| [Zugangsdaten](Zugangsdaten) | Verschlüsselte Passwortverwaltung |
| [Bedienungsanleitungen](Bedienungsanleitungen) | PDF-Handbücher |
| [Inventar](Inventar) | Produkte, Owner, QR, Checkout, Event-Link |
| [Wiki](Wiki) | Markdown, Versionen, Tags |
| [Kanban](Kanban) | Boards, Karten, Checklisten, Freigaben |
| [Excalidraw](Excalidraw) | Zeichnungen, Kollaboration, Versionen |
| [Umfragen](Umfragen) | Formular-Builder, öffentliche Links, Auswertung |
| [Protokollführung](Protokollführung) | Sitzungsprotokolle, TOPs, PDF |
| [Buchungen](Buchungen) | Öffentliche Formulare, Freigabe |
| [Musik](Musik) | Wünsche, Queue, Spotify/YouTube |
| [Shortlinks](Shortlinks) | Kurzlinks mit Passwort & Limit |
| [Media Downloader](Media-Downloader) | yt-dlp / Client-Download (optional) |
| [Dateikonverter](Dateikonverter) | Audio, Bild, PDF, Office konvertieren |
| [Bewertung](Bewertung) | Jury, Ranking, Inspektionen |
| [Meetings](Meetings) | Video-Meetings (MiroTalk), Einladungen |
| [Einstellungen](Einstellungen) | Profil, Theme, Passkeys, Admin, Module |

> **Hinweis:** Das frühere **Canvas**-Modul wurde durch [Excalidraw](Excalidraw) ersetzt. Details: [Canvas](Canvas).

---

## Technik & Betrieb

| Seite | Inhalt |
|-------|--------|
| [API](API) | REST unter `/api/`, Auth, Token-Hashing |
| [Sicherheit](Sicherheit) | 2FA, Passkeys, Verschlüsselung, Best Practices |
| [Deployment](Deployment) | Produktion, Worker, Redis, MiroTalk |
| [Entwicklung](Entwicklung) | Struktur, Blueprints, Contrib |
| [Troubleshooting](Troubleshooting) | Häufige Fehler |
| [Q&A](Q&A) | Kurze Antworten |

Zusätzlich im Repo unter `docs/`: Installationsskript, Wartung, Error Handling, WebDAV, `env.example`.

---

## Hilfe

- Installationsprobleme → [Troubleshooting](Troubleshooting)  
- Modulfragen → jeweilige Modulseite  
- API → [API](API) · Auth-Details auch in `docs/API_AUTH.md`  
- Bugs / Ideen → [GitHub Issues](https://github.com/iAmCriptic/Prismateams_web/issues)

---

<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="" width="48"><br>
  <sub>Prismateams 3.4.0 · Wiki Stand September 2026</sub>
</p>
