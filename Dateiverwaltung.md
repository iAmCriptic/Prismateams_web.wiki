# Dateiverwaltung

Die Dateiverwaltung bietet einen Cloud-Speicher mit Ordnerstruktur, Dateiversionierung und OnlyOffice Integration für die Online-Bearbeitung von Dokumenten.

![Dateiverwaltung Übersicht](images/files-overview.png)

## 📋 Inhaltsverzeichnis

- [Übersicht](#übersicht)
- [Ordnerstruktur](#ordnerstruktur)
- [Dateien hochladen](#dateien-hochladen)
- [OnlyOffice Integration](#onlyoffice-integration)
- [Dateiversionierung](#dateiversionierung)
- [Datei-Sharing](#datei-sharing)
- [Markdown-Vorschau](#markdown-vorschau)
- [API](#api)

---

## Übersicht

Die Dateiverwaltung bietet:

- **Cloud-Speicher** mit Ordnerstruktur
- **Dateiversionierung** (letzte 3 Versionen werden gespeichert)
- **OnlyOffice Integration** - Online-Bearbeitung von Dokumenten direkt im Browser
- **Datei-Sharing** mit anderen Benutzern
- **Markdown-Vorschau**
- **Upload** von verschiedenen Dateitypen

---

## Ordnerstruktur

### Ordner erstellen

1. Navigieren Sie zu dem Ordner, in dem Sie einen Unterordner erstellen möchten
2. Klicken Sie auf "Neuer Ordner"
3. Geben Sie einen Namen ein
4. Der Ordner wird erstellt

### Ordner verwalten

- **Umbenennen**: Klicken Sie auf den Ordner-Namen und bearbeiten Sie ihn
- **Löschen**: Klicken Sie auf "Löschen" (nur wenn der Ordner leer ist)
- **Verschieben**: Verwenden Sie Drag & Drop (falls implementiert)

![Ordnerstruktur](images/files-folders.png)

---

## Dateien hochladen

### Upload-Methoden

**Methode 1: Drag & Drop**
1. Ziehen Sie Dateien direkt in den Browser
2. Die Dateien werden automatisch hochgeladen

**Methode 2: Upload-Button**
1. Klicken Sie auf "Datei hochladen"
2. Wählen Sie eine oder mehrere Dateien aus
3. Die Dateien werden hochgeladen

**Methode 3: Mehrere Dateien**
- Halten Sie Strg (Windows) oder Cmd (Mac) gedrückt, um mehrere Dateien auszuwählen

### Unterstützte Dateitypen

- **Dokumente**: PDF, DOC, DOCX, XLS, XLSX, PPT, PPTX, TXT, MD
- **Bilder**: PNG, JPG, JPEG, GIF, WEBP
- **Videos**: MP4, WEBM, OGG
- **Audio**: MP3, WAV, M4A
- **Archive**: ZIP, RAR

**Maximale Dateigröße:** 100 MB

---

## OnlyOffice Integration

### OnlyOffice aktivieren

OnlyOffice muss in der `.env` aktiviert sein:

```env
ONLYOFFICE_ENABLED=True
ONLYOFFICE_DOCUMENT_SERVER_URL=/onlyoffice
ONLYOFFICE_SECRET_KEY=dein-jwt-secret-key
```

Siehe [Installation mit OnlyOffice](Installation-OnlyOffice) für Details.

### Dokumente bearbeiten

1. Laden Sie ein unterstütztes Dokument hoch
2. Klicken Sie auf "Bearbeiten"
3. Das Dokument öffnet sich im OnlyOffice-Editor
4. Bearbeiten Sie das Dokument direkt im Browser
5. Änderungen werden automatisch gespeichert

### Unterstützte Formate

**Word-Dokumente:**
- .docx, .doc, .odt, .rtf, .txt, .md, .markdown

**Excel-Tabellen:**
- .xlsx, .xls, .ods, .csv

**PowerPoint-Präsentationen:**
- .pptx, .ppt, .odp

**PDF:**
- .pdf (nur Ansicht, keine Bearbeitung)

### Kollaboration

Mehrere Benutzer können gleichzeitig an einem Dokument arbeiten:

- **Echtzeit-Synchronisation** - Änderungen werden sofort angezeigt
- **Farbcodierte Cursor** - Jeder Benutzer hat eine eigene Farbe
- **Kommentare** - Hinweise und Anmerkungen hinzufügen

![OnlyOffice Bearbeitung](images/files-onlyoffice-edit.png)

---

## Dateiversionierung

### Versionen anzeigen

1. Öffnen Sie eine Datei
2. Klicken Sie auf "Versionen"
3. Alle verfügbaren Versionen werden angezeigt

### Versionen verwalten

- **Aktuelle Version**: Die neueste Version ist standardmäßig aktiv
- **Version wiederherstellen**: Klicken Sie auf "Wiederherstellen" bei einer älteren Version
- **Version herunterladen**: Laden Sie eine spezifische Version herunter

**Hinweis:** Es werden maximal die letzten 3 Versionen gespeichert. Ältere Versionen werden automatisch gelöscht.

![Dateiversionierung](images/files-versions.png)

---

## Datei-Sharing

### Dateien teilen

1. Öffnen Sie eine Datei
2. Klicken Sie auf "Teilen"
3. Wählen Sie Benutzer aus, mit denen Sie die Datei teilen möchten
4. Die Datei ist für die ausgewählten Benutzer sichtbar

### Geteilte Dateien anzeigen

- Geteilte Dateien erscheinen im "Geteilt mit mir"-Ordner
- Sie können geteilte Dateien bearbeiten (falls Berechtigung vorhanden)

---

## Markdown-Vorschau

Markdown-Dateien (.md) werden automatisch als HTML-Vorschau angezeigt:

1. Laden Sie eine .md-Datei hoch
2. Klicken Sie auf "Anzeigen"
3. Die Markdown-Datei wird als formatierte HTML-Vorschau angezeigt

**Unterstützte Markdown-Features:**
- Überschriften
- Fettdruck und Kursivschrift
- Listen
- Links
- Code-Blöcke
- Tabellen

---

## Dateien verwalten

### Dateien anzeigen

- **Listenansicht**: Standardansicht mit Details
- **Rasteransicht**: Kachelansicht mit Vorschaubildern (falls implementiert)

### Dateien durchsuchen

- Verwenden Sie die Suchfunktion, um Dateien nach Namen zu finden
- Filter nach Dateityp (falls implementiert)

### Dateien löschen

1. Wählen Sie eine Datei aus
2. Klicken Sie auf "Löschen"
3. Bestätigen Sie die Löschung

**Hinweis:** Gelöschte Dateien können nicht wiederhergestellt werden (außer über Backups).

---

## API

### Dateien abrufen

```http
GET /api/files?folder_id={folder_id}
```

**Response:**
```json
[
  {
    "id": 1,
    "name": "dokument.pdf",
    "size": 1024000,
    "mime_type": "application/pdf",
    "version": 1,
    "uploaded_by": "Max Mustermann",
    "uploaded_at": "2025-01-22T10:00:00"
  }
]
```

### Datei hochladen

```http
POST /files/upload
Content-Type: multipart/form-data

file=@dokument.pdf&folder_id=1
```

### Datei herunterladen

```http
GET /files/download/{file_id}
```

### Datei-Details abrufen

```http
GET /files/api/file-details/{file_id}
```

**Response:**
```json
{
  "success": true,
  "file": {
    "id": 1,
    "name": "dokument.pdf",
    "size": "1.0 MB",
    "type": "PDF",
    "uploader": "Max Mustermann",
    "created_at": "22.01.2025 10:00",
    "version": 1,
    "is_editable": false,
    "is_viewable": false
  },
  "versions": [
    {
      "id": 1,
      "version_number": 1,
      "is_current": true,
      "download_url": "/files/download-version/1"
    }
  ]
}
```

---

## Tipps und Tricks

### Ordnerstruktur organisieren

- **Projekt-basierte Ordner**: Erstellen Sie Ordner für jedes Projekt
- **Jahr/Monat-Struktur**: Organisieren Sie nach Datum
- **Kategorien**: Gruppieren Sie ähnliche Dateien

### OnlyOffice nutzen

- Bearbeiten Sie Dokumente direkt im Browser
- Nutzen Sie Kollaboration für Team-Arbeit
- Speichern Sie Änderungen regelmäßig

### Versionierung verwenden

- Laden Sie wichtige Dokumente regelmäßig neu hoch
- Überprüfen Sie Versionen vor dem Wiederherstellen
- Nutzen Sie Versionen für Backup-Zwecke

---

## Häufige Fragen

**F: Kann ich Dateien größer als 100 MB hochladen?**
A: Nein, die maximale Dateigröße beträgt 100 MB. Verwenden Sie externe Speicherlösungen für größere Dateien.

**F: Werden gelöschte Dateien wiederhergestellt?**
A: Nein, gelöschte Dateien können nicht wiederhergestellt werden. Erstellen Sie regelmäßig Backups.

**F: Kann ich OnlyOffice ohne JWT verwenden?**
A: Ja, OnlyOffice funktioniert auch ohne JWT, aber JWT wird für Produktionsumgebungen empfohlen.

**F: Wie viele Versionen werden gespeichert?**
A: Es werden maximal die letzten 3 Versionen gespeichert.

---

**Weitere Informationen:**
- [OnlyOffice Installation](Installation-OnlyOffice)
- [API-Dokumentation](API)
- [Dashboard](Dashboard)

