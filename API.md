<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">API</h1>

<p align="center">
  <img src="https://img.shields.io/badge/API-%2Fapi%2F-7c3aed?style=flat-square" alt="API">
  <img src="https://img.shields.io/badge/version-3.4.0-00bcd4?style=flat-square" alt="3.4.0">
</p>

<p align="center"><a href="Home">Home</a> · <a href="Entwicklung">Entwicklung</a> · <a href="Sicherheit">Sicherheit</a></p>

---

REST-API für Apps und Integrationen. Basis: **`/api/`**.

**Auth:** Session-Cookie **oder** `Authorization: Bearer <token>`.

Live-Liste (eingeloggt): `GET /api/endpoints`

Ausführlich im Repo: `docs/API_Übersicht.md`, `docs/API_AUTH.md`.

## Authentifizierung

| Methode | Verwendung |
|---------|------------|
| Session | Browser nach Web-Login |
| Bearer-Token | Apps / Skripte (`return_token: true` beim Login oder API-Token in Einstellungen) |
| Passkey | Web-Login über Browser (kein API-Token; Session-basiert) |

### API-Tokens (3.4.1+)

- In der DB nur **SHA-256-Hash** + kurzer `token_prefix`
- Klartext einmalig bei Erstellung notieren
- Alte Klartext-Tokens werden durch Migration gehasht

### `POST /api/auth/login`

```json
{
  "email": "user@example.com",
  "password": "…",
  "totp_code": "123456",
  "remember": true,
  "return_token": true
}
```

- Rate-Limit: ca. 5 Versuche / 15 Minuten  
- Bei aktivierter 2FA: zuerst `requires_2fa: true`, dann Login mit `totp_code`  
- Gäste: Adresse wie `name@gast.system.local`  

Weitere Auth-Routen: `/api/auth/logout`, `/api/auth/verify-token`.

Passkey-Login läuft über Web-Routen (`/auth/passkey/login/*`) – siehe [Sicherheit](Sicherheit).

## Wichtige Endpunkt-Gruppen

| Bereich | Beispiele |
|---------|-----------|
| Meta / User | `/api/users/me`, `/api/modules/active`, `/api/appearance/me` |
| Dashboard | `/api/dashboard/stats`, `/api/email/unread-count` |
| Chat | `/api/chats`, Messages, Pin, Poll, Calendar-RSVP |
| Kalender | `/api/events`, Upcoming-Count |
| Dateien | `/api/files`, `/api/folders`, Share, Dropbox |
| Inventar | UI + REST unter `/inventory/` und `/inventory/api` (vnext: Stock, Wartung, Sessions) |
| Kanban | Board-APIs unter `/kanban/` (JSON) |
| Notifications | Pending, Mark-read, Settings |
| Push | VAPID-Key, Subscribe, Test |

Viele Module (Wiki, Booking, Assessment, Musik, Umfragen, Protokolle, Meetings, …) nutzen zusätzlich eigene Blueprint-Pfade.

## WebSocket

Echtzeit: `/socket.io/`. Multi-Worker → Redis.

## Fehlerformat

```json
{ "success": false, "error": "…" }
```

| Status | Bedeutung |
|--------|-----------|
| 400 | Ungültige Anfrage |
| 401 | Nicht authentifiziert |
| 403 | Keine Berechtigung |
| 404 | Nicht gefunden |
| 423 | Temporär gesperrt |
| 429 | Rate-Limit |

## Quickstart

```bash
curl -s -X POST https://portal.example.com/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"…","return_token":true}'

curl -s https://portal.example.com/api/users/me \
  -H "Authorization: Bearer YOUR_TOKEN"
```

---

<p align="center"><sub>Prismateams 3.4.0</sub></p>
