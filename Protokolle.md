---
title: Protokolle
---




# :memo: Protokolle (chronologisch)

---



<details>
<summary>31.10.2025</summary>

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
</details>

---

<details>
<summary>25.11.2025</summary>

### Projekt-Demonstration: Aktuelle Features

- Chat-Integration mit KI als Partner implementiert
- Personalisierung hinzugefügt
  - Anpassbare Button-Farben
  - Änderbare Hintergründe
- Support/KI Bot Problem gelöst
  - Chatverlauf wird beim Verlassen gelöscht
  - Individuelle Chat-Sessions für jeden User
- Image Generator integriert
  - Generiert MD-Bilder
  - Aktuell nicht funktionsfähig (Server-Probleme)

### Strukturierung & Dokumentation Anforderungen

- Protokolle müssen regelmäßig im Wiki angelegt werden
- Action Items und Ziele für nächste Meetings definieren
- Zeremonienmeister für Team-Struktur benötigt
- Bewertung erfolgt ganzheitlich, nicht nur nach Features pro Woche
- KI kann 90% der Dokumentationsarbeit übernehmen

### Technische Architektur Details

- Code in Dart geschrieben, LLM-Ansteuerung aus App heraus
- Kein separates Backend in Firebase Cloud
- Bilder werden von externer Website generiert, nicht über API
- Chat-Verlauf temporär, verschwindet beim Verlassen
- Dark Mode in Einstellungen integriert

### Playtest Vorbereitung (12. Dezember)

- Physischer Test an der Uni, 3-Stunden-Slot
- Mindestens 20 User-Tests erforderlich
- Testprotokoll erstellen bis nächsten Freitag
- QR-Code Survey für quantitatives Feedback
- Tests sollen maximal 5 Minuten pro User dauern
- Distribution-Strategie entwickeln
  - APK-Dateien in GitLab verfügbar
  - Google Play Store: 25€ einmalige Gebühr für Team
  - iOS TestFlight möglich über Siamaks Developer Account

### Nächste Schritte & Action Items

- Features einfrieren, Fokus auf Usability
- Build Pipeline für automatische APK-Erstellung einrichten
- Branch-Anzahl reduzieren (aktuell 7 Branches)
- Wiki-Dokumentation vervollständigen
- Grundfunktionen stabilisieren vor Playtest
- Testplan und Survey bis Freitag erstellen
</details>
