# Zugangsdaten-Verwaltung

Die Zugangsdaten-Verwaltung ermöglicht die sichere Speicherung und Verwaltung von Passwörtern und Zugangsdaten mit Verschlüsselung.

![Zugangsdaten Übersicht](images/credentials-overview.png)

## 📋 Inhaltsverzeichnis

- [Übersicht](#übersicht)
- [Zugangsdaten erstellen](#zugangsdaten-erstellen)
- [Zugangsdaten verwalten](#zugangsdaten-verwalten)
- [Sicherheit](#sicherheit)
- [API](#api)

---

## Übersicht

Die Zugangsdaten-Verwaltung bietet:

- **Sichere Passwortverwaltung** mit Verschlüsselung (Fernet)
- **Verschlüsselte Speicherung** sensibler Daten
- **Kategorisierung** und Organisation von Zugangsdaten

---

## Zugangsdaten erstellen

### Neuen Eintrag erstellen

1. Klicken Sie auf "Neue Zugangsdaten"
2. Füllen Sie die Felder aus:
   - **Website-URL**: URL der Website
   - **Website-Name**: Name der Website/Service
   - **Benutzername**: Ihr Benutzername
   - **Passwort**: Ihr Passwort (wird verschlüsselt gespeichert)
   - **Notizen**: Zusätzliche Informationen (optional)
3. Speichern Sie die Zugangsdaten

![Zugangsdaten erstellen](images/credentials-create.png)

---

## Zugangsdaten verwalten

### Zugangsdaten anzeigen

- Alle Zugangsdaten werden in einer Liste angezeigt
- Klicken Sie auf einen Eintrag, um Details zu sehen

### Passwort anzeigen

1. Öffnen Sie einen Eintrag
2. Klicken Sie auf "Passwort anzeigen"
3. Das Passwort wird entschlüsselt angezeigt

**Sicherheitshinweis:** Passwörter werden nur bei Bedarf entschlüsselt.

### Zugangsdaten bearbeiten

1. Öffnen Sie einen Eintrag
2. Klicken Sie auf "Bearbeiten"
3. Nehmen Sie Änderungen vor
4. Speichern Sie die Änderungen

### Zugangsdaten löschen

1. Öffnen Sie einen Eintrag
2. Klicken Sie auf "Löschen"
3. Bestätigen Sie die Löschung

---

## Sicherheit

### Verschlüsselung

- **Fernet-Verschlüsselung**: Symmetrische Verschlüsselung für Passwörter
- **Schlüssel-Management**: Verschlüsselungsschlüssel wird sicher verwaltet
- **Keine Klartext-Speicherung**: Passwörter werden niemals im Klartext gespeichert

### Best Practices

- **Starke Passwörter**: Verwenden Sie starke, eindeutige Passwörter
- **Regelmäßige Updates**: Aktualisieren Sie Passwörter regelmäßig
- **Zwei-Faktor-Authentifizierung**: Aktivieren Sie 2FA wo möglich

---

## API

### Zugangsdaten abrufen

```http
GET /api/credentials?limit=50&offset=0
```

**Response:**
```json
{
  "items": [
    {
      "id": 7,
      "website_url": "https://example.com",
      "website_name": "Example",
      "username": "user",
      "notes": "Notizen",
      "created_at": "2025-01-22T10:00:00"
    }
  ],
  "total": 1,
  "limit": 50,
  "offset": 0
}
```

### Passwort anzeigen

```http
GET /api/credentials/{credential_id}/password
```

**Response:**
```json
{
  "password": "entschlüsseltes_passwort"
}
```

---

## Häufige Fragen

**F: Wie sicher ist die Verschlüsselung?**
A: Die Verschlüsselung verwendet Fernet, einen modernen Verschlüsselungsstandard.

**F: Kann ich Zugangsdaten exportieren?**
A: Diese Funktion könnte in zukünftigen Versionen verfügbar sein.

**F: Wer kann meine Zugangsdaten sehen?**
A: Nur Sie können Ihre eigenen Zugangsdaten sehen und verwalten.

---

**Weitere Informationen:**
- [Sicherheit](Sicherheit)
- [Einstellungen](Einstellungen)

