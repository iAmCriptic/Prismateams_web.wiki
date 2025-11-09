# Dashboard

Das Dashboard ist die zentrale Übersichtsseite von Prismateams und bietet einen schnellen Überblick über alle wichtigen Informationen und Aktivitäten.

![Dashboard Übersicht](images/dashboard-overview.png)

## 📋 Inhaltsverzeichnis

- [Übersicht](#übersicht)
- [Widgets](#widgets)
- [Schnellzugriff](#schnellzugriff)
- [Dashboard anpassen](#dashboard-anpassen)
- [API](#api)

---

## Übersicht

Das Dashboard ist die erste Seite, die Sie nach dem Login sehen. Es bietet:

- **Widgets** für verschiedene Module (Termine, Nachrichten, E-Mails, Dateien, Canvas)
- **Schnellzugriff-Links** zu wichtigen Bereichen
- **Personalisierbare Ansicht** - Jeder Benutzer kann sein Dashboard individuell anpassen

---

## Widgets

### Termine-Widget

Zeigt die nächsten 3 anstehenden Termine an.

**Anzeige:**
- Titel des Termins
- Startzeit
- Ort (falls angegeben)
- Teilnahmestatus

**Aktionen:**
- Klick auf einen Termin öffnet die Detailansicht
- Direkter Link zum Kalender

![Termine Widget](images/dashboard-events-widget.png)

### Nachrichten-Widget

Zeigt die letzten 5 ungelesenen Chat-Nachrichten an.

**Anzeige:**
- Absender
- Chat-Name
- Nachrichten-Vorschau
- Zeitstempel

**Aktionen:**
- Klick auf eine Nachricht öffnet den entsprechenden Chat
- Direkter Link zur Chat-Übersicht

![Nachrichten Widget](images/dashboard-messages-widget.png)

### E-Mails-Widget

Zeigt die letzten 5 ungelesenen E-Mails aus dem Posteingang an.

**Anzeige:**
- Absender
- Betreff
- Vorschau
- Zeitstempel

**Voraussetzungen:**
- E-Mail-Modul muss aktiviert sein
- Benutzer muss E-Mail-Leseberechtigung haben

**Aktionen:**
- Klick auf eine E-Mail öffnet die E-Mail-Ansicht
- Direkter Link zum E-Mail-Client

![E-Mails Widget](images/dashboard-emails-widget.png)

### Dateien-Widget

Zeigt die letzten 3 hochgeladenen Dateien an.

**Anzeige:**
- Dateiname
- Dateigröße
- Upload-Zeitpunkt

**Aktionen:**
- Klick auf eine Datei öffnet die Datei-Ansicht
- Direkter Link zur Dateiverwaltung

![Dateien Widget](images/dashboard-files-widget.png)

### Canvas-Widget

Zeigt die letzten 3 Canvas an.

**Anzeige:**
- Canvas-Name
- Beschreibung
- Letzte Änderung

**Aktionen:**
- Klick auf einen Canvas öffnet den Canvas-Editor
- Direkter Link zur Canvas-Übersicht

![Canvas Widget](images/dashboard-canvas-widget.png)

---

## Schnellzugriff

Der Schnellzugriff-Bereich bietet direkte Links zu wichtigen Modulen:

- **Dateien** - Dateiverwaltung
- **Zugangsdaten** - Passwortverwaltung
- **Bedienungsanleitungen** - PDF-Dokumentationen
- **Canvas** - Kreativbereich
- **Chat** - Chat-Übersicht
- **Kalender** - Termine
- **E-Mail** - E-Mail-Client
- **Inventar** - Inventar-Verwaltung
- **Wiki** - Internes Wiki

**Hinweis:** Nur aktivierte Module erscheinen im Schnellzugriff.

---

## Dashboard anpassen

Jeder Benutzer kann sein Dashboard individuell anpassen:

1. Klicken Sie auf "Dashboard bearbeiten" (oben rechts)
2. Aktivieren/Deaktivieren Sie Widgets nach Bedarf
3. Aktivieren/Deaktivieren Sie Schnellzugriff-Links
4. Speichern Sie die Änderungen

![Dashboard bearbeiten](images/dashboard-edit.png)

**Verfügbare Widgets:**
- ✅ Termine
- ✅ Nachrichten
- ✅ E-Mails
- ✅ Dateien
- ✅ Canvas

**Verfügbare Schnellzugriff-Links:**
- ✅ Dateien
- ✅ Zugangsdaten
- ✅ Bedienungsanleitungen
- ✅ Canvas
- ✅ Chat
- ✅ Kalender
- ✅ E-Mail
- ✅ Inventar
- ✅ Wiki

---

## API

### Dashboard-Statistiken abrufen

```http
GET /api/dashboard/stats
```

**Response:**
```json
{
  "upcoming_events": 3,
  "unread_messages": 5,
  "unread_emails": 2,
  "total_files": 15
}
```

### Dashboard-Konfiguration abrufen

```http
GET /api/dashboard/config
```

**Response:**
```json
{
  "enabled_widgets": ["termine", "nachrichten", "emails"],
  "quick_access_links": ["files", "chat", "calendar"]
}
```

### Dashboard-Konfiguration aktualisieren

```http
POST /api/dashboard/config
Content-Type: application/json

{
  "enabled_widgets": ["termine", "nachrichten"],
  "quick_access_links": ["files", "chat"]
}
```

---

## Tipps und Tricks

### Widgets optimieren

- **Weniger ist mehr**: Aktivieren Sie nur die Widgets, die Sie wirklich benötigen
- **Relevanz**: Widgets zeigen nur Daten an, wenn das entsprechende Modul aktiviert ist
- **Performance**: Weniger Widgets = schnellere Ladezeit

### Schnellzugriff nutzen

- Platzieren Sie häufig genutzte Module im Schnellzugriff
- Organisieren Sie Links nach Priorität
- Schnellzugriff ist besonders nützlich auf mobilen Geräten

### Dashboard als Startseite

Das Dashboard ist standardmäßig die Startseite nach dem Login. Sie können es als Lesezeichen speichern für schnellen Zugriff.

---

## Häufige Fragen

**F: Warum sehe ich keine E-Mails im Widget?**
A: Stellen Sie sicher, dass:
- Das E-Mail-Modul aktiviert ist
- Sie E-Mail-Leseberechtigung haben
- E-Mails im Posteingang vorhanden sind

**F: Kann ich die Reihenfolge der Widgets ändern?**
A: Aktuell ist die Reihenfolge fest vorgegeben. Dies könnte in zukünftigen Versionen möglich sein.

**F: Werden Widgets automatisch aktualisiert?**
A: Widgets werden bei jedem Seitenaufruf aktualisiert. Für Echtzeit-Updates nutzen Sie die entsprechenden Module direkt.

---

**Weitere Informationen:**
- [Chat-System](Chat)
- [Kalender](Kalender)
- [E-Mail-Client](Email)
- [Dateiverwaltung](Dateiverwaltung)

