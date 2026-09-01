<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">Buchungen</h1>

<p align="center">
  <img src="https://img.shields.io/badge/modul-Buchungen-7c3aed?style=flat-square" alt="Buchungen">
  <img src="https://img.shields.io/badge/key-module__booking-00bcd4?style=flat-square" alt="module_booking">
</p>

<p align="center"><a href="Home">Home</a> · <a href="Kalender">Kalender</a></p>

---

Öffentliche Buchungsformulare mit Genehmigungsworkflow für externe Antragsteller.

---

## Für Antragsteller (öffentlich)

1. **Öffentlichen Link** öffnen (vom Team bereitgestellt)
2. **Formular** auswählen (falls mehrere)
3. Felder ausfüllen:
   - Name, Event-Name, E-Mail
   - Datum und Uhrzeit
   - Zusatzfelder (je nach Formular-Konfiguration)
4. **Absenden**
5. **Statusseite** mit Token anzeigen
6. Optional: **Dateien hochladen** (Briefkasten-Funktion)

Antragsteller können den Status ihrer Anfrage über den Token-Link verfolgen.

---

## Für das Team (intern)

### Anfragen bearbeiten

1. **Buchungen → Übersicht**
2. Filtern: Ausstehend · Angenommen · Abgelehnt · …
3. Anfrage öffnen → Details prüfen
4. Aktionen:
   - **Annehmen** → erstellt automatisch Kalendereintrag
   - **Ablehnen** (mit Begründung)
5. **Nachrichten-Thread** mit Antragsteller führen
6. **PDF** der Anfrage herunterladen

### Rollenbasierte Freigabe

Manche Formulare erfordern Zustimmung mehrerer Rollen, bevor eine Anfrage angenommen wird.

---

## Formulare verwalten (Admin)

1. **Einstellungen → Buchungsformulare**
2. **Neues Formular** oder bestehendes bearbeiten:
   - Felder hinzufügen/entfernen (Text, Datum, Upload, …)
   - Rollen für Freigabe festlegen
   - PDF-Text und Layout anpassen
   - Briefkasten (Datei-Upload) aktivieren
   - Secondary Logo für öffentliche Seite
3. **Öffentlichen Link** kopieren und teilen

---

## Benachrichtigungen

- Team wird bei neuen Anfragen benachrichtigt
- Antragsteller erhält E-Mail bei Statusänderung
- Nachrichten im Thread lösen ebenfalls Benachrichtigungen aus

---

## Rechte

- Modul: `module_booking`
- Intern: je nach Rolle (Bearbeiten, Freigeben)
- Extern: nur über öffentlichen Link (kein Login)

---

<p align="center"><sub>Prismateams 3.3.0</sub></p>
