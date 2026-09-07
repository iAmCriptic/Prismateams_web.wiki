<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">Chat</h1>

<p align="center">
  <img src="https://img.shields.io/badge/modul-Chat-7c3aed?style=flat-square" alt="Chat">
  <img src="https://img.shields.io/badge/key-module__chat-00bcd4?style=flat-square" alt="module_chat">
</p>

<p align="center"><a href="Home">Home</a> · <a href="Meetings">Meetings</a> · <a href="Einstellungen">Einstellungen</a></p>

---

Team-Kommunikation mit Hauptchat, Gruppen, Direktnachrichten und Echtzeit-Updates.

## Chat-Typen

| Typ | Beschreibung |
|-----|--------------|
| **Haupt-Chat** | Teamweiter Chat, immer oben, nicht löschbar/pinnbar |
| **Gruppen-Chat** | Benannter Chat mit mehreren Mitgliedern |
| **Direktnachricht (DM)** | 1:1 zwischen zwei Nutzern |
| **Team-Chat** | Automatisch pro Team, Mitglieder folgen dem Team |

---

## Chat öffnen und Nachrichten senden

1. Modul **Chats** öffnen
2. Desktop: automatische Weiterleitung zum Haupt-Chat; Mobile: Chatliste mit `?list=1`
3. Chat in der Sidebar wählen
4. Nachricht eingeben → **Senden**
5. Optional:
   - **Datei anhängen** (Upload in `uploads/chat/`)
   - **Sprachnachricht** aufnehmen (Mikrofon-Berechtigung nötig)
6. Beim Öffnen: ungelesene Nachrichten werden als gelesen markiert

---

## Gruppe oder Direktnachricht erstellen

### Direktnachricht

1. **Neuer Chat** klicken
2. Person antippen → bestehender DM wird wiederverwendet oder neu angelegt

### Gruppen-Chat

1. **Neuer Chat** → Mitglieder auswählen
2. **Gruppenname** eingeben (Pflicht)
3. Optional: Beschreibung und Gruppenbild
4. **Gruppe erstellen**

---

## Gruppe verwalten

1. Chat-Menü → **Einstellungen**
2. Name, Beschreibung, Gruppenbild und Mitglieder anpassen
3. **Speichern**
4. **Gruppe löschen** (unwiderruflich; Haupt- und Team-Chats nicht löschbar)

---

## Chats anpinnen

1. In der Chatliste das **Pin-Symbol** nutzen
2. Maximal **6 Chats** gleichzeitig pinnbar
3. Der Haupt-Chat ist immer oben und kann nicht gepinnt werden

---

## Spezielle Nachrichtentypen

### Datei senden

Anhang-Button → Datei wählen → Upload und Versand im Chat.

### Ordner-Link senden

Anhang-Menü → **Ordner** aus dem Dateimodul wählen → Empfänger können direkt in den Ordner springen.

### Kalender-Termin teilen

Termin aus dem Kalender verknüpfen → Empfänger sehen den Termin mit Zusage-Status (Ja/Nein/Vielleicht).

### Abstimmung (Poll)

1. Anhang-Menü → **Abstimmung**
2. Überschrift, Beschreibung, Optionen (eine pro Zeile) eingeben
3. Optional: Mehrfachauswahl erlauben
4. Senden → Teilnehmer stimmen per Klick ab (Live-Zähler)

---

## Meeting aus dem Chat

Wenn [Meetings](Meetings) aktiv und MiroTalk konfiguriert ist:

1. Im Chat das Meeting-Symbol / **Meeting starten** nutzen
2. Alle Chat-Mitglieder werden eingeladen (Zugangsmodus Einladung)
3. Im Chat erscheint eine Meeting-Karte mit Beitrittslink

Ohne Meetings-Runtime bleibt die Aktion ausgeblendet.

---

## Push-Benachrichtigungen

1. **Einstellungen → Benachrichtigungen** → Push aktivieren
2. Browser-Berechtigung erteilen (HTTPS erforderlich)
3. Modul-Toggle **Chat-Benachrichtigungen** aktivieren
4. Pro Chat ein-/ausschaltbar
5. **Test senden** zur Prüfung

Neue Nachrichten lösen Push an andere Mitglieder aus – auch bei geschlossenem Browser.

---

## Echtzeit & API

- **Socket.IO** für Live-Nachrichten (bei Multi-Worker: Redis nötig)
- REST: `/api/chats`, Nachrichten senden/lesen, Pins – siehe [API](API)

---

## Rechte

- Modul: `module_chat`
- **Gäste:** nur in Chats, in denen sie Mitglied sind
- Chat-spezifisches Stummschalten pro Chat möglich

---

<p align="center"><sub>Prismateams 3.4.0</sub></p>
