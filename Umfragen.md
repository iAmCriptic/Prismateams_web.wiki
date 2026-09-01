<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">Umfragen</h1>

<p align="center">
  <img src="https://img.shields.io/badge/modul-Umfragen-7c3aed?style=flat-square" alt="Umfragen">
  <img src="https://img.shields.io/badge/key-module__surveys-00bcd4?style=flat-square" alt="module_surveys">
</p>

<p align="center"><a href="Home">Home</a> · <a href="Sicherheit">Sicherheit</a></p>

---

Formular-Builder für interne und öffentliche Umfragen – neu in Version 3.3.

## Funktionen

| Feature | Beschreibung |
|---------|--------------|
| Builder | Seiten, Fragen, Logikregeln, Vorschau |
| Fragentypen | Text, Auswahl, Mehrfachauswahl, Skala, Datum u. a. |
| Logik | Bedingte Anzeige von Seiten/Fragen |
| Öffentlicher Link | Ausfüllen ohne Login über Token-URL |
| E-Mail-Verifizierung | Optional vor dem Absenden |
| Bot-Schutz | reCAPTCHA / Turnstile bei öffentlichen Formularen |
| Auswertung | Diagramme, Zusammenfassung, CSV-Export |
| Sichtbarkeit | Privat, Team oder öffentlich |

## Routen (Auswahl)

| Pfad | Beschreibung |
|------|--------------|
| `/surveys/` | Übersicht |
| `/surveys/create` | Neue Umfrage |
| `/surveys/<id>/edit` | Builder |
| `/surveys/<id>/results` | Ergebnisse |
| `/surveys/fill/<token>` | Öffentliches Ausfüllen |

## Rechte

- Modul: `module_surveys`  
- Ersteller und berechtigte Teammitglieder können bearbeiten und Ergebnisse einsehen  
- Öffentliche Links sind unabhängig vom Portal-Login  

---

<p align="center"><sub>Prismateams 3.3.0</sub></p>
