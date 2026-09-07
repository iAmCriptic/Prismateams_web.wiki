<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">Einstellungen</h1>

<p align="center">
  <img src="https://img.shields.io/badge/modul-Einstellungen-7c3aed?style=flat-square" alt="Einstellungen">
  <img src="https://img.shields.io/badge/version-3.4.0-00bcd4?style=flat-square" alt="3.4.0">
</p>

<p align="center"><a href="Home">Home</a> · <a href="Einrichtung">Einrichtung</a> · <a href="Sicherheit">Sicherheit</a></p>

---

Profil, Darstellung, Sicherheit und Admin-Konfiguration.

## Für alle Nutzer

| Bereich | Inhalt |
|---------|--------|
| Profil | Name, E-Mail, Avatar, … |
| Darstellung | Akzentfarbe / Verlauf, Dark Mode, **OLED** (mit Dark Mode), Layout |
| Sicherheit | Passwort, **2FA (TOTP)**, **Passkeys**, Geräteübersicht, Google-Verknüpfung, API-Tokens |
| Sprache | i18n (u. a. DE, EN, PT, ES, RU) |
| Benachrichtigungen | Push, Modul-Benachrichtigungen, Erinnerungen |

## Neu seit 3.3 / 3.4

- **Einstellungssuche** – alle Optionen durchsuchbar  
- **Gruppierte Struktur** – übersichtlichere Sidebar für Nutzer und Admins  
- **Durchsuchbarer Katalog** mit rollenbasierter Filterung  
- **Auth-Branding** – Logo und Position auf Login-/Registrierungsseiten (Admin)  
- Module **Protokollführung** und **Meetings** in der Admin-Modulliste  
- Cloud-Import-Verbindungen (Google Drive / Nextcloud) wo freigeschaltet  

## Admin

Unter `/settings/admin/*` u. a.:

- **Module** global ein/aus (inkl. `module_protocols`, `module_meetings`)  
- Standard-Modulrollen für neue Nutzer  
- Benutzer & **Gast-Accounts**  
- System, Registrierung, Whitelist, rechtliche Texte  
- Backup  
- Push / VAPID  
- Kalender-, Datei- (WebDAV), Inventar-, Musik-, E-Mail-, Booking-Einstellungen  
- Integrationen (Google OAuth, OnlyOffice, MiroTalk-Hinweise über Env, …)  

## Zugriffsmodell (Kurz)

| Rolle | Module |
|-------|--------|
| Admin / Super-Admin | Alle aktivierten Module |
| Vollzugriff | Alle aktivierten (kein Gast) |
| Modulrollen | Feingranular pro `module_*` |
| Gast | Whitelist; kein E-Mail / Zugangsdaten / Passkeys |

Modul-Keys: siehe [Einrichtung](Einrichtung).

---

<p align="center"><sub>Prismateams 3.4.0</sub></p>
