<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">Meetings</h1>

<p align="center">
  <img src="https://img.shields.io/badge/modul-Meetings-7c3aed?style=flat-square" alt="Meetings">
  <img src="https://img.shields.io/badge/key-module__meetings-00bcd4?style=flat-square" alt="module_meetings">
</p>

<p align="center"><a href="Home">Home</a> · <a href="Chat">Chat</a> · <a href="Installation-MiroTalk">MiroTalk installieren</a> · <a href="Einrichtung">Einrichtung</a></p>

---

Video-Meetings über **MiroTalk SFU**. Das Modul erscheint in der Navigation nur, wenn `module_meetings` aktiv **und** MiroTalk konfiguriert ist. Eingeführt ab **3.3.9**.

**Installation der Integration:** [Installation-MiroTalk](Installation-MiroTalk) (Docker, `meet.`-Host, Firewall, Portal-`.env`).

---

## Voraussetzungen

1. **[MiroTalk SFU installieren](Installation-MiroTalk)** und mit dem Portal verbinden
2. Modul unter **Einstellungen → Admin → Module** aktivieren (`module_meetings`)
3. **HTTPS** für echte Kamera/Mikrofon (WebRTC Secure Context)

Ohne gültige MiroTalk-Konfiguration: Modul nicht nutzbar (404 / ausgeblendet).

---

## Meeting starten

1. **Meetings → Neues Meeting**
2. Titel eingeben
3. Zugangsmodus wählen:
   - **Öffentlich** – alle Nutzer mit Modulzugriff können beitreten
   - **Einladung** – nur Host und eingeladene Personen
4. Bei Einladung: Teilnehmer auswählen
5. **Starten** → Beitrittsseite / MiroTalk-Raum

### Aus dem Chat

Bei aktivem Meetings-Modul: Meeting aus einem Chat starten. Mitglieder werden eingeladen; im Chat erscheint eine Meeting-Karte.

---

## Beitreten & Gäste

| Weg | Beschreibung |
|-----|--------------|
| Portal | Meeting in der Liste öffnen → **Beitreten** |
| Gast-Link | Öffentlicher Gast-Token (Name eingeben), ohne volles Portal-Konto |
| Einladung | In-App-Benachrichtigung + Join-URL |

Host kann das Meeting **beenden**. Beendete Meetings werden aus der aktiven Liste entfernt.

---

## MiroTalk (.env)

Vollständige Installation: **[Installation-MiroTalk](Installation-MiroTalk)**. Vorlage: `docs/env.example`.

| Variable | Zweck |
|----------|--------|
| `MIROTALK_ENABLED` | Integration einschalten |
| `MIROTALK_URL` | Öffentliche Meet-URL (z. B. `https://meet.example.com`) |
| `MIROTALK_API_URL` | Interne Join-API (oft `http://127.0.0.1:3010`) |
| `MIROTALK_API_KEY` | = `API_KEY_SECRET` der MiroTalk-`.env` |
| `MIROTALK_HOST_USER` / `MIROTALK_HOST_PASSWORD` | Host-User aus MiroTalk `HOST_USERS` |

DNS: eigener Host für Meet (kein Path-Prefix `/mirotalk/`). LAN-Dev ohne HTTPS: Call kann schwarz bleiben (kein Secure Context).

---

## Rechte

- Modul: `module_meetings`
- Navigation nur bei `meetings_runtime_ready()` (Flag + MiroTalk)
- Migration: `migrations/migrate_to_3_3_9.py`

---

<p align="center"><sub>Prismateams 3.4.0</sub></p>
