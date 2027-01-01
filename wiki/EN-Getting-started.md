# Getting started

**SDS Doctor 0.1.23 – public Beta.** Free compiled Windows application; application source stays private. [Release and checksums](https://github.com/Xbrrudi/SDS-Doctor/releases/tag/v0.1.23). Connect using a suitable **USB-KKL interface** or **Bluetooth through suitable ELM327/Veepeak adapters providing a Windows serial SPP/COM port**. This does not promise support for BLE-only devices without a serial port.

The catalog contains **84 ECU profiles**, not 84 physically tested motorcycles. Additional Windows 10/11 systems and motorcycles are part of public Beta testing. Automated checks, recordings, owner reports and untested definitions remain distinguished. No additional physical actuator permissions.

[Setup](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Setup-win-x64.exe) · [Portable](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Portable-win-x64.zip) · [SHA256](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SHA256SUMS.txt) · [Manual DE](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-DE.pdf) · [Manual EN](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-EN.pdf)

---

[Wiki](Home.md) · [Deutsch](DE-Erste-Schritte.md) · [Previous: Installation](EN-Installation.md) · [Next: Supported motorcycles](EN-Supported-motorcycles.md)

## Try it without a motorcycle first

1. Start SDS Doctor and choose your language under **Settings**.
2. Open a synthetic sample from **Home** or **Recordings**.
3. Try **Pause**, **Single step**, **Restart** and **Process all**.
4. Open **Overview**, **Live data**, **Fault memory** and **Freeze frames**.
5. Create a diagnostic export and open that export again.

A sample is not evidence of vehicle validation. Recorded measurements describe the saved data, not the current condition of a connected motorcycle. Playback sends no vehicle commands.

## Prepare the vehicle

Park the motorcycle securely and follow its workshop instructions. Use the correct connector cable. Leave the engine off and switch the ignition on for the initial connection attempt. Connect only one adapter to the ECU at a time. Do not operate SDS Doctor as a distraction while riding.

Check the documented validation status under [Supported motorcycles](EN-Supported-motorcycles.md). A similar model name does not prove that the ECU uses identical data. Do not force a different profile by renaming recordings.

## Select and connect an adapter

1. Plug in USB-KKL or pair Veepeak/ELM327 in Windows.
2. Open **Adapter**. The COM-port list refreshes automatically; use **Refresh COM ports** if needed.
3. Select the actual port. Bluetooth normally uses the **outgoing** serial port; a fixed COM number from another PC is not transferable.
4. For ELM327, select a supported baud rate: 9600, 38400 or 115200. KKL uses 10400 baud.
5. Choose **Test adapter**. Success confirms PC-to-adapter access, rather than communication with the motorcycle.
6. Choose **Connect** and wait for a valid ECU identity.
7. Under **Overview**, read the ECU identity, model and validation status. An unknown or static profile may provide raw frames without approved decoded live readings.

## Diagnose and finish

For a traceable capture, choose **Recordings → Start recording** before testing the adapter. Inspect live readings, distinguish the latest fault query from historical reports, and explicitly request freeze frames if needed. Do not clear faults just to try the button. Clearing and workshop mode have additional conditions documented on their respective pages.

Finish by selecting **Disconnect**, waiting for communication to end, stopping recording and exporting any required data. Manual disconnection also cancels automatic reconnection attempts. If something fails, retain the full recording and read [Troubleshooting](EN-Troubleshooting.md).

---

[Wiki](Home.md) · [Deutsch](DE-Erste-Schritte.md) · [Previous: Installation](EN-Installation.md) · [Next: Supported motorcycles](EN-Supported-motorcycles.md)


You can change the language in Settings while diagnosis or playback is running. Rapid language selections are saved in order, and the last selected language is retained. The diagnostic session and its raw data are not reset.

## Display on workshop laptops

**Compact** is the default. Choose Normal or Large under Settings → Appearance when needed; no restart is required. Scroll the content in a small window. If navigation exceeds the available height it can scroll separately while support links remain visible.
