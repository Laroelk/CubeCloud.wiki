### CubeCloud - Hosting Minecraft Wiki

---

## Spis treści

1. [Jak Połączyć się z Serwerem przez Łącze SFTP](#jak-polaczyc-sie-z-serwerem-przez-lacze-sftp)
2. [Minecraft](#minecraft)
   - [Jak Podpiąć Domenę pod Serwer Minecraft](#jak-podpiac-domene-pod-serwer-minecraft)
   - [Podstawowe Błędy i Ich Rozwiązania](#podstawowe-bledy-i-ich-rozwiazania)
   - [Ustawienie Ikony Serwera](#ustawienie-ikony-serwera)
3. [FiveM](#fivem)
   - [Podstawowe Błędy Serwera FiveM](#podstawowe-bledy-serwera-fivem)
   - [Klucz Licencyjny FiveM](#klucz-licencyjny-fivem)
   - [Klucz Steam WebAPI Key](#klucz-steam-webapi-key)
   - [Ustawienie Endpointów](#ustawienie-endpointow)
   - [Podpięcie Bazy Danych do Serwera FiveM](#podpiecie-bazy-danych-do-serwera-fivem)
   - [Uruchamianie Panelu txAdmin](#uruchamianie-panelu-txadmin)
   - [Konfiguracja Panelu txAdmin](#konfiguracja-panelu-txadmin)
   - [Podpięcie Domeny do Serwera FiveM](#podpiecie-domeny-do-serwera-fivem)
   - [Ustawienie Ikony Serwera FiveM](#ustawienie-ikony-serwera-fivem)

---

## Jak Połączyć się z Serwerem przez Łącze SFTP

Aby połączyć się z serwerem Minecraft CubeCloud przez SFTP, wykonaj następujące kroki:

1. **Pobierz i Zainstaluj Klienta SFTP**: Zalecamy użycie programu FileZilla, WinSCP lub innego klienta SFTP.

2. **Uruchom Klienta SFTP**: Otwórz program, który zainstalowałeś.

3. **Skonfiguruj Nowe Połączenie**:
   - **Host**: wpisz adres SFTP Twojego serwera (np. sftp.cubecloudhosting.com).
   - **Nazwa użytkownika**: wpisz swoją nazwę użytkownika.
   - **Hasło**: wpisz swoje hasło.
   - **Port**: ustaw port na 22.

4. **Połącz się z Serwerem**: Kliknij "Połącz" lub "Login".

5. **Transfer Plików**: Po nawiązaniu połączenia możesz przeciągać i upuszczać pliki pomiędzy swoim komputerem a serwerem.

---

## Minecraft

### Jak Podpiąć Domenę pod Serwer Minecraft

Aby podpiąć domenę pod serwer Minecraft, wykonaj następujące kroki:

1. **Zaloguj się do Panelu Sterowania Domeną**: Przejdź na stronę swojego rejestratora domen i zaloguj się na swoje konto.

2. **Znajdź Ustawienia DNS**: Przejdź do sekcji zarządzania DNS dla swojej domeny.

3. **Dodaj Rekord A**:
   - **Nazwa (Name)**: wpisz nazwę subdomeny, której chcesz użyć (np. `mc` jeśli chcesz, aby Twoi gracze łączyli się przez `mc.twojadomena.com`).
   - **Typ (Type)**: wybierz `A`.
   - **Adres (Address)**: wpisz adres IP swojego serwera Minecraft.

4. **Zapisz Zmiany**: Po dodaniu rekordu A, zapisz zmiany i poczekaj kilka minut na propagację DNS.

5. **Testuj Połączenie**: Otwórz Minecraft i spróbuj połączyć się z serwerem używając nowej subdomeny (np. `mc.twojadomena.com`).

### Podstawowe Błędy i Ich Rozwiązania

#### Błąd: "Can't connect to server"
- **Rozwiązanie**: Sprawdź, czy serwer jest uruchomiony i czy masz poprawny adres IP lub domenę. Upewnij się, że firewall lub antywirus nie blokuje połączenia.

#### Błąd: "Failed to verify username"
- **Rozwiązanie**: Upewnij się, że jesteś połączony z internetem i zalogowany na swoje konto Minecraft. Sprawdź, czy serwer ma włączoną autoryzację online (online-mode=true w pliku `server.properties`).

#### Błąd: "Outdated server/client"
- **Rozwiązanie**: Upewnij się, że zarówno klient Minecraft, jak i serwer mają tę samą wersję gry. Możesz zaktualizować serwer lub zmienić wersję klienta w launcherze Minecraft.

### Ustawienie Ikony Serwera

Aby ustawić ikonę serwera Minecraft, wykonaj następujące kroki:

1. **Przygotuj Plik Ikony**: Stwórz obraz o wymiarach 64x64 pikseli w formacie PNG.

2. **Nazwij Plik**: Nazwij plik `server-icon.png`.

3. **Prześlij Plik na Serwer**:
   - Połącz się z serwerem przez SFTP.
   - Prześlij `server-icon.png` do głównego katalogu serwera Minecraft (tam gdzie znajduje się plik `server.properties`).

4. **Restart Serwera**: Zrestartuj serwer, aby ikonka się załadowała.

Teraz, gdy gracze będą przeglądać listę serwerów, zobaczą Twoją ikonę obok nazwy serwera!

---

## FiveM

### Podstawowe Błędy Serwera FiveM

#### Błąd: "Couldn't load resource"
- **Rozwiązanie**: Sprawdź, czy wszystkie pliki zasobów są prawidłowo umieszczone w katalogu `resources` i czy `server.cfg` zawiera poprawne ścieżki do zasobów.

#### Błąd: "Server license key is invalid"
- **Rozwiązanie**: Upewnij się, że klucz licencyjny FiveM jest poprawnie wpisany w pliku `server.cfg`. Sprawdź, czy klucz nie wygasł.

#### Błąd: "No such command"
- **Rozwiązanie**: Sprawdź, czy wszystkie zasoby i skrypty są poprawnie zainstalowane oraz czy nazwy komend są zgodne z dokumentacją.

### Klucz Licencyjny FiveM

Klucz licencyjny FiveM jest wymagany do uruchomienia serwera. Aby uzyskać klucz licencyjny:

1. **Zaloguj się na stronie FiveM**: Przejdź na [stronę FiveM](https://keymaster.fivem.net) i zaloguj się.

2. **Generowanie Klucza**:
   - Kliknij na "New Key".
   - Wypełnij wymagane pola, w tym nazwę serwera, adres IP oraz inne wymagane informacje.
   - Kliknij "Generate" i skopiuj wygenerowany klucz.

3. **Dodaj Klucz do `server.cfg`**:
   - Otwórz plik `server.cfg`.
   - Dodaj linię `sv_licenseKey your_license_key`, gdzie `your_license_key` to skopiowany klucz.

### Klucz Steam WebAPI Key

Aby zintegrować serwer FiveM ze Steam, potrzebujesz klucza Steam WebAPI Key:

1. **Zaloguj się na stronie Steam**: Przejdź na [stronę Steam API](https://steamcommunity.com/dev/apikey) i zaloguj się na swoje konto.

2. **Wygenerowanie Klucza**:
   - Wypełnij wymagane pola, w tym domenę (możesz wpisać swoją domenę lub adres IP serwera).
   - Kliknij "Register" i skopiuj wygenerowany klucz.

3. **Dodaj Klucz do `server.cfg`**:
   - Otwórz plik `server.cfg`.
   - Dodaj linię `set steam_webApiKey your_webapi_key`, gdzie `your_webapi_key` to skopiowany klucz.

### Ustawienie Endpointów

Endpointy są kluczowe do konfiguracji serwera FiveM. Aby je ustawić:

1. **Otwórz plik `server.cfg`**.

2. **Dodaj Endpointy**:
   - `endpoint_add_tcp "0.0.0.0:30120"`
   - `endpoint_add_udp "0.0.0.0:30120"`

Te linie umożliwią nasłuchiwanie na odpowiednich portach dla połączeń TCP i UDP.

### Podpięcie Bazy Danych do Serwera FiveM

Aby podpiąć bazę danych do serwera FiveM, wykonaj następujące kroki:

1. **Zainstaluj MySQL**: Upewnij się, że masz zainstalowany serwer MySQL lub MariaDB.

