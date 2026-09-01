<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">Dashboard</h1>

<p align="center">
  <img src="https://img.shields.io/badge/modul-Dashboard-7c3aed?style=flat-square" alt="Dashboard">
  <img src="https://img.shields.io/badge/version-3.3.0-00bcd4?style=flat-square" alt="3.3.0">
</p>

<p align="center"><a href="Home">Home</a> · <a href="Einstellungen">Einstellungen</a></p>

---

Zentrale Startseite nach dem Login mit Widgets, Schnellzugriff und Einführungstour.

---

## Dashboard-Aufbau

Nach dem Login landest du auf dem Dashboard mit:

- **Widgets** – konfigurierbare Informationskacheln
- **Schnellzugriff** – angepinnte Module und Unterseiten
- **Modul-Launcher** – 9-Punkte-Menü oben für alle Module

---

## Widgets

### Verfügbare Widget-Typen

| Widget | Zeigt |
|--------|-------|
| **Termine** | Nächste Kalender-Termine (Kalender wählbar) |
| **Nachrichten** | Ungelesene Chats |
| **E-Mails** | Letzte E-Mails (Postfach wählbar) |
| **Dateien** | Zuletzt bearbeitete Dateien |
| **Zugangsdaten** | Einträge oder nur Favoriten |
| **Excalidraw** | Letzte Zeichnungen |
| **Wiki** | Neueste Wiki-Seiten |
| **Meine Wikis** | Wiki-Favoriten (bis 5) |
| **Meine Ausleihen** | Aktive Inventar-Ausleihen mit Rückgabe-Button |
| **Buchungen** | Ausstehende Buchungsanfragen |
| **Kontakte** | Ausgewählte Kontakte (max. 5) |
| **Kanban** | Aktivität auf ausgewählten Boards |

### Widgets anordnen

1. **Anordnen** klicken (Gäste können nicht bearbeiten)
2. Widgets per **Drag & Drop** verschieben
3. Größe anpassen (Raster-Layout)
4. **Speichern**

### Widget hinzufügen

1. **Widget hinzufügen** klicken
2. Typ wählen
3. Ggf. konfigurieren (Kalender, Postfach, Boards, Kontakte, …)
4. **Speichern**

### Widget entfernen

Im Bearbeitungsmodus: Widget schließen/entfernen → Speichern.

---

## Schnellzugriff

1. Module oder Unterseiten anpinnen (z. B. Dateien, Chat, Bewertung-Rangliste)
2. Erscheinen als Schnellzugriff-Kacheln auf dem Dashboard
3. Reihenfolge per Drag & Drop anpassen

---

## Einführungstour (Onboarding)

Nach dem ersten Login oder über **„Kurztour“**:

1. **Einstellungen** – Profil, Darstellung, Sicherheit
2. **Module** – 9-Punkte-Menü erklärt
3. **Dashboard** – Widgets anordnen und hinzufügen

Die Tour kann jederzeit erneut gestartet werden.

---

## „Neues“ (What's New)

- Button **„Neues“** zeigt Highlights der aktuellen Version
- Einmalig pro Release (Badge „!“ bis gelesen)
- Pro Modul: was sich geändert hat

---

## Gast-Dashboard

Gäste sehen:
- **Keine Widgets**
- Nur Modul-Launcher zu freigegebenen Bereichen
- Kein Bearbeitungsmodus

---

## Admin-Banner

Admins sehen ggf. ein Update-Banner bei neuen Versionen oder ausstehenden Migrationen.

---

## API

`GET /api/dashboard/stats` und weitere Routen unter `/api/dashboard/` – siehe [API](API).

---

<p align="center"><sub>Prismateams 3.3.0</sub></p>
