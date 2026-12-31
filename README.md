# DeskToy · Frank Desk

Publiczne wydania firmware i animacje Lottie dla Frank Desk z ESP32-S3 i okrągłym wyświetlaczem GC9A01 240 × 240.

## DeskToy Studio 2.0.0

| Wersja | Zmiana |
| --- | --- |
| 1.1.2 | Układ 16 MB i kontrola pojemności docelowego slotu OTA |
| 1.2.0 | Flip Retro, Nixie, Matrix, Orbit, zegar binarny i rotacja tarcz |
| 1.3.0 | Ziewanie, kichanie, czkawka, zawroty głowy i spokojniejsza noc |
| 1.4.0 | Historia ostatnich odczytów MQTT, kanał n8n i automatyzacje domowe |
| 1.5.0 | Klepsydra, lampa lawa, akwarium, śnieżna kula i płynny metal |
| 2.0.0 | Edytor min i grafiki zegara, eksport JSON, podgląd ekranu i wyszukiwanie urządzeń |

Obraz 2.0.0 mieści się również w starym slocie. Można go zainstalować przez panel WWW i po restarcie odświeżyć stronę. **Samo OTA nie zmienia tablicy partycji.** Zakładka OTA pokazuje wykryty rozmiar slotu. Po migracji przez USB dostępne są dwa sloty po 6 MiB, a pierwsze 4 MiB zawierają m.in. zachowane aplikacje, ustawienia i animacje. Plik aplikacji nie jest pełnym obrazem pamięci.

- **Tarcze** pozwalają wybrać pojedynczą tarczę lub zaznaczyć zestaw w sekcji Automatyczna rotacja. Tarcza zmienia się przy kolejnym pokazie i co 15 sekund ciągłego wyświetlania. Odznacz wszystkie pozycje, aby wrócić do pojedynczej tarczy. Kliknij **Zapisz tarczę i reakcje**. Podgląd pobiera jedną klatkę. Zegar binarny pokazuje od góry godziny, minuty i sekundy. Wagi kolumn od lewej wynoszą 32, 16, 8, 4, 2 i 1.
- **Studio** pozwala narysować minę lub animowany znak nad godziną i datą. Wybierz kolor, grubość, ruch i rodzaj projektu. Pobierz JSON lub wybierz **Podgląd w Store**. Sprawdź miejsce zapisu i potwierdź instalację. Dla projektu zegara wybierz następnie tarczę **Studio**. Przywrócenie miny jest możliwe przez Store. Rysunki mają limit 768 B na klatkę. Podgląd na żywo pobiera kolejne klatki w odstępach co najmniej 750 ms. Przełączenie zakładki zatrzymuje podgląd. Bonjour otwiera znalezione urządzenia w osobnych panelach z oddzielnym logowaniem.
- **Gry** obejmują dziesięć trybów. Do odwrócenia klepsydry obróć urządzenie w pionie o pół obrotu. Potrząśnięcie wzbudza śnieg. Pozostałe efekty reagują na przechył.
- **MQTT** pokazuje ostatnią wiadomość i jej wiek po kliknięciu **Odśwież kanały**. Wyślij np. z węzła MQTT w n8n tekst `BACKUP OK` na `desktoy/desk-XXXX/in/n8n`. Zastąp nazwę urządzenia i wyłącz retain. Nie wysyłaj danych prywatnych. Kanały do integracji opisano niżej. Konfiguracja brokera i wybór źródeł zdarzeń należą do właściciela urządzenia.

![Tarcze i efekty ruchu](docs/studio.png)

*Podgląd z kodu firmware na przykładowych danych.*

## Czas wyświetlania zegara w wersji 1.1.1

W zakładce **Wygląd** w sekcji **Zegar** wybierz, jak często ma się pojawiać godzina. Suwakiem **Czas wyświetlania zegara** ustaw od 1 do 59 sekund i kliknij **Zapisz**. Domyślna wartość to 5 sekund. Ustawienie dotyczy wszystkich tarcz, również pierwszego pokazu po synchronizacji czasu. W trybach **Nigdy** i **Zawsze** suwak jest ukryty. Ręczny podgląd w zakładce **Tarcze** trwa nadal 7 sekund.

## Flip Clock w wersji 1.1.0

1. Otwórz **Tarcze**, wybierz **Flip Clock** i kliknij **Zapisz tarczę i reakcje**.
2. Po synchronizacji czasu wybierz **Pokaż na 7 s**. Klapki przewracają się przy wejściu na tarczę i przy zmianie minuty.
3. Jeżeli zegar ma pozostać na ekranie, w zakładce **Wygląd** ustaw **Pokazuj godzinę → Zawsze** i kliknij **Zapisz**. Aby wrócić do oczu między wskazaniami, wybierz np. **Co minutę**.

Wszystkie pięć tarcz pokazuje pełną datę w formacie DD.MM.RRRR. Flip Clock pokazuje również dzień tygodnia i opcjonalną temperaturę. Wybranie miasta zachowuje ustawioną tarczę. Panel WWW jest przesyłany w formacie gzip.

![Zmiana godziny na tarczy Flip Clock](docs/flip.png)

![Tarcze, pogoda, Pomodoro i gry](docs/preview.png)

*Podgląd z kodu firmware na przykładowych danych.*

## Aktualizacja przez Wi-Fi

1. W tej samej sieci Wi-Fi otwórz panel urządzenia pod adresem `http://desk-XXXX.local`. Zastąp XXXX czterema ostatnimi znakami adresu MAC bez dwukropka.
2. Wybierz **Pokaż PIN na Franku** i wpisz cztery cyfry z wyświetlacza.
3. Od wersji 1.0.0 otwórz zakładkę **OTA**, a w wersjach 0.8.x sekcję **Aktualizacja firmware**. Wybierz **Sprawdź aktualizacje**. Jeśli jest dostępna nowsza wersja, wybierz **Zainstaluj**. Pozostaw otwartą stronę i włączone zasilanie.
4. Porównaj oba wiersze skrótu na ekranie i w panelu. Jeśli są identyczne, w ciągu minuty przytrzymaj ekran pionowo, obróć go jak kierownicę o ćwierć obrotu i po pojawieniu się zielonego paska wróć do pionu. Jeśli skróty są różne, zaczekaj na anulowanie.
5. Po restarcie odśwież panel i sprawdź wersję.

## Frank Desk 1.0.0

Z wersji 0.8.2 można przejść bezpośrednio do 1.0.0. Po restarcie odśwież panel i zaloguj się ponownie. Wydanie zachowuje dotychczasowe ustawienia ekranu, Wi-Fi i sloty animacji. Nie wymaga zmiany partycji.

| Etap | Funkcje |
| --- | --- |
| 0.9.0 | Cztery tarcze, data, animacje pogody, Pomodoro |
| 0.10.0 | Kołysanie, reakcje na przechył, odwrócenie i sen |
| 0.11.0 | DeskToy Store, podgląd, import i instalacja Lottie |
| 0.12.0 | MQTT i Home Assistant Discovery |
| 0.13.0 | Labirynt, poziomica, łapanie gwiazd, woda i 30 kulek |
| 1.0.0 | Panel z zakładkami, motywy, wyszukiwanie miasta i bufor animacji w PSRAM |

### Pierwsze ustawienia

- **Wygląd** zawiera gotowe motywy koloru, jasności i dynamiki. Przetestuj zmiany przez 15 s i wybierz **Zapisz**. Odstęp wyświetlania zegara i godziny trybu nocnego ustawia się w tej samej zakładce.
- **Tarcze** pozwalają wybrać styl zegara, osobowość i pogodę. Zapisz te ustawienia osobno. Po synchronizacji czasu wybierz **Pokaż na 7 s**. Pomodoro działa również poza siecią po uruchomieniu, do restartu lub ręcznego zakończenia.
- Pogoda jest domyślnie wyłączona. Wyszukanie miasta przekazuje nazwę do [Open-Meteo](https://open-meteo.com/). Po włączeniu pogody Frank pobiera dane dla wybranych współrzędnych przez HTTPS co 15 minut. Po błędzie ponawia próbę po 5 minutach. Odczyty starsze niż godzinę znikają. Tarcza cyfrowa pokazuje ikonę i temperaturę, analogowa i Flip Clock temperaturę, a klasyczna i bursztynowa pozostają bez pogody. Źródło danych pogodowych i geokodowania [Open-Meteo](https://open-meteo.com/) oraz [GeoNames](https://www.geonames.org/).
- **Osobowość** działa w trybie automatycznym. Kołysanie wykrywa akcelerometr. Przytrzymaj Franka pionowo po uruchomieniu, aby ustalić kierunek. Nocą zasypia po 15 sekundach bez ruchu, w dzień po 75 sekundach. Delikatny ruch go budzi.
- **Store** pobiera animację z biblioteki lub otwiera JSON lokalnie. Podgląd nie zmienia urządzenia. Wybierz miejsce zapisu i potwierdź zastąpienie. Przywracanie oryginału polega na ponownej instalacji animacji z biblioteki. Importer obsługuje podzbiór Lottie z warstwami kształtów 2D, jednolitym obrysem, okręgami i transformacjami. Limit wynosi 2 MB JSON, 200 klatek, 25 kl./s i 32 KiB po konwersji. Animacje pozostają w pamięci po aktualizacji firmware.
- **Gry** uruchamia się przyciskiem, trzymając ekran do góry. Przechylenie steruje ruchem. Gry kończą minutnik i wracają do oczu po 3 minutach. W razie potrzeby odwróć kierunek w zakładce Tarcze. Poziomica jest orientacyjna, a woda to symulacja powierzchni cieczy.

### Home Assistant i MQTT

Połączenie jest opcjonalne. Podaj adres własnego brokera, port i osobne dane dostępu. Przy każdej zmianie wpisz login i hasło ponownie. Pusty host wyłącza połączenie i usuwa zapisane dane brokera. Panel działa po HTTP w sieci lokalnej. Hasło jest przechowywane w pamięci NVS urządzenia. Dla TLS użyj nazwy DNS i certyfikatu z publicznym, zaufanym łańcuchem. Bez TLS komunikacja MQTT jest jawna. Nie wystawiaj panelu ani portu OTA do internetu.

Po włączeniu integracji MQTT w Home Assistant urządzenie ogłasza przez Discovery wybór miny i siłę sygnału Wi-Fi. W poniższych tematach zastąp `desk-XXXX` nazwą z panelu. Wysyłaj wiadomości bez flagi retain.

| Temat | Treść |
| --- | --- |
| `desktoy/desk-XXXX/in/face` | Auto, Idle, Happy, Sleepy, Love, Dizzy, Angry, Laugh, Curious lub Surprise |
| `desktoy/desk-XXXX/in/notify` | Krótki tekst, np. HELLO |
| `desktoy/desk-XXXX/in/inside` i `outside` | Temperatura, np. 23 C |
| `desktoy/desk-XXXX/in/frigate` i `gate` | Wykrycie osoby lub stan bramy |
| `desktoy/desk-XXXX/in/proxmox` i `adsb` | Status serwera lub liczba samolotów |

Przykład akcji do dodania w automatyzacji Home Assistant po wybraniu wyzwalacza.

```yaml
action: mqtt.publish
data:
  topic: desktoy/desk-XXXX/in/gate
  payload: OTWARTA
  retain: false
```

Powiadomienia trwają 6,5 s. Stosuj do 32 znaków ASCII bez polskich liter. Wybór miny przez MQTT działa do restartu, ponownej konfiguracji brokera lub zapisu wyglądu w panelu. Dane z kamer, czujników i serwerów wymagają własnych automatyzacji wysyłających komunikaty.

## Pliki

- [Aktualna wersja](firmware/latest.json) zawiera numer wersji, rozmiar i skrót obrazu ESP-IDF.
- [Pobierz Frank-Desk.bin](https://raw.githubusercontent.com/sasiela/desktoy/main/firmware/Frank-Desk.bin) do ręcznej aktualizacji w panelu. To obraz aplikacji OTA dla zgodnego urządzenia z zainstalowanym Frank Desk. Nie zawiera bootloadera ani tablicy partycji.
- [SHA256SUMS](firmware/SHA256SUMS) pozwala sprawdzić cały pobrany plik. Skrót w panelu dotyczy obrazu bez końcowych 32 bajtów.
- [Biblioteka Lottie](animations) zawiera dziewięć min, dwie animacje Wi-Fi i animację przesyłania. Pliki JSON są przeznaczone do importera animacji. W oknie aktualizacji firmware wybieraj wyłącznie plik BIN.

Panel działa przez HTTP. Korzystaj z zaufanej sieci lokalnej. Do sprawdzenia aktualizacji nie potrzeba konta GitHub ani tokenu.
