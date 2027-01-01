# Migration to SDS Doctor 0.1.23

**SDS Doctor 0.1.23 – public Beta.** Free compiled Windows application; application source stays private. [Release and checksums](https://github.com/Xbrrudi/SDS-Doctor/releases/tag/v0.1.23). Connect using a suitable **USB-KKL interface** or **Bluetooth through suitable ELM327/Veepeak adapters providing a Windows serial SPP/COM port**. This does not promise support for BLE-only devices without a serial port.

The catalog contains **84 ECU profiles**, not 84 physically tested motorcycles. Additional Windows 10/11 systems and motorcycles are part of public Beta testing. Automated checks, recordings, owner reports and untested definitions remain distinguished. No additional physical actuator permissions.

[Setup](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Setup-win-x64.exe) · [Portable](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Portable-win-x64.zip) · [SHA256](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SHA256SUMS.txt) · [Manual DE](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-DE.pdf) · [Manual EN](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-EN.pdf)

---

[Wiki](Home.md) · [Deutsch](DE-Migration.md) · [Installation](EN-Installation.md)

The former development name KradScan is replaced by SDS Doctor. The version remains 0.1.23. After approval, use only `SDS-Doctor-0.1.23-Setup-win-x64.exe` or the fully extracted `SDS-Doctor-0.1.23-Portable-win-x64.zip` containing `SDSDoctor.exe`, and check SHA256SUMS.txt.

## Back up and stop first

End diagnostics, recording and actuator tests correctly. Resolve pending reset conditions; never delete safety locks. Close the older application. Keep existing backups and external recording folders. The application's additional verified snapshot does not replace your own backup.

## Upgrade an installed application

The installer retains the existing Inno AppId. It detects the previous installation, retains its install scope and normally its directory, and replaces program files only after successful offline startup verification. Do not force a scope change with `/ALLUSERS` or `/CURRENTUSER`; a registered installation in the opposite scope is safely refused. Fresh installs default to `C:\Program Files\SDS Doctor`; Portable needs no administrator rights.

Verified existing desktop/Start menu shortcuts are migrated to SDS Doctor after success. Unrelated shortcuts are not broadly deleted. No independent duplicate uninstall registration is created. Rollback preserves the previous program files and registration.

## Existing data stays compatible

The established per-user locations are deliberately retained: `%LOCALAPPDATA%\KradScan`, existing neighbouring `KradScan-Logs` folders and explicitly configured external recording folders. These old names are stable compatibility identities. Vehicles, history, rules, faults, preferences, COM-port/adapter selection, language, display settings, updates, backups and pending reset locks are not moved or converted to a new format. CSV columns, ZIP contents, ECU identifiers and raw data remain readable unchanged.

The first transition creates a copy-only SHA256-verified snapshot outside the data root under `%LOCALAPPDATA%\SDSDoctor-MigrationBackups\before-SDSDoctor-...`. It includes personal data and safety markers. Disposable WebView2 cache is excluded; actual preferences are stored separately as JSON. A valid snapshot contains `backup-complete.json`; `sdsdoctor-brand-state.json` records completion and avoids unnecessary repeat copies. Locked databases, source changes during copying, damaged records, reparse links or copy errors abort the transition. A partial backup directory is not a valid snapshot.

On failure, do not delete originals, transition records or reset locks. Close older programs, check free space/access rights and preserve the log and partial backup. Original data stays in place and the existing installation is retained or restored. Successful retry is supported. Personal backups remain after uninstall.

## Portable and updates

Always fully extract Portable into its own directory. An older shortcut targeting another EXE path must be updated to `SDSDoctor.exe`. If Windows caches the old icon, recreate the shortcut or unpin/repin it; no system-wide icon-cache deletion is required.

The renamed application checks only published releases from `Xbrrudi/SDS-Doctor`; drafts are not updates. Existing clients are not redirected into unreviewed packages: the verified new installer is the intended migration route. Beta selection, skipped versions, reminders and checksum verification remain effective.

## Evidence

Automated copy/failure/retry/reset-lock tests are distinguished from actual installer upgrades. Clean Windows 10/11 offline systems and new physical vehicle tests remain open unless explicit actual results say otherwise. Renaming never grants additional physical actuator permissions.
