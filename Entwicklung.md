# Entwicklung

Entwickler-Dokumentation für Prismateams.

## 📋 Inhaltsverzeichnis

- [Projektstruktur](#projektstruktur)
- [Entwicklungsumgebung](#entwicklungsumgebung)
- [Code-Struktur](#code-struktur)
- [Erweiterungen](#erweiterungen)

---

## Projektstruktur

```
Prismateams_web/
├── app/
│   ├── __init__.py              # Flask App Factory
│   ├── models/                   # Datenbank-Modelle
│   ├── blueprints/               # Flask Blueprints (Module)
│   ├── templates/                # Jinja2 Templates
│   ├── static/                   # Statische Dateien
│   ├── tasks/                     # Hintergrund-Tasks
│   └── utils/                     # Hilfsfunktionen
├── docs/                          # Dokumentation
├── migrations/                    # Datenbank-Migrationen
├── scripts/                       # Hilfsskripte
├── uploads/                       # Upload-Verzeichnis
├── app.py                         # Einstiegspunkt (Entwicklung)
├── wsgi.py                        # WSGI-Einstiegspunkt (Produktion)
├── config.py                      # Konfiguration
└── requirements.txt               # Python Dependencies
```

---

## Entwicklungsumgebung

### Setup

1. Repository klonen
2. Virtual Environment erstellen
3. Dependencies installieren
4. `.env` konfigurieren
5. Datenbank initialisieren

Siehe [Installation](Installation) für Details.

### Entwicklungsserver starten

```bash
python app.py
```

Die Anwendung läuft auf `http://localhost:5000`

---

## Code-Struktur

### Blueprints

Module sind als Flask Blueprints organisiert:

- `auth.py` - Authentifizierung
- `dashboard.py` - Dashboard
- `chat.py` - Chat-System
- `files.py` - Dateiverwaltung
- `calendar.py` - Kalender
- `email.py` - E-Mail-Client
- `credentials.py` - Zugangsdaten
- `manuals.py` - Bedienungsanleitungen
- `canvas.py` - Canvas
- `inventory.py` - Inventar
- `settings.py` - Einstellungen
- `api.py` - REST API

### Models

Datenbank-Modelle befinden sich in `app/models/`:

- `user.py` - Benutzer
- `chat.py` - Chat-System
- `file.py` - Dateien
- `calendar.py` - Kalender
- `email.py` - E-Mails
- `credential.py` - Zugangsdaten
- `inventory.py` - Inventar
- etc.

---

## Erweiterungen

### Neues Modul hinzufügen

1. Erstellen Sie einen neuen Blueprint in `app/blueprints/`
2. Erstellen Sie Models in `app/models/`
3. Erstellen Sie Templates in `app/templates/`
4. Registrieren Sie den Blueprint in `app/__init__.py`
5. Fügen Sie Modul-Einstellungen hinzu

### API-Endpunkt hinzufügen

1. Fügen Sie Route in `app/blueprints/api.py` hinzu
2. Implementieren Sie Logik
3. Dokumentieren Sie den Endpunkt

---

**Weitere Informationen:**
- [API-Dokumentation](API)
- [Installation](Installation)

