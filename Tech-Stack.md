| Komponente                      | Technologie                                                                         | Anmerkung                                                                       |
| :------------------------------ | :---------------------------------------------------------------------------------- | :------------------------------------------------------------------------------ |
| **Frontend (Mobile/Web)**       | **Flutter**                                                                         | Single-Codebase für Android, iOS und Web; hohe Performance und konsistentes UI. |
| **Programmiersprache**          | **Dart**                                                                            | Moderne, performante Sprache, optimal für Flutter.                              |
| **Backend (Logik)**             | **Kein dediziertes Backend** – Logik erfolgt **clientseitig** in Flutter + Firebase | Keine Serververwaltung; niedriger Wartungsaufwand.                              |
| **Datenbank & Realtime**        | **Firebase Firestore**                                                              | Dokumentenbasierte NoSQL-Datenbank mit nativer Realtime-Synchronisation.        |
| **Realtime-Layer**              | **Firebase SDK Listener** (Firestore / Realtime DB)                                 | Direkt im Client implementiert; ersetzt WebSockets vollständig.                 |
| **Authentifizierung**           | **Firebase Authentication**                                                         | E-Mail/Passwort, Google, Apple, anonyme Sessions u. a.                          |
| **Medien-Speicher**             | **Firebase Storage**                                                                | Speicherung von Bildern, generierten Dateien, Uploads usw.                      |
| **KI: Bildgenerierung**         | **Pollination AI**                                                                  | Für Avatare, Sticker, Bildgenerierung innerhalb der App.                        |
| **KI: Support Bot / Assistant** | **Google Gemini API**                                                               | Intelligente Antworten, Chatbot, Moderation, Wissenssuche.                      |
| **Versionsverwaltung**          | **GitLab** (Hochschule)                                                             | Code-Verwaltung, CI/CD Pipelines, Boards.                                       |
| **Entwicklungsumgebung**        | **Android Studio** oder **Visual Studio Code**                                      | Primäre Entwicklungsumgebungen für Flutter.                                     |
| **Emulation / Debugging**       | **Android Studio Emulator**                                                         | Zum Testen, Profilen und Debuggen.                                              |

---

## Tech-Stack Alternativen (Pro & Contra)

### 1. Frontend: React Native vs. Flutter

| Technologie | Pro (Vorteile) 👍 | Contra (Nachteile) 👎 |
| :--- | :--- | :--- |
| **React Native** (Gewählt) | **Vertraute Sprache (JavaScript/TypeScript)**, große Community und etablierte Tools. | Kann Performance-Probleme bei sehr komplexen Animationen haben; Brücken zum nativen Code sind komplexer. |
| **Flutter** | **Single-Codebase** und **konsistentes UI** auf allen Plattformen (hohe Geschwindigkeit, Hot Reload). Nutzt die moderne Sprache **Dart**. | Benötigt das Erlernen einer **neuen Sprache (Dart)**; kleinere Community und Ökosystem im Vergleich zu React Native. |

### 2. Datenbank: Firebase vs. MongoDB

| Technologie | Pro (Vorteile) 👍 | Contra (Nachteile) 👎 |
| :--- | :--- | :--- |
| **Firebase** (Gewählt) | **Eingebaute Realtime-Fähigkeit** (ideal für Chat); **Integrierte Services** (Auth, Storage) minimieren den Setup-Aufwand. | **Vendor Lock-in** an Google; Kann bei hohem Traffic/komplexen Queries teurer und unflexibler sein. |
| **MongoDB + Socket.IO**  | **Volle Kontrolle** über den Server; **Mächtigere Query-Fähigkeiten** für flexible/komplexe Datenstrukturen. | **Hoher Implementierungsaufwand** für die Realtime-Fähigkeit (Socket.IO muss manuell aufgesetzt werden). |

### 3. Backend-Framework: Express vs. NestJS

| Technologie | Pro (Vorteile) 👍 | Contra (Nachteile) 👎 |
| :--- | :--- | :--- |
| **Express** (Gewählt) | **Minimalistisch** und flexibel; Standard in der Node.js-Welt; **Sehr schnell** für einfache API-Endpunkte. | Fehlende Struktur bei großen Projekten; Erfordert mehr manuelle Konfiguration (Middleware, Routing). |
| **NestJS** | **Strukturiert** (Modular, nach Angular-Vorbild); Forciert **TypeScript** und ist skalierbarer für Microservices. | **Höhere Komplexität** und steilere Lernkurve für den Start. |