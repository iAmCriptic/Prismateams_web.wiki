<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">Inventar</h1>

<p align="center">
  <img src="https://img.shields.io/badge/modul-Inventar-7c3aed?style=flat-square" alt="Inventar">
  <img src="https://img.shields.io/badge/key-module__inventory-00bcd4?style=flat-square" alt="module_inventory">
</p>

<p align="center"><a href="Home">Home</a> · <a href="Veranstaltungen">Veranstaltungen</a> · <a href="Einstellungen">Einstellungen</a></p>

---

Lagerverwaltung für Geräte, Kabel/Mengenartikel, Ausleihen, Inventur und QR-Etiketten.

## Navigation im Modul

| Menüpunkt | Pfad | Zweck |
|-----------|------|-------|
| **Übersicht** | `/inventory/` | Dashboard mit Kennzahlen und „Meine Ausleihen“ |
| **Bestand & Geräte** | `/inventory/stock` | Alle Artikel, Ordner, Filter, Bulk-Aktionen |
| **Quick Scan** | `/inventory/borrow-scanner` | Schnelle Ausleihe/Rückgabe per Scanner |
| **Ausleihe / Rückgabe** | `/inventory/checkout` | Vollständiger Checkout mit Kopfdaten |
| **Ausleih-Historie** | `/inventory/borrows` | Alle Ausleihen filtern und zurückgeben |
| **Produktsets** | `/inventory/sets` | Artikel-Bündel verwalten und ausleihen |
| **Inventur** | `/inventory/inventory-tool` | Inventur-Sessions durchführen |
| **QR / Etiketten** | `/inventory/print-qr` | Etiketten als PDF drucken |
| **Statistik** | `/inventory/statistics` | Kennzahlen und Diagramme |

Über **Neu** erreichbar: Neues Produkt · Neues Set · Mengenartikel anlegen

---

## Artikel / Produkte anlegen

### Einzelgerät (Asset)

1. **Bestand & Geräte** öffnen → **Neu → Neues Produkt**
2. **Produktname** eingeben (Pflichtfeld)
3. Optional weitere Felder ausfüllen:
   - **Beschreibung**
   - **Ordner** und **Kategorie** (Kategorien können direkt im Formular angelegt werden)
   - **Zustand:** Neu / Gut / Gebraucht / Beschädigt
   - **Seriennummer**, **Lagerort**, **Länge** (z. B. `5 m`)
   - **Anzahl:** 1–100 – bei mehr als 1 werden identische Kopien erzeugt
   - **Anschaffungsdatum**, **Kaufpreis**, **Wiederbeschaffungswert**
   - **Gewicht** (kg), **Maße** (Breite/Höhe/Tiefe in cm)
   - **DGUV:** letzte Prüfung, Prüfintervall in Monaten (nächste Prüfung wird berechnet)
   - **Produktbild** (JPG/PNG/GIF, max. 5 MB)
   - **Externer Barcode / QR-ID** für Handscanner ohne Kamera
4. **Speichern** – das System erzeugt automatisch einen **Produkt-QR** (Link zur öffentlichen Produktseite)

**Produktstatus im Lebenszyklus:** Verfügbar · Ausgeliehen · Fehlend · Defekt · In Reparatur · Ausgemustert (landet im Ordner **Papierkorb**)

### Mengenartikel / Kabel (Verbrauchsmaterial)

Für Artikel ohne Seriennummer mit Bestandsführung (z. B. Kabel):

1. **Neu → Mengenartikel anlegen**
2. Zwei Modi:
   - **Neues Kabelprodukt:** Name + Kategorie + Länge (Pflicht) + Menge (1–50.000)
   - **Bestand ergänzen:** Bestehendes Produkt wählen und Menge hinzufügen
3. Bei exaktem Treffer (Name/Kategorie/Länge) erscheint ein Hinweis → Modus „Bestand ergänzen“ nutzen

Mengenartikel haben **Gesamtbestand** und **verfügbarer Bestand**. Bei Ausleihe wird Bestand reserviert, bei Rückgabe freigegeben.

### Produkt bearbeiten

1. Artikel in der Bestandsliste öffnen → **Bearbeiten**
2. Alle Felder inkl. Status, Barcode und DGUV änderbar
3. **Eigentümer / Owner** setzen (Portal-Nutzer und/oder freies Label) – ab 3.4.5
4. **Dokumente** anhängen: Handbuch, Datenblatt, Rechnung, Garantie (auch Verknüpfung mit Anleitungs-Modul)
5. Asset kann in Kabel umgewandelt werden (optional ähnliche Assets zusammenführen)

### Ordner

1. Unter **Bestand** oder im Produktformular **Ordner verwalten**
2. Name, optional Beschreibung und Farbe vergeben
3. Produkte per Formular oder Drag & Drop zuordnen
4. **Papierkorb** für ausgemusterte Artikel (nicht löschbar)

---

## Ausleihen (Checkout)

### Voraussetzung

Nutzer braucht die Berechtigung **„Artikel ausleihen können“** (`can_borrow`) oder Admin-Rolle. **Gäste können nicht ausleihen.**

Berechtigung vergeben: **Einstellungen → Benutzerverwaltung → Nutzer bearbeiten → Artikel ausleihen**

### Artikel in den Warenkorb legen

Folgende Wege führen zum Warenkorb:

- In der **Bestandsliste** Artikel auswählen → **Ausgewählte ausleihen**
- Am **Einzelprodukt** den Button **Ausleihen**
- **Produktset** aus der Set-Übersicht ausleihen
- Per **Scanner** (QR, Barcode, Name, ID) auf Quick Scan oder Checkout-Seite

Der Warenkorb liegt in der Session und bleibt erhalten, bis die Ausleihe bestätigt oder geleert wird.

### Quick Scan (schnelle Ausleihe)

Für den Alltag, wenn nur schnell Material rausgegeben werden soll:

1. **Quick Scan** öffnen
2. Artikel per **Kamera**, **ID-Feld** (`PROD-`, `SET-`, `BORROW-`) oder **Suche** hinzufügen
3. Warenkorb prüfen (bei Kabeln Menge anpassen)
4. Optional **Projekt** und **Rückgabe bis** setzen
5. **Ausleihe bestätigen**
   - Verantwortlicher = eingeloggter Nutzer
   - Projekt-Default: „Quick Scan“
   - Rückgabedatum-Default: +1 Tag
6. Warenkorb wird geleert, **Ausleihschein per E-Mail** (wenn SMTP konfiguriert)
7. Weiterleitung zur Ausleih-Historie

**Rückgabe im selben Screen:** `BORROW-…` oder Checkout-QR scannen → automatische Rückbuchung

### Vollständige Ausleihe (Checkout)

Wenn Kopfdaten und Event-Verknüpfung wichtig sind:

1. **Ausleihe / Rückgabe** öffnen
2. **Kopfdaten** ausfüllen:

| Feld | Pflicht | Hinweis |
|------|---------|---------|
| Projekt / Veranstaltung | ✓ | z. B. „Stadtfest 2026“ |
| Verantwortlicher | ✓ | Portal-Nutzer oder Freitext |
| Kontakt-E-Mail | ✓ ohne Portal-User | Bei verknüpftem User automatisch |
| Von | optional | Standard: jetzt |
| Bis | ✓ | Rückgabedatum/-zeit |
| Event / Termin | optional | Verknüpfung mit Veranstaltungsmodul |

3. Links: Artikel scannen oder suchen
4. Rechts: Warenkorb prüfen
5. **Ausleihe bestätigen** → Checkout-Nummer `CHK-…` und Ausleih-QR `BORROW-CHK-…`
6. Ausleihschein per E-Mail + PDF-Download

### Ausleihe aus Veranstaltungen

1. Im **Veranstaltungsmodul** beim Termin den **Materialbedarf** pflegen
2. **Ausleihe vorbereiten** → verfügbare Artikel landen im Warenkorb, Checkout-Felder werden vorausgefüllt
3. Nur noch **Von/Bis** setzen, ggf. weitere Artikel scannen, bestätigen

### Rückgabe

| Methode | Wo |
|---------|-----|
| **BORROW-QR scannen** | Quick Scan oder Checkout |
| **Ausleih-Historie** | Einzelposition oder ganzer Checkout |
| **Dashboard** | Widget „Meine Ausleihen“ → Rückgabe |
| **Deep-Link** | `/inventory/return?transaction_number=…` |

Bei Rückgabe:
- Einzel- oder Teilstück-Rückgabe möglich
- Optional **als defekt markieren** (+ Schadenfoto am Produkt)
- Mengenartikel: reservierte Menge wird freigegeben
- **Rückgabebestätigung per E-Mail** + PDF

### Ausleih-Historie

1. **Ausleih-Historie** öffnen
2. Filtern: Alle · Meine · Aktiv · Zurückgegeben · Überfällig
3. Aktionen: Rückgabe, Ausleihschein/Rückgabeschein als PDF

---

## Produktsets

Sets bündeln mehrere Artikel zu einer Einheit:

**Set anlegen:**
1. **Produktsets → Neues Set**
2. Name, Beschreibung, Produkte + Mengen wählen
3. Set erhält eigenen QR `SET-{id}`

**Set ausleihen:**
1. Set in der Liste → **Ausleihen**
2. Alle verfügbaren Set-Mitglieder landen im Warenkorb
3. Checkout wie bei Einzelartikeln

Set löschen: nur Admin oder Ersteller.

---

## Inventur

### Inventur starten

1. **Inventur** öffnen → **Neue Inventur**
2. Name (+ optional Beschreibung) vergeben
3. Es darf nur **eine aktive** Inventur gleichzeitig existieren
4. Alle Produkte (außer Ausgemusterte) werden erfasst

### Inventur durchführen

1. Pro Artikel: **QR/Kamera scannen** oder **manuelle ID** eingeben
2. Im Bearbeitungsdialog optional anpassen:
   - Notizen, neuer Lagerort, neuer Zustand
   - **Gezählte Menge** (bei Verbrauchsmaterial)
   - Produktstatus, DGUV letzte Prüfung
3. Filter: Alle / Offen / Inventiert / Geändert
4. Listen- oder Kachelansicht
5. Mehrere Nutzer können parallel arbeiten (Soft-Locks pro Produkt)

### Inventur abschließen

1. **Abschließen** klicken
2. Warnung bei offenen Positionen beachten
3. Option: **Nicht inventierte als fehlend markieren**
4. Änderungen werden auf die Produkte übernommen
5. Inventur-PDF exportierbar

---

## Scanner & QR-Codes

| Code-Typ | Format | Verwendung |
|----------|--------|------------|
| **Produkt-QR** | URL zur Produktseite | Etikett, öffentliche Infoseite |
| **Set-QR** | `SET-{id}` | Set in Warenkorb/Inventur |
| **Ausleihe-QR** | `BORROW-{checkout_number}` | Rückgabe scannen |
| **Checkout-Nr.** | `CHK-{timestamp}-{random}` | Manuelle Suche |
| **Externer Barcode** | Freitext am Produkt | Handscanner |

**Scanner-Eingabe:** Kamera starten/stoppen, oder ID manuell eingeben (`PROD-{id}`, Produktname, Checkout-Nummer).

**Öffentliche Produktseite** (`/inventory/public/product/{id}`): ohne Login, zeigt Produktinfo + Eigentumstext (Admin-Einstellung).

### QR-Etiketten drucken

1. **QR / Etiketten** öffnen
2. Artikel oder Sets auswählen
3. Label-Typ wählen: **Kabel** (Farbstreifen nach Länge) oder **Geräte**
4. PDF generieren und drucken

---

## Dashboard & Bestandsansicht

### Übersicht (`/inventory/`)

- KPI-Kacheln: Bestand gesamt · Verfügbar · Unterwegs · Defekt/Reparatur · Überfällig
- Widget **Meine aktuellen Ausleihen** mit Rückgabe-Button

### Bestand (`/inventory/stock`)

- Ordner-Navigation, Volltextsuche
- Filter: Kategorie, Status, Zustand, Lagerort, Länge, Jahr, Seriennummer, DGUV, Favoriten, Überfällig
- Listen- oder Rasteransicht
- Bulk-Aktionen: Bearbeiten, Ausleihen, Löschen, QR drucken, Reparatur, Status
- Favoriten per Stern markieren

### Statistik

KPIs, Verfügbarkeitsquote, Diagramme nach Kategorie/Status, Top-10 Ausleihen, 12-Monats-Trend.

---

## Admin-Einstellungen

| Einstellung | Wo |
|-------------|-----|
| Modul aktivieren | Einstellungen → Module (`module_inventory`) |
| Eigentumstext auf QR-Seite | Einstellungen → Admin → Lagerverwaltung |
| Kategorien | Im Produktformular (+ API) |
| Ausleihe-Rechte | Einstellungen → Benutzerverwaltung → `can_borrow` |

---

## PDF & Belege

| Dokument | Wann |
|----------|------|
| **Ausleihschein** | Nach Checkout (E-Mail + Download) |
| **Rückgabeschein** | Nach Rückgabe |
| **QR-Etiketten** | QR / Etiketten-Seite |
| **Inventurliste** | Inventur-Tool oder Legacy-Liste |
| **Inventur-Session-PDF** | Abgeschlossene/aktive Session |

---

## Berechtigungen

| Aktion | Modul | Ausleihe | Gast | Admin |
|--------|-------|----------|------|-------|
| Modul sehen | ✓ | — | wenn freigeschaltet | ✓ |
| Bestand ansehen | ✓ | — | ✓ (lesen) | ✓ |
| Artikel anlegen/bearbeiten | ✓ | — | ✗ | ✓ |
| Ausleihen | — | `can_borrow` | ✗ | ✓ |
| Inventur | Login | — | ✓ | ✓ |
| Admin-Einstellungen | — | — | ✗ | ✓ |

---

<p align="center"><sub>Prismateams 3.4.0</sub></p>
