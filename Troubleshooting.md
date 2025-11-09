# Troubleshooting

Lösungen für häufige Probleme bei der Installation und Verwendung von Prismateams.

## 📋 Inhaltsverzeichnis

- [Installation](#installation)
- [Datenbank](#datenbank)
- [E-Mail](#e-mail)
- [OnlyOffice](#onlyoffice)
- [Uploads](#uploads)
- [Push-Benachrichtigungen](#push-benachrichtigungen)
- [Performance](#performance)

---

## Installation

### Anwendung startet nicht

**Problem:** Die Anwendung startet nicht oder zeigt Fehler.

**Lösung:**
```bash
# Logs prüfen
sudo supervisorctl tail teamportal stderr

# Manuell starten zum Testen
cd /var/www/teamportal
sudo -u www-data ./venv/bin/python app.py
```

### Dependencies fehlen

**Problem:** Fehler beim Import von Modulen.

**Lösung:**
```bash
cd /var/www/teamportal
sudo ./venv/bin/pip install -r requirements.txt
```

---

## Datenbank

### Datenbankverbindung schlägt fehl

**Problem:** Die Anwendung kann nicht auf die Datenbank zugreifen.

**Lösung:**
```bash
# MariaDB-Status prüfen
sudo systemctl status mariadb

# Verbindung testen
mysql -u teamportal -p teamportal

# Prüfe die .env-Datei
sudo cat /var/www/teamportal/.env | grep DATABASE_URI
```

### Tabellen werden nicht erstellt

**Problem:** Datenbank-Tabellen werden nicht automatisch erstellt.

**Lösung:**
```bash
cd /var/www/teamportal
sudo -u www-data ./venv/bin/python scripts/init_database.py
```

---

## E-Mail

### E-Mails werden nicht gesendet

**Problem:** E-Mails werden nicht versendet.

**Lösung:**
- Überprüfen Sie SMTP-Einstellungen in `.env`
- Testen Sie die Verbindung mit einem E-Mail-Test-Tool
- Prüfen Sie Firewall-Einstellungen für Port 587/465
- Für Gmail: Verwenden Sie ein App-Passwort statt des normalen Passworts

### IMAP-Verbindung schlägt fehl

**Problem:** E-Mails können nicht abgerufen werden.

**Lösung:**
- Überprüfen Sie IMAP-Einstellungen in `.env`
- Stellen Sie sicher, dass IMAP in Ihrem E-Mail-Konto aktiviert ist
- Prüfen Sie Firewall-Einstellungen für Port 993

---

## OnlyOffice

### OnlyOffice funktioniert nicht

**Problem:** OnlyOffice öffnet Dokumente nicht oder zeigt Fehler.

**Lösung:**
```bash
# Prüfen ob OnlyOffice läuft
sudo docker ps  # Docker
sudo systemctl status ds-docservice  # DEB

# Prüfen Sie die Nginx-Konfiguration für /onlyoffice
sudo nginx -t

# Stellen Sie sicher, dass ONLYOFFICE_SECRET_KEY mit OnlyOffice JWT-Secret übereinstimmt
sudo cat /var/www/teamportal/.env | grep ONLYOFFICE_SECRET_KEY

# Prüfen Sie die OnlyOffice-Logs
sudo docker logs -f $(sudo docker ps -q --filter ancestor=onlyoffice/documentserver)
```

### JWT-Fehler

**Problem:** OnlyOffice zeigt JWT-Fehler.

**Lösung:**
- Stellen Sie sicher, dass `ONLYOFFICE_SECRET_KEY` in `.env` mit dem OnlyOffice JWT-Secret übereinstimmt
- Bei Docker: Der `JWT_SECRET` beim Start muss identisch sein
- Prüfen Sie die OnlyOffice-Logs auf JWT-Fehler

---

## Uploads

### Upload schlägt fehl

**Problem:** Datei-Uploads funktionieren nicht.

**Lösung:**
```bash
# Berechtigungen prüfen
ls -la /var/www/teamportal/uploads

# Berechtigungen korrigieren
sudo chown -R www-data:www-data /var/www/teamportal/uploads
sudo chmod -R 775 /var/www/teamportal/uploads
```

### Dateigröße zu groß

**Problem:** Upload schlägt bei großen Dateien fehl.

**Lösung:**
- Überprüfen Sie `MAX_CONTENT_LENGTH` in `.env`
- Überprüfen Sie Nginx `client_max_body_size`
- Überprüfen Sie PHP `upload_max_filesize` (falls verwendet)

---

## Push-Benachrichtigungen

### Push-Benachrichtigungen funktionieren nicht

**Problem:** Push-Benachrichtigungen werden nicht empfangen.

**Lösung:**
- Überprüfen Sie, ob VAPID Keys in `.env` gesetzt sind
- Generieren Sie neue Keys mit `python scripts/generate_vapid_keys.py`
- Stellen Sie sicher, dass HTTPS verwendet wird (Push funktioniert nicht über HTTP)
- Prüfen Sie die Browser-Konsole auf Fehler
- Überprüfen Sie die Service Worker-Registrierung

---

## Performance

### Langsame Ladezeiten

**Problem:** Die Anwendung lädt langsam.

**Lösung:**
- Erhöhen Sie die Anzahl der Gunicorn-Worker
- Aktivieren Sie Nginx-Caching für statische Dateien
- Überprüfen Sie die Datenbank-Indizes
- Optimieren Sie die Datenbank-Abfragen

### Hohe CPU-Auslastung

**Problem:** Hohe CPU-Auslastung.

**Lösung:**
- Reduzieren Sie die Anzahl der Gunicorn-Worker
- Überprüfen Sie Hintergrund-Tasks
- Optimieren Sie Datenbank-Abfragen

---

## Nginx

### 502 Bad Gateway

**Problem:** Nginx zeigt 502 Bad Gateway Fehler.

**Lösung:**
```bash
# Prüfen ob Gunicorn läuft
sudo supervisorctl status teamportal

# Überprüfen Sie die Logs
sudo tail -50 /var/log/teamportal/err.log

# Starten Sie Gunicorn neu
sudo supervisorctl restart teamportal
```

### Static Files werden nicht geladen

**Problem:** CSS/JS-Dateien werden nicht geladen.

**Lösung:**
- Überprüfen Sie die Nginx-Konfiguration für `/static`
- Stellen Sie sicher, dass der Pfad korrekt ist: `/var/www/teamportal/app/static`
- Prüfen Sie die Berechtigungen: `sudo chmod -R 755 app/static`

---

## Weitere Hilfe

Bei weiteren Problemen:

1. Prüfen Sie die Logs (siehe oben)
2. Überprüfen Sie die Konfiguration
3. Stellen Sie sicher, dass alle Services laufen
4. Prüfen Sie die Netzwerkverbindungen
5. Öffnen Sie ein Issue auf GitHub

---

**Weitere Informationen:**
- [Installation](Installation)
- [Einrichtung](Einrichtung)
- [Sicherheit](Sicherheit)

