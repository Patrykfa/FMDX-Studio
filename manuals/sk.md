# FMDX Studio 0.6 beta 1. Používateľská príručka

Vo FMDX Studiu môžete počúvať internetové prijímače FM-DX a KiwiSDR a ovládať ich klávesnicou. Program funguje vo Windows 10 a 11. Pre 64-bitový Windows môžete použiť vydanie x64, pre 32-bitový zvoľte x86. Rozbaľte celý archív a spustite FMDXStudio.exe.

Na príjem VKV a RDS vyberte FM-DX. Na KiwiSDR máte vlastný kanál na dlhých, stredných alebo krátkych vlnách. Príjem závisí od umiestnenia a antény vzdialeného prijímača.

V pomocníkovi **F1** zvoľte kapitolu číslicou **1–9**. **Ctrl+Home** vás vráti na obsah. **Esc** zatvorí pomocníka.

**Obsah**

- [1. Prvé počúvanie](#1-prvé-počúvanie)
- [2. Klávesnica, reč a braillovský riadok](#2-klávesnica-reč-a-braillovský-riadok)
- [3. Vyhľadanie a uloženie prijímača](#3-vyhľadanie-a-uloženie-prijímača)
- [4. Príjem FM-DX](#4-príjem-fm-dx)
- [5. Počúvanie na prijímači KiwiSDR](#5-počúvanie-na-prijímači-kiwisdr)
- [6. Digitálne rádio DRM](#6-digitálne-rádio-drm)
- [7. Zvukový výstup a nahrávanie](#7-zvukový-výstup-a-nahrávanie)
- [8. Riešenie problémov](#8-riešenie-problémov)
- [9. Klávesové skratky](#9-klávesové-skratky)

## 1. Prvé počúvanie

Skontrolujte, či sú vedľa súboru `FMDXStudio.exe` priečinky `hd` a `drm`. Studio ich potrebuje na príjem HD Radio a miestne dekódovanie DRM.

### 1.1. Prvé počúvanie cez FM-DX

1. Stlačte **Ctrl+O**, vyberte **FM-DX** a šípkami zvoľte krajinu.
2. Tabulátorom prejdite na zoznam serverov, vyberte prijímač a stlačte Enter. Ak poznáte adresu, cez Ctrl+U zadajte názov hostiteľa s portom alebo celú adresu HTTP/HTTPS.
3. Počujete práve naladenú stanicu. Ctrl+šípka nahor/nadol mení hlasitosť. **Ctrl+P** zastaví alebo obnoví prehrávanie.

Tuner používajú všetci poslucháči spoločne. Prevezmete frekvenciu, filter a anténu nastavené na serveri. V zozname môžete ešte pred pripojením cez Shift+F10 skontrolovať stav. Dozviete sa počet poslucháčov, frekvenciu, silu signálu a RDS.

### 1.2. Počúvanie AM cez KiwiSDR

1. Stlačte **Ctrl+O** a vyberte **KiwiSDR**. Môžete vyhľadať časť názvu, obec, adresu, lokátor alebo opis antény.
2. Tabulátorom prejdite do zoznamu, vyberte prijímač s voľným kanálom a stlačte **Enter**.
3. Stlačte **Ctrl+L**, zadajte frekvenciu vysielajúcej stanice v kHz a stlačte **Enter**. Napríklad 6070 znamená 6,070 MHz.
4. Klávesom **F5** overte druh príjmu. V prípade potreby prejdite klávesom **A** na AM. **F3** prečíta frekvenciu.

### 1.3. Hlasitosť, zastavenie a ukončenie

**Ctrl+P** zastaví príjem Kiwi a uvoľní kanál. Ďalšie Ctrl+P obnoví spojenie so súčasným nastavením. Ctrl+šípka nahor/nadol mení hlasitosť, M stlmí zvuk, Alt+D vyberie výstup na čas tohto spustenia a Ctrl+F4 zatvorí prijímač.

Povel na opätovné pripojenie v ponuke **Nástroje** obnoví prerušené spojenie. **Ctrl+F4** zatvorí prijímač a ponechá hlavné okno otvorené. **Alt+F4** v hlavnom okne ukončí Studio.

## 2. Klávesnica, reč a braillovský riadok

### 2.1. Pomocník a základné ovládanie

**Alt** alebo **F10** prejde na ponuku **Súbor**. Šípkami doľava a doprava sa presúvate medzi ponukami. **F1** alebo **Pomocník → Používateľská príručka** otvorí príručku v jazyku programu. Kurzor je na začiatku textového poľa určeného na čítanie. Čítajte šípkami, na začiatok alebo koniec prejdite pomocou **Ctrl+Home** alebo **Ctrl+End**. Výber skopírujete cez **Ctrl+C**. **Esc** príručku zatvorí. V okne **O programe** nájdete verziu a architektúru. Poľská príručka je v súbore instrukcja.md, ďalšie jazykové verzie v priečinku manuals.

V ponuke **Zobrazenie → Polia FM-DX** alebo **Polia KiwiSDR** vyberte zobrazené polia. Tabulátor skryté polia preskočí a ich skratky zostávajú funkčné.

### 2.2. Čítanie na požiadanie

- **F3** prečíta aktuálnu frekvenciu, pri FM-DX aj PS, ak ho stanica vysiela. Rozpísanú frekvenciu najskôr potvrďte Enterom.
- **F4** pri FM-DX prečíta PI a RadioText. V oboch režimoch DRM oznámi názov vybranej služby a jej dátový tok v kbit/s, ak ho dekodér pozná. V HD Radio prečíta údaje o programe vrátane interpreta a názvu skladby, ak ich stanica vysiela.
- **F5** pri FM-DX oznámi pásmo, šírku filtra, anténu a mono/stereo. Pri Kiwi oznámi zvolený druh prevádzky, napríklad AM, SAM alebo USB. V HD Radio oznámi kvalitu príjmu.

Nechajte kurzor v poli RDS a sledujte živé zmeny na braillovom riadku. Viacriadkovým textom sa pohybujte šípkami, výber kopírujte cez Ctrl+C. V PS, PI a RT šípka nadol na poslednom riadku pri zapnutej reči prečíta aktuálny údaj. Meradlá sa obnovujú približne každú polsekundu aj vo vybranom poli. **F6** otvorí nemenný prehľad s tlačidlom na kopírovanie RDS.

### 2.3. Automatické oznamy

- **F2** prepína automatické oznamovanie frekvencie.
- **F7** prepína automatické oznamovanie PS, **F8** RadioTextu a **F9** vysielača.

Studio nový stav oznámi a zapamätá si ho. Začiarknutie uvidíte v ponuke **Zobrazenie** aj v možnostiach automatického oznamovania. F3 až F5 môžete použiť kedykoľvek aj pri vypnutej automatike. Zoznam šírok filtra, antén alebo režimov otvoríte cez **Alt+šípka nadol**.

V možnostiach automatického oznamovania vyberte automatiku, SAPI, NVDA, JAWS alebo vypnutie reči Studia. Pri vynútenom SAPI môžete nastaviť nainštalovaný hlas, rýchlosť, výšku a hlasitosť. Na výber je 20 polí, a to frekvencia, PS, PI, RT, šírka filtra, anténa, režim príjmu, hlasitosť, signál, ACI, CCI, aktuálna šírka pásma, počet poslucháčov, vysielač, obe skupiny údajov RDS, iMS, EQ, stav spojenia a deemfáza Kiwi. iMS a EQ majú samostatné políčka. V novom profile sú automatické oznamy polí vypnuté. Braillov riadok sa obnovuje priebežne. Reč krátko počká na ďalšie časti PS alebo textu a potom zaradí oznam do frontu.

Po zapnutí hlásenia vysielača Studio prečíta najpravdepodobnejšiu zhodu v jazyku rozhrania. Uvedie dostupné údaje o stanici, výkone, stanovišti, vzdialenosti a smere. Všetky zhody nájdete v poli vysielača a v prehľade **F6**.

Po pripojení Studio asi 0,65–1,5 s zhromažďuje prvé údaje. Po potvrdení spojenia oznámi dostupné začiarknuté polia, začína frekvenciou ako číslom s jednotkou. Pred krátkym názvom stanice zaznie „PS“. Neskorší RadioText sa prečíta po zostavení textu. Stav prehrávania je v poli stavu pripojenia. Chyby zvuku Studio oznamuje tiež.

### 2.4. Jazyk a spustenie

Na karte **Všeobecné** nastavíte jazyk aj pripojenie k poslednému prijímaču pri štarte. Na výber je poľština, britská angličtina, čeština, nemčina, slovenčina a ukrajinčina. Predvolene sa otvorí prázdne okno. Ctrl+Tab mení kartu, medzerník prepína políčko, OK uloží zmeny a Zrušiť ich zahodí.

## 3. Vyhľadanie a uloženie prijímača

### 3.1. Katalóg FM-DX

Krajiny možno zoradiť podľa abecedy alebo počtu prijímačov. Začiarkavacím políčkom skryjete uzamknuté a nedostupné servery. Studio si obe voľby zapamätá aj pri odchode cez Esc. Vyhľadávanie prechádza názvy vo všetkých krajinách a zohľadní filter. Zadajte časť názvu a Tabulátorom prejdite na výsledky. Podrobnosti uvádzajú opis, rozsah ladenia, polohu a zverejnený kontakt.

### 3.2. Katalógy a filtre KiwiSDR

V katalógu **Alt+I** vyberie KiwiSDR, **Alt+A** prejde na výber katalógu, **Alt+2** prepne filter I/Q 20,25 kHz a **Alt+L** prepne filter prijímačov bez časového limitu v celosvetovom zozname.

V poli katalógu zvoľte **RX-TX — všetky krajiny**. Zobrazia sa miesta, ktoré mapa RX-TX označuje ako KiwiSDR. V zozname môžete vybrať krajinu alebo do vyhľadávania zadať jej názov či kód. Spoločný prehľad ukazuje aj záznamy bez určenej krajiny. Studio voľbu uloží. Celosvetový katalóg KiwiSDR obnoví zoznam AetherSDR s filtrami času, voľných kanálov, API a I/Q 20,25 kHz.

Filter **20,25 kHz I/Q** vyberie prijímače označené ako „20 kHz“. Filter prístupu cez API zobrazí prijímače, ktoré hlásia kanály pre aplikácie. Môžete pridať voľné kanály aj vyhľadávanie obce. V celosvetovom zozname filter bez časového limitu vylúči limit nečinnosti aj denný čas počúvania z jednej IP. Vynechá aj záznamy bez údajov alebo s neurčeným obmedzením. Samotné maskované frekvencie prijímač nevyradia. Studio ukladá všetky voľby.

RX-TX uvádza polohy podľa vlastného zoznamu. Prázdny výsledok znamená, že krajine a vyhľadávanému textu nezodpovedá žiadny záznam. Studio overuje zvolený KiwiSDR alebo kompatibilný Web-888 po stlačení **Pripojiť**. **status=private** znamená, že prevádzkovateľ vypol uverejnenie v oficiálnom katalógu. Studio naďalej požiada o zvukový kanál. Prijímač môže vyžadovať heslo, mať obsadené kanály alebo obmedzovať čas počúvania. Obnovením stiahnete aktuálny katalóg.

V celosvetovom katalógu voľba **Menej používateľov ako kanálov API** (**Alt+M**) vyberie prijímače s voľným kanálom a celkovým počtom používateľov nižším ako limit pre aplikácie. Môžete ju spojiť s filtrom časového limitu. Keďže sa počítajú aj prehliadače, niektoré dostupné prijímače môžu chýbať.

V katalógu alebo obľúbených položkách stlačte na vybranom Kiwi **Shift+F10** a zvoľte **Zistiť stav**. Studio načíta `/status` bez obsadenia zvukového kanála. Šípkami si prečítate aktuálny počet používateľov, limit API a údaje o časovom limite. **Esc** vás vráti do zoznamu.

Ak chcete skryť položky s konkrétnym názvom alebo časťou adresy, zadajte znamienko mínus tesne pred hľadaný text. Ostatné filtre zostanú v platnosti.

### 3.3. Stĺpce a zoradenie

V zozname stlačte **Shift+F10** alebo kláves kontextovej ponuky a vyberte **Výber a poradie stĺpcov**. Zvoľte stĺpec a Tabulátorom prejdite na jeho zobrazenie alebo na posunutie nahor či nadol. Tlačidlo **Uložiť** zachová rozloženie.

V kontextovej ponuke zoznamu (Shift+F10) vyberte stĺpec zoradenia. Nový stĺpec sa zoradí vzostupne. Ak chcete najvyšší odstup signálu od šumu na začiatku, vyberte stĺpec celkového SNR/KV a potom zostupné poradie. Opätovné kliknutie na záhlavie obráti smer. Ponuka označuje stĺpec aj smer. Výber zostane na tom istom prijímači a Studio si zoradenie zapamätá.

V podrobnostiach a pri výbere stĺpcov sú symboly vysvetlené slovami. Nota znamená I/Q 20,25 kHz, parabola korekciu hodín podľa GPS, presýpacie hodiny časový limit, prečiarknutý kruh maskované frekvencie, rádio dekodér DRM na serveri a stĺpiky prepínač antén. Špirála pri Wideband označuje širokopásmový režim, pri čísle ako D11.8 verziu Debianu. Samotné „Limits“ znamená, že druh obmedzenia nie je uvedený.

### 3.4. Adresy a história

Enter na prijímači spustí počúvanie. Cez **Ctrl+U** zadajte vlastnú adresu, napríklad radio.example:8073 alebo úplnú adresu. Predvolená je automatická detekcia typu servera. Ak sa nepodarí, adresa zostane zadaná a môžete vybrať FM-DX alebo KiwiSDR ručne. Prijímač určený na počúvanie v prehliadači otvoríte cez kontextovú ponuku.

V okne **Ctrl+U** šípkou nadol alebo **Alt+nadol** otvorte posledných 20 adries. Môžete tiež napísať novú adresu. **Ctrl+H** zobrazí posledných 10 prijímačov použitých z katalógu. Vyberte šípkami, Enter nadviaže spojenie a Escape zoznam zatvorí. Po potvrdenom príjme sa uloží aj typ prijímača.

### 3.5. Obľúbené a heslá

**Ctrl+F** uloží medzi obľúbené aktuálnu frekvenciu, nastavenia prijímača a heslo použité na prihlásenie. Studio to krátko oznámi. Pre jeden prijímač môžete uložiť viac frekvencií.

**Ctrl+Shift+F** otvorí obľúbené servery aj priamo z ovládacích prvkov FM-DX alebo Kiwi. Šípkami vyberte prijímač a stlačte Enter. Esc vás vráti k počúvaniu.

**Ctrl+C** na prijímači skopíruje adresu, **Ctrl+F** ho pridá do obľúbených. Kontextová ponuka (Shift+F10 alebo kláves Menu) ponúka aj zistenie polohy a otvorenie webu. V obľúbených zadáte názov a adresu aj ručne. **Ctrl+E** upraví označený záznam a **Delete** ho po potvrdení odstráni.

Pri ručnom pridávaní alebo pri úprave cez Ctrl+E môžete vyplniť pole **Heslo (nepovinné)**. FM-DX vás prihlási automaticky. V stave spojenia uvidíte, či vám server povolil ladenie alebo pridelil práva správcu. Pri Kiwi zadajte heslo na počúvanie. Windows chráni uložené heslo pre vaše konto a viaže ho na adresu a typ prijímača. Ak ho chcete odstrániť, stlačte Ctrl+E, vymažte pole a zmenu uložte. Pri zmene adresy alebo typu zadajte heslo znova. Ak máte viac obľúbených položiek s rovnakou adresou, vyberte záznam pre požadované konto.

## 4. Príjem FM-DX

### 4.1. Ladenie v MHz

- Frekvenciu môžete začať písať kdekoľvek v okne prijímača, aj pri čítaní PS alebo sily signálu. Vo FM-DX zadajte 875 pre 87,5 MHz alebo 0,225 pre 225 kHz. V Kiwi zadávajte kHz. V poliach dolnej a hornej hranice filtra číslicami meníte príslušnú hranicu.
- **Ctrl+L** označí frekvenciu. Napíšte napríklad 101.1, 101.15, 102,3, 104,900 alebo 98 a potvrďte Enterom. Esc alebo prechod do iného poľa zruší rozpísanú hodnotu.
- **[** a **]** ladia v celom okne nadol a nahor po celom rastri. So Shiftom ladia po 0,01 MHz.
- V poli frekvencie šípky nahor/nadol ladia po 0,01 MHz, doprava/doľava po celom rastri. V bežnom pásme VKV je raster 0,1 MHz, v pásme OIRT od 65,90 do 74,00 MHz je to 0,03 MHz.

V poli frekvencie zadajte hodnotu a stlačte **Enter**. Celá potvrdená frekvencia zostane označená. Ďalšou číslicou začnete písať novú hodnotu.

### 4.2. Anténa, stereo a filtre prijímača

- **A** vyberie ďalšiu anténu. **S** prepína vynútené mono a automatické stereo.
- **Mínus** a **rovná sa** v číselnom rade vyberú predchádzajúcu a nasledujúcu šírku filtra. Kláves s obráteným apostrofom vedľa 1 vyberie Auto, ak ho server ponúka. Šírku môžete zvoliť aj zo zoznamu.
- **Q** prepína iMS, ktorý zmierňuje skreslenie pri viaccestnom šírení. **W** prepína EQ (cEQ), ktorý môže zúžiť pásmo pod 56 kHz. Obe funkcie sú v ponuke Nástroje. **F6** ukáže naposledy ohlásené stavy.

Údaje sa zmenia po potvrdení tunerom, aj keď nastavenie zmenil iný poslucháč. Ak potvrdenie nepríde asi do 2,5 s, Studio to oznámi v stave pripojenia.

Môžete zapnúť iMS, EQ, oba filtre alebo oba vypnúť. **Q** zachová nastavenie EQ a **W** nastavenie iMS. Prijímač dostane obe nastavenia naraz. Ak zmení aj druhý filter, Studio voľbu raz zopakuje. Ak ju prijímač nepotvrdí, Studio oznámi posledný známy stav oboch filtrov a zobrazí ho v stave pripojenia.

Niektoré prijímače hlásia neznámy stav. Ak ste v tejto relácii druhý filter ešte nevybrali, Q alebo W otvorí výber filtrov. Šípkami zvoľte oba vypnuté, iba iMS, iba EQ alebo oba zapnuté. Enter odošle voľbu, Esc zatvorí okno. Pri dvoch neznámych stavoch Q predvolí iba iMS, W iba EQ. Kým trvá spojenie a tuner stále nehlási jednoznačný stav, ďalšie stlačenia vychádzajú z vašej voľby. Začiarknutia v ponuke zodpovedajú hláseniu tunera. Samotné pripojenie filtre nemení.

Na prijímačoch TEF668x s rozpoznaným firmvérom sú na dlhých, stredných a krátkych vlnách k dispozícii šírky filtra 3, 4, 6 a 8 kHz. Po preladení na OIRT alebo FM sa vrátia filtre pre FM. Ak server iba hlási aktuálnu šírku, pri hodnote sa zobrazí „iba na čítanie“.

V ponuke **Nástroje → Nastavenia prijímača pre AM** možno zmeniť prah AGC na anténnom vstupe. Stupeň 0 má najvyšší prah (102 dBµV), stupeň 3 najnižší (94 dBµV). Pri nižšom prahu sa pri silnom signáli začne skôr znižovať zosilnenie. Kompatibilný firmvér FM-DX-Tuner umožňuje nastaviť aj útlm od 0 do 36 dB v krokoch po 6 dB. Preladením sa vráti na 0 dB. Server hlási stupeň AGC, nastavený útlm však nezobrazuje. **CCI** ukazuje rušenie na rovnakom kanáli. Klávesy **Q** a **W** ovládajú filtre pre FM a OIRT.

### 4.3. Čítanie RDS a určenie vysielača

V poli vysielača nájdete na jednotlivých riadkoch názov programu, stanovište, efektívny vyžiarený výkon ERP v kW, polarizáciu, vzdialenosť a azimut od vzdialeného prijímača. Server môže dodať aj PI z databázy, zhodu podľa základného alebo regionálneho PI, ID a skóre. Vyšším skóre server označuje pravdepodobnejšiu zhodu. Jeden program môže vysielať z viacerých stanovíšť na rovnakej frekvencii s rovnakým PI.

V **Nástroje → Možnosti → Rozšírené** zvoľte počet zhôd pre PI, teda **1, 2, 3 alebo všetky**. Predvolená je jedna. Platí to aj pre F6 a kontrolu stavu zo zoznamu. Hlavná zhoda servera je v počte zahrnutá. Ak server pozná len jedno stanovište, pri každej voľbe uvidíte iba to.

V technických údajoch RDS je aj **Metóda AF**. Metóda A prenáša jeden zoznam. Metóda B vytvára páry referenčnej frekvencie a jednotlivých alternatív. Neurčená metóda znamená, že chýba rozhodujúca postupnosť skupín 0A. Stáva sa to na serveroch poskytujúcich iba hotový zoznam AF. Jeho položky môžete aj tak naladiť. „Žiadne AF“ znamená, že stanica výslovne odvysielala kód pre žiadne alternatívy.

### 4.4. Denník príjmu FM-DX

**Ctrl+I** zapíše naladenú stanicu. Funguje aj pri vypnutom automatickom zápise alebo zastavenom zvuku. Studio potvrdí zápis alebo oznámi, že stanica už v denníku je. Na ručný zápis stanice bez RDS stačí frekvencia potvrdená prijímačom.

V **Nástroje → Možnosti → Denník príjmu** zapnite automatické zapisovanie zachytených staníc FM-DX. V novom profile je vypnuté. Zvoľte TXT s tabulátormi alebo CSV s čiarkami. Cestu k priečinku môžete napísať alebo ho vybrať tlačidlom. Prázdne pole znamená priečinok **fmdx logs** v pracovnom adresári programu. Priečinok aj súbor vzniknú pri prvom zápise.

Predvolené stĺpce sú frekvencia v MHz, PI, PS, anglický opis vysielača v rovnakom znení ako v anglickom ozname a okamžitá sila signálu v dBf. Jednotlivé stĺpce prepínate medzerníkom. Zapísať môžete aj čas príjmu v UTC, ID vysielača z FMListu, RadioText, kód krajiny ITU, alternatívne frekvencie, stereo/mono a prijímaciu anténu. Prázdne pole označuje chýbajúci údaj.

Studio zisťuje opakovaný príjem podľa frekvencie, PI a ID vysielača. Keď ID chýba, použije kombináciu PI a PS. Ak databáza nemá opis vysielača, do jeho stĺpca sa zapíše PS. Premenlivé PS tak môže vytvoriť viacero záznamov stanice, ktorú databáza nepozná. Ručný aj automatický zápis používajú tú istú kontrolu vrátane prípadov, keď identifikačné stĺpce skryjete.

Názov súboru obsahuje názov servera bez nevhodných znakov a dátum a čas nadviazania spojenia v UTC. Každé nové spojenie má vlastný denník. Po zmene priečinka, formátu či stĺpcov sa pri ďalšom zápise otvorí nový súbor. Pri zhode názvov Studio pridá číslo.

### 4.5. Polia prijímača v poradí tabulátora

Tabulátor prechádza ďalej, Shift+Tab sa vracia späť.

1. **Prehrať alebo Zastaviť** označuje dostupnú činnosť. RDS aj meradlá fungujú pri zastavenom zvuku.
2. **Frekvencia (MHz)** umožňuje aj ručné ladenie.
3. **RDS PI** je identifikačný kód programu.
4. **RDS PS** je krátky názov stanice.
5. **RDS RT** obsahuje RadioText, napríklad skladbu, interpreta alebo oznam stanice.
6. **RDS – program a doprava** obsahuje TP, TA, hudbu/reč a typ programu PTY. TP označuje program s dopravným servisom. Súčasné TP a TA znamenajú prebiehajúce hlásenie. TA bez TP upozorňuje cez EON na iný program s dopravnými informáciami. Pri ňom môžete čítať jeho PI, PS, príznaky dopravy a oznámené frekvencie.
7. **RDS – technické údaje** zahŕňajú jazykový kód LIC (0x20 je poľština), kód krajiny CI a rozšírený ECC, alternatívne frekvencie, dlhý názov, čas vysielateľa a ID doplnkových služieb. Číslo EWS z identifikačnej skupiny označuje výstražný kanál. Samotné číslo neznamená, že práve prebieha výstraha.
8. **Šírka filtra** obsahuje podporované hodnoty alebo údaj „nepodporované“.
9. **Anténa** zobrazí ohlásené vstupy alebo informáciu o nedostupnosti.
10. **Sila signálu** sa udáva v dBf.
11. **ACI** pomáha posúdiť rušenie zo susedného kanála.
12. **CCI** pomáha posúdiť rušenie na rovnakom kanáli a viaccestný príjem.
13. **Aktuálna šírka pásma (kHz)** je skutočná šírka filtra, ktorá sa pri automatike môže priebežne meniť.
14. **Režim príjmu** uvádza vynútené mono alebo automatiku a skutočný príjem mono/stereo, ak je známy.
15. **Hlasitosť** uvádza miestnu úroveň a stlmenie.
16. **Poslucháči** uvádzajú počet poslucháčov podľa servera.
17. **Alternatívne frekvencie (AF)** sú v MHz. Vyberajte šípkami. Enter, medzerník alebo jedno kliknutie naladí označenú frekvenciu.
18. **Vysielač** obsahuje hlavnú zhodu servera a ďalšie možné vysielače.
19. **Stav pripojenia** uvádza stav prijímača a zvuku, údaje prehrávania, posledný oznam a pri nahrávaní cestu k súboru.

## 5. Počúvanie na prijímači KiwiSDR

### 5.1. Ladenie v kHz

Kiwi vám pridelí vlastný kanál. **Ctrl+L** označí frekvenciu v **kHz**. Pre 225 kHz zadajte 225 (zobrazí sa 225.0), pre 6,070 MHz zadajte 6070 a pre 7 100 125 Hz zadajte 7100,125. Potvrďte Enterom. FM-DX používa MHz. Tam 225 kHz zodpovedá hodnote 0,225, ak ju tuner podporuje.

V zozname krokov Kiwi vyberte **Auto**. Do 110 kHz je krok 5 kHz, potom až do 1791 kHz 9 alebo 10 kHz a vyššie opäť 5 kHz. **Z** prepína 9/10 kHz bez zmeny frekvencie.

Výber položky **Krok ladenia** sám frekvenciu nezmení. **[** naladí najbližší nižší násobok kroku a **]** najbližší vyšší. Pri kroku 9 kHz prejdete z 1000 kHz nadol na 999 alebo nahor na 1008 kHz. Pri kroku 10 kHz prejdete z 999 nahor na 1000 a potom na 1010. Predvolený krok je 1 kHz. V poli frekvencie rovnako fungujú šípky doľava a doprava. Nahor a nadol ladia jemne po 100 Hz pri kroku do 5 kHz a po 1 kHz pri kroku od 9 kHz. Z 1000,45 kHz pri kroku 5 kHz prejdete nahor na 1000,5 a nadol na 1000,4. **Shift+[** a **Shift+]** ladia po 1 Hz.

### 5.2. Druh príjmu a šírka pásma

Režim príjmu vyberte zo zoznamu alebo klávesom. Dolnú a hornú hranicu filtra zadajte v Hz vzhľadom na naladenú frekvenciu. Potvrďte Enterom alebo tlačidlom **Naladiť**. Úroveň signálu sa zobrazuje v dBm. **F6** otvorí textový prehľad.

- **L** vyberie LSB, **U** USB. Z iného režimu vyberie **A** bežnú AM s filtrom od −4900 do +4900 Hz. Ďalšie stlačenia vyberú širokú, úzku a opäť bežnú AM.
- **S** vyberie synchrónnu AM. **Shift+S** postupne volí SAM, SAL (dolné postranné pásmo), SAU (horné), SAS (stereo) a QAM (C-QUAM stereo). **W** v týchto režimoch obnoví fázový záves PLL.
- **P** zúži filter, **Shift+P** ho rozšíri.

**Pri stálom pískaní** stlačte **Shift+T** alebo vyberte **Nástroje → Auto Notch (KiwiSDR)**. Studio miestne potlačí trvalé tóny v bežnej, širokej a úzkej AM, SAM, SAL, SAU, USB a LSB. Nahrávka zachová pôvodný zvuk. Filter je predvolene vypnutý a pracuje nezávisle od potlačenia šumu AM (**Shift+N**). Pri CW, NBFM, stereu, I/Q a digitálnych režimoch sa nepoužíva. Môže stlmiť aj dlhé hudobné tóny. Na porovnanie stlačte znova **Shift+T**.

V ponuke **Nástroje → Možnosti → Rozšírené** prejdite tabulátorom do skupiny **Rozšírené nastavenia KiwiSDR**. Nájdete tu **Lokálny Auto Notch (Shift+T)**, synchrónnu AM a automatické riadenie zisku (AGC). Zmeny potvrďte tlačidlom **OK**. Ak chcete pôvodné hodnoty, stlačte tlačidlo **Obnoviť predvolené nastavenia KiwiSDR** a potvrďte **OK**.

- **Rýchlosť PLL v SAM** určuje, ako rýchlo slučka sleduje nosnú. Začnite predvolenou strednou rýchlosťou. Pre slabú, stabilnú nosnú skúste **DX**. Rýchla slučka reaguje na zmeny skôr. Klávesom **W** v prijímači znova spustíte synchronizáciu.
- **Potlačenie pásma v SAM** platí pre SAM. Ak počujete rušenie na jednej strane nosnej, vyberte pásmo, ktoré chcete potlačiť. Predvolene sa nepotláča žiadne.
- **Kompenzácia únikov** pomáha vyrovnať kolísanie signálu. **Blokovanie DC zložky** odstraňuje jednosmernú zložku. Obe možnosti sú predvolene vypnuté.

Synchrónnu demoduláciu vykonáva prijímač KiwiSDR. Zmeny týchto nastavení preto budete počuť aj v zázname vytvorenom klávesom **Kompenzácia únikov**.

### 5.3. Zosilnenie, kompresia a deemfáza

- **Mínus** zníži prah AGC o 1 dB, **rovná sa** ho zvýši. V poli prahu AGC kláves **Page Up** zníži prah o 6 dB a **Page Down** ho zvýši o 6 dB. Šípky menia prah po 1 dB v rozsahu od −130 do 0 dB.

V skupine **Rozšírené nastavenia KiwiSDR** nastavíte, ako zisk reaguje na kolísanie signálu.

- **Pridržanie AGC (Hang)** po silnom signáli krátko podrží zisk. Môže tým obmedziť nárast šumu medzi slovami. Predvolene je vypnuté.
- **Sklon AGC** určuje, ako sa mení výstupná úroveň pri raste signálu nad prahom. Rozsah je 0–10, predvolená hodnota 6.
- **Čas návratu AGC** určuje, ako rýchlo sa po zoslabnutí signálu obnoví zisk. Dlhší čas znamená menšie kolísanie hlasitosti. Rozsah je 20–5000 ms, predvolená hodnota 1000 ms.

V IQ, miestnom DRM a HD Radio prejdite tabulátorom na zosilnenie I/Q. Predvolená je automatika (AGC). Vyberte 0–120 dB pre pevné zosilnenie, ktoré potom meníte mínusom a znamienkom rovnosti po 1 dB. **Home** v zozname obnoví AGC. Mínus na začiatku poľa dolnej hranice filtra umožňuje zadať zápornú hodnotu.

- **C** prepína kompresiu monofónneho zvuku. Stereo a I/Q sa prenášajú v plnom rozlíšení.
- **/** (kláves lomky vedľa bodky) prepína deemfázu vášho kanála. V AM, monofónnych režimoch SAM/SAL/SAU, SSB a CW volí vypnutú deemfázu, 75 µs alebo 50 µs. V NBFM volí vypnutie, útlm nízkych tónov alebo zachovanie nízkych tónov (+LF). Profily nájdete aj v zozname. Pre NBFM a ostatné monofónne režimy sa ukladajú osobitne.

Pri zapnutej reči lomka ihneď oznámi zvolenú deemfázu. Ak ju chcete počuť aj po pripojení alebo zmene režimu, začiarknite ju v možnostiach automatického oznamovania. Nájdete ju aj v prehľade F6. Od KiwiSDR 1.577 pracuje filter na serveri a ovplyvní aj nahrávku monofónneho zvuku. V IQ, oboch režimoch DRM, HD Radio, SAS a QAM lomka oznámi, že deemfáza nie je dostupná.

### 5.4. HD Radio na AM

**Podpora HD Radio je vo veľmi ranej fáze overovania koncepcie.** Aj keď sa zobrazí názov stanice, zvuk môže vypadávať alebo úplne chýbať. Uvítame [vaše skúsenosti a pripomienky](https://github.com/Patrykfa/FMDX-Studio/issues).

Nalaďte frekvenciu stanice a stlačte **Shift+H**. Studio skontroluje stred pre MA3 a podľa potreby preladí ten istý kanál Kiwi na horné alebo dolné postranné pásmo MA1. Počkajte asi 15 sekúnd. Počas hľadania a pri strate signálu budete počuť ticho. Kláves **A** v prijímači obnoví AM na frekvencii stanice.

V kanáli I/Q 12 kHz môže na základný zvuk MA1 stačiť jedno čisté postranné pásmo. V poli frekvencie ponechajte frekvenciu stanice. Studio posunie stred kanála Kiwi o 10 kHz pri šírke 12 kHz alebo o 7,5 kHz pri šírke 20,25 kHz. Skutočné naladenie Kiwi ukazujú merače. Po výbere pásma potrebuje dekodér niekoľko sekúnd neprerušovaného príjmu na získanie údajov P1.

**X** otvorí **Služby a údaje HD Radio**. Klávesom **Tab** prejdete zo zoznamu programov na pole **Zvuková vrstva**, **Výber signálu HD**, text stanice a merače. Šípkami alebo pomocou **Ctrl+1** až **Ctrl+8** vyberiete program s dekódovaným zvukom. **F4** prečíta údaje o relácii vrátane interpreta a názvu, ak ich stanica vysiela. **Esc** zavrie okno. V prijímači **R** nahráva dekódovaný zvuk do WAV.

Ak chcete zostať na jednom pásme, prejdite zo zoznamu programov dvoma stlačeniami **Tab** na **Výber signálu HD**. Šípkami vyberte **MA1, horné postranné pásmo**, **MA1, dolné postranné pásmo** alebo **MA3, stred**. Možnosti mimo rozsahu prijímača sa nezobrazia. **Home** obnoví režim **Automatický**. Automatika sa obnoví aj po zmene frekvencie stanice alebo opustení HD.

Predvolená je základná vrstva. Pri I/Q 20,25 kHz môžete pre ten istý program skúsiť možnosť **Vylepšená, ak je dostupná**. Ak sa ďalšia vrstva nedá dekódovať, základný digitálny zvuk pokračuje. HD2 je samostatný program. Text uvádza aktívnu vrstvu. Merače ukazujú ladenie Kiwi, odchýlku, chyby P1, pakety HDC a stav P3. Tréningové symboly ešte nezaručujú zvuk.

V prijímači aj pod **X** je názov stanice v poli **Stanica (PS)**, číslo FCC Facility ID v **FCC ID (PI)** a interpret, názov skladby, web a správy stanice v **Relácia (RT)**, ak ich stanica vysiela. V prijímači **F7** prepína oznamovanie stanice a **F8** text relácie. PI má vlastné nastavenie oznamovania. Kým sa nepotvrdí kód krajiny US, má číslo stanice označenie **SIS ID (PI)**.

**F5** prečíta kvalitu príjmu. **F6** otvorí správu, ktorej hodnoty sa pri čítaní nemenia. Oba klávesy fungujú aj pod **X**. Merače prechádzajte šípkami nahor a nadol. Kiwi RF uvádza úroveň prijímača v dBm. RMS a špička I/Q sa merajú po zosilnení v dBFS. Vyšší odhad SNR pilotov a MER je lepší. Nižšia chyba vektora EVM a odhad BER pred korekciou sú lepšie. L a U označujú dolné a horné postranné pásmo. Chýbajúci údaj neznamená nulu.

PCI P1, SIS CRC-12 a RS P1 ukazujú pomer platných blokov ku všetkým kontrolovaným od synchronizácie. RS P1 (B) počíta opravené bajty. HDC CRC-8 rozlišuje platné, chybné a chýbajúce pakety. HDC PCM uvádza podiel rámcov so zvukom. Rýchlosti základnej vrstvy, rozšírenia a súčet zahŕňajú platné zvukové dáta až za 64 rámcov (2,97 s). Straty hodnoty znižujú.

Ak sa zobrazuje názov stanice bez zvuku, overte synchronizáciu **P1**. Kanál P1 prenáša údaje základnej zvukovej vrstvy. Jedno postranné pásmo MA1 obsahuje polovicu kódovaných bitov, takže zostáva menšia rezerva na opravu chýb. Pri porovnávaní pásiem sledujte **SNR P1**, **MER** a podiel rámcov s prehrateľným zvukom v **HDC PCM**.

Režim HDC 2 (0010) umožňuje základ do 20 kbit/s a voliteľné rozšírenie do 16 kbit/s v MA1 alebo 20 kbit/s v MA3. SBR obnovuje vysoké frekvencie. PS pri kodeku znamená Parametric Stereo. HDC využíva nástroje AAC.

Názov stanice zo SIS sa môže objaviť aj pri príliš slabom signáli pre zvuk. Po strate synchronizácie môže posledný názov ostať až desať sekúnd s označením posledného príjmu. Preladenie ho vymaže. Automatika zvyčajne skúša nájdené pásmo až 14 sekúnd, pri stabilných tréningových symboloch bez názvu alebo počas nahrávania I/Q až 25 sekúnd.

**Shift+R** v oboch oknách spustí alebo zastaví záznam I/Q aj pred synchronizáciou. Po preladení vznikne nový WAV so skutočnou strednou frekvenciou Kiwi v názve. I je vľavo a Q vpravo. Po rýchlom prehľadaní čaká pri zázname na každom pásme bez pilotov až 15 s. Na obe pásma počítajte asi s minútou. Ručné preladenie alebo zmena režimu záznam ukončí. **R** nahráva zvuk nezávisle.

## 6. Digitálne rádio DRM

### 6.1. Výber dekodéra

- **D** spustí dekodér DRM na prijímači, ak je povolený a voľný.
- **Shift+D** vyberie miestne DRM. Nalaďte stred vysielania. Studio odovzdáva I/Q priloženému dekodéru Dream s FDK AAC. Priečinok drm ponechajte vedľa FMDXStudio.exe. Príjem funguje aj na kanáloch 20,25 kHz bez serverového DRM. Po synchronizácii môžete počúvať a nahrávať program.

Šírka I/Q určuje, či sa do kanála zmestí celé vysielanie. Pri 20 250 komplexných vzorkách za sekundu miestne DRM žiada od −10 125 do +10 125 Hz okolo naladenej frekvencie. Zvukové pásmo závisí aj od vysielanej služby. Pri serverovom DRM so zvukovým tokom 12 kHz je horná prehrávaná frekvencia približne 6 kHz.

Experimentálny režim KCBS / EVS potrebuje ďalší dekodér, ktorý nie je v štandardnom balíku.

### 6.2. Služby DRM a Journaline

V okne prijímača aj v okne služieb vyberiete príslušné miesto pomocou **Ctrl+1**, **Ctrl+2**, **Ctrl+3** alebo **Ctrl+4**. Platí to pre oba dekodéry. Pri jedinej službe, prázdnom mieste alebo opätovnom výbere tej istej služby sa nič nezmení. Po zmene služby sa Journaline vráti na úvodnú stránku.

Po **D** (DRM na serveri) alebo **Shift+D** (lokálne DRM) otvorte **Služby a dáta DRM** klávesom **X**, tlačidlom prijímača alebo z ponuky Zobrazenie. Štyri prepínače zodpovedajú miestam služieb v multiplexe. Počujete číslo, vysielaný názov, identifikátor a typ. Šípka alebo medzerník vyberie službu v dekodéri. Na názvy a ďalšie údaje treba niekedy počkať niekoľko cyklov signalizácie.

Pole **Parametre multiplexu a služieb** umožňuje čítať a kopírovať poslednú prijatú konfiguráciu. Pri aktualizácii sa zachová miesto čítania aj výber. Lokálny dekodér zobrazí typ objektu AAC, vzorkovacie frekvencie jadra a výstupu, dĺžku rámca, SBR a kódovanie sterea. Pri xHE-AAC načíta z konfigurácie aj vypĺňanie šumom a nástroje rozšírenia pásma. Pri serverovom DRM závisia údaje od hlásenia Kiwi.

**Journaline** obsahuje nadpis a text stránky. V zozname odkazov vyberte položku a stlačte **Otvoriť odkaz**. K dispozícii sú **Späť** a **Hlavná stránka**. Stránky prichádzajú cyklicky, preto sa odkaz môže objaviť skôr ako celý článok. Esc zatvorí okno a vráti ovládanie prijímaču.

### 6.3. Meradlá DRM

Pri aktívnom DRM prejdite tabulátorom na **Meradlá DRM** v prijímači alebo v okne služieb. Šípky nahor a nadol vyberajú meranie, najskôr SNR, MER a WMER MSC. Pri zmene hodnoty a opisu zostáva riadok vybraný. Chýbajúci údaj sa označí ako nedostupný. Voľba **Zobraziť stav pripojenia KiwiSDR** v ponuke Zobrazenie → Polia KiwiSDR ovláda pole stavu. Studio si výber zapamätá.

**SNR** udáva odstup signálu od šumu. Studio zobrazí hodnotenie od 1 do 8 a odhad prahu príjmu podľa modulácie, šírky pásma a úrovne ochrany. Pri únikoch a rušení môže plynulý posluch vyžadovať vyšší SNR. Bez platných údajov SDC Studio uvedie rozpätie prahov a hodnotenie iba vtedy, ak vychádza pre všetky možné úrovne ochrany rovnako.

**Úroveň medzifrekvencie (IF)** udáva signál na vstupe demodulátora vzhľadom na digitálne maximum. Vyšší stupeň znamená silnejší signál. Pri 8/8 zostáva nanajvýš 1 dB rezervy. MER a WMER MSC opisujú presnosť bodov konštelačného diagramu. Tu 8/8 znamená najmenšiu chybu. IF DC udáva polohu stredu signálu v medzifrekvenčnom reťazci. Miestny dekodér uvádza aj odchýlku od svojich 6000 Hz.

Pri FAC, SDC a serverovom MSC uvidíte okamžitý stav a počet platných hlásení z posledných 20. Hodnotenie stability pribudne od štvrtého hlásenia. Miestny MSC udáva, či dekodér dodal zvuk za posledných 1,5 s. Ochrana A/B opisuje zabezpečenie oboch častí toku podľa nastavenia vysielateľa.

### 6.4. Výpadky signálu a obnovenie príjmu

Pri slabom signáli môže miestny dekodér DRM prehrať až 32 po sebe idúcich poškodených rámcov klasického AAC, ak sa dá prečítať štruktúra rámca a HCR dekóduje aspoň 20 % kódovaných spektrálnych čiar. Môžete počuť pískanie a útržky reči. Každý bezchybný rámec vynuluje počítadlo. Pri nedostatku dát môže kodek preklenúť až štyri po sebe idúce výpadky rámcov známej dĺžky. Pri strate FAC si prijímač ponechá parametre rozpoznanej služby približne 20 sekúnd. Údaje meračov môžu počas výpadku chýbať.

Začnite s predvolenými hodnotami. Všetkých 24 volieb miestneho DRM opisuje poľská príloha `drm-ustawienia.md`.

## 7. Zvukový výstup a nahrávanie

### 7.1. Zvukové zariadenie a hlasitosť

**Alt+D** vyberie výstup iba do konca tohto spustenia, aj pred pripojením. Voľbou globálnych nastavení sa vrátite k zariadeniu z karty Zvuk.

**M** stlmí alebo obnoví zvuk. Ctrl+šípka nahor/nadol mení hlasitosť po piatich percentuálnych bodoch. V **Nástroje → Možnosti → Zvuk** vyberte trvalé výstupné zariadenie a maximum 100, 125, 150, 200, 250 alebo 300 %. Pri dosiahnutí 100 % zdola aj zhora zaznie počas počúvania na zvolenom výstupe tón 800 Hz dlhý 400 ms so špičkovou úrovňou −1 dBFS.

### 7.2. Nahrávanie programu

Počas počúvania spustíte nahrávanie klávesom **R** a rovnakým klávesom ho ukončíte. Povel je aj v ponuke Nástroje. Pri FM-DX sa ukladajú pôvodné rámce MP3 alebo vzorky PCM do WAV podľa streamu. Stlmenie, hlasitosť a výber zvukovej karty ovplyvňujú posluch. Nahrávať môžete aj bez nahrávacieho doplnku servera a pri uzamknutom ladení.

Nahrávky sa ukladajú do priečinka Hudba. Iný priečinok vyberiete v **Možnosti → Nahrávanie**. Názov súboru FM-DX obsahuje frekvenciu v MHz a čas začiatku nahrávania v UTC. Po preladení zápis pokračuje do rovnakého súboru. Ukončíte ho klávesom **R**, zastavením prehrávania, odpojením alebo zatvorením prijímača.

Na KiwiSDR nahráte klávesom **R** alebo tlačidlom na nahrávanie WAV zvuk programu v analógových režimoch, DRM a HD Radio. V režime IQ sa do súboru WAV ukladajú pôvodné 16-bitové vzorky so zložkou I vľavo a Q vpravo. V predvolenom nastavení počujete rovnakú dvojicu signálov. Ďalšie možnosti posluchu nájdete v časti 7.6. Zmena typu dátového toku uzavrie aktuálny súbor.

### 7.3. Záznam I/Q pri príjme DRM

**Shift+R** v oboch režimoch DRM spúšťa a končí diagnostickú nahrávku I/Q WAV. R nezávisle ovláda nahrávanie programu. V miestnom DRM sa ukladajú presne vzorky pre dekodér, aj pred synchronizáciou. Pri serverovom DRM Studio potrebuje ďalší kanál toho istého Kiwi na rovnakej frekvencii. Ak ho server odmietne, počúvanie pokračuje. Cez Shift+D môžete prejsť na miestne DRM a nahrať I/Q z jediného kanála. V priečinku nahrávok hľadajte **Kiwi_IQ_**. Preladenie alebo zmena režimu diagnostický záznam ukončí.

### 7.4. Vyrovnávacia pamäť pri slabšom pripojení

**F12** počas počúvania FM-DX aj KiwiSDR prepína väčšiu zvukovú vyrovnávaciu pamäť. Predvolene je vypnutá. V **Nástroje → Možnosti → Rozšírené** vyberte maximálnu rezervu prehrávania od **250 do 4000 ms**. Predvolená hranica je 1500 ms. Studio si na začiatku ponechá v rezerve približne 80 % nastavenej dĺžky. Pri limite 4 s začne približne na 3,2 s a po výpadkoch môže rezervu zväčšiť.

Pri zapnutej väčšej pamäti a voľbe **Postupne skracovať oneskorenie** Studio spotrebuje jeden rámec PCM navyše na 32 výstupných rámcov, pri veľkom oneskorení na 16. Zvuk sa zrýchli o 3,125 % alebo 6,25 % a jeho výška mierne stúpne. Front pojme až 30 sekúnd oneskoreného zvuku. **F6** oznámi jeho dĺžku. Nahrávka si zachová pôvodnú rýchlosť.

Na tej istej karte vyberáte zvukový stream FM-DX. Automatická voľba začne s 3LAS MP3. Keď sa otvorí zvukové spojenie, ale neprichádza MP3, skúsi 3LAS WAV. Jeden z formátov môžete vybrať aj napevno. WAV (PCM) musí povoliť prevádzkovateľ. Nahrávka sa ukladá vo formáte prijímaného streamu. Zmenu počas nahrávania Studio uplatní pri ďalšom spustení prehrávania.

### 7.5. Potlačenie šumu pri stereofónnom príjme FM

V **Nástroje → Možnosti → Potlačenie šumu FM** zapnete miestny filter. V novom profile je vypnutý. Posluch odstránenej zložky vám umožní zistiť, čo filter odobral. Ak v nej zreteľne počujete hudbu či hlas, znížte silu redukcie. Pri 48 kHz pridá filter asi 85 ms oneskorenia. Nahrávky MP3 a WAV si zachovávajú pôvodný zvuk zo servera. Pri počúvaní FM stlačte **N** alebo **Shift+N**. Studio oznámi, či je filter zapnutý. V okne Kiwi skratka **Shift+N** prepína potlačenie šumu AM.

Tabulátor prechádza medzi posúvačmi. Šípky menia hodnotu o jeden krok, Page Up/Down o desať a Home/End na krajnú hodnotu. Zapnutie, prepnutie posluchu rozdielu a pohyb posúvačov počujete hneď. OK uloží nastavenia, Zrušiť alebo Esc obnoví pôvodný zvuk. Ak sú ľavý a pravý signál zhodné, rozdiel môže byť tichý. Vypnutím posluchu odstránenej zložky sa vrátite k programu.

- **Ochrana zvuku v stereu**. Vyššia hodnota lepšie zachová hudbu, ale prepustí viac šumu. Rozsah 0–100 %, predvolené 25 %.
- **Rozpoznanie hlasnejšieho šumu**. Zvýšte hodnotu, ak filter prehliada hlasnejší šum. Rozsah 0–5×, predvolené 2×.
- **Sila potlačenia šumu**. Vyššia hodnota viac stlmí rozpoznaný šum. Rozsah 0–300 %, predvolené 150 %.
- **Čas merania šumu**. Kratší čas zrýchli reakciu. Dlhší čas vyrovná tlmenie. Rozsah 0–10 000 ms, predvolené 2500 ms. Do 1000 ms je krok 50 ms, vyššie 100 ms.
- **Reakcia na kolísanie šumu**. Pri stálom šume zvoľte nízku hodnotu. Pri rýchlom kolísaní ju zvýšte. Rozsah 0–100 %, predvolené 7,5 %.

### 7.6. Miestne potlačenie šumu AM

Ak chcete porovnať zrozumiteľnosť reči s filtrom a bez neho, pri príjme AM alebo synchrónnej AM na rovnakej stanici stlačte **Shift+N**. Začnite predvolenými hodnotami a meňte vždy iba jeden parameter. Ak chýbajú konce slov alebo hlas znie kovovo, znížte útlm.

**Shift+N** prepína filter v okne Kiwi. Nastavenia sú v **Nástroje → Možnosti → Potlačenie šumu AM**. V novom profile je vypnutý. Pracuje v AM vrátane širokej aj úzkej a v režimoch SAM, SAL, SAU, SAS a QAM. Pri stereu sa každý kanál spracúva samostatne.

Pre posluch v režime IQ si môžete zvoliť priame stereo I/Q (predvolené), miestny obálkový detektor AM alebo bez filtra stereo I/Q a s filtrom AM. Pri poslednej možnosti Shift+N prepína pôvodné stereo a odšumenú AM. Pri voľbe detektora zostáva v oboch polohách tá istá detekcia AM, čo uľahčí porovnanie. IQ WAV vždy obsahuje pôvodné dvojice vzoriek. V AM/SAM sa zvuk zapisuje pred miestnym filtrom.

Na začiatok je nastavený SPP-MMSE, časové vyhladzovanie 1D s malým oneskorením, okno 32 ms a útlm 12 dB. K dispozícii sú aj odhady podľa Brandta a Martina, 1D s predstihom, NLM 2D, NLM s DFTT a BM3D. Dvojrozmerné metódy viac zaťažujú procesor. Počas samotného rušenia zvoľte **Zachytiť profil šumu (2 s)**. Tlačidlo zapne filter a zvolí nameraný profil. Stav vedľa tlačidla potvrdí dokončenie. Po preladení v rovnakom prijímacom reťazci sa dá profil použiť znova. Po novom pripojení, zmene usporiadania analýzy alebo počtu spracúvaných kanálov ho zachyťte znova.

V poli **Parameter filtra** vyberte nastavenie a Tabulátorom prejdite na posúvač. Šípky menia hodnotu o krok, Page Up/Down o desať a Home/End ju nastavia na hranicu rozsahu. Nastaviť sa dá útlm širokopásmového a tónového rušenia v dB, vyhladenie, bielenie zvyškového šumu, ochrana signálu maskovaním, sila odčítania, riadenie odhadu, posuny oboch profilov, korekcia DFTT aj dĺžka okna. Po zapnutí krivky upravíte redukciu pri 250 Hz, 1 kHz, 3 kHz a 6 kHz. Kladná hodnota ju v danom pásme zvýši. Zachovanie prechodových javov pomáha udržať nábeh zvuku. Posluch odstránenej zložky odhalí, koľko reči alebo hudby filter odoberá. Zmeny počujete hneď. OK ich uloží, Zrušiť obnoví predchádzajúce hodnoty.

## 8. Riešenie problémov

### 8.1. Pripojenie zlyhalo

**Ctrl+Shift+R** znovu pripojí súčasný prijímač Kiwi alebo FM-DX. Ak Kiwi odmietne pripojenie alebo ukončí reláciu, dôvod si prečítate v dialógu spojenia. Enter ho zatvorí. Pri nečinnosti a limite za 24 hodín Studio uvedie počet minút, ktorý poslal server.

Tabulátorom prejdite na **Servery KiwiSDR** a šípkami vyberte riadok. V podrobnostiach servera prečítate aj skryté stĺpce. Filter voľných kanálov vychádza zo stavu v katalógu. Kanál prideľuje prijímač pri pripojení. Keď Kiwi ponúkne otvorenie v prehliadači, tlačidlom Zrušiť alebo klávesom Esc sa vrátite na vybraný prijímač v zozname. Ak spojenie s prijímačom vybraným zo zoznamu alebo z obľúbených zlyhá, zatvorte hlásenie. Ak je prijímač stále v zozname, vrátite sa na jeho riadok. Ak sa spojenie s ručne zadanou adresou nepodarí, Studio otvorí naposledy použitý zoznam pre daný typ prijímača. Pri prvom použití otvorí hlavný zoznam.

**Výrazne upravené servery FM-DX nemusia so Studiom fungovať.** Studio používa štandardný protokol FM-DX Webservera. Ak prevádzkovateľ zmenil prenos zvuku, povely na ladenie alebo prenos RDS, niektoré funkcie môžu byť nedostupné. Niekedy sa nepodarí ani nadviazať spojenie.

Adresa bez predpony používa v Ctrl+U aj v obľúbených HTTP. Môžete napísať http:// alebo https://. Ak automatická detekcia zistí **ext_api=0**, Studio ponúkne otvorenie webu prijímača. Enter na príslušnom tlačidle otvorí web, Esc vás vráti k adrese. V miestnej sieti prijímača môžete zvoliť **Pripojiť v Studiu**, pokiaľ prevádzkovateľ povoľuje miestne aplikácie. Ak brána odpovedá, no odmietne zvukové spojenie, uvidíte kód HTTP a tlačidlo na otvorenie pôvodnej adresy.

V okne **Čakáreň KiwiSDR** stlačte **Enter** na tlačidle **Zaradiť sa do radu**. Pomocou **Tab** prejdite na **Stav radu** a zistite svoje poradie. Po pridelení kanála sa prehrávanie spustí automaticky. Tlačidlo **Opustiť rad** ponechá čakáreň otvorenú. **Esc** vás vráti do zoznamu prijímačov.

Neohlásený časový limit sa týka dĺžky počúvania. Okamžité `too_busy` zvyčajne znamená, že Kiwi nemohol prideliť kanál. Asi po desiatich sekundách môže prijímač pre limit aplikácií `ext_api` počúvanie ukončiť. Prehliadač pritom môže fungovať. Číslo za `too_busy=` závisí od dôvodu odmietnutia a neudáva počet voľných miest.

Ak sa WebSocket SND otvorí bez údajov, Studio nadviazalo spojenie, ale ešte nedostalo odpoveď od Kiwi. Aktuálne údaje získate voľbou **Zistiť stav**. Celkový počet zahŕňa aj používateľov prehliadačov, takže z neho nemožno určiť presný počet voľných kanálov pre aplikácie. V prípade potreby vyberte iný prijímač.

Pri verejnom KiwiSDR ponechajte adresu a port z katalógu. Studio automaticky overí presmerovania. Ak proxy server Kiwi neodpovedá, Studio môže overiť ten istý prijímač cez druhý proxy server. S uloženým heslom zostane pri pôvodnej adrese. Chyba **12002** s údajom `/status` znamená, že vypršal čas na získanie stavu prijímača. Studio v tejto fáze ešte neobsadilo zvukový kanál.



### 8.2. Ladenie FM-DX je zamknuté

Označenie **Iba správca** pri názve prijímača znamená, že spoločné nastavenia môže meniť správca. Iný zámok vyžaduje heslo na ladenie. Ak platí pre vašu reláciu, Studio to oznámi asi po 2,5 s. Ďalej môžete počúvať, čítať RDS, meniť miestnu hlasitosť a nahrávať. O obnovení prístupu sa dozviete aj pri vypnutých bežných oznamoch.

Ak máte heslo, stlačte **Ctrl+B**, skontrolujte zobrazenú adresu, zadajte heslo a potvrďte. Výsledok nájdete v stave spojenia. Pri zámku správcu potrebujete jeho heslo. Prihlásenie platí pre danú reláciu.

### 8.3. Zvuk chýba alebo vypadáva

Skontrolujte **F6**, stlmenie (**M**) a výstupné zariadenie (**Alt+D**). Pri výpadkoch skúste **F12**. V DRM overte cez **X** zvolenú službu. Pre miestne DRM rozbaľte celý priečinok `drm`. Pri HD Radio overte, či máte súbor `hd/KiwiHd.exe` a či merače v okne **X** hlásia dekódovaný zvuk. Samotný názov stanice potvrdzuje len príjem identifikačných údajov.

### 8.4. Chýbajúca reč alebo polia

Po pripojení skúste **F3** a potom **F2** na automatické oznamy. Skontrolujte reč a viditeľnosť polí podľa kapitoly 2. Vedľa EXE ponechajte Tolk.dll a specbleach.dll.

## 9. Klávesové skratky

### 9.1. Pripojenie a počúvanie

- **Ctrl+O** — katalóg.
- **Ctrl+U** — adresa.
- **Ctrl+H** — história.
- **Ctrl+L** — frekvencia.
- **Ctrl+F** — uložiť medzi obľúbené.
- **Ctrl+Shift+F** — otvoriť obľúbené.
- **Ctrl+P** — prehrať alebo zastaviť.
- **M** — stlmenie.
- **R** — spustiť alebo ukončiť nahrávanie.
- **Ctrl+Shift+R** — znova pripojiť.

### 9.2. Oznamy a pomocník

- **F1** — pomocník, 1–9 pre kapitoly.
- **F3** — frekvencia a PS.
- **F4** — PI a RadioText, služba DRM alebo údaje o programe HD Radio.
- **F5** — parametre príjmu alebo kvalita HD Radio.
- **F6** — prehľad.

### 9.3. Skratky prijímača

- **Shift+H** zapne HD Radio na Kiwi. **X** otvorí programy a merače, **F4** číta údaje a **A** obnoví AM. **F5** číta kvalitu, **F6** otvorí správu a **Shift+R** nahráva I/Q.
- **FM-DX** — A pre anténu, S pre mono alebo automatické stereo, N pre potlačenie šumu, Ctrl+I pre denník.
- **KiwiSDR** — A pre AM, S pre SAM, Shift+S pre synchrónne režimy, W na resetovanie PLL, L pre LSB, U pre USB, Shift+T pre Auto Notch, Shift+N pre potlačenie šumu AM.
- **DRM** — D na serveri, Shift+D miestne, X pre služby, Ctrl+1 až Ctrl+4 na výber služby, Shift+R pre záznam I/Q.

## Autori

Copyright 2026 by Pompsoft, Patryk Faliszewski. Portions copyright 2026 TD Programs. [Web TD Programs](https://tdprograms.ovh/)
