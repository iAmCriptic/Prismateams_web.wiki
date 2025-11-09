# Canvas

Der Canvas-Bereich bietet einen kreativen Arbeitsplatz mit dynamischen Textfeldern für Notizen und Ideen.

![Canvas Übersicht](images/canvas-overview.png)

## 📋 Inhaltsverzeichnis

- [Übersicht](#übersicht)
- [Canvas erstellen](#canvas-erstellen)
- [Textfelder hinzufügen](#textfelder-hinzufügen)
- [Canvas bearbeiten](#canvas-bearbeiten)
- [Echtzeit-Kollaboration](#echtzeit-kollaboration)

---

## Übersicht

Der Canvas-Bereich bietet:

- **Kreativbereich** mit dynamischen Textfeldern
- **Freies Layout** für Notizen und Ideen
- **Speicherung** von Canvas-Inhalten
- **Echtzeit-Kollaboration** (falls implementiert)

---

## Canvas erstellen

### Neuen Canvas erstellen

1. Klicken Sie auf "Neuer Canvas"
2. Geben Sie einen Namen und eine Beschreibung ein
3. Der Canvas wird erstellt und geöffnet

![Canvas erstellen](images/canvas-create.png)

---

## Textfelder hinzufügen

### Textfeld erstellen

1. Klicken Sie auf "Textfeld hinzufügen"
2. Das Textfeld wird auf dem Canvas platziert
3. Geben Sie Text ein
4. Positionieren Sie das Textfeld durch Ziehen

### Textfeld formatieren

- **Schriftgröße**: Ändern Sie die Schriftgröße
- **Farbe**: Wählen Sie eine Textfarbe
- **Hintergrundfarbe**: Wählen Sie eine Hintergrundfarbe
- **Größe**: Ändern Sie die Größe des Textfelds

---

## Canvas bearbeiten

### Textfelder bearbeiten

1. Klicken Sie auf ein Textfeld
2. Bearbeiten Sie den Text
3. Ändern Sie Formatierung und Position
4. Änderungen werden automatisch gespeichert

### Textfelder löschen

1. Wählen Sie ein Textfeld aus
2. Klicken Sie auf "Löschen"
3. Das Textfeld wird entfernt

---

## Echtzeit-Kollaboration

### Mehrere Benutzer

Mehrere Benutzer können gleichzeitig an einem Canvas arbeiten:

- **Echtzeit-Synchronisation**: Änderungen werden sofort angezeigt
- **Farbcodierte Cursor**: Jeder Benutzer hat eine eigene Farbe
- **Live-Updates**: Sehen Sie, was andere Benutzer tun

---

## API

### Canvas abrufen

```http
GET /canvas/
```

### Canvas erstellen

```http
POST /canvas/create
Content-Type: application/x-www-form-urlencoded

name=Mein Canvas&description=Beschreibung
```

### Textfeld hinzufügen

```http
POST /canvas/{canvas_id}/add-text-field
Content-Type: application/json

{
  "content": "Textinhalt",
  "pos_x": 100,
  "pos_y": 50,
  "width": 200,
  "height": 100,
  "font_size": 14,
  "color": "#000000",
  "background_color": "#ffffff"
}
```

---

## Tipps und Tricks

### Canvas organisieren

- **Projekt-Canvas**: Erstellen Sie Canvas für verschiedene Projekte
- **Notizen-Canvas**: Nutzen Sie Canvas für schnelle Notizen
- **Brainstorming**: Verwenden Sie Canvas für Ideensammlung

---

## Häufige Fragen

**F: Kann ich Bilder in Canvas einfügen?**
A: Aktuell werden nur Textfelder unterstützt. Bilder könnten in zukünftigen Versionen verfügbar sein.

**F: Kann ich Canvas exportieren?**
A: Diese Funktion könnte in zukünftigen Versionen verfügbar sein.

---

**Weitere Informationen:**
- [Dashboard](Dashboard)
- [API-Dokumentation](API)

