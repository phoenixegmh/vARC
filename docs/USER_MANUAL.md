# vARC User Manual

**virtual Airborne Radio Communications** · Client v1.0.0.16

> FOR SIMULATION USE ONLY. vARC does not interface with real-world radio systems.

---

## Contents

1. [What vARC does](#1-what-varc-does)
2. [Requirements](#2-requirements)
3. [Installing and updating](#3-installing-and-updating)
4. [First-time setup](#4-first-time-setup)
5. [Connecting](#5-connecting)
6. [Using the radios](#6-using-the-radios)
7. [Transmitting (PTT)](#7-transmitting-ptt)
8. [Volume and audio](#8-volume-and-audio)
9. [Position and simulators](#9-position-and-simulators)
10. [The user list](#10-the-user-list)
11. [Settings reference](#11-settings-reference)
12. [Admin controls](#12-admin-controls)
13. [Troubleshooting](#13-troubleshooting)

---

## 1. What vARC does

vARC simulates military UHF radios (225.000–399.975 MHz) between pilots connected to a vARC server. You get two independent radios, each with its own frequency, volume and push-to-talk (PTT).

What you hear depends on simulated radio conditions:

- **Line of sight.** You only hear stations within radio line of sight, calculated from both aircrafts' altitudes. Two aircraft at FL350 can hear each other at roughly 250 nm; on the ground the range is roughly 20 nm.
- **Range static.** Static increases as a station approaches the edge of your range.
- **Simplex.** Only one station can transmit on a frequency at a time. If someone is already transmitting, you hear a busy tone and your audio isn't sent.
- **Radio sound.** Incoming audio is band-limited like a real radio, with a squelch break at the start of each transmission and a squelch tail at the end.

## 2. Requirements

- Windows 10 or 11, 64-bit
- [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0) (x64)
- A microphone and headset or speakers
- One of these, for automatic position (optional):
  - Microsoft Flight Simulator 2020 or 2024
  - Prepar3D
  - X-Plane 11 or 12, with the XPUIPC plugin

## 3. Installing and updating

### Install
1. Download the latest `vARC.Client-vX.X.X.X.zip` from the [Releases](https://github.com/phoenixegmh/vARC/releases) page.
2. Extract it to a folder **you can write to**, for example `C:\vARC\` or `Documents\vARC\`.
   Avoid `C:\Program Files`: the auto-updater needs to replace files in this folder.
3. Run `vARC.Client.exe`.

### Updating
- Click **CHECK UPDATES** at the bottom of the window. If a newer version is available, click **DOWNLOAD AND UPDATE**.
- vARC downloads the update, checks it hasn't been corrupted, closes, installs it and restarts itself.
- If anything goes wrong during the install, the updater restores the previous version automatically.
- **UPDATE LOG** opens the log of the last update check, which helps when reporting a problem.

> **Coming from v1.0.0.13 or earlier?** Those versions can't update themselves. Download v1.0.0.16 by hand once; updates are automatic from then on.

## 4. First-time setup

Open **SETTINGS** before your first connection:

1. **Audio devices.** Choose your microphone and speaker/headset. *Windows default* follows whatever is set as default in Windows Sound settings.
2. **PTT bindings.** Click **REBIND** next to Radio 1, then press the key or joystick button you want to use. Repeat for Radio 2 if you want a separate PTT. **CLEAR** removes a binding.
3. **Simulator.** Select your simulator, or *None* to enter your position by hand.
4. Click **SAVE**.

## 5. Connecting

1. Enter your **CALLSIGN**: 1–10 letters and numbers, no spaces.
2. Enter the **SERVER PW** if the server has a password (your organisation will give it to you).
3. Click **CONNECT**.

The status in the top-right corner shows **CONNECTED** once you're in. To leave, click **DISCONNECT**.

If the connection is refused, the reason is shown under the connect button, for example a wrong password, a callsign that's already in use, or an outdated version.

## 6. Using the radios

Each radio panel has:

| Control | What it does |
|---|---|
| **ON / OFF** | Turns the radio on or off. An OFF radio doesn't receive or transmit. Radio 1 starts ON, Radio 2 starts OFF. |
| **▼▼ / ▲▲** | Frequency down / up 1 MHz |
| **▼ / ▲** | Frequency down / up 25 kHz |
| **ENT** | Type a frequency directly. Press **✓** to set it, **✕** to cancel. |
| **PTT ▶** | On-screen push-to-talk button |
| **TX / RX** | Lights when you are transmitting / receiving on that radio |
| **VOL ▼ ▲** | Volume, 0–11 (see section 8) |

**Typing frequencies.** Short forms are filled in for you: `243` becomes 243.000, `243.1` becomes 243.100, and `2431` becomes 243.100. Valid range is 225.000–399.975 MHz.

Both radios can be on at the same time on different frequencies. Audio from both is mixed into your headset.

## 7. Transmitting (PTT)

- Hold your PTT key or button for the radio you want to transmit on, speak, then release.
- You can only transmit on a radio that is **ON**.
- **Busy tone.** If another station is already transmitting on that frequency, you hear a short burst of noise and your audio is not sent. Wait for them to finish and try again.
- vARC keeps your microphone open while connected, so the first word of each transmission isn't clipped. Windows will show its "microphone in use" indicator while you're connected; nothing is sent unless you press PTT.

## 8. Volume and audio

Each radio has its own volume from **0 to 11**:

| Step | Level |
|---|---|
| 0 | Muted |
| 1–5 | Quieter (−3 dB per step) |
| **6** | **Normal (default)** |
| 7–11 | Louder (+3 dB per step, up to +15 dB at 11) |

vARC automatically evens out the level of each speaker, so a pilot with a quiet microphone sounds about as loud as everyone else.

**Can't hear vARC over the sim or Discord?** Windows may be turning vARC down. Open *Control Panel → Sound → Communications* and select **Do nothing**. Discord's own *Attenuation* setting (Voice & Video) can also lower other apps while people talk.

**Audio effects** (band-pass filter, noise floor, squelch break/tail) can be turned off in Settings if you prefer clean audio or are troubleshooting.

## 9. Position and simulators

Your position decides who can hear you.

- **SIM AUTO** (bottom of the window): vARC is reading your position from the simulator automatically.
- **MANUAL**: no simulator connection. Type your **LAT**, **LON** (decimal degrees) and **ALT** (feet) into the boxes.

If the simulator closes, vARC switches to MANUAL and keeps your last position.

## 10. The user list

The **USERS** list shows everyone connected to the server and who is transmitting right now. **ADM** marks server administrators.

## 11. Settings reference

| Setting | Notes |
|---|---|
| PTT binding — Radio 1 / Radio 2 | Keyboard keys (including Ctrl, Shift, Alt) and joystick/HOTAS buttons |
| Microphone (input) / Speaker (output) | *Windows default* or a specific device. A saved device that isn't plugged in is kept and shown as "(not connected)". |
| Enable radio audio effects | Band-pass filter, noise floor, squelch break/tail, range static |
| Keep vARC window on top | Keeps vARC above the simulator window |
| Simulator | MSFS / Prepar3D, X-Plane (XPUIPC required), or None |

Settings are stored in `%APPDATA%\vARC\settings.json`.

## 12. Admin controls

If you connect with the server's admin password, **KICK** and **BAN** buttons appear next to each user in the list.

- **KICK** disconnects the user; they can reconnect.
- **BAN** disconnects the user and blocks their PC from reconnecting.

## 13. Troubleshooting

See the [FAQ](FAQ.md) for common problems. When reporting a bug, please use [GitHub Issues](https://github.com/phoenixegmh/vARC/issues) and include:

- your vARC version (shown in the title bar)
- what you expected and what happened
- the update log (**UPDATE LOG**), if the problem is with updating

---

*vARC is not affiliated with any real-world military organisation, radio authority or aviation body.*
