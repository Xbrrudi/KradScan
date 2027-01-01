# Recordings

**SDS Doctor 0.1.23 – public Beta.** Free compiled Windows application; application source stays private. [Release and checksums](https://github.com/Xbrrudi/SDS-Doctor/releases/tag/v0.1.23). Connect using a suitable **USB-KKL interface** or **Bluetooth through suitable ELM327/Veepeak adapters providing a Windows serial SPP/COM port**. This does not promise support for BLE-only devices without a serial port.

The catalog contains **84 ECU profiles**, not 84 physically tested motorcycles. Additional Windows 10/11 systems and motorcycles are part of public Beta testing. Automated checks, recordings, owner reports and untested definitions remain distinguished. No additional physical actuator permissions.

[Setup](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Setup-win-x64.exe) · [Portable](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Portable-win-x64.zip) · [SHA256](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SHA256SUMS.txt) · [Manual DE](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-DE.pdf) · [Manual EN](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-EN.pdf)

---

[Wiki](Home.md) · [Deutsch](DE-Aufzeichnungen.md) · [Previous: Actuator tests](EN-Actuator-tests.md) · [Next: Troubleshooting](EN-Troubleshooting.md)

## Creating a live recording

Under **Recordings → Live recording to disk**, choose **Start recording** before testing an adapter or connecting. The header indicates an active recording. After diagnostics, select **Stop recording** and inspect the displayed location.

Each start creates a new `SDS-…` folder. In the portable edition it resides in `KradScan-Logs` beside the program folder; in the installed edition it resides under `%LOCALAPPDATA%\KradScan\Recordings`. **Recordings** shows the actual capture location. Recording continues across page changes, disconnects and reconnects until stopped explicitly or during normal application shutdown. One recording may contain several diagnostic segments. An unsuccessful connection attempt is useful evidence too.

| File | Contents |
|---|---|
| `Ereignisse.csv` | Start/stop, status, connection attempts and errors |
| `Adapterprotokoll.txt` | Raw adapter dialogue, including initialization |
| `Telegramme.csv` | Captured frames with direction and the ECU context known at the time |
| `Messwerte.csv` | Decoded readings with units, raw values and mapping evidence |
| `Fehler.csv` | DTC responses actually received |
| `Freeze-Frames.jsonl` | Received snapshots, including raw data |

Files are written and synchronized incrementally. A sudden power loss can still lose data not yet durably stored. A storage error stops recording and is displayed; incremental recording is then incomplete. Check for an error message after starting.

## Automatic safeguards

On **normal shutdown**, the current live session containing received frames is additionally saved automatically as a fully replayable `SDS-Auto-…` capture directory inside the recording folder. It contains raw frames, measurements, fault history, freeze frames and the available adapter dialogue. These folders survive updates and can be reopened through **My recordings**. Playback reconstructs saved history; it does not restore old values as new ECU responses or as a current vehicle connection.

This final archive does not replace starting incremental recording before connecting. It requires a writable recording location and normal application shutdown; it is not promised after a crash or power loss. Offline playback is not saved as a new live capture. C90 workshop mode still creates its journal automatically; before an eligible C90 clear request, the diagnostic archive and required live recording are created or checked.

## Exporting diagnostics

**Export** creates a ZIP of session data containing frames, measurements, fault history, a freeze-frame overview and freeze-frame readings. Live sessions also include the adapter log. Export deletes neither ECU data nor local files. It can be useful after a failed connection if an adapter dialogue was captured.

An export captures the state at export time. Incremental recording is preferable for a full live capture; start it before connecting if possible. Stop and export before deliberately changing sessions if you need to preserve the diagnosis.

## Playing existing recordings

**My recordings** lists saved capture folders, including `SDS-Auto-…`, even after restarting.

Existing captures in the previous recording locations configured for the current user are discovered read-only in **My recordings**. Their original folders and files are neither changed nor moved. New installed-edition captures continue to be created under `%LOCALAPPDATA%\KradScan\Recordings`. Include the actual displayed capture location and any legacy folder when making a backup.

 An active recording cannot simultaneously be opened as a saved capture. **Select file** also accepts:

- Original `.SDS` files: complete 65-byte records, up to 5 MiB.
- A standalone `Telegramme.csv` from a SDS Doctor capture or export.
- A SDS Doctor diagnostic ZIP or ZIP with exactly one `Telegramme.csv`, up to 32 MiB and 60000 frames.

ZIPs are not extracted as arbitrary files to disk. An adapter log without frames is not a playback format. Playback **decodes the saved raw frames again** rather than trusting exported measurement columns, and sends no vehicle commands.

New frame files retain the ECU context known at the time. Older captures without an identity response or ECU column may need the matching `Ereignisse.csv`. Keep the original folder together or provide it as the original complete ZIP; the ECU is never guessed. A recorded session boundary clears previous ECU context.

Controls include Play/Pause, Single step, Restart and Process all. Speed and animation follow record numbers rather than verified original time intervals. The final playback values are recorded data, not current vehicle readings. The in-memory live session is limited to 30000 frames and the adapter log to 4 MiB; a full disk recording is distinct from these buffers.

---

[Wiki](Home.md) · [Deutsch](DE-Aufzeichnungen.md) · [Previous: Actuator tests](EN-Actuator-tests.md) · [Next: Troubleshooting](EN-Troubleshooting.md)

## Development status 0.1.23 (not yet accepted)
The local vehicle database and recording rules are being integrated. Multiple vehicles may share the same ECU identifier. Select the correct vehicle before diagnosis. Thresholds apply only to measurements actually supplied; missing values cannot trigger a threshold. Rules create recordings only, never actuator commands. Pre-trigger buffering is bounded by time and memory; storage or queue failures are shown. Existing manual recording remains separately available. Full acceptance testing is pending.

Full session buffers are archived in the background without reopening the adapter. Write failures are shown, and the failed buffer also remains in memory. On exit, retry saving or choose a different backup folder. **Exit without saving** explicitly discards unsaved data. This does not guarantee survival of power loss: save before forcibly terminating the process.

Existing CSV columns and raw telegrams remain compatible. Additional `DisplayName`/`DisplayUnit` and description fields contain translated presentation text. Reimporting the same file into the same vehicle history does not create another entry. Missing recording timestamps remain unknown; import dates are not presented as fault occurrence times. Optional metadata preserves recorded actuator events for playback and comparison.


Previous recording locations are stored per user in `legacy-recording-roots.json`; development directories are not hard-coded in the application. The existing neighbouring recording directory remains readable automatically. Unmounted local drives remain configured. Updates preserve this list; uninstall does not delete external recordings.

After successful archiving and inclusion in vehicle history, the previous session no longer needs to remain in memory permanently. Saved files and full playback remain available. On a write failure, the complete unsaved buffer remains retained until successful recovery; do not bypass the error display or recovery.
