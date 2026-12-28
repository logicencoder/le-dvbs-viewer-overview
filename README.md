# Le DVBS Viewer

![Le DVBS Viewer with a free station from Astra 28.2E: station list, live picture with the infobar, timeshift slider and signal bars](assets/le-dvbs-viewer-live-station.png)

This is one of the projects I wanted to do for a long time. I found nothing like it for Linux, so I made it myself.

Le DVBS Viewer is a desktop program for satellite TV and radio over DVB-S and DVB-S2. On Windows you need several programs for this: a viewer such as DVBViewer or AltDVB, a scanner, a transponder analyzer such as TransEdit and a spectrum tool such as CrazyScan. Here it is all in one window. You can watch and listen live, go back in time, record now or plan it, and read the programme guide, teletext and subtitles. You can edit the channel list and scan for channels, with DiSEqC switches and dish motors too. And when you want to know what is really coming from the dish, there is a transponder analyzer and a signal analysis with spectrum, blind scan and constellation. It drives a USB tuner directly, or a SAT>IP server on the home network. It also has a web interface for any browser and its own Android app, and the app can even help you point the dish. It is built by [Logic Encoder](https://logicencoder.com).

> **About the screenshots:** the main one and the tuner info are from my own Linux receiver computer with a real tuner. The others come from a lab copy with invented stations. The program is fully working and I use it.

## Tech stack

| Layer | Technologies |
|---|---|
| Application | Rust |
| Interface | GTK 4, English and Slovak |
| Playback | GStreamer, NVIDIA NVDEC |
| Tuner access | Linux DVB API, SAT>IP |
| Standards | MPEG-TS, DVB service information, teletext, DVB subtitles, XMLTV, DLNA |
| Conditional access | OSCam, libdvbcsa, BISS |
| Web interface | HTML, JavaScript, MPEG-TS and MP4 |
| Phone app | Android, Kotlin, Jetpack Compose, Media3 ExoPlayer |
| Background recording | systemd |

## TV and radio from a Linux tuner

If you know the satellite viewers from Windows, you will feel at home. There is a menu bar (File, View, Channels, Playback, Recording, Tools, Settings, Help), a toolbar, the channel list with station logos on the left, the picture in the middle with the playback controls under it and an info bar at the bottom.

![Le DVBS Viewer main window: station list with logos, live picture with the infobar, timeshift slider and signal bars (lab copy, invented data)](assets/le-dvbs-viewer-main-picture.png)

Click a channel and it plays. The program tunes again only when the next channel is on another transponder, so between stations of one multiplex it switches without a new lock. When the signal drops, it keeps trying to tune the channel again until you choose something else. And when there is no picture, you do not look at a black window: it tells you why in one plain sentence (no signal on this transponder, encrypted with no key, no data from the tuner).

The video is decoded on an NVIDIA card through NVDEC, or by the processor when you turn that off. For interlaced broadcasts in 1080i and 576i you choose no deinterlacing, automatic, a linear filter with low load or GreedyH, which adapts to motion. Progressive channels are left as they are. The picture keeps the aspect ratio of the broadcast, or you set 16:9, 4:3, a zoom that cuts the edges or a stretch to the window.

When you choose a station on another satellite, the picture tells you what the dish is doing: from where it turns, to where, and when the signal is there.

Audio tracks are named by language and codec, and your preferred language is chosen by itself. Subtitles work the same way. If the sound does not fit the lips, you move it a little earlier or later, and the station remembers it. Dolby can go untouched to a receiver or a TV over HDMI or an optical cable. And if you fall asleep in front of the TV, there is a sleep timer. F12 saves a screenshot, Ctrl+Plus and Ctrl+Minus make the whole window bigger or smaller, and in fullscreen the channel list slides over the picture and the mouse pointer hides when you leave it alone. Every command has a keyboard shortcut, and all of them are listed in Help > Keyboard shortcuts.

![Le DVBS Viewer in full screen with the infobar over the picture (lab copy, invented data)](assets/le-dvbs-viewer-fullscreen.png)

## Signal and stream details on the picture

Press Enter or Ctrl+I and an infobar comes over the picture. It has the number and name of the channel, the current programme with its start, a progress bar and the minutes left, the next programme, the transponder (system, modulation, frequency, polarisation, FEC, symbol rate, satellite), the picture size, the date and the clock.

The signal has its own row: the carrier-to-noise ratio in dB with a quality bar, the input level in dBm with a strength bar, the bit error rate after the inner code and how many packets were lost or damaged since the channel started. Badges mark HD, 16:9, encrypted or free-to-air, AAC, Dolby, teletext and HbbTV. Another row lights the conditional-access systems the channel offers and the one in use, and the transport rate is shown with its maximum.

A second Enter opens the descrambling panel with the system, CAID, provider, ECM PID, the ECM answer time with average, minimum and maximum, and the number of control words received. In Settings > OSD you say how long the infobar stays, if it comes with every change of channel, if it is at the top or at the bottom, how long messages stay and how big it all is.

The info bar under the picture has the same facts all the time, in two rows with a fixed width, so nothing jumps when the numbers change. The first row is the station, now and next, the playback status and the clock. The second is the satellite, frequency, polarisation, system, symbol rate, FEC, service ID and DiSEqC port, picture size and frame rate, transport rate, a lock lamp and the SNR and level bars.

## Radio

![Le DVBS Viewer playing a radio station, with level bars for the sound (lab copy, invented data)](assets/le-dvbs-viewer-radio.png)

A radio station has no video, so it gets a picture of its own: a calm gradient, a drawn antenna, the name of the station, the current programme from the guide and level bars for each audio channel. The bars follow the real sound. Timeshift, recording and the guide work for radio just like for TV.

## Timeshift

![Le DVBS Viewer with timeshift behind the live broadcast (lab copy, invented data)](assets/le-dvbs-viewer-timeshift.png)

Somebody rings at the door, so you pause. Timeshift keeps every packet of the channel you watch, and it can start by itself with every channel. You can go back as far as your disk has space for, and a slow disk does not stop the picture.

The slider under the picture shows where you are, and a click or a drag takes you elsewhere. The arrow keys jump 10 seconds, Ctrl+Arrow 30 seconds, Shift+Arrow one minute, and End goes back to live. File > Save Buffer saves what is in the buffer to a TS file, and File > Open TS file plays a recording or any other transport stream in the same window.

## Recording

![Scheduled Recordings window of Le DVBS Viewer (lab copy, invented data)](assets/le-dvbs-viewer-scheduled-recordings.png)

Ctrl+R records the channel that is playing, Ctrl+Shift+R the current programme by the guide. The recording is a `.ts` file, already descrambled, with every audio track, teletext and subtitles. It starts at a clean point with a key frame and fresh PAT and PMT, and at the end you are told how many reception errors it has and if any data are missing. You decide how the files are named with words in braces, such as `{station} {title} {date} {time}`, and how many minutes before and after the programme a scheduled recording should run.

You can record to a local disk or to a Windows (SMB) shared folder. Settings > Network disk finds the computers in your network that share folders, lists the shares and connects the one you choose. When the folder is not available, you get an error, and the recording is never quietly saved somewhere else. If the network disk stops answering for a while, nothing is lost and the window does not freeze.

A recording does not have to come from the guide. You can set it by time, with a start and an end, once or every week on the days you choose. For a series you give the words of the title, and every new programme with them is recorded. And when you only want to watch something, let the program remind you or switch to it when it starts.

![Record by time in Le DVBS Viewer (lab copy, invented data)](assets/le-dvbs-viewer-record-dialog.png)

The Scheduled Recordings window has all jobs with station, programme, start, end, state and file. Its buttons schedule the selected station, stop a running recording, remove an entry and open the folder. With one tuner you can record any station of the transponder you are watching. When a scheduled recording needs another transponder, the program asks first if it should stop what is running, and it asks also when you quit, switch or scan during a recording.

And you do not have to keep it open. With the window closed the next recording still starts in time, and it wakes a suspended computer for it. The finished recordings can also be played on the televisions at home, which find them among their media sources (DLNA).

## Programme guide

![Program Guide window of Le DVBS Viewer (lab copy, invented data)](assets/le-dvbs-viewer-guide.png)

The guide comes right from the satellite, from the EIT tables of the tuned transponder. It has the programmes of its own stations and, where the network sends them, of other transponders too, and it is kept for the next start. In the Program Guide window you look at the current station, the selected one or all that have a guide, sorted by start, and search by title, description or station. Choose a programme, read the details and press Schedule Recording.

Some transponders carry the guide of hundreds of stations, so you can set how much is read: everything, this transponder only, present and following only, or nothing. And for stations that send no guide of their own, you can add one in the XMLTV format, from a file or from an address.

## Teletext and subtitles

![Teletext page in Le DVBS Viewer (lab copy, invented data)](assets/le-dvbs-viewer-teletext.png)

Yes, teletext too. Ctrl+T opens it from the channel's own teletext PID. It is decoded to level 1.5, with the Latin national sets, Cyrillic, Greek, the supplementary characters and accented letters, mosaics, double size and boxed text. Type the number of a page, step through the subpages, follow the links, show hidden text, or lay the page over the moving picture. Ctrl+U turns DVB subtitles on and off. They are drawn over the video exactly when the broadcast asks for them, in the language you chose in Settings. Subtitles from teletext work too, and for those you also choose the letters, their size, colours and position.

![Subtitles over the picture in Le DVBS Viewer (lab copy, invented data)](assets/le-dvbs-viewer-subtitles.png)

## Channel lists

![Favourites window of Le DVBS Viewer (lab copy, invented data)](assets/le-dvbs-viewer-favourites-editor.png)

With hundreds of channels you need to find the right one. The list on the left can be filtered by satellite, favourites, provider and bouquet, by TV, radio or data, and to free-to-air only, and it has a search field and a frequency column if you want it. Bouquets come from the BAT tables that a scan finds, with their names and the channel numbers of the operator. Ctrl+D adds a channel to favourites, which you sort into folders in their own window.

A right click opens the rest: recent channels, audio and subtitle tracks, aspect ratio, deinterlacing, the details of the channel (broadcast name, access, satellite, DiSEqC port, frequency, polarisation, symbol rate, system, modulation and stream ID), the transponder analyzer for it and a recording.

The logos of the stations are downloaded with one button in Settings, only for the stations you have, or you use your own folder with picons from an Enigma2 receiver.

![Channel List Editor of Le DVBS Viewer (lab copy, invented data)](assets/le-dvbs-viewer-station-list-editor.png)

The Channel List Editor looks like the one in DVBViewer. On the left is a tree of satellite, TV, radio and data, category and station. On the right are the reception values (satellite, tuner type, 22 kHz signal), the transponder (frequency, polarity, symbol rate, modulation) and the channel (name, type, category, number, video and audio PIDs with codec and language, teletext PID, other PIDs, encryption), with New, Add and Apply.

You can cut and paste stations between folders, sort them by the alphabet, put them into a new category, delete them, remove duplicates and export to CSV or import from it. Nothing is changed until you press Save, and Reload takes you back to the saved list. If the list on the disk changed in the meantime, the editor notices before it overwrites it.

## Satellite scan, switches and motors

![Antenna settings of Le DVBS Viewer: satellites, switch inputs and motor (lab copy, invented data)](assets/le-dvbs-viewer-antenna-settings.png)

In Tools > Antenna settings you say what hangs on your cable. Each satellite has its input: no switch, Mini-DiSEqC tone burst A/B for two inputs, DiSEqC 1.0 for four, DiSEqC 1.1 for sixteen, or DiSEqC 1.0 behind 1.1 as a cascade. If your dish has a motor, it is driven by USALS from your longitude and latitude, or by a position stored in the motor (DiSEqC 1.2). If something stands in its way, you say how far to the west and to the east it may turn.

The lists of transponders are downloaded from OpenPLi's `satellites.xml` (renewed daily) or from the scan tables of Tvheadend, or imported from a KingOfSat INI file, and all satellites can be updated at once. You can add a satellite, remove it and keep its channel file, clear its channels, and bring back stations you removed earlier.

![Finished channel scan in Le DVBS Viewer, with a drawing of the dish (lab copy, invented data)](assets/le-dvbs-viewer-scan-finished.png)

The scan shows the transponders of the satellite with frequency, polarisation, symbol rate and standard. You scan the ones you select, and filters by frequency, symbol rate, modulation or the last result help with a long list. Each comes back as locked with services, locked without services, no lock or unsupported, with the number of new stations. It can follow the NIT of the network and add transponders missing from the list, keep only free channels and include data services. What you deleted stays deleted after a new scan, and when a transponder locks but sends no PAT, your saved channels stay as they were. The dish does not turn by itself during a scan, you send it to the satellite with a button when you want to. A drawing of the dish under the sky shows where it points, and while the motor turns it moves too and you see how many degrees are left.

![Manual scan of one transponder in Le DVBS Viewer (lab copy, invented data)](assets/le-dvbs-viewer-scan-manual.png)

A transponder that no list has can be typed by hand: frequency, polarisation, symbol rate, FEC and modulation, and also roll-off, pilot, the stream ID and the PLS code for the less usual ones. You scan it alone or add it to the list.

Search for feeds goes through the band itself and looks for what is on the air right now and is not in your list. What it finds goes to the channel list.

![Live feeds window of Le DVBS Viewer (lab copy, invented data)](assets/le-dvbs-viewer-live-feeds.png)

Tools > Live feeds is for temporary broadcasts. It reads the reports from Satelliweb, again every five minutes, shows the ones on your own satellites that are free, and a double click scans the transponder of the feed.

## Dish setup

![Dish setup in Le DVBS Viewer: motor steps and the signal graph (lab copy, invented data)](assets/le-dvbs-viewer-dish-step-graph.png)

If you have ever turned a dish by hand, you know how it goes: a bit to the left, look at the signal, a bit back. Dish setup is made for this. The finder shows the signal in large numbers you can read from a distance, and a tone gets higher as the signal gets better, so you do not have to look at all. It also tells you which satellite you are really receiving.

With a motor you move the dish in small steps, or let it search to the east or to the west until it finds something. Every place you tried stays in the graph with its signal, so you see where it was the best. One button turns the dish back there and another one saves the place for the satellite. Fine-tune finds the best place by itself.

![Position of the dish in Le DVBS Viewer (lab copy, invented data)](assets/le-dvbs-viewer-dish-position.png)

And if you do not remember which cable goes where, the check of the inputs tries every input of the switch and tells you which satellite is on it. It can also find out what switch is on a cable you know nothing about.

## Transponder details

![Transponder analyzer of Le DVBS Viewer (lab copy, invented data)](assets/le-dvbs-viewer-analyzer-open.png)

What is really in the stream? The Transponder analyzer, made after the one in TransEdit, shows it as a tree while the picture goes on: PAT, CAT, PMT, NIT, SDT, BAT, EIT present/following and schedule for this and other transponders, TDT and TOT, every section and descriptor with its fields by name and value. A transponder can have hundreds of thousands of entries, and it still opens quickly. New sections keep coming, but the rows you opened and selected stay where they are.

The table of PIDs has for each one the stream type, packets, missing packets, data rate, share of the transponder and service. The hex view shows the packets of one PID as bytes and characters, with their parts on coloured backgrounds. Table statistics and faulty sections have their own lists. You can record selected PIDs to a file, and open a saved TS file in the analyzer instead of the tuner.

## Signal and spectrum

![Spectrum with identified carriers in Le DVBS Viewer (lab copy, invented data)](assets/le-dvbs-viewer-signal-blind-scan.png)

Tools > Signal analysis has three tabs, made after CrazyScan.

**Spectrum** goes through a part of the satellite, from a start to an end frequency with the step you choose. It uses the tuner's own spectrum where the driver has one, and steps the demodulator where it does not. A blind scan then tunes every carrier it found and tells you its system, symbol rate and stations. Double-click a carrier to measure it, zoom with the wheel, and export the spectrum as CSV or PNG.

**Measurement** locks one frequency, polarisation, symbol rate and standard and says how long the lock took, how good the signal is and what is on the carrier. On tuners with multistream support you also choose a DVB-S2 input stream (ISI) and PLS gold code. The channel you are watching can be measured too, without stopping it.

**Constellation** draws the I/Q points of the carrier on tuners that deliver them and computes MER from them. You can keep the points or clear them, and at the same time send the carrier to the network over UDP or TCP and to a file. During a sweep or a blind scan playback stops, and all of this can be run from the command line as well.

## Tuner

Tools > Tuner info lists your tuners: device, name, delivery systems, range of symbol rates, lock, strength and quality, and which program uses each. For an idle tuner it can turn the LNB voltage and the 22 kHz tone off.

![Tuner info in Le DVBS Viewer with the parts of a TBS 5590](assets/le-dvbs-viewer-tuner-info.png)

The USB tuner driver has one bad habit. When a program crashes, the tuner then locks but gives nothing until you unplug it. Here it works again right away after a crash. Only when the tuner itself stops responding do you have to unplug it for a few minutes.

You do not need a tuner in this computer at all. A SAT>IP server on the home network (SatPI or minisatip on a Linux box) works like a local one, and its inputs 1 to 4 take the place of the DiSEqC ports. The program has been tested with a TechniSat SkyStar USB 2 HD CI and a TBS 5590.

## Encrypted channels

If you have a subscription card, you can use it here in a card reader. OSCam reads the card, and the program descrambles the channel. Tools > CW statistics shows how it goes on the channel you watch: ECM answers with their last, average, minimum and maximum time, control words received, declined ECMs, gaps without a key and a chart of the last answer times. With every channel it starts again.

Some feeds use BISS. For those you are entitled to, Tools > BISS keys takes a key of 12 or 16 hex digits for a service ID, or for the playing channel in one click. The program only uses keys you type in.

## Web interface

![Web interface of Le DVBS Viewer, Channels tab (lab copy, invented data)](assets/le-dvbs-viewer-web-channels.png)

You can also open the viewer in a browser on your home network. You turn it on in Settings > Network. The **Channels** tab has every station with satellite, frequency, polarisation, an encrypted badge and what is on now. You filter it by satellite, TV or radio and free or encrypted, and search by channel or programme.

**Zap** switches the viewer to the channel, so the phone is your remote control. **Watch** opens the live stream in VLC or another player through a playlist. **Play** plays it right in the browser, whatever format the station sends, and you choose the quality of the picture when the Wi-Fi is weak. A panel at the side shows what the viewer is playing, with strength, quality, lock, C/N, level and bit rate.

![Web interface of Le DVBS Viewer, Guide tab (lab copy, invented data)](assets/le-dvbs-viewer-web-guide.png)

The **Guide** tab draws three hours of all channels with a line at the current time. You step back and forward, and schedule a programme for recording with the same margins as in the viewer.

![Web interface of Le DVBS Viewer, Recordings tab (lab copy, invented data)](assets/le-dvbs-viewer-web-recordings.png)

The **Recordings** tab has the scheduled jobs with their state and the finished files. You add a new recording, change or remove one, and it tells you when two of them overlap. The files you can play, download, rename or delete.

![Web interface of Le DVBS Viewer, Remote tab (lab copy, invented data)](assets/le-dvbs-viewer-web-remote.png)

The **Remote** tab has the buttons for the program on the big screen: channels, volume, timeshift, audio tracks, subtitles, teletext and the sleep timer. You can also send a message to the screen, for example that dinner is ready. **Favourites** puts your stations in order and into folders, **Signal** shows the signal in large numbers with a tone for work at the dish, and **Info** has the details of what is playing.

## Phone app

![Le DVBS Viewer app on an Android phone: station, guide, recordings and remote control (lab copy, invented data)](assets/le-dvbs-viewer-phone.png)

For Android there is an app of its own, in English and Slovak, light or dark. You watch the stations right on the phone, or let the big screen play them. It has the guide for the coming days with search, favourites, the recordings and a remote control. You can record a programme, record by time or every week, set a reminder, and choose the sound track, the subtitles and the delay of the sound.

![Le DVBS Viewer app on an Android phone: aligning the antenna, antenna settings, channel scan and record by time (lab copy, invented data)](assets/le-dvbs-viewer-phone-antenna.png)

The antenna has its own page. You stand at the dish with the phone and see the signal live, with the tone. You turn the motor in steps from a tenth of a degree to one degree, go back to the best place and save it. The channel scan and the settings of the antenna are there too, so you do not run between the dish and the computer.

![Le DVBS Viewer app on an Android phone: the dish turning, choice of transponders, manual scan and a finished scan (lab copy, invented data)](assets/le-dvbs-viewer-phone-scan.png)

The scan on the phone has the same filters and the manual scan as the one on the computer. The strip above the tabs keeps showing the signal, whatever page you are on.

## Settings

![Le DVBS Viewer in the light look (lab copy, invented data)](assets/le-dvbs-viewer-light-main.png)

Everything is set in one window:

- General: language, light or dark look or the one of the desktop, start with the last channel, confirm before quitting, the tuner or SAT>IP server
- OSD
- Channel list: switch with one click or a double click, frequency column, station logos, what the guide opens with
- Video & audio: deinterlacing, NVIDIA decoding, preferred audio language, Dolby to a receiver, aspect ratio, volume at start, fullscreen timeline
- Subtitles: language, letters, size, colours and position
- Recording & timeshift: folders, network disk, margins, file name pattern, automatic timeshift
- Scanning: follow the NIT, free channels only, data services
- Advanced: time a transponder gets to lock
- Network: web interface, recordings on televisions
- Analyzer: folder, how much of the EIT to read
- Antenna settings and descrambling

Nothing is stored until you press Save. Every field is checked as you type, and while one is wrong, Save stays disabled.

---

Private code: [Le-DVBS-Viewer](https://github.com/logicencoder/Le-DVBS-Viewer)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
