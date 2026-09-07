<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">Q&amp;A</h1>

<p align="center">
  <img src="https://img.shields.io/badge/FAQ-Q%26A-7c3aed?style=flat-square" alt="Q&A">
  <img src="https://img.shields.io/badge/version-3.4.0-00bcd4?style=flat-square" alt="3.4.0">
</p>

<p align="center"><a href="Home">Home</a> · <a href="Troubleshooting">Troubleshooting</a></p>

---

### Welche Version dokumentiert dieses Wiki?

**3.4.0** – Stand September 2026 (Code inkl. Migrationen bis 3.4.5). Frühere Wiki-Stände (3.3.0) sind ersetzt.

### Brauche ich OnlyOffice?

Nein. Optional für Office-Dokumente im Browser. Siehe [Installation-OnlyOffice](Installation-OnlyOffice).

### Was ist mit Canvas / Excalidraw?

Canvas wurde entfernt. **Excalidraw** ist das Nachfolge-Modul für Zeichnungen und Whiteboards. Siehe [Excalidraw](Excalidraw) und [Canvas](Canvas).

### Was sind Protokollführung und Meetings?

- [Protokollführung](Protokollführung): Sitzungsprotokolle mit TOPs und PDF  
- [Meetings](Meetings): Video über MiroTalk SFU (Flag + Runtime nötig)

### Was sind Passkeys?

Passwortlose Anmeldung per WebAuthn (Fingerabdruck, Face ID, Sicherheitsschlüssel). Registrierung unter Einstellungen → Sicherheit. Erfordert HTTPS (lokal: `localhost`, nicht `127.0.0.1`). Siehe [Sicherheit](Sicherheit).

### Wie schalte ich Module ab?

Admin → Module (`module_*`-Keys). Siehe [Einrichtung](Einrichtung).

### Können Gäste alles nutzen?

Nein. Kein E-Mail-/Zugangsdaten-/Passkey-Modul; Chat/Dateien nur mit Freigabe; sonst Whitelist.

### Wie authentifiziere ich eine mobile App?

`POST /api/auth/login` mit `return_token: true`, danach Bearer-Token. API-Tokens werden gehasht gespeichert. Siehe [API](API).

### SQLite oder MariaDB?

Entwicklung: SQLite möglich. Produktion: MySQL/MariaDB empfohlen.

### Wo finde ich mehr Doku im Repo?

`docs/README.md`, `INSTALLATION.md`, `INSTALLATION_SCRIPT.md`, `WARTUNG.md`, `WEBDAV.md`, `API_*.md`, `ERROR_HANDLING.md`.

### Lizenz?

Non-Commercial Share-Alike – interne Nutzung ok, Weitervertrieb als Produkt/Service nicht; Änderungen unter gleicher Lizenz.

---

<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="" width="40"><br>
  <sub>Prismateams 3.4.0</sub>
</p>
