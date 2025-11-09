# Chat-System

Das Chat-System ermöglicht die Kommunikation zwischen Teammitgliedern mit verschiedenen Chat-Typen, Medien-Uploads und Push-Benachrichtigungen.

![Chat Übersicht](images/chat-overview.png)

## 📋 Inhaltsverzeichnis

- [Übersicht](#übersicht)
- [Chat-Typen](#chat-typen)
- [Nachrichten senden](#nachrichten-senden)
- [Medien-Uploads](#medien-uploads)
- [Push-Benachrichtigungen](#push-benachrichtigungen)
- [Benachrichtigungseinstellungen](#benachrichtigungseinstellungen)
- [API](#api)

---

## Übersicht

Das Chat-System bietet:

- **Haupt-Chat** für alle Teammitglieder
- **Gruppen-Chats** für spezifische Teams
- **Direktnachrichten** zwischen einzelnen Benutzern
- **Medien-Uploads** (Bilder, Videos, Audio)
- **Echtzeit-Nachrichten** mit WebSocket-Unterstützung
- **Push-Benachrichtigungen** für neue Nachrichten
- **Chat-spezifische Benachrichtigungseinstellungen**

---

## Chat-Typen

### Haupt-Chat

Der Haupt-Chat ist automatisch für alle aktiven Benutzer verfügbar.

**Eigenschaften:**
- Alle aktiven Benutzer sind automatisch Mitglieder
- Neue Benutzer werden automatisch hinzugefügt
- Kann nicht gelöscht werden
- Ideal für Team-weite Kommunikation

![Haupt-Chat](images/chat-main.png)

### Gruppen-Chats

Gruppen-Chats können von jedem Benutzer erstellt werden.

**Erstellen eines Gruppen-Chats:**

1. Klicken Sie auf "Neuer Chat"
2. Wählen Sie "Gruppen-Chat"
3. Geben Sie einen Namen ein
4. Wählen Sie Teammitglieder aus
5. Erstellen Sie den Chat

**Eigenschaften:**
- Benutzerdefinierter Name
- Ausgewählte Mitglieder
- Kann von Mitgliedern verwaltet werden

![Gruppen-Chat erstellen](images/chat-create-group.png)

### Direktnachrichten

Direktnachrichten sind private Chats zwischen zwei Benutzern.

**Starten einer Direktnachricht:**

1. Klicken Sie auf einen Benutzer in der Benutzerliste
2. Oder verwenden Sie "Direktnachricht senden"
3. Ein neuer Chat wird automatisch erstellt (falls noch nicht vorhanden)

**Eigenschaften:**
- Automatische Erstellung beim ersten Kontakt
- Nur zwei Teilnehmer
- Private Kommunikation

![Direktnachricht](images/chat-direct.png)

---

## Nachrichten senden

### Textnachrichten

1. Wählen Sie einen Chat aus
2. Geben Sie Ihre Nachricht in das Eingabefeld ein
3. Drücken Sie Enter oder klicken Sie auf "Senden"

**Formatierung:**
- Einfacher Text wird unterstützt
- Zeilenumbrüche werden beibehalten
- URLs werden automatisch als Links erkannt

### Nachrichten bearbeiten

Aktuell können Nachrichten nicht bearbeitet werden. Diese Funktion könnte in zukünftigen Versionen verfügbar sein.

### Nachrichten löschen

Administratoren können Nachrichten löschen. Gelöschte Nachrichten werden als "[Gelöscht]" angezeigt.

---

## Medien-Uploads

Sie können verschiedene Medientypen in Chats teilen:

### Unterstützte Formate

**Bilder:**
- PNG, JPG, JPEG, GIF

**Videos:**
- MP4, WEBM, OGG

**Audio:**
- MP3, WAV, M4A

### Medien hochladen

1. Klicken Sie auf das Anhang-Symbol im Chat
2. Wählen Sie eine Datei aus
3. Die Datei wird automatisch hochgeladen und angezeigt

**Hinweise:**
- Maximale Dateigröße: 100 MB
- Bilder werden als Vorschaubilder angezeigt
- Videos können direkt im Chat abgespielt werden
- Audio-Dateien können direkt abgespielt werden

![Medien-Upload](images/chat-media-upload.png)

---

## Push-Benachrichtigungen

### Push-Benachrichtigungen aktivieren

1. Gehen Sie zu Einstellungen → Benachrichtigungen
2. Aktivieren Sie "Push-Benachrichtigungen"
3. Erlauben Sie Benachrichtigungen in Ihrem Browser

**Voraussetzungen:**
- VAPID Keys müssen konfiguriert sein (siehe [Einrichtung](Einrichtung.md#push-benachrichtigungen))
- HTTPS muss aktiviert sein (Push funktioniert nicht über HTTP)
- Browser muss Push-Benachrichtigungen unterstützen

### Benachrichtigungen erhalten

Sie erhalten Push-Benachrichtigungen für:
- Neue Nachrichten in Chats, in denen Sie Mitglied sind
- Direktnachrichten
- Erwähnungen (falls implementiert)

**Benachrichtigungsinhalt:**
- Chat-Name
- Absender
- Nachrichten-Vorschau
- Zeitstempel

---

## Benachrichtigungseinstellungen

### Globale Chat-Benachrichtigungen

Sie können Chat-Benachrichtigungen global aktivieren/deaktivieren:

1. Gehen Sie zu Einstellungen → Benachrichtigungen
2. Aktivieren/Deaktivieren Sie "Chat-Benachrichtigungen"

### Chat-spezifische Benachrichtigungen

Für jeden Chat können Sie individuelle Benachrichtigungseinstellungen festlegen:

1. Öffnen Sie einen Chat
2. Klicken Sie auf die Chat-Einstellungen
3. Aktivieren/Deaktivieren Sie Benachrichtigungen für diesen Chat

**Verwendung:**
- Stummschalten von Gruppen-Chats
- Wichtige Chats immer benachrichtigen
- Individuelle Kontrolle pro Chat

---

## Echtzeit-Updates

Das Chat-System verwendet WebSockets für Echtzeit-Updates:

- **Neue Nachrichten** erscheinen sofort ohne Seitenaktualisierung
- **Typing-Indicator** zeigt an, wenn jemand tippt
- **Lesebestätigungen** zeigen an, wann Nachrichten gelesen wurden

**Technische Details:**
- Socket.IO für WebSocket-Verbindungen
- Automatische Wiederverbindung bei Verbindungsabbruch
- Effiziente Nachrichtenübertragung

---

## API

### Chats abrufen

```http
GET /api/chats
```

**Response:**
```json
[
  {
    "id": 1,
    "name": "Haupt-Chat",
    "is_main_chat": true,
    "is_direct_message": false,
    "unread_count": 3,
    "last_message": {
      "content": "Hallo Team!",
      "created_at": "2025-01-22T10:30:00",
      "sender": "Max Mustermann"
    }
  }
]
```

### Nachrichten abrufen

```http
GET /api/chats/{chat_id}/messages
GET /api/chats/{chat_id}/messages?since=123
```

**Parameter:**
- `since` (optional): ID der letzten gelesenen Nachricht für inkrementelle Updates

**Response:**
```json
[
  {
    "id": 1,
    "sender_id": 1,
    "sender_name": "Max Mustermann",
    "content": "Hallo Team!",
    "message_type": "text",
    "media_url": null,
    "created_at": "2025-01-22T10:30:00"
  }
]
```

### Nachricht senden

```http
POST /chat/{chat_id}/send
Content-Type: multipart/form-data

content=Hallo Team!&file=@attachment.jpg
```

**Unterstützte Dateitypen:**
- Bilder: PNG, JPG, JPEG, GIF
- Videos: MP4, WEBM, OGG
- Audio: MP3, WAV, M4A

**Response:**
```json
{
  "id": 2,
  "sender_id": 1,
  "sender": "Max Mustermann",
  "content": "Hallo Team!",
  "message_type": "text",
  "media_url": null,
  "created_at": "2025-01-22T10:35:00"
}
```

### Chat erstellen

```http
POST /chat/create
Content-Type: application/x-www-form-urlencoded

name=Projekt Team&members=1&members=2&members=3
```

### Direktnachricht starten

```http
GET /chat/direct/{user_id}
```

---

## Tipps und Tricks

### Chat-Organisation

- **Gruppen-Chats** für Projekte oder Teams
- **Direktnachrichten** für private Gespräche
- **Haupt-Chat** für allgemeine Team-Kommunikation

### Medien teilen

- Verwenden Sie Bilder für Screenshots oder Diagramme
- Videos für Präsentationen oder Tutorials
- Audio für Voice-Memos oder Erklärungen

### Benachrichtigungen verwalten

- Stummschalten von aktiven Gruppen-Chats
- Wichtige Chats immer benachrichtigen
- Push-Benachrichtigungen für mobile Geräte nutzen

---

## Häufige Fragen

**F: Kann ich Nachrichten bearbeiten?**
A: Aktuell können Nachrichten nicht bearbeitet werden. Diese Funktion könnte in zukünftigen Versionen verfügbar sein.

**F: Werden gelöschte Nachrichten wirklich gelöscht?**
A: Gelöschte Nachrichten werden als "[Gelöscht]" markiert, bleiben aber in der Datenbank für Audit-Zwecke.

**F: Kann ich Dateien größer als 100 MB hochladen?**
A: Nein, die maximale Dateigröße beträgt 100 MB. Verwenden Sie die Dateiverwaltung für größere Dateien.

**F: Funktionieren Push-Benachrichtigungen auf allen Browsern?**
A: Push-Benachrichtigungen funktionieren auf modernen Browsern (Chrome, Firefox, Edge, Safari). Sie benötigen HTTPS.

---

**Weitere Informationen:**
- [Dashboard](Dashboard)
- [Einstellungen](Einstellungen)
- [API-Dokumentation](API)

