<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">E-Mail</h1>

<p align="center">
  <img src="https://img.shields.io/badge/modul-E--Mail-7c3aed?style=flat-square" alt="E-Mail">
  <img src="https://img.shields.io/badge/key-module__email-00bcd4?style=flat-square" alt="module_email">
</p>

<p align="center"><a href="Home">Home</a> · <a href="Einrichtung">Einrichtung</a></p>

---

Zentraler Team-Posteingang über IMAP/SMTP.

## Funktionen

- Ordnerbaum, Suche, Entwürfe  
- Lesen, Antworten, Weiterleiten  
- Anhänge, Lesezustand, Druckansicht  
- **Multi-Postfächer** – mehrere Mailboxen parallel (z. B. Team + privates Gmail)  
- Google OAuth – privates Gmail-Postfach bei Verknüpfung  
- Hintergrund-Sync (Leader-Lock bei Multi-Instanz)  
- **Berechtigungen** pro Nutzer: Lesen / Senden  

## Konfiguration

SMTP/IMAP in `.env` (`MAIL_*`, `IMAP_*`). Platzhalter-Werte verhindern produktiven Sync.

## Rechte

- Modul: `module_email`  
- Zusätzlich `EmailPermission`  
- **Gäste: kein Zugriff**  
- Admin: E-Mail-Berechtigungen & Modul-Einstellungen  

## API

Ungelesen-Zähler u. a. über `/api/email/unread-count`.

---

<p align="center"><sub>Prismateams 3.3.0</sub></p>
