# FMDX Studio 0.6 beta 1. User guide

FMDX Studio lets you listen to FM-DX and KiwiSDR receivers over the internet and tune them from the keyboard. It runs on Windows 10 and 11. Choose x64 for 64-bit Windows or x86 for 32-bit Windows. Unzip the whole package and run FMDXStudio.exe.

Choose FM-DX for FM and RDS. Choose KiwiSDR for a channel of your own on long, medium or short wave. Reception depends on the remote aerial and its location.

In **F1** help, press **1–9** to jump to a chapter. **Ctrl+Home** returns to the contents. **Esc** closes help.

**Contents**

- [1. First steps](#1-first-steps)
- [2. Keyboard, speech and braille](#2-keyboard-speech-and-braille)
- [3. Finding and saving receivers](#3-finding-and-saving-receivers)
- [4. FM-DX reception](#4-fm-dx-reception)
- [5. Listening to a KiwiSDR](#5-listening-to-a-kiwisdr)
- [6. DRM digital radio](#6-drm-digital-radio)
- [7. Audio output and recording](#7-audio-output-and-recording)
- [8. Troubleshooting](#8-troubleshooting)
- [9. Keyboard shortcuts](#9-keyboard-shortcuts)

## 1. First steps

Check that the `hd` and `drm` folders are alongside `FMDXStudio.exe`. Studio uses them to decode HD Radio and local DRM.

### 1.1. First FM-DX reception

1. Press **Ctrl+O**, select **FM-DX**, then choose a country with the arrows.
2. Tab to the servers, select one and press Enter. With a known address use **Ctrl+U** and enter the host and port or full HTTP/HTTPS URL.
3. You hear the station already tuned in. **Ctrl+Up/Down** adjusts volume. **Ctrl+P** stops or resumes playback.

Everyone shares the tuner, filter and aerial. Before joining, use **Shift+F10 → Check status** in the directory to read the listener count, current frequency, signal strength and RDS.

### 1.2. Listening to AM on KiwiSDR

1. Press **Ctrl+O** and select **KiwiSDR**. In the search field enter part of a name, location, address, grid locator or aerial description.
2. Tab to the list, choose a receiver and press **Enter**. You need a free channel.
3. Press **Ctrl+L**, type an active frequency in kHz and press **Enter**. For example, 6070 means 6.070 MHz.
4. Check the mode with **F5**. If necessary, press **A** to switch to AM. **F3** reads the frequency.

### 1.3. Volume, stopping and closing

**Ctrl+P** stops Kiwi reception and releases the channel. Press it again to reconnect with the current settings. **Ctrl+Up/Down** adjusts volume, **M** mutes, **Alt+D** selects the session output device and **Ctrl+F4** closes the receiver.

**Tools → Reconnect** restores a connection after an interruption. **Ctrl+F4** closes a receiver and leaves Studio open. **Alt+F4** in the main window exits Studio.

## 2. Keyboard, speech and braille

### 2.1. Help and getting around

Press **Alt** or **F10** to select **File**. Use Left and Right to move along the menu bar. **F1**, or **Help → User guide**, opens this guide in the language you have selected. The cursor starts at the top of a read-only text field. Read with the arrow keys, jump with **Ctrl+Home** and **Ctrl+End**, copy a selection with **Ctrl+C** and close with **Esc**. **Help → About** shows the version and architecture. In the package, the Polish guide is instrukcja.md and the other languages are in the manuals folder.

Under **View → FM-DX fields** or **KiwiSDR fields**, choose which fields appear. Tab skips hidden fields and their shortcuts still work.

### 2.2. Readings on demand

- **F3** reads the current frequency and, on FM-DX, the PS station name if received. Press Enter first if you are still typing a frequency.
- **F4** reads PI and RadioText on FM-DX. In either DRM mode it reads the selected service name and its bit rate in kbit/s when available. In HD Radio it reads programme details, including the artist and title if available.
- **F5** reads the band, filter bandwidth, aerial and mono/stereo status on FM-DX. On Kiwi it reads the selected mode, such as AM, SAM or USB. In HD Radio it reads reception quality.

Leave focus in an RDS field for live braille. Use arrows in multiline fields or **Ctrl+C** on selected text. With Studio speech on, Down on the last line of PS, PI or RT reads the current value. Meters update roughly every half second, even in the focused field. **F6** takes a snapshot you can read at leisure and includes a button to copy RDS.

### 2.3. Automatic announcements

- **F2** toggles automatic frequency announcements.
- **F7**, **F8** and **F9** toggle automatic announcements of PS, RadioText and the transmitter respectively.

Studio announces the new setting and remembers it. You can check the settings in **View** or under **Automatic announcements**. F3–F5 work on demand with automatic announcements off. Use **Alt+Down** to open the bandwidth, aerial or mode list.

**Tools → Options → Automatic announcements** offers Automatic, SAPI, NVDA, JAWS or speech off. With SAPI forced, select an installed voice, rate, pitch and volume. The 20 optional readings cover frequency, PS, PI, RT, filter bandwidth, aerial, reception mode, volume, signal, ACI, CCI, current bandwidth, listener count, transmitter, both RDS data groups, iMS, EQ, connection status and Kiwi de-emphasis. iMS and EQ have separate checkboxes. A new profile starts with all automatic field readings off. Braille updates as data arrives. Speech waits briefly for related parts of PS or text before queuing the announcement.

Select **Transmitter** to hear the most likely match in the interface language. The announcement includes the station, power, site, distance and bearing when known. To read all matches, use the transmitter field or press **F6**.

After connecting, Studio gathers readings for about 0.65–1.5 seconds. “Connected” is followed by available selected fields, beginning with frequency as a value and unit. The short station name is introduced by “PS”. RadioText arriving later is spoken once assembled. Connection status shows playback state. Playback errors are also announced.

### 2.4. Language and start-up

**General** sets the interface language and whether to reconnect to the last receiver at start-up. Choose Polish, British English, Czech, German, Slovak or Ukrainian. By default Studio opens an empty window. In Options use Ctrl+Tab for the next tab, Space for a checkbox, OK to save or Cancel to discard changes.

## 3. Finding and saving receivers

### 3.1. FM-DX directory

Sort countries alphabetically or by receiver count. You can hide locked and offline receivers. Studio remembers both choices even if you leave with Esc. **Search** searches receiver names in all countries using the current filter. Type part of a name and Tab to the results. **Server details** includes the description, tuning range, location and any published contact details.

### 3.2. KiwiSDR directories and filters

In the directory, **Alt+I** selects KiwiSDR, **Alt+A** goes to the catalogue selector, **Alt+2** toggles 20.25 kHz I/Q and **Alt+L** toggles the time-limit filter on the worldwide list.

In the Kiwi directory selector, **RX-TX — all countries** lists entries tagged as KiwiSDR on the RX-TX map. Filter by a country from the list, or search by country name or code. All countries includes entries with no country recorded. Studio remembers your choice. **KiwiSDR — worldwide** returns to the AetherSDR list and its time-limit, free-channel, API and 20.25 kHz I/Q filters.

Use **Only 20.25 kHz I/Q** for receivers marked “20 kHz” by Kiwi. **Receivers with API access** selects those advertising channels for applications. You can combine these with free channels and a location search. **Receivers with no time limit** on the worldwide list excludes receivers reporting an inactivity or daily per-IP limit, as well as entries with missing or unspecified limit information. Masked frequencies alone pass this filter. Studio remembers the filters.

RX-TX supplies its own locations. An empty list means no entries match the country and search text. Studio checks the selected KiwiSDR or compatible Web-888 when you connect. **status=private** means the operator has turned off the receiver's official directory listing. Studio still requests an audio channel. The receiver may require a password, be full or enforce a listening limit. **Refresh** fetches the directory again.

In the worldwide directory, **Fewer users than API channels** (**Alt+U**) selects receivers with a free channel and fewer users in total than the application limit. Combine this with the time limit filter. Some usable receivers may disappear because the count includes browsers.

In the directory or Favourites, press **Shift+F10** on a Kiwi and choose **Check status**. Studio reads `/status` without taking an audio channel. Use the arrows to read the current user count, API limit and time limit information. **Esc** returns to the list.

To hide entries containing a particular name or part of an address, put a minus sign directly before the search text. The other filters stay in effect.

### 3.3. Columns and sorting

In the list, press **Shift+F10** or the Menu key and choose **Choose and arrange columns**. Select a column, then Tab to **Show column**, **Move up** or **Move down**. **Save** keeps the layout.

**Shift+F10 → Sort by** lets you choose a column. A newly selected column starts in ascending order. For the strongest readings first, select overall/HF SNR and then **Descending**. Clicking a column heading again reverses the order. The menu marks the column and direction. Studio keeps your selection on the same receiver and saves the sort order.

Server details and the column chooser spell out the symbols. The musical note means 20.25 kHz I/Q, the satellite dish GPS clock correction, the hourglass a time limit, the barred circle masked frequencies, the radio a server DRM decoder and the signal bars an aerial switch. A cyclone next to Wideband means wideband mode. Next to a number such as D11.8 it identifies the Debian release. A plain “Limits” means the operator has not specified which limits apply.

### 3.4. Addresses and history

Press **Enter** on a receiver to listen. To enter an address, press **Ctrl+U**, type a host and port such as radio.example:8073 or a full URL, and press Enter. Server type defaults to **Auto-detect**. You can select FM-DX or KiwiSDR yourself if detection fails. A browser-only receiver has an **Open in browser** command in its context menu.

In **Ctrl+U**, press Down or **Alt+Down** to choose from the last 20 addresses, or type a new one. **Ctrl+H** opens the last 10 receivers used from the directory. Use the arrows and Enter to connect or Esc to close. Both lists remember the receiver type after reception is confirmed.

### 3.5. Favourites and passwords

**Ctrl+F** saves the current frequency, receiver settings and signed-in password as a favourite. Studio gives a short confirmation. You can save several frequencies for one receiver.

**Ctrl+Shift+F** opens **Favourite servers** even from the tuning field. Select a receiver with the arrows and press Enter to connect, or Esc to carry on listening.

On a receiver, **Ctrl+C** copies its address and **Ctrl+F** adds it to favourites. Shift+F10 or Menu also offers location lookup and opening the receiver's website. In **Favourites**, enter a name and address to add one manually. **Ctrl+E** edits the selected entry. **Delete** asks for confirmation before removal.

When adding a favourite by hand or editing it with Ctrl+E, you can fill in **Optional password**. FM-DX signs in automatically and shows whether the server granted tuning or administrator access. For Kiwi, enter the listener password. Windows protects the saved password for your account and the chosen receiver address and type. To remove it, press Ctrl+E, clear the field and save. Re-enter it if you change the address or receiver type. If you have several favourites at the same address, select the entry for the account you want.

## 4. FM-DX reception

### 4.1. Tuning in MHz

- You can start typing a frequency anywhere in the receiver window, even while reading PS or signal strength. On FM-DX, enter 875 for 87.5 MHz or 0.225 for 225 kHz. On Kiwi, enter kHz. Typing in either filter edge field changes that edge.
- **Ctrl+L** selects the frequency. Try 101.1, 101.15, 102,3, 104,900 or 98 and press Enter. Esc or leaving the field discards an unfinished entry.
- **[** and **]** tune down and up on the full grid anywhere in the receiver window. Hold **Shift** for 0.01 MHz steps.
- In the frequency field Up/Down tune by 0.01 MHz. Right/Left follow the grid, normally 0.1 MHz on FM and 0.03 MHz in the OIRT band from 65.90 to 74.00 MHz.

In either receiver, type a frequency and press **Enter**. Studio selects the whole value so the next digit starts a fresh entry.

### 4.2. Aerial, stereo and receiver filters

- **A** selects the next aerial. **S** toggles forced mono and automatic stereo.
- **Minus** and **Equals** on the number row select the previous and next filter bandwidth. The grave accent key beside 1 selects Auto if offered. You can also use the list.
- **Q** toggles iMS to reduce multipath distortion. **W** toggles EQ (cEQ), which can narrow the bandwidth below 56 kHz. Both are under Tools. **F6** gives the last state reported by the tuner.

Readings update when the tuner confirms a setting, including changes by other listeners. If nothing confirms a command within about 2.5 seconds, Studio reports it in Connection status.

You can select iMS, EQ, both or neither. **Q** keeps the current EQ setting and **W** keeps the iMS setting. The tuner receives both settings together. If it changes the other filter as well, Studio sends your selection once more. If the tuner still does not confirm it, Studio announces the last reported states and shows them in Connection status.

Some receivers report an unknown filter state. If you have not yet chosen the other filter in the session, Q or W opens **Choose filters**. Select both off, iMS only, EQ only or both on. Enter sends the pair and Esc closes without sending it. When both states are unknown Q suggests iMS only and W suggests EQ only. While connected, subsequent presses use your choice if the receiver still reports no clear state. Menu ticks reflect the tuner's reports. Connecting alone leaves the filters as found.

On a TEF668x with recognised firmware, **Filter bandwidth** offers 3, 4, 6 and 8 kHz on long, medium and short wave. Tuning back to OIRT or FM restores the FM filters. If the server only reports the current bandwidth, the value is marked “read-only”.

Under **Tools → AM tuner settings**, select the RF AGC threshold. Level 0 has the highest threshold (102 dBµV) and level 3 the lowest (94 dBµV). A lower threshold reduces gain sooner on strong signals. Compatible FM-DX-Tuner receivers also offer an aerial attenuator from 0 to 36 dB in 6 dB steps. Retuning resets it to 0 dB. The server reports the AGC setting but gives no readback for attenuation. **CCI** indicates co-channel interference. **Q** and **W** control the FM and OIRT filters.

### 4.3. Reading RDS and identifying transmitters

The **Transmitter** field lists the service, transmitter site, ERP in kW, polarisation, distance and bearing from the remote receiver. Results may also include database PI, the main or regional PI used for the match, transmitter ID and a score. Higher scores mean the server ranks that match more highly. Several transmitters can carry the same programme on the same frequency with the same PI.

In **Tools → Options → Advanced**, set the number of transmitter matches per PI to **1, 2, 3 or all**. The default is one. This also applies to F6 and directory status checks. The server's main match counts as the first. If it supplies only one site, that is all any setting can show.

**RDS technical data → AF method** distinguishes method A (one list) and B (each alternative paired with a reference frequency). “Undetermined” means the necessary sequence of type 0A groups has not arrived. Some servers provide only a ready-made AF list, which you can still use. “No AF” means the station explicitly transmitted the code for no alternatives.

### 4.4. FM-DX reception log

**Ctrl+I** logs the current station. It also works with automatic logging off or playback stopped. Studio confirms the entry or tells you the station is already in the log. To log a station without RDS by hand, all you need is a frequency confirmed by the receiver.

In **Tools → Options → Reception log**, select **Log FM-DX stations automatically** to log as you tune. This is off by default. Choose tab-separated TXT or comma-separated CSV. Type a path in **Log folder** or choose a folder. Leaving it blank uses **fmdx logs** in Studio's working directory. Studio creates the folder and file when it writes the first entry.

The default columns are frequency in MHz, PI, PS, the transmitter description as announced in English, and signal strength in dBf at the time of logging. Toggle individual columns with Space. You can also log UTC time, FMList transmitter ID, RadioText, ITU country code, alternative frequencies, stereo/mono and receiving aerial. A blank field means the information was unavailable.

Studio checks frequency, PI and FMList transmitter ID for duplicates. Without an ID, it uses PI and PS. If the database has no description, PS also goes in the transmitter column. A station with a changing PS and no database match can therefore produce several entries. Manual and automatic logging share the same checks, even if you hide the identifying columns.

The filename contains the server name with unsuitable characters removed, followed by the UTC date and time the connection began. Reconnecting starts a separate log. Changing the folder, format or columns starts a new file on the next entry. A number distinguishes files whose names would otherwise coincide.

### 4.5. Receiver fields in Tab order

Tab moves forwards and Shift+Tab moves back.

1. **Play or Stop** names the available action. RDS and meters remain live with audio stopped.
2. **Frequency (MHz)** accepts manual tuning.
3. **RDS PI** gives the programme identification code.
4. **RDS PS** gives the short station name.
5. **RDS RT** carries RadioText such as the title, artist or a station message.
6. **RDS programme and traffic** shows TP, TA, the music/speech flag and PTY. TP means the service carries traffic information. TP and TA together indicate a current announcement. TA with TP off points via EON to another service with traffic information. Its PI, PS, traffic flags and transmitted frequencies may be available.
7. **RDS technical data** includes LIC (0x20 means Polish), the country identifier CI, extended country code ECC, AF, long station name, broadcaster clock and additional service IDs. An EWS channel number in a service identification group identifies a warning channel. The number alone says nothing about an active warning.
8. **Filter bandwidth** lists the available settings or reports “unsupported”.
9. **Aerial** lists the inputs or shows “unavailable”.
10. **Signal strength** is in dBf.
11. **ACI** helps assess adjacent-channel interference.
12. **CCI** helps assess co-channel interference and multipath.
13. **Current bandwidth (kHz)** gives the tuner's actual filter width, which can vary in Auto.
14. **Reception mode** shows forced mono or automatic stereo and, when known, what is being received.
15. **Volume** shows the local listening level and mute state.
16. **Listeners** gives the number reported by the server.
17. **Alternative frequencies (AF)** are in MHz. Browse with the arrows. Enter, Space or a single click tunes the selected frequency.
18. **Transmitter** gives the server's identification and any other matches.
19. **Connection status** includes receiver and audio status, playback information, the latest message and the recording path while recording.

## 5. Listening to a KiwiSDR

### 5.1. Tuning in kHz

Kiwi assigns you a separate channel. **Ctrl+L** selects the frequency in **kHz**. Enter 225 for 225 kHz (displayed as 225.0), 6070 for 6.070 MHz, or 7100.125 for 7,100,125 Hz. Press **Enter**. The FM-DX field uses MHz. There you would enter 0.225 for 225 kHz if the tuner covers it.

Select **Auto** in the Kiwi tuning step list. Tuning uses 5 kHz up to 110 kHz, 9 or 10 kHz channels up to 1791 kHz, and 5 kHz above that. **Z** switches between 9 and 10 kHz while keeping the current frequency.

**Tuning step** selects the grid and leaves the current frequency in place. **[** and **]** move to the next grid point below or above. With a 9 kHz step, 1000 kHz steps down to 999 or up to 1008. With 10 kHz selected, 999 steps up to 1000, then 1010. The default is 1 kHz. In the frequency field, Left and Right do the same. Up and Down use a finer grid of 100 Hz for steps up to 5 kHz and 1 kHz for steps of 9 kHz or more. At 1000.45 kHz with a 5 kHz step, Up lands on 1000.5 and Down on 1000.4. **Shift+[** and **Shift+]** tune in 1 Hz steps.

### 5.2. Modes and bandwidth

Select a reception mode from the list or use the keys below. Filter edges are in Hz relative to the tuned frequency. Apply them with **Enter** or **Tune**. Signal level is in dBm. **F6** opens the receiver report.

- **L** selects LSB and **U** selects USB. From another mode, **A** selects standard AM with a −4900 to +4900 Hz filter. Successive presses select wide, narrow and then standard AM again.
- **S** selects synchronous AM. **Shift+S** cycles through SAM, SAL (lower sideband), SAU (upper sideband), SAS (stereo) and QAM (C-QUAM stereo). **W** resets the PLL in these modes.
- **P** narrows the passband and **Shift+P** widens it.

**If you hear a steady whistle**, press **Shift+T** or choose **Tools → Auto Notch (KiwiSDR)**. Studio suppresses persistent tones locally in standard, wide and narrow AM, SAM, SAL, SAU, USB and LSB. Recordings keep the incoming audio. The filter starts off. It is independent of AM noise reduction (**Shift+N**) and is bypassed in CW, NBFM, stereo, I/Q and digital modes. Sustained musical notes can also be affected. Press **Shift+T** again to compare.

In **Tools → Options → Advanced**, press **Tab** to reach **Advanced KiwiSDR settings**. This group contains **Local Auto Notch (Shift+T)**, synchronous AM and automatic gain control (AGC). Press **OK** to apply your changes. To start over, choose **Restore KiwiSDR defaults** and confirm with **OK**.

- **SAM PLL speed** sets how quickly Kiwi tracks the carrier. Start with **Medium**. For a weak, steady carrier try **DX**. **Fast** follows changes more quickly. Press **W** in the receiver to restart synchronisation.
- **SAM sideband suppression** applies in SAM. If you hear interference on one side of the carrier, select the side to suppress. By default neither side is suppressed.
- **Fade compensation** helps even out changes caused by fading. **Block DC** removes a constant offset from the signal. Both are off by default.

KiwiSDR demodulates the signal on the receiver, so changes to synchronous AM also affect the sound recorded with **Fade compensation**.

### 5.3. Gain, compression and de-emphasis

- **Minus** lowers the AGC threshold by 1 dB. **Equals** raises it. In the AGC threshold field, **Page Up** lowers the threshold by 6 dB and **Page Down** raises it by 6 dB. The arrow keys move in 1 dB steps from −130 to 0 dB.

In **Advanced KiwiSDR settings**, adjust how the gain responds when the signal level changes.

- **AGC hang** delays the rise in gain after a strong signal. It can reduce sudden increases in noise between words. It starts off.
- **AGC slope** sets how much the output level changes as the input rises above the threshold. The range is 0–10 and the default is 6.
- **AGC decay** sets how quickly gain recovers when the signal weakens. Longer times give steadier levels. The range is 20–5000 ms and the default is 1000 ms.

In IQ, local DRM or HD Radio, Tab to **I/Q gain**. The default is Automatic (AGC). Select 0–120 dB for fixed gain, then use Minus and Equals for 1 dB steps. **Home** in the list restores AGC. You can still type a leading minus in the lower filter edge field.

- **C** toggles mono audio compression. Stereo and I/Q use full samples.
- **/**, the slash key beside the full stop on a UK keyboard, switches **Kiwi de-emphasis** for your channel. In AM, mono synchronous SAM/SAL/SAU, SSB and CW the choices are off, 75 µs and 50 µs. In NBFM they are off, bass cut and bass retained (+LF). You can also select them from the list. Studio remembers separate settings for NBFM and the other mono modes.

If Studio speech is on, slash announces the selected de-emphasis immediately. Select **Kiwi de-emphasis** under **Options → Automatic announcements** to hear it on connection or after a mode change. F6 also shows the setting. KiwiSDR versions from 1.577 apply de-emphasis on the server, including the mono audio recorded to WAV. In IQ, either DRM mode, HD Radio, SAS and QAM, slash announces that de-emphasis is unavailable.

### 5.4. HD Radio on AM

**HD Radio support is at a very early, proof-of-concept stage.** Audio may cut out or remain silent even if you see the station name. We welcome [your feedback](https://github.com/Patrykfa/FMDX-Studio/issues).

Tune to the station frequency and press **Shift+H**. Studio checks the centre for MA3 and can retune the same Kiwi channel to the upper or lower MA1 sideband. Allow around 15 seconds. You will hear silence during acquisition or signal loss. Press **A** in the receiver to return to AM at the station frequency.

With 12 kHz I/Q, one clear sideband can carry enough data for MA1 base audio. Leave the station frequency in the tuning field. Studio shifts the Kiwi channel centre by 10 kHz for a 12 kHz channel or by 7.5 kHz for a 20.25 kHz channel. The meters show the actual Kiwi frequency. After selecting a sideband, the decoder needs several seconds of uninterrupted reception to collect P1 data.

**X** opens **HD Radio services and data**. Press **Tab** to move from the programme list to **Audio layer**, **HD signal selection**, station text and meters. Choose a programme with the arrows or **Ctrl+1** to **Ctrl+8**. Only programmes with decoded audio are selectable. **F4** reads programme details including artist and title when available. **Esc** closes the window. In the receiver **R** records decoded audio to WAV.

To stay on one sideband, press **Tab** twice from the programme list to reach **HD signal selection**. Use the arrows to select **MA1, upper sideband**, **MA1, lower sideband** or **MA3, centre**. Choices outside the receiver range are omitted. **Home** restores **Automatic**. Changing the station frequency or leaving HD also restores automatic selection.

The base layer is the default. With 20.25 kHz I/Q, try **Enhanced when available** for an extra layer of the same programme. If it cannot be decoded, digital base audio continues. HD2 is a separate programme. The text shows the active layer. The meters show actual Kiwi tuning, offset, P1 errors, HDC packets and P3 status. Training symbols alone do not confirm audio.

The receiver and **X** show the station name in **Station (PS)**, the FCC Facility ID in **FCC ID (PI)** and the artist, title, website and station messages in **Programme (RT)** when available. In the receiver, **F7** toggles station announcements and **F8** toggles programme text. PI has its own announcement setting. Until the US country code is confirmed, the station number is labelled **SIS ID (PI)**.

**F5** reads reception quality. **F6** opens a report that stays unchanged as you read. Both work in the **X** dialogue too. Use Up and Down to read the meters. Kiwi RF is the server reading in dBm. I/Q RMS and peak levels are in dBFS after gain. Higher estimated pilot SNR and MER are better. Lower error vector magnitude (EVM) and estimated pre-correction BER are better. L and U denote the lower and upper sidebands. Missing measurements are unknown.

PCI P1, SIS CRC-12 and RS P1 count valid blocks against all checked blocks since RF synchronisation. RS P1 (B) counts corrected bytes. HDC CRC-8 shows valid, damaged and missing packets. HDC PCM shows the proportion of frames yielding audio. The core, enhancement and total rates count valid audio payload over up to 64 frames (2.97 s). Losses reduce the rates.

If you see a station name but hear no sound, check **P1** synchronisation. P1 carries the data for base audio. A single MA1 sideband carries half the coded bits, leaving less margin for error correction. To compare the two sidebands, use **SNR P1** and **MER** and check how many **HDC PCM** frames yield audio.

HDC mode 2 (0010) allows a core up to 20 kbit/s and an optional enhancement up to 16 kbit/s in MA1 or 20 kbit/s in MA3. SBR restores high frequencies. PS in the codec details means Parametric Stereo. HDC uses AAC tools.

SIS can identify the station when the signal is too weak for audio. After loss of sync the last station name can remain for ten seconds, marked as the last reading. Retuning clears it. Automatic selection usually tests a detected sideband for up to 14 seconds, or up to 25 seconds with stable training symbols but no name or while recording I/Q.

**Shift+R** starts or stops I/Q capture in either window, even before lock. Each retune starts a new WAV named after the actual Kiwi centre frequency. I is on the left and Q on the right. After a quick sweep, recording allows up to 15 s per sideband without pilots. Allow about a minute for both sidebands. Manual retuning or changing mode stops capture. **R** records audio independently.

## 6. DRM digital radio

### 6.1. Choosing a decoder

- **D** selects the Kiwi's DRM decoder, subject to the operator's configuration and decoder availability.
- **Shift+D** selects **DRM (local)**. Tune to the centre of the transmission. Studio streams I/Q to the bundled Dream decoder with FDK AAC. Keep the drm folder beside FMDXStudio.exe. This also works on 20.25 kHz receivers without server-side DRM. Playback and programme recording become available after synchronisation.

The I/Q bandwidth determines how much of the transmission fits in the channel. At 20,250 complex samples/s, local DRM requests −10,125 to +10,125 Hz around the tuned frequency. The service itself also determines the audio bandwidth. With server-side DRM, a 12 kHz audio stream can reproduce frequencies up to about 6 kHz.

The experimental KCBS / EVS mode needs an extra decoder which is not included in the standard package.

### 6.2. DRM services and Journaline

In the receiver or the services dialogue, **Ctrl+1**, **Ctrl+2**, **Ctrl+3** and **Ctrl+4** select the corresponding service slot with either decoder. If only one service is broadcast, the slot is empty or the service is already selected, nothing changes. Changing service returns Journaline to its home page.

After **D** (server DRM) or **Shift+D** (local DRM), press **X** to open **DRM services and data**. You can also use the receiver button or the **View** menu. Four radio buttons correspond to service slots in the multiplex. Each gives the number, label, ID and type. Use the arrows or Space to select a service. Allow a few signalling cycles for labels and other details to arrive.

You can read and copy the latest configuration in **Multiplex and service parameters**. Updates preserve the reading position and selection. The local decoder shows the AAC object type, core and output sample rates, frame length, SBR and stereo coding. For xHE-AAC it also reads noise filling and bandwidth extension tools from the configuration. In server mode the available details depend on the Kiwi report.

**Journaline** shows the current page title and text. Select a **Journaline link** and activate **Open link**. **Back** and **Home page** help you navigate. Pages are broadcast in a cycle, so a link may appear before the article arrives. Esc closes the dialogue and returns keyboard control to the receiver.

### 6.3. Reading the DRM meters

While DRM is running, Tab to **DRM meters** in the receiver or the services window. Up and Down choose a measurement, starting with SNR, MER and WMER MSC. The selected row stays in place as the value and description change. A missing measurement shows “No data”. **View → KiwiSDR fields → Show KiwiSDR connection status** controls the separate status field. Studio remembers this setting.

**SNR** is the signal-to-noise ratio. Studio shows a grade from 1 to 8 and estimates the threshold for the current modulation, bandwidth and protection level. Fading and interference can raise the SNR needed for continuous audio. Without valid SDC data, Studio shows a range of thresholds and gives a grade only if every possible protection level gives the same result.

**IF level** measures the demodulator input relative to digital full scale. Higher grades mean a stronger input. At 8/8 there is at most 1 dB of headroom. **MER** and **WMER MSC** measure how closely received constellation points match their ideal positions. Here 8/8 means the smallest error. **IF DC** gives the signal centre in the IF path. Local Dream also shows the offset from its nominal 6000 Hz.

FAC, SDC and server-side MSC show their present state and the number of valid reports out of the last 20. The stability grade appears after four reports. Local MSC indicates whether the decoder has delivered audio in the last 1.5 seconds. Protection A/B describes the error protection chosen by the broadcaster for the two parts of the stream.

### 6.4. Signal loss and recovery

On a weak signal, local DRM can play up to 32 consecutive damaged classic AAC frames if the frame structure is readable and HCR recovers at least 20% of the coded spectral lines. Whistles and fragments of speech may be audible. Each clean frame renews this allowance. If there is too little data to play, the codec can conceal up to four consecutive missing frames of known duration. During FAC loss the receiver keeps the tuned service settings for about 20 seconds. Signal meters may show “No data”.

Start with the default settings. A separate Polish reference, `drm-ustawienia.md`, covers the 24 settings for local DRM.

## 7. Audio output and recording

### 7.1. Output device and volume

**Alt+D** selects a device for this run, even before connecting. **Use global settings** returns to the Audio tab's choice.

**M** mutes or unmutes. **Ctrl+Up/Down** changes the level in five percentage-point steps. Under **Tools → Options → Audio**, select a permanent output device and a maximum volume of 100%, 125%, 150%, 200%, 250% or 300%. Reaching 100% from either direction during playback sounds an 800 Hz tone for 400 ms at a peak level of −1 dBFS on the selected output.

### 7.2. Recording a programme

During playback press **R** to start recording and again to stop. The command is also under Tools. FM-DX saves the incoming MP3 frames or PCM as WAV. Muting, adjusting volume or changing the output device affects monitoring. Recording works without a server recording plug-in and with tuning locked.

Studio saves recordings in Music by default. To choose another folder, use **Tools → Options → Recording → Choose folder**. FM-DX filenames include the frequency in MHz and the UTC start time. Retuning continues in the same file. Pressing **R**, stopping playback, disconnecting or closing the receiver finishes the file.

On KiwiSDR, **R** or **Record WAV** records programme audio in analogue modes, DRM and HD Radio. In IQ mode, the WAV contains the original 16-bit samples with I on the left and Q on the right. By default, you hear the same pair of signals. Section 7.6 describes the other monitoring options. Changing the stream type closes the current file.

### 7.3. Recording I/Q in DRM

**Shift+R** starts or stops a diagnostic I/Q WAV in either DRM mode. R still controls programme recording independently. Local DRM records the exact samples fed to the decoder, even before lock. With server-side DRM, Studio needs a second channel on the same receiver and frequency. If the server refuses it, programme playback continues. **Shift+D** lets you capture I/Q with local DRM using one channel. Look for **Kiwi_IQ_** in the recording folder. Retuning or changing mode ends the diagnostic recording.

### 7.4. Buffering on an unreliable connection

**F12** toggles extra buffering during FM-DX or KiwiSDR playback. It starts off. In **Tools → Options → Advanced**, set the maximum playback reserve to **250–4000 ms**. The default limit is 1500 ms. Studio initially buffers about 80% of the limit. With a four-second limit it starts at around 3.2 seconds and can hold more after interruptions.

With extra buffering and **Allow gradual catch-up**, Studio consumes one extra PCM frame every 32 output frames, or every 16 when the queue is long. Playback speeds up by 3.125% or 6.25% with a small rise in pitch. The queue can hold up to 30 seconds of late audio. **F6** reports its length. Recordings keep their original timing.

On the same tab, **FM-DX audio stream** defaults to Automatic. Studio starts with 3LAS MP3 and tries 3LAS WAV if the audio connection opens but delivers no MP3. You can select either format explicitly. WAV (PCM) requires support at the receiver. Recordings follow the incoming format. If you change format during a recording, the change takes effect the next time you start playback.

### 7.5. Reducing FM stereo hiss

**Tools → Options → FM noise reduction** enables local FM stereo hiss reduction. It starts off. Select **Listen to the removed signal** to hear what the filter takes out. If music or speech is clearly audible there, reduce the strength. At 48 kHz the filter adds about 85 ms of monitoring delay. MP3 and WAV recordings retain the incoming audio. During FM reception, press **N** or **Shift+N**. Studio announces whether noise reduction is on or off. In the Kiwi receiver, **Shift+N** toggles AM noise reduction.

Tab between sliders. Arrows move one step, Page Up/Down ten and Home/End to the limits. Enabling the filter, switching the difference monitor and moving sliders are audible immediately. OK saves your settings. Cancel or Esc restores the sound you had before opening Options. Identical left and right signals may give silence in the difference monitor. Clear the checkbox to return to programme audio.

- **Protect stereo detail**. Higher settings preserve more of the music and let more hiss through. Range 0–100%, default 25%.
- **Detect louder hiss**. Turn this up if the filter misses louder bursts of hiss. Range 0–5×, default 2×.
- **Hiss reduction strength**. Turn this up to reduce the hiss the filter has detected. Range 0–300%, default 150%.
- **Noise measurement time**. Shorter times respond faster. Longer times give steadier reduction. Range 0–10,000 ms, default 2,500 ms. The step is 50 ms up to 1,000 ms and 100 ms above it.
- **Response to changing hiss**. Keep this low for steady hiss. Turn it up if the hiss rises and falls quickly. Range 0–100%, default 7.5%.

### 7.6. Local AM noise reduction

To compare filtered and unfiltered speech on the same station, press **Shift+N** in AM or synchronous AM. Start with the defaults and adjust one setting at a time. If words lose their endings or voices sound metallic, reduce the strength.

**Shift+N** toggles the local filter in the Kiwi receiver. Under **Tools → Options → AM noise reduction** it starts off in a new profile. It works in AM, wide and narrow AM, SAM, SAL, SAU, SAS and QAM. In stereo the two channels are processed separately.

In **IQ monitoring** choose direct stereo I/Q (default), a local AM envelope detector, or stereo I/Q with the filter off and AM with it on. The last setting lets Shift+N switch between raw stereo and filtered AM. Choose the AM detector to keep the same detector on both sides of the comparison. IQ WAV files always contain the original sample pairs. Ordinary AM/SAM recordings take audio before the local filter.

The starting settings are SPP-MMSE, 1D time smoothing with low latency, a 32 ms window and 12 dB reduction. Alternatives include the Brandt and Martin estimators, 1D smoothing with look-ahead, 2D NLM, NLM with DFTT, and BM3D. The 2D methods take more processing time. During noise alone, choose **Capture noise profile (2 s)**. This enables the filter and selects the captured profile. The status beside the button tells you when it is ready. You can reuse it after retuning on the same signal path. Capture it again after reconnecting, changing the analysis geometry or changing the number of processed channels.

In **Filter parameter**, select a setting and Tab to its slider. Arrows move one step, Page Up/Down ten, and Home/End to the limits. You can adjust broadband and tonal reduction in dB, smoothing, residual noise whitening, masking protection, subtraction strength, profile estimation, offsets for both profiles, DFTT refinement and window length. Enable the frequency curve to adjust reduction at 250 Hz, 1 kHz, 3 kHz and 6 kHz. Positive values increase reduction there. Transient preservation helps retain the attack of a sound. **Listen to the removed signal** reveals how much speech or music the filter takes out. Changes are audible immediately. OK saves them and Cancel restores the previous settings.

## 8. Troubleshooting

### 8.1. Connection failed

**Ctrl+Shift+R** reconnects the current Kiwi or FM-DX receiver. If a Kiwi refuses the connection or ends the session, the **KiwiSDR connection** dialogue gives its reason. Enter dismisses it. For inactivity and daily listening limits Studio gives the number of minutes reported by the server.

Tab to **KiwiSDR servers** and use the arrows to select a row. **Server details** includes hidden columns. The free-channel filter uses the latest directory report. The receiver allocates the channel when you connect. If Kiwi offers to open the receiver in a browser, Cancel or Esc returns you to the list with that receiver selected. If a connection fails after you choose a receiver from the directory or Favourites, dismiss the message to return to the same entry, provided it is still listed. If a manually entered address fails to connect, Studio returns to the last list used for that receiver type, or opens its directory on first use.

**Heavily modified FM-DX servers may not work with Studio.** Studio speaks the standard FM-DX Webserver protocol. Changes to the audio stream, tuning commands or RDS feed can disable individual features or prevent a connection altogether.

In **Ctrl+U** and Favourites, an address without a scheme uses HTTP. You can enter http:// or https:// explicitly. If auto-detection finds **ext_api=0**, Studio offers the receiver's website. Enter on **Open in browser** opens it. Esc returns to the address field. On the receiver's own network you can choose **Connect in Studio** if the operator allows local clients. If a gateway answers but refuses the audio connection, the dialogue gives the HTTP code and offers to open the original address.

In the **KiwiSDR waiting room**, press **Enter** on **Enter queue**. Use **Tab** to check your position under **Queue status**. Playback starts automatically when the server assigns you a channel. **Exit queue** keeps the waiting room open. **Esc** returns to the receiver list.

No advertised time limit refers to listening time. An initial `too_busy` usually means the Kiwi could not allocate a channel. After about ten seconds the receiver may stop audio because of the application limit `ext_api`. A browser may still work. The number after `too_busy=` depends on the reason and does not indicate free places.

If the SND WebSocket opens without data, Studio has connected but has yet to receive a response from Kiwi. Choose **Check status** to review the latest figures. The total includes browser users, so it cannot tell you exactly how many channels are free for applications. If necessary, choose another receiver.

Keep the address and port listed for a public KiwiSDR. Studio checks redirects automatically. If a Kiwi proxy does not respond, Studio can check the same receiver via the other proxy. With a saved password it keeps the original address. Error **12002** with `/status` means the request for receiver status timed out. Studio has not taken an audio channel at this point.



### 8.2. FM-DX tuning is locked

**Admin only** beside the receiver name means an administrator controls shared settings. Other receivers use a tuning password. Studio reports a lock affecting your session after about 2.5 seconds. You can still listen, read RDS, adjust local volume and record. Studio announces when control is restored, even with routine announcements off.

If you have the password, press **Ctrl+B**, check the displayed receiver address, enter the password and confirm. Connection status shows the result. Admin-only access requires the administrator's password. The credentials apply to this session.

### 8.3. No sound or broken audio

Check **F6**, mute (**M**) and the output device (**Alt+D**). For interruptions try **F12**. In DRM check the selected service with **X**. For local DRM extract the whole `drm` folder. For HD Radio, check that `hd/KiwiHd.exe` is present and that the meters in **X** show decoded audio. A station name alone only confirms reception of identification data.

### 8.4. Missing speech or fields

Try **F3** after connecting, then **F2** for automatic announcements. Check the speech mode and the View menu in chapter 2. Keep Tolk.dll and specbleach.dll beside the EXE.

## 9. Keyboard shortcuts

### 9.1. Connection and playback

- **Ctrl+O** — directory.
- **Ctrl+U** — address.
- **Ctrl+H** — history.
- **Ctrl+L** — frequency.
- **Ctrl+F** — save favourite.
- **Ctrl+Shift+F** — open favourites.
- **Ctrl+P** — play or stop.
- **M** — mute.
- **R** — start or stop recording.
- **Ctrl+Shift+R** — reconnect.

### 9.2. Speech and help

- **F1** — help, then 1–9 for chapters.
- **F3** — frequency and PS.
- **F4** — PI and RadioText, DRM service or HD Radio programme details.
- **F5** — reception settings or HD Radio quality.
- **F6** — report.

### 9.3. Receiver shortcuts

- **Shift+H** selects HD Radio on Kiwi. **X** opens programmes and meters, **F4** reads details and **A** returns to AM. **F5** reads quality, **F6** opens a report and **Shift+R** records I/Q.
- **FM-DX** — A for aerial, S for mono or automatic stereo, N for noise reduction, Ctrl+I for logging.
- **KiwiSDR** — A for AM, S for SAM, Shift+S for synchronous modes, W to reset the PLL, L for LSB, U for USB, Shift+T for Auto Notch, Shift+N for AM noise reduction.
- **DRM** — D for server, Shift+D for local, X for services, Ctrl+1 to Ctrl+4 to select a service, Shift+R for I/Q recording.

## Credits

Copyright 2026 by Pompsoft, Patryk Faliszewski. Portions copyright 2026 TD Programs. [TD Programs website](https://tdprograms.ovh/)
