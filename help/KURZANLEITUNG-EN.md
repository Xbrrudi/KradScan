# Getting started

[Wiki](../wiki/Home.md) · [Deutsch](../wiki/DE-Erste-Schritte.md) · [Previous: Installation](../wiki/EN-Installation.md) · [Next: Supported motorcycles](../wiki/EN-Supported-motorcycles.md)

## Try it without a motorcycle first

1. Start SDS Doctor and choose your language under **Settings**.
2. Open a synthetic sample from **Home** or **Recordings**.
3. Try **Pause**, **Single step**, **Restart** and **Process all**.
4. Open **Overview**, **Live data**, **Fault memory** and **Freeze frames**.
5. Create a diagnostic export and open that export again.

A sample is not evidence of vehicle validation. Recorded measurements describe the saved data, not the current condition of a connected motorcycle. Playback sends no vehicle commands.

## Prepare the vehicle

Park the motorcycle securely and follow its workshop instructions. Use the correct connector cable. Leave the engine off and switch the ignition on for the initial connection attempt. Connect only one adapter to the ECU at a time. Do not operate SDS Doctor as a distraction while riding.

Check the documented validation status under [Supported motorcycles](../wiki/EN-Supported-motorcycles.md). A similar model name does not prove that the ECU uses identical data. Do not force a different profile by renaming recordings.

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

Finish by selecting **Disconnect**, waiting for communication to end, stopping recording and exporting any required data. Manual disconnection also cancels automatic reconnection attempts. If something fails, retain the full recording and read [Troubleshooting](../wiki/EN-Troubleshooting.md).

---

[Wiki](../wiki/Home.md) · [Deutsch](../wiki/DE-Erste-Schritte.md) · [Previous: Installation](../wiki/EN-Installation.md) · [Next: Supported motorcycles](../wiki/EN-Supported-motorcycles.md)


You can change the language in Settings while diagnosis or playback is running. Rapid language selections are saved in order, and the last selected language is retained. The diagnostic session and its raw data are not reset.

## Display on workshop laptops

**Compact** is the default. Choose Normal or Large under Settings → Appearance when needed; no restart is required. Scroll the content in a small window. If navigation exceeds the available height it can scroll separately while support links remain visible.
