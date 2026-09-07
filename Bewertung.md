<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">Bewertung</h1>

<p align="center">
  <img src="https://img.shields.io/badge/modul-Bewertung-7c3aed?style=flat-square" alt="Bewertung">
  <img src="https://img.shields.io/badge/key-module__assessment-00bcd4?style=flat-square" alt="module_assessment">
</p>

<p align="center"><a href="Home">Home</a> · <a href="Einstellungen">Einstellungen</a></p>

---

Bewertungssystem für Stände, Räume und Wettbewerbe mit eigenem Jury-Workflow.

---

## Konzepte

| Begriff | Beschreibung |
|---------|--------------|
| **Bewertungsliste** | Sammlung von Ständen/Zielen, die bewertet werden |
| **Stand** | Einzelnes Bewertungsziel (z. B. Messestand) |
| **Stand-Typ** | Kategorie von Ständen |
| **Kriterium** | Bewertungsaspekt (z. B. „Präsentation“, „Sauberkeit“) |
| **Raum** | Physischer Raum für Inspektionen |
| **Jury-Account** | Separater Login ohne volles Portal-Konto |

---

## Als Jury: Bewertung abgeben

1. Modul **Bewertung** öffnen (oder Jury-Login)
2. **Bewerten** wählen
3. **Bewertungsliste** auswählen
4. **Stand/Ziel** wählen
5. Pro **Kriterium** Punkte vergeben
6. **Speichern** (bei erneuter Bewertung wird aktualisiert)

---

## Rangliste einsehen

1. **Rangliste** öffnen
2. Sortierung: Gesamtpunkte oder Durchschnitt
3. **Export** oder **Drucken** als PDF

---

## Rauminspektionen

1. **Inspektionen** öffnen
2. Raum auswählen
3. Checkliste durchgehen
4. Befunde dokumentieren

---

## Verwarnungen

1. **Verwarnungen** öffnen
2. Stand oder Teilnehmer verwarnen
3. Grund und Kategorie angeben
4. Verwarnungen in der Übersicht einsehen

---

## Administration

### Stammdaten pflegen

| Bereich | Was |
|---------|-----|
| **Listen** | Bewertungslisten anlegen |
| **Stände** | Einzelne Bewertungsziele |
| **Stand-Typen** | Kategorien |
| **Kriterien** | Bewertungsaspekte mit Gewichtung |
| **Räume** | Für Inspektionen |

### Jury-Benutzer

1. **Benutzer** im Assessment-Bereich verwalten
2. Jury-Account mit **Rolle** anlegen (Bewerter, Admin, …)
3. **Listen-Zugriff** pro Benutzer festlegen
4. Alternativ: **Excel-Import** für Massenanlage

### Reset

Gezielt leeren:
- Alle Bewertungen
- Verwarnungen
- Inspektionen
- Stammdaten

---

## Assessment-Accounts

- Eigener Login (Benutzername + Passwort)
- Kein volles Portal-Konto nötig
- Isolierte Jury-Ansicht
- Darstellung (Dark/OLED) folgt Portal-Einstellungen des verknüpften Users

---

## Rechte

- Portal-Nutzer mit `module_assessment`: typischerweise Admin im Modul
- Assessment-User: rollenbasiert (Bewerter, …)

---

<p align="center"><sub>Prismateams 3.4.0</sub></p>
