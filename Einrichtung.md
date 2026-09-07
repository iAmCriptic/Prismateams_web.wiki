<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">Einrichtung</h1>

<p align="center">
  <img src="https://img.shields.io/badge/version-3.4.0-7c3aed?style=flat-square" alt="Version 3.4.0">
  <img src="https://img.shields.io/badge/Setup-Assistent-00bcd4?style=flat-square" alt="Setup">
</p>

<p align="center">
  <a href="Home">Home</a> ·
  <a href="Installation">Installation</a> ·
  <a href="Einstellungen">Einstellungen</a>
</p>

---

## Erster Start

Beim ersten Aufruf erscheint der **Setup-Assistent** (`/setup`). Dort typischerweise:

1. Admin-Konto anlegen  
2. Grundkonfiguration bestätigen  
3. Weiterleitung zum Login / Dashboard  

Danach: als Admin unter **Einstellungen → Admin** Module, Rechte und Integrationen feinjustieren.

## .env-Checkliste

| Variable | Zweck |
|----------|--------|
| `SECRET_KEY` | Session-Signierung |
| `DATABASE_URI` | DB-Verbindung |
| `SESSION_COOKIE_SECURE` | `True` nur hinter HTTPS |
| `CREDENTIAL_ENCRYPTION_KEY` | Zugangsdaten (Fernet) |
| `MAILBOX_ENCRYPTION_KEY` | Postfach-Passwörter / Tokens |
| `MUSIC_ENCRYPTION_KEY` | Musik-OAuth-Tokens |
| `TOTP_ENCRYPTION_KEY` | 2FA-Secrets |
| `VAPID_*` | Web Push |
| `WEBAUTHN_RP_ID` | Optional: Hostname für Passkeys |
| `MAIL_*` / `IMAP_*` | Team-Mail |
| `REDIS_*` | Multi-Worker / Socket.IO |
| `ONLYOFFICE_*` | Dokumenteneditor |
| `FILE_CONVERTER_*` | Dateikonverter (Retention, Parallelität) |
| `MIROTALK_*` | Video-Meetings → [Installation-MiroTalk](Installation-MiroTalk) · [Meetings](Meetings) |
| `TIMEZONE` | z. B. `Europe/Berlin` |

Vorlage: `docs/env.example`.

## Module aktivieren

**Einstellungen → Admin → Module** – Keys:

| Key | Modul |
|-----|--------|
| `module_chat` | Chat |
| `module_files` | Dateien |
| `module_calendar` | Kalender |
| `module_events` | Veranstaltungen |
| `module_email` | E-Mail |
| `module_contacts` | Kontakte |
| `module_credentials` | Zugangsdaten |
| `module_manuals` | Anleitungen |
| `module_inventory` | Inventar |
| `module_wiki` | Wiki |
| `module_kanban` | Kanban |
| `module_excalidraw` | Excalidraw |
| `module_surveys` | Umfragen |
| `module_protocols` | Protokollführung |
| `module_booking` | Buchungen |
| `module_music` | Musik |
| `module_media_downloader` | Media Downloader |
| `module_file_converter` | Dateikonverter |
| `module_assessment` | Bewertung |
| `module_shortlinks` | Kurzlinks |
| `module_meetings` | Meetings (braucht zusätzlich MiroTalk) |

Fehlender Eintrag = standardmäßig **aktiviert**. Pro Nutzer zusätzlich **Modulrollen** (und für Gäste eine Whitelist).

**Meetings:** Flag allein reicht nicht – `MIROTALK_*` muss gesetzt und erreichbar sein, sonst bleibt das Modul ausgeblendet.

## Benutzer & Gäste

- Neue Nutzer: Registrierung (falls freigeschaltet) oder Admin-Anlage  
- Freischaltung / Modulrechte im Admin-Bereich  
- **Gast-Accounts**: zeitlich begrenzt, kein E-Mail-/Zugangsdaten-/Passkey-Modul; optionale Shares für Chat/Dateien  

## Empfohlene Admin-Schritte

1. Darstellung & Portal-Name prüfen (ggf. Auth-Branding)  
2. Module nach Bedarf abschalten  
3. Standard-Modulrollen für neue Nutzer setzen  
4. E-Mail-Berechtigungen (Lesen/Senden)  
5. Push/VAPID testen  
6. 2FA und/oder Passkeys für Admins aktivieren → [Sicherheit](Sicherheit)  
7. Optional: Kalender Multi-Mode, Datei-Quotas / WebDAV, Booking-Formulare, Musik-Provider, MiroTalk  

Weiter: [Einstellungen](Einstellungen) · [Deployment](Deployment).

---

<p align="center">
  <sub>Prismateams 3.4.0</sub>
</p>
