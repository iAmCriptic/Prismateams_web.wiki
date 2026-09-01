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

---

## Datei konvertieren

1. Modul **Dateikonverter** öffnen
2. **Datei hochladen** (Drag & Drop oder Klick)
3. Unterstützte Kategorien werden erkannt:

| Kategorie | Beispiel-Formate |
|-----------|-----------------|
| **Audio** | MP3, WAV, OGG, FLAC, AAC, M4A, Opus |
| **Bild** | JPEG, PNG, WebP, BMP, TIFF, GIF |
| **PDF** | Konvertierung, Seitengrößen (A1–A4) |
| **Dokument** | DOCX, ODT, XLSX, CSV, PPTX (LibreOffice) |

4. **Zielformat** oder **Größenanpassung** wählen
5. **Konvertieren** klicken
6. Job-Status verfolgen
7. Fertige Datei **herunterladen**

---

## Auftragsliste

1. Tab **Aufträge** öffnen
2. Alle eigenen Jobs mit Status:
   - Wartend · In Bearbeitung · Fertig · Fehler
3. Fertige Dateien herunterladen
4. **Liste leeren** (alte Jobs entfernen)

---

## Unterstützte Upload-Formate

Audio: mp3, wav, ogg, flac, aac, m4a, opus, wma  
Bild: jpg, jpeg, png, webp, bmp, tiff, gif  
PDF: pdf  
Dokumente: docx, doc, odt, rtf, xlsx, xls, ods, csv, pptx, ppt, odp

---

## Server-Anforderungen

| Konvertierung | Benötigt |
|---------------|----------|
| Audio | FFmpeg (`FFMPEG_PATH`) |
| Bild | Pillow (integriert) |
| PDF | integriert |
| Office | LibreOffice (`LIBREOFFICE_PATH`) |

---

## Env (Admin)

```env
FILE_CONVERTER_RETENTION_HOURS=24
FILE_CONVERTER_MAX_CONCURRENT=2
LIBREOFFICE_PATH=
```

Dateien werden nach Retention automatisch gelöscht.

---

## Rechte

- Modul: `module_file_converter`
- Jeder Nutzer sieht nur **eigene Aufträge**

---

<p align="center"><sub>Prismateams 3.3.0</sub></p>
