<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">Chat</h1>

<p align="center">
  <img src="https://img.shields.io/badge/modul-Chat-7c3aed?style=flat-square" alt="Chat">
  <img src="https://img.shields.io/badge/key-module__chat-00bcd4?style=flat-square" alt="module_chat">
</p>

<p align="center"><a href="Home">Home</a> · <a href="Einstellungen">Einstellungen</a></p>

---

Team-Kommunikation: Hauptchat, Gruppen und Direktnachrichten.

## Funktionen

- Team-, Gruppen- und Direktchats  
- Chats **anpinnen** (begrenzt)  
- Medien-Upload, Umfragen, Termin-RSVP in Nachrichten  
- Echtzeit über **Socket.IO** (bei Multi-Worker: Redis)  
- **Web Push**-Benachrichtigungen (VAPID)  
- Desktop-/Mobile-Layout-Präferenz  

## Routen (Auswahl)

| Pfad | Beschreibung |
|------|--------------|
| `/chat/` | Übersicht |
| `/chat/<id>` | Chat öffnen |
| `/chat/create` | Gruppe anlegen |
| `/chat/direct/<user_id>` | Direktnachricht |

## Rechte

- Modul: `module_chat`  
- Gäste nur in Chats, in denen sie Mitglied sind  

## API & Realtime

REST: `/api/chats`, Nachrichten senden/lesen, Pins – siehe [API](API).  
WebSocket: `/socket.io/`.

---

<p align="center"><sub>Prismateams 3.0.1</sub></p>
