<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">Dateikonverter</h1>

<p align="center">
  <img src="https://img.shields.io/badge/modul-Dateikonverter-7c3aed?style=flat-square" alt="Dateikonverter">
  <img src="https://img.shields.io/badge/key-module__file__converter-00bcd4?style=flat-square" alt="module_file_converter">
</p>

<p align="center"><a href="Home">Home</a> · <a href="Installation">Installation</a></p>

---

Asynchrone Dateikonvertierung: Upload → Format wählen → Download.

## Unterstützte Kategorien

| Kategorie | Formate / Aktionen |
|-----------|-------------------|
| Audio | MP3, WAV, OGG, FLAC, AAC, M4A, Opus u. a. |
| Bild | JPEG, PNG, WebP, BMP, TIFF, GIF |
| PDF | Konvertierung und Seitengrößen (A1–A4) |
| Dokumente | DOCX, ODT, XLSX, CSV, PPTX u. a. (LibreOffice) |

## Funktionen

- Drag & Drop Upload  
- Job-Queue mit Statusanzeige  
- Parallele Aufträge begrenzt (`FILE_CONVERTER_MAX_CONCURRENT`)  
- Automatische Bereinigung nach Retention (`FILE_CONVERTER_RETENTION_HOURS`)  

## Env (Auszug)

```env
FILE_CONVERTER_RETENTION_HOURS=24
FILE_CONVERTER_MAX_CONCURRENT=2
LIBREOFFICE_PATH=
```

Office-Konvertierung benötigt **LibreOffice** auf dem Server.

## Routen

| Pfad | Beschreibung |
|------|--------------|
| `/file-converter/` | Konvertieren |
| `/file-converter/jobs` | Auftragsliste |

## Rechte

- Modul: `module_file_converter`  
- Jeder Nutzer sieht nur eigene Aufträge  

---

<p align="center"><sub>Prismateams 3.3.0</sub></p>
