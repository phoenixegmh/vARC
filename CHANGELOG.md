# Changelog

All notable changes to the vARC client. Server changes that affect users are noted too.

## [1.1.0.40] — 2026-12

### BACN relay
- **New E-11A BACN and EQ-4B BACN profiles** that can relay between their radios. Click **RELAY** on the AIRCRAFT bar to set up to three bridges (server 1.34):
  - **TWO-WAY** joins two or more nets, in both directions.
  - **ONE-WAY** sends one source radio out on the others.
  - **EXTEND** passes a frequency on to stations that are too far away or behind terrain to hear the talker, but can hear the relay.
- Any band can be bridged to any other (UHF, FM, HF, SATCOM). The relay has to hear the talker and listeners have to hear the relay. Relayed audio arrives about 0.1 s late, with the static of both paths. Cipher passes through, so only key holders hear it clearly. Guard is never relayed.
- An **RLY** lamp on each radio (main window, mini window and in-game panels) lights while the relay is retransmitting on it. The user list shows the relay as **RLY**.
- The live map marks relays **RLY**, and its **relay coverage** box shows their line-of-sight area. The bridged frequencies aren't shown.

### Stream Deck
- **vARC keys for the Elgato Stream Deck** (Stream Deck app 6.5 or later):
  - **PTT** per radio (hold), lit for TX / RX / RLY
  - **Radio status** (band, frequency or channel; a press switches ON/OFF, MAN/CH mode, band, guard or P/C: your choice per key)
  - **Channel / frequency step** (channel, coarse MHz or fine kHz)
  - **Volume step**
  - **Go to channel / frequency** (a page of these works like a channel grid)
  - **Guard**, **Plain / Cipher**, **MAN / CH mode**, **Band** and **Crypto fill** (F1–F6) keys per radio
  - **Relay** (BACN: all bridges off / back on)
  - **BACN keys**: per bridge on/off, bridge mode, one-way direction, bridge presets, relay activity (who's being relayed, on which frequencies) and relay setup
  - **Intercom PTT**
  - **Ready-made vARC profile** for Stream Deck Mobile (15 keys): a home page with PTT and volume for radios 1–4 and relay, a page per radio and a BACN page. Stream Deck offers it the first time the plugin starts.
- The installer offers to add them at the end, or double-click `StreamDeck\vARC.streamDeckPlugin` in the vARC folder. vARC talks to them over a local-only link on this PC.

## [1.1.0.39] — 2026-12

### Window
- **The bottom bar is always visible.** The position bar, update banner and status bar (update status, settings) no longer disappear off the bottom with three or more radios. The radio stack scrolls instead, and the users list keeps a few lines.

## [1.1.0.36] — 2026-12

### Connecting
- **No more server password.** The SERVER PW box is gone: enter your callsign and connect.
- **Admins are set by the server operator** on the admin dashboard and are tied to your PC (hardware ID), not a password. Admin rights apply straight away, without reconnecting (server 1.32).

## [1.1.0.35] — 2026-12

### UHF SATCOM
- **Real satellite orbits.** UHF SATCOM coverage now comes from the actual UFO, FLTSATCOM and MUOS satellites (orbits from CelesTrak, refreshed twice a day), not a fixed ±70° latitude limit. You have SATCOM whenever a satellite is at least 5° above your horizon. Some older satellites drift in inclined orbits, so polar regions, Antarctica included, get coverage windows during the day.
- **NO SAT shows the next window**, e.g. "NO SAT - next 14:20Z (2h10)". Older servers still use the ±70° rule.
- **Live map coverage layer.** The live map shows each satellite's footprint and 24-hour ground track. With **click map for passes** ticked, click anywhere to see whether it is covered now and the pass times for the next 24 hours. All SATCOM layers start off; tick them in the UHF SATCOM box, which also has a **satellite positions** toggle (server 1.31).

## [1.1.0.34] — 2026-12

### Install
- **The installer finds .NET more reliably.** It now also looks in the .NET install folder, because some ways of installing .NET don't write the registry entry the installer checked. The message also explains exactly which .NET download is needed.
- **vARC runs on .NET 9 or 10** if .NET 8 isn't installed.

## [1.1.0.33] — 2026-12

### In-game panel
- **The toolbar panel now scales with your screen**, so it's no longer tiny on 4K. It's twice the size at 4K and 1.33× at 1440p, and unchanged at 1080p. New **A- / A+** buttons in the panel header fine-tune the size, which is remembered (panels 1.7.2).
## [1.1.0.32] — 2026-12

### Aircraft
- **Shadow R1 (RAF)** and **MC-12W Liberty (USAF)** profiles. Both are King Air 350-based ISR aircraft, and crew stations get the Mission console.

## [1.1.0.31] — 2026-12

### Fixes
- **Auto-reconnect now works when the server drops without warning.** For example, when the server is restarted from the console rather than with the admin RESTART. vARC retries every 10 seconds for up to 3 minutes. Before, it showed "reconnecting (1/3)" but never retried.

## [1.1.0.30] — 2026-11

### Aircraft
- **Voyager** has its own profile (same radios as the A330 MRTT). It has no boom, so no boom interphone.

### Server v1.28
- **Boom interphone on boom tankers.** The A330 MRTT (KC-30, Phénix), KC-135R/T and KC-46 connect with any receiver in the contact position, with no codes needed.

## [1.1.0.29] — 2026-11

### Aircraft
- **46 new aircraft profiles** covering NATO types in current service, from fighters to helicopters. Each one has its own radio fit (UHF, VHF FM, HF, SATCOM), and AUTO picks it from the sim's aircraft title.
- **KC-135R:** COMM2 is now an ARC-210 (UHF + FM). **E-3 / E-7:** UHF 1 adds VHF FM.
- **Searchable aircraft picker.** Click AIRCRAFT and type a name, sim title, ICAO code or radio model, then press Enter to select. Each aircraft's radio fit shows under its name.

## [1.1.0.27] — 2026-11

### Updates
- **vARC now updates from [varcradio.app](https://varcradio.app).** CHECK UPDATES reads the website first, with GitHub as a fallback.
- **MSFS 2024 in-game panels are in the installer and the zip.** The installer finds your Community folder and copies them in. vARC keeps them up to date after each update.
- **EFB app:** no longer sits under the EFB's status bar (panels 1.7.1).

## [1.1.0.24] — 2026-11

A major update: everything since 1.0.0.16. **The server now requires 1.1.0.24**, so older versions are asked to update.

### Aircraft and radios
- **Aircraft profiles.** vARC detects your aircraft in MSFS / P3D and gives you its radio fit (1–6 radios). There's a picker to choose by hand. Profiles so far: KC-135Q, KC-135R, SR-71, RQ-4, U-2S, Typhoon, A400M, A330 MRTT, F-35, E-3, E-7, two ground stations, and Generic. Each aircraft keeps its own settings.
- **New bands:** HF (skip zone and long range), SATCOM (70°S–70°N, satellite delay) and VHF-FM (30–88 MHz, capture effect), alongside UHF.
- **Terrain masking.** Hills and mountains block or degrade line of sight (Copernicus GLO-90 data).
- **Simplex by area.** A busy frequency only blocks stations that could hear it. Optionally a server can let transmissions "step on" each other, with a heterodyne squeal.

### Radio features
- **Channel sets.** Load a named channel plan from a file or a subscription URL; switch between MAN and CH.
- **Guard (243.000).** Optional guard receiver (G) on UHF radios.
- **Secure voice.** P/C and a six-position fill, KY-58 style. Wrong or missing keys hear garbled noise.
- **Q-link (KC-135Q / SR-71).** EXT mode with mission code and address, A/A range, and a boom interphone while in contact.
- **Crew stations.** Any aircraft can host crew: AWACS mission consoles, boom operator, RSO. Crew stations need no sim, and the whole crew shares an intercom.
- **Ground stations / JTAC.** Manpack and vehicle profiles, typed LAT/LON or MGRS position, placed on the terrain with realistic short range.

### Interface
- **Mini window** (always on top) and **MSFS 2024 in-game panels** (EFB app and toolbar panel), with radio and intercom controls.
- **PTT per radio slot**, plus an intercom PTT.
- **Settings saved between sessions**, including every radio's state.
- **Position required to transmit.**
- **Server restarts are announced** and vARC reconnects automatically.

## [1.0.0.16] — 2026-11

Includes all changes from the unreleased builds 1.0.0.14 and 1.0.0.15.

> **Updating from 1.0.0.13 or earlier:** download this version by hand once. Earlier versions can't update themselves. Updates are automatic from this version on.

### Audio
- **Louder, more consistent audio.** Each speaker's level is evened out automatically, so quiet microphones are no longer quiet for everyone.
- **New volume steps.** Volume steps are now 3 dB each. Step 6 is normal and step 11 is +15 dB, and high steps get louder without distorting.
- **Default volume fixed.** New and existing users now start at step 6; previously they started at the much quieter step 2. Mute (step 0) is now remembered.
- **Effects follow volume.** Squelch, static and the busy tone now follow the radio's volume.
- **Squelch tail fixed.** The squelch tail now plays at the end of each transmission.
- **Background hiss fixed.** Hiss no longer builds up after reconnecting.

### Connection
- **Radio no longer "goes to sleep".** Previously, after a few idle minutes you stopped hearing others until you transmitted yourself. vARC now keeps the connection open.
- **Simplex enforced by the server.** If someone is already transmitting on a frequency, your audio isn't sent and you hear the busy tone.
- **Same-PC reconnects.** Reconnecting from the same PC after a dropout replaces your old connection instead of being refused.

### Push-to-talk and microphone
- **First word no longer clipped.** The microphone stays open while connected, so the start of a transmission isn't cut off.
- **More reliable PTT.** Keyboard PTT no longer stops working after heavy system load.

### Settings
- **Devices remembered by name.** Audio devices are saved by name, so plugging in or removing a USB headset no longer switches devices.
- **"Windows default" option** for microphone and speaker.

### Updates
- **Auto-update fixed.** Auto-update now works, using public GitHub releases.
- **Downloads verified.** Updates are checked for corruption before installing.
- **Automatic rollback.** If an update fails, the previous version is restored automatically.
- **Updater updates itself.** The updater can now update itself.

### Other
- Sends one position update per simulator tick instead of four.
- The client reports its real version to the server.

## [1.0.0.13] and earlier

Initial early-access releases: dual UHF radios, line-of-sight propagation, audio effects, keyboard and joystick PTT, SimConnect and X-Plane position, server admin controls.
