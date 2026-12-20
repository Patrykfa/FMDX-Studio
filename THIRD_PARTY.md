# Biblioteki i dekodery FMDX Studio 0.6 beta 1

W paczkach dla Windows pliki licencyjne znajdują się w folderze `licenses`. Program korzysta z wymienialnych bibliotek Tolk, NVDA Controller Client i libspecbleach. Można je zastąpić wersjami zgodnymi z ich interfejsami i architekturą programu. Dozwolone są modyfikacje tych bibliotek i analiza działania programu w celu debugowania takich modyfikacji zgodnie z odpowiednimi licencjami LGPL.

## Mowa i dostępność

- **Tolk 1.0**, copyright 2014–2019 Davy Kager, LGPLv3. Pliki `licenses/Tolk.txt` i `licenses/GPL-3.txt`. Wymienna biblioteka `Tolk.dll` korzysta z oryginalnego kodu autora. [Źródła tej wersji Tolk](https://github.com/dkager/tolk/archive/e5149f0cb6ef9b941673017e0e7b7c409e485fbe.zip).
- **NVDA Controller Client 2025.3.3**, NV Access, LGPL 2.1. Plik `licenses/NVDA.txt`. Oryginalna biblioteka DLL jest w zasobach programu. Zgodną wersję `nvdaControllerClient.dll` można umieścić obok programu. [Źródła NVDA 2025.3.3](https://github.com/nvaccess/nvda/archive/refs/tags/release-2025.3.3.zip) i [pakiet kontrolera NVDA](https://download.nvaccess.org/releases/2025.3.3/nvda_2025.3.3_controllerClient.zip).

## Dźwięk i dane

- **libspecbleach 0.4.1**, Luciano Dato, LGPL 2.1 lub nowsza. Biblioteka `specbleach.dll` realizuje lokalne odszumianie AM i korzysta z PFFFT. Pliki `licenses/specbleach-LGPL-2.1.txt` i `licenses/PFFFT.txt`. [Źródła libspecbleach z PFFFT](https://github.com/lucianodato/libspecbleach/archive/refs/tags/v0.4.1.tar.gz).
- [minimp3](https://github.com/lieff/minimp3/tree/142823796ab8efa55e1bf11406028f3be77ecceb), CC0. Plik `licenses/minimp3.txt`.
- [JSON for Modern C++ 3.12.0](https://github.com/nlohmann/json/tree/v3.12.0), Niels Lohmann, MIT. Plik `licenses/nlohmann.txt`.
- [puff z zlib 1.3.1](https://github.com/madler/zlib/tree/v1.3.1/contrib/puff), Mark Adler. Plik `licenses/puff.txt`. Biblioteka rozpakowuje tekst Journaline i kontroler NVDA.

## Dekodery lokalnego DRM

[Pobierz źródła dekoderów DRM](https://github.com/Patrykfa/FMDX-Studio/releases/download/v0.6-beta1/FMDXStudio-0.6-beta1-DRM-decoders-source.zip). Ten bezpłatny zestaw obejmuje źródła odtwarzające trzy pliki z folderu `drm`, poprawki, zależności i skrypty budowy dla x64 i x86.

- `KiwiDrm.exe` wykorzystuje [Dream 2.3](https://github.com/Drm-tools/dream/tree/2.3), GPL w wersji 2 lub nowszej. Zmiany z 21–27 listopada 2026 obejmują wejście I/Q, wyjście ramek DRM, Journaline, synchronizację i odzyskiwanie uszkodzonych danych. Pliki `licenses/Dream-authors.txt` i `licenses/Dream-GPL-2.txt`.
- [FFTW 3.3.5](https://www.fftw.org/), GPL w wersji 2 lub nowszej. Pliki `licenses/FFTW-copyright.txt` i `licenses/FFTW-GPL-2.txt`.
- [SpeexDSP 1.2.1](https://gitlab.xiph.org/xiph/speexdsp), BSD. Plik `licenses/SpeexDSP.txt`.
- `FdkDrm.exe` przekazuje jednostki audio do biblioteki AAC. Licencję adaptera zawiera `licenses/FdkDrm-0BSD.txt`.
- `libfdk-aac-2.dll` to **Third-Party Modified Version of the Fraunhofer FDK AAC Codec Library for Android**. Oryginalne [FDK AAC 2.0.3](https://github.com/mstorsjo/fdk-aac/tree/v2.0.3) zmieniono 26 i 27 listopada 2026, dodając odzysk częściowo uszkodzonych ramek DRM AAC. Pełne warunki znajdują się w `licenses/FDK-AAC.txt`. Zestaw źródeł dekoderów zawiera oryginał oraz obie poprawki.

## Lokalny dekoder HD Radio na AM

- Oddzielny program `hd/KiwiHd.exe` jest zbudowany na licencji GPLv3 lub nowszej. Wykorzystuje część [nrsc5](https://github.com/theori-io/nrsc5/tree/1455dfc4514d84af89c35b64f7d4c4b27c8d4775) i zmieniony tor odbioru AM. Pliki `licenses/nrsc5.txt` i `licenses/GPL-3.txt`.
- [FAAD2 2.11.2](https://github.com/knik0/faad2/tree/2.11.2) z poprawką HDC z nrsc5 i zmianami dla oddzielnego strumienia stereo. GPLv2 lub nowsza. Plik `licenses/FAAD2.txt`. Code from FAAD2 is copyright (c) Nero AG, www.nero.com
- [Pobierz źródła dekodera HD Radio](https://github.com/Patrykfa/FMDX-Studio/releases/download/v0.6-beta1/FMDXStudio-0.6-beta1-HD-decoder-source.zip). Zestaw zawiera kod, poprawki, zależności, opis zmian z grudnia 2026 r. i skrypt kompilacji dla x64 i x86.

## Autorzy

Copyright 2026 by Pompsoft, Patryk Faliszewski. Portions copyright 2026 TD Programs. Wzorem przeglądarki serwerów jest FM-DX Servers Lister 0.4 autorstwa [TD Programs](https://tdprograms.ovh/).
