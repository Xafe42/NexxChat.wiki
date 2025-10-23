## Tech-Stack (Definiert)

Der folgende Technologie-Stack wurde gewählt, um die Realtime- und Mobile-First-Anforderungen des Projekts NexxChat optimal zu erfüllen:

| Komponente | Technologie | Anmerkung |
| :--- | :--- | :--- |
| **Frontend (Mobile/Web)** | **React Native** (Android priorisiert) | Für die plattformübergreifende Entwicklung der mobilen Applikation. |
| **Backend (Logik)** | **Node.js & Express** | Für die Implementierung spezifischer REST-APIs (z.B. für die MensaApp oder KI-Schnittstellen). |
| **Datenbank & Realtime** | **Firebase** (Firestore / Realtime DB) | Backend-as-a-Service (BaaS) für Realtime-Synchronisation, Authentifizierung und Hosting. |
| **Realtime-Layer** | **Firebase Realtime-Synchronisation** | Wird direkt über das Firebase SDK gelöst. Separate WebSockets (z.B. Socket.IO) sind somit für den Kern-Chat i.d.R. nicht notwendig. |
| **Versionsverwaltung** | **GitLab** (der Hochschule) | Zentrales Tool für Code-Verwaltung, Issues und Boards. |