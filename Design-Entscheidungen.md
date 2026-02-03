### State Management
- **Ansatz:** Einsatz von `ValueNotifier` und `ValueListenableBuilder`
- **Begruendung:** Geringe Performance-Last und keine Notwendigkeit fuer umfangreiche State-Management-Bibliotheken bei diesem Projektumfang

### Dark Mode
- **Ansatz:** Implementierung eines globalen `themeNotifier`
- **Begruendung:** Ermoeglicht den Wechsel des gesamten App-Styles auf `MaterialApp` Ebene ueber einen zentralen Schalter