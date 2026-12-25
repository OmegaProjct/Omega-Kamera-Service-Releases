# Omega Kamera Service – Releases

Windows-10-Kamera-Verteilungsdienst. Öffnet eine physische Webcam genau einmal und gibt das Bild gleichzeitig an mehrere Desktop-Programme weiter (ohne Effekte, ohne Telemetrie, ohne Cloud).

Dieses Repository enthält ausschließlich die fertigen Windows-Installer und SHA-256-Prüfsummen für den In-App-Updater. Der Quellcode liegt privat in `OmegaProjct/Omega-Kamera-Service`.

## Was es macht
- **Einmaliger Kamerazugriff:** Liest reale Kamera-Modi (`NV12`, `YUY2`, `RGB32`, `MJPG`) über Windows Media Foundation.
- **Zwei virtuelle Ausgänge:** Stellt `Omega Kamera 1` und `Omega Kamera 2` als normale DirectShow-Kameras (64-Bit & 32-Bit) bereit.
- **Gleichzeitige Nutzung:** Mehrere Programme (z. B. Discord, NVIDIA Broadcast, OBS, Browser) können denselben Ausgang parallel lesen.
- **Kein stilles Standbild:** Bei Pause oder getrennter Kamera wird ein klares Statusbild statt eines eingefrorenen Altbilds gesendet.
- **Tray-Betrieb:** Läuft neben der Uhr, optionaler Autostart, Admin-Rechte nur kurzzeitig zum Registrieren oder Entfernen.
- **Geprüfte Updates:** In-App-Updater lädt neue Installer per HTTPS und blockiert Dateien ohne passende SHA-256-Prüfsumme.

## Verwendung
1. Aktuellen Installer unter [Releases](https://github.com/OmegaProjct/Omega-Kamera-Service-Releases/releases/latest) herunterladen und installieren.
2. App starten, einmalig auf **Registrieren (Admin)** klicken.
3. Physische Kamera wählen und **Verteilung starten**.
4. In den gewünschten Programmen **Omega Kamera 1** oder **Omega Kamera 2** auswählen (falls ein Programm schon lief, einmal neu starten).

## Entfernen (z. B. beim Umstieg auf Windows 11)
In der App auf **Entfernen / Deregistrieren** klicken, App beenden und über Windows-Einstellungen deinstallieren.

## Bekannte Grenze
Unter Windows 10 funktionieren klassische Desktop-Programme. Geschützte Windows-Store-/UWP-Apps können virtuelle DirectShow-Kameras ablehnen.

## Lizenz
MIT — Omega Projects.