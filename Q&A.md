# Push-Benachrichtigungen

Dieser Abschnitt beschreibt, wie sich Browser auf unterschiedlichen Plattformen bei Web-Push verhalten und welche Einstellungen für zuverlässige Benachrichtigungen erforderlich sind.

## Übersicht

| Plattform | Browser | Verhalten im geschlossenen Zustand | Besonderheiten |
|-----------|---------|------------------------------------|----------------|
| Windows   | Chrome, Edge | Push funktioniert, solange Hintergrundprozesse aktiv bleiben | Option „Apps im Hintergrund weiter ausführen“ muss aktiviert sein |
| Windows   | Brave   | Standardmäßig keine Pushes, da Prozesse beendet werden | Einstellung `brave://settings/system` → „Apps im Hintergrund weiter ausführen“ aktivieren |
| Android   | Chrome, Edge | Push funktioniert, solange Browser nicht zwangsbeendet wurde | Akku-Optimierungen können Push blockieren; ggf. App aus Energiesparmodus ausnehmen |
| iOS / iPadOS (ab 16.4) | Safari (PWA) | Push funktioniert nur für installierte PWAs | Nutzer muss Seite als PWA über „Zum Home-Bildschirm“ installieren; Zustimmung zu Benachrichtigungen nötig |
| macOS (ab 13) | Safari, Chrome, Edge | Push funktioniert mit aktivem Hintergrundprozess | Bei Safari identisch zu iOS-PWA-Modell; Chrome/Edge nutzen eigene Push-Dienste |

## Empfehlungen

- **Hintergrundprozesse aktiv lassen:** Nutzer sollten sicherstellen, dass Chrome/Edge/Brave im Hintergrund weiterlaufen dürfen.  
- **Energiemodi anpassen:** Auf Android müssen akkusparende Maßnahmen für den Browser deaktiviert sein, sonst werden Pushes verzögert oder verworfen.  
- **Safari-PWA nutzen:** Auf iOS/iPadOS ist eine Installation als PWA zwingend nötig. Nach der Installation mindestens einmal öffnen, um Berechtigungen anzufordern.  
- **Nutzerführung:** Vor `Notification.requestPermission()` eine kurze Erläuterung einblenden, warum Benachrichtigungen sinnvoll sind.  
- **Service Worker überwachen:** Serverseitig Logs für Subscribe/Unsubscribe-Ereignisse führen, um ungültige Subscriptions zu erkennen (Quota, VAPID, Ablauf).  
- **Testing:** Auf allen Zielplattformen reale Tests durchführen (Windows, Android, iOS/macOS). Debugging mit Browser-DevTools (`chrome://inspect`, Safari Web Inspector) sicherstellen.  
- **Dokumentation bereitstellen:** Im Portal einen Hilfetext hinterlegen, der Nutzern erklärt, wie sie Benachrichtigungen aktivieren und welche Einschränkungen existieren.

## Checkliste für Entwickler

1. Service Worker registrieren und Push-Event behandeln (`self.addEventListener('push', ...)`).  
2. VAPID-Schlüssel hinterlegen und `PushManager.subscribe()` korrekt konfigurieren (`userVisibleOnly: true`).  
3. Subscription-Objekt sicher auf dem Server speichern und regelmäßiges Refresh ermöglichen.  
4. Fehlercodes der Push-API auswerten (z. B. 410 Gone → Subscription ungültig).  
5. Fallback definieren (z. B. E-Mail oder In-App-Banner), falls Push nicht verfügbar ist.  
6. Datenschutz beachten: Nutzer transparent über Datennutzung informieren und Abmeldemöglichkeit anbieten.

## Troubleshooting

- **Keine Benachrichtigung in Brave:** Prüfen, ob Hintergrundausführung erlaubt ist und ob Brave zusätzliche Tracking-/Push-Blocker aktiviert hat.  
- **Android liefert keine Pushes:** App in den Akku-Einstellungen auf „Nicht optimieren“ setzen; sicherstellen, dass Google Play-Dienste aktiv sind.  
- **iOS erhält keine Pushes:** Prüfen, ob die Web-App wirklich als PWA installiert wurde (Icon auf dem Homescreen). Die PWA muss mindestens einmal gestartet und die Berechtigung akzeptiert worden sein.  
- **Subscription ungültig:** Subscription neu anfordern; alte Einträge löschen. Ursache häufig: geänderte VAPID-Keys oder abgelaufene Token.  
- **Benachrichtigung ohne Inhalt:** Notification Payload prüfen; `data`, `title`, `body` und ggf. `actions` korrekt setzen.  

---

*Letzte Aktualisierung: {{DATUM_EINFÜGEN}}*