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
| **Entwicklungsumgebung**        | **Visual Studio Code**                                      | Primäre Entwicklungsumgebungen für Flutter.                                     |
| **Emulation / Debugging**       | **Android Studio Emulator**                                                         | Zum Testen, Profilen und Debuggen.                                              |
| **Kommunikation**       | **FCM, WebRTC **                                                         | Notification , Video Audio Call.
