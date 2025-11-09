# Installation ohne OnlyOffice Support

Diese Anleitung führt Sie Schritt für Schritt durch die Installation von Prismateams **ohne** OnlyOffice Document Server. Diese Variante ist ideal für schnelle Tests oder wenn Sie keine Online-Dokumentenbearbeitung benötigen.

> **Hinweis:** Wenn Sie OnlyOffice Document Server für die Online-Bearbeitung von Dokumenten benötigen, folgen Sie der [Installation mit OnlyOffice](Installation-OnlyOffice).

## 📋 Voraussetzungen

### Systemanforderungen

- **Python**: 3.8 oder höher
- **Datenbank**: MariaDB/MySQL (empfohlen) oder SQLite (für Entwicklung)
- **Betriebssystem**: Windows, Linux oder macOS
- **RAM**: Mindestens 2 GB (4 GB empfohlen)
- **Speicherplatz**: Mindestens 5 GB freier Speicherplatz

### Für Produktions-Deployment

- **Ubuntu Server**: 20.04 LTS oder höher (empfohlen)
- **Nginx**: Als Reverse Proxy
- **Supervisor** oder **systemd**: Für Prozessverwaltung
- **Gunicorn**: WSGI-Server für Produktion

---

## 🚀 Schnellstart (Entwicklung)

### Schritt 1: Repository klonen

```bash
git clone https://github.com/yourusername/Primsateams_web_V0.git
cd Prismateams_web_V0
```

### Schritt 2: Virtual Environment erstellen

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

**Linux/Mac:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### Schritt 3: Dependencies installieren

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### Schritt 4: Umgebungsvariablen konfigurieren

Kopieren Sie die Beispiel-Datei:

**Windows:**
```bash
copy docs\env.example .env
```

**Linux/Mac:**
```bash
cp docs/env.example .env
```

Bearbeiten Sie `.env` und setzen Sie mindestens:

```env
# Flask Configuration
SECRET_KEY=ihr-geheimer-schluessel-hier
FLASK_ENV=development

# Database Configuration
# Für SQLite (Standard für Entwicklung):
DATABASE_URI=sqlite:///teamportal.db

# Für MySQL/MariaDB:
# DATABASE_URI=mysql+pymysql://username:password@localhost/teamportal
```

**Wichtig:** Generieren Sie einen sicheren `SECRET_KEY` mit:
```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

### Schritt 5: Datenbank initialisieren

Die Datenbank wird automatisch beim ersten Start erstellt. Sie können auch manuell initialisieren:

```bash
python scripts/init_database.py
```

**Für MySQL/MariaDB:** Erstellen Sie zuerst die Datenbank:

```sql
CREATE DATABASE teamportal CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'teamportal'@'localhost' IDENTIFIED BY 'IhrSicheresPasswort123!';
GRANT ALL PRIVILEGES ON teamportal.* TO 'teamportal'@'localhost';
FLUSH PRIVILEGES;
```

Dann aktualisieren Sie die `.env`:
```env
DATABASE_URI=mysql+pymysql://teamportal:IhrSicheresPasswort123!@localhost/teamportal
```

### Schritt 6: Anwendung starten

```bash
python app.py
```

Die Anwendung läuft nun auf `http://localhost:5000`

### Schritt 7: Ersten Admin-User erstellen

1. Öffnen Sie `http://localhost:5000` im Browser
2. Registrieren Sie sich über `/register`
3. Aktivieren Sie den Benutzer manuell in der Datenbank:

**Für SQLite:**
```bash
sqlite3 teamportal.db
UPDATE users SET is_active=1, is_admin=1 WHERE email='ihre@email.de';
.exit
```

**Für MySQL/MariaDB:**
```bash
mysql -u root -p
USE teamportal;
UPDATE users SET is_active=1, is_admin=1 WHERE email='ihre@email.de';
EXIT;
```

Alternativ können Sie den Setup-Assistenten verwenden, der beim ersten Start automatisch erscheint.

---

## 📦 Produktionsinstallation (Ubuntu Server)

### Schritt 1: System vorbereiten

```bash
# System aktualisieren
sudo apt update && sudo apt upgrade -y

# Notwendige Pakete installieren
sudo apt install -y python3 python3-pip python3-venv nginx mariadb-server git supervisor
```

### Schritt 2: MariaDB einrichten

```bash
# MariaDB absichern
sudo mysql_secure_installation

# Datenbank und Benutzer erstellen
sudo mysql -u root -p
```

In der MySQL-Konsole:
```sql
CREATE DATABASE teamportal CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'teamportal'@'localhost' IDENTIFIED BY 'IhrSicheresPasswort123!';
GRANT ALL PRIVILEGES ON teamportal.* TO 'teamportal'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

### Schritt 3: Anwendung installieren

```bash
# Verzeichnis erstellen
sudo mkdir -p /var/www
cd /var/www

# Repository klonen
sudo git clone https://github.com/yourusername/Primsateams_web_V0.git teamportal
cd teamportal

# Virtual Environment erstellen
sudo python3 -m venv venv

# Dependencies installieren
sudo ./venv/bin/pip install --upgrade pip
sudo ./venv/bin/pip install -r requirements.txt
```

### Schritt 4: Konfiguration

```bash
# .env erstellen
sudo cp docs/env.example .env
sudo nano .env
```

Wichtige Einstellungen in `.env`:

```env
# Flask Configuration
SECRET_KEY=GeneriereSicherenSchlüsselMit32ZeichenOderMehr
FLASK_ENV=production

# Database Configuration
DATABASE_URI=mysql+pymysql://teamportal:IhrSicheresPasswort123!@localhost/teamportal

# Email Configuration (falls benötigt)
MAIL_SERVER=smtp.gmail.com
MAIL_PORT=587
MAIL_USE_TLS=True
MAIL_USERNAME=ihr-email@gmail.com
MAIL_PASSWORD=ihr-app-passwort

# IMAP Configuration (falls benötigt)
IMAP_SERVER=imap.gmail.com
IMAP_PORT=993
IMAP_USE_SSL=True

# ONLYOFFICE ist deaktiviert (Standard)
ONLYOFFICE_ENABLED=False
```

### Schritt 5: Berechtigungen setzen

```bash
# Upload-Verzeichnisse erstellen
sudo mkdir -p uploads/{files,chat,manuals,profile_pics,inventory/product_images,system}

# Berechtigungen setzen
sudo chown -R www-data:www-data /var/www/teamportal
sudo chmod -R 755 /var/www/teamportal
sudo chmod -R 775 /var/www/teamportal/uploads
```

### Schritt 6: Supervisor konfigurieren

```bash
sudo nano /etc/supervisor/conf.d/teamportal.conf
```

Inhalt:

```ini
[program:teamportal]
directory=/var/www/teamportal
command=/var/www/teamportal/venv/bin/gunicorn -w 4 -b 127.0.0.1:5000 --timeout 600 wsgi:app
user=www-data
autostart=true
autorestart=true
stopasgroup=true
killasgroup=true
stderr_logfile=/var/log/teamportal/err.log
stdout_logfile=/var/log/teamportal/out.log
environment=PATH="/var/www/teamportal/venv/bin",FLASK_ENV="production"
```

```bash
# Log-Verzeichnis erstellen
sudo mkdir -p /var/log/teamportal
sudo chown www-data:www-data /var/log/teamportal

# Supervisor neu laden
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl start teamportal
sudo supervisorctl status teamportal
```

**Wichtig:** Für den ersten Start verwenden Sie `-w 1` (nur 1 Worker), um Probleme bei der Datenbank-Initialisierung zu vermeiden. Nach dem ersten erfolgreichen Start können Sie auf `-w 4` umstellen.

### Schritt 7: Nginx konfigurieren

```bash
sudo nano /etc/nginx/sites-available/teamportal
```

Inhalt:

```nginx
server {
    listen 80;
    server_name ihre-domain.de www.ihre-domain.de;

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;

    # File upload limit
    client_max_body_size 100M;

    # Hauptanwendung
    location / {
        proxy_pass http://127.0.0.1:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # WebSocket support
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }

    # Statische Dateien
    location /static {
        alias /var/www/teamportal/app/static;
        expires 30d;
        add_header Cache-Control "public, immutable";
    }

    # Uploads
    location /uploads {
        alias /var/www/teamportal/uploads;
        expires 7d;
    }
}
```

```bash
# Site aktivieren
sudo ln -s /etc/nginx/sites-available/teamportal /etc/nginx/sites-enabled/

# Standard-Site deaktivieren (falls vorhanden)
sudo rm -f /etc/nginx/sites-enabled/default

# Nginx testen und neu starten
sudo nginx -t
sudo systemctl restart nginx
```

### Schritt 8: SSL mit Let's Encrypt (optional, aber empfohlen)

```bash
# Certbot installieren
sudo apt install -y certbot python3-certbot-nginx

# SSL-Zertifikat erstellen
sudo certbot --nginx -d ihre-domain.de -d www.ihre-domain.de

# Automatische Erneuerung testen
sudo certbot renew --dry-run
```

### Schritt 9: Firewall konfigurieren

```bash
# UFW installieren (falls nicht vorhanden)
sudo apt install -y ufw

# Firewall-Regeln setzen
sudo ufw allow ssh
sudo ufw allow 'Nginx Full'
sudo ufw enable
sudo ufw status
```

### Schritt 10: Ersten Admin erstellen (Optional - Alternativ über Setup assistent)

```bash
# Zur Anwendung gehen
cd /var/www/teamportal

# Flask Shell öffnen
sudo -u www-data ./venv/bin/python
```

In der Python-Shell:
```python
from app import create_app, db
from app.models.user import User

app = create_app('production')
with app.app_context():
    # Admin-Benutzer erstellen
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
exit()
```

---

## ✅ Überprüfung

Nach der Installation sollten Sie:

1. ✅ Die Anwendung unter `http://localhost:5000` (Entwicklung) oder `https://ihre-domain.de` (Produktion) erreichen können
2. ✅ Sich als Admin anmelden können
3. ✅ Das Dashboard sehen können
4. ✅ Module über die Navigation erreichen können

---

## 🔄 Unterschiede zur OnlyOffice-Variante

Diese Installation **ohne** OnlyOffice bedeutet:

- ✅ **Keine Online-Dokumentenbearbeitung**: Word-, Excel- und PowerPoint-Dateien können nicht direkt im Browser bearbeitet werden
- ✅ **Einfachere Installation**: Weniger Komponenten, schnellerer Setup
- ✅ **Weniger Ressourcen**: Geringerer RAM- und Speicherbedarf
- ✅ **Dateien können weiterhin**: hochgeladen, heruntergeladen, geteilt und in der Vorschau angezeigt werden

**Hinweis:** Sie können OnlyOffice später jederzeit hinzufügen, indem Sie der [Installation mit OnlyOffice](Installation-OnlyOffice) folgen.

---

## 🐛 Troubleshooting

### Anwendung startet nicht

```bash
# Logs prüfen
sudo supervisorctl tail teamportal stderr

# Manuell starten zum Testen
cd /var/www/teamportal
sudo -u www-data ./venv/bin/python app.py
```

### Datenbankverbindung schlägt fehl

```bash
# MariaDB-Status prüfen
sudo systemctl status mariadb

# Verbindung testen
mysql -u teamportal -p teamportal

# Prüfe die .env-Datei
sudo cat /var/www/teamportal/.env | grep DATABASE_URI
```

### Upload schlägt fehl

```bash
# Berechtigungen prüfen
ls -la /var/www/teamportal/uploads

# Berechtigungen korrigieren
sudo chown -R www-data:www-data /var/www/teamportal/uploads
sudo chmod -R 775 /var/www/teamportal/uploads
```

### Nginx zeigt 502 Bad Gateway

```bash
# Prüfen ob Gunicorn läuft
sudo supervisorctl status teamportal

# Neu starten
sudo supervisorctl restart teamportal

# Logs prüfen
sudo tail -50 /var/log/teamportal/err.log
```

Weitere Hilfe finden Sie im [Troubleshooting](Troubleshooting) Bereich.

---

## 📚 Nächste Schritte

Nach erfolgreicher Installation:

1. Lesen Sie die [Einrichtungsanleitung](Einrichtung) für die Konfiguration
2. Erkunden Sie die [Modul-Dokumentationen](Home) für detaillierte Erklärungen
3. Konfigurieren Sie [E-Mail-Einstellungen](Einrichtung.md#e-mail-konfiguration) falls benötigt
4. Aktivieren Sie [Push-Benachrichtigungen](Einrichtung.md#push-benachrichtigungen) für bessere Benachrichtigungen

---

**Viel Erfolg mit Prismateams!** 🎉

