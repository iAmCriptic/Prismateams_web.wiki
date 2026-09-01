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

Cloud-Speicher mit Ordnern, Freigaben und optionalem Office-Editor.

## Funktionen

| Feature | Beschreibung |
|---------|--------------|
| Ordner & Dateien | Hierarchie, Verschieben, Umbenennen |
| Versionierung | Letzte Versionen (konfiguriert, typ. max. 3) |
| Private Bereiche | Persönliche Ablage (Admin-Schalter) |
| Quotas | Speicherlimit pro Nutzer |
| Favoriten | Ordner favorisieren |
| Freigaben | Teilen mit Nutzern / öffentliche Links |
| Dropbox-Mode | Upload in Freigabeordner ohne Login |
| Soft-Locks | Gleichzeitiges Bearbeiten von Text/Markdown |
| OnlyOffice | Optional Word/Excel/PowerPoint im Browser |
| Kommentare | Threading & Mentions an Dateien |

## Admin

**Einstellungen → Admin → Dateien** u. a.:

- Private Ordner, Sharing, Dropbox  
- Max. Dateigröße, Speicherquota  

## Rechte

- Modul: `module_files`  
- Private Ordner: keine Gäste  

## API

`/api/files`, `/api/folders`, Freigaben, Dropbox – siehe [API](API).

---

<p align="center"><sub>Prismateams 3.3.0</sub></p>
