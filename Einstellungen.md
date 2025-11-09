# Einstellungen

Die Einstellungen ermöglichen die Anpassung von Benutzerprofilen, Darstellung, Benachrichtigungen und System-Konfiguration.

![Einstellungen Übersicht](images/settings-overview.png)

## 📋 Inhaltsverzeichnis

- [Übersicht](#übersicht)
- [Profil](#profil)
- [Darstellung](#darstellung)
- [Benachrichtigungen](#benachrichtigungen)
- [System-Einstellungen](#system-einstellungen)
- [Modulverwaltung](#modulverwaltung)

---

## Übersicht

Die Einstellungen bieten:

- **Benutzerprofile** verwalten
- **Dark Mode** Support
- **Personalisierbare Akzentfarben**
- **Benachrichtigungseinstellungen**
- **System-Einstellungen** (nur für Admins)
- **Modulverwaltung** (Admin)

---

## Profil

### Profil bearbeiten

1. Gehen Sie zu Einstellungen → Profil
2. Bearbeiten Sie:
   - **Vorname**: Ihr Vorname
   - **Nachname**: Ihr Nachname
   - **E-Mail**: Ihre E-Mail-Adresse
   - **Telefon**: Ihre Telefonnummer (optional)
   - **Profilbild**: Laden Sie ein Profilbild hoch
3. Speichern Sie die Änderungen

### Passwort ändern

1. Gehen Sie zu Einstellungen → Profil
2. Geben Sie Ihr aktuelles Passwort ein
3. Geben Sie ein neues Passwort ein
4. Bestätigen Sie das neue Passwort
5. Speichern Sie die Änderungen

---

## Darstellung

### Dark Mode

1. Gehen Sie zu Einstellungen → Darstellung
2. Aktivieren/Deaktivieren Sie "Dark Mode"
3. Die Änderung wird sofort angewendet

### Akzentfarbe

1. Gehen Sie zu Einstellungen → Darstellung
2. Wählen Sie eine Akzentfarbe aus:
   - **Vordefinierte Farben**: Wählen Sie aus vordefinierten Farben
   - **Eigene Farbe**: Geben Sie einen Hex-Farbcode ein
3. Speichern Sie die Änderungen

### Farbverlauf (Admin)

Administratoren können einen benutzerdefinierten Farbverlauf für das gesamte Portal festlegen:

1. Gehen Sie zu Einstellungen → System
2. Wählen Sie "Farbverlauf"
3. Geben Sie einen CSS-Gradient ein (z.B. `linear-gradient(135deg, #667eea 0%, #764ba2 100%)`)
4. Speichern Sie die Änderungen

---

## Benachrichtigungen

### Push-Benachrichtigungen

1. Gehen Sie zu Einstellungen → Benachrichtigungen
2. Aktivieren Sie "Push-Benachrichtigungen"
3. Erlauben Sie Benachrichtigungen in Ihrem Browser

**Voraussetzungen:**
- VAPID Keys müssen konfiguriert sein
- HTTPS muss aktiviert sein

### Chat-Benachrichtigungen

- **Chat-Benachrichtigungen aktivieren**: Erhalten Sie Benachrichtigungen für neue Chat-Nachrichten
- **Chat-spezifische Einstellungen**: Konfigurieren Sie Benachrichtigungen pro Chat

### E-Mail-Benachrichtigungen

- **E-Mail-Benachrichtigungen aktivieren**: Erhalten Sie Benachrichtigungen für neue E-Mails

### Kalender-Benachrichtigungen

- **Kalender-Benachrichtigungen aktivieren**: Erhalten Sie Erinnerungen für Termine
- **Erinnerungszeiten**: Wählen Sie, wann Sie erinnert werden möchten (15 Min, 1 Std, 1 Tag)

---

## System-Einstellungen

### Portal-Name und Logo

**Als Administrator:**

1. Gehen Sie zu Einstellungen → System
2. Ändern Sie den Portal-Namen
3. Laden Sie ein neues Logo hoch

### E-Mail-Footer

1. Gehen Sie zu Einstellungen → System
2. Bearbeiten Sie "E-Mail-Footer Text"
3. Optional: Fügen Sie ein Footer-Bild hinzu

### Whitelist-Verwaltung

1. Gehen Sie zu Einstellungen → System
2. Aktivieren Sie "Whitelist aktivieren"
3. Fügen Sie E-Mail-Adressen oder Domains zur Whitelist hinzu

**Whitelist-Typen:**
- **E-Mail**: Exakte E-Mail-Adresse (z.B. `user@example.com`)
- **Domain**: Alle E-Mail-Adressen einer Domain (z.B. `@example.com`)

---

## Modulverwaltung

### Module aktivieren/deaktivieren

**Als Administrator:**

1. Gehen Sie zu Einstellungen → Module
2. Aktivieren/Deaktivieren Sie Module nach Bedarf

**Verfügbare Module:**
- Dashboard
- Chat
- Dateiverwaltung
- Kalender
- E-Mail
- Zugangsdaten
- Bedienungsanleitungen
- Canvas
- Inventar
- Wiki
- Kommentare

**Hinweis:** Deaktivierte Module erscheinen nicht in der Navigation und sind für Benutzer nicht zugänglich.

---

## Benutzerverwaltung

### Benutzer aktivieren

1. Gehen Sie zu Einstellungen → Benutzer
2. Finden Sie den zu aktivierenden Benutzer
3. Klicken Sie auf "Aktivieren"

### Admin-Rechte vergeben

1. Gehen Sie zu Einstellungen → Benutzer
2. Finden Sie den Benutzer
3. Klicken Sie auf "Als Admin festlegen"

### E-Mail-Berechtigungen

1. Gehen Sie zu Einstellungen → Benutzer
2. Wählen Sie einen Benutzer aus
3. Aktivieren/Deaktivieren Sie:
   - **Lesen**: Benutzer kann E-Mails lesen
   - **Senden**: Benutzer kann E-Mails senden

---

## Häufige Fragen

**F: Kann ich mehrere Akzentfarben verwenden?**
A: Aktuell können Sie nur eine Akzentfarbe oder einen Farbverlauf verwenden.

**F: Werden Einstellungen auf allen Geräten synchronisiert?**
A: Ja, Einstellungen sind benutzerbezogen und werden auf allen Geräten synchronisiert.

**F: Kann ich Module temporär deaktivieren?**
A: Ja, Sie können Module jederzeit aktivieren oder deaktivieren.

---

**Weitere Informationen:**
- [Einrichtung](Einrichtung)
- [Dashboard](Dashboard)

