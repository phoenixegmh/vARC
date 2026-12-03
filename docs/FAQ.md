# vARC FAQ

### I can't hear anyone
Work through these in order:
1. **Same frequency?** Confirm with the other pilot that you are on exactly the same frequency.
2. **Radio ON?** The receiving radio must be ON. Only the first radio starts ON.
3. **Same band and mode?** An HF, SAT or FM frequency isn't the same as a UHF one. A radio in **EXT** (Q-link) only hears other EXT radios on the same code.
4. **Encrypted?** If you hear only garbled noise, the other station is in **C** with a key you don't have. Load the same channel set or fill, and select C.
5. **Volume?** Check the radio isn't at 0.
6. **In range?** UHF and FM need line of sight, which depends on both stations' heights, and hills block it. Check your position shows **SIM AUTO**, or that your manual position is correct.
7. **Right output device?** In SETTINGS, check the speaker/headset. *Windows default* follows Windows Sound settings.
8. **Firewall?** vARC uses UDP for audio. If you can connect but never hear anyone, allow `vARC.Client.exe` through Windows Firewall.

### Other people sound too quiet
- Raise the radio's volume. Each step is +3 dB, and step 11 is +15 dB.
- **Windows may be turning vARC down** while Discord or another voice app is open. Go to *Control Panel → Sound → Communications* and select **Do nothing**.
- Check Discord's *Attenuation* setting (Voice & Video).

### Nobody can hear me
- Check your PTT binding in SETTINGS. Use **PTT ▶** in the window to confirm the microphone works.
- Check the radio you're keying is **ON** and the TX light comes on.
- Check the microphone in SETTINGS.
- Check Windows privacy settings allow apps to use the microphone: *Settings → Privacy & security → Microphone*.
- **Busy tone when you key?** Someone else is transmitting on that frequency. Only one station can transmit at a time.

### "No position" when I press PTT
vARC needs to know where you are. Start your sim (and check **SIM AUTO** shows), or type LAT/LON/ALT. Ground stations type LAT/LON or an MGRS grid.

### "NO SAT" on my radio
No UHF SATCOM satellite is at least 5° above your horizon. Coverage comes from the real satellite orbits, so near the poles it comes and goes during the day. The radio shows when the next window opens (e.g. "NO SAT - next 14:20Z (2h10)"), and on the live map you can tick **click map for passes** (UHF SATCOM box) and click any location to see its pass times. Change band or wait for the next window.

### I have the wrong radios / my aircraft isn't recognised
Hover over the name on the AIRCRAFT bar to see what the sim reported. Pick the right profile in the AIRCRAFT picker (it's remembered), and please report the name shown so it can be added. X-Plane aircraft aren't detected yet; pick the profile by hand.

### My frequencies changed after switching aircraft
Each aircraft keeps its own radio settings. Switch back and yours return.

### Crew station shows OFF AIR
The host aircraft isn't connected. You stay joined for 10 minutes and come back on air when it reconnects. After a server restart, ask the host for the new crew code.

### My PTT stopped working
- Re-bind it in SETTINGS (**REBIND**, then press the key or button). Bindings are per slot: RADIO 1 is the top radio of whichever aircraft you're in.
- If you unplugged and replugged a joystick, re-bind its button.
- Make sure no other program is capturing that key exclusively.

### Why does Windows say vARC is using my microphone?
vARC keeps the microphone open while connected, so the start of each transmission isn't cut off. Audio is only sent while you hold PTT.

### "Callsign is already connected"
Someone else is using that callsign. If it's you reconnecting after a dropout from the same PC, vARC replaces your old connection automatically. Otherwise, choose a different callsign.

### "Please update to v… or later"
The server needs a newer vARC. Use **CHECK UPDATES**, or download the latest from the [download page](https://varcradio.app/download).

### The update failed
- vARC restores the previous version if an update fails. Try again, and check **UPDATE LOG**.
- If vARC is installed under `C:\Program Files`, move it to a folder you can write to, such as `C:\vARC\`. The updater can't replace files in protected folders.

### My position shows MANUAL while the sim is running
- Check the correct simulator is selected in SETTINGS.
- X-Plane needs the XPUIPC plugin.
- Start vARC after the simulator has loaded a flight, or restart vARC.

### The installer says .NET isn't installed, but I installed it
vARC needs the **.NET Desktop Runtime** (version 8 or later, **x64**), which is a different download from these:
- **.NET Framework** (4.x): a different product.
- **.NET Runtime** or **ASP.NET Core Runtime**: these don't include the desktop part.
- the **x86** or **Arm64** builds of the Desktop Runtime.

On the [.NET 8 download page](https://dotnet.microsoft.com/download/dotnet/8.0), find **.NET Desktop Runtime** and pick **Windows x64**. Then run the vARC installer again.

If you're sure it's installed, click **Cancel** on the message to install vARC anyway.

### Does vARC work with VATSIM / vPilot?
Yes. vARC runs alongside vPilot and doesn't interfere with it. It's a separate network for military radio communications. Civil VHF/ATC stays on VATSIM.

### Is vARC free?
Yes. If you'd like to support development and server costs, see [Ko-fi](https://ko-fi.com/phoenixegmh).
