<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">Kanban</h1>

<p align="center">
  <img src="https://img.shields.io/badge/modul-Kanban-7c3aed?style=flat-square" alt="Kanban">
  <img src="https://img.shields.io/badge/key-module__kanban-00bcd4?style=flat-square" alt="module_kanban">
</p>

<p align="center"><a href="Home">Home</a> · <a href="Einstellungen">Einstellungen</a></p>

---

Trello-ähnliche Boards für Aufgaben, Projekte und Teamarbeit mit Live-Sync.

---

## Board erstellen

1. **Kanban → Neu**
2. Felder ausfüllen:
   - **Titel** des Boards
   - **Sichtbarkeit:** Privat · Team · Öffentlich
   - **Team** (bei Team-Sichtbarkeit)
   - Optional: **Vorlage** und **Hintergrund**
3. Erstellen als:
   - **Leeres Board** oder
   - **Aus Vorlage** (Admin-Vorlagen verfügbar)

---

## Board-Übersicht

- **Kürzlich angesehen** – Schnellzugriff
- Filter: Privat / Team / Öffentlich
- **Listen- oder Rasteransicht**
- Geschlossene Boards über Link einblendbar

---

## Listen und Karten

### Liste hinzufügen

1. Board öffnen → **Liste hinzufügen**
2. Listennamen eingeben

### Karte erstellen

1. In einer Liste → **Karte hinzufügen**
2. Kartentitel eingeben
3. Karte per **Drag & Drop** zwischen Listen verschieben

### Karte bearbeiten

Karte anklicken → Detailansicht:

| Bereich | Funktion |
|---------|----------|
| **Beschreibung** | Ausführlicher Text (Markdown) |
| **Mitglieder** | Karte zuweisen |
| **Labels** | Farbige Kategorien |
| **Fälligkeitsdatum** | Deadline setzen |
| **Checkliste** | Unteraufgaben mit Fortschritt |
| **Anhänge** | Dateien und Links |
| **Kommentare** | Diskussion an der Karte |
| **Abstimmung** | Stimmen auf der Karte |

Karte als **erledigt** markieren oder archivieren.

---

## Checklisten

1. In der Karte → **Checkliste** → Name vergeben
2. **Einträge hinzufügen**
3. Abhaken → Fortschrittsbalken in der Kartenübersicht
4. Checkliste umbenennen oder löschen

---

## Anhänge

- **Datei hochladen** (Bilder, Dokumente, …)
- **Link hinzufügen**
- Office-Anhänge optional in **ONLYOFFICE** bearbeiten

---

## Board-Einstellungen

1. **Einstellungen** (Zahnrad) im Board
2. Titel, Hintergrund, Mitglieder verwalten
3. **Benutzerdefinierte Felder** (Board- und Karten-Ebene) mit Kategorien
4. Board **schließen** (archivieren) oder wieder öffnen

### Board-Mitglieder

- Mitglieder einladen mit Rolle: Ansehen / Bearbeiten / Verwalten
- Aktivitätslog zeigt alle Änderungen

---

## Board teilen (Freigabelinks)

1. **Freigeben** klicken
2. Link erstellen mit:
   - Modus: **Nur ansehen** oder **Bearbeiten**
   - Optional: **Passwort**
3. Link kopieren und an Externe senden
4. Externe nutzen den Link **ohne Portal-Login** (nach Passwort-Gate)

Freigaben verwalten: Passwort ändern, Modus anpassen, Link löschen.

---

## Filter & Suche

- Karten nach Label, Mitglied, Fälligkeit filtern
- Volltextsuche im Board

---

## Live-Updates

Änderungen anderer Nutzer erscheinen in Echtzeit (SSE/Socket.IO). Kein manuelles Neuladen nötig.

---

## Rechte

- Modul: `module_kanban`
- Board-Mitglieder mit Rollen
- **Gäste: kein Zugriff**

---

<p align="center"><sub>Prismateams 3.4.0</sub></p>
