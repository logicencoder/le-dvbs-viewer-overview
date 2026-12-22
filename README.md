# Le DVBS Viewer

![Le DVBS Viewer playing a TV channel: channel list of 59 stations with satellite and frequency, live picture, infobar with now and next programme, transponder, signal bars and stream badges, timeshift slider and info bar (lab copy, invented data)](assets/le-dvbs-viewer-player.png)

> **About the screenshots:** they come from a lab copy of the real program with invented stations, guide data and a generated test broadcast, so that no broadcaster's picture is shown. The program itself is fully working and in use on my own Linux receiver computer with real satellite tuners. The two pictures of the web interface were taken with a real channel list.

Le DVBS Viewer is a Linux desktop program for satellite TV and radio over DVB-S and DVB-S2. It drives the tuner itself, a USB tuner through the Linux DVB API or a SAT>IP server on the home network, and puts into one window what on Windows is split between a viewer such as DVBViewer or AltDVB, a scanner, a transponder analyzer such as TransEdit and a spectrum tool such as CrazyScan: live TV and radio with timeshift, recording and a recording planner, an electronic programme guide, teletext and DVB subtitles, a channel list editor, a channel scan with DiSEqC switches and dish motors, a transponder analyzer, signal analysis with spectrum, blind scan and constellation, and a web interface for the phone. It is built by [Logic Encoder](https://logicencoder.com) for a satellite enthusiast who runs Linux and wants the whole receiver chain, from the LNB to the recorded file, under their own control.

## Tech stack

| Layer | Technologies |
|---|---|
| Application | Rust, a Cargo workspace of four crates: stream parsing, tuner access, the receiver engine and the desktop program |
| Interface | GTK 4 (gtk4-rs), a light and a dark look, English and Slovak |
| Playback | GStreamer (`playbin3`, `appsrc`, `gtk4paintablesink`), NVIDIA NVDEC hardware decoding with a processor fallback, GStreamer deinterlacers |
| Tuner access | Linux DVB API v5 ioctls for frontend, SEC and demux, the neumo-drivers extensions for tuner spectrum, I/Q samples and blind tuning, a SAT>IP 1.2.2 client over RTSP |
| Stream parsing | Own MPEG-TS and PSI/SI parser (ISO 13818-1, ETSI EN 300 468), teletext decoder (ETS 300 706 level 1.5), DVB bitmap subtitle decoder (EN 300 743) |
| Conditional access | libdvbcsa for descrambling, an OSCam DVBAPI protocol 2 client, BISS keys |
| Web interface | A small HTTP server in the program, one HTML page, live MPEG-TS for VLC and fragmented MP4 for the browser (`mp4mux`, `nvh264enc`) |
| Background recording | systemd user timer with `WakeSystem`, so a suspended computer wakes for a scheduled recording |

## Watch TV and radio from a Linux tuner

The main window follows the layout of the Windows satellite viewers: a menu bar (File, View, Channels, Playback, Recording, Tools, Settings, Help), a toolbar, the channel list on the left, the picture in the middle with the playback controls under it and an info bar at the bottom. The engine owns the single tuner and retunes only when the next channel lies on another transponder, so switching between the stations of one multiplex needs no new lock. A chosen channel is kept alive: after an interruption of the signal the engine tunes again by itself until the user picks something else, and when no picture arrives the window says why in a plain sentence (no signal on this transponder, encrypted with no key, no data from the tuner) instead of showing a black picture.

Video is decoded on an NVIDIA card through NVDEC, and the processor takes over when that switch is turned off. Interlaced broadcasts in 1080i and 576i can be shown with no deinterlacing, an automatic choice, a linear filter with low load or the motion-adaptive GreedyH filter; progressive channels are left untouched. The picture follows the broadcast aspect ratio or is set to 16:9, 4:3, a zoom that cuts the edges or a stretch to the window. Audio tracks are named by language and codec and chosen by a preferred language, and the same applies to subtitles. F12 saves a screenshot of the picture, Ctrl+Plus and Ctrl+Minus scale the whole window, and fullscreen shows the channel list as a panel over the picture and hides the pointer while it rests. Every command has its keyboard shortcut listed in one table that the menus, the toolbar tooltips and the Help > Keyboard shortcuts window all read.

## See the signal and the stream on the picture

Enter or Ctrl+I brings up an infobar over the picture. It shows the channel number and name, the current programme with its start, a progress bar and the remaining minutes, the next programme, the transponder (system, modulation, frequency, polarisation, FEC, symbol rate, satellite), the picture size, the date and the clock. The signal row gives the carrier-to-noise ratio in dB with a quality bar, the input level in dBm with a strength bar, the bit error rate after the inner code and the count of packets lost or damaged since the channel started. Badges mark HD, 16:9, encrypted or free-to-air, AAC, Dolby, teletext and HbbTV, a row of conditional-access systems lights the ones the channel offers and the one in use, and the transport rate is shown with its maximum. A second press of Enter opens the descrambling panel with the system, CAID, provider, ECM PID, the ECM answer time with average, minimum and maximum, and the number of control words received. Settings > OSD sets how long the infobar stays, whether a channel change shows it, whether it sits at the top or the bottom, how long messages stay and the size of the overlay.

The info bar under the picture keeps the same facts in two fixed-width rows that do not jump while the numbers change: station, now and next, playback status and clock on the first row; satellite, frequency, polarisation, system, symbol rate, FEC, service ID and DiSEqC port, picture size and frame rate, transport rate, a lock lamp and the SNR and level bars on the second.

## Radio with a picture of its own

![Le DVBS Viewer playing a radio station: antenna emblem, station name, current programme from the guide and stereo level bars, with the channel list on the left (lab copy, invented data)](assets/le-dvbs-viewer-radio.png)

A station without video gets a picture of its own: a calm gradient, a drawn antenna emblem, the station name, the current programme from the guide and level bars for each audio channel that follow the real sound through the GStreamer `level` element. With no level data the bars stay empty, so nothing on the screen moves unless sound does. Radio stations go through the same timeshift, recording and guide as TV channels.

## Pause, rewind and save live TV

Timeshift writes every packet of the current channel into a chain of segment files, automatically for each channel when that setting is on. It has no size limit: when the disk has only 2 GB left, its oldest part is released, so reception, playback and recordings never stop for lack of space. The tuner never waits for the disk; data arrives in memory and a thread of the buffer moves it to the files, and when the folder cannot be written, or only slower than data arrives, the newest data stays in memory. The slider under the picture shows the position against the buffered time and seeks with a click or a drag; the arrow keys jump 10 seconds, Ctrl+Arrow 30 seconds and Shift+Arrow one minute, and End goes back to live. File > Save Buffer writes the buffered stream to a TS file, and File > Open TS file plays a recording or any other transport stream in the same window.

## Record now, by the guide or with the window closed

![Scheduled Recordings window over the running picture: 16 jobs with start, end, station, programme, status and file (lab copy, invented data)](assets/le-dvbs-viewer-planner.png)

Ctrl+R records the playing channel and Ctrl+Shift+R records the current programme from its guide entry. A recording copies the channel's stream, already descrambled, from the timeshift buffer into a `.ts` file with every audio track, teletext and subtitles, starts at a clean point with a key frame and fresh PAT and PMT, and counts the reception errors and the data missing in it, which are reported when it ends. File names follow a pattern of words in braces such as `{station} {title} {date} {time}`, and scheduled recordings start and end a set number of minutes before and after the programme.

The recording folder can be a local disk or a Windows (SMB) shared folder: Settings > Network disk searches the local network for computers that share folders, lists their shares and mounts the chosen one through the system, which asks for a name and password once and keeps them in the keyring. A folder that is not available is reported as an error and never silently replaced by another one; while it does not answer, the recording waits and the picture is kept in the timeshift buffer until it can be written again. Only the recorder's own thread touches the destination, so a network disk that blocks for minutes never freezes the window.

The Scheduled Recordings window lists every job with station, programme, start, end, state and file, with buttons to schedule the selected station, stop a running recording, remove an entry and open the recordings folder. With one tuner, any station of the transponder being played can be recorded beside it; a scheduled recording on another transponder asks first whether to stop what is running, and quitting, switching or scanning during a recording asks too. Recordings also start when the program is closed: it keeps running with its window hidden, and a systemd user timer set to the next job starts it in time and wakes a suspended computer.

## A programme guide from the satellite

![Program Guide window over the running picture: programmes sorted by start with station, title, details and Record buttons, 2,770 programmes in all (lab copy, invented data)](assets/le-dvbs-viewer-guide.png)

The guide is read from the EIT tables of the tuned transponder, its own services and, where the network broadcasts them, those of other transponders, and cached per channel between runs. The Program Guide window shows the current station, the selected station or every station with guide data, sorted by start and searchable by title, description or station, with the programme details and a Schedule Recording button for the chosen entry. Settings decide how much of the EIT is read (everything, this transponder only, present and following only, or nothing), because some transponders carry the guide of hundreds of stations.

## Teletext and DVB subtitles over the picture

Ctrl+T opens teletext from the channel's own teletext PID, decoded to level 1.5 with the Latin national option sets, Cyrillic, Greek, the supplementary character set and accented letters, mosaics, double size and boxed text. Pages are entered by number, subpages are stepped through, page links are followed, hidden text can be revealed and the page can be laid over the moving picture. Ctrl+U switches DVB bitmap subtitles on and off; they are decoded in the program and drawn above the video at the time the broadcast asks for, in the language chosen in Settings.

## Find and organise channels

![Favorites window over the running picture: stations at the top level and in the folders Sport and Music (lab copy, invented data)](assets/le-dvbs-viewer-favourites.png)

The channel list on the left filters by satellite, favourites, provider and bouquet, by TV, radio or data, and by free-to-air only, with a search field and optional frequency column. Bouquets come from the BAT tables a scan finds, with their names and the operator's channel numbering. Favourites live in folders with names, are added with Ctrl+D and are arranged in their own window. A right click opens recent channels, audio and subtitle tracks, aspect ratio, deinterlacing, channel details (broadcast name, access, satellite, DiSEqC port, frequency, polarisation, symbol rate, system, modulation and stream ID), the transponder analyzer for that channel and a recording schedule.

The Channel List Editor is laid out like DVBViewer's: a tree of satellite, TV, radio and data, category and station on the left, and on the right the reception values (satellite, tuner type, 22 kHz signal), the transponder (frequency, polarity, symbol rate, modulation) and the channel (name, type, category, number, video and audio PIDs with codec and language, teletext PID, other PIDs, encryption) with New, Add and Apply. Stations can be cut and pasted between folders, sorted alphabetically, put into a new category, deleted, cleaned of duplicates, exported to CSV and imported from it. Changes stay in the editor until Save, Reload goes back to the saved list, and a list that changed on disk meanwhile is detected before it is overwritten.

## Scan satellites with switches and motors

![Antenna settings window over the running picture: three satellites with position, DiSEqC input, motor, station count and transponder lists (lab copy, invented data)](assets/le-dvbs-viewer-antenna.png)

Tools > Antenna settings keeps each satellite with its input: no switch, Mini-DiSEqC tone burst A/B for two inputs, DiSEqC 1.0 for four, DiSEqC 1.1 for sixteen, or DiSEqC 1.0 behind 1.1 as a cascade. A dish motor is driven by USALS from the site's longitude and latitude or by a position stored in the motor (DiSEqC 1.2). Transponder lists are downloaded from OpenPLi's `satellites.xml` (renewed daily) or from Tvheadend's scan tables, imported from a KingOfSat INI file or updated for every satellite at once. Satellites can be added, removed with their channel file kept, cleared of their channels, and stations removed earlier can be brought back.

The channel scan lists the transponders of the chosen satellite with frequency, polarisation, symbol rate and standard, scans the selected ones or an extra transponder typed as `12345 H 27500 S2`, and reports each one as locked with services, locked without services, no lock or unsupported, with the count of new stations. It can follow the network's NIT to add transponders missing from the list, keep only free channels and include data services. Stations the user deleted stay deleted after a rescan, and a transponder that locks without delivering a PAT leaves the saved channels as they were.

Tools > Live feeds reads the reports of temporary feeds from Satelliweb, refreshes them every five minutes, filters them to the user's own satellites and free feeds, and scans the transponder of a chosen feed with a double click.

## Look inside the transponder

![Transponder analyzer over the running picture: service information tree with 3,699 entries and a table of 27 PIDs with stream type, packets, data rate, share and service (lab copy, invented data)](assets/le-dvbs-viewer-analyzer.png)

The Transponder analyzer, made after TransEdit's, shows the service information of the transponder being played as a tree while the picture goes on: PAT, CAT, PMT, NIT, SDT, BAT, EIT present/following and schedule for this and other transponders, TDT and TOT, each section and descriptor with its fields by name and value. The tree is built row by row only for the branches that are opened, so a transponder with hundreds of thousands of entries stays responsive, and opened, selected and scrolled rows stay where they are as new sections arrive. A PID table lists every PID with its stream type, packets, missing packets, data rate, share of the transponder and service; a hex view shows the packets of one PID as bytes and characters with their parts on coloured backgrounds; table statistics and faulty sections are listed apart. Selected PIDs can be recorded to a file, and a saved TS file can be opened in the analyzer instead of the tuner.

## Measure the signal like a spectrum analyzer

Tools > Signal analysis has three tabs, modelled on CrazyScan. **Spectrum** sweeps a range of a satellite from a start to an end frequency with a chosen step, using the tuner's own spectrum where the driver offers one and stepping the demodulator where it does not; a blind scan then tunes each carrier it found and identifies its system, symbol rate and stations. Double-clicking a carrier measures it, the mouse wheel zooms, and the spectrum is exported as CSV or PNG. **Measurement** locks a frequency, polarisation, symbol rate and standard, reports how long the lock took, the signal values and what the carrier brings, and chooses a DVB-S2 input stream (ISI) and PLS gold code on tuners with multistream support; it can also measure the playing channel while playback goes on. **Constellation** draws the I/Q points of the tuned carrier on tuners that deliver them, computes MER from the points, keeps or clears them, and streams the carrier at the same time to the network over UDP or TCP and to a file. Playback stops while a sweep or blind scan runs, and the same jobs run from the command line.

## Know the tuner and keep it healthy

Tools > Tuner info lists each tuner with its device, name, delivery systems, symbol-rate range, lock state, strength and quality, and which program uses it, and switches the LNB voltage and 22 kHz tone of an idle tuner off. A small guard process of the program holds a second handle of the tuner, so a killed or crashed program still stops the stream and switches tone and voltage off; without it, the USB tuner driver loses the stop command and the tuner locks but delivers nothing until it is unplugged. Instead of a local tuner, a SAT>IP server on the home network (SatPI or minisatip on a Linux box) can be used like a tuner of the computer, its inputs 1 to 4 taking the place of the DiSEqC ports; RTP and RTCP travel inside the RTSP connection, so no UDP port has to be opened. The program has been tested with a TechniSat SkyStar USB 2 HD CI and a TBS 5590.

## Encrypted channels with your own subscription

Encrypted channels are descrambled in the program with libdvbcsa, using control words from OSCam over its DVBAPI network protocol, with OSCam reading the user's subscription smart card in a card reader. The program sends OSCam the channel's CA PMT, passes it the ECM sections it asks for and applies the control words it returns. Tools > CW statistics shows live what the descrambler does on the playing channel: ECM answers with their last, average, minimum and maximum time, control words received, declined ECMs, gaps without a key and a chart of the last answer times, starting again with every channel.

For feeds the user is entitled to that use BISS, Tools > BISS keys takes a key of 12 or 16 hex digits for a service ID, or for the playing channel in one click, stores it privately and descrambles that service directly, with no ECM. The program only applies keys the user types in; it never computes or guesses one.

## Control the viewer from a phone

![Le DVBS Viewer web interface, Channels tab: the channel list with satellite, frequency and polarisation, encrypted badges, the programme on now and Play, Zap and Watch buttons, plus a panel for the channel playing on the viewer](assets/le-dvbs-viewer-web-channels.png)

An optional web interface, off until it is switched on in Settings > Network, serves the viewer to a browser on the home network. The **Channels** tab lists every station with satellite, frequency, polarisation, an encrypted badge and the programme on now, filtered by satellite, TV or radio and free or encrypted and searchable by channel or programme. **Zap** switches the viewer to a channel, **Watch** opens the live stream in VLC or another player through a playlist, and **Play** plays it in the browser itself: the transport stream is remuxed to fragmented MP4, H.264 video passes through, MPEG-2 and HEVC are re-encoded to H.264 on the graphics card, and the first audio track becomes AAC. A side panel shows the channel playing on the viewer with strength, quality, lock, C/N, level and bit rate.

![Le DVBS Viewer web interface, Guide tab: a timeline of programmes per channel for three hours with a red line at the current time, channel search, satellite, TV and radio, and free or encrypted filters](assets/le-dvbs-viewer-web-guide.png)

The **Guide** tab draws a three-hour timeline of all channels with a line at the current time and steps backwards and forwards, and a programme in it can be scheduled for recording with the viewer's margins. The **Recordings** tab lists the scheduled jobs with their state and removes them. The interface has no password, so the settings say to turn it on only in a trusted network; it accepts requests only for IP addresses, `localhost`, bare host names and `.local` names, which blocks a web page elsewhere from driving the viewer through a browser on the network.

## Settings in one window

The Settings window has pages for General (language, light or dark look or the desktop's, start with the last channel, confirm before quitting, the tuner or SAT>IP server), OSD, Channel list (switch with one click or a double click, frequency column, what the guide opens with), Video & audio (deinterlacing, NVIDIA decoding, preferred audio and subtitle languages, aspect ratio, volume at start, fullscreen timeline), Recording & timeshift (folders, network disk, margins, file name pattern, automatic timeshift), Scanning (follow the NIT, free channels only, data services), Advanced (time a transponder gets to lock, analyzer folder, how much of the EIT to read), Network (web interface and its port), Antenna settings and descrambling. Nothing is stored until Save, every field is checked as it is typed, and Save stays disabled while a field is wrong.

---

Private code: [Le-DVBS-Viewer](https://github.com/logicencoder/Le-DVBS-Viewer)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
