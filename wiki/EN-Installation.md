# Installation, updates and removal

**SDS Doctor 0.1.23 – public Beta.** Free compiled Windows application; application source stays private. [Release and checksums](https://github.com/Xbrrudi/SDS-Doctor/releases/tag/v0.1.23). Connect using a suitable **USB-KKL interface** or **Bluetooth through suitable ELM327/Veepeak adapters providing a Windows serial SPP/COM port**. This does not promise support for BLE-only devices without a serial port.

The catalog contains **84 ECU profiles**, not 84 physically tested motorcycles. Additional Windows 10/11 systems and motorcycles are part of public Beta testing. Automated checks, recordings, owner reports and untested definitions remain distinguished. No additional physical actuator permissions.

[Setup](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Setup-win-x64.exe) · [Portable](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Portable-win-x64.zip) · [SHA256](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SHA256SUMS.txt) · [Manual DE](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-DE.pdf) · [Manual EN](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-EN.pdf)

---

[Wiki](Home.md) · [Deutsch](DE-Installation.md) · [Getting started](EN-Getting-started.md)

SDS Doctor 0.1.23 is available as a public Beta. Use only [official SDS Doctor releases](https://github.com/Xbrrudi/SDS-Doctor/releases) and check SHA256SUMS.txt. The compiled application is free of charge and closed source; users need no access to private development.

## Requirements

Windows 10 22H2 x64 or Windows 11 x64 supporting .NET 10/WebView2; ARM64 and other operating systems are not accepted targets. Allow several GiB for extraction, installation and the temporary startup check (at least 8 GiB recommended, plus recordings). Program files occupy roughly 1.1 GB. Live diagnostics additionally requires a suitable adapter, Windows driver and vehicle-specific cable.

**No Python, Node.js, developer tools, separate .NET or internet is needed for installation, playback, vehicle management or PDF generation.** Both packages include self-contained .NET 10.0.16 and Fixed WebView2 159.0.4402.78. Setup also includes Microsoft's complete signed Evergreen offline installer. There is no online WebView2 bootstrapper.

Clean Windows 10/11 systems with no network or installed runtimes have **not been practically accepted**, because no test VMs are available. A developer host or Actions runner does not replace those tests; additional systems are part of public Beta testing.

## Completely offline setup

1. Download the Setup EXE and SHA256SUMS at home, verify the checksum and copy them to the target computer.
2. End diagnostics and recording, back up personal data and close SDS Doctor.
3. Run SDS-Doctor-0.1.23-Setup-win-x64.exe and choose Deutsch or English. Fresh installation defaults to C:\Program Files\SDS Doctor with administrator rights; an explicitly selected current-user install is also supported. Existing installations automatically retain their previous scope and directory.
4. A sufficiently recent installed Evergreen Runtime is detected and never downgraded. Otherwise the complete bundled Microsoft installer runs. Follow Windows permission/restart prompts. The included Fixed Runtime provides a local fallback.
5. Setup first extracts and runs the candidate in a temporary directory, checking the actual renderer, JavaScript and local database before changing an existing installation. Another startup check runs in the installed location. A failed check must not report success. Keep the installation log and do not proceed with live diagnostics following an error.
6. After successful setup start SDS Doctor and play a SIMULATION example. Review language, data locations and vehicle selection.

Setup itself downloads no components. The optional FTDI information link opens the vendor page only on explicit request; obtain drivers in advance for an offline garage. FTDI and CH340/CH341 are not bundled because redistribution permission has not been conclusively reviewed. Use suitable official drivers or Windows Update; do not replace newer appropriate drivers. See [Diagnostic adapters](EN-Diagnostic-adapters.md).

## Portable ZIP

Fully extract SDS-Doctor-0.1.23-Portable-win-x64.zip into its own folder, preserving every subfolder. Do not start inside the ZIP. Open SDSDoctor.exe. Fixed WebView2 is included, so installed Evergreen is unnecessary. Application startup applies the Windows AppContainer read permissions required by its bundled runtime. For startup issues review the actual error and the extracted directory. Do not disable security mechanisms. Portable updates require a complete new package in a new directory.

## Personal data and backup

| Data | Location |
|---|---|
| Language, adapter and display | %LOCALAPPDATA%\KradScan\connection.json, preferences.json |
| Update preferences | %LOCALAPPDATA%\KradScan\update-settings.json |
| Vehicles, history, rules and reports | %LOCALAPPDATA%\KradScan\Fleet |
| Browser profile | %LOCALAPPDATA%\KradScan\WebView2 |
| Installed-edition recordings | %LOCALAPPDATA%\KradScan\Recordings |
| Portable recordings | KradScan-Logs beside the program folder |
| Additional reset lock | %LOCALAPPDATA%\KradScan\Werkstatt-Rueckstellung-offen.json |

The interface shows the actual capture location. Older recordings are additionally discovered read-only. Vehicle backup under My vehicles covers Fleet and its assets. Copy program preferences and external recording folders separately. An ECU identifier does not uniquely identify a motorcycle.

## Automatic update checks

![Update preferences in the running application](images/en-updates.png)

Actual 0.1.23 application capture using synthetic playback and an HTTP test response; no vehicle or public-update installation test.

Checks are asynchronous at startup, at most once in 24 hours; Settings offers disabling and manual checking. Stable/beta, SemVer, release notes, Setup/Portable selection, skip version and remind tomorrow are available. Only approved public releases of Xbrrudi/SDS-Doctor are offered; drafts remain invisible. Network errors do not affect startup or diagnostics. Original release notes retain their published language.

In-app downloads must match SHA256SUMS and are hashed again before use. Installation is never automatic and requires additional consent. Every loaded diagnostic/playback session, recording, reconnection, transport/workshop/simulation operation or data-maintenance activity blocks use. Save data, disconnect, end operations and close the session first. Setup launches interactively; Portable only opens Explorer for manual extraction. No vehicle-data upload and no telemetry.

## Updating and removal

Updates preserve vehicles, history, reports, triggers, settings, adapter configuration, recordings and reset locks. Switching Portable/Setup does not automatically move external recordings. Do not allow two versions to use the same COM port.

Remove through Windows → Settings → Apps → SDS Doctor. The dialog offers keeping or deleting personal data; **No keeps the data**, Cancel aborts. Removal only covers known owned data for the current Windows user. External recording folders, shared runtimes and drivers remain. **Pending reset locks remain even when personal-data deletion is chosen.** Reinstalling or deleting a marker does not establish mechanical reset. Silent removal keeps data by default; explicit administrative automation is documented separately.

Portable has no uninstaller. After normal shutdown remove only its program directory; first preserve neighbouring recordings and separate per-user data. See [Troubleshooting](EN-Troubleshooting.md).

Updates retain the previous program directory as a neighbouring before-update recovery copy. It requires additional disk space and does not confirm any vehicle state. Remove this old program copy manually only after validating the new installation and preserving any needed personal files. Failed installed startup checks explicitly restore the previous program and registration; retain the setup log and separated failed copy.

Runtime selection: the application prefers its fully bundled Fixed WebView2 Runtime. Evergreen remains available as an installed alternative and is not downgraded by SDS Doctor. The bundled Fixed version requires security updates through complete new SDS Doctor packages.

## Updating from 0.1.22 to 0.1.23

Display size is an additional field in the existing local preferences. Older files without this field use compact mode. Updating does not delete settings, vehicles, triggers or recordings. The fully offline installation mechanism and required adapter drivers remain unchanged.


## Public Beta: offline setup and progress

Setup and Portable contain self-contained .NET and Fixed WebView2; Setup additionally contains the complete x64 Evergreen standalone installer. No online bootstrapper is used. A suitable existing Evergreen version is neither reinstalled nor downgraded. If Evergreen is unavailable, the included Fixed renderer is actually started and checked with the local database. A failed startup check is never confirmed as success.

Setup displays completed phases and the current step. Measurable extraction/copying uses actual file/byte progress; startup checks and dependency installation use an animated waiting indicator without a time estimate. The installation log can be opened in Setup and is retained under the user's SDS Doctor/Installation directory. Check the component, exit code and any restart requirement. The finish page offers launch and desktop-shortcut choices.

The first normal launch, including Portable, requires explicit acknowledgement of the usage notice. Acknowledgement and notice version are stored locally. A substantially revised notice requires acknowledgement again. This grants no workshop permission. The notice remains readable in Settings.

Updates preserve settings, adapter configuration, vehicles, recordings, fault history and reset locks outside the program directory. Failed updates restore the previous application where possible; preserve backup directories and logs until resolved. Uninstall offers keep/delete personal data; pending reset locks remain. External recording directories, shared runtimes and drivers are not removed.

Clean offline Windows 10/11 installation and Portable on clean Windows remain untested, as no test systems are currently available. A COM adapter additionally needs a suitable installed Windows driver. FTDI is not bundled or automatically installed pending package-specific rights/signature review; existing drivers remain untouched.


The first Public Beta draft uses tag `v0.1.23` and the GitHub prerelease flag. The stable update channel does not offer it; enable beta/prerelease updates in Settings to receive beta offers. Draft releases are never offered.


German or English can be selected in the first-launch usage notice. Changing its language clears the checkbox. The acknowledged language is saved for the application; diagnostic/adapter preferences are retained.


### Application icon

The newly approved artwork is used for the application, windows, taskbar and shortcuts. Existing shortcuts targeting the same EXE inherit the icon when program files are replaced. If Windows caches the old icon, recreate the shortcut or unpin and repin the taskbar item. Current screenshots show the actual running SDS Doctor application with synthetic SIMULATION data.

Current view of the actual running application with the approved icon. Source: synthetic SIMULATION; no physical vehicle test.

![SDS Doctor 0.1.23 – EN – SIMULATION](images/en-icon-start.png)


The outer white icon corners are transparent, including the antialiased contour without a white fringe. The artwork is preserved. The PNG and all seven 32-bit ICO sizes include true alpha. The version remains 0.1.23.


## Rename and existing installations

[Migration from existing KradScan installations](EN-Migration.md). The stable install identity is retained; forced scope changes are refused. User data is not moved. Existing files are copied and SHA256-verified before transition; failures preserve originals and the previous installation. Normal application startup checks the backup too. A machine-wide fresh installer never processes the elevated account's personal profile; user data belongs to each later launching user.

Per-user uninstall offers explicit personal-data removal while retaining pending reset locks and migration backups. Machine-wide uninstall does not remove personal user profiles.

Fresh Setup default: `C:\Program Files\SDS Doctor` (administrator rights). Existing installs keep their scope/directory; Portable requires no elevation.

## Updated component terms, 31 December 2026

Setup and first normal startup display the complete Microsoft component terms and SmartScreen/privacy disclosures. New consent version `2026-12-31.1` requires renewed agreement even after an earlier notice was accepted. Without agreement normal startup is cancelled. This grants no diagnostic write permissions. LGPL rights for is7z remain intact; sources and original terms are in the `licenses` folder.
