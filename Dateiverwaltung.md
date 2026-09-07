<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">Dateiverwaltung</h1>

<p align="center">
  <img src="https://img.shields.io/badge/modul-Dateien-7c3aed?style=flat-square" alt="Dateien">
  <img src="https://img.shields.io/badge/key-module__files-00bcd4?style=flat-square" alt="module_files">
</p>

<p align="center"><a href="Home">Home</a> · <a href="Installation-OnlyOffice">OnlyOffice</a></p>

---

Cloud-Speicher mit Ordnern, Freigaben, privater Ablage und optionalem Office-Editor.

## Bereiche (Sidebar)

| Bereich | Beschreibung |
|---------|--------------|
| **Meine Ablage** | Persönlicher privater Ordner |
| **Public** | Teamweit sichtbare öffentliche Ablage |
| **Team** | Ordner pro Team (nur für Teammitglieder) |
| **Freigaben** | Von dir geteilte Links |
| **Papierkorb** | Gelöschte Dateien (wiederherstellen oder endgültig löschen) |

---

## Dateien und Ordner verwalten

### Durchsuchen

1. Modul **Dateien** öffnen
2. Bereich in der Sidebar wählen
3. Ordner anklicken zum Navigieren
4. **Listen- oder Rasteransicht** umschalten
5. Suche im aktuellen Ordner nutzen

### Hochladen oder erstellen

1. **NEU** klicken → Option wählen:
   - Dateien hochladen
   - Ordner hochladen (Struktur bleibt erhalten)
   - Ordner erstellen
   - Office-Datei (Word/Excel/PowerPoint) erstellen
   - Markdown/Text-Datei erstellen
2. Bei **Namenskonflikt:** Dialog „Neue Version erstellen“
3. **Speicherquota** wird vor Upload geprüft

### Ordner bearbeiten

- **Umbenennen**, **Farbe** setzen, **verschieben** (Drag & Drop)
- **Favoriten:** bis zu 10 Ordner als Favorit markieren (Schnellzugriff in Sidebar)

### Dateien bearbeiten

- **Umbenennen**, **verschieben**, **löschen** (→ Papierkorb)
- **Versionen:** bei erneutem Upload mit gleichem Namen entsteht eine neue Version (max. 3)
- **Kommentare** mit Mentions an Dateien

---

## Freigaben (öffentliche Links)

So teilst du Dateien oder Ordner mit externen Personen:

1. Kontextmenü → **Freigeben**
2. Modus wählen:
   - **Betrachten** – nur lesen
   - **Bearbeiten** – ONLYOFFICE oder Texteditor
   - **Briefkasten** – nur Upload von außen
3. Optional: **Passwort** und **Ablaufdatum**
4. Link kopieren und teilen
5. Externe geben beim ersten Zugriff ihren Namen ein (wird protokolliert)

Freigaben verwalten: Labels setzen, Passwort ändern, Link deaktivieren, Zugriffslog einsehen.

---

## Briefkasten (Dropbox-Mode)

Öffentlicher Upload-Link für einen Ordner – ohne Portal-Login:

1. Ordner → **Zum Briefkasten machen**
2. Link teilen (optional Passwort/Ablauf)
3. Externe laden über die Upload-Seite Dateien hoch
4. Link jederzeit neu generieren oder deaktivieren

---

## Interne Freigabe (ACL)

Für Portal-Nutzer innerhalb des Systems:

1. Ordner/Datei → **Intern freigeben**
2. Empfänger: **alle**, **Person** oder **Team**
3. Recht: **Betrachten** oder **Bearbeiten**

---

## Office & Text bearbeiten

### ONLYOFFICE (Word, Excel, PowerPoint)

1. Office-Datei öffnen → **Bearbeiten**
2. Editor lädt im Browser (OnlyOffice muss konfiguriert sein)
3. Kollaboratives Bearbeiten möglich

### Markdown / Text (Soft-Lock)

1. `.md` oder Textdatei → **Bearbeiten**
2. Vollbild-Editor öffnet sich
3. **Exklusiver Lock:** andere Nutzer sehen „wird gerade von … bearbeitet“
4. Speichern erzeugt neue Version

---

## Private Ablage & Papierkorb

- **Meine Ablage:** persönlicher Root-Ordner (Admin kann Feature global ein/aus)
- **Löschen** → Datei/Ordner landet im Papierkorb
- **Wiederherstellen** oder **Endgültig löschen**
- Team-Ablage: nur für zugewiesene Teams sichtbar

---

## Admin-Einstellungen

**Einstellungen → Admin → Dateien:**

- Private Ordner ein/aus
- Sharing, Dropbox-Mode
- **WebDAV / Explorer-Zugriff** ein/aus
- Max. Dateigröße, Speicherquota pro Nutzer
- OnlyOffice-Integration

---

## WebDAV (Windows Explorer)

Ablage unter **`/webdav`** als Netzlaufwerk. Details: `docs/WEBDAV.md`.

| Voraussetzung | Hinweis |
|---------------|---------|
| HTTPS | Von Windows für Basic Auth oft nötig |
| Admin-Schalter | Datei-Einstellungen → WebDAV aktiv |
| Nginx | Location `/webdav` (Installer bzw. Doku) |
| Login | Portal-E-Mail + Passwort (**kein** 2FA-Schritt) |
| Gäste | ausgeschlossen |

Struktur im Explorer: `Private` · `Public` · `Teams/<Name>`.

---

## Cloud-Import

Unter Einstellungen (wo freigeschaltet): Verbindungen zu **Google Drive** oder **Nextcloud** herstellen und Dateien ins Portal importieren. OAuth-Callbacks liegen unter den Cloud-Import-Routen.

---

## Rechte

- Modul: `module_files`
- Private Ordner: **keine Gäste**
- Gäste: nur freigegebene Ordner/Dateien

## API

`/api/files`, `/api/folders`, Freigaben, Dropbox – siehe [API](API).

---

<p align="center"><sub>Prismateams 3.4.0</sub></p>
