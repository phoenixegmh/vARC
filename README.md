<div align="center">

# vARC
### virtual Airborne Radio Communications

**Realistic military UHF radio simulation for Microsoft Flight Simulator**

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

vARC simulates military UHF radio communications between MSFS pilots connected to a shared server. It models real-world radio behaviour including:

- **Line-of-sight propagation** — range is calculated from your actual altitude using the standard aviation radio horizon formula. Two aircraft at FL350 have a range of ~252nm. On the ground, ~20nm.
- **Audio effects** — bandpass filtering, noise floor, squelch break/tail, and range-based static that increases as you approach the edge of coverage
- **Simplex operation** — only one transmission on a frequency at a time
- **Dual radio** — independent Radio 1 and Radio 2, each with its own frequency and PTT
- **SimConnect integration** — your position is read directly from MSFS in real time

vARC is intended for use in military aviation simulation communities, squadron exercises, and multiplayer operations.

> **FOR SIMULATION USE ONLY. vARC does not interface with real-world radio systems.**

---

## Features

| Feature | Status |
|---|---|
| UHF radio simulation (225–400 MHz) | ✅ Live |
| Line-of-sight propagation | ✅ Live |
| Dual radio (Radio 1 + Radio 2) | ✅ Live |
| Keyboard and joystick PTT | ✅ Live |
| Audio effects chain | ✅ Live |
| SimConnect (MSFS 2020 + 2024) | ✅ Live |
| Multi-user server | ✅ Live |
| Server admin (kick/ban) | ✅ Live |
| Auto-update via GitHub Releases | ✅ Live |
| Channel presets | 🔜 Planned |
| Mini window (MSFS overlay) | 🔜 Planned |
| MSFS 2024 in-game panels | 🔜 Planned |
| Encryption simulation (KY-100) | 🔜 Planned |
| Guard frequency (243.0 MHz) | 🔜 Planned |

---

## Getting Started

### Requirements

- Windows 10 or 11 (64-bit)
- Microsoft Flight Simulator 2020 or 2024
- .NET 8 Desktop Runtime ([download](https://dotnet.microsoft.com/en-us/download/dotnet/8))

### Installation

1. Download the latest release from the [Releases](../../releases) page
2. Extract the ZIP to a folder you can write to (e.g. `C:\vARC\`) — not `Program Files`, so auto-update can replace files
3. Run `vARC.Client.exe`

No installer required. vARC is fully portable and updates itself (**CHECK UPDATES** in the app).

> Coming from v1.0.0.13 or earlier? Download the latest version by hand once — updates are automatic from v1.0.0.16 onwards.

📖 **[User Manual](docs/USER_MANUAL.md)** · ❓ **[FAQ](docs/FAQ.md)** · 📝 **[Changelog](CHANGELOG.md)**

### Connecting to a Server

1. Enter your **callsign** (up to 10 alphanumeric characters)
2. Enter the **server password**, if your organisation uses one
3. Set your **frequency** on Radio 1 or Radio 2
4. Click **CONNECT**

vARC will read your position automatically from MSFS via SimConnect. If MSFS is not running, you can enter your position manually.

### PTT Binding

1. Open **SETTINGS**
2. Click **REBIND** next to Radio 1 or Radio 2 PTT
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

### Near Term
- **MSFS 2024 In-Game Panels** — full radio stack and mini panel inside the sim
- **Channel Presets** — save and recall up to 10 named frequencies per radio
- **Mini Window** — compact always-on-top overlay for use in full-screen MSFS
- **Busy Tone Improvement** — more authentic blocked-channel audio

### Medium Term
- **Encryption Simulation** — KY-100 style. Transmissions only audible to clients sharing a matching key
- **Guard Frequency** — 243.0 MHz always monitored in background
- **Terrain Masking** — signal obstruction based on terrain elevation

### Long Term
- **HF / SATCOM Simulation** — extended range, different propagation characteristics
- **Server Web Dashboard** — browser-based admin panel
- **Regional Servers** — community-run server network with server browser

---

## Known Limitations

- Terrain masking is currently disabled pending API reliability verification. Range is pure line-of-sight.
- The busy tone (heard when trying to transmit on an occupied channel) will be replaced with a more authentic sound in a future update.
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
- Inspiration: [DCS-SRS](https://github.com/ciribob/DCS-SimpleRadioStandalone) by Ciribob

---

## Disclaimer

vARC is a simulation tool for use with Microsoft Flight Simulator. It is not affiliated with, endorsed by, or connected to any real-world military organisation, radio authority, or aviation body. All radio frequencies simulated within vARC are for entertainment and educational purposes only.

FOR SIMULATION USE ONLY.
