# Einrichtung und Konfiguration

Nach der Installation von Prismateams müssen Sie die Anwendung konfigurieren. Diese Anleitung führt Sie durch alle wichtigen Konfigurationsschritte.

## 📋 Inhaltsverzeichnis

- [Erste Schritte](#erste-schritte)
- [Datenbank-Konfiguration](#datenbank-konfiguration)
- [E-Mail-Konfiguration](#e-mail-konfiguration)
- [OnlyOffice Konfiguration](#onlyoffice-konfiguration)
- [Push-Benachrichtigungen](#push-benachrichtigungen)
- [System-Einstellungen](#system-einstellungen)
- [Modul-Aktivierung](#modul-aktivierung)
- [Benutzerverwaltung](#benutzerverwaltung)

---

## Erste Schritte

### 1. Setup-Assistent

Beim ersten Start der Anwendung erscheint automatisch ein Setup-Assistent, der Sie durch die wichtigsten Konfigurationsschritte führt:

- Portal-Name festlegen
- Portal-Logo hochladen
- Ersten Admin-Benutzer erstellen
- Basis-Konfiguration

![Setup-Assistent](images/setup-wizard.png)

### 2. Manuelle Konfiguration

Falls Sie den Setup-Assistenten überspringen möchten, können Sie alle Einstellungen auch manuell vornehmen.

---

## Datenbank-Konfiguration

### SQLite (Entwicklung)

Für Entwicklung und Tests können Sie SQLite verwenden:

```env
DATABASE_URI=sqlite:///teamportal.db
```

**Vorteile:**
- Keine separate Datenbank-Installation nötig
- Einfache Einrichtung
- Ideal für Tests

**Nachteile:**
- Nicht für Produktion empfohlen
- Begrenzte Performance bei vielen gleichzeitigen Zugriffen

### MySQL/MariaDB (Produktion)

Für Produktionsumgebungen verwenden Sie MySQL oder MariaDB:

```env
DATABASE_URI=mysql+pymysql://username:password@localhost/teamportal
```

**Beispiel:**
```env
DATABASE_URI=mysql+pymysql://teamportal:IhrSicheresPasswort123!@localhost/teamportal
```

**Wichtig:**
- Verwenden Sie ein sicheres Passwort
- Stellen Sie sicher, dass die Datenbank existiert
- Verwenden Sie `utf8mb4` als Zeichensatz für vollständige Unicode-Unterstützung

### Datenbank initialisieren

Die Datenbank-Tabellen werden automatisch beim ersten Start erstellt. Sie können auch manuell initialisieren:

```bash
python scripts/init_database.py
```

---

## E-Mail-Konfiguration

### SMTP-Einstellungen (E-Mail-Versand)

Für den Versand von E-Mails (Registrierungsbestätigungen, Benachrichtigungen) konfigurieren Sie SMTP:

```env
MAIL_SERVER=smtp.gmail.com
MAIL_PORT=587
MAIL_USE_TLS=True
MAIL_USERNAME=ihr-email@gmail.com
MAIL_PASSWORD=ihr-app-passwort
MAIL_DEFAULT_SENDER=ihr-email@gmail.com
MAIL_SENDER_NAME=Prismateams Team
```

**Gmail-Konfiguration:**

1. Aktivieren Sie die "Zwei-Faktor-Authentifizierung" in Ihrem Google-Konto
2. Erstellen Sie ein "App-Passwort" unter: https://myaccount.google.com/apppasswords
3. Verwenden Sie das App-Passwort als `MAIL_PASSWORD`

**Andere E-Mail-Anbieter:**

| Anbieter | MAIL_SERVER | MAIL_PORT | MAIL_USE_TLS |
|----------|-------------|-----------|--------------|
| Gmail | smtp.gmail.com | 587 | True |
| Outlook | smtp-mail.outlook.com | 587 | True |
| Yahoo | smtp.mail.yahoo.com | 587 | True |
| Custom SMTP | Ihr-SMTP-Server | 587/465 | True/False |

### IMAP-Einstellungen (E-Mail-Client)

Für den integrierten E-Mail-Client konfigurieren Sie IMAP:

```env
IMAP_SERVER=imap.gmail.com
IMAP_PORT=993
IMAP_USE_SSL=True
```

**Gmail IMAP:**

1. Aktivieren Sie IMAP in den Gmail-Einstellungen
2. Verwenden Sie Ihr normales Passwort oder ein App-Passwort

**E-Mail-Berechtigungen:**

Nicht alle Benutzer haben automatisch Zugriff auf den E-Mail-Client. Administratoren können E-Mail-Berechtigungen in den System-Einstellungen verwalten:

- **Lesen**: Benutzer kann E-Mails lesen
- **Senden**: Benutzer kann E-Mails senden

---

## OnlyOffice Konfiguration

### OnlyOffice aktivieren

Wenn Sie OnlyOffice Document Server installiert haben, aktivieren Sie es in der `.env`:

```env
ONLYOFFICE_ENABLED=True
ONLYOFFICE_DOCUMENT_SERVER_URL=/onlyoffice
ONLYOFFICE_SECRET_KEY=dein-jwt-secret-key
```

**Wichtig:**
- `ONLYOFFICE_DOCUMENT_SERVER_URL` muss mit dem Nginx-Location-Pfad übereinstimmen
- `ONLYOFFICE_SECRET_KEY` muss mit dem JWT-Secret von OnlyOffice identisch sein (falls JWT aktiviert)

### OnlyOffice ohne JWT

Wenn OnlyOffice ohne JWT-Authentifizierung läuft, können Sie den Secret Key leer lassen:

```env
ONLYOFFICE_ENABLED=True
ONLYOFFICE_DOCUMENT_SERVER_URL=/onlyoffice
ONLYOFFICE_SECRET_KEY=
```

**Hinweis:** JWT wird für Produktionsumgebungen empfohlen.

### OnlyOffice testen

1. Laden Sie eine Word-, Excel- oder PowerPoint-Datei hoch
2. Klicken Sie auf "Bearbeiten" (falls verfügbar)
3. Das Dokument sollte sich im OnlyOffice-Editor öffnen

---

## Push-Benachrichtigungen

### VAPID Keys generieren

Für Push-Benachrichtigungen müssen VAPID Keys generiert werden:

```bash
python scripts/generate_vapid_keys.py
```

Die generierten Keys werden automatisch in die `.env`-Datei geschrieben:

```env
VAPID_PUBLIC_KEY=your-public-key-here
VAPID_PRIVATE_KEY=your-private-key-here
```

### Push-Benachrichtigungen aktivieren

1. VAPID Keys müssen in der `.env` gesetzt sein
2. Die Anwendung muss über HTTPS erreichbar sein (Push funktioniert nicht über HTTP)
3. Benutzer müssen Push-Benachrichtigungen in ihren Browsereinstellungen erlauben

### Push-Benachrichtigungen testen

Administratoren können Test-Benachrichtigungen senden:

1. Gehen Sie zu Einstellungen → System
2. Klicken Sie auf "Test-Benachrichtigung senden"
3. Sie sollten eine Push-Benachrichtigung erhalten

---

## System-Einstellungen

### Portal-Name und Logo

**Über den Setup-Assistenten:**
- Portal-Name wird beim ersten Start abgefragt
- Logo kann hochgeladen werden

**Manuell über Einstellungen:**
1. Gehen Sie zu Einstellungen → System (nur für Admins)
2. Ändern Sie den Portal-Namen
3. Laden Sie ein neues Logo hoch

### E-Mail-Footer

Konfigurieren Sie einen Standard-Footer für alle ausgehenden E-Mails:

1. Gehen Sie zu Einstellungen → System
2. Bearbeiten Sie "E-Mail-Footer Text"
3. Optional: Fügen Sie ein Footer-Bild hinzu

### Farbverlauf

Administratoren können einen benutzerdefinierten Farbverlauf für das Portal festlegen:

1. Gehen Sie zu Einstellungen → System
2. Wählen Sie "Farbverlauf" aus
3. Geben Sie einen CSS-Gradient ein (z.B. `linear-gradient(135deg, #667eea 0%, #764ba2 100%)`)

---

## Modul-Aktivierung

Administratoren können Module aktivieren oder deaktivieren:

1. Gehen Sie zu Einstellungen → Module
2. Aktivieren/Deaktivieren Sie Module nach Bedarf

**Verfügbare Module:**
- Dashboard
- Chat
- Dateiverwaltung
- Kalender
- E-Mail
- Zugangsdaten
- Bedienungsanleitungen
- Canvas
- Inventar
- Wiki
- Kommentare

**Hinweis:** Deaktivierte Module erscheinen nicht in der Navigation und sind für Benutzer nicht zugänglich.

---

## Benutzerverwaltung

### Ersten Admin erstellen

**Methode 1: Über die Datenbank**

```sql
UPDATE users SET is_active=1, is_admin=1 WHERE email='ihre@email.de';
```

**Methode 2: Über den Setup-Assistenten**

Beim ersten Start können Sie direkt einen Admin-Benutzer erstellen.

**Methode 3: Über Python Shell**

```bash
python
```

```python
from app import create_app, db
from app.models.user import User

app = create_app('production')
with app.app_context():
    admin = User(
        email='admin@example.com',
        first_name='Admin',
        last_name='User',
        is_active=True,
        is_admin=True
    )
    admin.set_password('SicheresPasswort123!')
    db.session.add(admin)
    db.session.commit()
    print("Admin erstellt!")
```

### Benutzer aktivieren

Neue Benutzer müssen von einem Administrator aktiviert werden:

1. Gehen Sie zu Einstellungen → Benutzer
2. Finden Sie den zu aktivierenden Benutzer
3. Klicken Sie auf "Aktivieren"

**Hinweis:** Standardmäßig sind neue Benutzer inaktiv und müssen aktiviert werden.

### Admin-Rechte vergeben

1. Gehen Sie zu Einstellungen → Benutzer
2. Finden Sie den Benutzer
3. Klicken Sie auf "Als Admin festlegen"

### E-Mail-Bestätigung

Benutzer müssen ihre E-Mail-Adresse bestätigen, bevor sie auf alle Funktionen zugreifen können:

1. Nach der Registrierung erhalten Benutzer eine Bestätigungs-E-Mail
2. Klicken Sie auf den Link in der E-Mail
3. Die E-Mail-Adresse ist bestätigt

**Hinweis:** Administratoren können die E-Mail-Bestätigung für Benutzer überspringen, indem sie `is_email_confirmed=1` in der Datenbank setzen.

---

## Whitelist-Verwaltung

Administratoren können eine Whitelist für Registrierungen einrichten:

1. Gehen Sie zu Einstellungen → System
2. Aktivieren Sie "Whitelist aktivieren"
3. Fügen Sie E-Mail-Adressen oder Domains zur Whitelist hinzu

**Whitelist-Typen:**
- **E-Mail**: Exakte E-Mail-Adresse (z.B. `user@example.com`)
- **Domain**: Alle E-Mail-Adressen einer Domain (z.B. `@example.com`)

---

## Sicherheitseinstellungen

### SECRET_KEY

Der `SECRET_KEY` ist kritisch für die Sicherheit der Anwendung:

```bash
# Generieren Sie einen sicheren Schlüssel
python -c "import secrets; print(secrets.token_hex(32))"
```

Fügen Sie den generierten Schlüssel in die `.env` ein:

```env
SECRET_KEY=ihr-generierter-schlüssel-hier
```

**Wichtig:**
- Verwenden Sie niemals den Standard-Schlüssel in Produktion
- Teilen Sie den SECRET_KEY niemals öffentlich
- Bewahren Sie Backups des SECRET_KEY sicher auf

### Session-Einstellungen

Für Produktionsumgebungen sollten Sie sichere Session-Cookies aktivieren:

```env
SESSION_COOKIE_SECURE=True
SESSION_COOKIE_HTTPONLY=True
SESSION_COOKIE_SAMESITE=Lax
```

**Hinweis:** `SESSION_COOKIE_SECURE=True` erfordert HTTPS.

---

## Backup-Konfiguration

### Datenbank-Backup

Erstellen Sie regelmäßige Backups der Datenbank:

```bash
# MySQL/MariaDB
mysqldump -u teamportal -p teamportal > backup_$(date +%Y%m%d).sql

# SQLite
cp teamportal.db backup_$(date +%Y%m%d).db
```

### Upload-Verzeichnis sichern

```bash
tar -czf uploads_backup_$(date +%Y%m%d).tar.gz uploads/
```

### Automatische Backups

Richten Sie einen Cron-Job für automatische Backups ein:

```bash
# Crontab bearbeiten
crontab -e

# Tägliches Backup um 2 Uhr morgens
0 2 * * * /pfad/zum/backup-script.sh
```

---

## Performance-Optimierung

### Gunicorn-Worker

Passen Sie die Anzahl der Gunicorn-Worker an Ihre CPU-Kerne an:

```ini
# Faustregel: (2 x CPU-Kerne) + 1
# Für 4 CPU-Kerne: -w 9
command=/var/www/teamportal/venv/bin/gunicorn -w 9 -b 127.0.0.1:5000 --timeout 600 wsgi:app
```

### Datenbank-Verbindungspool

Die Datenbank-Verbindungspool-Einstellungen sind bereits in `config.py` optimiert:

```python
SQLALCHEMY_ENGINE_OPTIONS = {
    'pool_recycle': 280,
    'pool_pre_ping': True,
    'pool_timeout': 20,
    'pool_size': 10,
    'max_overflow': 20,
}
```

---

## Nächste Schritte

Nach der Konfiguration:

1. Erkunden Sie die [Modul-Dokumentationen](Module/) für detaillierte Erklärungen
2. Konfigurieren Sie [Benachrichtigungseinstellungen](Module/Einstellungen.md#benachrichtigungen) für Ihre Benutzer
3. Laden Sie erste Dateien hoch und testen Sie die Funktionalität
4. Erstellen Sie erste Termine im Kalender
5. Testen Sie den Chat mit mehreren Benutzern

---

**Bei Fragen oder Problemen:** Siehe [Troubleshooting](Troubleshooting) oder die entsprechenden Modul-Dokumentationen.

