# FAQ

**SDS Doctor 0.1.23 – public Beta.** Free compiled Windows application; application source stays private. [Release and checksums](https://github.com/Xbrrudi/SDS-Doctor/releases/tag/v0.1.23). Connect using a suitable **USB-KKL interface** or **Bluetooth through suitable ELM327/Veepeak adapters providing a Windows serial SPP/COM port**. This does not promise support for BLE-only devices without a serial port.

The catalog contains **84 ECU profiles**, not 84 physically tested motorcycles. Additional Windows 10/11 systems and motorcycles are part of public Beta testing. Automated checks, recordings, owner reports and untested definitions remain distinguished. No additional physical actuator permissions.

[Setup](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Setup-win-x64.exe) · [Portable](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Portable-win-x64.zip) · [SHA256](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SHA256SUMS.txt) · [Manual DE](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-DE.pdf) · [Manual EN](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-EN.pdf)

---

[Wiki](Home.md) · [Deutsch](DE-FAQ.md) · [Previous: Contributing](EN-Contributing.md) · [Next: Version history](EN-Version-history.md)

### Do I need Python or .NET on the diagnostic laptop?

Both Windows x64 editions include their .NET runtime and require no Python. The portable edition includes Fixed WebView2 for offline startup. Setup detects WebView2 Evergreen and, if necessary, installs the included Microsoft offline runtime. Preserve all package folders as described in Installation. The private development tree and older Python packages are different deliverables.

### Can I try SDS Doctor without a motorcycle?

Yes. Open a sample explicitly labelled as a simulation or a recording you are permitted to use. Playback sends no vehicle commands. Synthetic readings do not establish vehicle validation.

### Does “84 profiles” mean 84 completely tested motorcycles?

No. There are 84 exact ECU identities: one C90 idle core profile from the reference, four core profiles checked against recordings, and 79 static profiles. See [Supported motorcycles](EN-Supported-motorcycles.md) for the full list.

### Why are readings missing even though frames arrive?

Unknown or static live profiles do not receive guessed core readings. Invalid fields and unavailable sensors remain empty too. Check the actual ECU identity and validation status.

### Does a successful adapter test establish an ECU connection?

No. KKL tests opening the port; ELM checks adapter identity and a voltage response. Only valid ECU identification confirms an SDS connection. Start vehicle communication separately.

### Will it reconnect after an ignition cycle?

With automation enabled, loss triggers retries only on the last successfully used adapter, with a wait after failures. **Disconnect** cancels the cycle. Physical ignition-cycle validation of the C# version remains outstanding. Actuator tests never restart on reconnection.

### Does “No DTC response” mean there are no faults?

No. The state is unknown. Only a valid empty ECU response establishes that no faults were reported. Historical reports remain separately available.

### Can I clear all faults or control every actuator?

No. There is no general write access. Clearing and one PAIR workshop path are tightly restricted to C90 32920-10F1 and remain experimental. All other actuator definitions are for offline simulation. Displayed conditions are not a mechanical safety certification.

### Does a positive ACK prove movement or reset?

No. It confirms a protocol exchange. Physical action and reset need separate vehicle verification. An unresolved marker remains a lock after restarting and is additionally mirrored per user; updating or choosing a new capture folder does not unlock it. Do not delete it to bypass the lock.

### Why does the chart not show seconds?

Existing playback files do not establish verified original time intervals. The shared axis uses record numbers. Animation does not modify stored raw data.

### Can I keep using existing recordings?

SDS files, SDS Doctor ZIPs and `Telegramme.csv` are supported. Older captures without ECU context may need their matching `Ereignisse.csv`. Observe size limits and include exactly one frame file per ZIP. Adapter logs without frames cannot be played.

### Does closing automatically preserve the session?

Yes: on normal shutdown, the current live session containing frames is saved as a replayable `SDS-Auto-…` folder at the capture location. Fault history therefore survives updates and can be re-examined under **My recordings**. Old values are not restored as current ECU responses. Started manual recording additionally writes incrementally and remains useful for complete captures beginning before connection. The final archive requires normal shutdown and successful write access.

### Are diagnostic data automatically sent to GitHub?

No. Exports and recordings stay local. Creating an issue is voluntary. Do not publicly attach private original recordings; agree on a confidential handover first if needed. Only explicitly approved and reviewed material is shared publicly.

### Is SDS Doctor an official Suzuki tool or a freely licensed manufacturer database?

No official manufacturer approval is claimed. SDS Doctor is free of charge and closed source; its source remains private. Free-of-charge availability is not an open-source release. See [Copyright and licensing](EN-Copyright-and-licensing.md).


### How does the new update check work?

It is integrated locally; the complete local software run and automated HTTP/SHA256 and DE/EN GUI checks have passed. The 0.1.23 presentation changes are assessed separately; publication has still not been approved. The asynchronous startup check runs at most once within 24 hours; **Settings** offers manual checking and an automatic-check toggle. Beta/prerelease versions are optional. You can switch between stable and beta during a check; its result follows the channel selected when the check finishes. A badge appears beside the version display, versions are compared using SemVer, and original release notes retain their published language.

### Why can I not use an update during playback?

Checking and downloading may run alongside diagnostics. Using/installing remains blocked by any loaded diagnostic or playback session, recording, reconnection, transport task, simulation or workshop test. Save data, close the session and end active operations normally. Paused or completed playback is still a loaded session.

### Is installation automatic after downloading?

No. Downloads come only from official public SDS Doctor release assets or approved GitHub CDN redirects. Only after successful `SHA256SUMS` verification and further explicit confirmation does setup start interactively, or the portable option open Explorer. After closing the application normally, you must extract portable files manually into their own folder.

### What do Skip and Remind me tomorrow do?

Skipping applies to that version until a manual check or a newer version. Remind me tomorrow postpones the notice until tomorrow and may replace an earlier skip choice for the same version. Choices are stored locally in `%LOCALAPPDATA%\KradScan\update-settings.json`. No vehicle data or telemetry is sent to the update provider; existing captures, adapter settings and reset locks are retained.

---

[Wiki](Home.md) · [Deutsch](DE-FAQ.md) · [Previous: Contributing](EN-Contributing.md) · [Next: Version history](EN-Version-history.md)

### How do I change the display size?

Choose **Compact – default**, **Normal** or **Large** under **Settings → Appearance**. Fonts, spacing, cards and controls update immediately; the selection survives restart. An active diagnostic session is not reconnected. Chart heights and raw data remain unchanged.

### Why does navigation scroll in a small window?

Navigation scrolls separately only when all entries cannot fit in the remaining height. Copyright and support links remain visible at the bottom. The main content has one vertical scrolling area; wide tables may scroll horizontally.

### Display sizes compared

Actual captures of running version 0.1.23. WebView2 image area: 1264 × 821 pixels. Source: synthetic offline test workspace; no connected vehicle.

![Compact](images/en-appearance-compact.png)

![Normal](images/en-appearance-normal.png)

![Large](images/en-appearance-large.png)


## Public Beta: workshop test mode

Settings → Workshop test mode → Enable workshop test mode. Read the warning and explicitly select its checkbox; only then can Enable test mode be selected. Disabled by default. Acknowledgement applies to the current connection only and expires after restart, connection loss or a new connection. It is never persisted. Disabling an active test still follows the existing cancellation/reset path.

Actuator tests remains visible offline. Simulation is independent of workshop mode. This mode grants no additional physical commands: only the existing C90 PAIR profile for exact ECU 32920-10F1 remains eligible, together with fresh live safety data, a stationary motorcycle, engine off, neutral, the time limit and automatic monitoring. All 398 mappings remain; other actions are simulation.

The owner reports a physical PAIR test on his 2007 Suzuki Intruder C90: audible valve operation and captured response telegrams. This is owner-reported evidence, not independent repeat vehicle validation of this Beta. A positive ACK is not independently verified mechanical reset. Unconfirmed reset is logged persistently and blocks further physical tests after restart and reconnection. Do not remove lock files to bypass this protection.

### Why is P0135 not mapped to C45?

There is no supporting evidence for that mapping, so the C45 candidate was removed from P0135. P0135 (oxygen sensor heater) retains C44. P0130 (oxygen sensor circuit) retains the model-dependent C44/C45 candidates. The specific ECU remains decisive; candidates are not blanket vehicle confirmations.

### Why must I agree again after updating?

Component terms and Microsoft SmartScreen disclosures have been completed. An earlier acknowledgement does not automatically cover the new text. Consent is separate from workshop permission. See [Licensing](EN-Copyright-and-licensing.md).
