# Deployment

Diese Anleitung beschreibt das Deployment von Prismateams auf einem Produktionsserver.

## 📋 Inhaltsverzeichnis

- [Übersicht](#übersicht)
- [Voraussetzungen](#voraussetzungen)
- [Deployment-Schritte](#deployment-schritte)
- [Wartung](#wartung)
- [Performance-Optimierung](#performance-optimierung)

---

## Übersicht

Diese Anleitung beschreibt das Deployment auf einem Ubuntu Server. Für andere Betriebssysteme können die Schritte angepasst werden.

**Empfohlene Umgebung:**
- Ubuntu Server 22.04 LTS oder höher
- Nginx als Reverse Proxy
- Gunicorn als WSGI-Server
- Supervisor für Prozessverwaltung
- MariaDB/MySQL als Datenbank

---

## Voraussetzungen

### Systemanforderungen

- **RAM**: Mindestens 2 GB (4 GB empfohlen)
- **CPU**: Mindestens 2 Kerne
- **Speicherplatz**: Mindestens 20 GB
- **Betriebssystem**: Ubuntu Server 22.04 LTS oder höher

### Software-Anforderungen

- Python 3.8 oder höher
- MariaDB/MySQL
- Nginx
- Supervisor
- Git

---

## Deployment-Schritte

### Schritt 1: System vorbereiten

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y python3 python3-pip python3-venv nginx mariadb-server git supervisor
```

### Schritt 2: Datenbank einrichten

Siehe [Installation](Installation) für Details zur Datenbank-Einrichtung.

### Schritt 3: Anwendung installieren

Siehe [Installation](Installation) oder [Installation mit OnlyOffice](Installation-OnlyOffice) für Details.

### Schritt 4: SSL-Zertifikat einrichten

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d ihre-domain.de -d www.ihre-domain.de
```

### Schritt 5: Firewall konfigurieren

```bash
sudo ufw allow ssh
sudo ufw allow 'Nginx Full'
sudo ufw enable
```

---

## Wartung

### Updates einspielen

```bash
cd /var/www/teamportal
sudo -u www-data git pull
sudo ./venv/bin/pip install -r requirements.txt
sudo supervisorctl restart teamportal
```

### Backup erstellen

```bash
# Datenbank-Backup
sudo mysqldump -u teamportal -p teamportal > backup_$(date +%Y%m%d).sql

# Upload-Verzeichnis sichern
sudo tar -czf uploads_backup_$(date +%Y%m%d).tar.gz uploads/
```

### Logs überprüfen

```bash
# Application Logs
sudo tail -f /var/log/teamportal/out.log
sudo tail -f /var/log/teamportal/err.log

# Nginx Logs
sudo tail -f /var/log/nginx/error.log
```

---

## Performance-Optimierung

### Gunicorn-Worker

Passen Sie die Anzahl der Worker an:

```ini
# Faustregel: (2 x CPU-Kerne) + 1
command=/var/www/teamportal/venv/bin/gunicorn -w 9 -b 127.0.0.1:5000 --timeout 600 wsgi:app
```

### Nginx Caching

```nginx
location ~* \.(jpg|jpeg|png|gif|ico|css|js)$ {
    expires 30d;
    add_header Cache-Control "public, immutable";
}
```

---

**Weitere Informationen:**
- [Installation](Installation)
- [Installation mit OnlyOffice](Installation-OnlyOffice)
- [Troubleshooting](Troubleshooting)

