### Repository klonen

```bash
git clone <repo-url>
cd nexxchat


⸻

Dependencies installieren

flutter pub get


⸻

Firebase konfigurieren

Folgende Dateien hinzufügen:
	•	google-services.json (Android)
	•	GoogleService-Info.plist (iOS)

Diese Dateien stammen aus der Firebase Console.

⸻

Cloud Functions installieren

cd functions
npm install


⸻

App starten

flutter clean
flutter pub get
flutter run

Die App sollte nun lokal laufen.
