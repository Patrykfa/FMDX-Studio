# FMDX Studio 0.6 beta 1. Instrukcja użytkownika

W FMDX Studio słuchasz stacji odbieranych przez tuner podłączony do internetu. O tym, co usłyszysz, decydują położenie odbiornika, jego antena i warunki propagacji. W programie możesz korzystać z dwóch rodzajów odbiorników.

- **FM-DX** udostępnia wspólny tuner. Na UKF możesz czytać RDS, znaleźć częstotliwości alternatywne i zapisać stację w dzienniku.
- **KiwiSDR** przydziela osobny kanał. Możesz słuchać m.in. stacji AM, łączności SSB oraz transmisji cyfrowych DRM i HD Radio na AM.

W pomocy pod **F1** naciśnij cyfrę od **1** do **9**, aby przejść do rozdziału. **Ctrl+Home** wraca do spisu treści, a **Esc** zamyka pomoc. W pliku `instrukcja.html` możesz przechodzić po nagłówkach i odsyłaczach czytnikiem ekranu.

**Spis treści**

- [1. Pierwszy odsłuch](#1-pierwszy-odsłuch)
- [2. Klawiatura, mowa i brajl](#2-klawiatura-mowa-i-brajl)
- [3. Wybór serwera i powrót do stacji](#3-wybór-serwera-i-powrót-do-stacji)
- [4. FM-DX od strojenia do zapisu stacji](#4-fm-dx-od-strojenia-do-zapisu-stacji)
- [5. KiwiSDR i odbiór fal krótkich](#5-kiwisdr-i-odbiór-fal-krótkich)
- [6. Cyfrowe radio DRM](#6-cyfrowe-radio-drm)
- [7. Nagrywanie i ustawienia dźwięku](#7-nagrywanie-i-ustawienia-dźwięku)
- [8. Rozwiązywanie problemów](#8-rozwiązywanie-problemów)
- [9. Skróty klawiaturowe](#9-skróty-klawiaturowe)

## 1. Pierwszy odsłuch

Program działa w Windows 10 i 11. Potrzebujesz dostępu do internetu i wyjścia dźwięku. W 64-bitowym Windows wybierz paczkę x64, w 32-bitowym x86.

Rozpakuj cały ZIP do osobnego folderu. Pozostaw biblioteki DLL oraz foldery `drm` i `hd` obok `FMDXStudio.exe`. Uruchom ten plik. Przy pierwszym starcie okno jest puste.

Naciśnij **Ctrl+O**, aby wybrać odbiornik z katalogu. Jeśli masz już adres odbiornika, użyj **Ctrl+U**. Sposób wpisywania adresu znajdziesz w rozdziale 3.4.

### 1.1. Stacja FM z wybranego kraju

1. W oknie **Wybierz serwer** zaznacz **FM-DX**. Przejdź do listy **Kraje** i wybierz kraj strzałkami.
2. Naciśnij **Tab**, wybierz serwer i naciśnij **Enter**. Po połączeniu usłyszysz stację, na którą jest nastawiony tuner.
3. Naciśnij **F3**. Usłyszysz częstotliwość i, jeśli dane już dotarły, krótką nazwę stacji.

Tuner FM-DX jest wspólny dla słuchaczy. Zmiana częstotliwości, anteny lub filtra odbiornika wpłynie na odbiór u pozostałych osób. Liczbę słuchaczy sprawdzisz w polu **Użytkownicy**. Zmiany głośności na Twoim komputerze dotyczą tylko Ciebie.

### 1.2. Audycja AM na KiwiSDR

1. W oknie **Wybierz serwer** zaznacz **KiwiSDR**. W polu **Szukaj** możesz wpisać kraj lub miejscowość.
2. Przejdź klawiszem **Tab** do listy **Serwery KiwiSDR**. Wybierz odbiornik strzałkami i naciśnij **Enter**. Kiwi przydzieli Ci osobny kanał, jeśli jest wolny.
3. Naciśnij **Ctrl+L**, wpisz częstotliwość stacji w kHz i zatwierdź przez **Enter**. Jeśli częstotliwość podano w MHz, pomnóż ją przez 1000.
4. Naciśnij **F5**, żeby sprawdzić tryb. Jeśli odbiornik pracuje w innej emisji, naciśnij **A**, aby przejść do AM. Klawiszem **F3** sprawdzisz częstotliwość.

### 1.3. Głośność, zatrzymanie i koniec pracy

- **Ctrl+strzałka w górę** zwiększa głośność, a **Ctrl+strzałka w dół** ją zmniejsza. **M** wycisza i przywraca dźwięk bez przerywania odbioru.
- **Ctrl+P** zatrzymuje lub wznawia odsłuch. W FM-DX po zatrzymaniu nadal możesz czytać RDS. W KiwiSDR zwalniasz kanał, więc przy wznowieniu będziesz potrzebować wolnego miejsca.
- **Ctrl+F4** zamyka odbiornik. **Alt+F4** w głównym oknie kończy pracę programu.

## 2. Klawiatura, mowa i brajl

### 2.1. Poruszanie się po oknach

**Alt** lub **F10** uaktywnia menu **Plik**. Strzałkami w lewo i w prawo wybierz menu, a strzałką w dół rozwiń polecenia. **Enter** wybiera polecenie, **Esc** wraca bez wybierania.

**Tab** przechodzi do następnego pola, **Shift+Tab** do poprzedniego. Listę rozwijasz przez **Alt+strzałka w dół**. **Spacja** zmienia zaznaczenie pola wyboru. W opcjach przełączaj karty przez **Ctrl+Tab**. Przycisk **OK** zapisuje zmiany, a **Anuluj** je porzuca.

W menu **Widok** otwórz **Pola FM-DX** lub **Pola KiwiSDR**. Odznacz pola, które chcesz pominąć przy przechodzeniu klawiszem Tab. Skróty ukrytych pól nadal działają.

### 2.2. Odczyt na żądanie

- **F3** podaje częstotliwość. W FM-DX dodaje nazwę stacji, czyli PS, jeśli została odebrana.
- **F4** podaje kod PI oraz RadioText w FM-DX, wybraną usługę i dostępną przepływność w DRM lub dane programu w HD Radio.
- **F5** w FM-DX podaje pasmo, filtr, antenę oraz tryb mono lub stereo. W KiwiSDR podaje rodzaj emisji, a w HD Radio odczytuje jakość odbioru.
- **F6** otwiera raport z chwili naciśnięcia klawisza. Podczas czytania wartości pozostają stałe. Poruszaj się strzałkami, zaznaczaj tekst z klawiszem **Shift** i kopiuj przez **Ctrl+C**. **Esc** wraca do odbiornika.

Na linijce brajlowskiej możesz śledzić aktualizowane pole, pozostawiając w nim kursor. W polach PI, PS i RT strzałka w dół na ostatnim wierszu wywołuje odczyt bieżącej wartości, jeśli działa mowa Studio.

### 2.3. Automatyczne komunikaty

Otwórz **Narzędzia → Opcje → Automatyczne oznajmianie**. Na początek pozostaw tryb **Automatyczny**. Jeśli chcesz wskazać konkretny program, wybierz **Wymuś NVDA**, **Wymuś JAWS** albo **Wymuś SAPI**. Dla SAPI możesz ustawić głos, szybkość, wysokość i głośność.

W nowym profilu automatyczne odczyty pól są wyłączone. Zacznij od **F2** dla częstotliwości i **F7** dla nazwy stacji. **F8** przełącza RadioText, a **F9** nadajnik. Każdy z tych klawiszy podaje nowy stan. Ponowne naciśnięcie wyłącza wybraną zapowiedź. Sprawdzisz je też w menu **Widok**.

Na karcie oznajmiania możesz niezależnie wybrać między innymi siłę sygnału, liczbę użytkowników i stan połączenia. Po połączeniu Studio zbiera pierwsze dane w jeden komunikat. Na dłuższy tekst RDS może chwilę poczekać. **F3**, **F4** i **F5** działają także przy wyłączonych zapowiedziach automatycznych.

### 2.4. Język, uruchamianie i pomoc

W **Narzędzia → Opcje → Ogólne** wybierz język programu. Możesz też zaznaczyć **Połącz z ostatnim serwerem przy uruchomieniu**. Program przechowuje konfigurację i ulubione w folderze `%APPDATA%\FMDX Studio` bieżącego użytkownika Windows. Przy aktualizacji rozpakuj nowy komplet plików do osobnego folderu.

**Pomoc → Instrukcja obsługi** lub **F1** otwiera pomoc w języku programu. Kursor znajduje się na początku tekstu. Czytaj strzałkami, a zaznaczony fragment kopiuj przez **Ctrl+C**. **Ctrl+End** przechodzi na koniec. W **Pomoc → O programie** sprawdzisz wersję i architekturę.

## 3. Wybór serwera i powrót do stacji

### 3.1. Katalog FM-DX

W oknie **Wybierz serwer** zaznacz **FM-DX**. Kraje można uporządkować alfabetycznie lub według liczby odbiorników. Opcja **Ukryj zablokowane i nieosiągalne** ogranicza również wyniki wyszukiwania. Jeśli znasz nazwę odbiornika, użyj przycisku **Szukaj**, wpisz jej fragment i przejdź klawiszem Tab do wyników ze wszystkich krajów.

Na liście serwerów naciśnij **Shift+F10** lub klawisz Menu. Przed połączeniem możesz sprawdzić stan odbiornika, liczbę słuchaczy, częstotliwość, sygnał i RDS. W polu **Szczegóły serwera** znajdziesz opis i zakres strojenia, jeśli podał je operator.

### 3.2. Katalogi i filtry KiwiSDR

W oknie **Wybierz serwer** zaznacz **KiwiSDR**. W polskiej wersji **Alt+I** wybiera KiwiSDR, a **Alt+K** przenosi do pola **Katalog**.

**KiwiSDR — świat** korzysta z wykazu AetherSDR. Na początek zaznacz **Tylko wolne odbiorniki** i **Tylko z dostępem przez API**. Drugi filtr wybiera odbiorniki, których operator dopuszcza połączenia z aplikacji. Możesz też zawęzić listę.

- **Tylko bez limitu czasu** (**Alt+L**) pozostawia wpisy bez zgłoszonego ograniczenia czasu. Pomija odbiorniki, dla których brakuje informacji o limitach.
- **Mniej użytkowników niż kanałów API** (**Alt+M**) wybiera odbiorniki z wolnym kanałem, na których łączna liczba użytkowników jest mniejsza od limitu połączeń z aplikacji. Do tej liczby wliczają się również osoby korzystające z przeglądarki. Jeśli na liście brakuje interesującego Cię odbiornika, wyłącz ten filtr.
- **Tylko 20,25 kHz I/Q** (**Alt+2**) pozostawia odbiorniki z szerszym pasmem I/Q.

**RX-TX — wszystkie kraje** to drugi wykaz. Po pobraniu listy możesz wybrać jeden kraj. Widok wszystkich krajów obejmuje też wpisy bez lokalizacji. Oznaczenie `status=private` może wynikać z wyłączenia publikacji w oficjalnym katalogu. O dostępie do kanału decyduje operator.

W polu **Szukaj** wpisz część nazwy, adresu, miejscowości, lokatora lub opisu anteny. Minus na początku wyklucza pasujące wpisy. Pozostałe filtry nadal działają. Przy pustej liście wyczyść wyszukiwanie, wyłącz część filtrów i wybierz **Odśwież**. Studio pamięta ustawienia katalogu.

**Dostępność kanału** może się zmienić od czasu aktualizacji katalogu. Na liście lub w Ulubionych naciśnij **Shift+F10** na wybranym Kiwi i wybierz **Sprawdź stan**. Studio odpyta odbiornik bez zajmowania kanału audio. Strzałkami przeczytasz liczbę użytkowników, limit API i informację o limicie czasu. **Esc** wraca do listy.

### 3.3. Kolumny i sortowanie listy KiwiSDR

Na liście serwerów użyj **Shift+F10** i wybierz **Wybór i kolejność kolumn**. Wybierz kolumnę strzałkami. Przejdź klawiszem Tab do pola **Pokaż kolumnę** lub przycisków **Przenieś w górę** i **Przenieś w dół**. Zatwierdź przyciskiem **Zapisz**. Pole **Szczegóły serwera** zawiera też informacje z ukrytych kolumn i wyjaśnia symbole słownie.

Aby zacząć od najwyższego stosunku sygnału do szumu, otwórz **Shift+F10 → Sortuj według**. Wybierz **SNR ogółem / HF (dB)**, potem w tym samym menu **Malejąco**. Zaznaczenie pozostanie na dotychczasowym odbiorniku. Naciśnij **Home**, aby przejść do pierwszego wyniku.

### 3.4. Własny adres i historia

**Ctrl+U** otwiera pole adresu. Wpisz nazwę hosta z portem, np. `radio.example:8073`, lub pełny adres z prefiksem `http://` albo `https://`. Adres bez prefiksu oznacza HTTP. Pozostaw **Autodetekcja** i naciśnij **Enter**. Gdy Studio nie rozpozna serwera, wybierz ręcznie **FM-DX** lub **KiwiSDR**.

**Ctrl+H** pokazuje 10 ostatnich odbiorników otwartych z katalogu. Historię 20 adresów z pola **Ctrl+U** rozwiniesz strzałką w dół. Obie listy pamiętają typ odbiornika po udanym odbiorze. Wybierz wpis strzałkami i naciśnij **Enter**.

### 3.5. Ulubione stacje i hasła

W oknie odbiornika użyj **Ctrl+F**, aby zachować adres, częstotliwość i nastawy. Jeśli przy połączeniu podano hasło, ono również zostanie zapisane. Możesz zapisać kilka stacji z jednego odbiornika. Na liście serwerów **Ctrl+F** dodaje sam odbiornik, a **Ctrl+C** kopiuje adres.

**Ctrl+Shift+F** otwiera **Ulubione serwery**. Wybierz wpis i naciśnij **Enter**. **Esc** wraca do odsłuchu. **Ctrl+E** edytuje wpis. **Delete** usuwa go po potwierdzeniu. Przycisk **Dodaj ręcznie** pozwala podać nazwę, adres, typ i opcjonalne hasło.

Zapisane hasło jest chronione przez Windows w ramach Twojego konta i powiązane z adresem oraz typem serwera. Aby je usunąć, użyj **Ctrl+E**, wyczyść pole hasła i zapisz wpis. Po zmianie adresu lub typu serwera podaj hasło ponownie.

## 4. FM-DX od strojenia do zapisu stacji

### 4.1. Strojenie w MHz

Naciśnij **Ctrl+L**, wpisz np. `101,1` i naciśnij **Enter**. Działa też kropka dziesiętna. Skrócony zapis `875` oznacza 87,5 MHz. Dla fal długich 225 kHz wpisz `0,225`, jeśli tuner obejmuje ten zakres.

Możesz zacząć wpisywać cyfry również podczas czytania danych stacji. Po zatwierdzeniu cała wartość jest zaznaczona, więc kolejna cyfra zacznie nowy wpis. **Esc** lub przejście do innego pola porzuca niedokończoną zmianę.

- **Lewy nawias kwadratowy** `[` stroi w dół, a **prawy** `]` w górę o jeden krok. W polu częstotliwości tak samo działają strzałki w lewo i w prawo. Typowy krok na UKF wynosi 0,1 MHz, a na OIRT od 65,90 do 74,00 MHz wynosi 0,03 MHz.
- **Shift** z nawiasem kwadratowym zmienia częstotliwość o 0,01 MHz. W polu częstotliwości użyjesz też strzałek w dół i w górę.

### 4.2. Antena, stereo i filtry odbiornika

**A** wybiera następną dostępną antenę. **S** przełącza między wymuszonym mono a automatycznym stereo. Stan potwierdzony przez tuner sprawdzisz przez **F5** lub **F6**.

**Minus** i **znak równości** w górnym rzędzie klawiatury wybierają poprzednią i następną pozycję listy **Szerokość filtra**. Klawisz akcentu grawis obok cyfry 1 wybiera **Auto**, jeśli tuner je obsługuje. Węższy filtr może pomóc, gdy przebija sąsiednia stacja.

**Q** przełącza iMS ograniczający zniekształcenia odbioru wielodrogowego. **W** przełącza EQ, który może dodatkowo zwęzić pasmo. Gdy stan któregoś filtra jest nieznany, okno **Wybierz filtry** pozwala ustawić oba jednocześnie. Wybierz kombinację strzałkami. **Enter** wysyła wybór, **Esc** zamyka okno bez zmian. W razie braku potwierdzenia sprawdź **Stan połączenia**.

Na obsługiwanych tunerach TEF668x przy odbiorze AM dostępne są szerokości 3, 4, 6 i 8 kHz. W **Narzędzia → Ustawienia AM tunera** można obniżyć próg automatycznej regulacji wzmocnienia (AGC), aby wcześniej ograniczyć wzmocnienie przy silnym sygnale. Poziom 0 ma najwyższy próg, a 3 najniższy. Na zgodnym FM-DX-Tuner tłumik antenowy działa od 0 do 36 dB co 6 dB. Przestrojenie zeruje tłumienie.

### 4.3. Rozpoznawanie stacji i nadajnika

Zacznij od **F3** i **F4**. PS to krótka nazwa nadana przez stację, PI jest kodem programu, a RT to RadioText, np. tytuł utworu. Jeśli odczyty zmieniają się za szybko, naciśnij **F6** i użyj przycisku **Kopiuj RDS**.

Pole **Nadajnik** podaje lokalizację, efektywną moc promieniowaną (ERP), polaryzację, odległość i azymut. Punktem odniesienia jest antena zdalnego odbiornika. Kilka nadajników może używać tej samej częstotliwości i kodu PI, więc potraktuj wynik jako wskazówkę.

Aby porównać wyniki, otwórz **Narzędzia → Opcje → Zaawansowane**. W polu **Liczba dopasowań nadajnika dla PI** wybierz 1, 2, 3 lub wszystkie. Pierwszy wynik to główne dopasowanie serwera. **F9** przełącza jego automatyczny odczyt.

Na liście **Częstotliwości alternatywne (AF)** wybierz pozycję strzałkami i naciśnij **Enter** lub **Spację**, aby przestroić tuner. Metoda A oznacza wspólną listę, a metoda B pary częstotliwości. Jeśli metoda jest nieustalona, nadal możesz wybrać dostępną pozycję.

### 4.4. Dziennik odbioru FM-DX

**Ctrl+I** zapisuje dane stacji do pliku. Zadziała również po zatrzymaniu dźwięku albo przy braku RDS, jeśli serwer potwierdził częstotliwość. Program potwierdzi wpis lub zgłosi, że stacja już jest w dzienniku. Do nagrania samego dźwięku służy **R**.

W **Narzędzia → Opcje → Logger** zaznacz **Automatycznie zapisuj odebrane stacje FM-DX**. Wybierz **TXT (tabulatory)** lub **CSV (przecinki)**. Zaznaczaj kolumny spacją. Domyślnie zapisywane są częstotliwość, PI, PS, opis nadajnika po angielsku i siła sygnału w dBf. Możesz dodać np. czas UTC, RadioText i antenę.

Wskaż **Folder logów**. Przy pustym polu Studio utworzy `fmdx logs` w katalogu roboczym przy pierwszym wpisie. Nazwa pliku zawiera serwer i czas rozpoczęcia połączenia w UTC. Ponowne połączenie lub zmiana formatu, kolumn albo folderu rozpoczyna nowy plik przy następnym wpisie.

Zapis ręczny i automatyczny wspólnie pomijają powtórzenia. Studio porównuje częstotliwość, PI i identyfikator FMList. Bez identyfikatora porównuje PI i PS, więc zmieniająca się nazwa może dać kilka wpisów.

### 4.5. Pola FM-DX w kolejności klawisza Tab

Poniższa kolejność dotyczy widoku ze wszystkimi polami. **Shift+Tab** przechodzi wstecz.

1. **Odtwórz lub Zatrzymaj** wskazuje dostępną czynność.
2. **Częstotliwość (MHz)** pozwala wpisać nową wartość.
3. **RDS PI** podaje kod programu.
4. **RDS PS** wyświetla krótką nazwę.
5. **RDS RT** zawiera RadioText.
6. **RDS – program i ruch drogowy** podaje rodzaj programu (PTY), muzykę lub mowę i flagi drogowe. TP wskazuje program z informacjami drogowymi. Aktywne TP i TA razem oznaczają trwający komunikat. EON wiąże program z innymi stacjami.
7. **RDS – dane techniczne** zawiera m.in. kod kraju, język, zegar nadawcy, długą nazwę i metodę AF. Numer kanału EWS sam w sobie nie oznacza trwającego alarmu.
8. **Szerokość filtra** pozwala wybrać nastawę, jeśli serwer na to zezwala.
9. **Antena** zawiera dostępne wejścia.
10. **Siła sygnału (dBf)** podaje bieżący pomiar.
11. **ACI** pomaga ocenić zakłócenia od sąsiedniego kanału.
12. **CCI** pomaga ocenić zakłócenia na tej samej częstotliwości i wielodrogowość.
13. **Bieżąca szerokość pasma (kHz)** może zmieniać się w trybie Auto.
14. **Tryb odbioru** pokazuje ustawienie mono lub automatyczne oraz aktualny stan stereo.
15. **Głośność** podaje lokalny poziom odsłuchu i stan wyciszenia.
16. **Użytkownicy** podaje liczbę osób według serwera.
17. **Częstotliwości alternatywne (AF)** umożliwiają zmianę częstotliwości.
18. **Nadajnik** zawiera wyniki identyfikacji.
19. **Stan połączenia** obejmuje ostatni komunikat i podczas nagrywania ścieżkę do pliku.

## 5. KiwiSDR i odbiór fal krótkich

### 5.1. Strojenie w kHz

Po **Ctrl+L** wpisz np. `225` dla 225 kHz lub `7100,125` dla 7 100 125 Hz. Potwierdź przez **Enter**. Podczas edycji dolnej lub górnej granicy filtra cyfry zmieniają tę granicę. Wróć do częstotliwości przez **Ctrl+L**.

Na liście **Krok strojenia** wybierz odstęp między kanałami, czyli raster. Domyślnie to 1 kHz. Sam wybór nie przestraja odbiornika. W trybie **Auto** od 110 do 1791 kHz obowiązuje 9 lub 10 kHz, a poza tym zakresem 5 kHz. **Z** przełącza 9 i 10 kHz w trybie Auto.

- Nawiasy kwadratowe **[** i **]** przechodzą do najbliższego niższego lub wyższego kanału. W polu częstotliwości działają też strzałki w lewo i w prawo. Przy kroku 9 kHz z 1000 kHz trafisz na 999 lub 1008 kHz.
- W polu częstotliwości strzałki w dół i w górę stroją co 100 Hz przy kroku do 5 kHz, a co 1 kHz przy kroku od 9 kHz.
- **Shift+[** i **Shift+]** pozwalają dostroić sygnał co 1 Hz.

### 5.2. Rodzaj emisji i szerokość filtra

Wybierz emisję z listy **Tryb odbioru** lub użyj klawisza. **F5** odczytuje bieżącą emisję.

- **A** z innej emisji wybiera zwykłą AM z filtrem od −4900 do +4900 Hz. Kolejne naciśnięcia przechodzą przez AM szeroką, wąską i zwykłą.
- **L** i **U** wybierają dolną (LSB) lub górną (USB) wstęgę boczną. Jeśli mowa brzmi nienaturalnie, sprawdź wstęgę i dostrój sygnał.
- **S** wybiera synchroniczną AM (SAM). **Shift+S** przełącza między SAM, SAL, SAU, SAS i QAM. SAL i SAU odbierają jedną wstęgę, a SAS i QAM umożliwiają odbiór stereo. **W** ponawia synchronizację pętli PLL.
- **P** zwęża filtr, **Shift+P** go poszerza. Granice możesz też wpisać w Hz względem częstotliwości strojenia i zatwierdzić przyciskiem **Nastaw** lub Enterem.

Z listy możesz też wybrać CW, wąskopasmową FM (NBFM) lub IQ. Cyfrowe radio DRM opisuje rozdział 6.

**Stały gwizd w tle**. Naciśnij **Shift+T** lub wybierz **Narzędzia → Auto Notch (KiwiSDR)**. Filtr jest domyślnie wyłączony. Po włączeniu daj mu chwilę na rozpoznanie tonu. Ponowne naciśnięcie skrótu przywraca zwykły odsłuch.

Auto Notch działa w zwykłej, szerokiej i wąskiej AM oraz w SAM, SAL, SAU, USB i LSB. Przy muzyce może osłabić także długie, równe dźwięki. Szerokopasmowy szum w AM możesz ograniczać oddzielnie przez **Shift+N**. Oba filtry zmieniają tylko odsłuch na komputerze.

**Odbiór synchroniczny AM**. Otwórz **Narzędzia → Opcje**, przejdź klawiszami **Ctrl+Tab** na kartę **Zaawansowane** i znajdź grupę **Zaawansowane ustawienia KiwiSDR**. Przechodź między polami klawiszem **Tab**. W tej samej grupie znajdziesz pole **Lokalny Auto Notch (Shift+T)**. Zatwierdź zmiany przyciskiem **OK**.

- **Szybkość PLL w SAM** określa, jak szybko odbiornik śledzi nośną stacji. Domyślnie wybrana jest pozycja **Średnia**. Przy słabym, stabilnym sygnale wybierz **DX**. Gdy po przestrojeniu trzeba długo czekać na synchronizację, wypróbuj ustawienie **Szybka**. W odbiorniku użyj **W**, aby ponowić synchronizację.
- W polu **Tłumienie wstęgi w SAM** wskaż, którą wstęgę chcesz osłabić. Jeśli zakłócenia dochodzą od strony niższych częstotliwości, wybierz **Dolna (LSB)**, a od strony wyższych **Górna (USB)**. Aby wrócić do odbioru obu wstęg, wybierz **Wyłączone**.
- **Kompensacja zaników** ogranicza zmiany poziomu przy wahaniach sygnału. **Blokada składowej stałej (DC)** usuwa stałe przesunięcie sygnału po demodulacji.

Domyślnie tłumienie wstęgi, kompensacja zaników i blokada DC są wyłączone. Demodulator działa w KiwiSDR. Jego ustawienia wpływają także na dźwięk zapisywany przez **R**.

### 5.3. Wzmocnienie, kompresja i deemfaza

**Automatyczna regulacja wzmocnienia (AGC)** ogranicza różnicę głośności między słabymi i silnymi sygnałami. Próg określa poziom, od którego zaczyna działać regulacja.

- **Minus** obniża próg o 1 dB, **znak równości** podnosi go o 1 dB. W polu dolnej granicy filtra minus na początku liczby zachowuje zwykłe znaczenie.
- W polu **Próg AGC (dB)** klawisz **Page Up** obniża próg o 6 dB, a **Page Down** podnosi go o 6 dB. Strzałki zmieniają próg o 1 dB. Zakres wynosi od −130 do 0 dB.

W **Narzędzia → Opcje → Zaawansowane** przejdź do grupy **Zaawansowane ustawienia KiwiSDR**. Na początek pozostaw domyślne wartości AGC.

- **Podtrzymanie AGC (Hang)** opóźnia wzrost wzmocnienia po ustaniu silnego sygnału. Może ograniczyć nagłe narastanie szumu między słowami. Domyślnie jest wyłączone.
- **Nachylenie AGC** określa, w jakim stopniu wzrost poziomu sygnału powyżej progu zwiększa głośność. Zakres wynosi od 0 do 10, domyślnie 6.
- **Czas powrotu AGC** określa, jak szybko po osłabnięciu sygnału wraca wzmocnienie. Krótszy czas przyspiesza powrót cichych fragmentów, dłuższy ogranicza wahania poziomu. Wpisz liczbę od 20 do 5000 bez jednostki. Domyślna wartość to 1000 ms.

Naciśnij **OK**, aby zastosować zmiany. Przycisk **Przywróć domyślne KiwiSDR** przywraca wartości początkowe w całej grupie. **Esc** zamyka opcje bez zapisywania zmian.

**Stałe wzmocnienie I/Q**. W trybie IQ, lokalnym DRM i HD Radio na liście **Wzmocnienie I/Q** możesz wybrać stałe wzmocnienie od 0 do 120 dB. Wtedy AGC pozostaje wyłączone, a **Minus** i **znak równości** zmieniają wzmocnienie po 1 dB. **Home** na liście przywraca automatykę.

**C** przełącza kompresję przesyłanego dźwięku mono. W stereo i I/Q odbiornik przesyła pełne próbki.

**Ukośnik** obok kropki przełącza **Deemfazę Kiwi** na Twoim kanale. W AM, SAM, SAL, SAU, SSB oraz CW możesz ją wyłączyć lub wybrać 75 albo 50 mikrosekund. W NBFM dostępne są wyłączenie, tłumienie niskich tonów i zachowanie niskich tonów (+LF). Studio pamięta ustawienia NBFM osobno.

Deemfaza działa na serwerze i wpływa też na nagranie mono. W IQ, DRM, HD Radio, SAS i QAM jest niedostępna. Sprawdź ustawienie przez **F6** lub zaznacz **Deemfaza Kiwi** w automatycznych zapowiedziach.

### 5.4. HD Radio na AM

**Obsługa HD Radio jest na bardzo wczesnym etapie.** To wersja koncepcyjna. Przy słabszym sygnale możesz odczytać nazwę stacji, choć dźwięk się nie pojawi. Chętnie poznamy Twoją [opinię o odbiorze i obsłudze HD Radio](https://github.com/Patrykfa/FMDX-Studio/issues).

**Pierwszy odsłuch**. Wpisz przez **Ctrl+L** częstotliwość stacji AM w kHz, zatwierdź przez **Enter** i naciśnij **Shift+H**. Pozostaw tę częstotliwość w polu strojenia. Studio samo przesuwa pasmo odbioru. Na znalezienie sygnału i uruchomienie dźwięku daj dekoderowi kilkanaście sekund. W czasie poszukiwania lub po utracie synchronizacji słychać ciszę. **A** w odbiorniku przywraca analogowy odbiór AM.

**Który sygnał wybiera Studio**. W emisji całkowicie cyfrowej (MA3) dekoder zaczyna od środka kanału. W emisji hybrydowej (MA1) sygnał cyfrowy znajduje się po obu stronach nośnej AM. Studio może odtworzyć podstawowy dźwięk z jednej wstęgi w kanale I/Q 12 kHz. Wymaga to kilku sekund ciągłego sygnału dobrej jakości. Odbiornik wykorzystuje jeden kanał KiwiSDR.

**Wybór programu**. Naciśnij **X**, aby otworzyć **Usługi i dane HD Radio**. Wybierz program strzałkami albo przez **Ctrl+1** do **Ctrl+8**. Dostępne są pozycje z odebranym dźwiękiem. **F4** odczytuje dane programu, w tym wykonawcę i tytuł, jeżeli stacja je wysyła. **Esc** zamyka okno.

- **Warstwa dźwięku**. Z listy programów przejdź raz klawiszem **Tab**. Domyślnie działa warstwa podstawowa. Na Kiwi z I/Q 20,25 kHz opcja **Ulepszona, gdy dostępna** pozwala odebrać dodatkową warstwę tego samego programu. Jeśli jest niedostępna, nadal słychać warstwę podstawową. Oznaczenie HD2 dotyczy osobnego programu.
- **Wybór sygnału HD**. Z listy programów przejdź dwa razy klawiszem **Tab**. Strzałkami wybierz **MA1, górna wstęga**, **MA1, dolna wstęga** albo **MA3, środek**. W ten sposób pozostaniesz na wybranym sygnale również przy zanikach. Lista pomija strojenia poza zakresem Kiwi. **Home** przywraca tryb **Automatyczny**. Zmiana częstotliwości stacji lub wyjście z HD również przywraca automatykę.

Przy wykrytym sygnale automat zwykle sprawdza wstęgę do 14 sekund. Przy stabilnej synchronizacji symboli bez nazwy lub podczas zapisu I/Q może ją sprawdzać do 25 sekund.

**Dane stacji**. W odbiorniku i w oknie usług znajdziesz trzy pola. Skróty PS, PI i RT ułatwiają odnalezienie odpowiedników pól znanych z RDS.

- **Stacja (PS)** zawiera nazwę z danych identyfikacyjnych SIS. Po utracie sygnału ostatnia nazwa może pozostać przez 10 sekund z oznaczeniem ostatniego odczytu. Przestrojenie ją kasuje.
- **FCC ID (PI)** podaje numer obiektu FCC Facility ID. Gdy dekoder nie potwierdzi kodu kraju US, pole ma etykietę **SIS ID (PI)**.
- **Audycja (RT)** łączy dostępne informacje o wykonawcy i tytule, adres strony oraz komunikaty nadawcy.

W panelu odbiornika **F7** przełącza oznajmianie stacji, a **F8** audycji. Odczyt PI wybierzesz w ustawieniach oznajmiania.

**Ocena odbioru**. Naciśnij **F5**, aby usłyszeć bieżące wyniki, lub **F6**, aby otworzyć raport. Oba skróty działają też w oknie usług. Na liście mierników używaj strzałek w górę i w dół.

- Jeśli pojawiła się nazwa, ale nadal panuje cisza, sprawdź stan synchronizacji **P1**. Jest to kanał z danymi potrzebnymi do odtworzenia podstawowego dźwięku. W jednej wstędze MA1 dociera tylko połowa zakodowanych bitów P1, więc dekoder ma mniejszy zapas na korekcję błędów.
- Przy przerwach w dźwięku sprawdź **HDC CRC-8** i **HDC PCM**. Pierwszy miernik rozróżnia pakiety poprawne, uszkodzone i brakujące. Drugi pokazuje, z ilu ramek udało się odtworzyć dźwięk.
- Aby porównać wstęgi, odczytaj **SNR P1** i **MER**. Wyższe wartości w dB oznaczają lepszy stosunek sygnału do szumu i lepszą jakość modulacji. **EVM** to względny błąd wektora, a **BER** to oszacowanie udziału błędnych bitów przed korekcją. Dla obu korzystniejsza jest mniejsza wartość. L i U oznaczają dolną i górną wstęgę.
- **Kiwi RF** to poziom podany przez odbiornik w dBm dla bieżącego strojenia. **I/Q RMS** i **I/Q Peak** mierzą sygnał po wzmocnieniu, w dBFS. Przy porównywaniu anten zachowaj te same nastawy wzmocnienia.
- **PCI P1**, **SIS CRC-12** i **RS P1** pokazują liczbę poprawnych bloków w stosunku do sprawdzonych. **RS P1 (B)** zlicza naprawione bajty.
- **Rdzeń HDC**, **Ulepszenie HDC** i **HDC razem** pokazują przepływność odebranego dźwięku po sprawdzeniu CRC, bez nagłówków. Pomiar obejmuje do 64 ramek, czyli około 3 sekund. Straty obniżają wynik. Ulepszenie można zmierzyć również podczas słuchania samego rdzenia.

W polu **Kodowanie i dane programu** odczytasz bieżącą warstwę, typ bloku i informacje o kodeku. SBR odtwarza górę pasma, a PS w opisie kodeka oznacza Parametric Stereo. Dwa kanały wyjściowe mogą zawierać ten sam sygnał mono.

**Nagrywanie**. W odbiorniku **R** rozpoczyna i kończy zapis zdekodowanego dźwięku do WAV. **Shift+R** w odbiorniku lub w oknie usług zapisuje niezależnie sygnał I/Q, także przed synchronizacją. Naciśnij ponownie **Shift+R**, aby zakończyć zapis.

Po automatycznej zmianie wstęgi Studio otwiera kolejny plik I/Q. W nazwie znajdziesz rzeczywistą częstotliwość środka pasma Kiwi, która może się różnić od częstotliwości stacji. Kanał lewy zawiera I, prawy Q. Ręczna zmiana stacji lub trybu kończy zapis I/Q.

## 6. Cyfrowe radio DRM

### 6.1. Wybór dekodera

Połącz się z KiwiSDR. Wpisz przez **Ctrl+L** częstotliwość środka emisji w kHz i zatwierdź Enterem. Wybierz sposób odbioru.

- **D** uruchamia dekoder na serwerze. Musi być dostępny i wolny.
- **Shift+D** uruchamia **DRM (lokalny)**. Kiwi przesyła do komputera próbki sygnału radiowego (I/Q). Programy z folderu `drm` zamieniają je na dźwięk. Z tej opcji możesz skorzystać również wtedy, gdy serwer nie oferuje własnego dekodera DRM.

Poczekaj na synchronizację. Najpierw może pojawić się nazwa nadawcy, a dopiero później dźwięk. W wydaniu standardowym opcja **KCBS / EVS (eksperymentalny)** wymaga osobnego, niedołączonego dekodera. Do zwykłego odbioru DRM wystarczą pliki z paczki.

### 6.2. Wybieranie programu i czytanie Journaline

W oknie odbiornika i w oknie usług **Ctrl+1**, **Ctrl+2**, **Ctrl+3** i **Ctrl+4** wybierają odpowiednią pozycję w multipleksie. Działają z dekoderem serwera i lokalnym. Przy jednej usłudze, pustej pozycji lub ponownym wyborze tej samej usługi nic się nie zmienia. Po zmianie usługi Journaline wraca na stronę główną.

Naciśnij **X**, aby otworzyć **Usługi i dane DRM**. Jedna transmisja może zawierać do czterech usług. Strzałkami lub spacją wybierz usługę audio. **F4** w oknie odbiornika podaje nazwę bieżącej usługi i jej przepływność, jeśli jest znana.

W polu **Parametry multipleksu i usług** możesz czytać i kopiować konfigurację. Przy aktualizacji pozostają zachowane zaznaczenie i pozycja kursora.

Jeśli nadawca przesyła wiadomości tekstowe, odczytaj pole **Journaline**. Na liście **Odsyłacze Journaline** wybierz artykuł i użyj **Otwórz odsyłacz**. Do nawigacji służą też **Wstecz** i **Strona główna**. Tytuł może dotrzeć przed treścią. Poczekaj na kolejny cykl transmisji. **Esc** wraca do odbiornika.

### 6.3. Co oznaczają mierniki DRM

Przejdź klawiszem **Tab** do listy **Mierniki DRM** w oknie odbiornika lub usług. Wybierz wiersz strzałkami. Wartość i opis będą się aktualizować bez zmiany zaznaczenia.

- **SNR** porównuje poziom sygnału z szumem. Ocena od 1 do 8 jest orientacyjna. Nawet przy dobrym wyniku zaniki mogą przerywać odbiór.
- **FAC** wskazuje odbiór podstawowej sygnalizacji. **SDC** opisuje usługi, a **MSC** przenosi m.in. dźwięk. Gdy działa tylko FAC, dekoder może jeszcze czekać na opis programu. W lokalnym DRM wskaźnik MSC informuje o dźwięku z ostatnich 1,5 sekundy.
- **MER** i **WMER MSC** opisują jakość odczytu symboli. Wyższa ocena oznacza mniejszy błąd. Wysoki **Poziom IF** oznacza silny sygnał na wejściu. Przy 8/8 zapas do pełnej skali wynosi najwyżej 1 dB.
- **IF DC** określa położenie środka sygnału w dekoderze. Wartość około 6000 Hz w lokalnym DRM jest punktem odniesienia dekodera. Częstotliwość stacji sprawdzisz przez **F3**.

### 6.4. Odbiór przy zanikach

Lokalny dekoder po zaniku szuka najpierw w pobliżu ostatniego potwierdzonego środka emisji. Domyślnie przez około 20 sekund pamięta rozpoznaną usługę po utracie FAC. Przy słabym odbiorze może odtworzyć część uszkodzonych ramek AAC. Mogą wtedy pojawić się krótkie gwizdy i urywki mowy.

Zacznij od ustawień fabrycznych. Do porównań nagraj sygnał przez **Shift+R**. Opisy 24 ustawień i sposób powrotu do wartości domyślnych znajdziesz w dodatku `drm-ustawienia.md`.

## 7. Nagrywanie i ustawienia dźwięku

### 7.1. Wyjście dźwięku i głośność

**Alt+D** wybiera wyjście do końca bieżącego uruchomienia. Działa również przed połączeniem. Aby zachować wybór na stałe, otwórz **Narzędzia → Opcje → Audio**. Pozycja **Użyj ustawień globalnych** w oknie Alt+D przywraca ustawienie z tej karty.

**Ctrl** ze strzałką w górę lub w dół zmienia poziom o 5 punktów procentowych. Przy dojściu do 100% z obu kierunków usłyszysz krótki, głośny ton. Na karcie **Audio** możesz ustawić maksymalną głośność od 100% do 300%. Przy zniekształceniach zmniejsz poziom.

### 7.2. Nagranie audycji

Podczas odsłuchu naciśnij **R**, aby zacząć nagrywać. Kolejne **R** kończy zapis. Nagrania trafiają domyślnie do folderu **Muzyka**. Inny folder wskaż w **Narzędzia → Opcje → Nagrywanie → Wybierz folder**.

- **FM-DX** zapisuje odebrany strumień MP3 lub WAV. Nazwa pliku zawiera częstotliwość w MHz oraz datę i godzinę rozpoczęcia w UTC. Zmiana stacji w czasie nagrywania pozostaje w tym samym pliku.
- **KiwiSDR** zapisuje WAV. W obu trybach DRM i w HD Radio klawisz **R** nagrywa dźwięk programu. W trybie IQ plik zawiera próbki I w lewym i Q w prawym kanale. Zmiana rodzaju strumienia kończy bieżący plik.

Wyciszenie, głośność, Auto Notch i lokalne filtry odszumiające zmieniają odsłuch. Nagranie zachowuje dźwięk sprzed tych zmian. Aby wyciszyć głośniki i nadal nagrywać, użyj **M**. Zatrzymanie odbioru lub zamknięcie odbiornika zakończy nagranie.

### 7.3. Nagranie sygnału I/Q podczas odbioru DRM

**Shift+R** rozpoczyna i kończy zapis sygnału radiowego do pliku WAV o nazwie zaczynającej się od `Kiwi_IQ_`. Dźwięk audycji możesz zapisywać równocześnie przez **R**. Zmiana stacji lub trybu kończy zapis diagnostyczny.

W lokalnym DRM nagrasz próbki docierające do dekodera, nawet zanim usłyszysz program. Przy DRM na serwerze Studio potrzebuje drugiego wolnego kanału I/Q. Gdy serwer odmówi, odsłuch będzie trwał. Możesz wtedy wybrać **Shift+D**, aby odbierać i nagrywać I/Q z jednego kanału.

### 7.4. Buforowanie przy przerywanym dźwięku

Naciśnij **F12**, aby włączyć bezpieczne buforowanie. Większy zapas pomaga przy chwilowych przerwach w transmisji, ale dźwięk dociera później po przestrojeniu. Ponowne **F12** wyłącza buforowanie dodatkowe. **F6** pokazuje bieżącą długość kolejki.

W **Narzędzia → Opcje → Zaawansowane** ustaw limit od 250 do 4000 ms. Domyślnie to 1500 ms. Odsłuch zaczyna się po zgromadzeniu około 80% limitu. Przy 4000 ms poczekasz około 3,2 sekundy.

Opcja **Zezwalaj na nadganianie** pozwala przechować do 30 sekund zaległego dźwięku. Odtwarzanie chwilowo przyspiesza, co może nieco podnieść wysokość dźwięku. Nagranie zachowuje oryginalne tempo.

Na tej samej karcie **Strumień audio FM-DX** w trybie **Automatyczny** najpierw próbuje MP3, a gdy otwarty kanał nie dostarcza MP3, próbuje WAV. Możesz też wskazać **3LAS MP3** lub **3LAS WAV (PCM)**. Serwer musi obsługiwać wybrany format. Przy aktywnym nagraniu zmiana zostanie zastosowana po ponownym uruchomieniu odsłuchu.

### 7.5. Odszumianie FM

W oknie FM-DX naciśnij **N** lub **Shift+N** i porównaj ten sam fragment z filtrem i bez niego. Otwórz **Narzędzia → Opcje → Odszumianie FM**. Zaznacz **Odsłuch różnicy (usunięty sygnał)**. Jeśli wyraźnie słyszysz tam także głos lub muzykę, zmniejsz tłumienie. Odznacz odsłuch różnicy, żeby wrócić do audycji.

- **Ochrona dźwięków stereo** zachowuje więcej szczegółów przy wyższej wartości, ale przepuszcza więcej szumu.
- **Wykrywanie głośniejszego szumu** zwiększ, jeśli filtr pomija głośny szum.
- **Siła tłumienia szumu** określa, jak mocno ściszyć wykryty szum.
- **Czas pomiaru szumu** skróć, żeby przyspieszyć reakcję. Wydłuż go, żeby wyrównać tłumienie.
- **Reakcja na zmienny szum** przydaje się przy szybko narastających i zanikających zakłóceniach.

Do następnego suwaka przejdź klawiszem **Tab**. Strzałki zmieniają wartość o jedną pozycję, Page Up i Page Down o dziesięć. Home i End wybierają końce skali. Zmiany słychać na bieżąco. **OK** je zapisuje, **Esc** przywraca poprzednie brzmienie.

### 7.6. Odszumianie AM w KiwiSDR

Jeśli w tle słyszysz ciągły gwizd, użyj **Shift+T** zgodnie z rozdziałem 5.2. Jeżeli mowę zagłusza szum, naciśnij **Shift+N**. Jeśli znikają końcówki słów albo głos brzmi metalicznie, otwórz **Narzędzia → Opcje → Odszumianie AM** i zmniejsz tłumienie. Wybierz **Parametr filtra** i przejdź klawiszem Tab do suwaka. Zmieniaj po jednym ustawieniu. Filtr działa także w trybach synchronicznych.

Na początek pozostaw metodę SPP-MMSE, wygładzanie czasowe 1D, okno 32 ms i tłumienie 12 dB. **Odsłuch różnicy** pozwala ocenić, ile mowy usuwa filtr. Do ręcznego pomiaru wybierz fragment z samym szumem i użyj **Pobierz profil szumu (2 s)**. Po ponownym połączeniu, zmianie długości okna lub liczby kanałów pobierz profil ponownie.

W polu **Odsłuch w trybie IQ** domyślnie działa **Stereo I/Q**. Wybierz **Detektor AM**, aby słyszeć audycję AM i porównywać działanie filtra. Opcja **Stereo I/Q przy obejściu, AM z filtrem** przełącza między surowym sygnałem i odszumionym AM przez **Shift+N**. Nagranie IQ zachowuje oryginalne próbki.

## 8. Rozwiązywanie problemów

### 8.1. Nie udaje się połączyć

Po zamknięciu komunikatu o błędzie wybierz ponownie serwer lub spróbuj innego. **Ctrl+Shift+R** ponawia połączenie z bieżącym odbiornikiem. Przy adresie wpisanym ręcznie sprawdź port, prefiks HTTP lub HTTPS i typ odbiornika w **Ctrl+U**.

Zmodyfikowane serwery FM-DX mogą inaczej przesyłać dźwięk, polecenia strojenia lub dane RDS. Jeśli inne odbiorniki działają, sprawdź wybrany serwer w przeglądarce przez jego menu kontekstowe.

Gdy KiwiSDR jest zajęty lub upłynął limit słuchania, odczytaj przyczynę w oknie **Połączenie KiwiSDR**. Przy oznaczeniu **Tylko przeglądarka** skorzystaj z **Otwórz w przeglądarce**. Jeśli operator dopuszcza aplikacje w swojej sieci lokalnej i korzystasz z tej sieci, możesz wybrać **Połącz w Studio**.

Gdy pojawi się **Poczekalnia KiwiSDR**, naciśnij **Enter** na przycisku **Dołącz do kolejki**. Klawiszem **Tab** możesz przejść do pola **Stan kolejki** i sprawdzić swoje miejsce. Gdy serwer przydzieli kanał, odbiór rozpocznie się automatycznie. Przycisk **Opuść kolejkę** pozwala zostać w poczekalni. **Esc** zamyka ją i wraca do listy serwerów.

**Co oznaczają komunikaty KiwiSDR**

- **Brak limitu czasu** dotyczy długości odsłuchu. Serwer może mieć osobne limity liczby użytkowników i połączeń z aplikacji.
- **too_busy** na początku zwykle oznacza, że serwer nie mógł przydzielić kanału. Po około 10 sekundach może też przerwać trwający odbiór z powodu limitu aplikacji. Przeglądarka może wtedy działać. Z liczby podanej w komunikacie nie da się ustalić liczby wolnych miejsc.
- **Otwarto WebSocket SND** bez dalszych danych oznacza, że serwer przyjął połączenie, lecz nie przesłał odpowiedzi. Wróć do katalogu i wybierz **Shift+F10 → Sprawdź stan**. Jeśli przyczyna pozostaje niejasna, wybierz inny odbiornik.
- **12002** z dopiskiem `/status` oznacza przekroczenie czasu oczekiwania na stan odbiornika. Na tym etapie Studio jeszcze nie zajmuje kanału audio. Zachowaj adres i port z katalogu. Studio samodzielnie sprawdza obsługiwane przekierowania i alternatywne bramy publiczne. Przy zapisanym haśle pozostaje przy podanym adresie.

### 8.2. Słychać FM-DX, ale nie można stroić

Sprawdź pole **Stan połączenia**. Jeśli operator wymaga hasła do strojenia, użyj **Ctrl+B**, sprawdź adres, wpisz przyznane hasło i zatwierdź. Przy **Admin only** zmieniać nastawy może administrator. Nadal możesz słuchać, czytać RDS, regulować głośność i nagrywać.

Gdy częstotliwość zmienia się sama, sprawdź liczbę użytkowników. Inna osoba może właśnie stroić wspólny tuner. Jeśli nie zgadza się wartość, sprawdź jednostkę. FM-DX używa MHz, a KiwiSDR kHz.

### 8.3. Brak dźwięku lub przerwy

Naciśnij **F6** i sprawdź stan połączenia. Odczytaj pole **Głośność**, przy wyciszeniu użyj **M**. Jeśli odtwarzanie jest zatrzymane, wznów je przez **Ctrl+P**. Przez **Alt+D** sprawdź wyjście dźwięku. Gdy słyszysz sam szum lub ciszę po regulacji filtra, wyłącz **Odsłuch różnicy**.

Jeśli dźwięk przerywa, wypróbuj **F12**. W FM-DX przywróć automatyczny wybór strumienia. W DRM naciśnij **X**, sprawdź usługę i mierniki z rozdziału 6. W HD Radio sprawdź synchronizację P1 i liczniki HDC zgodnie z rozdziałem 5.4. Wybierz inną wstęgę lub wróć do zwykłej AM przez **A**.

Jeśli lokalny dekoder nie uruchamia się, rozpakuj ponownie cały ZIP. W folderze `drm` powinny być `KiwiDrm.exe`, `FdkDrm.exe` i `libfdk-aac-2.dll`, a w folderze `hd` plik `KiwiHd.exe`. Korzystaj z plików z jednego wydania.

### 8.4. Brak zapowiedzi lub pola w kolejności Tab

Sprawdź odczyt przez **F3** po połączeniu. Gdy działa, a Studio milczy po zmianie częstotliwości, włącz **F2**. W opcjach oznajmiania sprawdź tryb mowy i zaznaczone pola. Przy wymuszonym NVDA lub JAWS uruchom właściwy czytnik. Dla próby możesz wybrać SAPI.

Brakujące pole przywrócisz w menu **Widok** dla właściwego odbiornika. Jeśli program nie startuje i Windows zgłasza brak biblioteki, wypakuj do jednego folderu cały zestaw z właściwej paczki, w tym `Tolk.dll` i `specbleach.dll`.

## 9. Skróty klawiaturowe

### 9.1. Połączenie i odsłuch

- **Ctrl+O** otwiera katalog, **Ctrl+U** otwiera adres, **Ctrl+H** pokazuje historię katalogu.
- **Ctrl+F** zapisuje ulubione, **Ctrl+Shift+F** otwiera ich listę.
- **Ctrl+L**, liczba i **Enter** ustawiają częstotliwość. **[** stroi w dół, **]** w górę.
- **Ctrl+P** zatrzymuje lub wznawia, **M** wycisza, **Ctrl+strzałka w górę lub w dół** zmienia głośność.
- **Alt+D** wybiera wyjście, **F12** przełącza dodatkowy bufor, **R** rozpoczyna i kończy nagranie.
- **Ctrl+Shift+R** ponawia połączenie, **Ctrl+F4** zamyka odbiornik, **Alt+F4** kończy pracę programu w oknie głównym.

### 9.2. Odczyt i pomoc

- **F1** otwiera pomoc. W jej tekście **1–9** wybiera rozdział, **Ctrl+Home** wraca do początku, **Esc** zamyka okno.
- **F3** odczytuje częstotliwość, **F4** dane stacji, programu HD lub usługi DRM, **F5** parametry odbioru. **F6** otwiera raport.
- **F2** przełącza zapowiedzi częstotliwości, **F7** nazwy PS, **F8** tekstu RT, **F9** nadajnika.

### 9.3. Skróty zależne od odbiornika

- **Shift+H** włącza HD Radio w Kiwi. **X** otwiera programy i mierniki, **Ctrl+1** do **Ctrl+8** wybierają program, **F4** czyta dane, **A** wraca do AM. **F5** odczytuje jakość, **F6** otwiera raport, **Shift+R** nagrywa I/Q.
- **FM-DX**. Klawisz **A** zmienia antenę, **S** przełącza mono i automatykę, **Q** zmienia iMS, **W** zmienia EQ. **N** lub **Shift+N** przełącza lokalne odszumianie. **Ctrl+B** otwiera logowanie. **Ctrl+I** zapisuje wpis w dzienniku.
- **KiwiSDR**. Klawisz **A** wybiera AM i jej szerokość, **S** włącza SAM, **Shift+S** przełącza warianty, **W** ponawia synchronizację PLL. **L** i **U** wybierają LSB lub USB. **P** zwęża filtr, **Shift+P** go poszerza. **Z** zmienia odstęp 9 lub 10 kHz w trybie Auto.
- **Filtry KiwiSDR**. **Shift+T** przełącza Auto Notch, **Shift+N** odszumianie AM. **Ukośnik** zmienia deemfazę. W polu **Próg AGC (dB)** klawisze **Page Up** i **Page Down** zmieniają próg o 6 dB, a strzałki o 1 dB.
- **DRM na KiwiSDR**. Klawisz **D** uruchamia dekoder serwera, **Shift+D** lokalny, **X** otwiera usługi, **Ctrl+1** do **Ctrl+4** wybierają usługę, **Shift+R** nagrywa sygnał I/Q.

## Autorzy

Copyright 2026 by Pompsoft, Patryk Faliszewski. Portions copyright 2026 TD Programs. [Strona TD Programs](https://tdprograms.ovh/)
