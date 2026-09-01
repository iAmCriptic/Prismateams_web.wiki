<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">Bewertung</h1>

<p align="center">
  <img src="https://img.shields.io/badge/modul-Bewertung-7c3aed?style=flat-square" alt="Bewertung">
  <img src="https://img.shields.io/badge/key-module__assessment-00bcd4?style=flat-square" alt="module_assessment">
  <img src="https://img.shields.io/badge/neu-3.x-22c55e?style=flat-square" alt="Neu">
</p>

<p align="center"><a href="Home">Home</a> · <a href="Einstellungen">Einstellungen</a></p>

---

Bewertungssystem für Stände, Räume und Wettbewerbe (Jury-Workflow).

## Funktionen

- Mehrere **Bewertungslisten** parallel  
- Kriterien, Stände, Stand-Typen, Räume  
- Bewertungen (auch Besuchermodus je nach Setup)  
- **Ranking** mit Sortiermodi, PDF-Export  
- Raum-**Inspektionen** und **Verwarnungen**  
- Excel-Import  
- Eigene **Assessment-Accounts** (Benutzername-Login) mit Rollen – ohne volles Portal-Konto  

## Routen (Auswahl)

| Pfad | Beschreibung |
|------|--------------|
| `/assessment/home` | Dashboard |
| `/assessment/evaluate` | Bewerten |
| `/assessment/manage_*` | Verwaltung |
| `/assessment/warnings/` | Verwarnungen |
| `/assessment/api/*` | API |

## Rechte

- Portal-Nutzer mit `module_assessment`: typischerweise Admin-Rechte im Modul  
- Assessment-User: rollenbasiert (Bewerter, …)  
- Darstellung (Dark/OLED) folgt den Portal-Einstellungen des Portal-Users  

Mehr Details: Abschnitt Assessment in `docs/INSTALLATION.md`.

---

<p align="center"><sub>Prismateams 3.3.0</sub></p>
