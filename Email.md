# E-Mail-Client

Der integrierte E-Mail-Client ermöglicht das Lesen, Senden und Verwalten von E-Mails über IMAP/SMTP-Integration.

![E-Mail Übersicht](images/email-overview.png)

## 📋 Inhaltsverzeichnis

- [Übersicht](#übersicht)
- [E-Mail-Konfiguration](#e-mail-konfiguration)
- [E-Mails lesen](#e-mails-lesen)
- [E-Mails senden](#e-mails-senden)
- [E-Mail-Berechtigungen](#e-mail-berechtigungen)
- [Anhänge](#anhänge)
- [API](#api)

---

## Übersicht

Der E-Mail-Client bietet:

- **Zentrales E-Mail-Konto** mit IMAP/SMTP-Integration
- **E-Mails lesen, senden und verwalten**
- **Anhänge unterstützt**
- **E-Mail-Berechtigungen** pro Benutzer (Admin-Verwaltung)
- **HTML-E-Mail-Unterstützung**

---

## E-Mail-Konfiguration

### SMTP-Einstellungen (E-Mail-Versand)

Konfigurieren Sie SMTP in der `.env`:

```env
MAIL_SERVER=smtp.gmail.com
MAIL_PORT=587
MAIL_USE_TLS=True
MAIL_USERNAME=ihr-email@gmail.com
MAIL_PASSWORD=ihr-app-passwort
MAIL_DEFAULT_SENDER=ihr-email@gmail.com
```

### IMAP-Einstellungen (E-Mail-Abruf)

Konfigurieren Sie IMAP in der `.env`:

```env
IMAP_SERVER=imap.gmail.com
IMAP_PORT=993
IMAP_USE_SSL=True
```

Siehe [Einrichtung](Einrichtung.md#e-mail-konfiguration) für Details.

---

## E-Mails lesen

### Posteingang

1. Navigieren Sie zu E-Mail → Posteingang
2. Alle E-Mails werden angezeigt
3. Klicken Sie auf eine E-Mail, um sie zu öffnen

### E-Mail-Ordner

- **Posteingang**: Eingegangene E-Mails
- **Gesendet**: Versendete E-Mails
- **Entwürfe**: Nicht versendete E-Mails
- **Papierkorb**: Gelöschte E-Mails
- **Spam**: Spam-E-Mails
- **Archiv**: Archivierte E-Mails

### E-Mails synchronisieren

E-Mails werden automatisch synchronisiert. Sie können auch manuell synchronisieren:

1. Klicken Sie auf "Synchronisieren"
2. Neue E-Mails werden abgerufen

---

## E-Mails senden

### E-Mail verfassen

1. Klicken Sie auf "Neue E-Mail"
2. Füllen Sie die Felder aus:
   - **An**: Empfänger-E-Mail-Adresse
   - **CC**: Kopie-Empfänger (optional)
   - **BCC**: Blindkopie-Empfänger (optional)
   - **Betreff**: E-Mail-Betreff
   - **Nachricht**: E-Mail-Inhalt
3. Fügen Sie Anhänge hinzu (optional)
4. Klicken Sie auf "Senden"

### HTML-E-Mails

Sie können HTML-E-Mails verfassen:

- **Rich Text Editor**: Formatierungstools verfügbar
- **HTML-Quellcode**: Direkte HTML-Bearbeitung möglich

### E-Mail als Entwurf speichern

1. Verfassen Sie eine E-Mail
2. Klicken Sie auf "Als Entwurf speichern"
3. Die E-Mail wird im Entwürfe-Ordner gespeichert

---

## E-Mail-Berechtigungen

### Berechtigungen verwalten (Admin)

Administratoren können E-Mail-Berechtigungen für jeden Benutzer festlegen:

1. Gehen Sie zu Einstellungen → Benutzer
2. Wählen Sie einen Benutzer aus
3. Aktivieren/Deaktivieren Sie:
   - **Lesen**: Benutzer kann E-Mails lesen
   - **Senden**: Benutzer kann E-Mails senden

**Hinweis:** Standardmäßig haben alle Benutzer Lese- und Sendeberechtigung.

---

## Anhänge

### Anhänge hinzufügen

1. Beim Verfassen einer E-Mail
2. Klicken Sie auf "Anhang hinzufügen"
3. Wählen Sie eine Datei aus
4. Die Datei wird als Anhang hinzugefügt

**Maximale Anhanggröße:** 100 MB

### Anhänge herunterladen

1. Öffnen Sie eine E-Mail mit Anhängen
2. Klicken Sie auf einen Anhang
3. Die Datei wird heruntergeladen

---

## API

### E-Mails abrufen

```http
GET /api/email?limit=50&offset=0
```

**Response:**
```json
{
  "items": [
    {
      "id": 1,
      "from": "absender@example.com",
      "to": ["empfaenger@example.com"],
      "subject": "Betreff",
      "snippet": "Erste Zeilen…",
      "received_at": "2025-01-22T10:30:00",
      "unread": true
    }
  ],
  "total": 1,
  "limit": 50,
  "offset": 0
}
```

### E-Mail senden

```http
POST /api/email
Content-Type: application/json

{
  "to": ["empfaenger@example.com"],
  "cc": ["cc@example.com"],
  "subject": "Betreff",
  "body": "Nachricht",
  "attachments": []
}
```

### E-Mails synchronisieren

```http
POST /api/email/sync
```

**Response:**
```json
{
  "success": true,
  "fetched": 12
}
```

---

## Tipps und Tricks

### E-Mail-Organisation

- **Ordner nutzen**: Organisieren Sie E-Mails in Ordnern
- **Archivieren**: Archivieren Sie wichtige E-Mails
- **Löschen**: Löschen Sie nicht benötigte E-Mails regelmäßig

### Anhänge verwalten

- **Größe beachten**: Beachten Sie die maximale Anhanggröße
- **Komprimieren**: Komprimieren Sie große Dateien vor dem Versand
- **Cloud-Links**: Verwenden Sie Cloud-Links für sehr große Dateien

---

## Häufige Fragen

**F: Kann ich mehrere E-Mail-Konten verwenden?**
A: Aktuell wird nur ein zentrales E-Mail-Konto unterstützt.

**F: Werden E-Mails automatisch synchronisiert?**
A: Ja, E-Mails werden regelmäßig automatisch synchronisiert.

**F: Kann ich E-Mails weiterleiten?**
A: Diese Funktion könnte in zukünftigen Versionen verfügbar sein.

---

**Weitere Informationen:**
- [Einrichtung](Einrichtung.md#e-mail-konfiguration)
- [Einstellungen](Einstellungen)
- [API-Dokumentation](API)

