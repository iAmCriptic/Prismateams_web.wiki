# API-Dokumentation

Vollständige API-Referenz für Prismateams. Die API ist unter `/api/` verfügbar und unterstützt JSON-Responses.

## 📋 Inhaltsverzeichnis

- [Überblick](#überblick)
- [Authentifizierung](#authentifizierung)
- [Endpunkte](#endpunkte)
- [Fehlerbehandlung](#fehlerbehandlung)
- [Beispiele](#beispiele)

---

## Überblick

**Base URL:** `http://localhost:5000/api/`

**Authentifizierung:** Alle API-Endpunkte erfordern eine aktive Benutzer-Session (Login erforderlich).

**Format:** JSON

---

## Authentifizierung

### Login

```http
POST /api/auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123",
  "remember": true
}
```

**Response:**
```json
{
  "success": true,
  "user": {
    "id": 1,
    "email": "user@example.com",
    "full_name": "Max Mustermann",
    "is_admin": false
  }
}
```

---

## Endpunkte

### Benutzer

#### Alle Benutzer abrufen

```http
GET /api/users
```

#### Einzelnen Benutzer abrufen

```http
GET /api/users/{user_id}
```

### Chats

#### Alle Chats abrufen

```http
GET /api/chats
```

#### Nachrichten abrufen

```http
GET /api/chats/{chat_id}/messages
```

### Kalender

#### Alle Termine abrufen

```http
GET /api/events
```

#### Termin erstellen

```http
POST /api/events
```

### Dateien

#### Dateien abrufen

```http
GET /api/files?folder_id={folder_id}
```

#### Datei hochladen

```http
POST /api/files
Content-Type: multipart/form-data

file=@dokument.pdf&folder_id=1
```

### Dashboard

#### Statistiken abrufen

```http
GET /api/dashboard/stats
```

---

## Fehlerbehandlung

### HTTP Status Codes

- `200 OK`: Erfolgreiche Anfrage
- `400 Bad Request`: Ungültige Anfrage
- `401 Unauthorized`: Nicht authentifiziert
- `403 Forbidden`: Keine Berechtigung
- `404 Not Found`: Ressource nicht gefunden
- `500 Internal Server Error`: Server-Fehler

### Fehler-Response Format

```json
{
  "error": "Fehlermeldung",
  "success": false
}
```

---

## Beispiele

Siehe [API-Dokumentation](docs/API_Übersicht) für vollständige Beispiele und Details.

---

**Weitere Informationen:**
- [Entwicklung](Entwicklung)
- [Sicherheit](Sicherheit)

