# FMDX Studio 0.5.10. Ustawienia lokalnego dekodera DRM

Ten dodatek przyda się, gdy odbierasz DRM przez **Shift+D** i chcesz porównać ustawienia przy słabym sygnale. W zwykłym odsłuchu pozostaw wartości domyślne. Zmiany dotyczą dekodera na komputerze. Klawisz **D** wybiera dekoder na serwerze, który ma własne ustawienia.

## Jak zmienić ustawienie i cofnąć zmianę

1. Sprawdź przez **X**, czy wybrana usługa zawiera dźwięk. Przy zaniku obserwuj FAC, SDC i MSC. Znaczenie wskaźników znajdziesz w rozdziale 6 [instrukcji](instrukcja.md).
2. Zamknij Studio. W Eksploratorze plików naciśnij **Alt+D**, wpisz `%APPDATA%\FMDX Studio` i naciśnij **Enter**.
3. Zrób kopię `studio.ini`. Otwórz oryginał w Notatniku i wyszukaj `[ExperimentalDRM]`. W tej sekcji zmień jedną wartość po znaku równości, np. `FirstPeakTiming=1`. Używaj liczb całkowitych bez jednostek.
4. Zapisz plik, otwórz Studio i uruchom lokalny DRM przez **Shift+D**. Porównaj zrozumiałość audycji, liczbę przerw i czas powrotu dźwięku po zaniku. Warunki odbioru radiowego mogą zmieniać się w trakcie próby.
5. Aby wycofać zmianę, zamknij Studio i wpisz poprzednią wartość. W razie pomyłki możesz odtworzyć własną kopię pliku. Błędna liczba albo wartość spoza zakresu powoduje użycie wartości domyślnej danego parametru.

## Gdy sygnał znika albo długo wraca

**FAC** przenosi podstawowe informacje o sygnale, **SDC** opisuje usługi, a **MSC** zawiera ich treść. Brak wskazania SNR sam w sobie nie oznacza, że dekoder utracił synchronizację.

### ResyncHoldSeconds

Domyślnie 20, zakres 0–120 sekund. Po utracie FAC dekoder zachowuje parametry rozpoznanej usługi przez podany czas. Większa wartość może pomóc przy krótkich zanikach, ale opóźnia rozpoczęcie wyszukiwania od nowa.

### UnidentifiedServiceHoldBlocks

Domyślnie 10, zakres 0–50 bloków FAC. Działa, gdy wykryto sygnał, ale brakuje jeszcze opisu dźwięku. Jeden blok trwa około 0,4 sekundy. Przy 0 pierwszy błędny blok może wywołać ponowne wyszukiwanie.

### AcquisitionCenterHz

Domyślnie 0, zakres 0–24000 Hz. Przy 0 dekoder sam szuka środka i po zaniku najpierw sprawdza okolice ostatniej potwierdzonej pozycji w granicach ±1000 Hz. Wartość dodatnia wskazuje środek w torze pośrednim Dream. Dla stacji pośrodku strumienia I/Q z Kiwi będzie to zwykle około 6000 Hz. Częstotliwość stacji w kHz wpisujesz w oknie Kiwi.

### AcquisitionWindowHz

Domyślnie 0, zakres 0–24000 Hz. Zero pozostawia dobór okna automatowi. Wartość dodatnia określa pełną szerokość okna. Dla 1500 Hz jest to do 750 Hz z każdej strony środka. Za wąskie okno może uniemożliwić znalezienie emisji.

### AcquisitionUpdateMs

Domyślnie 400, zakres 200–500 ms. Ustala odstęp aktualizacji śledzonego środka i czas lokalnej próby ponownego wyszukania. Krótszy czas przyspiesza powrót do szerszego poszukiwania.

## Gdy nazwa programu jest widoczna, a dźwięk się urywa

Te ustawienia wpływają na odczyt sygnału radiowego przed dekodowaniem dźwięku. W przełącznikach 0 oznacza ustawienie podstawowe, a 1 włącza opisaną zmianę.

### FirstPeakTiming

Domyślnie 0, zakres 0–1. Przy 0 dekoder szuka przedziału o największej energii. Wartość 1 wybiera pierwszą wykrytą drogę sygnału. Warto ją porównać przy odbiciach lub odbiorze kilkoma drogami.

### InterferenceWeighting

Domyślnie 0, zakres 0–1. Przy 1 dekoder uwzględnia poziom zakłóceń na poszczególnych podnośnych. Może to pomóc przy wąskim zakłóceniu w obrębie kanału.

### LinearTimeInterpolation

Domyślnie 0, zakres 0–1. Wartość 0 wybiera filtr Wienera. Przy 1 dekoder liniowo szacuje zmiany kanału między kolejnymi sygnałami odniesienia.

### MscIterations

Domyślnie 5, zakres 1–10 dodatkowych przebiegów dekodera MSC. Większa liczba wymaga więcej pracy procesora. Dotyczy 16-QAM i 64-QAM. Przy 4-QAM dodatkowe przebiegi są pomijane.

## Gdy odbierasz fragmenty uszkodzonej audycji

Ramka częściowa zawiera dane odebrane od nadawcy. Maskowanie uzupełnia brakujący dźwięk na podstawie innych próbek. Czas odtwarzania może się wydłużyć bez poprawy zrozumiałości mowy.

### MinHcrPercent

Domyślnie 20, zakres 1–100%. Określa, jaką część zakodowanych linii widma klasycznego AAC trzeba odczytać metodą HCR, aby dopuścić częściową ramkę. Niższy próg dopuszcza więcej niepełnych fragmentów. Przy gwizdach spróbuj go podnieść.

### MinLowBandHcrPercent

Domyślnie 0, zakres 0–100%. Dodatni próg wymaga również odpowiedniego pokrycia zakodowanego pasma poniżej 2 kHz i włącza odzyskiwanie niezależnych słów HCR. Przy 0 dodatkowe wymaganie dla dołu pasma jest wyłączone.

### HcrIndependentSetRecovery

Domyślnie 0, zakres 0–1. Wartość 1 pozwala odczytywać niezależne słowa kodowe w nieuszkodzonych częściach danych HCR. Aby całkowicie wyłączyć tę próbę, ustaw także `MinLowBandHcrPercent=0`.

### AacScaleFactorHoldFrames

Domyślnie 16, zakres 0–31 ramek. Określa, jak długo dekoder może wykorzystać wcześniejsze skale zgodnych pasm, jeśli bieżące skale są uszkodzone. Zero wyłącza pamięć skal.

### MaxPartialFrames

Domyślnie 32, zakres 0–1024 ramek. Ogranicza serię częściowo odzyskanych ramek. Zero je wyłącza. Kolejna poprawna ramka odnawia limit.

### AllowPartialStart

Domyślnie 1, zakres 0–1. Przy 1 odtwarzanie może się zacząć od użytecznej ramki częściowej. Przy 0 dekoder czeka na poprawną ramkę.

### AllowCoreWithDamagedSbr

Domyślnie 1, zakres 0–1. Pozwala odtworzyć poprawnie odczytany rdzeń dźwięku przy uszkodzonych danych SBR, także w xHE-AAC 4:1. Może wtedy brakować wysokich tonów.

### XheDirectoryRecovery

Domyślnie 1, zakres 0–1. Pozwala wykorzystać dodatkowe informacje o granicach ramek xHE-AAC przy uszkodzonym nagłówku. Wartość 0 wymaga bardziej rygorystycznego odczytu.

## Gdy w przerwach słychać powtórzenia lub szum

### MaxMissingFrames

Domyślnie 4, zakres 0–64 ramek. Ustala liczbę kolejnych braków o znanej długości, które kodek może zamaskować. Wartość 0 wyłącza takie uzupełnianie.

### ConcealMethod

Domyślnie 1, zakres 0–1. Przy 0 klasyczny AAC wycisza brakujący fragment. Przy 1 wykorzystuje poprzednie widmo.

### ConcealLookaheadFrames

Domyślnie 0, zakres 0–1. Wartość 1 włącza w klasycznym AAC interpolację z wyprzedzeniem o jedną ramkę. Zwiększa opóźnienie.

### FadeOutFrames

Domyślnie 6, zakres 0–31 ramek. Określa długość wygaszania dźwięku podczas maskowania.

### FadeInFrames

Domyślnie 1, zakres 0–31 ramek. Reguluje czas powrotu do pełnego poziomu po maskowaniu.

### MuteReleaseFrames

Domyślnie 0, zakres 0–63 ramek. Określa, ile dobrych ramek kodek wymaga przy wychodzeniu z wyciszenia. Większa wartość może ograniczyć urywane początki kosztem późniejszego powrotu dźwięku.

### ComfortNoisePercent

Domyślnie 0, zakres 0–100%. Określa ilość sztucznego szumu podczas maskowania. Przy 0 szum jest wyłączony, a przy 100 ma fabryczny poziom kodeka FDK.
