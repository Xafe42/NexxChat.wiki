---
title: Protokolle
---

# :memo: Protokolle (chronologisch)

## [31.10.2025](## 31.10.2025)
## [Test](## Test)





## 31.10.2025 

### Projektorganisation & Aktueller Stand
- Team: Andrea, Joel, Nico, Dustin, Iskander, Nam
- GitLab Repository “NextChat” mit Firebase Branch
  - Initial commit vor zwei Wochen
  - Entwicklung auf Firebase Branch, main ist leer
- Zusammenarbeit bisher gemeinsam am ersten Prototyp
  - Rollenverteilung noch nicht festgelegt
  - Donnerstag/Freitag Planung der nächsten Schritte
 
### Technologie-Stack & Setup

- Frontend: Dart mit Flutter Framework
  - Vorteil: Eine Codebasis für alle Plattformen (iOS, Android, Windows, Mac)
  - Nachteil: Kein natives Look & Feel, eigenes Rendering
- Backend: Firebase
  - Authentication, Firestore Database, Real-time Synchronisation
  - WebSockets für Frontend-Backend Kommunikation
- Entwicklungsumgebung läuft bei allen Teammitgliedern
  - Android Studio für Emulatoren
  - VS Code für Development
- Dokumentation für Developer Setup noch zu erstellen

### Prototyp Demo & Features

- Funktionierender Chat mit Real-time Synchronisation
- Multi-User Support über Firebase
  - Nachrichten werden live zwischen Geräten synchronisiert
  - User-spezifische Darstellung (eigene vs. andere Nachrichten)
- Registrierung über Email/Password Authentication
- Aktuell: Alle Nutzer kommen in denselben Chatraum (hardcoded)

### Fokus-Empfehlung: Super App Funktionalität

- Kernfeature sind embedded Apps im Chat, nicht Standard-Chat-Funktionen
- Beispiele aus ChatGPT SDK: Apps wie [Booking.com](http://Booking.com), Spotify direkt im Chat
- Technische Überlegungen:
  - Command-System (Slash-Befehle wie Discord/Slack)
  - App-Interface/abstrakte Klasse für einheitliche Integration
  - Apps als scrollbare Components im Chat
- Erste Implementierung: Hello World App als Proof of Concept
- Mögliche Apps:
  - Event Planer
  - Webview für mobile Websites (BHT Mensa)
  - AI Image Generation
  - Simple Games (Tetris)

### Technische Herausforderungen

- Firebase Datenmodell für verschiedene App-Typen erweitern
- Widget/Component System in Flutter entwickeln
- App-zu-App Kommunikation innerhalb des Chats
- Testing: Unit Tests für Dart noch nicht evaluiert
- Deployment Strategy noch offen

### Nächste Schritte (2 Wochen)

- Fokus auf Super App Framework statt Chat-Features
- Erste embedded App implementieren
- Team-Aufteilung für parallele Entwicklung planen
- Developer Setup Dokumentation erstellen
- Regelmäßige Builds alle 2 Wochen für Demos


## Test