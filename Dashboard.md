<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">Dashboard</h1>

<p align="center">
  <img src="https://img.shields.io/badge/modul-Dashboard-7c3aed?style=flat-square" alt="Dashboard">
  <img src="https://img.shields.io/badge/version-3.3.0-00bcd4?style=flat-square" alt="3.3.0">
</p>

<p align="center"><a href="Home">Home</a> · <a href="Einstellungen">Einstellungen</a></p>

---

Zentrale Startseite nach dem Login mit Widgets und Schnellzugriff.

## Funktionen

- Konfigurierbare **Widgets** (Termine, Chat, E-Mail, Dateien, Wiki, Kanban, Ausleihen, Buchungen, Kontakte, …)
- **Schnellzugriff** auf freigeschaltete Module (per Drag & Drop anordnen)
- Dashboard bearbeiten unter `/dashboard/edit`
- **What's New** – Highlights pro Release (einmalig, Button „Neues“)
- **Einführungstour** (Onboarding) – Kurztour über Einstellungen, Module und Widgets
- Update-Banner für Admins

## Onboarding

Nach dem ersten Login oder über den Button **„Kurztour“**:

1. Einstellungen (Profil, Darstellung, Sicherheit)  
2. Modul-Launcher (9-Punkte-Menü)  
3. Dashboard personalisieren (Widgets anordnen und hinzufügen)  

Die Tour kann jederzeit erneut gestartet werden.

## Rechte

- Alle eingeloggten Nutzer  
- **Gäste:** keine Widgets, nur modulbasierter Zugriff  
- Widget-Inhalt hängt am jeweiligen Modulzugriff ab  

## API

`GET /api/dashboard/stats` und weitere Dashboard-Routen unter `/api/dashboard/` – siehe [API](API).

---

<p align="center"><sub>Prismateams 3.3.0</sub></p>
