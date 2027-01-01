# Version history

**SDS Doctor 0.1.23 – public Beta.** Free compiled Windows application; application source stays private. [Release and checksums](https://github.com/Xbrrudi/SDS-Doctor/releases/tag/v0.1.23). Connect using a suitable **USB-KKL interface** or **Bluetooth through suitable ELM327/Veepeak adapters providing a Windows serial SPP/COM port**. This does not promise support for BLE-only devices without a serial port.

The catalog contains **84 ECU profiles**, not 84 physically tested motorcycles. Additional Windows 10/11 systems and motorcycles are part of public Beta testing. Automated checks, recordings, owner reports and untested definitions remain distinguished. No additional physical actuator permissions.

[Setup](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Setup-win-x64.exe) · [Portable](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Portable-win-x64.zip) · [SHA256](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SHA256SUMS.txt) · [Manual DE](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-DE.pdf) · [Manual EN](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-EN.pdf)

---

[Wiki](Home.md) · [Deutsch](DE-Versionshistorie.md) · [Previous: FAQ](EN-FAQ.md) · [Next: Copyright and licensing](EN-Copyright-and-licensing.md)

This overview describes user-facing changes. Earlier entries come from existing project documentation; they are not new vehicle validation of the C# port. SDS Doctor is distributed free of charge as a closed-source application. Version 0.1.21 is initially a local development and acceptance build, not a published GitHub release.

| Version | User-facing change |
|---|---|
| 0.1.21 · local acceptance build | Free-of-charge closed-source C# port using .NET 10 LTS and WebView2; Windows x64 portable package and bilingual setup. DE/EN selection, automatic live-session archiving, older-recording discovery and persistent reset locks. Newly integrated locally: public update checking with a 24-hour startup interval, manual checks, optional prereleases, SemVer, original release notes, package recommendation and SHA256SUMS verification. Fixed: switching stable/beta channels during a paginated check could lose an update offer. Selection now uses the channel active at completion; both switch directions have automated coverage. No automatic installation; further confirmation and full diagnostic-operation blocks apply. The complete local software run, HTTP/SHA256/DE/EN GUI checks and 32 setup-host checks have passed. Update checks use synthetic offers/test files; no actually published update was installed. The corrected updater build passed its two-hour simulation, including update-check offline errors and language changes during diagnostics. Final release approval remains open; no new vehicle approval or publication. |
| 0.1.20 | Separate runtime catalog with all 84 ECU profiles; technical mappings and write restrictions retained. Synthetic public samples separated from private regression data. |
| 0.1.19 | German/English, persistent language choice, copyright/project links and voluntary log sharing; restricted experimental C90 clearing with pre-clear archive and follow-up query. |
| 0.1.18 | Separate experimental C90 PAIR workshop mode with manual confirmation, short target duration, reset attempt, durable journal and lock on an unconfirmed outcome. |
| 0.1.17 | Profile-specific condition monitoring and simulated reset logic for condition, data and connection loss. |
| 0.1.16 | Actuator catalog and offline simulation with selectable response/failure scenarios; no generic physical actuator permission. |
| 0.1.15 | Reconnection after unintended loss using the same saved adapter, separate diagnostic segments and retained fault history. |
| 0.1.14 | Per-user last successful adapter settings and optional automatic connection. |
| 0.1.13 | ECU context retained in frame captures; actual identity response preserved when recording starts after connection. |
| 0.1.12 | Separate experimental C90 DTC read variant; missing/invalid responses stop further attempts for that session. |
| 0.1.11 | Selected C90 core readings based on a real idle capture: oil temperature and neutral; road/gear validation outstanding. |
| 0.1.10 | Fault groups by ECU/session/code, status variants and matching freeze-frame links. |
| 0.1.9 | Comparison of up to six measurement charts, observed minima/maxima and enlarged single-chart view. |
| 0.1.8 | Reopen saved personal captures; frame CSV and legacy KradScan ZIP import; portable build preparation for the then-current Python application. |
| 0.1.7 | Incremental manual live recording to disk, including adapter dialogue and failed connection attempts. |
| 0.1.6 | Fixed COM-port refresh on initial page opening. |
| 0.1.5 | Complete Windows COM list and registry fallback without unverified FTDI permission. |
| 0.1.4 | Automatic hotplug-aware port refresh with valid selections retained. |
| 0.1.3 | Read-only SDS live communication through KKL and ELM327, explicit freeze-frame requests and exported adapter log. |
| 0.1.2 | Continuous measurement trends in Overview and Live data, with a moving 350-record window, stable scaling and animation between playback steps. |
| 0.1.1 | Former KradScan name and full web interface with subpages, filters and export. |
| 0.1.0 | First standalone diagnostic application with offline playback, profile identification, measurements, faults, freeze frames and CSV export. |

Changes to operation, profiles, safety conditions or package requirements are documented in both wiki languages alongside the functional change. A software change does not automatically raise a motorcycle's validation status.

## Publication model

The public [SDS Doctor project](https://github.com/Xbrrudi/SDS-Doctor) contains only explicitly approved finished packages and user information. Development, including source code, tests, internal documentation and build automation, remains private. GitHub Actions belong exclusively in the private development repository. Individually approved release files may be prepared as a draft after testing; publication requires final user approval. A passed test or a prepared wiki page does not trigger publication.

---

[Wiki](Home.md) · [Deutsch](DE-Versionshistorie.md) · [Previous: FAQ](EN-FAQ.md) · [Next: Copyright and licensing](EN-Copyright-and-licensing.md)

## 0.1.23 – local acceptance candidate

One central content scroll area, compact default appearance, three immediate persistent display sizes and responsive pages/dialogs. Existing diagnostic features, profiles and safety permissions remain unchanged. Not publicly released.


## 0.1.23 – Public Beta (draft), 30 December 2026

- Immediately switch between Compact, Normal and Large. One content scroller, fixed navigation and status bars.
- Explicit workshop-mode acknowledgement for each connection, revoked after restart or connection loss. Existing C90 PAIR guards, monitoring and reset locks remain; no further physical actuator actions.
- Versioned first-launch usage notice, including Portable, Setup and Settings, in German and English.
- Offline installer with visible phases, measured extraction/copy progress, animated startup checks, accessible logs and recovery after failure. Self-contained .NET, Fixed WebView2 and the complete Evergreen standalone installer included.
- All 84 profiles and 398 actuator mappings retained. No telemetry or automatic vehicle-data upload. Six prepared bilingual feedback templates.
- Clean offline Windows 10/11, practical Beta vehicle acceptance and outstanding rights review remain separate requirements. Unpublished prerelease draft only; publication requires owner approval.



### Application icon

The newly approved artwork is used for the application, windows, taskbar and shortcuts. Existing shortcuts targeting the same EXE inherit the icon when program files are replaced. If Windows caches the old icon, recreate the shortcut or unpin and repin the taskbar item. Current screenshots show the actual running SDS Doctor application with synthetic SIMULATION data.


The outer white icon corners are transparent, including the antialiased contour without a white fringe. The artwork is preserved. The PNG and all seven 32-bit ICO sizes include true alpha. The version remains 0.1.23.


## 0.1.23 - Renamed to SDS Doctor

Product, EXE, installer, Portable, update destination and documentation have been consistently renamed. The version remains unchanged before the first public approval. The approved transparent artwork is byte-identical. Install identity, user-data locations, recording formats and safety limits remain compatible; transition creates a verified copy-only backup. All current application images were captured again from the renamed application. New offline manuals contain the complete Wiki content. Physical vehicle and clean Windows offline acceptance remain technical tasks. The completed 31 December 2026 rights/licence assessment is documented below.

## 0.1.23 – DTC correction (31.12.2026)

DTC correction, 31 December 2026: the unsupported P0135 → C45 candidate mapping was removed. P0135 → C44 and the model-dependent P0130 → C44/C45 candidates are retained. P0135 identifies the oxygen sensor heater circuit, bank 1 sensor 1; P0130 identifies the corresponding sensor circuit. Generic C-code candidates do not replace confirmation for the specific ECU.

## 0.1.23 – Rights review completed (31.12.2026)

The rights and licence review dated 31 December 2026 considers publication of the reviewed technical profile/DTC data and listed components with the added licence material reasonable. Inno Setup 6.7.4 permits commercial use. Microsoft WebView2 terms and SmartScreen/privacy disclosures are included in the package and consent; complete Inno-adapted is7z sources accompany the distribution. Name searches found no identical SDS Doctor result; earlier SDS marks create residual trademark risk. No worldwide trademark clearance or binding legal guarantee is claimed.
