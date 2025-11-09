Welcome to the Prismateams_web wiki!
# Prismateams - Team Portal Wiki

![Prismateams Logo](images/logo.png)

Willkommen im Prismateams Wiki! Dieses Wiki bietet eine umfassende Dokumentation für das Prismateams Team-Portal.

## 📋 Inhaltsverzeichnis

### 🚀 Schnellstart

- [Installation ohne OnlyOffice](Installation.md) - Schnelle Installation ohne Dokumenteneditor
- [Installation mit OnlyOffice](Installation-OnlyOffice.md) - Vollständige Installation mit OnlyOffice Document Server
- [Einrichtung und Konfiguration](Einrichtung.md) - Erste Schritte nach der Installation

### 📚 Modul-Dokumentationen

- [Dashboard](Module/Dashboard.md) - Übersicht und Schnellzugriff
- [Chat-System](Module/Chat.md) - Gruppen-Chats, Direktnachrichten und Push-Benachrichtigungen
- [Dateiverwaltung](Module/Dateiverwaltung.md) - Cloud-Speicher, OnlyOffice Integration, Versionierung
- [Kalender](Module/Kalender.md) - Termine, Teilnahme, öffentliche Kalender-Feeds
- [E-Mail-Client](Module/Email.md) - IMAP/SMTP Integration, E-Mail-Verwaltung
- [Zugangsdaten](Module/Zugangsdaten.md) - Sichere Passwortverwaltung
- [Bedienungsanleitungen](Module/Bedienungsanleitungen.md) - PDF-Verwaltung und Dokumentation
- [Canvas](Module/Canvas.md) - Kreativbereich mit dynamischen Textfeldern
- [Inventar-Verwaltung](Module/Inventar.md) - Produktverwaltung, QR-Codes, Ausleihsystem
- [Wiki](Module/Wiki.md) - Internes Wiki-System
- [Kommentare](Module/Kommentare.md) - Kommentar-System für verschiedene Module
- [Einstellungen](Module/Einstellungen.md) - Benutzer- und Systemeinstellungen

### 🔧 Weitere Dokumentationen

- [Deployment](Deployment.md) - Produktions-Deployment auf Ubuntu Server
- [API-Dokumentation](API.md) - RESTful API Referenz
- [Sicherheit](Sicherheit.md) - Sicherheitsrichtlinien und Best Practices
- [Troubleshooting](Troubleshooting.md) - Häufige Probleme und Lösungen
- [Entwicklung](Entwicklung.md) - Entwickler-Dokumentation

---

## 🎯 Was ist Prismateams?

Prismateams ist ein umfassendes, webbasiertes Team-Portal mit modernem Design und vollständiger Funktionalität für Teams. Entwickelt mit Flask (Python) und Bootstrap 5.

![Dashboard Übersicht](images/dashboard-overview.png)

## ✨ Hauptfunktionen

### 📊 Dashboard
Übersicht mit Widgets für Termine, Chats und E-Mails. Schnellzugriff auf wichtige Informationen.

### 💬 Chat-System
- Haupt-Chat für alle Teammitglieder
- Gruppen-Chats für spezifische Teams
- Direktnachrichten zwischen Benutzern
- Medien-Upload (Bilder, Videos, Dokumente)
- Echtzeit-Nachrichten mit WebSocket-Unterstützung
- Push-Benachrichtigungen

### 📁 Dateiverwaltung
- Cloud-Speicher mit Ordnerstruktur
- Dateiversionierung (letzte 3 Versionen)
- **OnlyOffice Integration** - Online-Bearbeitung von Dokumenten direkt im Browser
- Datei-Sharing mit anderen Benutzern
- Markdown-Vorschau

### 📅 Kalender
- Gemeinsame Termine mit Teilnahmestatus
- Termine erstellen, bearbeiten und löschen
- Teilnahme zusagen/absagen
- Benachrichtigungen für anstehende Termine

### 📧 E-Mail-Client
- Zentrales E-Mail-Konto mit IMAP/SMTP-Integration
- E-Mails lesen, senden und verwalten
- Anhänge unterstützt
- E-Mail-Berechtigungen pro Benutzer

### 🔐 Zugangsdaten-Verwaltung
- Sichere Passwortverwaltung mit Verschlüsselung (Fernet)
- Verschlüsselte Speicherung sensibler Daten
- Kategorisierung und Organisation

### 📦 Inventar-Verwaltung
- Produktverwaltung mit Kategorien und Ordnern
- QR-Code-Generierung für Produkte
- Ausleihsystem mit Transaktionsverfolgung
- Inventurlisten und PDF-Export

### 🎨 Canvas
Kreativbereich mit dynamischen Textfeldern für Notizen und Ideen.

### 📚 Bedienungsanleitungen
PDF-Verwaltung und zentrale Sammlung von Anleitungen.

### ⚙️ Einstellungen
- Benutzerprofile verwalten
- Dark Mode Support
- Personalisierbare Akzentfarben
- Benachrichtigungseinstellungen
- System-Einstellungen (nur für Admins)

## 🛠️ Technische Features

- ✅ **Mobile-First Design** mit Bootstrap 5
- ✅ **RESTful API** für zukünftige mobile Apps
- ✅ **Push-Benachrichtigungen** mit Web Push API (VAPID)
- ✅ **Service Worker** für Offline-Funktionalität
- ✅ **OnlyOffice Document Server Integration** (optional)
- ✅ **Benutzerverwaltung** mit Admin-Freischaltung
- ✅ **Rollenbasierte Berechtigungen** (User/Admin)
- ✅ **Dark Mode Support**
- ✅ **Personalisierbare Akzentfarben**
- ✅ **Sichere Passwort-Verschlüsselung** (Argon2)
- ✅ **Dateiversionierung**
- ✅ **Responsive Navigation** (Desktop Sidebar / Mobile Bottom Nav)
- ✅ **Setup-Assistent** für einfache Erstkonfiguration
- ✅ **Modulare Architektur** - Module können aktiviert/deaktiviert werden

## 🚀 Schnellstart

### 1. Installation wählen

**Für schnelle Tests ohne Dokumenteneditor:**
→ [Installation ohne OnlyOffice](Installation.md)

**Für Produktionsumgebung mit vollständiger Funktionalität:**
→ [Installation mit OnlyOffice](Installation-OnlyOffice.md)

### 2. Konfiguration

Nach der Installation folgen Sie der [Einrichtungsanleitung](Einrichtung.md) für:
- Datenbank-Konfiguration
- E-Mail-Einstellungen
- OnlyOffice Setup (falls gewählt)
- Erster Admin-User

### 3. Erste Schritte

1. Registrieren Sie sich als erster Benutzer
2. Aktivieren Sie sich als Admin (siehe [Einrichtung](Einrichtung.md))
3. Erkunden Sie die Module über die Navigation

## 📖 Dokumentationsstruktur

Dieses Wiki ist in mehrere Bereiche unterteilt:

- **Installation & Einrichtung**: Schritt-für-Schritt Anleitungen
- **Module**: Detaillierte Erklärungen zu jedem Modul
- **Deployment**: Produktions-Deployment auf Ubuntu Server
- **API**: RESTful API Referenz für Entwickler
- **Sicherheit**: Best Practices und Sicherheitsrichtlinien
- **Troubleshooting**: Lösungen für häufige Probleme

## 🆘 Hilfe benötigt?

- **Installationsprobleme?** → [Troubleshooting](Troubleshooting.md)
- **Fragen zu einem Modul?** → Siehe entsprechende Modul-Dokumentation
- **API-Entwicklung?** → [API-Dokumentation](API.md)
- **Sicherheitsfragen?** → [Sicherheit](Sicherheit.md)

## 📝 Beitragen

Beiträge zu diesem Wiki sind willkommen! Bitte erstellen Sie einen Pull Request oder öffnen Sie ein Issue auf GitHub.

---

**Entwickelt mit ❤️ für effiziente Team-Zusammenarbeit**

*Letzte Aktualisierung: NOV 2025*
