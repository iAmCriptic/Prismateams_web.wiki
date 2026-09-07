<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">Zugangsdaten</h1>

<p align="center">
  <img src="https://img.shields.io/badge/modul-Zugangsdaten-7c3aed?style=flat-square" alt="Zugangsdaten">
  <img src="https://img.shields.io/badge/key-module__credentials-00bcd4?style=flat-square" alt="module_credentials">
</p>

<p align="center"><a href="Home">Home</a> · <a href="Sicherheit">Sicherheit</a></p>

---

Verschlüsselte Passwort- und Zugangsdatenverwaltung für das Team.

---

## Zugangsdatum anlegen

1. **Zugangsdaten → Neu**
2. Felder ausfüllen:
   - **Website-Name** (Anzeigename)
   - **URL** (optional, für Favicon-Erkennung)
   - **Benutzername**
   - **Passwort** (wird verschlüsselt gespeichert)
   - **Notizen**
   - **Ordner** zuweisen
   - Als **Favorit** markieren
3. **Speichern**

---

## Zugangsdaten nutzen

In der Übersicht:

1. Eintrag öffnen oder per Kontextmenü:
   - **Passwort einblenden** (Auge-Symbol)
   - **Passwort kopieren** (Zwischenablage)
   - **Benutzername kopieren**
   - **URL öffnen** (neuer Tab)
2. **Provider-Badge** zeigt erkannten Dienst (aus URL/Favicon)
3. **Suche** über Name, URL, Benutzername, Notizen

---

## Ordner verwalten

1. **Ordner erstellen** mit Name und Farbe
2. Einträge per **Drag & Drop** in Ordner ziehen
3. Ordner-Reihenfolge per hoch/runter anpassen
4. Ordner löschen → Einträge bleiben im Bereich (ohne Ordner)

---

## Bereiche (Sichtbarkeit)

| Bereich | Beschreibung |
|---------|--------------|
| **Privat** | Nur für dich sichtbar |
| **Team** | Für ein bestimmtes Team |
| **Public** | Teamweit sichtbar |

Beim Anlegen/Bearbeiten die Sichtbarkeit wählen.

---

## Favoriten

- Stern-Symbol → Favorit
- Sidebar: Filter **Favoriten**
- Dashboard-Widget: Zugangsdaten oder nur Favoriten anzeigen

---

## Sicherheit

- Speicherung mit **Fernet** (`CREDENTIAL_ENCRYPTION_KEY` in `.env`)
- Key **niemals wechseln**, sonst sind alte Einträge unlesbar
- Keys nie committen

---

## Rechte

- Modul: `module_credentials`
- **Gäste: kein Zugriff**

---

<p align="center"><sub>Prismateams 3.4.0</sub></p>
