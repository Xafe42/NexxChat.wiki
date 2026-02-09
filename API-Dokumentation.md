## API Dokumentation

NexxChat nutzt externe Schnittstellen zur Erweiterung der Kernfunktionalitaet der Anwendung.

### Google Gemini API
- **Endpoint:** `v1beta/models/gemini-2.5-flash`
- **Funktion:** Verarbeitung von `/ai` Commands und Bereitstellung kontextbezogener Antworten direkt im Chat-Stream

### RTC Real-Time Communication
- **Status:** Aktueller Dienst
- **Funktion:** Handhabung von Video- und Audio-Streams sowie Anrufsignalisierung ueber ein Calling-Overlay

### ZegoCloud SDK
- **Status:** Frueher verwendet
- **Dienst:** RTC Real-Time Communication
- **Funktion:** Video- und Audio-Streams sowie Anrufsignalisierung vor der Umstellung auf den aktuellen RTC-Dienst

### Pollinations AI
- **Funktion:** Generierung von KI-Bildern direkt aus dem Chat-Interface heraus

### AI Call Gemini
- **Funktion:** Unterhaltung und Hilfe bei Problemen oder anderen Anliegen

