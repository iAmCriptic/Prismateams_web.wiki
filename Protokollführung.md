<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">Protokollführung</h1>

<p align="center">
  <img src="https://img.shields.io/badge/modul-Protokollführung-7c3aed?style=flat-square" alt="Protokollführung">
  <img src="https://img.shields.io/badge/key-module__protocols-00bcd4?style=flat-square" alt="module_protocols">
</p>

<p align="center"><a href="Home">Home</a> · <a href="Meetings">Meetings</a> · <a href="Wiki">Wiki</a></p>

---

Sitzungsprotokolle mit Meta-Daten, Tagesordnungspunkten, Rich-Text-Inhalt, Abschluss und PDF-Export. Eingeführt ab **3.3.7**.

---

## Protokoll erstellen

1. **Protokollführung → Neues Protokoll**
2. **Titel**, **Datum** und **Startzeit** setzen
3. Optional: Teilnehmer, Entschuldigte, Abwesende (Chip-/Textfelder)
4. **Sichtbarkeit** wählen (privat / Team / öffentlich)
5. Speichern → Status **Entwurf**

---

## Tagesordnung & Inhalt

1. Protokoll öffnen → **Tagesordnung** bearbeiten
2. Punkte hinzufügen, sortieren, umbenennen
3. Pro Punkt: Rich-Text-Inhalt (Quill-Editor), Autosave
4. Meta (Titel, Zeiten, Teilnehmer) jederzeit nachziehen

---

## Status

| Status | Bedeutung |
|--------|-----------|
| **Entwurf** (`draft`) | Bearbeitbar |
| **Abgeschlossen** (`finalized`) | Festgeschrieben; Inhalt gesperrt |

Abschluss über **Abschließen**. Danach typischerweise nur noch Ansehen und PDF.

---

## Übersicht & Suche

In der Liste:

- Suche nach Titel / Teilnehmern / Datum
- Filter: Entwurf · Abgeschlossen
- Sortierung: Datum, Titel, Aktualisiert, Erstellt
- Sidebar-Filter nach Sichtbarkeit (wie andere Module)

---

## PDF-Export

1. Protokoll öffnen → **PDF**
2. Export enthält Meta, Teilnehmer und Tagesordnungspunkte mit Inhalt

---

## Sichtbarkeit

| Modus | Wer sieht das Protokoll |
|-------|------------------------|
| **Privat** | Nur Ersteller |
| **Team** | Mitglieder des gewählten Teams |
| **Öffentlich** | Alle Portal-Nutzer mit Modulzugriff |

Bearbeiten: Ersteller und berechtigte Nutzer (`can_edit_item`).

---

## Rechte

- Modul: `module_protocols`
- Migration: `migrations/migrate_to_3_3_7.py`

---

<p align="center"><sub>Prismateams 3.4.0</sub></p>
