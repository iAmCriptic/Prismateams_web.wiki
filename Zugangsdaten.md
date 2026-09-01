<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">Zugangsdaten</h1>

<p align="center">
  <img src="https://img.shields.io/badge/modul-Zugangsdaten-7c3aed?style=flat-square" alt="Zugangsdaten">
  <img src="https://img.shields.io/badge/key-module__credentials-00bcd4?style=flat-square" alt="module_credentials">
</p>

<p align="center"><a href="Home">Home</a> · <a href="Sicherheit">Sicherheit</a></p>

---

Verschlüsselte Passwort- und Zugangsdatenverwaltung für das Team.

## Funktionen

- Einträge mit Benutzername, Passwort, URL, Notizen  
- Ordnerstruktur und **Favoriten**  
- Provider-Badges und verbesserte Suche  
- Kontextmenüs für schnelle Aktionen  
- Speicherung mit **Fernet** (`CREDENTIAL_ENCRYPTION_KEY`)  
- Passwort anzeigen / kopieren  
- Favicon-Erkennung für URLs  

## Rechte

- Modul: `module_credentials`  
- **Gäste: kein Zugriff**  

Ohne gültigen Encryption-Key in `.env` funktioniert das Modul nicht zuverlässig – Key nicht wechseln, sonst sind alte Einträge nicht mehr lesbar.

---

<p align="center"><sub>Prismateams 3.3.0</sub></p>
