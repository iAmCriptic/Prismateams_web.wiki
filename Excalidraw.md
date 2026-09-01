<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">Excalidraw</h1>

<p align="center">
  <img src="https://img.shields.io/badge/modul-Excalidraw-7c3aed?style=flat-square" alt="Excalidraw">
  <img src="https://img.shields.io/badge/key-module__excalidraw-00bcd4?style=flat-square" alt="module_excalidraw">
</p>

<p align="center"><a href="Home">Home</a> · <a href="Canvas">Canvas (Vorgänger)</a></p>

---

Zeichenmodul mit integriertem Excalidraw-Editor – Nachfolger des früheren Canvas-Moduls.

---

## Zeichnung erstellen

1. **Excalidraw → Neue Zeichnung**
2. Oder: bestehende `.excalidraw`-Datei **hochladen**
3. Editor öffnet sich mit Werkzeugen:
   - Freihand, Rechteck, Kreis, Pfeil, Linie
   - Text, Sticky Notes
   - Auswahl, Radierer
4. **Automatisches Speichern** – Änderungen werden laufend gespeichert

---

## Zeichnungen verwalten

In der Übersicht:

| Aktion | Beschreibung |
|--------|--------------|
| **Öffnen** | Im Editor bearbeiten |
| **Umbenennen** | Titel ändern |
| **Download** | Als `.excalidraw` herunterladen |
| **Löschen** | Zeichnung entfernen |
| **Freigeben** | Öffentlichen Link erstellen |

Filter nach Sichtbarkeit: **Privat** · **Team** · **Öffentlich**

---

## Live-Kollaboration

Wenn ein Excalidraw-Collab-Server konfiguriert ist:

1. Zeichnung öffnen
2. Andere Nutzer mit Zugriff sehen Änderungen in Echtzeit
3. Gemeinsames Zeichnen wie in einem Whiteboard

Ohne Collab-Server: Einzelbearbeitung (kein Live-Sync).

---

## Versionen

- Automatisches Speichern bei jeder Änderung
- **Versionsverlauf** (max. 3 Versionen)
- Ältere Versionen ansehen und ggf. wiederherstellen

---

## Freigabelinks

1. Zeichnung → **Freigeben**
2. Link erstellen mit optional **Passwort**
3. Externe können die Zeichnung ansehen (ohne Login)
4. Links verwalten: Passwort ändern, deaktivieren

---

## Sichtbarkeit

Beim Erstellen/Bearbeiten:

| Modus | Wer sieht die Zeichnung |
|-------|------------------------|
| **Privat** | Nur du |
| **Team** | Mitglieder des gewählten Teams |
| **Öffentlich** | Alle Portal-Nutzer mit Modulzugriff |

---

## Admin / Betrieb

Optional in `.env`: `EXCALIDRAW_*` für eigenen Collab-Server.

---

## Rechte

- Modul: `module_excalidraw`
- Bearbeiten: Ersteller und berechtigte Teammitglieder

---

<p align="center"><sub>Prismateams 3.3.0</sub></p>
