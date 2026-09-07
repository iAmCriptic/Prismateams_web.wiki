<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">Veranstaltungen</h1>

<p align="center">
  <img src="https://img.shields.io/badge/modul-Veranstaltungen-7c3aed?style=flat-square" alt="Veranstaltungen">
  <img src="https://img.shields.io/badge/key-module__calendar-00bcd4?style=flat-square" alt="module_calendar">
</p>

<p align="center"><a href="Home">Home</a> · <a href="Inventar">Inventar</a> · <a href="Kalender">Kalender</a></p>

---

Eigenes Modul für Events mit Terminen, Personen, Materialbedarf und Inventar-Verknüpfung.

> Veranstaltungen nutzen denselben Modul-Key wie der Kalender (`module_calendar`), sind aber ein separates Modul in der Navigation.

---

## Übersichten

| Ansicht | Beschreibung |
|---------|--------------|
| **Standardübersicht** | Alle aktiven Veranstaltungen |
| **Veranstaltungsübersicht** | Gruppiert nach Event |
| **Personenübersicht** | Wer ist wo eingeteilt |
| **Meine Veranstaltungen** | Nur eigene Zuweisungen |
| **Archiv** | Abgeschlossene Events |

PDF-Export pro Ansicht verfügbar.

---

## Veranstaltung anlegen

1. Modul **Veranstaltungen** → **Neu**
2. **Grundlagen:**
   - Name der Veranstaltung
   - Standard-Ort
   - Beschreibung
   - Optional: Datei-Ordner aus dem Dateimodul verknüpfen
3. **Personen:**
   - Portal-Nutzer per Suche hinzufügen
   - Freie Namen (ohne Portal-Konto) eintragen
4. **Ansprechpartner:**
   - Aus Kontakten wählen oder manuell eingeben
5. **Termine (Appointments):**
   - Zeiträume anlegen
   - Personen zu Terminen zuweisen
   - **Bedarfe/Produkte** aus dem Inventar hinzufügen
   - Timeline-Einträge pro Termin
6. **Speichern** → Kalendereinträge werden automatisch synchronisiert

---

## Termine verwalten

Pro Veranstaltung können mehrere **Termine** existieren:

1. Termin öffnen → Zeitraum, Ort, Beschreibung bearbeiten
2. **Personen zuweisen** (Portal-Nutzer oder freie Namen)
3. **Materialbedarf** pflegen (Inventar-Produkte + Mengen)
4. **Timeline** für Ablaufplanung nutzen
5. **Konfliktprüfung** warnt bei Überschneidungen

---

## Material ausleihen (Inventar-Verknüpfung)

1. Beim Termin den **Materialbedarf** pflegen
2. **Ausleihe vorbereiten** klicken
3. Verfügbare Artikel landen im Inventar-Warenkorb
4. Checkout-Felder werden vorausgefüllt (Event + Termin)
5. Im Inventar-Modul: Von/Bis setzen, ggf. weitere Artikel scannen, bestätigen
6. Checkout ist mit Event und Termin verknüpft

---

## Appointment-Scanner

Für schnelle Erfassung vor Ort:

1. Scanner-Seite im Veranstaltungsmodul öffnen
2. Termine oder Zuweisungen per QR/Code erfassen
3. Beschleunigt Check-in und Dokumentation

---

## Archivierung

Abgeschlossene Veranstaltungen werden nach konfigurierter Frist automatisch archiviert und erscheinen in der Archiv-Ansicht.

---

## PDF

- Übersicht pro Ansicht als PDF
- Event-Details exportierbar

---

## Rechte

- Modul: `module_calendar` (gemeinsam mit Kalender)
- Bearbeiten: je nach Sichtbarkeit und Rolle

---

<p align="center"><sub>Prismateams 3.4.0</sub></p>
