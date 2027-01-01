# Actuator tests

**SDS Doctor 0.1.23 – public Beta.** Free compiled Windows application; application source stays private. [Release and checksums](https://github.com/Xbrrudi/SDS-Doctor/releases/tag/v0.1.23). Connect using a suitable **USB-KKL interface** or **Bluetooth through suitable ELM327/Veepeak adapters providing a Windows serial SPP/COM port**. This does not promise support for BLE-only devices without a serial port.

The catalog contains **84 ECU profiles**, not 84 physically tested motorcycles. Additional Windows 10/11 systems and motorcycles are part of public Beta testing. Automated checks, recordings, owner reports and untested definitions remain distinguished. No additional physical actuator permissions.

[Setup](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Setup-win-x64.exe) · [Portable](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Portable-win-x64.zip) · [SHA256](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SHA256SUMS.txt) · [Manual DE](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-DE.pdf) · [Manual EN](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-EN.pdf)

---

[Wiki](Home.md) · [Deutsch](DE-Stellgliedtests.md) · [Previous: Freeze frames](EN-Freeze-frames.md) · [Next: Recordings](EN-Recordings.md)

## Simulation and the physical workshop path

**Actuator tests** contains two separate areas. The catalog provides **offline simulation** of profile-specific functions. A single **experimental physical C90 PAIR test** exists separately. A passing catalog condition check does not unlock additional physical actuator functions.

The catalog contains 104 definitions, 1548 parameter options and 398 ECU assignments across 82 of the 84 profiles. Two profiles have no actuator definition. General catalog definitions do not claim physical validation. Some reset values are merely static candidates; they are not confirmed runtime settings or movement values.

## Running an offline simulation

1. Disconnect the vehicle and cancel pending reconnection attempts.
2. Select an ECU profile and actuator.
3. Choose a parameter and **Simulated ECU response**.
4. Select **Start simulation** and inspect the condition display and simulation log.
5. Use **Stop simulation** to finish early, or wait for the synthetic five-second limit.

Scenarios include ACK, rejection, timeout, unmet conditions, missing/rejected reset responses, condition loss, data loss and connection loss. Simulation uses synthetic data and has no access to the vehicle transport. Its results are not presented as vehicle logs. A simulated ACK provides no evidence of real movement.

Conditions are checked before starting and continuously in the background. Missing, invalid or at least three-second-old live condition data does not pass. Playback may illustrate conditions but cannot authorize physical writes. Stop, limit violation, data loss, page/session changes and expiry follow the intended reset path. Simulated connection loss does not invent a reset that could not be transmitted.

## Experimental C90 PAIR workshop mode

This fixed test is restricted to the **exact live identity 32920-10F1**, connected through KKL or Veepeak/ELM327. Starting requires fresh complete live data with engine-off and gear-zero raw values, personal confirmation of workshop conditions, and a separate manual start. A raw value does not replace personally checking neutral and the vehicle's safe condition. Follow the vehicle-specific workshop instructions.

The target duration is **one second from the activation attempt**; actual duration and the reset attempt depend on the operating system, serial communication and ECU. There is no independent hardware watchdog. The serial worker attempts reset on expiry, **STOP / reset**, condition loss, communication errors and normal shutdown. Leaving the page requests a stop. Reconnection never activates the test again.

A durable journal and lock marker are created before activation. The journal resides in `Werkstatt-…/Stellgliedtest.jsonl` beneath the displayed recording location (portable: `KradScan-Logs` beside the program; installed: `%LOCALAPPDATA%\KradScan\Recordings`). A positive ACK confirms only the protocol exchange, **not mechanical reset**. If activation/reset confirmation is ambiguous or logging fails, `Werkstatt-Rueckstellung-offen.json` remains as a persistent lock after restarting. Further activations remain blocked.

The unresolved-reset lock is additionally mirrored per user at `%LOCALAPPDATA%\KradScan\Werkstatt-Rueckstellung-offen.json`. Existing markers in older log folders are conservatively detected and carried over. Updating, selecting a different recording folder or reinstalling does not automatically unlock the test. Original markers and captures are not removed on the assumption that the issue is resolved.

## If reset remains unconfirmed

Do not start further tests or delete the marker as a shortcut to permission. Preserve the journal, secure the motorcycle according to its workshop manual, and have its condition checked professionally on site. Physical connection loss makes reset impossible to guarantee. Do not deliberately disconnect wiring during an active test.

**Physical PAIR behaviour, mechanical reset, genuine C90 responses and the ECU watchdog have not been validated.** Existing workshop-path checks used simulated serial responses. They do not provide new vehicle approval for the C# port.

## Screenshot

![Actuator page without physical permission](images/en-stellglieder.png)

*Actuator page of the running C# application SDS Doctor 0.1.23, English: WebView2 CapturePreview from the production WinForms MainWindow using Fixed WebView2 159.0.4402.78. The loaded source is “SIMULATION - GSX-R750 K9 - APS Fehler.SDS”. The catalog is for simulation; physical C90 workshop permission remains blocked in this playback session. No real actuator test.*

---

[Wiki](Home.md) · [Deutsch](DE-Stellgliedtests.md) · [Previous: Freeze frames](EN-Freeze-frames.md) · [Next: Recordings](EN-Recordings.md)


## Public Beta: workshop test mode

Settings → Workshop test mode → Enable workshop test mode. Read the warning and explicitly select its checkbox; only then can Enable test mode be selected. Disabled by default. Acknowledgement applies to the current connection only and expires after restart, connection loss or a new connection. It is never persisted. Disabling an active test still follows the existing cancellation/reset path.

Actuator tests remains visible offline. Simulation is independent of workshop mode. This mode grants no additional physical commands: only the existing C90 PAIR profile for exact ECU 32920-10F1 remains eligible, together with fresh live safety data, a stationary motorcycle, engine off, neutral, the time limit and automatic monitoring. All 398 mappings remain; other actions are simulation.

The owner reports a physical PAIR test on his 2007 Suzuki Intruder C90: audible valve operation and captured response telegrams. This is owner-reported evidence, not independent repeat vehicle validation of this Beta. A positive ACK is not independently verified mechanical reset. Unconfirmed reset is logged persistently and blocks further physical tests after restart and reconnection. Do not remove lock files to bypass this protection.


![Public Beta · actual offline view, Normal](images/en-workshop-warning.png)
