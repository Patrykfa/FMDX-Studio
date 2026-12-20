# FMDX Studio 0.6 beta 1. Benutzerhandbuch

Mit FMDX Studio können Sie FM-DX- und KiwiSDR-Empfänger über das Internet nutzen und per Tastatur bedienen. Das Programm läuft unter Windows 10 und 11. Für 64-Bit-Windows können Sie die x64-Ausgabe verwenden, für 32-Bit-Windows wählen Sie x86. Entpacken Sie das gesamte Archiv und starten Sie FMDXStudio.exe.

Wählen Sie FM-DX für UKW und RDS oder KiwiSDR für einen eigenen Kanal auf Lang-, Mittel- und Kurzwelle. Entscheidend für den Empfang sind Standort und Antenne des gewählten Empfängers.

In der Hilfe **F1** wählen Sie mit **1–9** ein Kapitel. **Strg+Pos1** führt zum Inhaltsverzeichnis. **Esc** schließt die Hilfe.

**Inhalt**

- [1. Erste Schritte](#1-erste-schritte)
- [2. Tastatur, Sprache und Braille](#2-tastatur-sprache-und-braille)
- [3. Empfänger suchen und speichern](#3-empfänger-suchen-und-speichern)
- [4. FM-DX-Empfang](#4-fm-dx-empfang)
- [5. Mit einem KiwiSDR hören](#5-mit-einem-kiwisdr-hören)
- [6. Digitalradio DRM](#6-digitalradio-drm)
- [7. Audioausgabe und Aufnahme](#7-audioausgabe-und-aufnahme)
- [8. Fehlerbehebung](#8-fehlerbehebung)
- [9. Tastenkürzel](#9-tastenkürzel)

## 1. Erste Schritte

Die Ordner `hd` und `drm` gehören in dasselbe Verzeichnis wie `FMDXStudio.exe`. Studio benötigt sie für HD Radio und die lokale DRM-Decodierung.

### 1.1. Erster Empfang mit FM-DX

1. Drücken Sie **Strg+O**, wählen Sie **FM-DX** und mit den Pfeiltasten ein Land.
2. Wechseln Sie mit Tab zur Serverliste. Drücken Sie auf dem gewünschten Empfänger Eingabe. Eine bekannte Adresse können Sie über Strg+U als Hostname mit Port oder als vollständige HTTP-/HTTPS-Adresse eingeben.
3. Sie hören den bereits eingestellten Sender. Strg+Pfeil auf/ab regelt die Lautstärke. **Strg+P** hält die Wiedergabe an oder setzt sie fort.

Alle Hörer teilen sich Frequenz, Filter und Antenne des Tuners. Schon vor dem Verbinden können Sie im Kontextmenü der Serverliste mit Umschalt+F10 den Status abfragen. Dort stehen Hörerzahl, Frequenz, Signalstärke und RDS.

### 1.2. AM mit KiwiSDR empfangen

1. Drücken Sie **Strg+O** und wählen Sie **KiwiSDR**. Die Suche findet Teile von Namen, Orten, Adressen, Locator-Angaben und Antennenbeschreibungen.
2. Wechseln Sie mit Tab zur Liste. Wählen Sie einen Empfänger mit freiem Kanal und drücken Sie **Eingabe**.
3. Drücken Sie **Strg+L**, geben Sie die Frequenz eines aktiven Senders in kHz ein und drücken Sie **Eingabe**. 6070 steht beispielsweise für 6,070 MHz.
4. Prüfen Sie die Betriebsart mit **F5**. Wechseln Sie bei Bedarf mit **A** zu AM. **F3** liest die Frequenz vor.

### 1.3. Lautstärke, Stopp und Beenden

**Strg+P** stoppt den Kiwi-Empfang und gibt den Kanal frei. Erneutes Drücken verbindet mit den aktuellen Einstellungen. Strg+Pfeil auf/ab regelt die Lautstärke, M schaltet stumm, Alt+D wählt den Ausgang für diese Sitzung und Strg+F4 schließt den Empfänger.

**Werkzeuge → Erneut verbinden** stellt eine unterbrochene Verbindung wieder her. **Strg+F4** schließt den Empfänger und lässt das Hauptfenster offen. **Alt+F4** im Hauptfenster beendet Studio.

## 2. Tastatur, Sprache und Braille

### 2.1. Hilfe und Bedienung

**Alt** oder **F10** setzt den Fokus auf **Datei**. Mit Pfeil links und rechts wechseln Sie das Menü. **F1** oder **Hilfe → Benutzerhandbuch** öffnet dieses Handbuch in der gewählten Programmsprache. Der Cursor steht am Anfang eines schreibgeschützten Textfelds. Lesen Sie mit den Pfeiltasten, springen Sie mit **Strg+Pos1** und **Strg+Ende** und kopieren Sie markierten Text mit **Strg+C**. **Esc** schließt die Hilfe. Unter **Hilfe → Über das Programm** finden Sie Version und Architektur. Im Programmpaket liegt das polnische Handbuch als instrukcja.md, die anderen Ausgaben stehen im Ordner manuals.

Unter **Ansicht → FM-DX-Felder** oder **KiwiSDR-Felder** wählen Sie die sichtbaren Felder. Die Tabulatortaste überspringt ausgeblendete Felder. Deren Tastenkürzel bleiben aktiv.

### 2.2. Werte auf Tastendruck

- **F3** liest die aktuelle Frequenz vor, bei FM-DX zusätzlich den empfangenen PS-Namen. Bestätigen Sie eine von Hand eingegebene Frequenz zuvor mit Eingabe.
- **F4** liest bei FM-DX PI und RadioText. Im lokalen und im serverseitigen DRM-Betrieb hören Sie den Namen des gewählten Dienstes und, falls verfügbar, die Bitrate in kbit/s. Bei HD Radio hören Sie die Programmdaten, gegebenenfalls auch Interpret und Titel.
- **F5** nennt bei FM-DX Band, Filterbreite, Antenne und Mono/Stereo. Bei Kiwi hören Sie die Betriebsart, etwa AM, SAM oder USB. Bei HD Radio hören Sie die Empfangsqualität.

Lassen Sie den Cursor für laufende Aktualisierungen auf der Braillezeile in einem RDS-Feld stehen. Mehrzeiligen Text lesen Sie mit den Pfeiltasten, Markiertes kopieren Sie mit Strg+C. Bei eingeschalteter Studio-Sprachausgabe liest Pfeil ab auf der letzten Zeile von PS, PI und RT den aktuellen Wert. Messwerte werden ungefähr alle halbe Sekunde aktualisiert, auch im fokussierten Feld. **F6** öffnet eine Momentaufnahme mit einer Schaltfläche zum Kopieren der RDS-Daten.

### 2.3. Automatische Ansagen

- **F2** schaltet automatische Frequenzansagen ein oder aus.
- **F7** schaltet die automatische PS-Ansage um, **F8** den RadioText und **F9** die Senderansage.

Studio sagt die neue Einstellung an und speichert sie. Sie können sie unter **Ansicht** und in den Optionen für automatische Ansagen nachsehen. F3 bis F5 funktionieren auch bei ausgeschalteten automatischen Ansagen. Auswahllisten für Bandbreite, Antenne und Betriebsart öffnen Sie mit **Alt+Pfeil ab**.

In den Optionen für automatische Ansagen können Sie Automatik, SAPI, NVDA, JAWS oder ausgeschaltete Studio-Sprachausgabe wählen. Bei fest eingestelltem SAPI wählen Sie installierte Stimme, Sprechtempo, Tonhöhe und Lautstärke. Zur Auswahl stehen 20 Felder. Dazu gehören Frequenz, PS, PI, RT, Filterbandbreite, Antenne, Empfangsmodus, Lautstärke, Signal, ACI, CCI, aktuelle Bandbreite, Hörerzahl, Sender, beide RDS-Datengruppen, iMS, EQ, Verbindungsstatus und Kiwi-Deemphase. iMS und EQ haben eigene Kontrollkästchen. In einem neuen Profil sind alle automatischen Feldansagen aus. Braille zeigt eintreffende Daten laufend an. Die Sprachausgabe wartet kurz auf weitere Teile des PS-Namens oder Texts und reiht die Ansage dann ein.

Die Senderansage nennt den wahrscheinlichsten Treffer in der gewählten Sprache. Sie hören, soweit bekannt, Sendername, Leistung, Standort, Entfernung und Richtung. Alle Treffer stehen im Senderfeld und im Bericht unter **F6**.

Nach dem Verbindungsaufbau sammelt Studio die ersten Daten etwa 0,65–1,5 s lang. Auf „Verbunden“ folgen die verfügbaren gewählten Felder, zuerst die Frequenz als Wert mit Einheit. Vor dem kurzen Sendernamen hören Sie „PS“. Später eingetroffener RadioText wird nach dem Zusammensetzen vorgelesen. Den Wiedergabestatus finden Sie im Verbindungsstatus. Wiedergabefehler werden angesagt.

### 2.4. Sprache und Programmstart

Unter **Allgemein** wählen Sie die Sprache und die automatische Verbindung zum letzten Empfänger beim Start. Verfügbar sind Polnisch, britisches Englisch, Tschechisch, Deutsch, Slowakisch und Ukrainisch. Standardmäßig öffnet Studio ein leeres Fenster. Strg+Tab wechselt die Registerkarte, die Leertaste schaltet Kontrollkästchen um, OK übernimmt die Änderungen und Abbrechen verwirft sie.

## 3. Empfänger suchen und speichern

### 3.1. FM-DX-Verzeichnis

Länder lassen sich alphabetisch oder nach Empfängerzahl sortieren. Ein Kontrollkästchen blendet gesperrte und unerreichbare Server aus. Studio merkt sich beides auch beim Verlassen mit Esc. Die Suche findet Empfängernamen in allen Ländern unter Berücksichtigung des gewählten Filters. Geben Sie einen Namensteil ein und wechseln Sie mit Tab zu den Ergebnissen. In den Serverdetails stehen Beschreibung, Frequenzbereich, Ort und gegebenenfalls die veröffentlichten Kontaktdaten.

### 3.2. KiwiSDR-Verzeichnisse und Filter

Im Verzeichnis wählt **Alt+I** KiwiSDR, **Alt+K** führt zur Katalogauswahl. **Alt+2** schaltet den Filter für 20,25 kHz I/Q um, **Alt+L** den Filter für Empfänger ohne Zeitlimit in der weltweiten Liste.

Die Verzeichnisauswahl **RX-TX — alle Länder** zeigt alle auf der RX-TX-Karte als KiwiSDR gekennzeichneten Empfänger. Wählen Sie bei Bedarf ein Land aus der Liste oder geben Sie Ländername bzw. Ländercode in die Suche ein. Die Gesamtansicht enthält auch Einträge ohne Land. Studio merkt sich Ihre Wahl. Das weltweite KiwiSDR-Verzeichnis führt zurück zur AetherSDR-Liste mit Filtern für Zeitlimits, freie Kanäle, API-Zugang und 20,25-kHz-I/Q.

Der Filter für **20,25 kHz I/Q** zeigt die von Kiwi als „20 kHz“ gekennzeichneten Geräte. Mit **Nur Empfänger mit API-Zugang** beschränken Sie die Liste auf gemeldete Kanäle für Anwendungen. Beide Filter lassen sich mit freien Kanälen und der Ortssuche kombinieren. **Nur Empfänger ohne Zeitlimit** im weltweiten Verzeichnis berücksichtigt sowohl das Inaktivitätslimit als auch die tägliche Hörzeit je IP-Adresse. Einträge ohne Angaben oder mit unbestimmter Einschränkung werden ausgeblendet. Gesperrte Frequenzbereiche allein sind kein Zeitlimit. Studio speichert alle Filter.

RX-TX liefert die Standorte aus seinem eigenen Verzeichnis. Eine leere Liste bedeutet, dass Land und Suchbegriff keinen Treffer ergeben. Erst bei **Verbinden** prüft Studio den ausgewählten KiwiSDR oder kompatiblen Web-888. **status=private** bedeutet, dass der Betreiber den Eintrag im offiziellen Verzeichnis abgeschaltet hat. Studio fordert trotzdem einen Audiokanal an. Der Empfänger kann ein Kennwort verlangen, belegt sein oder die Hörzeit begrenzen. **Aktualisieren** lädt das Verzeichnis neu.

Im weltweiten Verzeichnis zeigt **Weniger Nutzer als API-Kanäle** (**Alt+G**) Empfänger mit einem freien Kanal und weniger Nutzern insgesamt als für Anwendungen zugelassen sind. Kombinieren Sie diese Option mit dem Zeitlimitfilter. Da auch Browser mitgezählt werden, können erreichbare Empfänger fehlen.

Drücken Sie im Verzeichnis oder in den Favoriten beim gewünschten Kiwi **Umschalt+F10** und wählen Sie **Status abrufen**. Studio ruft `/status` ab, ohne einen Audiokanal zu belegen. Lesen Sie mit den Pfeiltasten die aktuelle Nutzerzahl, das API-Limit und die Angaben zum Zeitlimit. **Esc** führt zur Liste zurück.

Um Einträge mit einem bestimmten Namen oder Adressteil auszublenden, setzen Sie ein Minuszeichen direkt vor den Suchbegriff. Die übrigen Filter bleiben wirksam.

### 3.3. Spalten und Sortierung

Öffnen Sie mit **Umschalt+F10** oder der Kontextmenütaste **Spalten auswählen und anordnen**. Wählen Sie eine Spalte und wechseln Sie mit Tab zum Kontrollkästchen für die Sichtbarkeit oder zu den Schaltflächen zum Verschieben. **Speichern** übernimmt die Anordnung dauerhaft.

Mit **Umschalt+F10** wählen Sie die Sortierspalte. Eine neu gewählte Spalte beginnt aufsteigend. Für Empfänger mit dem besten Signal-Rausch-Abstand zuerst wählen Sie das Gesamt-/KW-SNR und anschließend **Absteigend**. Ein erneuter Klick auf dieselbe Spaltenüberschrift kehrt die Reihenfolge um. Das Menü kennzeichnet Spalte und Richtung. Die Auswahl bleibt beim selben Empfänger und die Sortierung wird gespeichert.

In den Details und in der Spaltenauswahl stehen die Symbole als Text. Die Note bedeutet 20,25 kHz I/Q, die Satellitenschüssel Taktkorrektur per GPS, die Sanduhr Zeitlimit, der durchgestrichene Kreis gesperrte Frequenzen, das Radio serverseitiger DRM-Decoder und die Balken Antennenumschalter. Die Spirale bei „Wideband“ steht für Breitbandbetrieb, bei einer Angabe wie D11.8 für die Debian-Version. Bei „Limits“ ohne Zusatz ist die Art der Einschränkung unbekannt.

### 3.4. Adressen und Verlauf

Eingabe auf einem Empfänger startet den Empfang. Über **Strg+U** können Sie einen Hostnamen mit Port, etwa radio.example:8073, oder eine vollständige Adresse eingeben. Der Servertyp wird automatisch erkannt. Scheitert die Erkennung, bleibt die Adresse stehen und Sie können FM-DX oder KiwiSDR selbst wählen. Bei einem Eintrag mit Browserzugang öffnen Sie die Website über das Kontextmenü.

Unter **Strg+U** öffnen Pfeil nach unten oder **Alt+Pfeil nach unten** die Liste der letzten 20 Adressen. Eine neue Adresse lässt sich direkt eingeben. **Strg+H** zeigt die letzten 10 aus dem Verzeichnis verwendeten Empfänger. Mit den Pfeiltasten auswählen, mit Eingabe verbinden oder mit Escape schließen. Nach bestätigtem Empfang wird auch der Empfängertyp gespeichert.

### 3.5. Favoriten und Kennwörter

**Strg+F** speichert die aktuelle Frequenz, die Empfängereinstellungen und das verwendete Anmeldepasswort als Favorit. Studio bestätigt dies kurz. Mehrere Frequenzen desselben Empfängers lassen sich einzeln speichern.

**Strg+Umschalt+F** öffnet die Favoriten auch direkt aus dem Bedienfenster. Wählen Sie den Empfänger mit den Pfeiltasten und drücken Sie Eingabe zum Verbinden. Mit Esc kehren Sie zum laufenden Empfang zurück.

**Strg+C** kopiert die Adresse des gewählten Empfängers, **Strg+F** fügt ihn zu den Favoriten hinzu. Das Kontextmenü bietet auch die Standortabfrage und das Öffnen im Browser an. In den Favoriten können Sie Namen und Adresse von Hand eintragen. **Strg+E** bearbeitet den gewählten Eintrag. **Entf** löscht ihn nach Rückfrage.

Beim manuellen Hinzufügen oder beim Bearbeiten mit Strg+E können Sie das Feld **Passwort (optional)** ausfüllen. FM-DX meldet Sie automatisch an. Im Verbindungsstatus sehen Sie, ob der Server Ihnen das Abstimmen erlaubt oder Administratorrechte gewährt. Bei Kiwi geben Sie das Hörerpasswort ein. Windows schützt das gespeicherte Passwort für Ihr Benutzerkonto. Es ist an Adresse und Empfängertyp gebunden. Zum Entfernen drücken Sie Strg+E, leeren das Feld und speichern den Eintrag. Geben Sie das Passwort erneut ein, wenn Sie Adresse oder Typ ändern. Bei mehreren Favoriten mit derselben Adresse wählen Sie den Eintrag für das gewünschte Konto.

## 4. FM-DX-Empfang

### 4.1. Abstimmung in MHz

- Sie können die Frequenz überall im Empfängerfenster eintippen, auch beim Lesen von PS oder Signalstärke. Bei FM-DX steht 875 für 87,5 MHz und 0,225 für 225 kHz. Bei Kiwi geben Sie kHz ein. In den Feldern für die Filtergrenzen ändern die Ziffern die jeweilige Grenze.
- **Strg+L** markiert die Frequenz. Geben Sie etwa 101.1, 101.15, 102,3, 104,900 oder 98 ein und bestätigen Sie mit Eingabe. Esc oder das Verlassen des Felds verwirft eine laufende Eingabe.
- **[** und **]** stimmen im gesamten Empfängerfenster im vollen Raster abwärts oder aufwärts. Mit Umschalt betragen die Schritte 0,01 MHz.
- Im Frequenzfeld stimmen Auf/Ab um 0,01 MHz ab. Rechts/Links folgen dem vollen Raster. Im üblichen UKW-Band beträgt es 0,1 MHz, im OIRT-Band von 65,90 bis 74,00 MHz beträgt es 0,03 MHz.

Geben Sie im Frequenzfeld des FM-DX- oder Kiwi-Empfängers eine Frequenz ein und drücken Sie **Eingabe**. Der ganze Wert wird markiert. Mit der nächsten Ziffer beginnen Sie eine neue Eingabe.

### 4.2. Antenne, Stereo und Empfängerfilter

- **A** wählt die nächste Antenne. **S** wechselt zwischen erzwungenem Mono und automatischem Stereo.
- **Minus** und **Gleichheitszeichen** in der Zahlenreihe wählen die vorherige und die nächste Filterbreite. Die Gravis-Taste neben der 1 wählt Auto, falls verfügbar. Sie können auch die Liste verwenden.
- **Q** schaltet iMS gegen Verzerrungen durch Mehrwegeempfang um. **W** schaltet EQ (cEQ) um, das die Bandbreite unter 56 kHz verengen kann. Beide sind unter Werkzeuge erreichbar. **F6** zeigt den zuletzt gemeldeten Zustand.

Die Anzeigen folgen der Bestätigung des Tuners, auch wenn jemand anders die Einstellung ändert. Bleibt die Bestätigung etwa 2,5 s aus, meldet Studio dies im Verbindungsstatus.

Sie können iMS und EQ einzeln, gemeinsam oder gar nicht verwenden. **Q** behält die EQ-Einstellung bei, **W** die iMS-Einstellung. Der Tuner erhält beide Werte zusammen. Ändert er auch den anderen Filter, sendet Studio Ihre Auswahl noch einmal. Bleibt die Bestätigung aus, hören Sie die zuletzt gemeldeten Einstellungen und finden sie im Verbindungsstatus.

Manche Empfänger liefern keinen eindeutigen Filterzustand. Haben Sie das andere Filter in dieser Sitzung noch nicht gewählt, öffnet Q oder W die Filterauswahl. Wählen Sie beide aus, nur iMS, nur EQ oder beide ein. Eingabe sendet die Auswahl, Esc schließt den Dialog. Sind beide Zustände unbekannt, schlägt Q nur iMS vor und W nur EQ. Solange die Verbindung besteht und der Server weiterhin keinen eindeutigen Zustand meldet, gehen weitere Tastendrücke von Ihrer Auswahl aus. Die Häkchen im Menü geben den gemeldeten Tunerzustand wieder. Das Verbinden selbst ändert kein Filter.

Bei TEF668x-Empfängern mit erkannter Firmware stehen auf Lang-, Mittel- und Kurzwelle Filterbandbreiten von 3, 4, 6 und 8 kHz zur Wahl. Beim Wechsel auf OIRT oder UKW erscheinen wieder die UKW-Filter. Meldet der Server nur die aktuelle Bandbreite, trägt der Wert den Zusatz „nur lesbar“.

Unter **Werkzeuge → AM-Empfangseinstellungen** lässt sich die AGC-Schwelle am Antenneneingang wählen. Stufe 0 hat die höchste Schwelle (102 dBµV), Stufe 3 die niedrigste (94 dBµV). Bei niedrigerer Schwelle regelt der Empfänger starke Signale früher ab. Mit kompatibler FM-DX-Tuner-Firmware lässt sich auch die Antennendämpfung in 6-dB-Schritten von 0 bis 36 dB einstellen. Beim Abstimmen wird sie auf 0 dB zurückgesetzt. Der Server meldet die AGC-Stufe, die eingestellte Dämpfung lässt sich nicht auslesen. **CCI** zeigt Gleichkanalstörungen an. **Q** und **W** bedienen die Filter für UKW und OIRT.

### 4.3. RDS lesen und Sender bestimmen

Im Senderfeld stehen zeilenweise Programmname, Standort, effektive Strahlungsleistung ERP in kW, Polarisation, Entfernung und Peilung vom entfernten Empfänger aus. Weitere mögliche Angaben sind Datenbank-PI, Zuordnung nach regulärem oder regionalem PI-Code, Sender-ID und Trefferbewertung. Eine höhere Bewertung bedeutet, dass der Server den Treffer höher einstuft. Mehrere Standorte können dasselbe Programm mit derselben Frequenz und demselben PI ausstrahlen.

Unter **Werkzeuge → Optionen → Erweitert** wählen Sie die Anzahl der Sendertreffer für den PI-Code, **1, 2, 3 oder alle**. Voreingestellt ist ein Treffer. Die Auswahl gilt auch für F6 und die Statusabfrage aus der Serverliste. Der Haupttreffer zählt mit. Liefert der Server nur einen Standort, bleibt es bei jeder Auswahl bei diesem einen Ergebnis.

In den technischen RDS-Daten finden Sie die **AF-Methode**. Bei Methode A wird eine Liste ausgestrahlt. Methode B bildet für jede Alternative ein Paar mit der Bezugsfrequenz. „Unbestimmt“ bedeutet, dass die nötige Folge von 0A-Gruppen fehlt. Manche Server liefern nur eine fertige AF-Liste. Deren Einträge können Sie dennoch auswählen. „Keine AF“ bedeutet, dass der Sender ausdrücklich den Code für fehlende Alternativen gesendet hat.

### 4.4. Empfangslogbuch für FM-DX

**Strg+I** trägt die aktuelle Station ins Logbuch ein. Das geht auch bei ausgeschaltetem automatischem Loggen und bei gestoppter Wiedergabe. Studio bestätigt den Eintrag oder meldet, dass die Station bereits im Logbuch steht. Für einen manuellen Eintrag ohne RDS genügt die vom Empfänger bestätigte Frequenz.

Unter **Werkzeuge → Optionen → Empfangslogbuch** können Sie empfangene FM-DX-Stationen automatisch eintragen lassen. Die Funktion ist anfangs ausgeschaltet. Wählen Sie TXT mit Tabulatoren oder CSV mit Kommas als Trennzeichen. Den Logordner können Sie eingeben oder mit der Schaltfläche auswählen. Bei einem leeren Feld verwendet Studio **fmdx logs** im Arbeitsverzeichnis. Ordner und Datei entstehen beim ersten Eintrag.

Standardmäßig enthält jede Zeile Frequenz in MHz, PI, PS, die englische Senderbeschreibung im Wortlaut der englischen Ansage und die Signalstärke in dBf zum Zeitpunkt des Eintrags. Spalten schalten Sie mit der Leertaste ein oder aus. Zur Wahl stehen außerdem Empfangszeit in UTC, FMList-Sender-ID, RadioText, ITU-Ländercode, Alternativfrequenzen, Stereo/Mono und Empfangsantenne. Fehlende Angaben bleiben leer.

Studio erkennt Mehrfachempfänge an Frequenz, PI und FMList-Sender-ID. Fehlt die ID, verwendet es PI und PS. Liefert die Datenbank keine Beschreibung, erscheint PS auch in der Senderspalte. Bei dynamischem PS kann eine Station ohne Datenbanktreffer deshalb mehrfach erscheinen. Automatische und manuelle Einträge durchlaufen dieselbe Prüfung, auch bei ausgeblendeten Erkennungsspalten.

Der Dateiname enthält den bereinigten Servernamen sowie Datum und Uhrzeit des Verbindungsbeginns in UTC. Eine neue Verbindung erhält ein eigenes Logbuch. Nach einem Wechsel von Ordner, Format oder Spalten beginnt mit dem nächsten Eintrag eine neue Datei. Bei gleichen Namen wird eine Nummer angehängt.

### 4.5. Felder des Empfängers in Tab-Reihenfolge

Tab geht vorwärts, Umschalt+Tab zurück.

1. **Wiedergeben oder Stoppen** zeigt die verfügbare Aktion. RDS und Messwerte laufen bei gestopptem Ton weiter.
2. **Frequenz (MHz)** dient auch zur direkten Eingabe.
3. **RDS PI** ist die Programmkennung.
4. **RDS PS** ist der kurze Sendername.
5. **RDS RT** enthält RadioText, etwa Titel, Interpret oder einen Hinweis des Senders.
6. **RDS – Programm und Verkehr** enthält TP, TA, Musik/Sprache und den Programmtyp PTY. TP kennzeichnet ein Verkehrsfunkprogramm. TP und TA zusammen bedeuten eine laufende Durchsage. TA ohne TP verweist über EON auf ein anderes Programm mit Verkehrsfunk. Dessen PI, PS, Verkehrskennungen und gemeldete Frequenzen können ebenfalls vorliegen.
7. **Technische RDS-Daten** enthalten Sprachkennung LIC (0x20 steht für Polnisch), Länderkennung CI und erweiterten Ländercode ECC, Alternativfrequenzen, langen Sendernamen, Senderuhrzeit und zusätzliche Dienstkennungen. Eine EWS-Kanalnummer aus der Identifikationsgruppe bezeichnet einen Warnkanal. Allein daraus folgt keine aktuelle Warnung.
8. **Filterbandbreite** listet die Möglichkeiten des Tuners auf oder zeigt „nicht unterstützt“.
9. **Antenne** zeigt gemeldete Eingänge oder „nicht verfügbar“.
10. **Signalstärke** wird in dBf angegeben.
11. **ACI** hilft, Nachbarkanalstörungen zu beurteilen.
12. **CCI** hilft bei der Beurteilung von Gleichkanalstörungen und Mehrwegeempfang.
13. **Aktuelle Bandbreite (kHz)** ist die tatsächliche Filterbreite. In der Stellung Auto kann sie sich laufend ändern.
14. **Empfangsmodus** zeigt Mono-Zwang oder Automatik sowie, falls bekannt, den tatsächlichen Mono-/Stereoempfang.
15. **Lautstärke** umfasst lokalen Pegel und Stummschaltung.
16. **Hörer** gibt die vom Server gemeldete Hörerzahl an.
17. **Alternativfrequenzen (AF)** sind in MHz angegeben. Mit den Pfeiltasten wählen, mit Eingabe, Leertaste oder einfachem Klick abstimmen.
18. **Sender** zeigt den vom Server erkannten Sender und weitere mögliche Treffer.
19. **Verbindungsstatus** enthält Empfänger- und Wiedergabestatus, Wiedergabedaten, die letzte Meldung und während der Aufnahme den Dateipfad.

## 5. Mit einem KiwiSDR hören

### 5.1. Abstimmung in kHz

Kiwi weist Ihnen einen eigenen Kanal zu. **Strg+L** markiert die Frequenz in **kHz**. Für 225 kHz geben Sie 225 ein (Anzeige 225.0), für 6,070 MHz 6070 und für 7 100 125 Hz 7100,125. Bestätigen Sie mit Eingabe. Das FM-DX-Feld verwendet MHz. Dort entsprechen 0,225 MHz den 225 kHz, sofern der Tuner so weit hinabreicht.

Wählen Sie beim Kiwi als Abstimmschritt **Auto**. Bis 110 kHz gilt ein 5-kHz-Raster, danach bis 1791 kHz ein 9- oder 10-kHz-Raster und darüber wieder ein 5-kHz-Raster. **Z** wechselt zwischen 9 und 10 kHz und behält die Frequenz bei.

Der **Abstimmschritt** bestimmt das Raster. Seine Auswahl allein verstellt die Frequenz nicht. **[** springt zum nächsten niedrigeren, **]** zum nächsten höheren Vielfachen. Im 9-kHz-Raster kommen Sie von 1000 kHz abwärts auf 999, aufwärts auf 1008 kHz. Im 10-kHz-Raster geht es von 999 aufwärts auf 1000 und dann auf 1010 kHz. Voreingestellt ist 1 kHz. Im Frequenzfeld haben Links/Rechts dieselbe Funktion. Auf/Ab stimmt feiner ab, bei Schritten bis 5 kHz auf ein 100-Hz-Raster, ab 9 kHz auf ein 1-kHz-Raster. Von 1000,45 kHz bei 5 kHz Schrittweite führt Auf auf 1000,5 und Ab auf 1000,4 kHz. **Umschalt+[** und **Umschalt+]** stimmen in 1-Hz-Schritten ab.

### 5.2. Betriebsarten und Bandbreite

Wählen Sie die Betriebsart aus der Liste oder per Taste. Untere und obere Filtergrenze geben Sie in Hz bezogen auf die eingestellte Frequenz an. Eingabe oder die Schaltfläche zum Abstimmen übernimmt die Werte. Der Signalpegel wird in dBm angezeigt. **F6** öffnet den Empfangsbericht.

- **L** wählt LSB, **U** USB. Aus einer anderen Betriebsart wählt **A** normale AM mit einem Filter von −4900 bis +4900 Hz. Weitere Tastendrücke wählen breite, schmale und wieder normale AM.
- **S** wählt synchrone AM. **Umschalt+S** schaltet durch SAM, SAL (unteres Seitenband), SAU (oberes Seitenband), SAS (Stereo) und QAM (C-QUAM-Stereo). **W** setzt in diesen Betriebsarten die PLL zurück.
- **P** macht das Filter schmaler, **Umschalt+P** breiter.

**Bei einem gleichbleibenden Pfeifton** drücken Sie **Umschalt+T** oder wählen **Werkzeuge → Auto Notch (KiwiSDR)**. Studio unterdrückt anhaltende Töne lokal bei normaler, breiter und schmaler AM sowie in SAM, SAL, SAU, USB und LSB. Aufnahmen behalten den ursprünglichen Ton. Der Filter ist anfangs ausgeschaltet und arbeitet unabhängig von der AM-Rauschunterdrückung (**Umschalt+N**). Bei CW, NBFM, Stereo, I/Q und digitalen Betriebsarten bleibt er inaktiv. Auch lang gehaltene Musiktöne können leiser werden. Drücken Sie zum Vergleich erneut **Umschalt+T**.

Wechseln Sie unter **Werkzeuge → Optionen → Erweitert** mit Tab zur Gruppe **Erweiterte KiwiSDR-Einstellungen**. Hier finden Sie **Lokaler Auto Notch (Shift+T)**, Synchron-AM und die automatische Verstärkungsregelung (AGC). Mit **OK** übernehmen Sie die Änderungen. Für die ursprünglichen Werte wählen Sie die Schaltfläche **KiwiSDR-Standardwerte wiederherstellen** und bestätigen mit **OK**.

- Die **PLL-Geschwindigkeit bei SAM** bestimmt, wie schnell die Regelschleife der Trägerfrequenz folgt. Beginnen Sie mit der voreingestellten mittleren Geschwindigkeit. Bei einem schwachen, stabilen Träger können Sie **DX** wählen. Die schnelle Einstellung folgt Änderungen rascher. **W** im Empfänger startet die Synchronisation neu.
- Die **Seitenbandunterdrückung bei SAM** gilt für SAM. Liegt eine Störung auf einer Seite des Trägers, wählen Sie das zu unterdrückende Seitenband. Anfangs bleiben beide erhalten.
- Der **Schwundausgleich** mildert Pegelschwankungen bei Schwund. Die Option **Gleichanteil sperren (DC)** entfernt den Gleichanteil aus dem Signal. Beide Optionen sind anfangs ausgeschaltet.

Die Synchrondemodulation findet im KiwiSDR statt. Die Einstellungen wirken sich daher auch auf den mit **Schwundausgleich** aufgenommenen Ton aus.

### 5.3. Verstärkung, Kompression und Deemphasis

- **Minus** senkt die AGC-Schwelle um 1 dB, das **Gleichheitszeichen** hebt sie um 1 dB an. Im Feld für die AGC-Schwelle senkt **Bild auf** den Wert um 6 dB, **Bild ab** erhöht ihn um 6 dB. Die Pfeiltasten ändern die Schwelle in Schritten von 1 dB zwischen −130 und 0 dB.

Unter **Erweiterte KiwiSDR-Einstellungen** legen Sie fest, wie die Verstärkung auf Pegeländerungen reagiert.

- Die **AGC-Haltefunktion (Hang)** hält die Verstärkung nach einem starken Signal kurz fest. Das kann verhindern, dass das Rauschen in Sprechpausen plötzlich lauter wird. Die Option ist anfangs ausgeschaltet.
- Die **AGC-Steigung** bestimmt, wie stark sich der Ausgangspegel bei zunehmendem Eingangspegel oberhalb der Schwelle ändert. Wählen Sie einen Wert von 0 bis 10. Voreingestellt ist 6.
- Die **AGC-Abklingzeit** bestimmt, wie schnell die Verstärkung nach einem Pegelabfall wieder ansteigt. Längere Zeiten sorgen für gleichmäßigere Lautstärke. Wählen Sie 20 bis 5000 ms. Voreingestellt sind 1000 ms.

Bei IQ, lokalem DRM und HD Radio erreichen Sie mit Tab die I/Q-Verstärkung. Voreingestellt ist Automatik (AGC). Wählen Sie 0–120 dB für feste Verstärkung. Minus und Gleichheitszeichen ändern dann die Verstärkung um je 1 dB. **Pos1** in der Liste schaltet zurück auf AGC. Im Eingabefeld für die untere Filtergrenze können Sie weiterhin ein Minus als Vorzeichen eingeben.

- **C** schaltet die Kompression für Mono-Audio um. Stereo und I/Q werden mit voller Abtastauflösung übertragen.
- **/** (die Taste für den Schrägstrich neben der Punkttaste auf der US-Tastatur) schaltet die Kiwi-Deemphase für Ihren Kanal um. In AM, den Mono-Synchronbetriebsarten SAM/SAL/SAU, SSB und CW stehen Aus, 75 µs und 50 µs zur Wahl. In NBFM stehen Aus, mit Bassabsenkung und mit erhaltenem Bassanteil (+LF) zur Wahl. Dasselbe geht über die Liste. Studio speichert NBFM und die übrigen Mono-Betriebsarten getrennt.

Bei aktiver Sprachausgabe sagt die Schrägstrichtaste die gewählte Deemphase sofort an. Für Ansagen beim Verbinden oder nach einem Betriebsartwechsel aktivieren Sie die Kiwi-Deemphase in den Optionen für automatische Ansagen. Sie steht auch im F6-Bericht. Ab KiwiSDR 1.577 wirkt das Filter auf dem Server und ist in Mono-WAV-Aufnahmen hörbar. In IQ, den beiden DRM-Betriebsarten, HD Radio, SAS und QAM meldet die Taste, dass keine Deemphase verfügbar ist.

### 5.4. HD Radio auf AM

**Die Unterstützung für HD Radio befindet sich in einer sehr frühen Konzeptphase.** Auch wenn der Sendername erscheint, kann der Ton aussetzen oder ganz ausbleiben. Wir freuen uns über [Ihre Rückmeldungen](https://github.com/Patrykfa/FMDX-Studio/issues).

Stellen Sie die Senderfrequenz ein und drücken Sie **Umschalt+H**. Studio prüft die Mitte auf MA3 und stimmt denselben Kiwi-Kanal bei Bedarf auf das obere oder untere MA1-Seitenband ab. Warten Sie etwa 15 Sekunden. Während der Suche und bei Signalverlust bleibt der Ton aus. **A** im Empfänger schaltet auf AM auf der Senderfrequenz zurück.

Bei 12 kHz I/Q kann ein störungsfreies Seitenband für den MA1-Basiston ausreichen. Lassen Sie die Senderfrequenz im Frequenzfeld stehen. Studio verschiebt die Kanalmitte bei 12 kHz Bandbreite um 10 kHz und bei 20,25 kHz um 7,5 kHz. Die Messwerte zeigen die tatsächliche Empfangsfrequenz des Kiwi. Nach der Wahl des Seitenbands braucht der Decoder einige Sekunden ununterbrochenen Empfang, um die P1-Daten zu sammeln.

**X** öffnet **HD-Radio-Dienste und Daten**. Mit **Tab** gelangen Sie von der Programmliste zu **Audioschicht**, **HD-Signalauswahl**, Sendertext und Messwerten. Wählen Sie mit den Pfeiltasten oder **Strg+1** bis **Strg+8** ein Programm mit decodiertem Ton. **F4** liest die Programmdaten mit Interpret und Titel vor, falls übertragen. **Esc** schließt das Fenster. Im Empfänger nimmt **R** den decodierten Ton als WAV auf.

Drücken Sie in der Programmliste zweimal **Tab**, um zur **HD-Signalauswahl** zu gelangen. Wählen Sie mit den Pfeiltasten **MA1, oberes Seitenband**, **MA1, unteres Seitenband** oder **MA3, Mitte**. Optionen außerhalb des Empfangsbereichs entfallen. **Pos1** stellt **Automatisch** wieder ein. Das gilt auch beim Wechsel der Senderfrequenz oder beim Verlassen von HD.

Die Basisschicht ist voreingestellt. Mit 20,25 kHz I/Q können Sie **Erweitert, falls verfügbar** für dasselbe Programm testen. Falls die Erweiterung nicht decodiert werden kann, hören Sie weiter den digitalen Basiston. HD2 ist ein eigenes Programm. Der Text zeigt die aktive Schicht. Die Messwerte enthalten Kiwi-Abstimmung, Frequenzabweichung, P1-Fehler, HDC-Pakete und P3-Status. Trainingssymbole allein garantieren keinen Ton.

Im Empfänger und unter **X** steht der Sendername in **Sender (PS)**, die FCC Facility ID in **FCC ID (PI)**. **Sendung (RT)** enthält Interpret, Titel, Website und Meldungen des Senders, sofern übertragen. Im Empfänger schaltet **F7** die Senderansage und **F8** die Ansage des Sendungstextes um. PI hat eine eigene Ansageeinstellung. Bis zur Bestätigung des Ländercodes US trägt die Sendernummer die Bezeichnung **SIS ID (PI)**.

**F5** liest die Empfangsqualität vor. **F6** öffnet einen Bericht mit festen Werten. Beide Tasten funktionieren auch unter **X**. Mit den Pfeiltasten nach oben und unten lesen Sie die Messwerte. Kiwi RF ist die vom Empfänger gemeldete Stärke in dBm. I/Q-Effektivwert und Spitzenpegel werden nach der Verstärkung in dBFS gemessen. Höhere Werte für den geschätzten Pilot-SNR und MER sind besser. Bei Fehlervektorbetrag EVM und geschätzter BER vor der Korrektur sind kleinere Werte besser. L und U bezeichnen das untere und obere Seitenband. Fehlende Messwerte sind unbekannt.

PCI P1, SIS CRC-12 und RS P1 zeigen gültige und insgesamt geprüfte Blöcke seit der Synchronisation. RS P1 (B) zählt korrigierte Bytes. HDC CRC-8 unterscheidet gültige, fehlerhafte und fehlende Pakete. HDC PCM zeigt den Anteil der Frames mit Audio. Die Datenraten für Basis, Erweiterung und Summe berücksichtigen gültige Audionutzdaten über bis zu 64 Frames (2,97 s). Verluste verringern die Werte.

Wenn der Sendername erscheint, aber kein Ton zu hören ist, prüfen Sie die **P1**-Synchronisation. P1 überträgt die Daten für den Basiston. Ein einzelnes MA1-Seitenband enthält die Hälfte der codierten Bits. Damit bleibt weniger Spielraum für die Fehlerkorrektur. Vergleichen Sie die Seitenbänder anhand von **SNR P1**, **MER** und dem Anteil der für die Wiedergabe nutzbaren Frames unter **HDC PCM**.

HDC-Modus 2 (0010) erlaubt bis zu 20 kbit/s für die Basis und optional bis zu 16 kbit/s bei MA1 oder 20 kbit/s bei MA3 für die Erweiterung. SBR rekonstruiert hohe Frequenzen. PS beim Codec bedeutet Parametric Stereo. HDC verwendet AAC-Techniken.

Über SIS kann der Sendername bereits bei einem für Audio zu schwachen Signal erscheinen. Nach einem Synchronisationsverlust bleibt der Name bis zu zehn Sekunden als letzter Empfang gekennzeichnet. Bei einer neuen Abstimmung verschwindet er. Die Automatik prüft ein erkanntes Seitenband meist bis zu 14 Sekunden, bei stabilen Trainingssymbolen ohne Namen oder während einer I/Q-Aufnahme bis zu 25 Sekunden.

**Shift+R** startet oder beendet die I/Q-Aufnahme in beiden Fenstern schon vor der Synchronisation. Nach jeder Abstimmung entsteht eine neue WAV-Datei mit der tatsächlichen Kiwi-Mittenfrequenz im Namen. I liegt links, Q rechts. Nach dem Schnelldurchlauf wartet die Suche bei laufender Aufnahme bis zu 15 s pro Seitenband ohne Piloten. Planen Sie für beide Seitenbänder etwa eine Minute ein. Manuelle Abstimmung oder ein Moduswechsel beendet die Aufnahme. **R** nimmt unabhängig davon Audio auf.

## 6. Digitalradio DRM

### 6.1. Decoder wählen

- **D** aktiviert DRM auf dem Kiwi, sofern der Decoder freigeschaltet und frei ist.
- **Umschalt+D** aktiviert **DRM (lokal)**. Stimmen Sie auf die Mitte der Aussendung ab. Studio leitet die I/Q-Daten an den mitgelieferten Dream-Decoder mit FDK AAC. Der Ordner drm muss neben FMDXStudio.exe liegen. Das funktioniert auch mit 20,25-kHz-Kanälen ohne serverseitiges DRM. Nach der Synchronisation können Sie das Programm hören und aufnehmen.

Die I/Q-Bandbreite entscheidet, ob die ganze Aussendung in den Kanal passt. Bei 20 250 komplexen Abtastwerten pro Sekunde fordert lokales DRM −10 125 bis +10 125 Hz um die eingestellte Frequenz an. Die Tonbandbreite hängt auch vom ausgestrahlten Dienst ab. Serverseitiges DRM mit einem 12-kHz-Audiostream kann Tonfrequenzen bis etwa 6 kHz wiedergeben.

Für den Versuchsbetrieb KCBS / EVS ist ein zusätzlicher Decoder erforderlich, der im Standardpaket fehlt.

### 6.2. DRM-Dienste und Journaline

Mit **Strg+1**, **Strg+2**, **Strg+3** und **Strg+4** wählen Sie im Empfänger und im Dienstfenster den entsprechenden Dienstplatz. Das gilt für beide Decoder. Bei einem einzigen Dienst, einem leeren Platz oder dem bereits gewählten Dienst ändert sich nichts. Bei einem Wechsel kehrt Journaline zur Startseite zurück.

Nach **D** (Server-DRM) oder **Umschalt+D** (lokales DRM) öffnet **X** das Fenster **DRM-Dienste und Daten**. Es ist auch über die Schaltfläche im Empfänger oder das Ansichtsmenü erreichbar. Vier Optionsfelder entsprechen den Dienstplätzen im Multiplex. Angesagt werden Nummer, ausgestrahlter Name, Kennung und Art des Dienstes. Pfeiltasten oder Leertaste wählen den Dienst im Decoder. Bis alle Namen und Parameter eintreffen, können mehrere Signalisierungszyklen vergehen.

Im Feld **Multiplex- und Dienstparameter** können Sie die zuletzt empfangene Konfiguration lesen und kopieren. Leseposition und Auswahl bleiben beim Aktualisieren erhalten. Der lokale Decoder zeigt AAC-Objekttyp, Kern- und Ausgangsabtastrate, Framelänge, SBR und Stereocodierung an. Bei xHE-AAC liest er auch Rauschfüllung und Werkzeuge zur Bandbreitenerweiterung aus der Konfiguration. Im Serverbetrieb hängen die Angaben vom Kiwi-Bericht ab.

**Journaline** enthält Titel und Text der empfangenen Seite. Wählen Sie einen Journaline-Verweis und **Verweis öffnen**. Außerdem gibt es **Zurück** und **Startseite**. Der Sender strahlt die Seiten zyklisch aus, daher kann ein Verweis schon vor dem Artikel eintreffen. Esc schließt das Fenster und gibt die Tastatur für den Empfänger frei.

### 6.3. DRM-Messwerte verstehen

Bei aktivem DRM erreichen Sie die Liste **DRM-Messwerte** im Empfänger und im Dienstfenster mit Tab. Pfeil nach oben und unten wählen den Messwert. Die Liste beginnt mit SNR, MER und WMER MSC. Beim Aktualisieren von Wert und Beschreibung bleibt die Zeile ausgewählt. Fehlende Werte werden als solche angezeigt. Unter Ansicht → KiwiSDR-Felder lässt sich **KiwiSDR-Verbindungsstatus anzeigen** abschalten. Studio speichert die Auswahl.

**SNR** gibt den Signal-Rausch-Abstand an. Studio zeigt eine Bewertung von 1 bis 8 und schätzt die Empfangsschwelle anhand von Modulation, Bandbreite und Schutzstufe. Schwund und Störungen können für unterbrechungsfreien Empfang einen höheren Wert erfordern. Ohne gültige SDC-Daten nennt Studio einen Bereich möglicher Schwellen und vergibt nur dann eine Bewertung, wenn sie für alle infrage kommenden Schutzstufen gleich ausfällt.

**ZF-Pegel (IF)** bezeichnet den Pegel am Demodulatoreingang bezogen auf die digitale Vollaussteuerung. Ein höherer Wert steht für ein stärkeres Signal. Bei 8/8 bleibt höchstens 1 dB Aussteuerungsreserve. MER und WMER MSC beschreiben die Abweichung der empfangenen Konstellationspunkte von ihrer Sollposition. Hier bedeutet 8/8 den kleinsten Fehler. IF DC gibt die Signallage auf der Zwischenfrequenz an. Der lokale Decoder meldet zusätzlich die Abweichung von seinen nominellen 6000 Hz.

Für FAC, SDC und den serverseitigen MSC sehen Sie den aktuellen Zustand und die Zahl gültiger Meldungen unter den letzten 20. Ab der vierten Meldung erscheint eine Stabilitätsbewertung. Der lokale MSC zeigt, ob der Decoder in den letzten 1,5 s Ton geliefert hat. Schutz A/B beschreibt den vom Sender gewählten Fehlerschutz für die beiden Teile des Datenstroms.

### 6.4. Empfang bei Signaleinbrüchen

Bei schwachem Signal kann der lokale DRM-Decoder bis zu 32 beschädigte klassische AAC-Frames in Folge wiedergeben, wenn die Frame-Struktur lesbar ist und HCR mindestens 20 % der codierten Spektrallinien decodiert. Dabei können Pfeiftöne und Sprachfragmente hörbar sein. Jeder fehlerfreie Frame setzt den Zähler zurück. Fehlen verwertbare Daten, kann der Codec bis zu vier aufeinanderfolgende Frames bekannter Dauer überbrücken. Bei FAC-Ausfall bleiben die Parameter des erkannten Dienstes etwa 20 Sekunden erhalten. Die Messwerte können in dieser Zeit fehlen.

Beginnen Sie mit den Standardwerten. Der polnische Anhang `drm-ustawienia.md` beschreibt alle 24 Einstellungen für lokales DRM.

## 7. Audioausgabe und Aufnahme

### 7.1. Ausgabegerät und Lautstärke

**Alt+D** wählt ein Ausgabegerät nur für diesen Programmstart, auch vor dem Verbinden. Mit der Auswahl der globalen Einstellungen verwenden Sie wieder das Gerät der Registerkarte Audio.

**M** schaltet stumm und wieder laut. Strg+Pfeil auf/ab ändert die Lautstärke um fünf Prozentpunkte. Unter **Werkzeuge → Optionen → Audio** wählen Sie das dauerhafte Ausgabegerät und eine Obergrenze von 100, 125, 150, 200, 250 oder 300 %. Beim Erreichen von 100 % aus beiden Richtungen hören Sie während der Wiedergabe auf dem gewählten Ausgang einen 800-Hz-Ton für 400 ms mit einem Spitzenpegel von −1 dBFS.

### 7.2. Sendung aufnehmen

Drücken Sie bei laufender Wiedergabe **R** zum Aufnehmen und nochmals R zum Beenden. Der Befehl steht auch im Menü Werkzeuge. Bei FM-DX speichert Studio die empfangenen MP3-Frames oder PCM als WAV. Stummschaltung, Lautstärke und ein Wechsel der Soundkarte betreffen das Abhören. Aufnehmen können Sie auch ohne Aufnahme-Plug-in am Server und bei gesperrter Abstimmung.

Studio speichert Aufnahmen standardmäßig im Ordner Musik. Einen anderen Ordner wählen Sie unter **Optionen → Aufnahme**. Bei FM-DX enthält der Dateiname die Frequenz in MHz und den Aufnahmebeginn in UTC. Beim Umstimmen läuft die Aufnahme in derselben Datei weiter. **R**, Wiedergabestopp, Trennen oder Schließen des Empfängers beenden die Aufnahme.

Bei KiwiSDR zeichnet **R** oder **WAV aufnehmen** in den analogen Betriebsarten sowie bei DRM und HD Radio den Programmton auf. Im IQ-Betrieb enthält die WAV-Datei die ursprünglichen 16-Bit-Abtastwerte mit I links und Q rechts. Standardmäßig hören Sie dasselbe Signalpaar. Weitere Abhörmöglichkeiten finden Sie in Abschnitt 7.6. Beim Wechsel des Streamtyps schließt Studio die aktuelle Datei.

### 7.3. I/Q-Aufnahme bei DRM

**Umschalt+R** beginnt oder beendet in DRM eine I/Q-Diagnoseaufnahme als WAV. R bedient weiterhin unabhängig davon die Programmaufnahme. Lokales DRM schreibt genau die Abtastwerte, die der Decoder erhält, auch vor der Synchronisation. Bei serverseitigem DRM benötigt Studio einen zweiten Kanal auf demselben Kiwi und derselben Frequenz. Lehnt der Server diesen ab, läuft der Ton weiter. Wechseln Sie mit Umschalt+D zu lokalem DRM, um I/Q mit nur einem Kanal aufzuzeichnen. Die Datei beginnt mit **Kiwi_IQ_**. Ein Frequenz- oder Betriebsartwechsel beendet die Diagnoseaufnahme.

### 7.4. Audiopuffer bei schwankender Verbindung

**F12** schaltet den erweiterten Audiopuffer für FM-DX und KiwiSDR während der Wiedergabe um. Anfangs ist er aus. Unter **Werkzeuge → Optionen → Erweitert** stellen Sie die maximale Wiedergabereserve zwischen **250 und 4000 ms** ein. Voreingestellt sind 1500 ms. Studio puffert zunächst etwa 80 % der eingestellten Dauer. Bei einer Obergrenze von vier Sekunden beginnt die Wiedergabe mit rund 3,2 Sekunden Reserve. Nach Aussetzern kann die Reserve wachsen.

Bei erweitertem Puffer und eingeschaltetem **Verzögerung schrittweise abbauen** verbraucht Studio pro 32 Ausgabeframes einen zusätzlichen PCM-Frame, bei großem Rückstand pro 16. Die Wiedergabe wird um 3,125 % oder 6,25 % schneller und die Tonhöhe steigt leicht an. Die Warteschlange fasst bis zu 30 Sekunden verspätetes Audio. **F6** meldet ihre Länge. Aufnahmen behalten ihr ursprüngliches Tempo.

Auf derselben Registerkarte wählen Sie den FM-DX-Audiostream. Die Automatik beginnt mit 3LAS MP3 und versucht 3LAS WAV, wenn die Audioverbindung steht, aber keine MP3-Daten eintreffen. Sie können MP3 oder WAV (PCM) auch fest vorgeben. WAV muss am Server freigeschaltet sein. Das Aufnahmeformat richtet sich nach dem empfangenen Stream. Ein Formatwechsel während einer Aufnahme wird beim nächsten Start der Wiedergabe wirksam.

### 7.5. Rauschen bei UKW-Stereoempfang vermindern

Unter **Werkzeuge → Optionen → FM-Rauschfilter** können Sie das lokale Filter einschalten. Anfangs ist es aus. Mit **Herausgefiltertes Signal anhören** prüfen Sie, was entfernt wird. Sind Sprache oder Musik darin deutlich hörbar, nehmen Sie die Unterdrückung zurück. Bei 48 kHz entstehen rund 85 ms zusätzliche Wiedergabeverzögerung. MP3- und WAV-Aufnahmen behalten den empfangenen Ton. Beim UKW-Empfang schalten Sie den Filter mit **N** oder **Umschalt+N** um. Studio sagt den neuen Zustand an. Im Kiwi-Fenster schaltet **Umschalt+N** den AM-Rauschfilter um.

Tab wechselt den Regler, Pfeiltasten ändern den Wert um einen Schritt, Bild auf/ab um zehn und Pos1/Ende wählen die Grenzwerte. Das Einschalten, das Abhören der Differenz und jede Regleränderung sind sofort hörbar. OK speichert, Abbrechen oder Esc stellt den vorherigen Klang wieder her. Bei identischen Stereokanälen kann das Differenzsignal stumm sein. Schalten Sie das Abhören des herausgefilterten Signals aus, um wieder das Programm zu hören.

- **Stereodetails erhalten**. Höhere Werte schonen die Musik, lassen aber mehr Rauschen durch. Bereich 0–100 %, Vorgabe 25 %.
- **Lauteres Rauschen erkennen**. Erhöhen, wenn der Filter lauteres Rauschen durchlässt. Bereich 0–5×, Vorgabe 2×.
- **Stärke der Rauschunterdrückung**. Höhere Werte dämpfen das erkannte Rauschen stärker. Bereich 0–300 %, Vorgabe 150 %.
- **Messdauer für den Rauschpegel**. Eine kürzere Messdauer beschleunigt die Reaktion. Eine längere macht die Dämpfung gleichmäßiger. Bereich 0–10 000 ms, Vorgabe 2500 ms. Bis 1000 ms beträgt die Schrittweite 50 ms, darüber 100 ms.
- **Reaktion auf schwankendes Rauschen**. Bei gleichmäßigem Rauschen niedrig einstellen. Bei schnellen Schwankungen erhöhen. Bereich 0–100 %, Vorgabe 7,5 %.

### 7.6. Lokale AM-Rauschunterdrückung

Vergleichen Sie mit **Umschalt+N** die Sprachverständlichkeit mit und ohne Filter auf demselben AM-Sender. Das geht auch bei Synchron-AM. Beginnen Sie mit den Vorgabewerten und ändern Sie jeweils nur eine Einstellung. Wenn Wortenden fehlen oder Stimmen metallisch klingen, verringern Sie die Stärke.

**Umschalt+N** schaltet das Filter im Kiwi-Fenster um. Unter **Werkzeuge → Optionen → AM-Rauschunterdrückung** finden Sie die Einstellungen. Im neuen Profil ist das Filter aus. Es arbeitet in AM einschließlich breit und schmal sowie in SAM, SAL, SAU, SAS und QAM. Bei Stereo wird jeder Kanal getrennt verarbeitet.

Für die Wiedergabe im IQ-Modus haben Sie drei Möglichkeiten. Standard ist direktes Stereo-I/Q. Sie können auch den lokalen AM-Hüllkurvendemodulator wählen oder ohne Filter Stereo-I/Q und mit Filter AM hören. Bei der letzten Wahl schaltet Umschalt+N zwischen Rohsignal und entrauschter AM um. Mit dem AM-Demodulator bleibt die Demodulation beim Vergleich gleich. Eine IQ-WAV enthält immer die ursprünglichen Wertepaare. In AM/SAM erfolgt die WAV-Aufnahme vor dem lokalen Filter.

Voreingestellt sind SPP-MMSE, zeitliche 1D-Glättung mit geringer Latenz, 32 ms Fensterlänge und 12 dB Unterdrückung. Weitere Verfahren sind die Rauschschätzer nach Brandt und Martin, 1D-Glättung mit Vorschau, NLM 2D, NLM mit DFTT und BM3D. Die zweidimensionalen Verfahren benötigen mehr Rechenzeit. Wählen Sie während einer Passage mit reinem Störgeräusch **Rauschprofil erfassen (2 s)**. Das aktiviert das Filter und wählt das gemessene Profil. Die Statusmeldung neben der Schaltfläche zeigt den Abschluss an. Beim Umstimmen im selben Empfangszweig bleibt das Profil nutzbar. Nach erneutem Verbinden, einer Änderung des Analyserasters oder der verarbeiteten Kanalzahl müssen Sie es neu erfassen.

Wählen Sie einen **Filterparameter** und wechseln Sie mit Tab zum Regler. Die Pfeiltasten ändern den Wert um einen Schritt, Bild auf/ab um zehn, Pos1/Ende wählen die Grenzen. Einstellbar sind Breitband- und Tonstörunterdrückung in dB, Glättung, Weißung des Restrauschens, Maskierungsschutz, Subtraktionsstärke, Profilschätzung, Versatz beider Profile, DFTT-Korrektur und Fensterlänge. Die zuschaltbare Frequenzkurve hat Korrekturpunkte bei 250 Hz, 1 kHz, 3 kHz und 6 kHz. Positive Werte verstärken die Reduktion im jeweiligen Bereich. Der Transientenschutz erhält den Einsatz eines Tons. Mit **Herausgefiltertes Signal anhören** hören Sie, wie viel Sprache oder Musik verloren geht. Änderungen wirken sofort. OK speichert, Abbrechen stellt die vorherigen Werte wieder her.

## 8. Fehlerbehebung

### 8.1. Keine Verbindung

**Strg+Umschalt+R** verbindet den aktuellen Kiwi- oder FM-DX-Empfänger erneut. Lehnt ein Kiwi die Verbindung ab oder beendet er die Sitzung, lesen Sie den Grund im Verbindungsdialog. Eingabe schließt ihn. Bei Inaktivität und beim Hörzeitlimit für 24 Stunden nennt Studio die vom Empfänger gemeldete Minutenzahl.

Wechseln Sie mit Tab in die Liste der KiwiSDR-Server. Wählen Sie mit den Pfeiltasten eine Zeile. Die **Serverdetails** enthalten auch ausgeblendete Spalten. Der Filter für freie Kanäle beruht auf dem letzten Verzeichniseintrag. Beim Verbinden vergibt der Empfänger den Kanal. Bietet Kiwi an, den Empfänger im Browser zu öffnen, gelangen Sie mit Abbrechen oder Esc zurück zum ausgewählten Eintrag in der Liste. Scheitert die Verbindung zu einem Empfänger aus dem Verzeichnis oder den Favoriten, schließen Sie die Meldung. Der Fokus kehrt zum gewählten Eintrag zurück, sofern er noch in der Liste steht. Scheitert die Verbindung zu einer manuell eingegebenen Adresse, öffnet Studio die zuletzt verwendete Liste für diesen Empfängertyp. Beim ersten Mal öffnet sich das Verzeichnis.

**Stark angepasste FM-DX-Server können mit Studio inkompatibel sein.** Studio verwendet das Standardprotokoll von FM-DX Webserver. Hat der Betreiber die Übertragung von Ton, Abstimmkommandos oder RDS-Daten geändert, können einzelne Funktionen ausfallen. Unter Umständen lässt sich keine Verbindung herstellen.

Adressen ohne Präfix verwenden bei Strg+U und in den Favoriten HTTP. Sie können http:// oder https:// ausdrücklich angeben. Meldet die automatische Erkennung **ext_api=0**, bietet Studio die Website des Empfängers an. Eingabe auf **Im Browser öffnen** öffnet sie, Esc führt zur Adresse zurück. Im lokalen Netz des Empfängers können Sie **In Studio verbinden** wählen, sofern der Betreiber lokale Anwendungen zulässt. Antwortet ein Gateway, weist aber den Audiostream zurück, erscheint der HTTP-Statuscode mit der Möglichkeit, die eingegebene Adresse im Browser zu öffnen.

Drücken Sie im **KiwiSDR-Warteraum** auf **Einreihen** die **Eingabetaste**. Mit **Tab** gelangen Sie zum **Warteschlangenstatus** und können Ihren Platz prüfen. Die Wiedergabe startet automatisch, sobald der Server einen Kanal zuweist. **Warteschlange verlassen** lässt den Warteraum geöffnet. **Esc** führt zur Empfängerliste zurück.

Ein fehlendes Zeitlimit bezieht sich auf die Hördauer. Ein sofortiges `too_busy` bedeutet meist, dass der Kiwi keinen Kanal zuweisen konnte. Nach etwa zehn Sekunden kann der Empfänger wegen des Anwendungslimits `ext_api` die Wiedergabe beenden. Im Browser kann der Empfang weiterhin funktionieren. Die Zahl nach `too_busy=` hängt vom Grund ab und gibt keine freien Plätze an.

Öffnet sich der SND-WebSocket ohne Daten, besteht eine Verbindung, aber die Antwort des Kiwi steht noch aus. Wählen Sie **Status abrufen**, um aktuelle Zahlen zu erhalten. Die Gesamtzahl umfasst auch Browsernutzer. Daher lässt sich daraus die genaue Zahl freier Kanäle für Anwendungen nicht ablesen. Wählen Sie bei Bedarf einen anderen Empfänger.

Behalten Sie die Adresse und den Port des öffentlichen KiwiSDR aus dem Verzeichnis bei. Studio prüft Weiterleitungen automatisch. Antwortet ein Kiwi-Proxy nicht, kann Studio denselben Empfänger über den zweiten Proxy prüfen. Mit gespeichertem Passwort bleibt Studio bei der ursprünglichen Adresse. Fehler **12002** mit dem Zusatz `/status` bedeutet, dass die Zeit für die Statusabfrage abgelaufen ist. Studio belegt zu diesem Zeitpunkt noch keinen Audiokanal.



### 8.2. Abstimmung bei FM-DX gesperrt

**Nur Administratoren** am Empfängernamen bedeutet, dass ein Administrator die gemeinsamen Einstellungen ändern kann. Andere Sperren erfordern ein Abstimmkennwort. Eine für Ihre Sitzung geltende Sperre meldet Studio nach etwa 2,5 s. Sie können weiter zuhören, RDS lesen, die lokale Lautstärke ändern und aufnehmen. Auch bei abgeschalteten gewöhnlichen Ansagen hören Sie, wenn der Betreiber die Steuerung wieder freigibt.

Wenn Sie das Kennwort haben, drücken Sie **Strg+B**, prüfen Sie die Empfängeradresse und bestätigen Sie die Kennworteingabe. Der Verbindungsstatus zeigt das Ergebnis. Für die Administratorsperre brauchen Sie das Administratorkennwort. Die Anmeldung gilt für die aktuelle Sitzung.

### 8.3. Kein Ton oder Aussetzer

Prüfen Sie **F6**, die Stummschaltung (**M**) und das Ausgabegerät (**Alt+D**). Versuchen Sie bei Aussetzern **F12**. Prüfen Sie mit **X** den DRM-Dienst. Für lokales DRM entpacken Sie den ganzen Ordner `drm`. Prüfen Sie bei HD Radio, ob `hd/KiwiHd.exe` vorhanden ist und die Messwerte unter **X** decodierten Ton anzeigen. Ein Sendername allein bestätigt nur den Empfang der Kennung.

### 8.4. Fehlende Ansagen oder Felder

Probieren Sie nach dem Verbinden **F3**, dann **F2** für automatische Ansagen. Prüfen Sie Sprache und Ansicht wie in Kapitel 2. Lassen Sie Tolk.dll und specbleach.dll neben der EXE-Datei.

## 9. Tastenkürzel

### 9.1. Verbindung und Wiedergabe

- **Strg+O** — Verzeichnis.
- **Strg+U** — Adresse.
- **Strg+H** — Verlauf.
- **Strg+L** — Frequenz.
- **Strg+F** — Favorit speichern.
- **Strg+Umschalt+F** — Favoriten öffnen.
- **Strg+P** — Wiedergabe oder Stopp.
- **M** — Stummschaltung.
- **R** — Aufnahme starten oder beenden.
- **Strg+Umschalt+R** — erneut verbinden.

### 9.2. Ansagen und Hilfe

- **F1** — Hilfe, dann 1–9 für die Kapitel.
- **F3** — Frequenz und PS.
- **F4** — PI und RadioText, DRM-Dienst oder Programmdaten bei HD Radio.
- **F5** — Empfangseinstellungen oder Empfangsqualität bei HD Radio.
- **F6** — Bericht.

### 9.3. Empfängertasten

- **Shift+H** aktiviert HD Radio auf Kiwi. **X** öffnet Programme und Messwerte, **F4** liest die Daten vor und **A** schaltet auf AM zurück. **F5** liest die Qualität vor, **F6** öffnet den Bericht und **Shift+R** nimmt I/Q auf.
- **FM-DX** — A für Antenne, S für Mono oder automatisches Stereo, N für Rauschunterdrückung, Strg+I für das Logbuch.
- **KiwiSDR** — A für AM, S für SAM, Umschalt+S für Synchronbetriebsarten, W zum Zurücksetzen der PLL, L für LSB, U für USB, Umschalt+T für Auto Notch, Umschalt+N für AM-Rauschunterdrückung.
- **DRM** — D für Server, Umschalt+D für lokalen Empfang, X für Dienste, Strg+1 bis Strg+4 zur Dienstauswahl, Umschalt+R für I/Q-Aufnahme.

## Mitwirkende

Copyright 2026 by Pompsoft, Patryk Faliszewski. Portions copyright 2026 TD Programs. [Website von TD Programs](https://tdprograms.ovh/)
