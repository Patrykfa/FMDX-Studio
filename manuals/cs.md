# FMDX Studio 0.6 beta 1. Uživatelská příručka

FMDX Studio umožňuje poslouchat internetové přijímače FM-DX a KiwiSDR a ovládat je z klávesnice. Pro 64bitové Windows 10 nebo 11 můžete použít vydání x64, pro 32bitové Windows zvolte x86. Rozbalte celý archiv a spusťte FMDXStudio.exe.

Pro VKV a RDS vyberte FM-DX. Na KiwiSDR máte vlastní kanál pro příjem dlouhých, středních nebo krátkých vln. Příjem závisí na místě a anténě vzdáleného přijímače.

V nápovědě **F1** přejdete číslicí **1–9** na kapitolu. **Ctrl+Home** vás vrátí na obsah. **Esc** zavře nápovědu.

**Obsah**

- [1. První poslech](#1-první-poslech)
- [2. Klávesnice, řeč a braillský řádek](#2-klávesnice-řeč-a-braillský-řádek)
- [3. Vyhledání a uložení přijímače](#3-vyhledání-a-uložení-přijímače)
- [4. Příjem FM-DX](#4-příjem-fm-dx)
- [5. Poslech na KiwiSDR](#5-poslech-na-kiwisdr)
- [6. Digitální rádio DRM](#6-digitální-rádio-drm)
- [7. Zvukový výstup a nahrávání](#7-zvukový-výstup-a-nahrávání)
- [8. Řešení potíží](#8-řešení-potíží)
- [9. Klávesové zkratky](#9-klávesové-zkratky)

## 1. První poslech

Ověřte, že vedle souboru `FMDXStudio.exe` jsou složky `hd` a `drm`. Studio je potřebuje k příjmu HD Radio a místnímu dekódování DRM.

### 1.1. První poslech na FM-DX

1. Přes **Ctrl+O** zvolte **FM-DX** a šipkami vyberte zemi.
2. Tabulátorem přejděte na servery, vyberte přijímač a stiskněte Enter. Známou adresu zadejte přes Ctrl+U jako hostitele s portem nebo celé HTTP/HTTPS URL.
3. Uslyšíte právě naladěnou stanici. Ctrl+šipka nahoru/dolů mění hlasitost a **Ctrl+P** zastaví či obnoví poslech.

Přijímač sdílejí všichni posluchači, včetně naladění, filtru a antény. V seznamu před připojením otevřete přes Shift+F10 kontrolu stavu. Dozvíte se počet posluchačů, kmitočet, sílu signálu a RDS.

### 1.2. Poslech AM na KiwiSDR

1. Stiskněte **Ctrl+O** a vyberte **KiwiSDR**. Vyhledávat můžete podle části názvu, obce, adresy, lokátoru nebo popisu antény.
2. Tabulátorem přejděte na seznam, vyberte přijímač s volným kanálem a stiskněte **Enter**.
3. Stiskněte **Ctrl+L**, zadejte kmitočet vysílající stanice v kHz a potvrďte klávesou **Enter**. Například 6070 znamená 6,070 MHz.
4. Klávesou **F5** ověřte druh příjmu. Podle potřeby přejděte klávesou **A** na AM. **F3** přečte kmitočet.

### 1.3. Hlasitost, zastavení a ukončení

**Ctrl+P** zastaví poslech a uvolní kanál Kiwi. Další Ctrl+P naváže spojení se současným nastavením. Ctrl+šipka nahoru/dolů mění hlasitost, M ztlumí zvuk, Alt+D vybere výstup pro toto spuštění a Ctrl+F4 zavře přijímač.

Příkaz pro opětovné připojení v nabídce **Nástroje** obnoví přerušené spojení. **Ctrl+F4** zavře přijímač, hlavní okno zůstane otevřené. **Alt+F4** v hlavním okně ukončí Studio.

## 2. Klávesnice, řeč a braillský řádek

### 2.1. Nápověda a ovládání

**Alt** nebo **F10** přejde na nabídku **Soubor**. Šipkami vlevo a vpravo procházíte další nabídky. **F1** nebo **Nápověda → Uživatelská příručka** otevře tento text v jazyce rozhraní. Kurzor stojí na začátku pole jen pro čtení. Čtěte šipkami, na začátek či konec přejděte pomocí **Ctrl+Home** nebo **Ctrl+End** a výběr zkopírujte přes **Ctrl+C**. **Esc** příručku zavře. V nabídce **O programu** najdete verzi a architekturu. Polská příručka je v souboru instrukcja.md, ostatní jazykové verze ve složce manuals.

V nabídce **Zobrazení → Pole FM-DX** nebo **Pole KiwiSDR** zvolte zobrazená pole. Tabulátor skrytá pole přeskočí a jejich zkratky zůstávají funkční.

### 2.2. Čtení na vyžádání

- **F3** přečte aktuální kmitočet a u FM-DX také PS, pokud je stanice vysílá. Rozepsaný kmitočet nejprve potvrďte Enterem.
- **F4** u FM-DX přečte PI a RadioText. V obou režimech DRM ohlásí název vybrané služby a její datový tok v kbit/s, pokud ho dekodér zná. V HD Radio přečte údaje o programu včetně interpreta a názvu skladby, pokud je stanice vysílá.
- **F5** ohlásí pásmo, šířku filtru, anténu a mono/stereo. U Kiwi ohlásí druh provozu, například AM, SAM nebo USB. V HD Radio ohlásí kvalitu příjmu.

Nechte kurzor v poli RDS a sledujte změny na braillském řádku. Víceřádkovým textem procházíte šipkami a výběr kopírujete přes Ctrl+C. V PS, PI a RT šipka dolů na posledním řádku při zapnuté řeči přečte aktuální hodnotu. Měřidla se obnovují asi po půl sekundě i v právě vybraném poli. **F6** pořídí neměnný přehled s tlačítkem pro zkopírování RDS.

### 2.3. Automatická hlášení

- **F2** přepíná automatické hlášení kmitočtu.
- **F7** přepíná automatické hlášení PS, **F8** RadioTextu a **F9** vysílače.

Nový stav uslyšíte ihned. Najdete jej také v nabídce **Zobrazení** a v možnostech automatického hlášení. Studio si nastavení pamatuje. F3 až F5 lze kdykoli vyžádat i při vypnuté automatice. Seznam šířek filtru, antén nebo druhů provozu rozbalíte pomocí **Alt+šipka dolů**.

V možnostech automatického hlášení zvolte automatiku, SAPI, NVDA, JAWS nebo vypnutí řeči Studia. U vynuceného SAPI vyberte nainstalovaný hlas, rychlost, výšku a hlasitost. Můžete zapnout libovolná z 20 polí. Patří sem kmitočet, PS, PI, RT, šířka filtru, anténa, režim příjmu, hlasitost, síla signálu, ACI, CCI, aktuální šířka pásma, počet posluchačů, vysílač, obě skupiny údajů RDS, iMS, EQ, stav spojení a deemfáze Kiwi. iMS a EQ mají samostatné volby. V novém profilu jsou všechna automatická hlášení polí vypnutá. Braillský řádek přijímá údaje průběžně. Řeč chvíli čeká na další části PS nebo textu a pak hlášení zařadí do fronty.

Zapnete-li hlášení **Vysílač**, Studio přečte v jazyce rozhraní nejpravděpodobnější shodu. Uvede dostupné údaje o stanici, výkonu, stanovišti, vzdálenosti a směru. Všechny shody najdete v poli vysílače a v přehledu **F6**.

Po připojení sbírá Studio údaje asi 0,65–1,5 s. Za oznámením o spojení následují dostupná zaškrtnutá pole, nejprve samotný kmitočet s jednotkou. Před krátkým názvem stanice zazní „PS“. Později přijatý RadioText se přečte po sestavení. Stav připojení obsahuje i stav přehrávání. Chyby zvuku se hlásí.

### 2.4. Jazyk a spuštění

Na kartě **Obecné** nastavíte jazyk a připojení k poslednímu přijímači při spuštění. Na výběr je polština, britská angličtina, čeština, němčina, slovenština a ukrajinština. Výchozí je prázdné okno. Ctrl+Tab přechází mezi kartami, mezerník přepíná zaškrtnutí, OK změny uloží a Storno je zahodí.

## 3. Vyhledání a uložení přijímače

### 3.1. Katalog FM-DX

Země lze seřadit abecedně nebo podle počtu přijímačů. Zaškrtávacím políčkem skryjete zamčené a nedostupné servery. Studio uloží obě volby i při návratu přes Esc. Vyhledávání prochází názvy ve všech zemích a respektuje zvolený filtr. Napište část názvu a Tabulátorem přejděte na výsledky. Podrobnosti uvádějí popis, rozsah ladění, polohu a zveřejněný kontakt.

### 3.2. Katalogy a filtry KiwiSDR

V katalogu **Alt+I** vybere KiwiSDR, **Alt+K** přejde na výběr katalogu, **Alt+2** přepne filtr I/Q 20,25 kHz a **Alt+L** přepne filtr přijímačů bez časového limitu v celosvětovém seznamu.

V poli katalogu vyberte **RX-TX — všechny země** pro všechna místa označená na mapě RX-TX jako KiwiSDR. Vyberte zemi ze seznamu nebo napište do hledání její název či kód. Celkový přehled zahrnuje i místa bez určené země. Studio volbu uloží. Celosvětový katalog KiwiSDR přepne zpět na seznam AetherSDR s filtry časového omezení, volných kanálů, API a I/Q 20,25 kHz.

Filtr **20,25 kHz I/Q** vybere přijímače označované jako „20 kHz“. Dalším filtrem omezíte výběr na kanály přístupné přes API. Lze je kombinovat s volnými kanály a s hledáním obce. Filtr bez časového limitu v celosvětovém seznamu vynechá omezení nečinnosti i denní limit poslechu z jedné IP a také záznamy, kde údaje chybějí nebo není uveden druh omezení. Samotné maskované kmitočty průchodu filtrem nebrání. Volby se ukládají.

RX-TX uvádí polohy podle vlastního seznamu. Prázdný výsledek znamená, že žádný záznam neodpovídá zemi a hledanému textu. Vybraný KiwiSDR nebo kompatibilní Web-888 Studio prověří po stisku **Připojit**. **status=private** znamená, že provozovatel vypnul zveřejnění v oficiálním katalogu. Studio přesto požádá o zvukový kanál. Přijímač může požadovat heslo, mít obsazeno nebo omezovat dobu poslechu. Obnovením načtete katalog znovu.

V celosvětovém katalogu volba **Méně uživatelů než kanálů API** (**Alt+M**) vybere přijímače s volným kanálem a celkovým počtem uživatelů nižším než limit pro aplikace. Lze ji spojit s filtrem časového limitu. Protože se počítají i prohlížeče, mohou některé dostupné přijímače chybět.

V katalogu nebo oblíbených položkách stiskněte na vybraném Kiwi **Shift+F10** a zvolte **Zjistit stav**. Studio načte `/status` bez obsazení zvukového kanálu. Šipkami si přečtete aktuální počet uživatelů, limit API a údaje o časovém limitu. **Esc** vás vrátí do seznamu.

Chcete-li skrýt položky s určitým názvem nebo částí adresy, napište těsně před hledaný text znaménko minus. Ostatní filtry zůstanou v platnosti.

### 3.3. Sloupce a řazení

Na seznamu stiskněte **Shift+F10** nebo klávesu místní nabídky a zvolte **Výběr a pořadí sloupců**. Vyberte sloupec a Tabulátorem přejděte na jeho zobrazení nebo posunutí nahoru či dolů. **Uložit** zachová rozložení.

Přes **Shift+F10** zvolte řazení podle sloupce. Nový sloupec se řadí vzestupně. Pro nejlepší poměr signálu k šumu nahoře vyberte celkové SNR / KV a potom sestupné řazení. Opětovné kliknutí na záhlaví obrátí směr. Nabídka označuje sloupec i směr, výběr zůstává na témže přijímači a Studio si řazení pamatuje.

V podrobnostech a nabídce sloupců jsou symboly popsané slovy. Nota znamená I/Q 20,25 kHz, parabola korekci hodin podle GPS, přesýpací hodiny časový limit, přeškrtnutý kruh maskované kmitočty, rádio dekodér DRM na přijímači a sloupky přepínač antén. Spirála u slova Wideband označuje širokopásmový režim, u čísla jako D11.8 verzi Debianu. Samotné „Limits“ značí omezení bez upřesnění.

### 3.4. Adresy a historie

Enter na přijímači spustí poslech. Vlastní adresu zadejte přes **Ctrl+U**, například radio.example:8073 nebo celé URL. Typ serveru se standardně rozpozná automaticky. Při neúspěchu adresa zůstane v poli a můžete sami vybrat FM-DX nebo KiwiSDR. Přijímač označený pro poslech v prohlížeči otevřete z místní nabídky.

V okně **Ctrl+U** otevřete šipkou dolů nebo **Alt+dolů** seznam posledních 20 adres. Můžete také napsat novou adresu. **Ctrl+H** zobrazí posledních 10 přijímačů použitých z katalogu. Šipkami vyberte přijímač, Enter se připojí a Escape seznam zavře. Po potvrzeném příjmu se uloží i typ přijímače.

### 3.5. Oblíbené a hesla

**Ctrl+F** uloží mezi oblíbené aktuální kmitočet, nastavení přijímače a heslo použité k přihlášení. Studio změnu krátce oznámí. Pro jeden přijímač lze uložit více kmitočtů.

**Ctrl+Shift+F** otevře oblíbené servery i z ovládacích prvků obou přijímačů. Šipkami vyberte přijímač a stiskněte Enter. Esc vás vrátí k poslechu.

**Ctrl+C** na přijímači zkopíruje adresu a **Ctrl+F** ho přidá do oblíbených. Místní nabídka (Shift+F10 nebo klávesa Menu) nabízí také zjištění polohy a otevření webu. V oblíbených lze přidat název a adresu ručně. **Ctrl+E** upraví vybraný záznam. **Delete** požádá o potvrzení smazání.

Při ručním přidání nebo úpravě pomocí Ctrl+E můžete vyplnit pole **Heslo (nepovinné)**. FM-DX vás automaticky přihlásí. Ve stavu připojení uvidíte, zda vám server povolil ladění, nebo přidělil práva správce. U Kiwi použijte heslo pro poslech. Windows chrání uložené heslo pro váš účet a váže ho na adresu a typ přijímače. Chcete-li ho odebrat, stiskněte Ctrl+E, vymažte pole a změnu uložte. Při změně adresy nebo typu zadejte heslo znovu. Máte-li více oblíbených položek se stejnou adresou, vyberte záznam pro požadovaný účet.

## 4. Příjem FM-DX

### 4.1. Ladění v MHz

- Kmitočet můžete začít psát kdekoli v okně přijímače, třeba i při čtení PS nebo síly signálu. Ve FM-DX zadejte 875 pro 87,5 MHz nebo 0,225 pro 225 kHz. U Kiwi zadávejte kHz. V polích pro dolní a horní mez filtru číslicemi upravíte příslušnou mez.
- **Ctrl+L** označí kmitočet. Zadejte například 101.1, 101.15, 102,3, 104,900 nebo 98 a potvrďte Enterem. Esc nebo přechod do jiného pole rozepsanou hodnotu zahodí.
- **[** a **]** v celém okně ladí dolů a nahoru po celém rastru. Se Shiftem ladí po 0,01 MHz.
- V poli kmitočtu ladí šipky nahoru/dolů po 0,01 MHz, vpravo/vlevo po celém rastru. V běžném pásmu VKV je rastr 0,1 MHz, v pásmu OIRT od 65,90 do 74,00 MHz je 0,03 MHz.

V poli kmitočtu zadejte hodnotu a stiskněte **Enter**. Studio ji celou označí, takže další číslicí rovnou začnete nový kmitočet.

### 4.2. Anténa, stereo a filtry přijímače

- **A** vybere další anténu. **S** přepíná vynucené mono a automatické stereo.
- **Minus** a **rovnítko** v číselné řadě volí předchozí a následující šířku filtru. Klávesa s obráceným apostrofem vedle 1 vybere Auto, pokud je dostupné. Šířku můžete vybrat i ze seznamu.
- **Q** ovládá iMS pro omezení zkreslení vícecestným příjmem. **W** ovládá EQ (cEQ), který může zúžit pásmo pod 56 kHz. Oba jsou v nabídce Nástroje. **F6** přečte poslední hlášený stav.

Údaje se obnoví, až změnu potvrdí tuner, také když přeladí jiný posluchač. Chybí-li potvrzení asi 2,5 s, Studio to uvede ve stavu připojení.

Můžete zapnout iMS, EQ, oba filtry nebo oba vypnout. **Q** zachová nastavení EQ a **W** nastavení iMS. Přijímač dostává obě nastavení současně. Pokud změní i druhý filtr, Studio volbu jednou zopakuje. Jestliže ji přijímač nepotvrdí, Studio ohlásí poslední známý stav obou filtrů a zobrazí ho ve stavu připojení.

Některé přijímače hlásí neznámý stav. Pokud jste v této relaci druhý filtr ještě nenastavili, Q nebo W nabídne výběr obou filtrů. Šipkami vyberte oba vypnuté, pouze iMS, pouze EQ nebo oba zapnuté. Enter volbu odešle, Esc dialog zavře. Jsou-li neznámé oba stavy, Q předvolí iMS a W EQ. Dokud spojení trvá, další stisky vycházejí z vaší volby, pokud tuner dál nehlásí jednoznačný stav. Zaškrtnutí nabídky však vychází z hlášení tuneru. Samotné připojení nastavení nemění.

U přijímačů TEF668x s rozpoznaným firmwarem lze na dlouhých, středních a krátkých vlnách vybrat šířku filtru 3, 4, 6 nebo 8 kHz. Po přeladění na OIRT nebo FM se vrátí filtry pro FM. Pokud server pouze hlásí aktuální šířku, u hodnoty je uvedeno „jen pro čtení“.

V nabídce **Nástroje → Nastavení přijímače pro AM** lze změnit práh AGC na anténním vstupu. Stupeň 0 má nejvyšší práh (102 dBµV), stupeň 3 nejnižší (94 dBµV). Při nižším prahu se u silných signálů začne dříve snižovat zesílení. U kompatibilních přijímačů s firmwarem FM-DX-Tuner lze nastavit také útlum 0 až 36 dB po 6 dB. Přeladěním se vrátí na 0 dB. Server hlásí stupeň AGC, nastavený útlum ale nezobrazuje. **CCI** ukazuje rušení na stejném kanálu. Klávesy **Q** a **W** ovládají filtry pro FM a OIRT.

### 4.3. Čtení RDS a určení vysílače

V poli vysílače čtěte po řádcích název programu, stanoviště, vyzářený výkon ERP v kW, polarizaci, vzdálenost a azimut od vzdáleného přijímače. Server může dodat i PI z databáze, shodu podle hlavního nebo regionálního PI, ID a skóre. Vyšší skóre řadí daný vysílač výše podle algoritmu serveru. Tentýž program může mít více stanovišť se stejným PI i kmitočtem.

V **Nástroje → Možnosti → Pokročilé** zvolte počet shod pro PI, tedy **1, 2, 3 nebo všechny**. Výchozí je jedna. Volba platí i pro F6 a kontrolu stavu z katalogu. První se započítává hlavní shoda serveru. Pokud server vrátí jediné stanoviště, uvidíte vždy jen to.

V technických údajích RDS najdete **Metodu AF**. Metoda A vysílá jeden seznam. Metoda B páruje každý alternativní kmitočet s referenčním kmitočtem. Neurčená metoda znamená, že chybí průkazná posloupnost skupin 0A. To bývá u serverů poskytujících hotový seznam AF. Jeho položky lze přesto naladit. „Žádné AF“ znamená, že stanice výslovně vyslala kód pro žádné alternativy.

### 4.4. Deník příjmu FM-DX

**Ctrl+I** zapíše právě naladěnou stanici, i když je automatický zápis vypnutý nebo jste zastavili zvuk. Studio potvrdí zápis, případně oznámí, že stanice už v deníku je. Pro ruční zápis stanice bez RDS stačí kmitočet potvrzený přijímačem.

V **Nástroje → Možnosti → Deník příjmu** zapněte automatický zápis zachycených stanic FM-DX. Ve výchozím nastavení je vypnutý. Zvolte TXT s tabulátory nebo CSV s čárkami. Složku můžete napsat nebo vybrat tlačítkem. Prázdné pole znamená složku **fmdx logs** v pracovním adresáři programu. Složka i soubor vzniknou při prvním zápisu.

Výchozí sloupce jsou kmitočet v MHz, PI, PS, anglický popis vysílače ve stejném znění jako při hlasovém hlášení a okamžitá síla signálu v dBf. Mezerníkem můžete jednotlivé sloupce zapnout či vypnout. Přidat lze čas v UTC, ID vysílače podle FMListu, RadioText, kód země ITU, alternativní kmitočty, stereo/mono a přijímací anténu. Prázdná buňka znamená chybějící údaj.

Studio rozeznává opakovaný příjem podle kmitočtu, PI a ID vysílače. Chybí-li ID, použije dvojici PI a PS. Pokud databáze nevrátí popis, vyplní PS i do sloupce vysílače. Proměnlivé PS tak někdy vytvoří více záznamů stanice mimo databázi. Ruční i automatický zápis používají tutéž kontrolu, i když identifikační sloupce skryjete.

Název souboru tvoří název serveru bez nevhodných znaků a datum a čas připojení v UTC. Každé nové spojení má vlastní deník. Po změně složky, formátu nebo sloupců se při dalším zápisu otevře nový soubor. Shodné názvy Studio rozliší číslem.

### 4.5. Pole přijímače v pořadí tabulátoru

Tabulátor postupuje seznamem dolů, Shift+Tab se vrací zpět.

1. **Přehrát nebo Zastavit** označuje dostupnou akci. RDS i měřidla se dál aktualizují po zastavení zvuku.
2. **Kmitočet (MHz)** slouží i k ručnímu ladění.
3. **RDS PI** je identifikační kód programu.
4. **RDS PS** je krátký název stanice.
5. **RDS RT** obsahuje RadioText, například skladbu, interpreta nebo sdělení stanice.
6. **RDS – program a doprava** uvádí TP, TA, hudbu/řeč a typ programu PTY. TP označuje program s dopravními hlášeními, současné TP a TA právě vysílané hlášení. TA bez TP odkazuje přes EON na jiný program s dopravními informacemi. U něj můžete přečíst jeho PI, PS, dopravní příznaky a ohlášené kmitočty.
7. **RDS – technické údaje** zahrnují jazykový kód LIC (0x20 je polština), kód země CI a rozšířený ECC, alternativní kmitočty, dlouhý název, čas vysílatele a ID dalších služeb. Číslo EWS z identifikační skupiny označuje výstražný kanál. Samo o sobě nehlásí poplach.
8. **Šířka filtru** nabízí podporované hodnoty nebo údaj „nepodporováno“.
9. **Anténa** obsahuje vstupy ohlášené přijímačem nebo údaj o nedostupnosti.
10. **Síla signálu** je v dBf.
11. **ACI** pomáhá posoudit rušení ze sousedního kanálu.
12. **CCI** pomáhá posoudit rušení na stejném kanálu a vícecestný příjem.
13. **Aktuální šířka pásma (kHz)** udává skutečnou šířku filtru. Při automatice se mění i během poslechu.
14. **Režim příjmu** ukazuje vynucené mono nebo automatiku a případně skutečný příjem mono/stereo.
15. **Hlasitost** udává místní úroveň a ztlumení.
16. **Posluchači** udávají počet posluchačů podle serveru.
17. **Alternativní kmitočty (AF)** jsou v MHz. Procházejte šipkami, nalaďte Enterem, mezerníkem nebo jedním kliknutím.
18. **Vysílač** uvádí hlavní a další možné shody podle serveru.
19. **Stav připojení** uvádí stav přijímače, přehrávání, poslední hlášení a při nahrávání cestu k souboru.

## 5. Poslech na KiwiSDR

### 5.1. Ladění v kHz

Kiwi vám přidělí vlastní kanál. **Ctrl+L** označí kmitočet v **kHz**. Pro 225 kHz zadejte 225 (pole ukáže 225.0), pro 6,070 MHz zadejte 6070 a pro 7 100 125 Hz zadejte 7100,125. Potvrďte Enterem. FM-DX používá MHz, takže tam 225 kHz odpovídá hodnotě 0,225, pokud ji tuner podporuje.

V seznamu kroků Kiwi vyberte **Auto**. Do 110 kHz je krok 5 kHz, pak až do 1791 kHz 9 nebo 10 kHz a výše opět 5 kHz. **Z** přepíná 9/10 kHz bez změny kmitočtu.

Volba **Krok ladění** sama přijímač nepřeladí. **[** přejde na nejbližší nižší násobek kroku a **]** na nejbližší vyšší. Při kroku 9 kHz z 1000 kHz naladíte dolů 999 nebo nahoru 1008. Při kroku 10 kHz přejdete z 999 nahoru na 1000 a dále na 1010. Výchozí krok je 1 kHz. V poli kmitočtu stejně fungují šipky vlevo/vpravo. Nahoru/dolů ladí jemně po 100 Hz při kroku do 5 kHz, po 1 kHz při kroku od 9 kHz. Z 1000,45 kHz při kroku 5 kHz dostanete nahoru 1000,5 a dolů 1000,4. **Shift+[** a **Shift+]** ladí po 1 Hz.

### 5.2. Druh příjmu a šířka pásma

Režim příjmu vyberte ze seznamu nebo klávesou. Dolní a horní mez filtru se zadávají v Hz vzhledem k naladěnému kmitočtu. Potvrďte Enterem nebo tlačítkem **Naladit**. Úroveň signálu se udává v dBm. **F6** otevře textový přehled.

- **L** volí LSB, **U** USB. Z jiného režimu zvolí **A** běžnou AM s filtrem od −4900 do +4900 Hz. Další stisky zvolí širokou, úzkou a znovu běžnou AM.
- **S** zapne synchronní AM. **Shift+S** postupně vybírá SAM, SAL (dolní postranní pásmo), SAU (horní), SAS (stereo) a QAM (C-QUAM stereo). **W** v těchto režimech obnoví závěs PLL.
- **P** zužuje filtr, **Shift+P** jej rozšiřuje.

**Při stálém pískání** stiskněte **Shift+T** nebo zvolte **Nástroje → Auto Notch (KiwiSDR)**. Studio místně potlačí trvalé tóny v běžné, široké a úzké AM, SAM, SAL, SAU, USB a LSB. Nahrávka zachová původní zvuk. Filtr je ve výchozím stavu vypnutý a funguje nezávisle na potlačení šumu AM (**Shift+N**). V CW, NBFM, stereu, I/Q a digitálních režimech se nepoužívá. Může zeslabit i dlouhé hudební tóny. Pro porovnání stiskněte znovu **Shift+T**.

V nabídce **Nástroje → Možnosti → Pokročilé** přejděte tabulátorem do skupiny **Pokročilá nastavení KiwiSDR**. Najdete zde **Místní Auto Notch (Shift+T)**, synchronní AM a automatické řízení zisku (AGC). Změny potvrďte tlačítkem **OK**. Chcete-li se vrátit k původním hodnotám, stiskněte tlačítko **Obnovit výchozí nastavení KiwiSDR** a potvrďte **OK**.

- **Rychlost PLL v SAM** určuje, jak rychle smyčka sleduje nosnou. Začněte výchozí střední rychlostí. Pro slabou, stabilní nosnou zkuste **DX**. Rychlá smyčka reaguje na změny dříve. Klávesou **W** v přijímači znovu spustíte synchronizaci.
- **Potlačení pásma v SAM** platí pro SAM. Pokud slyšíte rušení na jedné straně nosné, vyberte pásmo, které chcete potlačit. Ve výchozím stavu se nepotlačuje žádné.
- **Kompenzace úniků** pomáhá vyrovnat kolísání signálu. **Blokování DC složky** odstraňuje stejnosměrnou složku. Obě volby jsou ve výchozím stavu vypnuté.

Synchronní demodulaci provádí přijímač KiwiSDR. Změny těchto nastavení proto uslyšíte i v záznamu pořízeném klávesou **Kompenzace úniků**.

### 5.3. Zesílení, komprese a deemfáze

- **Minus** sníží práh AGC o 1 dB, **rovnítko** jej zvýší. V poli prahu AGC klávesa **Page Up** sníží práh o 6 dB a **Page Down** jej zvýší o 6 dB. Šipky mění práh po 1 dB v rozsahu od −130 do 0 dB.

Ve skupině **Pokročilá nastavení KiwiSDR** nastavíte, jak zisk reaguje na kolísání signálu.

- **Přidržení AGC (Hang)** po silném signálu krátce podrží zisk. Tím může omezit nárůst šumu mezi slovy. Ve výchozím stavu je vypnuté.
- **Sklon AGC** určuje, jak se mění výstupní úroveň při růstu signálu nad prahem. Rozsah je 0–10, výchozí hodnota 6.
- **Doba návratu AGC** určuje, jak rychle se po zeslábnutí signálu obnoví zisk. Delší doba znamená menší kolísání hlasitosti. Rozsah je 20–5000 ms, výchozí hodnota 1000 ms.

V IQ, místním DRM a HD Radio přejděte tabulátorem na zesílení I/Q. Výchozí je automatické řízení AGC. Vyberte pevné zesílení 0–120 dB a dolaďte je minusem a rovnítkem po 1 dB. **Home** na seznamu obnoví AGC. Minus na začátku pole dolní meze filtru zadává zápornou hodnotu.

- **C** přepíná kompresi monofonního přenosu. Stereo a I/Q se přenášejí v plném rozlišení.
- **/** (klávesa lomítka vedle tečky) mění deemfázi vašeho kanálu. V AM, monofonních režimech SAM/SAL/SAU, SSB a CW postupně volí vypnuto, 75 µs a 50 µs. V NBFM volí vypnuto, s útlumem hloubek nebo se zachováním hloubek (+LF). Stejné volby najdete v seznamu. Pro NBFM a ostatní monofonní režimy se ukládají zvlášť.

Při zapnuté řeči lomítko ihned ohlásí vybranou deemfázi. V automatických hlášeních si ji můžete vyžádat i po připojení nebo změně režimu. Je také v přehledu F6. Od KiwiSDR 1.577 filtr pracuje na přijímači a ovlivní i monofonní WAV. V IQ, obou režimech DRM, HD Radio, SAS a QAM Studio ohlásí, že deemfáze není k dispozici.

### 5.4. HD Radio na AM

**Podpora HD Radio je ve velmi rané fázi ověřování koncepce.** I když se zobrazí název stanice, zvuk může vypadávat nebo zcela chybět. Uvítáme [vaše zkušenosti a připomínky](https://github.com/Patrykfa/FMDX-Studio/issues).

Nalaďte frekvenci stanice a stiskněte **Shift+H**. Studio zkontroluje střed pro MA3 a podle potřeby přeladí stejný kanál Kiwi na horní nebo dolní postranní pásmo MA1. Vyčkejte asi 15 sekund. Při hledání i ztrátě signálu uslyšíte ticho. Klávesou **A** v přijímači obnovíte AM na původní frekvenci.

V kanálu I/Q 12 kHz může pro základní zvuk MA1 stačit jedno čisté postranní pásmo. V poli kmitočtu ponechte kmitočet stanice. Studio posune střed kanálu Kiwi o 10 kHz při šířce 12 kHz nebo o 7,5 kHz při šířce 20,25 kHz. Skutečné naladění Kiwi ukazují měřiče. Po výběru pásma potřebuje dekodér několik sekund nepřerušovaného příjmu, aby získal data P1.

**X** otevře **Služby a data HD Radio**. Klávesou **Tab** přejdete ze seznamu programů na pole **Zvuková vrstva**, **Výběr signálu HD**, text stanice a měřiče. Šipkami nebo pomocí **Ctrl+1** až **Ctrl+8** vyberete program s dekódovaným zvukem. **F4** přečte údaje o pořadu včetně interpreta a názvu, pokud je stanice vysílá. **Esc** okno zavře. V přijímači **R** nahrává dekódovaný zvuk do WAV.

Chcete-li zůstat na jednom pásmu, přejděte ze seznamu programů dvěma stisky **Tab** na **Výběr signálu HD**. Šipkami vyberte **MA1, horní postranní pásmo**, **MA1, dolní postranní pásmo** nebo **MA3, střed**. Možnosti mimo rozsah přijímače se nezobrazí. **Home** obnoví režim **Automatický**. Automatika se obnoví také po změně frekvence stanice nebo opuštění HD.

Výchozí je základní vrstva. S I/Q 20,25 kHz můžete vyzkoušet volbu **Vylepšená, je-li dostupná** pro stejný program. Když dekódování další vrstvy selže, základní digitální zvuk pokračuje. HD2 je samostatný program. Text ukazuje aktivní vrstvu. Měřiče uvádějí naladění Kiwi, odchylku, chyby P1, pakety HDC a stav P3. Trénovací symboly ještě nezaručují zvuk.

V přijímači i pod **X** je název stanice v poli **Stanice (PS)**, číslo FCC Facility ID v **FCC ID (PI)** a interpret, název skladby, web a zprávy stanice v **Pořad (RT)**, pokud je stanice vysílá. V přijímači **F7** přepíná hlášení stanice a **F8** text pořadu. PI má vlastní nastavení hlášení. Dokud se nepotvrdí kód země US, má číslo stanice označení **SIS ID (PI)**.

**F5** přečte kvalitu příjmu. **F6** otevře zprávu, jejíž hodnoty se při čtení nemění. Obě klávesy fungují i pod **X**. Měřiče procházejte šipkami nahoru a dolů. Kiwi RF udává úroveň přijímače v dBm. RMS a špička I/Q se měří po zesílení v dBFS. Vyšší odhad SNR pilotů a MER je lepší. Nižší chyba vektoru EVM a odhad BER před korekcí jsou lepší. L a U označují dolní a horní postranní pásmo. Chybějící údaj neznamená nulu.

PCI P1, SIS CRC-12 a RS P1 ukazují poměr platných bloků ke všem kontrolovaným od synchronizace. RS P1 (B) počítá opravené bajty. HDC CRC-8 rozlišuje platné, vadné a chybějící pakety. HDC PCM udává podíl rámců se zvukem. Rychlosti základní vrstvy, rozšíření a součet zahrnují platná zvuková data až za 64 rámců (2,97 s). Ztráty hodnoty snižují.

Zobrazuje-li se název stanice bez zvuku, ověřte synchronizaci **P1**. Kanál P1 přenáší data základní zvukové vrstvy. Jedno postranní pásmo MA1 obsahuje polovinu kódovaných bitů, takže zbývá menší rezerva na opravu chyb. Při porovnávání pásem sledujte **SNR P1**, **MER** a podíl rámců s přehratelným zvukem v **HDC PCM**.

Režim HDC 2 (0010) umožňuje základ do 20 kbit/s a volitelné rozšíření do 16 kbit/s v MA1 nebo 20 kbit/s v MA3. SBR obnovuje vysoké kmitočty. PS u kodeku znamená Parametric Stereo. HDC využívá nástroje AAC.

Název stanice ze SIS se může objevit i při příliš slabém signálu pro zvuk. Po ztrátě synchronizace může poslední název zůstat až deset sekund s označením posledního příjmu. Přeladění ho vymaže. Automatika obvykle zkouší nalezené pásmo až 14 sekund, při stabilních tréninkových symbolech bez názvu nebo během záznamu I/Q až 25 sekund.

**Shift+R** v obou oknech spustí či zastaví záznam I/Q i před synchronizací. Po přeladění vznikne nový WAV se skutečným středním kmitočtem Kiwi v názvu. I je vlevo a Q vpravo. Po rychlém průchodu čeká při záznamu na každém pásmu bez pilotů až 15 s. Pro obě pásma počítejte asi s minutou. Ruční přeladění nebo změna režimu záznam ukončí. **R** nahrává zvuk nezávisle.

## 6. Digitální rádio DRM

### 6.1. Volba dekodéru

- **D** spouští DRM na Kiwi, pokud je dekodér povolený a volný.
- **Shift+D** vybere místní DRM. Nalaďte střed vysílání. Studio posílá I/Q do přiloženého dekodéru Dream s FDK AAC. Složku drm ponechte vedle FMDXStudio.exe. Příjem funguje i s kanály 20,25 kHz bez serverového DRM. Po synchronizaci lze poslouchat a nahrávat pořad.

Šířka I/Q určuje, zda se do kanálu vejde celé vysílání. Při 20 250 komplexních vzorcích/s žádá místní DRM rozsah −10 125 až +10 125 Hz kolem naladěného kmitočtu. Zvukové pásmo závisí i na vysílané službě. U serverového DRM s výstupem 12 kHz sahá přehrávané pásmo přibližně do 6 kHz.

Experimentální režim KCBS / EVS vyžaduje další dekodér, který není součástí běžného balíčku.

### 6.2. Služby DRM a Journaline

V okně přijímače i v okně služeb zvolíte příslušnou pozici pomocí **Ctrl+1**, **Ctrl+2**, **Ctrl+3** nebo **Ctrl+4**. Platí to pro oba dekodéry. Při jediné službě, prázdné pozici nebo opětovné volbě stejné služby se nic nezmění. Po změně služby se Journaline vrátí na úvodní stránku.

Po stisku **D** (DRM na serveru) nebo **Shift+D** (místní DRM) otevřete okno **Služby a data DRM** klávesou **X**, tlačítkem přijímače nebo z nabídky **Zobrazení**. Čtyři přepínače odpovídají místům v multiplexu. U každého uslyšíte číslo, název od vysílatele, ID a typ. Šipka nebo mezerník změní službu v dekodéru. Názvy a údaje někdy dorazí až po několika cyklech signalizace.

Z pole **Parametry multiplexu a služeb** můžete číst a kopírovat poslední přijatou konfiguraci. Při aktualizaci se zachová místo čtení i výběr. Místní dekodér ukazuje typ objektu AAC, vzorkovací frekvence jádra a výstupu, délku rámce, SBR a způsob kódování sterea. U xHE-AAC také načítá z konfigurace vyplňování šumem a nástroje rozšíření pásma. V režimu serveru závisí rozsah údajů na hlášení Kiwi.

Pole **Journaline** obsahuje nadpis a text stránky. V seznamu odkazů vyberte položku a stiskněte **Otevřít odkaz**. K dispozici jsou **Zpět** a **Hlavní stránka**. Stránky se vysílají cyklicky, takže nejdřív může přijít odkaz a teprve potom článek. Esc zavře dialog a vrátí ovládání přijímači.

### 6.3. Měřidla DRM

Při příjmu DRM přejděte Tabulátorem na **Měřiče DRM** v okně přijímače nebo služeb. Šipkami nahoru a dolů vybíráte měření počínaje SNR, MER a WMER MSC. Při změně hodnoty a popisu zůstává řádek vybraný. Chybějící údaj se označí jako nedostupný. V nabídce Zobrazení → Pole KiwiSDR můžete skrýt **Zobrazit stav připojení KiwiSDR**. Studio volbu uloží.

**SNR** udává odstup signálu od šumu. Studio ukazuje známku od 1 do 8 a odhad prahu příjmu podle modulace, šířky pásma a úrovně ochrany. Při únicích a rušení může plynulý poslech vyžadovat vyšší SNR. Bez platných údajů SDC se zobrazí rozmezí prahů a známka jen tehdy, když vychází pro všechny možné úrovně ochrany stejně.

**Úroveň mezifrekvence (IF)** ukazuje vstup demodulátoru vztažený k digitálnímu maximu. Vyšší stupeň znamená silnější signál, při 8/8 zbývá nejvýše 1 dB rezervy. MER a WMER MSC vyjadřují přesnost bodů konstelačního diagramu, při 8/8 je chyba nejmenší. IF DC udává střed signálu v mezifrekvenčním řetězci. Místní dekodér také vypíše odchylku od svých 6000 Hz.

FAC, SDC a serverový MSC uvádějí aktuální stav a počet platných hlášení z posledních 20. Hodnocení stability se objeví od čtvrtého hlášení. Místní MSC udává, zda dekodér dodal zvuk během posledních 1,5 s. Ochrana A/B popisuje zabezpečení obou částí toku podle volby vysílatele.

### 6.4. Výpadky signálu a obnovení příjmu

Při slabém signálu může místní dekodér DRM přehrát až 32 po sobě jdoucích poškozených rámců klasického AAC, pokud lze přečíst strukturu rámce a HCR dekóduje alespoň 20 % kódovaných spektrálních čar. Může být slyšet pískání a útržky řeči. Každý bezchybný rámec vynuluje čítač. Při nedostatku dat může kodek překlenout až čtyři po sobě jdoucí výpadky rámců známé délky. Při ztrátě FAC si přijímač pamatuje parametry rozpoznané služby přibližně 20 sekund. Údaje měřidel mohou během výpadku chybět.

Začněte s výchozími hodnotami. Všech 24 voleb místního DRM popisuje polská příloha `drm-ustawienia.md`.

## 7. Zvukový výstup a nahrávání

### 7.1. Zvukové zařízení a hlasitost

**Alt+D** vybere výstup jen pro toto spuštění, i před připojením. Volbou globálního nastavení se vrátíte k zařízení z karty Zvuk.

**M** ztlumí nebo obnoví zvuk. Ctrl+šipka nahoru/dolů mění hlasitost po pěti procentních bodech. V **Nástroje → Možnosti → Zvuk** vyberte stálé zařízení a maximum 100, 125, 150, 200, 250 nebo 300 %. Při dosažení 100 % z kteréhokoli směru při poslechu zazní z vybraného výstupu tón 800 Hz dlouhý 400 ms se špičkovou úrovní −1 dBFS.

### 7.2. Nahrávání pořadu

Při poslechu spusťte záznam klávesou **R**, ukončete opět R. Povel je také v nabídce Nástroje. FM-DX uloží původní rámce MP3 nebo vzorky PCM do WAV podle streamu. Ztlumení, hlasitost a karta ovlivňují poslech. Můžete nahrávat i bez nahrávacího doplňku serveru a při zamčeném ladění.

Nahrávky se ukládají do složky Hudba. Jinou složku vyberete v **Možnosti → Nahrávání**. Název souboru FM-DX obsahuje kmitočet v MHz a čas zahájení záznamu v UTC. Po přeladění pokračuje záznam do stejného souboru. Ukončíte ho klávesou **R**, zastavením přehrávání, odpojením nebo zavřením přijímače.

Na KiwiSDR nahrajete klávesou **R** nebo tlačítkem pro záznam WAV zvuk programu v analogových režimech, DRM a HD Radio. V režimu IQ se do souboru WAV ukládají původní 16bitové vzorky se složkou I vlevo a Q vpravo. Ve výchozím nastavení slyšíte stejnou dvojici signálů. Další možnosti poslechu popisuje oddíl 7.6. Změna typu datového toku aktuální soubor uzavře.

### 7.3. Záznam I/Q při příjmu DRM

**Shift+R** v obou režimech DRM zapíná a vypíná diagnostický záznam I/Q do WAV. Současně lze přes R zaznamenávat pořad. Místní DRM uloží přesně vzorky pro dekodér i před synchronizací. Serverové DRM potřebuje pro záznam druhý volný kanál téhož Kiwi na stejném kmitočtu. Pokud jej server nepovolí, poslech pokračuje. Přes Shift+D můžete přejít na místní DRM a nahrávat z jediného kanálu. Ve složce nahrávek hledejte **Kiwi_IQ_**. Přeladění nebo změna režimu záznam I/Q ukončí.

### 7.4. Vyrovnávací paměť při nestabilním spojení

**F12** během poslechu FM-DX i KiwiSDR zapíná a vypíná větší zvukovou vyrovnávací paměť. Při prvním spuštění je vypnutá. V **Nástroje → Možnosti → Pokročilé** nastavte rezervu přehrávání od **250 do 4000 ms**, výchozí je 1500 ms. Studio si zpočátku ponechá v zásobě přibližně 80 % nastavené délky. Při limitu 4 s začne zhruba na 3,2 s a po výpadcích může rezervu zvětšit.

Při zapnuté větší paměti a volbě **Postupně zkracovat zpoždění** přijímač spotřebuje jeden rámec PCM navíc na 32 výstupních rámců, při velkém zpoždění na 16. Zvuk se zrychlí o 3,125 % nebo 6,25 % a jeho výška mírně vzroste. Fronta pojme až 30 sekund opožděného zvuku. **F6** oznámí její délku. Nahrávka zachová původní rychlost.

Na stejné kartě nastavíte zvukový stream FM-DX. Automatika začne s 3LAS MP3. Pokud se spojení otevře, ale žádné MP3 nepřijde, vyzkouší 3LAS WAV. Jeden formát můžete také zvolit napevno. WAV (PCM) musí povolit provozovatel. Záznam má formát přijímaného streamu. Změnu provedenou během nahrávání Studio uplatní při příštím spuštění poslechu.

### 7.5. Potlačení stereofonního šumu FM

V **Nástroje → Možnosti → Potlačení šumu FM** zapnete místní filtr. Na novém profilu je vypnutý. Při poslechu odstraněné složky uslyšíte, co filtr ubral. Pokud v ní zřetelně slyšíte řeč či hudbu, snižte redukci. Při 48 kHz přidává filtr asi 85 ms zpoždění. Záznamy MP3 i WAV obsahují původní zvuk ze serveru. Při poslechu FM stiskněte **N** nebo **Shift+N**. Studio ohlásí, zda je filtr zapnutý. V okně Kiwi přepíná **Shift+N** potlačení šumu AM.

Posuvníky procházíte Tabulátorem. Šipky mění hodnotu o jeden krok, Page Up/Down o deset a Home/End na kraj rozsahu. Zapnutí filtru, poslech rozdílu i změny posuvníků uslyšíte ihned. OK uloží nastavení, Storno či Esc obnoví původní zvuk. Při shodném signálu vlevo i vpravo může být rozdíl tichý. Vypnutím poslechu odstraněné složky se vrátíte k vysílání.

- **Ochrana zvuku ve stereu**. Vyšší hodnota lépe zachová hudbu, ale propustí více šumu. Rozsah 0–100 %, výchozí 25 %.
- **Rozpoznání hlasitějšího šumu**. Zvyšte hodnotu, pokud filtr přehlíží hlasitější šum. Rozsah 0–5×, výchozí 2×.
- **Síla potlačení šumu**. Vyšší hodnota více ztlumí rozpoznaný šum. Rozsah 0–300 %, výchozí 150 %.
- **Doba měření šumu**. Kratší doba zrychlí reakci. Delší zajistí rovnoměrnější potlačení. Rozsah 0–10 000 ms, výchozí 2500 ms. Do 1000 ms je krok 50 ms, výše 100 ms.
- **Reakce na kolísání šumu**. Pro stálý šum zvolte nízkou hodnotu. Při rychlém kolísání ji zvyšte. Rozsah 0–100 %, výchozí 7,5 %.

### 7.6. Místní potlačení šumu AM

Chcete-li porovnat srozumitelnost řeči s filtrem a bez něj, stiskněte při příjmu AM nebo synchronní AM na stejné stanici **Shift+N**. Začněte výchozími hodnotami a měňte vždy jen jeden parametr. Pokud mizí konce slov nebo hlas zní kovově, snižte útlum.

**Shift+N** zapne nebo vypne filtr. Nastavení je v **Nástroje → Možnosti → Potlačení šumu AM**. Na novém profilu je vypnutý. Zpracovává AM včetně široké a úzké a režimy SAM, SAL, SAU, SAS a QAM. Ve stereu má každý kanál vlastní zpracování.

Pro poslech v režimu IQ lze vybrat přímo stereo I/Q (výchozí), místní obálkový detektor AM nebo stereo I/Q při vypnutém filtru a AM při zapnutém. Poslední volba dovolí přes Shift+N přepínat mezi původním stereem a odšuměnou AM. Při volbě detektoru zůstává detekce AM v obou polohách stejná. IQ WAV vždy obsahuje původní dvojice vzorků. V AM/SAM se WAV pořizuje před místním filtrem.

Výchozí nastavení je SPP-MMSE, časové vyhlazování 1D s malým zpožděním, okno 32 ms a útlum 12 dB. Dalšími možnostmi jsou odhady podle Brandta a Martina, časové vyhlazování s předstihem, NLM 2D, NLM s DFTT a BM3D. Dvourozměrné metody více zatěžují procesor. Během samotného rušení zvolte **Zachytit profil šumu (2 s)**. Tlačítko zapne filtr a přepne na naměřený profil. Stav vedle něj ohlásí dokončení. Po přeladění ve stejném přijímacím řetězci můžete profil použít znovu. Po obnovení spojení, změně parametrů ovlivňujících uspořádání analýzy nebo změně počtu kanálů jej pořiďte znovu.

V seznamu **Parametr filtru** zvolte hodnotu a Tabulátorem přejděte na posuvník. Šipky mění hodnotu o jeden krok, Page Up/Down o deset, Home/End na krajní hodnotu. K dispozici je útlum širokopásmového šumu a tónových rušení v dB, vyhlazování, bělení zbytkového šumu, ochrana signálu maskováním, míra odečítání, řízení odhadu a posun obou profilů, síla korekce DFTT a délka okna. Po zapnutí křivky můžete přidat nebo ubrat redukci na 250 Hz, 1 kHz, 3 kHz a 6 kHz. Kladná hodnota redukci zesílí. Zachování přechodových dějů pomáhá udržet náběh zvuku. Poslechem odstraněné složky poznáte, kolik řeči či hudby odstraňujete. Změny jsou slyšet ihned. OK je uloží, Storno vrátí předchozí nastavení.

## 8. Řešení potíží

### 8.1. Připojení se nezdařilo

**Ctrl+Shift+R** obnoví spojení s Kiwi i FM-DX. Při odmítnutí nebo ukončení relace Kiwi uvádí dialog důvod. Enter ho zavře. U nečinnosti a limitu za 24 hodin Studio zobrazí počet minut podle serveru.

Tabulátorem přejděte na **Servery KiwiSDR**, šipkami vyberte řádek. V podrobnostech serveru přečtete i skryté sloupce. Filtr volných kanálů vychází z posledního údaje v katalogu. O přidělení kanálu rozhodne přijímač při připojení. Když Kiwi nabídne otevření v prohlížeči, tlačítko Zrušit nebo klávesa Esc vás vrátí do seznamu na vybraný přijímač. Pokud se spojení s přijímačem vybraným z adresáře nebo oblíbených nezdaří, zavřete hlášení. Pokud je přijímač stále v seznamu, vrátíte se na jeho řádek. Pokud se nezdaří spojení s ručně zadanou adresou, Studio otevře poslední použitý seznam pro daný typ přijímače. Při prvním použití otevře adresář.

**Výrazně upravené servery FM-DX nemusejí se Studiem fungovat.** Studio používá běžný protokol FM-DX Webserveru. Pokud provozovatel změnil přenos zvuku, ladicích povelů nebo RDS, některé funkce mohou chybět a někdy se nepodaří ani připojit.

Adresa bez předpony v Ctrl+U i v oblíbených používá HTTP. Lze napsat také http:// nebo https://. Ohlásí-li přijímač při rozpoznávání **ext_api=0**, Studio nabídne jeho web. Enter na tlačítku pro otevření v prohlížeči otevře původní adresu, Esc vás k ní vrátí. V místní síti přijímače můžete zvolit **Připojit ve Studiu**, pokud zde provozovatel povoluje klientské aplikace. Když se ozve brána, ale odmítne zvukový stream, dialog ukáže kód HTTP a nabídne otevření webu.

V okně **Čekárna KiwiSDR** stiskněte **Enter** na tlačítku **Zařadit se do fronty**. Pomocí **Tab** přejděte na **Stav fronty** a zjistěte své pořadí. Po přidělení kanálu začne přehrávání automaticky. Tlačítko **Opustit frontu** ponechá čekárnu otevřenou. **Esc** vás vrátí do seznamu přijímačů.

Neohlášený časový limit se týká délky poslechu. Okamžité `too_busy` obvykle znamená, že Kiwi nemohl přidělit kanál. Asi po deseti sekundách může přijímač kvůli limitu aplikací `ext_api` poslech ukončit. Prohlížeč přitom může fungovat. Číslo za `too_busy=` závisí na důvodu odmítnutí a neudává počet volných míst.

Pokud se WebSocket SND otevře bez dat, Studio navázalo spojení, ale dosud nedostalo odpověď od Kiwi. Aktuální údaje získáte volbou **Zjistit stav**. Celkový počet zahrnuje i uživatele prohlížečů, takže z něj nelze určit přesný počet volných kanálů pro aplikace. V případě potřeby vyberte jiný přijímač.

U veřejného KiwiSDR ponechte adresu a port z katalogu. Studio automaticky ověří přesměrování. Pokud proxy server Kiwi neodpoví, může Studio ověřit stejný přijímač přes druhý proxy server. S uloženým heslem zůstává u původní adresy. Chyba **12002** s údajem `/status` znamená, že vypršel čas na získání stavu přijímače. Studio v této fázi ještě neobsadilo zvukový kanál.



### 8.2. Ladění FM-DX je zamknuté

**Pouze správce** u názvu přijímače znamená, že společná nastavení mění správce. Jiný zámek vyžaduje heslo pro ladění. Zámek vaší relace Studio ohlásí asi po 2,5 s. Poslech, čtení RDS, místní hlasitost a nahrávání zůstávají dostupné. O opětovném odemčení se dozvíte i při vypnutých běžných hlášeních.

Máte-li heslo, stiskněte **Ctrl+B**, zkontrolujte adresu, zadejte heslo a potvrďte. Výsledek se objeví ve stavu připojení. Zámek správce vyžaduje jeho heslo. Přihlášení platí pro současnou relaci.

### 8.3. Zvuk chybí nebo vypadává

Zkontrolujte **F6**, ztlumení (**M**) a zvukové zařízení (**Alt+D**). Při výpadcích zkuste **F12**. V DRM ověřte přes **X** vybranou službu. Pro místní DRM rozbalte celou složku `drm`. U HD Radio ověřte, že máte soubor `hd/KiwiHd.exe` a že měřiče v okně **X** hlásí dekódovaný zvuk. Samotný název stanice potvrzuje jen příjem identifikačních údajů.

### 8.4. Chybějící řeč nebo pole

Po připojení zkuste **F3** a potom **F2** pro automatická hlášení. Zkontrolujte řeč a viditelnost polí podle kapitoly 2. Vedle EXE ponechte Tolk.dll a specbleach.dll.

## 9. Klávesové zkratky

### 9.1. Připojení a poslech

- **Ctrl+O** — katalog.
- **Ctrl+U** — adresa.
- **Ctrl+H** — historie.
- **Ctrl+L** — kmitočet.
- **Ctrl+F** — uložit mezi oblíbené.
- **Ctrl+Shift+F** — otevřít oblíbené.
- **Ctrl+P** — přehrát nebo zastavit.
- **M** — ztlumení.
- **R** — spustit nebo ukončit nahrávání.
- **Ctrl+Shift+R** — znovu připojit.

### 9.2. Hlášení a nápověda

- **F1** — nápověda, 1–9 pro kapitoly.
- **F3** — kmitočet a PS.
- **F4** — PI a RadioText, služba DRM nebo údaje o programu HD Radio.
- **F5** — parametry příjmu nebo kvalita HD Radio.
- **F6** — přehled.

### 9.3. Zkratky přijímače

- **Shift+H** zapne HD Radio na Kiwi. **X** otevře programy a měřiče, **F4** čte údaje a **A** obnoví AM. **F5** čte kvalitu, **F6** otevře zprávu a **Shift+R** nahrává I/Q.
- **FM-DX** — A pro anténu, S pro mono nebo automatické stereo, N pro potlačení šumu, Ctrl+I pro deník.
- **KiwiSDR** — A pro AM, S pro SAM, Shift+S pro synchronní režimy, W pro reset PLL, L pro LSB, U pro USB, Shift+T pro Auto Notch, Shift+N pro potlačení šumu AM.
- **DRM** — D na serveru, Shift+D místně, X pro služby, Ctrl+1 až Ctrl+4 pro výběr služby, Shift+R pro záznam I/Q.

## Autoři

Copyright 2026 by Pompsoft, Patryk Faliszewski. Portions copyright 2026 TD Programs. [Web TD Programs](https://tdprograms.ovh/)
