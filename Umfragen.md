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

Formular-Builder für interne und öffentliche Umfragen mit Auswertung.

---

## Umfrage erstellen

1. **Umfragen → Neue Umfrage**
2. **Titel** eingeben
3. Im **Builder** bearbeiten (siehe unten)
4. **Einstellungen** konfigurieren
5. **Vorschau** testen
6. **Freigeben** → öffentlichen Link erhalten

---

## Builder (Formular erstellen)

### Seiten

1. **Seite hinzufügen** (mehrseitige Umfragen)
2. Seiten per Drag & Drop sortieren
3. Pro Seite: Fragen hinzufügen

### Fragentypen

| Typ | Beschreibung |
|-----|--------------|
| **Kurztext** | Einzeilige Antwort |
| **Langtext** | Mehrzeilige Antwort |
| **Einfachauswahl** | Radio-Buttons |
| **Mehrfachauswahl** | Checkboxen |
| **Skala** | Bewertungsskala (z. B. 1–5) |
| **Datum** | Datumsauswahl |

### Logikregeln

Bedingte Anzeige von Seiten oder Fragen:

1. **Logikregel hinzufügen**
2. Bedingung: „Wenn Frage X Antwort Y ist …“
3. Aktion: „… dann Seite/Frage Z anzeigen/verstecken“

### Header-Bild

Optional ein Bild oben auf der Umfrage-Seite hochladen.

---

## Einstellungen

| Option | Beschreibung |
|--------|--------------|
| **Öffentlich ausfüllbar** | Link ohne Login |
| **E-Mail-Verifizierung** | Bestätigungscode per E-Mail vor dem Absenden |
| **Eine Antwort pro E-Mail** | Doppelte Teilnahme verhindern |
| **Layout** | Scroll (eine Seite) oder mehrseitig |
| **Fortschrittsbalken** | Anzeige des Fortschritts |
| **Bot-Schutz** | reCAPTCHA / Turnstile |

---

## Öffentlich ausfüllen (für Teilnehmer)

1. Öffentlichen Link öffnen
2. Ggf. **E-Mail eingeben** und **Bestätigungscode** eingeben
3. Fragen beantworten (Logikregeln steuern sichtbare Fragen)
4. **Absenden** → Bestätigungsseite

---

## Ergebnisse auswerten

1. Umfrage → **Ergebnisse**
2. **Diagramme** pro Frage (Balken, Kreis, …)
3. **Zusammenfassung** mit Antwortanzahl
4. **Einzelantworten** einsehen
5. **CSV-Export** für Excel/Auswertung

---

## Sichtbarkeit

Umfragen können **privat**, **Team** oder **öffentlich** sein (für Portal-Nutzer in der Übersicht).

Der **öffentliche Ausfüll-Link** ist unabhängig davon – er funktioniert auch ohne Portal-Login.

---

## Rechte

- Modul: `module_surveys`
- Ersteller und berechtigte Teammitglieder: bearbeiten + Ergebnisse
- Teilnehmer: nur über öffentlichen Link

---

<p align="center"><sub>Prismateams 3.4.0</sub></p>
