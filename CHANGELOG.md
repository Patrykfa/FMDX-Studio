# Historia zmian FMDX Studio

## 0.6 beta 1

### HD Radio na AM

Obsługa HD Radio jest wczesną wersją koncepcyjną. Chętnie poznamy [opinie użytkowników](https://github.com/Patrykfa/FMDX-Studio/issues).

- **Shift+H** uruchamia lokalny dekoder. Studio wykorzystuje jeden kanał KiwiSDR. Odbiera MA3 na częstotliwości stacji, a w hybrydowym MA1 szuka sygnału w górnej lub dolnej wstędze. Przy dostatecznej jakości sygnału jedna wstęga w kanale I/Q 12 kHz pozwala odtworzyć podstawowy dźwięk MA1.
- **X** otwiera okno programów i mierników. **Ctrl+1** do **Ctrl+8** wybierają dostępne programy. W polu **Wybór sygnału HD** można zatrzymać wyszukiwanie na jednej wstędze lub na środku kanału. **Home** przywraca automatykę.
- **F4** odczytuje dane stacji i audycji, **F5** jakość sygnału, a **F6** otwiera raport. Nazwa z SIS może pojawić się przed dźwiękiem. Mierniki pokazują także przepływność i liczbę poprawnie odczytanych pakietów audio.
- **R** nagrywa zdekodowany dźwięk, a **Shift+R** zapisuje próbki I/Q nawet w czasie szukania sygnału. Zmiana wstęgi otwiera osobny plik I/Q. **A** przywraca analogowy odbiór AM.
- Odbiór MA1 z pojedynczej wstęgi i opcjonalna warstwa ulepszona HDC są eksperymentalne. Domyślnie działa warstwa podstawowa.

### KiwiSDR

- **Shift+T** przełącza lokalny filtr **Auto Notch**. Ogranicza on stałe tony w odsłuchu AM, SAM, SAL, SAU, USB i LSB. Działa niezależnie od odszumiania pod **Shift+N** i nie zmienia zawartości pliku WAV.
- W **Narzędzia → Opcje → Zaawansowane** można ustawić szybkość synchronizacji SAM, tłumienie jednej wstęgi, kompensację zaników i blokadę składowej stałej. W tej samej grupie są ustawienia AGC i przycisk przywracający wartości domyślne. Dotychczasowe domyślne parametry AGC pozostają bez zmian.
- W polu **Próg AGC (dB)** klawisz **Page Up** obniża próg o 6 dB, a **Page Down** podnosi go o 6 dB. Strzałki zmieniają wartość o 1 dB.
- W katalogu i Ulubionych polecenie **Sprawdź stan** pod **Shift+F10** pobiera informacje z odbiornika bez zajmowania kanału audio. W katalogu światowym dodano filtr **Mniej użytkowników niż kanałów API**.
- Studio obsługuje przekierowania między publicznymi bramami KiwiSDR i zachowuje sesję po sprawdzeniu statusu. Przy braku odpowiedzi po otwarciu kanału podaje liczbę użytkowników i limit API, jeśli odbiornik udostępnia te dane.

## 0.5.10

- Wyszukiwanie w katalogu KiwiSDR pozwala wykluczyć wpisy. Wpisanie minusa przed szukanym tekstem pozostawia na liście odbiorniki, których opis nie zawiera tego tekstu.
- Ctrl+1 do Ctrl+4 wybierają usługę DRM bez otwierania okna usług. Skróty działają też w tym oknie. Przy jednej usłudze lub pustej pozycji nic się nie zmienia.
- Gdy KiwiSDR oferuje poczekalnię, Enter dołącza do kolejki. Możesz sprawdzić swoje miejsce, opuścić kolejkę i wrócić do listy przez Esc. Po przydzieleniu kanału odsłuch zaczyna się automatycznie.
- Studio rozpoznaje alternatywną ścieżkę audio stosowaną przez część bram KiwiSDR.
- Studio podtrzymuje połączenia KiwiSDR niezależnie od pracy wyjścia audio. Komunikat o przerwaniu odsłuchu przez serwer odróżnia ten przypadek od braku miejsca przy łączeniu.

## 0.5.9

- Pomoc pod F1 ma dziewięć rozdziałów w sześciu językach. W tekście instrukcji można przejść do rozdziału cyfrą od 1 do 9. W paczce jest też instrukcja HTML ze spisem treści.
- W wydaniu z GitHuba obok programu znajduje się wymienna biblioteka Tolk.dll. Rozpakuj cały ZIP, łącznie z bibliotekami i folderem drm.
- Lokalny odbiornik DRM śledzi potwierdzony środek I/Q i po zaniku próbuje odzyskać emisję w zakresie ±1000 Hz. Środek, okno, czas aktualizacji i oczekiwanie na rozpoznanie usługi można ustawić w INI.
- Eksperymentalny AAC odzyskuje niezależne słowa HCR i używa zapamiętanych skal pasm. Osobne nastawy sterują progiem poniżej 2 kHz, startem częściowym, odzyskiem rdzenia przy błędzie SBR (także xHE-AAC 4:1), katalogiem xHE i jedną ramką wyprzedzenia w klasycznym AAC. [Ustawienia lokalnego dekodera DRM](drm-ustawienia.md)

## 0.5.8

- Lokalny DRM ma trzy nowe przełączniki w sekcji `[ExperimentalDRM]`. `FirstPeakTiming` ustawia synchronizację na pierwszą wykrytą drogę sygnału, `InterferenceWeighting` uwzględnia zakłócenia poszczególnych podnośnych, a `LinearTimeInterpolation` wybiera interpolację liniową w czasie. Każdy przyjmuje 0 lub 1. Domyślne wartości to 0.

## 0.5.7

- Lokalny DRM AAC odtwarza do 32 kolejnych częściowych ramek od 20% pokrycia HCR. Każda poprawna ramka odnawia limit. Po utracie FAC Dream podtrzymuje rozpoznaną usługę przez 20 s. Dziesięć parametrów reguluje sekcja `[ExperimentalDRM]` w studio.ini.
- Przy włączonym nadganianiu bufor przyjmuje do 30 s opóźnionego audio, a odsłuch zużywa jedną dodatkową ramkę co 32 lub 16 ramek.
- Ctrl+U pamięta 20 adresów, a Ctrl+H otwiera 10 ostatnich odbiorników użytych z katalogu.

## 0.5.6

- Lokalny DRM pod Shift+D odtwarza do dziewięciu kolejnych uszkodzonych ramek klasycznego AAC z danych odzyskanych przez HCR. Próg wynosi 30% przesłanych linii widma. Jedna poprawna ramka odnawia limit. Usunięto dodatkowe wyciszanie całej ramki na granicy odbioru.
- Przy braku danych kodek może zamaskować do czterech ramek o znanym czasie. Raport dekodera podaje osobno ramki poprawne, częściowo odzyskane, maskowane i pominięte.
- Po chwilowej utracie FAC lokalny odbiornik przez około osiem sekund zachowuje parametry rozpoznanej usługi. Po powrocie sygnału może wznowić odsłuch z tymi parametrami. Zmiana usługi lub konfiguracji rozpoczyna dekodowanie od nowa.
- W eksperymentalnym KCBS / EVS utrata pakietu nie wycisza już całych 400 ms grupy. Odbiornik odtwarza kompletne jednostki 20 ms z pakietów o poprawnym CRC.

## 0.5.5

- Ctrl+F w odbiorniku zapisuje częstotliwość, nastawy i hasło sesji w ulubionych. Krótki komunikat potwierdza zapis, a ponowne użycie skrótu z tymi samymi nastawami rozpoznaje istniejący wpis.
- W FM-DX pole PI jest przed PS. Menu Widok pozwala ukrywać pola oddzielnie dla FM-DX i KiwiSDR. Skróty działają również przy ukrytych polach.
- KiwiSDR ma raster Auto z przełączaniem 9/10 kHz klawiszem Z. Poza zakresem 110–1791 kHz raster wynosi 5 kHz.
- Przy rozpoczęciu odbioru IQ Studio ponownie ustawia pełne pasmo po nadejściu pierwszych próbek. Pozwala to odbierać lokalny DRM również wtedy, gdy serwer początkowo ustawia filtr głosowy.
- Gdy publiczny odbiornik przekierowuje do innego Kiwi z dostępnym API, Studio otwiera wskazany odbiornik. Hasła pozostają przypisane do zapisanego adresu.

## 0.5.4

- W KiwiSDR pierwsze naciśnięcie A z innej emisji wybiera zwykłą AM z filtrem ±4,9 kHz. Kolejne naciśnięcia wybierają filtr szeroki, wąski i ponownie zwykły. Każda szerokość używa demodulatora AM.
- Sygnał osiągnięcia 100% głośności działa w KiwiSDR i FM-DX. Ton 800 Hz trwa 400 ms i osiąga −1 dBFS. Na czas tonu program ścisza odbieraną stację.
- Stan lokalnego DRM pokazuje, kiedy dekoder zsynchronizował ramkę i nadal czeka na poprawny opis usług SDC lub na dźwięk.

## 0.5.3

- Klawisz X otwiera usługi aktywnego DRM na serwerze i w dekoderze lokalnym. Menu Widok pozwala ukryć stan połączenia KiwiSDR i zapamiętuje wybór.
- Mierniki DRM w odbiorniku i w oknie usług zachowują wybrany wiersz podczas aktualizacji. Tekst parametrów i Journaline zachowuje zaznaczenie i pozycję czytania.
- Opis AAC podaje typ obiektu, wielkość i czas ramki, próbkowanie rdzenia i wyjścia oraz konfigurację stereo i SBR. Dla xHE-AAC odczytuje również narzędzia sygnalizowane przez nadawcę.

## 0.5.2

- Lokalny dekoder DRM pod **Shift+D** wykorzystuje wiarygodność poszczególnych bitów przy korekcji błędów. Przy słabym odbiorze AAC odtwarza też ramki, których granice można ustalić pomimo uszkodzenia sąsiednich ramek. Przy xHE-AAC korzysta z powtórzonych informacji w katalogu ramek.
- Po rozpoczęciu odbioru kodek może zamaskować do dwóch kolejnych brakujących ramek. Druga łagodnie cichnie, po czym odbiornik czeka na kolejną poprawnie zdekodowaną ramkę.

## 0.5.1

- FM-DX pokazuje filtry AM 3, 4, 6 i 8 kHz na zgodnych TEF668x i przywraca listę FM po przejściu na OIRT lub UKF. Uwzględnia profil firmware’u z dodatku Enhanced Tuning. W menu Narzędzia można zmienić próg AGC odbiornika AM, a z firmware’em FM-DX-Tuner również tłumienie wejścia antenowego.
- FM Hiss łagodniej tłumi szum przy krótkim i średnim czasie pomiaru. Filtr analizuje kolejne fragmenty programu w oknach 4096 próbek i wygładza tłumienie w czasie oraz między sąsiednimi częstotliwościami. Zachowuje sygnał wspólny obu kanałów.
- W oknie FM-DX **N** i **Shift+N** przełączają lokalny filtr i ogłaszają jego stan. W oknie Kiwi **Shift+N** nadal przełącza filtr AM.
- Pięć suwaków odszumiania FM ma nazwy opisujące ich wpływ na dźwięk. Przy każdym jest krótka podpowiedź dostępna również dla czytnika ekranu.

## 0.5

- FM-DX rozpoznaje hasło strojenia w kilku wersjach panelu serwera. Uwzględnia osobną blokadę administratora. Ulubiony odbiornik może mieć hasło chronione przez Windows. Studio używa go przy łączeniu i w FM-DX podaje rolę przyznaną przez serwer.
- W oknie FM-DX i Kiwi można od razu wpisywać częstotliwość, także z pól odczytu. W FM-DX `875` oznacza 87,5 MHz. W Kiwi pola granic filtra zachowują własną edycję.
- Po błędzie połączenia Studio przywraca listę odbiorników i zaznaczenie. W katalogu Kiwi poprawiono odczyt emoji zapisanych przez odbiornik jako sekwencje Unicode.
- Bezpieczne buforowanie obsługuje limit 4 s. Odsłuch zaczyna z zapasem około 3,2 s i nadgania stopniowo dopiero po wzroście kolejki.
- **F1** otwiera instrukcję w języku interfejsu. Wszystkie sześć wersji można też czytać bez uruchamiania programu. Poprawiono nazwy poleceń, filtrów i komunikaty głosowe.
- Studio próbuje połączyć się z odbiornikiem z RX-TX również wtedy, gdy operator wyłączył wyświetlanie go w oficjalnym katalogu KiwiSDR.
- W katalogu Kiwi można wybrać **RX-TX — wszystkie kraje** lub pojedynczy kraj z pobranego wykazu. Pełny widok obejmuje także wpisy KiwiSDR bez kraju.
- W polu częstotliwości Kiwi lewo i prawo stroją według wybranego rastra. Góra i dół stroją co 100 Hz przy kroku do 5 kHz oraz co 1 kHz przy kroku od 9 kHz. Po naciśnięciu Enter w Kiwi i FM-DX można od razu wpisać kolejną częstotliwość.
- **Ctrl+Shift+F** otwiera ulubione serwery bezpośrednio z okna sterowania FM-DX lub KiwiSDR.
- W **Opcje → Logger** można włączyć automatyczny dziennik stacji FM-DX, wybrać folder, format TXT z tabulatorami lub CSV oraz kolumny. **Ctrl+I** zapisuje bieżącą stację także przy wyłączonym automacie.
- Wspólny dla obu sposobów zapisu mechanizm rozpoznaje ponowny odbiór po częstotliwości, PI i ID nadajnika FMList. Przy braku ID używa PI i PS. Każde połączenie ma własny plik z nazwą serwera i czasem rozpoczęcia w UTC.

## 0.4.9

- W oknie Kiwi dodano eksperymentalny tryb KCBS / EVS dostępny z menu Narzędzia i listy emisji. Działa nagrywanie audio i I/Q.

## 0.4.8

- W oknie Kiwi ukośnik obok kropki przełącza i oznajmia serwerową deemfazę. Osobne profile dla NBFM i pozostałych emisji mono są dostępne z klawiatury, zapamiętywane po zamknięciu i widoczne pod F6. W opcjach dodano automatyczne oznajmianie profilu.
- W światowym katalogu Kiwi można zapamiętać filtr **Tylko bez limitu czasu**. Uwzględnia limit bezczynności i łączny czas słuchania z jednego IP.
- Gdy aktywny odbiornik za bramą odrzuca połączenie audio lub kieruje słuchacza do innego odbiornika, Studio wyjaśnia przyczynę i udostępnia główny adres w przeglądarce.

## 0.4.7

- Na zakładce Noise filter od razu słychać włączenie i wyłączenie filtra FM, odsłuch różnicy oraz zmiany wszystkich pięciu suwaków. OK zapisuje ustawienia, a Anuluj lub Esc przywraca poprzednie brzmienie.
- Przy włączaniu i przestrajaniu filtr przepuszcza dźwięk podczas napełniania okna analizy. Przejścia między zwykłym odsłuchem, odszumianiem i odsłuchem różnicy są łagodne. Po wydłużeniu historii detektor korzysta z rzeczywiście odebranych próbek.
- Filtr zachowuje historię przy zmianie urządzenia wyjściowego i po odzyskaniu synchronizacji MP3. Poprawiono też obsługę zamykania okna opcji i programu, gdy czytnik ekranu korzysta z suwaka.

## 0.4.6

- F12 przełącza bezpieczne buforowanie FM-DX i KiwiSDR. Na zakładce Zaawansowane można ustawić limit do 1500 ms i zezwolić na stopniowe nadganianie. F6 pokazuje długość kolejki odsłuchu.
- Dodano automatyczny wybór strumienia FM-DX oraz możliwość wymuszenia 3LAS MP3 lub 3LAS WAV. Nagrania WAV zachowują próbki PCM otrzymane z serwera.
- W oknie Ctrl+O dla KiwiSDR dodano katalog RX-TX z wyborem kraju dla Iranu, dawnych republik ZSRR oraz Europy Środkowo-Wschodniej i Bałkanów. Studio sprawdza dostępność wybranego odbiornika przy połączeniu.

## 0.4.5

- Ctrl+U i ulubione przyjmują adresy w postaci nazwy hosta z portem, także przez zwykły HTTP. Gdy Kiwi wyłącza publiczny dostęp dla aplikacji, Studio wyjaśnia przyczynę i pozwala otworzyć stronę odbiornika.
- W danych DRM pojawiły się objaśnienia poziomu IF, SNR i wyników korekcji wraz z oceną jakości tam, gdzie dekoder dostarcza wystarczających danych.
- Shift+R w odbiorze DRM zapisuje diagnostyczny WAV I/Q. W lokalnym DRM zapis korzysta z bieżącego strumienia, a przy dekoderze serwerowym wymaga wolnego kanału Kiwi na I/Q.
- Wprowadzono dodatkowe sprawdzenia danych z sieci i zmniejszono główny EXE w wydaniach x64 i x86.

## 0.4.4

- F2 przełącza automatyczne ogłaszanie częstotliwości, F7 ogłaszanie PS, F8 tekstu RT, a F9 nadajnika. F3 odczytuje częstotliwość i dostępny PS. F4 podaje PI i RT lub wybraną usługę i przepływność DRM. F5 odczytuje parametry bieżącego odbioru.
- Zmiana emisji Kiwi zachowuje ciągłość zapowiedzi sesji. Ogłaszana częstotliwość odpowiada wartości w polu strojenia.
- W FM-DX dodano listę częstotliwości alternatywnych AF. Enter lub kliknięcie przestraja odbiornik. Szczegóły RDS podają rozpoznaną metodę A lub B, gdy odebrane grupy na to pozwalają.

## 0.4.3

- Dodano lokalny AM Noise Filter dla Kiwi z podglądem ustawień, profilem szumu i odsłuchem różnicy. Shift+N przełącza filtr. W trybie I/Q domyślnie słychać surowe stereo, a w opcjach można wybrać lokalny detektor AM.
- Okno usług DRM umożliwia wybór programu w dekoderze lokalnym i serwerowym. Udostępnia m.in. nazwę usługi, kodek, przepływność, stan dekodowania i strony Journaline z odsyłaczami.
- Ctrl+Shift+R ponawia połączenie. Kiwi podaje powód odmowy lub rozłączenia, m.in. bezczynność, limit czasu słuchania lub ograniczenie sesji z tego samego adresu IP.

## 0.4.2

- Lista Kiwi zyskała sortowanie po kolumnach i filtry wolnych kanałów, dostępu API oraz pasma 20 kHz. Kolumny opisują m.in. limity czasu, GPS, DRM, przełącznik anten, maski częstotliwości i wersję Debiana. Studio zapamiętuje też sortowanie i ukrywanie niedostępnych serwerów FM-DX.
- Strojenie klawiszami wyrównuje do wybranego rastra zgodnie z kierunkiem. Przy 1000 kHz i kroku 9 kHz pierwszy krok w dół prowadzi do 999 kHz, a w górę do 1008 kHz. W trybach I/Q i lokalnego DRM dodano ręczne wzmocnienie.
- Alt i F10 przenoszą fokus na Plik. F1 otwiera instrukcję do czytania z klawiatury. Dodano okno O programie i skrócono zapowiedzi częstotliwości oraz PS.

## 0.4.1

- Dodano lokalne dekodowanie DRM z próbek I/Q, z obsługą AAC i xHE-AAC oraz zapisem zdekodowanego audio.
- Ctrl+U rozpoznaje typ odbiornika po adresie. Rozszerzono sterowanie Kiwi z klawiatury, m.in. regulację AGC, i dodano opcjonalną kompresję IMA ADPCM dla odbioru mono.

## 0.4.0

- Dodano natywną obsługę KiwiSDR obok FM-DX. Ctrl+O otwiera wybór odbiornika. Katalog Kiwi udostępnia wyszukiwanie, informacje o odbiorniku i konfigurowalne kolumny.
- Panel Kiwi pozwala stroić w kHz, zmieniać emisję i pasmo filtra, słuchać m.in. AM i SSB, korzystać z dekodera DRM na serwerze oraz nagrywać audio lub zespolone I/Q do pliku WAV.
