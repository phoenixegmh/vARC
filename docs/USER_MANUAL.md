# vARC User Manual

**virtual Airborne Radio Communications** · Client v1.1.0.27

> FOR SIMULATION USE ONLY. vARC does not interface with real-world radio systems.

---

## Contents

1. [What vARC does](#1-what-varc-does)
2. [Requirements](#2-requirements)
3. [Installing and updating](#3-installing-and-updating)
4. [First-time setup](#4-first-time-setup)
5. [Connecting](#5-connecting)
6. [Your aircraft and its radios](#6-your-aircraft-and-its-radios)
7. [Using a radio](#7-using-a-radio)
8. [Bands and propagation](#8-bands-and-propagation)
9. [Channel sets](#9-channel-sets)
10. [Guard (243.000)](#10-guard-243000)
11. [Secure voice (encryption)](#11-secure-voice-encryption)
12. [Transmitting (PTT)](#12-transmitting-ptt)
13. [Q-link, boom interphone and A/A range](#13-q-link-boom-interphone-and-aa-range)
14. [Crew stations (AWACS, boom operator, RSO)](#14-crew-stations-awacs-boom-operator-rso)
15. [Ground stations and JTAC](#15-ground-stations-and-jtac)
16. [BACN relay (E-11A and EQ-4B)](#16-bacn-relay-e-11a-and-eq-4b)
17. [Mini window, in-game panels and Stream Deck](#17-mini-window-in-game-panels-and-stream-deck)
18. [Volume and audio](#18-volume-and-audio)
19. [Position and simulators](#19-position-and-simulators)
20. [The user list](#20-the-user-list)
21. [Settings reference](#21-settings-reference)
22. [Admin controls](#22-admin-controls)
23. [Troubleshooting](#23-troubleshooting)

---

## 1. What vARC does

vARC simulates military aircraft and ground radios between people connected to a vARC server. What you hear depends on simulated radio conditions:

- **Your aircraft's radios.** vARC recognises the aircraft loaded in the sim and gives you its radio fit, from 1 to 6 radios.
- **Bands.**
  - UHF (225.000–399.975 MHz)
  - HF (2.000–29.999 MHz)
  - SATCOM (240.000–269.975 MHz)
  - VHF-FM (30.000–87.975 MHz)

  Each band has its own range and sound.
- **Line of sight and terrain.** UHF and FM need line of sight, which depends on both stations' heights. Hills and mountains block or degrade the signal.
- **Simplex.** Only one station can transmit on a frequency at a time. If someone in earshot is already transmitting, you hear a busy tone. Stations far apart on the same frequency don't block each other.
- **Guard, secure voice, channel sets, crew stations, intercom**, and the KC-135Q / SR-71 Q-link: see the sections below.

## 2. Requirements

- Windows 10 or 11, 64-bit
- [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0) (x64)
- A microphone and headset or speakers
- For automatic position and aircraft detection (optional):
  - Microsoft Flight Simulator 2020 or 2024, or Prepar3D
  - X-Plane 11 or 12 with the XPUIPC plugin (position only; pick your aircraft by hand)

## 3. Installing and updating

### Install (choose one)
- **Installer:** download `vARC-Setup-1.1.0.24.exe` from [varcradio.app/download](https://varcradio.app/download) and run it. It installs for your Windows user only (no admin prompt) into `%LOCALAPPDATA%\Programs\vARC`, and checks that .NET 8 is installed.
- **ZIP:** download the `.zip` from [varcradio.app/download](https://varcradio.app/download) and extract it to a folder **you can write to**, for example `C:\vARC\`. Don't use `C:\Program Files`: the auto-updater needs to replace files there. Then run `vARC.Client.exe`.

### MSFS 2024 in-game panels (optional)
If the release includes the `varc-ingame-panels` folder, copy it into your MSFS 2024 **Community** folder:
- **Microsoft Store:** `%LOCALAPPDATA%\Packages\Microsoft.Limitless_8wekyb3d8bbwe\LocalCache\Packages\Community`
- **Steam:** `%APPDATA%\Microsoft Flight Simulator 2024\Packages\Community`

Restart MSFS. See [section 17](#17-mini-window-in-game-panels-and-stream-deck).

### Updating
- Click **CHECK UPDATES** at the bottom of the window. vARC checks [varcradio.app](https://varcradio.app) (1.1.0.27 and later). If there's a newer version, click **DOWNLOAD AND UPDATE**. vARC downloads it, checks it isn't corrupted, installs it and restarts. If anything goes wrong, the previous version is restored.
- **UPDATE LOG** opens the log of the last update check.
- The server tells you if your version is too old to connect: *Please update to v1.1.0.24 or later*.
- **Your settings carry over.** On first start, 1.1 moves your two radios (frequencies, keys, PTT) into the **Generic** aircraft.

## 4. First-time setup

Open **SETTINGS** before your first connection:

1. **Audio devices.** Choose your microphone and speaker/headset. *Windows default* follows your Windows Sound settings.
2. **PTT bindings.**
   - There's one row per radio slot (RADIO 1–6), plus **BOOM INTERPHONE**, which is the intercom PTT.
   - The rows are named after your current aircraft's radios. Slot 1 is the top radio of whichever aircraft you fly.
   - Click **REBIND** and press the key or joystick button you want. **CLEAR** removes a binding.
3. **Simulator.** Select your simulator, or *None* to enter your position by hand.
4. Click **SAVE**.

## 5. Connecting

1. Enter your **CALLSIGN** (1–10 letters and numbers).
2. Click **CONNECT**. There's no server password. The status shows **CONNECTED** once you're in.

You need a position to transmit: either from the sim, or typed in (section 19). Without one, vARC says *No position* and won't transmit.

If the connection drops, vARC reconnects by itself. If the server is being restarted, you'll see *Server restarting in 60 s*, and vARC reconnects once it's back.

## 6. Your aircraft and its radios

The **AIRCRAFT** bar above the radios shows which radio fit you have.

- **AUTO** (default) follows the aircraft loaded in MSFS / P3D. Hover over the name to see what the sim reported and which profile was picked. If the aircraft isn't recognised, you get **Generic**: two radios, Radio 1 UHF and Radio 2 UHF/HF/SAT/FM.
- **The picker** lets you choose a profile by hand. Your choice is kept until you pick AUTO again.
- **Each aircraft keeps its own settings:** frequencies, volume, keys, channels, Q-link code. Switching aircraft and back restores them.

**Current profiles:**

| Profile | Radios |
|---|---|
| Generic | RADIO 1 (UHF); RADIO 2 (UHF / HF / SAT / FM) |
| KC-135Q | UHF 1 (with Q-link); UHF 2; HF |
| KC-135R | UHF 1 (UHF / SAT / FM); UHF 2; HF |
| SR-71 | UHF (with Q-link); HF |
| RQ-4 Global Hawk | V/UHF 1; V/UHF 2; SATCOM |
| U-2S | V/UHF 1 (UHF / SAT / FM); UHF 2; HF |
| Eurofighter Typhoon | RAD 1, RAD 2 (UHF / FM) |
| A400M Atlas | V/UHF 1–4 (UHF / FM); HF; SATCOM |
| A330 MRTT | V/UHF 1–2; HF 1–2; SATCOM |
| F-35 Lightning II | COMM 1 (UHF / FM); COMM 2 (UHF / SAT / FM) |
| E-3 Sentry, E-7 Wedgetail | Flight-deck UHF ×2 and HF; crew stations get the Mission console (section 14) |
| E-11A BACN, EQ-4B BACN | V/UHF ×4 (UHF / FM), SATCOM, and HF on the E-11A. Can relay between radios (section 16) |
| Ground: manpack (JTAC), Ground: vehicle | See section 15 |

Radio fits are being refined and more aircraft will be added. VHF-AM (civil ATC) isn't simulated: use VATSIM for ATC.

## 7. Using a radio

Each radio panel has these controls (some appear only if the radio has the feature):

| Control | What it does |
|---|---|
| **ON / OFF** | An OFF radio doesn't receive or transmit. The first radio starts ON. |
| **▼▼ / ▲▲** | Frequency down / up 1 MHz |
| **▼ / ▲** | Frequency down / up one step: 25 kHz, or 1 kHz on HF. In CH mode: previous / next channel |
| **ENT** | Type a frequency (or a channel number in CH mode). **✓** sets it, **✕** cancels |
| **Band button** (UHF / HF / SAT / FM) | Changes band, on radios with more than one. Each band remembers its last frequency |
| **MAN / CH** | Manual frequency, or channel mode (section 9) |
| **LOAD** | Load a channel set (section 9) |
| **G** | Guard receiver on/off (section 10) |
| **P / C** | Plain or cipher (section 11) |
| **F1–F6** | Crypto fill position; click to open the fill (section 11) |
| **EXT** | Q-link External mode (KC-135Q / SR-71 only; section 13) |
| **PTT ▶** | On-screen push-to-talk |
| **TX / RX** | Lights while transmitting / receiving |
| **VOL ▼ ▲** | Volume 0–11 (section 18) |

**Typing frequencies:**

| Band | Examples | Range and steps |
|---|---|---|
| UHF | `243` → 243.000, `2431` → 243.100 | 225.000–399.975 MHz, 25 kHz |
| HF | `11.175` or `11175` → 11.175 | 2.000–29.999 MHz, 1 kHz |
| SAT | `255` → 255.000 | 240.000–269.975 MHz, 25 kHz |
| FM | `41` → 41.000, `415` → 41.500 | 30.000–87.975 MHz, 25 kHz |

All your radios can be on at once. Audio from all of them is mixed into your headset.

## 8. Bands and propagation

| Band | Range | Sound |
|---|---|---|
| **UHF** | Line of sight from both stations' heights: about 250 nm between two aircraft at FL350, at least 20 nm near the ground. Terrain blocks or degrades it. Static rises towards the edge of range | AM radio: band-limited, squelch break and tail |
| **HF** | Groundwave to about 120 nm. A **skip zone** from about 150–300 nm with frequent dropouts. Good sky-wave out to about 2500 nm, poorer beyond. No terrain effect | Narrower, with more noise |
| **SATCOM** | Anywhere both stations can see a UHF SATCOM satellite (at least 5° above the horizon), using the real satellite orbits. Mid-latitudes are always covered; polar regions get windows during the day. Without a satellite the radio shows **NO SAT** with the next window, and won't transmit | About 0.25 s delay and a digital sound |
| **VHF-FM** | Line of sight and terrain, as UHF. Manpack to manpack is about 3.5 nm on the ground | Clean until near the edge, then it breaks up |

Terrain uses real elevation data (Copernicus GLO-90), including buildings and trees.

## 9. Channel sets

A channel set is a list of named, numbered channels that your organisation publishes. It can also carry crypto keys and a Q-link code.

- **LOAD** opens a channel set from a file (`.varc-channels`) or a subscription URL. A URL is fetched again each time vARC starts, so you always have the latest plan.
- **MAN / CH** switches the radio between a typed frequency (MAN) and the channel list (CH).
- In CH mode the display shows the channel number and name. **ENC** marks an encrypted channel. ▼ / ▲ step through the channels, and **ENT** takes a channel number.
- A radio only offers the channels in its own bands. An HF channel isn't offered on a UHF-only radio.
- **Making a set:** your organisation uses the vARC channel maker on the server's website (`/channels/maker`). Ask whoever runs your organisation's radio plan for the URL.

## 10. Guard (243.000)

Radios with a guard receiver have a **G** button: T/R (off) or T/R+G (on). It's off by default.

With G on, the radio also hears **243.000 MHz** while it's tuned to another frequency. **G** lights red while you're hearing guard traffic. To *transmit* on guard, tune the radio to 243.000.

Guard is UHF only, so G is greyed out on other bands.

## 11. Secure voice (encryption)

Radios with crypto (KY-58 style) have **P / C** and a fill position **F1–F6**.

- **P** (plain) is normal transmission. **C** (cipher) encrypts your transmissions with the key in the selected fill position.
- **The fill.** Click **F1–F6** to open the fill dialog. It has six key positions, the selected position, and **ZEROIZE**, which clears every key. Keys can also come from a channel set; an encrypted channel selects its own fill position.
- **Who hears what:**
  - Stations in C with the **same key text** hear you clearly.
  - Anyone else, including plain radios and stations with a different key, hears **garbled noise**.
  - A radio in C still hears plain transmissions.
- Selecting C with an empty key position gives an error and doesn't transmit.
- **Sharing keys:** only the exact key text matters. Two organisations using the same text hear each other. The channel maker's **GENERATE** makes random keys, so accidental matches are practically impossible.

## 12. Transmitting (PTT)

- Hold your PTT for the radio you want, speak, and release. You can only transmit on a radio that is **ON**.
- **Busy tone.** If someone you could hear is already transmitting on that frequency, you hear a busy tone and your audio isn't sent. Keep holding PTT: you go out as soon as they stop.
- **"Stepped on" servers.** Some servers let both transmissions out. Listeners in range of both hear them mixed under a heterodyne squeal. On FM, the stronger station wins (capture effect).
- The microphone stays open while you're connected so your first word isn't clipped. Nothing is sent unless you hold PTT.

## 13. Q-link, boom interphone and A/A range

These model the KC-135Q ↔ SR-71 radio-silent rendezvous.

- **EXT (Q-link)** is on the KC-135Q's UHF 1 and the SR-71's UHF.
  - Click **EXT** to switch the radio to External mode. The first time, it asks for the 5-digit **mission code** and the **address** (00–99). Right-click **EXT** to change them. The code can also come from a channel set.
  - Only radios in EXT with the **same code and address** hear each other. Normal UHF radios hear nothing, and you hear nothing from normal UHF.
  - Range and terrain are as for UHF. The display shows `Q-12345`.
- **A/A range.** Aircraft sharing a Q-link code see each other's distance in a purple strip above the user list, e.g. `A/A  CALLSIGN  12.4 NM`.
- **Boom interphone.** It connects when two aircraft are in contact: within about 80 m, with the receiver 5–100 ft below. On the **A330 MRTT (KC-30, Phénix), KC-135R/T and KC-46** it works with any receiver, and needs no codes. On the KC-135Q and SR-71, both aircraft need the same Q-link code. The RAF Voyager has no boom, so it has no boom interphone. When connected, the strip changes to **BOOM I/C - CALLSIGN**. Talk with the **BOOM INTERPHONE** PTT or by holding the **I/C** button. It's a wired intercom: nobody else hears it, so radio silence is kept. It drops when you disconnect from the boom.

## 14. Crew stations (AWACS, boom operator, RSO)

Several people can crew one aircraft. Crew stations need **no sim**: they sit on the host aircraft, so their radios have its range and terrain.

**Hosting** (the pilot):
1. Click **CREW** on the AIRCRAFT bar.
2. Optionally enter a password, then click **HOST CREW**.
3. Give your crew the 6-character **code** (and the password). The crew line shows how many stations are aboard. **CLOSE CREW** ends it.

**Joining:**
1. Connect.
2. Click **CREW**, enter the code (and password), and click **JOIN**.
3. Your radios become the aircraft's crew fit and the AIRCRAFT picker is locked:
   - On an **E-3 or E-7** you get the **Mission console**: UHF 1–4 (UHF / SAT) and HF 1–2.
   - On any other aircraft (KC-135 boom operator, SR-71 RSO) you get that aircraft's own radios.

**Crew intercom.** Everyone aboard can talk on the intercom with the BOOM INTERPHONE PTT or **I/C**. The strip shows **CREW I/C**. In boom contact, both aircraft's crews are on the same intercom.

**If the host disconnects**, crew stations show **OFF AIR** and can't transmit or be heard. When the host reconnects from the same PC within 10 minutes, the crew comes back automatically. A server restart ends all crews; join again with the new code.

## 15. Ground stations and JTAC

Pick **Ground: manpack (JTAC)** or **Ground: vehicle** in the AIRCRAFT picker:

| Profile | Radios | Antenna |
|---|---|---|
| Ground: manpack (JTAC) | PRC-152 (FM / UHF), PRC-117G (FM / UHF / SAT) | 2 m |
| Ground: vehicle | SINC 1, SINC 2 (SINCGARS, FM), PRC-117G | 3.5 m |

- **No sim needed.** The position bar shows **GROUND**, and you type your position even if a sim is running.
- **Position:** enter **LAT / LON**, or an **MGRS** grid in the box below them, e.g. `30U WB 83839 72750`, then press Enter or **SET**.
  - 2–10 digits are accepted; a shorter grid means the centre of its square.
  - The box always shows your current grid.
- The server puts you **on the ground** at that point, plus the antenna height. Ground-to-ground range is short: about 3.5 nm manpack to manpack and 4.5 nm vehicle to vehicle. Aircraft hear you much further away.
- **FM** (30–87.975 MHz) is the SINCGARS single-channel band. It's also on the aircraft radios that cover it (see the table in section 6).

## 16. BACN relay (E-11A and EQ-4B)

The **E-11A BACN** and **EQ-4B BACN** profiles can relay: they take what they hear on one radio and send it out on others. Pick them in the AIRCRAFT picker (there's no MSFS model). Crew stations aboard get the same radios and can run the relay too.

1. Tune the radios you want to use.
2. Click **RELAY** on the AIRCRAFT bar.
3. Set up to three **bridges**. For each one, tick **BRIDGE n** to switch it on, pick a mode and tick its radios:

| Mode | What it does |
|---|---|
| **TWO-WAY** | Joins two or more nets: anything heard on one ticked radio goes out on all the others, both ways. |
| **ONE-WAY** | The **SOURCE** radio goes out on the other ticked radios. Nothing goes back. |
| **EXTEND** | One radio. Stations on its frequency that are too far away or behind terrain to hear the talker, but can hear you, get the talker through you. |

4. Click **OK**. The button shows **RELAY: ON**.

- A bridge follows its radios: retune a radio and the bridge moves with it. Radios that are **OFF** don't relay.
- The relay must **hear the talker** and listeners must **hear the relay** (line of sight and terrain on UHF and FM; HF and SATCOM as usual). Relayed audio arrives about a tenth of a second late and has the static of both paths.
- Any band can be bridged to any other: UHF, FM, HF and SATCOM. A ground JTAC on FM can talk to aircraft on UHF, or to anyone in SATCOM coverage.
- If a frequency is busy near the relay, the relay doesn't transmit on it. Stations near the relay can't transmit on it while the relay is using it.
- **Cipher passes through.** Only stations with the right key hear encrypted traffic clearly, as usual.
- **Guard** (243.000) and the intercom are never relayed. Relayed audio is never relayed again.
- **Bridge my own transmissions too** (on by default): when you talk on one of a bridge's radios, it also goes out on the others.
- Each radio shows an **RLY** lamp that lights while the relay is retransmitting on it. In the user list the relay shows **RLY** instead of TX. On the live map, relays are marked **RLY** and the **relay coverage** box shows their line-of-sight area. The bridged frequencies aren't shown publicly.

## 17. Mini window, in-game panels and Stream Deck

- **MINI** opens a small always-on-top window with each radio's frequency, ON/OFF, band, G, P/C, volume and PTT. It also shows the I/C row when there's a crew or boom contact. Its position is remembered.
- **MSFS 2024 in-game panels** (see section 3 to install):
  - The **vARC** app in the EFB tablet, and a **vARC** panel in the toolbar.
  - Both show your aircraft, all its radios, who's transmitting, and the I/C row, and let you tune, switch, change band, adjust volume and talk.
  - vARC must be running and connected to the same PC's sim.
- **Elgato Stream Deck** (Stream Deck app 6.5 or later). To add the vARC keys, tick **Add the vARC keys to Stream Deck** at the end of the installer, or double-click `StreamDeck\vARC.streamDeckPlugin` in the vARC folder. Then drag keys from the **vARC** category onto your deck, and pick the radio (1 is the top radio) in the key's settings:

| Key | What it does |
|---|---|
| **PTT** | Hold to transmit on that radio. Shows its frequency or channel, lit amber on TX, green on RX and cyan on RLY. |
| **Radio status** | Band and frequency or channel, and TX / RX / RLY. Pick what a press does in the key's **On press** setting: radio ON / OFF (default), MAN / CH mode, next band, guard ON / OFF, or plain / cipher. The bottom line shows that setting's state. |
| **Channel / frequency step** | Up or down. **Step**: Auto (channel in CH mode, MHz in MAN mode), Channel, Frequency coarse (MHz) or Frequency fine (kHz). |
| **Go to channel / frequency** | Tunes the radio straight to a channel (switches to CH) or a frequency on a band (switches to MAN and that band). Lit amber while the radio is on it, so a page of these works like a channel grid. |
| **Guard**, **Plain / Cipher**, **MAN / CH mode**, **Band** | One key each for a radio: guard ON / OFF, P / C, manual or channel mode, and next band. The bottom line shows the current state. (The same as Radio status with that On press setting.) |
| **Crypto fill** | Shows the radio's fill (F1–F6) with KEY OK, CIPHER or **NO KEY**. **Next** steps through F1–F6; a fixed F1–F6 selects that fill and lights while it's selected. |
| **Volume step** | Up or down one volume step. Shows the volume. |
| **Relay (BACN)** | RELAY ON or OFF on the E-11A / EQ-4B. Press to switch all bridges off, or back on to the ones that were on. |
| **Relay bridge** | One bridge (1–3, as in the RELAY window): its radios (`1<>3` two-way, `2>4` one-way, `EXT 1`) and ON / OFF, lit cyan while it's relaying. Press to switch it on or off. A bridge that isn't set up shows SET UP and a press opens the RELAY window. |
| **Bridge mode** | TWO-WAY, ONE-WAY or EXTEND. Press for the next mode. Going to EXTEND keeps the source radio only; going back to TWO-WAY restores the radios it had. |
| **One-way direction** | A one-way bridge's source and targets (`2>4`). Press to make the next radio the source. |
| **Bridge preset** | Sets a bridge to fixed radios and mode (chosen in the key's settings) and switches it on. Lit cyan while the bridge is set that way. |
| **Relay activity** | Who is being relayed right now, the frequency heard on (top) and the one sent out on (bottom). Display only. |
| **Relay setup** | Opens vARC's RELAY window. |
| **Intercom PTT** | Hold to talk on the crew intercom or boom interphone. |

  - A suggested layout: a home page with each radio's PTT and volume, then a page per radio (Stream Deck pages or folders) with its status, step, go-to, mode, band, guard, P / C and fill keys.
  - **Ready-made profile** (Stream Deck Mobile, 15 keys): the first time the vARC plugin starts, Stream Deck offers to install a **vARC** profile laid out that way: page 1 has PTT and volume up / down for radios 1–4 and Relay; pages 2–5 have radios 1–4 (ON/OFF, guard, P / C, mode, band, coarse / fine / channel steps and fill); page 6 is BACN (bridges 1–3 with their mode and direction keys, relay activity, relay setup and Relay). The **<** and **>** keys change page. You can edit it like any other profile; when a vARC update brings a new version of it, Stream Deck offers it once more.
  - vARC must be running on the same PC. Keys show **vARC NOT RUNNING** until it is. The link is local only: nothing on the network can reach it.
  - After a vARC update that changes the keys, the changelog says so; double-click the plugin file again to update them.

## 18. Volume and audio

Each radio has its own volume from **0 to 11**:

| Step | Level |
|---|---|
| 0 | Muted |
| 1–5 | Quieter (−3 dB per step) |
| **6** | **Normal (default)** |
| 7–11 | Louder (+3 dB per step, up to +15 dB) |

- **Levels are evened out.** vARC adjusts each speaker's level, so quiet microphones aren't quiet for everyone.
- **Can't hear vARC over the sim or Discord?** Open *Control Panel → Sound → Communications* and select **Do nothing**. Check Discord's *Attenuation* setting too.
- **Audio effects** (band-pass, noise, squelch, static) can be turned off in Settings.

## 19. Position and simulators

Your position decides who can hear you, and you need one to transmit.

- **SIM AUTO:** vARC reads your position (and, in MSFS / P3D, your aircraft) from the sim.
- **MANUAL:** no sim. Type **LAT**, **LON** (decimal degrees) and **ALT** (feet).
- **GROUND:** a ground station profile (section 15).

If the sim closes, vARC switches to MANUAL and keeps your last position.

## 20. The user list

**USERS** lists everyone connected and shows who's transmitting. **ADM** marks server administrators. The purple strip above the list shows A/A range, CREW I/C or BOOM I/C when they apply.

## 21. Settings reference

| Setting | Notes |
|---|---|
| PTT bindings | RADIO 1–6 (by slot) and BOOM INTERPHONE (intercom). Keyboard keys (including Ctrl, Shift, Alt) and joystick/HOTAS buttons |
| Microphone / Speaker | *Windows default* or a specific device. A saved device that isn't plugged in is shown as "(not connected)" |
| Enable radio audio effects | Band-pass filter, noise, squelch break/tail, range static |
| Keep vARC window on top | Keeps vARC above the simulator |
| Simulator | MSFS / Prepar3D, X-Plane (XPUIPC required), or None |

Settings, including every aircraft's radio state, are stored in `%APPDATA%\vARC\settings.json`.

## 22. Admin controls

Admins are set by the server operator on the admin dashboard, which ties admin rights to your PC (hardware ID). There's no admin password. If you're an admin, **KICK** and **BAN** appear next to each user, and they appear straight away when you're made admin. KICK disconnects the user; BAN also blocks their PC from reconnecting.

## 23. Troubleshooting

See the [FAQ](FAQ.md). To report a bug, use [GitHub Issues](https://github.com/phoenixegmh/vARC/issues) and include:
- your vARC version (title bar)
- your aircraft (and the name the AIRCRAFT tooltip shows)
- what you expected and what happened
- the update log, if it's about updating

---

*Terrain: produced using Copernicus WorldDEM-30 © DLR e.V. 2010–2014 and © Airbus Defence and Space GmbH 2014–2018, provided under COPERNICUS by the European Union and ESA; all rights reserved.*

*vARC is not affiliated with any real-world military organisation, radio authority or aviation body.*
