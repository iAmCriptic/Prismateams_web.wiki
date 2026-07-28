<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">Inventar</h1>

<p align="center">
  <img src="https://img.shields.io/badge/modul-Inventar-7c3aed?style=flat-square" alt="Inventar">
  <img src="https://img.shields.io/badge/key-module__inventory-00bcd4?style=flat-square" alt="module_inventory">
</p>

<p align="center"><a href="Home">Home</a> · <a href="Veranstaltungen">Veranstaltungen</a></p>

---

Lagerverwaltung mit Produkten, QR-Codes, Checkout und Inventur.

## Funktionen

- Produkte, Ordner, Kategorien, Sets  
- Erweiterte Produktfelder, Dokumente, Favoriten  
- **QR-Codes** drucken / scannen  
- **Checkout / Ausleihe** inkl. Borrow-Scanner  
- Verknüpfung mit **Veranstaltung + Termin**  
- Inventur-Tool, Statistiken  
- Öffentliche Produktseite möglich  

## Routen (Auswahl)

| Pfad | Beschreibung |
|------|--------------|
| `/inventory/` | Übersicht |
| `/inventory/checkout` | Ausleihe |
| `/inventory/borrow-scanner` | Scanner |
| `/inventory/print-qr` | QR-Druck |
| `/inventory/api/*` | JSON-API |
| `/inventory/public/product/<id>` | Öffentlich |

## Admin

**Einstellungen → Admin → Inventar** (Kategorien, Ownership-Text, …).

## Rechte

Modul: `module_inventory`.

---

<p align="center"><sub>Prismateams 3.0.1</sub></p>
