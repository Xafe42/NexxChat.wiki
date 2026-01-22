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
<summary>07.11.2025</summary>

### App-Demonstration & UX

- Prototyp-Vorführung: Erste "App" (Tetris) wurde vorgeführt
- App-Darstellung: Apps sollen sowohl im Vollbild als auch minimiert darstellbar sein
- Integration: Erstellung von verbindenden Apps (z.B. ein App-eigener Kalender), der sich mit dem Smartphone-eigenen Kalender aktualisiert
- Tastatur-UX: Die virtuelle Tastatur muss berücksichtigt werden. Das Schreibgefühl soll ähnlich dem von WhatsApp/Telegramm gestaltet werden ("Liebe")

### Technische Aspekte & Performance

- Speicherverwaltung: Untersuchung der Speichernutzung der aktuellen Apps
- Effizienz: Eine effizientere Speicherverwaltung des Chats insgesamt ist erforderlich
- Code-Management (Branches): Die Branches müssen erweitert werden, um zu verhindern, dass 40 verschiedene Commits ohne aussagekräftige Nachricht entstehen

### KI-Funktionalität & Offene Fragen

- KI-Bildgenerierung: Es wurde die Funktion /KiImage? diskutiert (möglicherweise ein Command zur Bildgenerierung)
- Action Item (Andrijan & Nico): Einrichten eines KI-Listeners

### Zukünftige Features & Ausblick

- Customization: Implementierung von customizable Commands (z.B. für Apps)
- Chat-Funktionalität: Hinzufügen von Pin-Messages
- Herausforderung: Klärung, wie ständig laufende Apps dem Nutzer angezeigt werden sollen
</details>

---

<details>
<summary>14.11.2025</summary>

### Aktuelle Fortschritte & Technische Fragen

- Tetris-Prototyp: Die nativen Anfänge der Tetris-App wurden präsentiert
- Chat-Architektur (Firestore/Firebase):
   - Frage nach der Implementierung von mehreren Chats pro Account
   - Clientseitiges Synchronisieren der Chats ist ein weiterer Punkt
- Distribution & Optimierung (Reales Handy):
   - Die App muss für das reale Handy optimiert werden
   - Distributionsfragen müssen geklärt werden: Apple "TestFlight", Google Play Store/Android
   - Siamak soll bei Fragen zur Distribution kontaktiert werden
   - Die Strategie für das Update der App muss definiert werden

### Organisation & Team-Transparenz

- Setup/Organisation: Soll umstrukturiert und transparenter gemacht werden
- Team-Struktur: Klärung, wie das Team zusammengestellt ist
- Kontribution: Bereitstellung von Informationen, wie man kontributieren kann

### Zukünftige Features & Fokussierung

- Features einfrieren: Es sollen keine NEUEN Apps mehr hinzugefügt werden. Der Fokus liegt nun auf der Qualitätssteigerung und Usability
- Geplante allgemeine Features:

    - Allgemeine Settings implementieren
    - Möglichkeit für mehrere Chaträume
- Spezifische KI/Chat-Features:

    -  Eventplaner: Soll einen eigenen Chat bekommen
    - Überlegung, die AI als eigene Entität im Chat darzustellen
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

---

<details>
<summary>05.12.2025</summary>

### Playtest-Vorbereitung und Durchführung
- Testgeräte: Die Playtester werden voraussichtlich unsere eigenen Android-Geräte für den Test nutzen.

- Test-Aktivität: Die primäre Aktivität wird das Chatten sein, entweder mit anderen Playtestern oder im Notfall mit Teammitgliedern.

### Feedback-Erfassung:

- Die Weiterempfehlungswahrscheinlichkeit soll über einen NPS-Score (Net Promoter Score) ermittelt werden.

- Google Forms soll für weitere nützliche Fragen eingesetzt werden.

- Wichtig: Die Fragen in den Formularen müssen klar und nützlich formuliert werden.

### Dokumentation vor Ort:

- Laptops müssen zum Playtest mitgenommen werden.

- Es müssen Notizen darüber gemacht werden, was gut und was schief läuft.

- Die gesammelten Daten müssen ausgewertet werden.

### Präsentierte und Neue Features

Im Rahmen des Treffens wurden folgende Features vorgestellt oder diskutiert:

- Videochat

- Datenschutzerklärung

- Allgemeine Einstellungen

- KI-Image-Erstellung

- Private Chats

- Technologie: Einsatz von Zego-Cloud für den Videochat.

### Rechtliche Aspekte (Datenschutz)

- Anforderung: Klärung, was realistisch für den Datenschutz getan werden muss, um die App später zu veröffentlichen.

- Status: Es wurde festgestellt, dass es keine Hürden nach dem sogenannten "Greenlighting" (der Genehmigung) durch den App Store/Play Store gibt.
</details>

---

<details>
<summary>22.12.2025</summary>

## Auswertung Playtest

* In Announcements Auswertung angucken
* Screenshots hinterlegen - Dokument erstellen oder in Wiki + Mit Google Sheets Tabelle verbinden
* Next Steps aufschreiben
* Retry Einbinden bei Support Bot etc. danach Fehlermeldung
* Usability verbessern (Upload Bilder/Spinner)
* Crashlytics angucken in Firebase
* Grundgerüst verbessern
* Chatraum bei Endpräsentation erstellen für Feedback (Exceptions in Crashlytics)
* Benachrichtigung implementieren
* Refactoring/ Code verschönern aufräumen
* Scroll to Button (nicht nach ganz unten/ Archivierte Chats)
* Wie hat sich die App Entwickelt/ Welche Probleme gab es

</details>

---

<details>
<summary>09.01.2026</summary>

## Zusammenfassung

- Die Ergebnisse des **Playtests** wurden ausgewertet und neue geplante Features vorgestellt.
- Die **GitLab-Wiki-Dokumentation** soll grundlegend überarbeitet und erweitert werden.
  - Integration der Playtest-Auswertung
  - Erklärung bereits vorhandener Funktionen und deren Nutzung
  - Beschreibung, wie neue **Mini-Apps** erstellt und eingebunden werden
  - Dokumentation wichtiger **architektonischer** und **Design-Entscheidungen**

---

## Next Steps

- Verbesserung der Benutzeroberfläche durch:
  - Ergänzung von **Piktogrammen**
  - Einführung eines **„Hidden Chats“-Buttons**
  - Vereinheitlichung des **UI-Designs**
- **Refactoring** des Codes und Durchführung von **Qualitätssicherung**
- Erweiterung und Pflege der **technischen Dokumentation**

---

## Zukunft der App nach dem 13.02.2026

- Migration des Projekts von **GitLab nach GitHub** (z. B. für Bewerbungszwecke)
- Veröffentlichung als **Open-Source-Projekt** zur Weiterentwicklung durch Dritte
- Alternativ: **Beendigung des Projekts**

</details>

---

<details>
<summary>16.01.2026</summary>

## Projektorganisation & Aktueller Stand

- Status Code-Entwicklung: Aktuelle Ergebnisse wurden präsentiert; Fokus verschiebt sich nun Richtung Dokumentation und Finalisierung
- Tooling: Einsatz von Granola AI zur effizienten Protokollierung von Meetings
- Administrative Aufgabe nach Präsentation: Die Notenaufteilung wird teamintern innerhalb von 24 Stunden festgelegt und an Siamak kommuniziert

## Dokumentation & Wiki

- Aufteilung: Die Dokumentation wurde in 5 Kernbereiche unterteilt
- Inhaltliche Schwerpunkte:
    - Auflistung aller externen Dienste und Klärung der Lizenzen
    - Developer Setup: JDK 17 als Voraussetzung festgeschrieben
    - User Dokumentation: Anleitungen und Funktionserklärungen für Endnutzer
    - Architektur: Fokus auf das Datenmodell und die Systemstruktur ("Architektur ist wichtig")
- Wiki-Optimierung: * Erstellung einer klaren Wiki-Struktur inklusive Inhaltsverzeichnis für schnellen Zugriff (Zielgruppe: Siamak)
    - Integration der Playtest-Auswertung (PDF inkl. Bildmaterial) in das Wiki

## Infrastruktur & Repository-Migration

- Umzug nach GitHub: Da das GitLab-Repository zeitnah gelöscht wird, erfolgt eine Migration zu einer gemeinsamen GitHub-Organisation
    - Vorteil: Zentraler Zugriff für alle Teilnehmer, Vermeidung von Redundanz
    - Vorgehen: Repository in das Wiki clonen, Markdown-Dateien für den Export vorbereiten
    
- Security: Sicherung und Auslagerung der Secret Keys (nicht im Repository einchecken)
- Metriken: Auswertung der Gitlab-Commits und Statistiken für die finale Bewertung

## Nächste Schritte (Abschlussphase)

- Wiki-Finalisierung: Struktur aufbauen und Inhalte gemäß der 5 Bereiche einpflegen
- Migration abschließen: GitHub-Organisation aufsetzen und Code sowie Secrets sicher übertragen
- Präsentationsvorbereitung: Erstellung der Abschlusspräsentation
- Deadline: Notenverteilung innerhalb der nächsten 24 Stunden finalisieren

</details>