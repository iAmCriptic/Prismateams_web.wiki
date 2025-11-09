# Sicherheit

Sicherheitsrichtlinien und Best Practices für Prismateams.

## 📋 Inhaltsverzeichnis

- [Übersicht](#übersicht)
- [Implementierte Sicherheitsmaßnahmen](#implementierte-sicherheitsmaßnahmen)
- [Best Practices](#best-practices)
- [Checkliste](#checkliste)

---

## Übersicht

Prismateams implementiert verschiedene Sicherheitsmaßnahmen zum Schutz Ihrer Daten und Benutzer.

---

## Implementierte Sicherheitsmaßnahmen

### Passwort-Hashing

- **Argon2**: Moderner Hashing-Algorithmus für Passwörter
- **Salting**: Automatisches Salting für zusätzliche Sicherheit

### Verschlüsselung

- **Fernet**: Symmetrische Verschlüsselung für Zugangsdaten
- **Sichere Schlüsselverwaltung**: Verschlüsselungsschlüssel werden sicher verwaltet

### CSRF-Schutz

- **Flask-WTF**: CSRF-Token für alle Formulare
- **Automatische Validierung**: CSRF-Schutz ist standardmäßig aktiviert

### XSS-Schutz

- **Jinja2 Auto-Escaping**: Automatisches Escaping von Benutzereingaben
- **Content Security Policy**: CSP-Header (falls konfiguriert)

### SQL-Injection-Schutz

- **SQLAlchemy ORM**: Verhindert SQL-Injection durch Parameterisierung
- **Keine rohen SQL-Queries**: Alle Datenbankzugriffe über ORM

### Rollenbasierte Zugriffskontrolle

- **User/Admin-Rollen**: Granulare Berechtigungen
- **Modul-basierte Berechtigungen**: Module können pro Benutzer aktiviert/deaktiviert werden

### Session-Sicherheit

- **Sichere Cookies**: HttpOnly, Secure, SameSite Flags
- **Session-Timeout**: Automatische Abmeldung nach Inaktivität

---

## Best Practices

### SECRET_KEY

- **Starken Schlüssel verwenden**: Mindestens 32 Zeichen
- **Niemals teilen**: SECRET_KEY niemals öffentlich machen
- **Regelmäßig rotieren**: Schlüssel regelmäßig ändern

### Datenbank-Passwort

- **Starkes Passwort**: Mindestens 16 Zeichen, gemischt
- **Eindeutiges Passwort**: Nicht für andere Services wiederverwenden

### HTTPS

- **Immer HTTPS verwenden**: Besonders in Produktion
- **SSL-Zertifikat**: Let's Encrypt für kostenlose Zertifikate

### OnlyOffice JWT

- **JWT aktivieren**: Für Produktionsumgebungen empfohlen
- **Sicherer Secret Key**: Starker JWT-Secret verwenden

### Firewall

- **Nur notwendige Ports öffnen**: SSH, HTTP, HTTPS
- **Fail2Ban**: Schutz vor Brute-Force-Angriffen

### Backups

- **Regelmäßige Backups**: Täglich oder wöchentlich
- **Externe Speicherung**: Backups außerhalb des Servers speichern
- **Backup-Tests**: Regelmäßig Backups testen

---

## Checkliste

### Installation

- [ ] Starken SECRET_KEY gesetzt
- [ ] Datenbank-Passwort ist sicher
- [ ] HTTPS ist aktiviert
- [ ] Firewall ist konfiguriert
- [ ] OnlyOffice JWT ist aktiviert (falls verwendet)
- [ ] Regelmäßige Backups sind eingerichtet
- [ ] System-Updates sind aktuell
- [ ] Nur notwendige Services laufen

### Wartung

- [ ] Regelmäßige Sicherheits-Updates
- [ ] Logs überprüfen
- [ ] Backups testen
- [ ] Passwörter rotieren
- [ ] Benutzerzugriffe überprüfen

---

**Weitere Informationen:**
- [Einrichtung](Einrichtung)
- [Troubleshooting](Troubleshooting)

