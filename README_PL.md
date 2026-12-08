# WiFi Bluetooth Bridge (Android)

Projekt aplikacji Android dla dwóch telefonów. Telefon 1 uruchamia hotspot Wi-Fi i tryb SERWER, telefon 2 dołącza do hotspotu i wybiera KLIENT. Aplikacja przesyła wiadomości oraz pliki w obie strony przez lokalne połączenie TCP.

## Ważne ograniczenia Androida
- Android 10+ nie pozwala zwykłej aplikacji po cichu włączać hotspotu. Włącz hotspot ręcznie w Ustawieniach telefonu.
- To jest most komunikacyjny podobny w użyciu do Bluetooth, ale nie jest prawdziwym urządzeniem Bluetooth i nie udostępnia profilu Bluetooth innym urządzeniom.
- Automatyczne wykrywanie używa mDNS/NSD. Jeśli hotspot/telefon blokuje wykrywanie albo komunikację między klientami, wpisz adres IP serwera ręcznie (często adres bramy hotspotu, np. 192.168.43.1; zależy od telefonu).
- Aplikacja działa, gdy jest otwarta na ekranie. Na czas transferu nie zamykaj jej i nie pozwalaj telefonowi przejść w głęboki sen.
- Prototyp nie ma jeszcze szyfrowania end-to-end ani wzajemnego uwierzytelniania. Używaj go wyłącznie w zaufanej, własnej sieci hotspot.

## Budowanie APK przez GitHub Actions
1. Utwórz nowe repozytorium na GitHub.
2. Wgraj całą zawartość tego folderu (nie sam folder nadrzędny).
3. Otwórz zakładkę **Actions** i wybierz workflow **Build Android APK**.
4. Po zakończeniu otwórz wykonane zadanie i pobierz artefakt `WiFiBluetoothBridge-debug-apk`.
5. Rozpakuj ZIP i zainstaluj `app-debug.apk` na obu telefonach. Android może poprosić o zgodę na instalację z tej przeglądarki.

Możesz też otworzyć projekt w Android Studio i uruchomić `Build > Build Bundle(s) / APK(s) > Build APK(s)`.
