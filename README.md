# FMDX Studio

FMDX Studio pozwala słuchać radia przez internetowe odbiorniki FM-DX Webserver i KiwiSDR. Możesz wyszukiwać stacje, czytać RDS, odbierać cyfrowe radio DRM, nagrywać audycje i prowadzić dziennik odbioru. Program działa w Windows 10 i 11. Obsługuje klawiaturę, NVDA, JAWS i głosy SAPI.

## Pobierz wersję 0.5.10

- [FMDX Studio dla Windows 64-bitowego, ZIP x64](https://github.com/Patrykfa/FMDX-Studio/releases/download/v0.5.10/FMDXStudio-0.5.10-x64.zip)
- [FMDX Studio dla Windows 32-bitowego, ZIP x86](https://github.com/Patrykfa/FMDX-Studio/releases/download/v0.5.10/FMDXStudio-0.5.10-x86.zip)

Każda paczka zawiera program, biblioteki, gotowe dekodery DRM i instrukcję. Wystarczy jeden ZIP. Do uruchomienia nie potrzebujesz instalatora ani własnego tunera.

## Nowości w KiwiSDR i DRM

- Jeśli odbiornik udostępnia poczekalnię, naciśnij **Enter** na przycisku **Dołącz do kolejki**. Klawiszem **Tab** przejdziesz do informacji o swoim miejscu. Odsłuch rozpocznie się po przydzieleniu kanału.
- **Ctrl+1** do **Ctrl+4** wybierają usługę DRM bezpośrednio w odbiorniku. Przy jednej usłudze skróty niczego nie zmieniają.
- Żeby połączyć się z Radiorubką, naciśnij **Ctrl+U** i wpisz `https://sdr.radiorubka.org`.

## Pierwsze uruchomienie

1. Rozpakuj cały ZIP do osobnego folderu i uruchom `FMDXStudio.exe`.
2. Naciśnij **Ctrl+O**. Dla UKF i danych RDS wybierz **FM-DX**. Jeśli chcesz stroić własny kanał na falach krótkich, wybierz **KiwiSDR**.
3. Na liście serwerów wybierz odbiornik strzałkami i naciśnij **Enter**. **F3** odczyta częstotliwość, a **F6** otworzy raport.
4. Aby zmienić częstotliwość, naciśnij **Ctrl+L**, podaj wartość i zatwierdź Enterem. FM-DX używa MHz, a KiwiSDR kHz. W FM-DX zmianę usłyszą też inni słuchacze.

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
- [Wydanie 0.5.10, sumy SHA-256 i źródła dekoderów DRM](https://github.com/Patrykfa/FMDX-Studio/releases/tag/v0.5.10)
- [Autorzy i licencje komponentów](THIRD_PARTY.md)

Copyright 2026 by Pompsoft, Patryk Faliszewski. Portions copyright 2026 TD Programs. [TD Programs](https://tdprograms.ovh/)
