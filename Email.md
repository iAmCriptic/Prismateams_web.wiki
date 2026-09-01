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

Zentraler Team-Posteingang über IMAP/SMTP mit Multi-Postfach-Unterstützung.

---

## E-Mails lesen

1. Modul **E-Mail** öffnen (Leseberechtigung nötig)
2. **Postfach** in der Sidebar wählen
3. **Synchronisieren** für IMAP-Abruf
4. E-Mail öffnen:
   - HTML/Text-Umschaltung
   - Anhänge herunterladen
   - Zoom für kleine Schrift

---

## E-Mail senden

1. **Neue E-Mail** (Sendeberechtigung nötig)
2. Ausfüllen:
   - **An**, optional **CC/BCC**
   - **Betreff**
   - **Rich-Text-Inhalt** im Editor
3. Optional:
   - **Postfach** wählen (bei Multi-Postfach)
   - **HTML-Design** (Portal-Layout mit Logo)
   - **E-Mail-Vorschau** vor dem Senden
4. **Senden** oder **Entwurf speichern**

### Antworten & Weiterleiten

- **Antworten** / **Allen antworten** / **Weiterleiten**
- **Drucken** oder als PDF speichern

---

## Multi-Postfächer

Mehrere Mailboxen parallel nutzen (ähnlich Outlook):

| Postfach-Typ | Beschreibung |
|--------------|--------------|
| **Hauptpostfach** | Team-Mail aus `.env` (IMAP/SMTP) |
| **Team-/Gruppenpostfach** | Vom Admin angelegt |
| **Privates Postfach** | Eigene IMAP-Verbindung pro Nutzer |

### Als Nutzer: privates Postfach anbinden

1. **Einstellungen → Meine Postfächer**
2. IMAP-Zugangsdaten eingeben
3. Postfach erscheint in der E-Mail-Sidebar

### Als Admin: Multi-Postfach aktivieren

1. **Einstellungen → Admin → E-Mail-Moduleinstellungen**
2. **Multi-Postfach aktivieren**
3. Max. private Postfächer festlegen
4. **Postfächer verwalten** → Team-/Gruppenpostfächer anlegen

### Google OAuth

Bei Google-Verknüpfung (Einstellungen → Sicherheit) wird automatisch ein privates **Gmail-Postfach** angelegt.

---

## Berechtigungen

| Berechtigung | Bedeutung |
|--------------|-----------|
| **Lesen** (`can_read`) | Posteingang öffnen und E-Mails lesen |
| **Senden** (`can_send`) | E-Mails verfassen und versenden |

Vergeben unter: **Einstellungen → Benutzerverwaltung → Nutzer bearbeiten**

Ohne Berechtigung: kein E-Mail-Modulzugriff. **Gäste haben keinen Zugriff.**

---

## Konfiguration

SMTP/IMAP in `.env` (`MAIL_*`, `IMAP_*`). Platzhalter-Werte verhindern produktiven Sync.

---

## API

Ungelesen-Zähler: `/api/email/unread-count` – siehe [API](API).

---

<p align="center"><sub>Prismateams 3.3.0</sub></p>
