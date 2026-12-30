# DeskToy · Frank Desk

Publiczne wydania firmware i animacje Lottie dla Frank Desk z ESP32-S3 i okrągłym wyświetlaczem GC9A01 240 × 240.

## Aktualizacja przez Wi-Fi

1. W tej samej sieci Wi-Fi otwórz panel urządzenia pod adresem `http://desk-XXXX.local`. Zastąp XXXX czterema ostatnimi znakami adresu MAC bez dwukropka.
2. Wybierz **Pokaż PIN na Franku** i wpisz cztery cyfry z wyświetlacza.
3. Od wersji 0.8.0 wybierz **Aktualizacja firmware → Sprawdź aktualizacje**. Jeśli jest dostępna nowsza wersja, wybierz **Zainstaluj**. Pozostaw otwartą stronę i włączone zasilanie.
4. Porównaj oba wiersze skrótu na ekranie i w panelu. Jeśli są identyczne, w ciągu minuty przytrzymaj ekran pionowo, obróć go jak kierownicę o ćwierć obrotu i po pojawieniu się zielonego paska wróć do pionu. Jeśli skróty są różne, zaczekaj na anulowanie.
5. Po restarcie odśwież panel i sprawdź wersję.

## Pliki

- [Aktualna wersja](firmware/latest.json) zawiera numer wersji, rozmiar i skrót obrazu ESP-IDF.
- [Pobierz Frank-Desk.bin](https://raw.githubusercontent.com/sasiela/desktoy/main/firmware/Frank-Desk.bin) do ręcznej aktualizacji w panelu. To obraz aplikacji OTA dla zgodnego urządzenia z zainstalowanym Frank Desk. Nie zawiera bootloadera ani tablicy partycji.
- [SHA256SUMS](firmware/SHA256SUMS) pozwala sprawdzić cały pobrany plik. Skrót w panelu dotyczy obrazu bez końcowych 32 bajtów.
- [Biblioteka Lottie](animations) zawiera dziewięć min, dwie animacje Wi-Fi i animację przesyłania. Pliki JSON są przeznaczone do importera animacji. W oknie aktualizacji firmware wybieraj wyłącznie plik BIN.

Panel działa przez HTTP. Korzystaj z zaufanej sieci lokalnej. Do sprawdzenia aktualizacji nie potrzeba konta GitHub ani tokenu.
