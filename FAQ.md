**📱 FAQ für NexxChat**

***1. Registrierung & Account***

- Warum erhalte ich keine Bestätigungs-E-Mail?

   - Antwort: Bitte überprüfe deinen Spam-Ordner. Da wir Firebase für die        Authentifizierung nutzen, wird die Mail von einem Standard-Server gesendet, der manchmal fälschlicherweise ausgefiltert wird.

- Kann ich mein Passwort zurücksetzen?

   - Antwort: Ja, klicke im Login-Bereich auf "Passwort vergessen". Du erhältst umgehend einen Link zur Neusetzung.

***2. Anrufe & Video-Chat (ZegoCloud Integration)***

- Warum klingelt mein Handy nicht bei einem eingehenden Anruf?

    - Antwort: Stelle sicher, dass du der App erlaubt hast, Benachrichtigungen zu senden. Prüfe zudem, ob der "Nicht stören"-Modus oder ein Energiesparmodus deines Handys die Hintergrundprozesse blockiert.

- Mein Gegenüber kann mich nicht hören oder sehen.

     - Antwort: NexxChat benötigt Zugriff auf dein Mikrofon und deine Kamera. Du kannst diese Berechtigungen jederzeit in den Systemeinstellungen deines Smartphones unter Apps > NexxChat > Berechtigungen prüfen.

- Der Anruf bricht ständig ab.

     - Antwort: Video-Calls benötigen eine stabile Internetverbindung. Wir empfehlen eine WLAN-Verbindung oder mindestens 4G/LTE für eine flüssige Übertragung.

***3. Nachrichten & Benachrichtigungen (Firebase Cloud Messaging)***

- Ich bekomme keine Chat-Benachrichtigungen.

     - Antwort: Gehe in die App-Einstellungen und stelle sicher, dass Benachrichtigungen aktiviert sind. Da wir den neuen Google V1-Standard für maximale Zuverlässigkeit nutzen, liegt es oft an den Akku-Optimierungseinstellungen deines Android-Geräts (bitte für NexxChat deaktivieren).

- Warum werden Bilder im Chat langsam geladen?

     - Antwort: Bilder werden sicher in der Firebase Cloud gespeichert. Die Ladegeschwindigkeit hängt von deiner aktuellen Verbindung ab. Einmal geladene Bilder werden für einen schnelleren Zugriff auf deinem Gerät zwischengespeichert.

***4. Datenschutz & Sicherheit***

- Wo werden meine Daten gespeichert?

     - Antwort: Wir nutzen Firebase (ein Service von Google) zur sicheren Speicherung deiner Profildaten und Chats. Die Übertragung erfolgt verschlüsselt nach aktuellem Industriestandard.

- Werden meine Anrufe aufgezeichnet?

     - Antwort: Nein. Die Video- und Audiostreams werden über ZegoCloud in Echtzeit übertragen und nicht auf unseren Servern gespeichert