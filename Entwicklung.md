<p align="center">
  <img src="https://raw.githubusercontent.com/iAmCriptic/Prismateams_web/main/app/static/img/logo.png" alt="Prismateams Logo" width="96">
</p>

<h1 align="center">Entwicklung</h1>

<p align="center">
  <img src="https://img.shields.io/badge/dev-Flask-000000?style=flat-square&logo=flask&logoColor=white" alt="Flask">
  <img src="https://img.shields.io/badge/version-3.4.0-7c3aed?style=flat-square" alt="3.4.0">
</p>

<p align="center"><a href="Home">Home</a> · <a href="API">API</a> · <a href="Installation">Installation</a></p>

---

## Projektstruktur

```
Prismateams_web/
├── app/
│   ├── blueprints/       # Module + api_modules + assessment
│   ├── models/
│   ├── services/
│   ├── static/           # CSS, JS, logo
│   ├── templates/
│   ├── tasks/
│   └── utils/
├── docs/                 # Install, API, Wartung, WebDAV, env.example
├── migrations/           # migrate_to_3_3_* … migrate_to_3_4_5
├── scripts/              # install_ubuntu.sh, Key-Generatoren
├── Wiki/                 # Lokaler Clone dieses GitHub-Wikis
├── app.py                # Dev
├── wsgi.py               # Produktion
├── config.py
└── requirements.txt
```

## Lokal starten

Siehe [Installation](Installation) – Dev-Abschnitt. `.env` aus `docs/env.example`.

## Konventionen

- Feature-Module als Flask-Blueprints unter `app/blueprints/` (u. a. `protocols.py`, `meetings.py`)  
- Modulzugriff: `@check_module_access('module_…')` bzw. `has_module_access`  
- Sichtbarkeit: `module_visibility.py` (privat / Team / öffentlich)  
- Zentrale REST-API unter `app/blueprints/api_modules/`  
- i18n über `app/utils/i18n.py`  
- Modul-UI: Pill-Design (`module-ui.css` + Shared Packs), orientiert am Dateien-Modul  
- Version: `ABOUT_RELEASE_VERSION` in `config.py` (`v3.4.0`)  
- Meetings: Runtime-Check `meetings_runtime_ready()` (Flag + MiroTalk)  

## Beitragen

1. Issue oder Diskussion öffnen  
2. Branch / Fork, Änderungen testen  
3. Pull Request gegen `main`  
4. Keine Secrets (`.env`, Keys) committen  

Lizenz: **Non-Commercial Share-Alike** – siehe `LICENSE` im Repo.

---

<p align="center"><sub>Prismateams 3.4.0</sub></p>
