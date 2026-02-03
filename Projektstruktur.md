## Projektstruktur und Architektur

Der Code folgt dem Prinzip der Separation of Concerns, um Skalierbarkeit und Wartbarkeit zu gewaehren.

### Ordnerstruktur

| Ordner | Inhalt | Zweck |
|------|-------|------|
| lib/core | Services, Modelle, Commands | Zentrale Business-Logik z.B. Firebase, Call-Service |
| lib/screens | UI-Pages | Alle Hauptbildschirme der App |
| lib/theme/chat_theme.dart | Theme-Definition | Zentrale Steuerung von Farben, Darkmode und Personalisierung |
| lib/widgets | UI-Komponenten | Wiederverwendbare Elemente wie Chat-Bubbles |
| lib/apps | Mini-Apps | Logik fuer Befehle wie /hello oder /event |
