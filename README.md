# Sandwitch_boot_esp

`make` kompiluje źródła z ZIP dla STM32F103VE i tworzy Sandwitch_boot_esp.hex.
`make verify` ponownie kompiluje projekt i porównuje plik HEX.
Wymagane są GNU Make, unzip, arm-none-eabi-gcc (sprawdzony 14.2.1),
binutils oraz newlib-nano. Katalog build jest tymczasowy.

Po wgraniu bootloadera odśwież stronę bez pamięci podręcznej. Do aktualizacji
aplikacji użyj dotychczasowego pliku z nagłówkiem 2048 B i aplikacją 1–446464 B.
HEX bootloadera służy do programowania od 0x08000000, nie do wysyłania przez WWW.

Przeglądarka wysyła po 510 B po potwierdzeniu poprzedniej porcji. Pośrednie
potwierdzenie oznacza odbiór do RAM. Bootloader zapisuje i sprawdza każdą
stronę 2048 B, a końcowy sukces wymaga również zapisu flagi konfiguracji.
Używaj jednego połączenia aktualizacji naraz. Po przerwaniu zacznij od początku.
Dane pola file muszą dotrzeć bez wtrąconych nagłówków +IPD wewnątrz Base64.

Po kompilacji uruchom `python3 tests/upload.py --browser` (cc, Python 3,
Node.js 18+, Playwright i Chromium). Test odczytuje stronę z HEX i symuluje
HTTP i Flash. Na płytce zmierz czas od wyboru pliku do potwierdzenia oraz
porównaj odczyt od 0x0800A000 z aplikacją bez nagłówka przed uruchomieniem.
