# FMDX Studio

FMDX Studio to program do słuchania radia przez internetowe odbiorniki FM-DX Webserver i KiwiSDR. Możesz dostroić stację, odczytać dane nadawcy, nagrać audycję i prowadzić dziennik odbioru. Do obsługi wystarczy klawiatura. Program współpracuje z NVDA, JAWS i głosami SAPI.

## Pobierz FMDX Studio 0.6 beta 1

- [Windows 64-bitowy, ZIP x64](https://github.com/Patrykfa/FMDX-Studio/releases/download/v0.6-beta1/FMDXStudio-0.6-beta1-x64.zip)
- [Windows 32-bitowy, ZIP x86](https://github.com/Patrykfa/FMDX-Studio/releases/download/v0.6-beta1/FMDXStudio-0.6-beta1-x86.zip)

Program działa w Windows 10 i 11. Pobierz jeden plik ZIP dla swojego systemu. Znajdziesz w nim program, biblioteki, dekodery DRM i HD Radio oraz instrukcje w sześciu językach. Do odbioru potrzebujesz połączenia z internetem i wyjścia audio. Zasięg stacji zależy od położenia zdalnego odbiornika i jego anteny.

## Pierwszy odsłuch

1. Rozpakuj cały ZIP do osobnego folderu i uruchom `FMDXStudio.exe`.
2. Naciśnij **Ctrl+O**. Wybierz **FM-DX**, żeby słuchać UKF i czytać RDS, albo **KiwiSDR**, żeby uzyskać własny kanał na falach długich, średnich i krótkich.
3. Na liście wybierz odbiornik strzałkami i naciśnij **Enter**. Klawisz **F3** odczytuje częstotliwość, a **F6** otwiera raport o odbiorze.
4. Aby dostroić stację, naciśnij **Ctrl+L**, podaj częstotliwość i zatwierdź przez **Enter**. Użyj MHz w FM-DX lub kHz w KiwiSDR. W FM-DX zmianę usłyszą też inni słuchacze.

## HD Radio na AM

**Obsługa HD Radio jest na bardzo wczesnym etapie.** To wersja koncepcyjna. Zależnie od jakości sygnału możesz usłyszeć program, odczytać tylko nazwę stacji albo pozostać bez odbioru. Chętnie poznamy Twoje [uwagi o odbiorze i obsłudze HD Radio](https://github.com/Patrykfa/FMDX-Studio/issues).

Na KiwiSDR ustaw częstotliwość stacji i naciśnij **Shift+H**. Studio samo wybierze fragment pasma. W oknie **X** możesz wybrać program i wstęgę oraz sprawdzić jakość sygnału. **A** w odbiorniku przywraca AM. [Jak odbierać HD Radio](instrukcja.md#54-hd-radio-na-am).

## Pozostałe nowości w KiwiSDR

- **Auto Notch**. Naciśnij **Shift+T**, aby stłumić stały gwizd w odsłuchu AM lub SSB. Filtr działa na komputerze. Nagranie zachowuje oryginalny sygnał z odbiornika.
- **Odbiór synchroniczny i AGC**. W menu **Narzędzia → Opcje → Zaawansowane** znajdziesz [ustawienia demodulatora SAM](instrukcja.md#52-rodzaj-emisji-i-szerokość-filtra) i [regulacji wzmocnienia](instrukcja.md#53-wzmocnienie-kompresja-i-deemfaza).
- **Dostęp do odbiornika**. Na liście KiwiSDR i w Ulubionych naciśnij **Shift+F10** i wybierz **Sprawdź stan**. Poznasz liczbę użytkowników i limity bez zajmowania kanału audio. [Wybór i filtrowanie odbiorników](instrukcja.md#32-katalogi-i-filtry-kiwisdr).

## Jak korzystać z instrukcji

**F1** otwiera pomoc w języku programu. W jej tekście naciśnij cyfrę od **1** do **9**, aby wybrać rozdział. **Esc** zamyka pomoc. Bez uruchamiania programu możesz otworzyć `instrukcja.html` z rozpakowanej paczki i przechodzić po nagłówkach czytnikiem ekranu.

- [Pierwszy odsłuch](instrukcja.md#1-pierwszy-odsłuch)
- [Klawiatura, mowa i brajl](instrukcja.md#2-klawiatura-mowa-i-brajl)
- [Wybór serwera i powrót do stacji](instrukcja.md#3-wybór-serwera-i-powrót-do-stacji)
- [Strojenie FM-DX, RDS i dziennik stacji](instrukcja.md#4-fm-dx-od-strojenia-do-zapisu-stacji)
- [KiwiSDR i odbiór fal krótkich](instrukcja.md#5-kiwisdr-i-odbiór-fal-krótkich)
- [Cyfrowe radio DRM](instrukcja.md#6-cyfrowe-radio-drm)
- [Nagrywanie i ustawienia dźwięku](instrukcja.md#7-nagrywanie-i-ustawienia-dźwięku)
- [Rozwiązywanie problemów](instrukcja.md#8-rozwiązywanie-problemów)
- [Skróty klawiaturowe](instrukcja.md#9-skróty-klawiaturowe)

## Instrukcje w sześciu językach

[Polski](instrukcja.md) · [English (UK)](manuals/en-GB.md) · [Čeština](manuals/cs.md) · [Deutsch](manuals/de.md) · [Slovenčina](manuals/sk.md) · [Українська](manuals/uk.md)

## Dodatki i informacje o wydaniu

- [Ustawienia lokalnego dekodera DRM](drm-ustawienia.md)
- [Historia zmian](CHANGELOG.md)
- [Pliki wydania 0.6 beta 1, sumy SHA-256 i źródła dekoderów](https://github.com/Patrykfa/FMDX-Studio/releases/tag/v0.6-beta1)
- [Autorzy i licencje komponentów](THIRD_PARTY.md)

Copyright 2026 by Pompsoft, Patryk Faliszewski. Portions copyright 2026 TD Programs. [TD Programs](https://tdprograms.ovh/)
