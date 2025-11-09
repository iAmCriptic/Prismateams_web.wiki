# Inventar-Verwaltung

Das Inventar-Modul ermöglicht die Verwaltung von Produkten mit QR-Codes, Ausleihsystem und Transaktionsverfolgung.

![Inventar Übersicht](images/inventory-overview.png)

## 📋 Inhaltsverzeichnis

- [Übersicht](#übersicht)
- [Produkte verwalten](#produkte-verwalten)
- [QR-Codes](#qr-codes)
- [Ausleihsystem](#ausleihsystem)
- [Inventurlisten](#inventurlisten)
- [API](#api)

---

## Übersicht

Das Inventar-Modul bietet:

- **Produktverwaltung** mit Kategorien und Ordnern
- **QR-Code-Generierung** für Produkte
- **Ausleihsystem** mit Transaktionsverfolgung
- **Inventurlisten** und PDF-Export
- **Produktbilder** und Metadaten
- **Statusverwaltung** (verfügbar, ausgeliehen, fehlend)
- **Scanner-Funktion** für QR-Codes

---

## Produkte verwalten

### Produkt erstellen

1. Klicken Sie auf "Neues Produkt"
2. Füllen Sie die Felder aus:
   - **Name**: Produktname
   - **Beschreibung**: Produktbeschreibung
   - **Kategorie**: Produktkategorie
   - **Lagerort**: Wo wird das Produkt gelagert?
   - **Anzahl**: Verfügbare Anzahl
   - **Bild**: Produktbild (optional)
3. Speichern Sie das Produkt

![Produkt erstellen](images/inventory-product-create.png)

### Produkte bearbeiten

1. Öffnen Sie ein Produkt
2. Klicken Sie auf "Bearbeiten"
3. Nehmen Sie Änderungen vor
4. Speichern Sie die Änderungen

---

## QR-Codes

### QR-Code generieren

1. Öffnen Sie ein Produkt
2. Klicken Sie auf "QR-Code generieren"
3. Der QR-Code wird angezeigt und kann gedruckt werden

### QR-Code scannen

1. Verwenden Sie die Scanner-Funktion
2. Scannen Sie einen QR-Code
3. Das entsprechende Produkt wird angezeigt

---

## Ausleihsystem

### Produkt ausleihen

1. Öffnen Sie ein Produkt
2. Klicken Sie auf "Ausleihen"
3. Wählen Sie den Ausleiher aus
4. Geben Sie ein Rückgabedatum ein (optional)
5. Bestätigen Sie die Ausleihe

### Produkt zurückgeben

1. Gehen Sie zu "Meine Ausleihen"
2. Wählen Sie eine Ausleihe aus
3. Klicken Sie auf "Zurückgeben"
4. Bestätigen Sie die Rückgabe

### Ausleihen verwalten

- **Meine Ausleihen**: Alle Ihre aktuellen Ausleihen
- **Alle Ausleihen**: Alle Ausleihen (Administratoren)
- **Ausleihhistorie**: Vergangene Ausleihen

---

## Inventurlisten

### Inventurliste erstellen

1. Gehen Sie zu Inventur → Liste
2. Wählen Sie Kategorien oder Produkte aus
3. Klicken Sie auf "PDF exportieren"
4. Die Inventurliste wird als PDF generiert

---

## API

### Produkte abrufen

```http
GET /api/inventory/products
```

### Produkt ausleihen

```http
POST /inventory/borrow/{product_id}
Content-Type: application/x-www-form-urlencoded

borrower_id=1&return_date=2025-01-30
```

---

## Häufige Fragen

**F: Kann ich mehrere Produkte gleichzeitig ausleihen?**
A: Ja, Sie können mehrere Produkte in einer Transaktion ausleihen.

**F: Werden QR-Codes automatisch generiert?**
A: QR-Codes können manuell für jedes Produkt generiert werden.

---

**Weitere Informationen:**
- [Dashboard](Dashboard)
- [API-Dokumentation](API)

