# Troubleshooting

**SDS Doctor 0.1.23 – public Beta.** Free compiled Windows application; application source stays private. [Release and checksums](https://github.com/Xbrrudi/SDS-Doctor/releases/tag/v0.1.23). Connect using a suitable **USB-KKL interface** or **Bluetooth through suitable ELM327/Veepeak adapters providing a Windows serial SPP/COM port**. This does not promise support for BLE-only devices without a serial port.

The catalog contains **84 ECU profiles**, not 84 physically tested motorcycles. Additional Windows 10/11 systems and motorcycles are part of public Beta testing. Automated checks, recordings, owner reports and untested definitions remain distinguished. No additional physical actuator permissions.

[Setup](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Setup-win-x64.exe) · [Portable](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Portable-win-x64.zip) · [SHA256](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SHA256SUMS.txt) · [Manual DE](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-DE.pdf) · [Manual EN](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-EN.pdf)

---

[Wiki](Home.md) · [Deutsch](DE-Fehlerbehebung.md) · [Previous: Recordings](EN-Recordings.md) · [Next: Contributing](EN-Contributing.md)

## No window or a startup error

Extract the entire portable ZIP and keep every subfolder. Check that the PC uses supported Windows x64 and that the complete bundled Fixed WebView2 folder is present. Installing Python separately will not fix a C# application startup problem. Record the exact error, application version and Windows version. Do not try to force diagnostic permissions by renaming runtime files.

## A COM port is missing or disappears

1. Check cables, power and USB connection, or inspect Bluetooth pairing in Windows.
2. Look for a working serial port and driver errors in Device Manager.
3. Select **Refresh COM ports**; automatic refresh takes roughly one second.
4. For Bluetooth, identify the outgoing port.
5. Close other applications that might own the same port.

A visible port number does not prove a suitable adapter. An unconfirmed FTDI port remains blocked for KKL. Port numbers can change; do not blindly reuse an old selection.

## Adapter test succeeds but the ECU does not connect

The KKL test only opens the serial port. The ELM test checks adapter identity and a supply-voltage response. Vehicle communication starts only with **Connect**. Check the correct diagnostic cable, connector, ignition and vehicle-specific prerequisites. Keep the engine off for the first attempt.

KKL fast-init timing/wiring or a particular ELM firmware/response format may matter. Preserve full captures of timeout, invalid-checksum or missing-prompt messages. Do not experiment with arbitrary free-form commands.

## No readings or no fault status

An identified ECU with a static or unknown live profile may yield raw frames only. This is not a reason to force a similar profile. **No DTC response** means the state is unknown, rather than an empty memory. A missing or invalid experimental C90 DTC response stops further attempts for that session segment.

After a connection loss, current live values are hidden. Playback may retain the final recorded values at the end. Check source and status before interpreting them as current readings.

## Automatic connection keeps trying or does not start

Inspect **Connect and reconnect automatically** under **Adapter**. Only the last adapter that successfully reached an ECU is retried, with its saved hardware identity where available. An adapter test alone does not save a successful ECU connection. A changed identity blocks automation. **Disconnect** or disabling the option cancels attempts; enabling unrelated actuators cannot fix a recording or port-selection issue.

## Recording or playback errors

For write errors, check disk space and permissions at the displayed location. A visible diagnosis does not prove it has been saved. Stop an active recording before loading it. Observe size limits and include exactly one `Telegramme.csv` per ZIP. Preserve original ECU context and the matching `Ereignisse.csv` for old captures. Previously decoded readings are not a substitute for missing raw frames.

## Reset unconfirmed

If the interface shows **Reset unconfirmed – blocked**, do not start another test. Do not delete the persistent marker to obtain permission. Preserve the journal and have the vehicle state checked professionally according to its workshop manual. Restarting the application does not confirm reset. See [Actuator tests](EN-Actuator-tests.md).

If the issue persists, follow [Contributing](EN-Contributing.md) and provide the version, steps, exact message and a recording reviewed for personal data.

Existing captures in the previous recording locations configured for the current user are discovered read-only in **My recordings**. Their original folders and files are neither changed nor moved. New installed-edition captures continue to be created under `%LOCALAPPDATA%\KradScan\Recordings`. Include the actual displayed capture location and any legacy folder when making a backup.

The unresolved-reset lock is additionally mirrored per user at `%LOCALAPPDATA%\KradScan\Werkstatt-Rueckstellung-offen.json`. Existing markers in older log folders are conservatively detected and carried over. Updating, selecting a different recording folder or reinstalling does not automatically unlock the test. Original markers and captures are not removed on the assumption that the issue is resolved.

## Setup, update or uninstall is incomplete

For a WebView2 installation message, record the exact error and setup language. Check the permissions required by that package and the exact WebView2 error; setup includes the Microsoft offline installer. An installed Edge browser alone does not establish a suitable WebView2 Runtime. After cancellation, do not assume SDS Doctor is fully installed. Do not deliberately downgrade a newer runtime or a newer suitable FTDI driver for troubleshooting.

If earlier recordings disappear from the list after an update, first compare the displayed recording location with the backed-up folder. A path change does not automatically mean data loss. Do not delete storage folders or unresolved workshop markers to fix a startup error. See [Installation](EN-Installation.md) for data retention.

---

[Wiki](Home.md) · [Deutsch](DE-Fehlerbehebung.md) · [Previous: Recordings](EN-Recordings.md) · [Next: Contributing](EN-Contributing.md)


## Vehicle data, automatic captures and reports

End diagnostics/recording before restore. Vehicle backup does not cover external log folders or program settings. If ECU and selected vehicle disagree, review assignment rather than forcing a similar profile. A remembered vehicle must be confirmed for a new session.

For recording errors check free space, permissions and the visible quota. Triggers allow at most 120 s/8 MiB prebuffer, 16 concurrent captures, 60000 frames/24 MiB per file and 500 files/512 MiB overall. Incomplete trigger files are recovered through their last complete line on next startup. Do not force closure after failed session archiving: retry or choose another folder; explicitly discarding loses unsaved buffers.

Comparison without complete timestamps uses record numbers. Do not interpret different axis types as synchronized seconds. Multi-ECU sources require selection. Missing measurements produce gaps. Reduce period, sections or signals for oversized reports. Verify physical printing with the actual printer separately.


## Public Beta: offline setup and progress

Setup and Portable contain self-contained .NET and Fixed WebView2; Setup additionally contains the complete x64 Evergreen standalone installer. No online bootstrapper is used. A suitable existing Evergreen version is neither reinstalled nor downgraded. If Evergreen is unavailable, the included Fixed renderer is actually started and checked with the local database. A failed startup check is never confirmed as success.

Setup displays completed phases and the current step. Measurable extraction/copying uses actual file/byte progress; startup checks and dependency installation use an animated waiting indicator without a time estimate. The installation log can be opened in Setup and is retained under the user's SDS Doctor/Installation directory. Check the component, exit code and any restart requirement. The finish page offers launch and desktop-shortcut choices.

The first normal launch, including Portable, requires explicit acknowledgement of the usage notice. Acknowledgement and notice version are stored locally. A substantially revised notice requires acknowledgement again. This grants no workshop permission. The notice remains readable in Settings.

Updates preserve settings, adapter configuration, vehicles, recordings, fault history and reset locks outside the program directory. Failed updates restore the previous application where possible; preserve backup directories and logs until resolved. Uninstall offers keep/delete personal data; pending reset locks remain. External recording directories, shared runtimes and drivers are not removed.

Clean offline Windows 10/11 installation and Portable on clean Windows remain untested, as no test systems are currently available. A COM adapter additionally needs a suitable installed Windows driver. FTDI is not bundled or automatically installed pending package-specific rights/signature review; existing drivers remain untouched.


### Application icon

The newly approved artwork is used for the application, windows, taskbar and shortcuts. Existing shortcuts targeting the same EXE inherit the icon when program files are replaced. If Windows caches the old icon, recreate the shortcut or unpin and repin the taskbar item. Current screenshots show the actual running SDS Doctor application with synthetic SIMULATION data.


The outer white icon corners are transparent, including the antialiased contour without a white fringe. The artwork is preserved. The PNG and all seven 32-bit ICO sizes include true alpha. The version remains 0.1.23.
