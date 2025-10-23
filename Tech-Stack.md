## Tech-Stack (Definiert) 🛠️

Der folgende Technologie-Stack wurde für NexxChat gewählt, um die Realtime- und Mobile-First-Anforderungen optimal zu erfüllen.

| Komponente | Technologie | Anmerkung |
| :--- | :--- | :--- |
| **Frontend (Mobile/Web)** | **React Native** (Android priorisiert) | Cross-Plattform-Entwicklung mit JavaScript/TypeScript. |
| **Backend (Logik)** | **Node.js & Express** | Für die Implementierung spezifischer REST-APIs (z.B. für die MensaApp oder KI-Schnittstellen). |
| **Datenbank & Realtime** | **Firebase** (Firestore / Realtime DB) | Backend-as-a-Service (BaaS) für Realtime-Synchronisation, Authentifizierung und Hosting. |
| **Realtime-Layer** | **Firebase Realtime-Synchronisation** | Wird direkt über das Firebase SDK gelöst und ersetzt traditionelle WebSockets im Kern-Chat. |
| **Versionsverwaltung** | **GitLab** (der Hochschule) | Zentrales Tool für Code-Verwaltung, Issues und Boards. |
| **Entwicklungsumgebung** | **Visual Studio Code** (VS Code) | Der primäre Code-Editor für Frontend (React Native) und Backend (Node.js). |
| **Emulation / Debugging** | **Android Studio** | Notwendig für den Android-Emulator und tiefgreifendes Debugging der React Native App. |

---

## Tech-Stack Alternativen (Pro & Contra)

### 1. Frontend: React Native vs. Flutter

| Technologie | Pro (Vorteile) 👍 | Contra (Nachteile) 👎 |
| :--- | :--- | :--- |
| **React Native** (Gewählt) | **Vertraute Sprache (JavaScript/TypeScript)**, große Community und etablierte Tools. | Kann Performance-Probleme bei sehr komplexen Animationen haben; Brücken zum nativen Code sind komplexer. |
| **Flutter** (Alternative) | **Single-Codebase** und **konsistentes UI** auf allen Plattformen (hohe Geschwindigkeit, Hot Reload). Nutzt die moderne Sprache **Dart**. | Benötigt das Erlernen einer **neuen Sprache (Dart)**; kleinere Community und Ökosystem im Vergleich zu React Native. |

### 2. Datenbank: Firebase vs. MongoDB

| Technologie | Pro (Vorteile) 👍 | Contra (Nachteile) 👎 |
| :--- | :--- | :--- |
| **Firebase** (Gewählt) | **Eingebaute Realtime-Fähigkeit** (ideal für Chat); **Integrierte Services** (Auth, Storage) minimieren den Setup-Aufwand. | **Vendor Lock-in** an Google; Kann bei hohem Traffic/komplexen Queries teurer und unflexibler sein. |
| **MongoDB + Socket.IO** (Alternative) | **Volle Kontrolle** über den Server; **Mächtigere Query-Fähigkeiten** für flexible/komplexe Datenstrukturen. | **Hoher Implementierungsaufwand** für die Realtime-Fähigkeit (Socket.IO muss manuell aufgesetzt werden). |

### 3. Backend-Framework: Express vs. NestJS

| Technologie | Pro (Vorteile) 👍 | Contra (Nachteile) 👎 |
| :--- | :--- | :--- |
| **Express** (Gewählt) | **Minimalistisch** und flexibel; Standard in der Node.js-Welt; **Sehr schnell** für einfache API-Endpunkte. | Fehlende Struktur bei großen Projekten; Erfordert mehr manuelle Konfiguration (Middleware, Routing). |
| **NestJS** (Alternative) | **Strukturiert** (Modular, nach Angular-Vorbild); Forciert **TypeScript** und ist skalierbarer für Microservices. | **Höhere Komplexität** und steilere Lernkurve für den Start. |