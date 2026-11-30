<div align="center">

# vARC
### virtual Airborne Radio Communications

**Realistic military radio simulation for Microsoft Flight Simulator**

[![Ko-fi](https://img.shields.io/badge/Support%20on-Ko--fi-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/phoenixegmh)

*If vARC adds to your MSFS experience, consider buying me a coffee.*

---

![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11-blue?style=flat-square)
![MSFS](https://img.shields.io/badge/MSFS-2020%20%7C%202024-blue?style=flat-square)
![.NET](https://img.shields.io/badge/.NET-8.0-purple?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![Status](https://img.shields.io/badge/Status-Early%20Access-orange?style=flat-square)

</div>

---

## What is vARC?

vARC simulates military radio communications between flight-sim pilots, crews and ground units connected to a shared server. It models real-world radio behaviour:

- **Your aircraft's radio fit.** vARC detects the aircraft in MSFS / P3D and gives you its radios (1–6), for example KC-135, SR-71, U-2, RQ-4, Typhoon, A400M, A330 MRTT, F-35, E-3 and E-7.
- **UHF, HF, SATCOM and VHF-FM.** Line of sight from both stations' heights, terrain masking from real elevation data, the HF skip zone, satellite coverage and delay, and the FM capture effect.
- **Simplex.** A busy frequency gives a busy tone, but only to stations in earshot.
- **Guard (243.000), channel sets and KY-58-style secure voice.**
- **KC-135Q ↔ SR-71 Q-link**, with A/A range and a boom interphone.
- **Crew stations** for AWACS mission crews, boom operators and RSOs, with a crew intercom.
- **Ground stations / JTAC** with MGRS position entry.
- **Mini window and MSFS 2024 in-game panels** (EFB app and toolbar).

vARC is intended for military aviation simulation communities, squadron exercises and multiplayer operations.

> **FOR SIMULATION USE ONLY. vARC does not interface with real-world radio systems.**

---

## Features

| Feature | Status |
|---|---|
| UHF, HF, SATCOM and VHF-FM bands | ✅ Live |
| Line-of-sight propagation and terrain masking | ✅ Live |
| Aircraft radio profiles (1–6 radios, auto-detected) | ✅ Live |
| Channel sets (file or subscription URL) | ✅ Live |
| Guard receiver (243.000) | ✅ Live |
| Secure voice (KY-58 style, 6-position fill) | ✅ Live |
| Q-link, A/A range and boom interphone | ✅ Live |
| Crew stations and crew intercom | ✅ Live |
| Ground stations / JTAC (MGRS) | ✅ Live |
| Mini window and MSFS 2024 in-game panels | ✅ Live |
| Keyboard and joystick PTT per radio, intercom PTT | ✅ Live |
| SimConnect (MSFS 2020 + 2024, P3D), X-Plane via XPUIPC | ✅ Live |
| Auto-update via GitHub Releases | ✅ Live |
| Have Quick / SINCGARS frequency hopping | 🔜 Planned |
| X-Plane aircraft detection | 🔜 Planned |

---

## Getting Started

### Requirements

- Windows 10 or 11 (64-bit)
- Microsoft Flight Simulator 2020 or 2024
- .NET 8 Desktop Runtime ([download](https://dotnet.microsoft.com/en-us/download/dotnet/8))

### Installation

🌐 **[varcradio.app](https://varcradio.app)** · ⬇️ **[Download](https://varcradio.app/download)**

Download from **[varcradio.app/download](https://varcradio.app/download)**, then either:
- run **`vARC-Setup-<version>.exe`** (per-user install, no admin prompt), or
- extract the **ZIP** to a folder you can write to (e.g. `C:\vARC\`, not `Program Files`) and run `vARC.Client.exe`.

vARC updates itself (**CHECK UPDATES** in the app). For the MSFS 2024 in-game panels, copy the `varc-ingame-panels` folder into your Community folder (see the manual).

📖 **[User Manual](docs/USER_MANUAL.md)** · ❓ **[FAQ](docs/FAQ.md)** · 📝 **[Changelog](CHANGELOG.md)**

### Connecting to a Server

1. Enter your **callsign** (up to 10 alphanumeric characters)
2. Enter the **server password**, if your organisation uses one
3. Click **CONNECT**
4. Check the **AIRCRAFT** bar shows your aircraft (or pick it), then set your frequencies

vARC reads your position and aircraft from the sim. Without a sim, enter your position by hand; you need a position to transmit.

### PTT Binding

1. Open **SETTINGS**
2. Click **REBIND** next to a radio slot (RADIO 1–6) or BOOM INTERPHONE (intercom)
3. Press the key or joystick button you want to use
4. Click **SAVE**

Keyboard keys (including Ctrl/Shift/Alt) and joystick/HOTAS buttons are supported.

---

## Volume Control

Each radio has an independent volume control (0–11), 3 dB per step:

| Step | Level |
|---|---|
| 0 | Muted |
| 6 | Normal (default) |
| 11 | +15 dB |

Every speaker's level is evened out automatically. If vARC is hard to hear over the sim or Discord, set *Control Panel → Sound → Communications* to **Do nothing** — see the [FAQ](docs/FAQ.md).

---

## Roadmap

- **Frequency hopping:** Have Quick II (UHF) and SINCGARS (FM)
- **More aircraft profiles** and refined radio fits
- **X-Plane aircraft detection**

---

## Known Limitations

- VHF-AM (civil ATC) isn't simulated: use VATSIM for ATC.
- Aircraft detection works in MSFS and P3D. In X-Plane, pick your aircraft in the AIRCRAFT picker.
- Crew stations are lost if the server restarts; join again with the new code.
- vARC keeps your microphone open while connected (so the first word isn't clipped), so Windows shows "microphone in use". Audio is only sent while PTT is held.

---

## Support

[![Ko-fi](https://img.shields.io/badge/Support%20on-Ko--fi-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/phoenixegmh)

vARC is developed in my spare time. If you find it useful, a Ko-fi is always appreciated and helps keep the server running.

For bug reports and feature requests, please use [GitHub Issues](../../issues).

---

## Acknowledgements

- Audio encoding: [Concentus](https://github.com/lostromb/concentus) (Opus)
- Audio I/O: [NAudio](https://github.com/naudio/NAudio)
- Terrain: produced using Copernicus WorldDEM-30 © DLR e.V. 2010–2014 and © Airbus Defence and Space GmbH 2014–2018, provided under COPERNICUS by the European Union and ESA; all rights reserved
- Status page map: [Leaflet](https://leafletjs.com), © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors / [CARTO](https://carto.com/attributions)
- Inspiration: [DCS-SRS](https://github.com/ciribob/DCS-SimpleRadioStandalone) by Ciribob

---

## Disclaimer

vARC is a simulation tool for use with flight simulators. It is not affiliated with, endorsed by, or connected to any real-world military organisation, radio authority, or aviation body. All radio frequencies simulated within vARC are for entertainment and educational purposes only.

FOR SIMULATION USE ONLY.
