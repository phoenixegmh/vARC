# vARC FAQ

### I can't hear anyone
Work through these in order:
1. **Same frequency?** Confirm with the other pilot that you are on exactly the same frequency.
2. **Radio ON?** The receiving radio must be ON. Radio 2 starts OFF.
3. **Volume?** Check the radio isn't at 0.
4. **In range?** Range depends on both aircrafts' altitudes. On the ground it's only about 20 nm. Check your position shows **SIM AUTO**, or that your manual position is correct.
5. **Right output device?** In SETTINGS, check the speaker/headset. *Windows default* follows Windows Sound settings.
6. **Firewall?** vARC uses UDP for audio. If you can connect but never hear anyone, allow `vARC.Client.exe` through Windows Firewall.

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

### My PTT stopped working
- Re-bind it in SETTINGS (**REBIND**, then press the key or button).
- If you unplugged and replugged a joystick, re-bind its button.
- Make sure no other program is capturing that key exclusively.

### Why does Windows say vARC is using my microphone?
vARC keeps the microphone open while connected, so the start of each transmission isn't cut off. Audio is only sent while you hold PTT.

### "Callsign is already connected"
Someone else is using that callsign. If it's you reconnecting after a dropout from the same PC, vARC replaces your old connection automatically. Otherwise, choose a different callsign.

### "Client version … is no longer supported"
Download the latest version from the [Releases](https://github.com/phoenixegmh/vARC/releases) page.

### The update failed
- vARC restores the previous version if an update fails. Try again, and check **UPDATE LOG**.
- If vARC is installed under `C:\Program Files`, move it to a folder you can write to, such as `C:\vARC\`. The updater can't replace files in protected folders.

### My position shows MANUAL while the sim is running
- Check the correct simulator is selected in SETTINGS.
- X-Plane needs the XPUIPC plugin.
- Start vARC after the simulator has loaded a flight, or restart vARC.

### Does vARC work with VATSIM / vPilot?
Yes. vARC runs alongside vPilot and doesn't interfere with it. It's a separate radio network for UHF communications.

### Is vARC free?
Yes. If you'd like to support development and server costs, see [Ko-fi](https://ko-fi.com/phoenixegmh).
