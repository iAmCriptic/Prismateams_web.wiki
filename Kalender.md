# Kalender

Der Kalender ermöglicht die Verwaltung von Terminen mit Teilnahmestatus, Benachrichtigungen und öffentlichen Kalender-Feeds.

![Kalender Übersicht](images/calendar-overview.png)

## 📋 Inhaltsverzeichnis

- [Übersicht](#übersicht)
- [Termine erstellen](#termine-erstellen)
- [Termine verwalten](#termine-verwalten)
- [Teilnahme](#teilnahme)
- [Öffentliche Kalender-Feeds](#öffentliche-kalender-feeds)
- [Benachrichtigungen](#benachrichtigungen)
- [API](#api)

---

## Übersicht

Der Kalender bietet:

- **Gemeinsame Termine** mit Teilnahmestatus
- **Termine erstellen, bearbeiten und löschen**
- **Teilnahme zusagen/absagen**
- **Übersichtliche Kalenderansicht**
- **Benachrichtigungen** für anstehende Termine
- **Öffentliche Kalender-Feeds** (iCal)

---

## Termine erstellen

### Neuen Termin erstellen

1. Klicken Sie auf "Neuer Termin"
2. Füllen Sie die Felder aus:
   - **Titel**: Name des Termins
   - **Beschreibung**: Details zum Termin
   - **Startzeit**: Wann beginnt der Termin?
   - **Endzeit**: Wann endet der Termin?
   - **Ort**: Wo findet der Termin statt?
3. Wählen Sie Teilnehmer aus
4. Speichern Sie den Termin

![Termin erstellen](images/calendar-create.png)

### Wiederkehrende Termine

Wiederkehrende Termine können erstellt werden:

1. Aktivieren Sie "Wiederkehrend"
2. Wählen Sie die Wiederholung:
   - Täglich
   - Wöchentlich
   - Monatlich
   - Jährlich
3. Geben Sie ein Enddatum an (optional)

---

## Termine verwalten

### Termine anzeigen

- **Monatsansicht**: Übersicht über den gesamten Monat
- **Wochenansicht**: Detaillierte Wochenansicht
- **Tagesansicht**: Alle Termine eines Tages
- **Listenansicht**: Chronologische Liste aller Termine

### Termine bearbeiten

1. Klicken Sie auf einen Termin
2. Klicken Sie auf "Bearbeiten"
3. Nehmen Sie Änderungen vor
4. Speichern Sie die Änderungen

**Hinweis:** Nur der Ersteller oder Administratoren können Termine bearbeiten.

### Termine löschen

1. Öffnen Sie einen Termin
2. Klicken Sie auf "Löschen"
3. Bestätigen Sie die Löschung

**Hinweis:** Nur der Ersteller oder Administratoren können Termine löschen.

---

## Teilnahme

### Teilnahme zusagen/absagen

1. Öffnen Sie einen Termin
2. Klicken Sie auf:
   - **Zusagen**: Sie nehmen am Termin teil
   - **Absagen**: Sie nehmen nicht am Termin teil
   - **Vielleicht**: Sie sind unsicher

### Teilnahmestatus anzeigen

- **Zugesagt**: Grüner Haken
- **Abgesagt**: Rotes X
- **Vielleicht**: Gelbes Fragezeichen
- **Keine Antwort**: Grauer Punkt

### Teilnehmer verwalten

**Als Ersteller:**
- Teilnehmer hinzufügen
- Teilnehmer entfernen
- Teilnahmestatus einsehen

**Als Administrator:**
- Alle Teilnehmer verwalten
- Teilnehmer entfernen

![Teilnahme](images/calendar-participation.png)

---

## Öffentliche Kalender-Feeds

### Feed erstellen

1. Gehen Sie zu Kalender → Feeds
2. Klicken Sie auf "Neuer Feed"
3. Geben Sie einen Namen ein
4. Wählen Sie Termine aus, die im Feed enthalten sein sollen
5. Speichern Sie den Feed

### Feed abonnieren

Öffentliche Feeds können als iCal-Datei abonniert werden:

1. Kopieren Sie die Feed-URL
2. Fügen Sie sie in Ihren Kalender-Client ein (z.B. Google Calendar, Outlook)
3. Der Feed wird automatisch synchronisiert

**Verwendung:**
- Integration in externe Kalender-Apps
- Teilen von Terminen mit externen Partnern
- Öffentliche Veranstaltungskalender

---

## Benachrichtigungen

### Benachrichtigungen aktivieren

1. Gehen Sie zu Einstellungen → Benachrichtigungen
2. Aktivieren Sie "Kalender-Benachrichtigungen"
3. Wählen Sie Erinnerungszeiten:
   - 15 Minuten vorher
   - 1 Stunde vorher
   - 1 Tag vorher

### Benachrichtigungstypen

**Push-Benachrichtigungen:**
- Erscheinen im Browser
- Funktioniert auch wenn die Seite geschlossen ist

**E-Mail-Benachrichtigungen:**
- E-Mail mit Termindetails
- Erinnerungen vor dem Termin

### Benachrichtigungseinstellungen

Sie können festlegen, für welche Termine Sie Benachrichtigungen erhalten:

- **Alle Termine**: Benachrichtigungen für alle Termine
- **Nur Teilnahme**: Nur für Termine, an denen Sie teilnehmen
- **Keine Benachrichtigungen**: Deaktivieren Sie alle Benachrichtigungen

---

## API

### Termine abrufen

```http
GET /api/events
```

**Response:**
```json
[
  {
    "id": 1,
    "title": "Team Meeting",
    "description": "Wöchentliches Team Meeting",
    "start_time": "2025-01-23T10:00:00",
    "end_time": "2025-01-23T11:00:00",
    "location": "Konferenzraum A",
    "created_by": "Max Mustermann",
    "participation_status": "accepted"
  }
]
```

### Termine für Zeitraum abrufen

```http
GET /calendar/api/events/range/{start_date}/{end_date}
```

**Parameter:**
- `start_date`: YYYY-MM-DD Format
- `end_date`: YYYY-MM-DD Format

### Termin erstellen

```http
POST /calendar/create
Content-Type: application/x-www-form-urlencoded

title=Team Meeting&description=Wöchentliches Meeting&start_time=2025-01-23T10:00:00&end_time=2025-01-23T11:00:00&location=Konferenzraum A&participants=1&participants=2
```

### Teilnahme an Termin

```http
POST /calendar/participate/{event_id}/{status}
```

**Status:** `accepted` oder `declined`

---

## Tipps und Tricks

### Termine organisieren

- **Farbcodierung**: Verwenden Sie Beschreibungen für Kategorien
- **Wiederkehrende Termine**: Nutzen Sie Wiederholungen für regelmäßige Termine
- **Erinnerungen**: Aktivieren Sie Benachrichtigungen für wichtige Termine

### Kalender-Feeds nutzen

- **Externe Integration**: Abonnieren Sie Feeds in externen Kalendern
- **Öffentliche Termine**: Teilen Sie öffentliche Feeds mit Partnern
- **Projekt-Kalender**: Erstellen Sie Feeds für spezifische Projekte

### Teilnahme verwalten

- **Frühzeitig zusagen**: Geben Sie frühzeitig Bescheid
- **Status aktualisieren**: Aktualisieren Sie Ihren Status bei Änderungen
- **Teilnehmerliste**: Überprüfen Sie die Teilnehmerliste vor dem Termin

---

## Häufige Fragen

**F: Kann ich Termine verschieben?**
A: Ja, Sie können Termine bearbeiten und Start-/Endzeit ändern.

**F: Werden gelöschte Termine wiederhergestellt?**
A: Nein, gelöschte Termine können nicht wiederhergestellt werden.

**F: Kann ich Termine exportieren?**
A: Ja, Sie können öffentliche Feeds als iCal-Datei exportieren.

**F: Funktionieren Benachrichtigungen auf mobilen Geräten?**
A: Push-Benachrichtigungen funktionieren auf mobilen Browsern, die Push-Benachrichtigungen unterstützen.

---

**Weitere Informationen:**
- [Dashboard](Dashboard)
- [Einstellungen](Einstellungen)
- [API-Dokumentation](API)

