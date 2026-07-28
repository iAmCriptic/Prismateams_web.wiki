<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">Installation OnlyOffice</h1>

<p align="center">
  <img src="https://img.shields.io/badge/optional-OnlyOffice-00bcd4?style=flat-square" alt="Optional">
  <img src="https://img.shields.io/badge/version-3.0.1-7c3aed?style=flat-square" alt="Version 3.0.1">
</p>

<p align="center">
  <a href="Home">Home</a> ·
  <a href="Installation">Installation</a> ·
  <a href="Dateiverwaltung">Dateien</a>
</p>

---

OnlyOffice Document Server ist **optional**. Ohne ihn funktionieren Upload, Vorschau und Markdown/Text-Editor weiterhin – kollaboratives Bearbeiten von Word/Excel/PowerPoint im Browser entfällt.

## Voraussetzungen

- Docker (Document Server läuft typischerweise als Container)
- Erreichbare URL vom Portal und vom Browser aus (oft über Nginx unter `/onlyoffice`)
- JWT-Secret, das Portal und Document Server teilen

## Ubuntu-Installer

Beim modularen Installer (`scripts/install_ubuntu.sh`) OnlyOffice mitaktivieren, falls angeboten. Der Installer setzt in der Regel `.env` und Nginx-Locations.

## Manuell (Kurz)

1. Document Server starten (Docker-Image von OnlyOffice)  
2. Nginx: Proxy für Document Server (Upgrade-Header für WebSockets)  
3. In `.env`:

```env
ONLYOFFICE_ENABLED=True
ONLYOFFICE_DOCUMENT_SERVER_URL=/onlyoffice
ONLYOFFICE_SECRET_KEY=ihr-gemeinsames-jwt-secret
ONLYOFFICE_PUBLIC_URL=https://portal.example.com/onlyoffice
```

4. Portal neu starten (`systemctl restart teamportal`)

Details und Nginx-Beispiele: `docs/INSTALLATION.md` im Repo.

## Prüfen

- In [Dateiverwaltung](Dateiverwaltung) eine `.docx` / `.xlsx` öffnen → Editor sollte laden  
- Bei Fehlern: Docker-Logs (`docker logs onlyoffice-documentserver`), Nginx-Error-Log, JWT-Key-Mismatch

## Deaktivieren

```env
ONLYOFFICE_ENABLED=False
```

Optionalen Nginx-`location`-Block entfernen und Portal neu starten.

---

<p align="center">
  <sub>Prismateams 3.0.1 · OnlyOffice optional</sub>
</p>
