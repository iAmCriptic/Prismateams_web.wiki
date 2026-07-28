<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">Einstellungen</h1>

<p align="center">
  <img src="https://img.shields.io/badge/modul-Einstellungen-7c3aed?style=flat-square" alt="Einstellungen">
  <img src="https://img.shields.io/badge/version-3.0.1-00bcd4?style=flat-square" alt="3.0.1">
</p>

<p align="center"><a href="Home">Home</a> · <a href="Einrichtung">Einrichtung</a> · <a href="Sicherheit">Sicherheit</a></p>

---

Profil, Darstellung, Sicherheit und Admin-Konfiguration.

## Für alle Nutzer

| Bereich | Inhalt |
|---------|--------|
| Profil | Name, E-Mail, Avatar, … |
| Darstellung | Akzentfarbe / Verlauf, Dark Mode, **OLED** (mit Dark Mode), Layout |
| Sicherheit | Passwort, **2FA (TOTP)** |
| Sprache | i18n (u. a. DE, EN, PT, ES, RU) |
| Benachrichtigungen | Push / Chat-Einstellungen |

## Admin

Unter `/settings/admin/*` u. a.:

- **Module** global ein/aus  
- Standard-Modulrollen für neue Nutzer  
- Benutzer & **Gast-Accounts**  
- System, Registrierung, Whitelist  
- Backup  
- Push / VAPID  
- Kalender-, Datei-, Inventar-, Musik-, E-Mail-, Booking-Einstellungen  

## Zugriffsmodell (Kurz)

| Rolle | Module |
|-------|--------|
| Admin / Super-Admin | Alle aktivierten Module |
| Vollzugriff | Alle aktivierten (kein Gast) |
| Modulrollen | Feingranular pro `module_*` |
| Gast | Whitelist; kein E-Mail / Zugangsdaten |

Modul-Keys: siehe [Einrichtung](Einrichtung).

---

<p align="center"><sub>Prismateams 3.0.1</sub></p>
