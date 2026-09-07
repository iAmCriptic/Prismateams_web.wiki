<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">Sicherheit</h1>

<p align="center">
  <img src="https://img.shields.io/badge/security-2FA%20%7C%20Passkeys%20%7C%20Argon2-7c3aed?style=flat-square" alt="Security">
  <img src="https://img.shields.io/badge/version-3.4.0-00bcd4?style=flat-square" alt="3.4.0">
</p>

<p align="center"><a href="Home">Home</a> · <a href="Einstellungen">Einstellungen</a> · <a href="API">API</a></p>

---

## Authentifizierung & Sessions

- Passwort-Hashing: **Argon2**  
- Optionale **2FA (TOTP)** unter Einstellungen → Sicherheit  
- **Passkeys (WebAuthn)** – passwortloser Login oder alternative 2FA-Bestätigung  
- Session-Cookies; in Produktion hinter HTTPS `SESSION_COOKIE_SECURE=True`  
- API-Login mit Rate-Limit und optionalem Account-Lock (`423`)  
- **Session-Tracking** / Geräteübersicht – andere Geräte abmelden  
- Bot-Schutz (reCAPTCHA / Turnstile je nach Konfiguration)  
- Optional: **Google OAuth** für Login und Registrierung  
- Passwort-Reset- und 2FA-Recovery-Codes werden **gehasht** gespeichert (nicht im Klartext)

## Passkeys (WebAuthn)

| Thema | Details |
|-------|---------|
| Registrierung | Einstellungen → Sicherheit → Passkey hinzufügen |
| Login | Auf der Login-Seite oder im 2FA-Schritt |
| Voraussetzung | HTTPS in Produktion; lokal nur `localhost` (nicht `127.0.0.1`) |
| Gäste | Passkeys nicht verfügbar |
| Env | Optional `WEBAUTHN_RP_ID=portal.example.com` (Hostname ohne Port) |

Beim Löschen eines Passkeys ist die Passwort-Bestätigung erforderlich.

## API-Tokens (ab 3.4.1)

- Tokens werden als **SHA-256-Hash** in der DB gespeichert (`token_prefix` zur Anzeige)
- Klartext nur einmal bei Erstellung sichtbar
- Auth: `Authorization: Bearer <token>` – siehe [API](API)

## Verschlüsselung

| Key | Zweck |
|-----|--------|
| `SECRET_KEY` | Sessions / Signierung |
| `CREDENTIAL_ENCRYPTION_KEY` | Zugangsdaten |
| `MAILBOX_ENCRYPTION_KEY` | Postfach-Credentials |
| `MUSIC_ENCRYPTION_KEY` | Musik-OAuth |
| `TOTP_ENCRYPTION_KEY` | 2FA-Secrets |
| `VAPID_*` | Web Push |

Keys nie committen; bei Wechsel von Fernet-Keys sind bestehende Ciphertexte unlesbar.

## Rechte

- Admin vs. User vs. Gast  
- Modulrechte (`UserModuleRole`)  
- E-Mail Lese-/Senderechte  
- Sichtbarkeitsmodell (privat / Team / öffentlich) in vielen Modulen  
- Öffentliche Shares nur mit bewussten Token-Links  
- **WebDAV:** nur E-Mail + Passwort (kein 2FA-Schritt) – siehe [Dateiverwaltung](Dateiverwaltung)

## Betrieb

- HTTPS (Let's Encrypt)  
- Starke DB- und Admin-Passwörter  
- Regelmäßige Backups  
- Redis für Rate-Limits bei Multi-Worker  
- OnlyOffice JWT-Secret geheim halten  
- MiroTalk-API-Key / Host-Passwort geheim halten  
- Media-Downloader / Cookies-Dateien mit restriktiven Rechten (`chmod 600`)  

## Disclaimer

Schulprojekt: keine Garantie für Fehlerfreiheit oder Absicherung gegen gezielte Angriffe. Vor produktivem Einsatz mit echten Daten: Review, Updates, Härtung.

---

<p align="center"><sub>Prismateams 3.4.0</sub></p>
