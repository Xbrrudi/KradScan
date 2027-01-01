# Supported motorcycles

**SDS Doctor 0.1.23 – public Beta.** Free compiled Windows application; application source stays private. [Release and checksums](https://github.com/Xbrrudi/SDS-Doctor/releases/tag/v0.1.23). Connect using a suitable **USB-KKL interface** or **Bluetooth through suitable ELM327/Veepeak adapters providing a Windows serial SPP/COM port**. This does not promise support for BLE-only devices without a serial port.

The catalog contains **84 ECU profiles**, not 84 physically tested motorcycles. Additional Windows 10/11 systems and motorcycles are part of public Beta testing. Automated checks, recordings, owner reports and untested definitions remain distinguished. No additional physical actuator permissions.

[Setup](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Setup-win-x64.exe) · [Portable](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Portable-win-x64.zip) · [SHA256](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SHA256SUMS.txt) · [Manual DE](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-DE.pdf) · [Manual EN](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-EN.pdf)

---

[Wiki](Home.md) · [Deutsch](DE-Unterstuetzte-Motorraeder.md) · [Previous: Getting started](EN-Getting-started.md) · [Next: Diagnostic adapters](EN-Diagnostic-adapters.md)

## Exact ECU identity rather than a model guess

SDS Doctor contains 84 ECU profiles for Suzuki SDS / K-Line. The application matches the **ECU identity actually received** exactly. This is a profile inventory, not blanket vehicle approval. An unknown identity does not select a similar profile. The catalog does not provide confirmed model names for 79 static profiles; this list deliberately avoids inventing model or model-year associations.

| Level | Count | Evidence and limits |
|---|---:|---|
| Vehicle core profile | 1 | C90 idle recording in the reference version; no complete functional or road validation of the C# version |
| Recording core profile | 4 | Core measurements checked against supplied SDS recordings; no independent physical vehicle test |
| Static profile | 79 | Technical definitions exist; decoded live operation has not been confirmed |

These levels describe decoder evidence, rather than every diagnostic function. Fault access, freeze frames, adapter communication and write functions require their own confirmation. Successful synthetic examples do not raise a vehicle's validation status.

## C90 specifics

For the **Suzuki Intruder C90 (2007), ECU 32920-10F1**, selected core readings are available from an actual idle capture. Temperature is displayed as **oil temperature**. Neutral was checked at idle. Gear mapping for gears 1–5 has not been verified while riding. This profile does not promise an SDS vehicle-speed signal. C90 fault-memory access, clearing and the PAIR workshop path remain experimental; the idle capture does not physically validate them.


Owner recordings from 28 December 2026 include gears 1/2, matching neutral states and two PAIR acknowledgment sequences; the owner reported audible switching. This is recording/owner evidence for the earlier build, not new physical acceptance of 0.1.23. Road calibration, mechanical reset and every individual function still require separate testing.

## Complete profile inventory

This table reproduces only ECU identities, model labels and validation levels from the runtime catalog. It contains no manufacturer files or internal protocol analyses.

| ECU | Model in catalog | Validation status |
|---|---|---|
| 32910-10G0 | Not confirmed | Static: no vehicle/recording validation |
| 32910-31H0 | Not confirmed | Static: no vehicle/recording validation |
| 32920-01H0 | Not confirmed | Static: no vehicle/recording validation |
| 32920-01H1 | Not confirmed | Static: no vehicle/recording validation |
| 32920-01HR | Not confirmed | Static: no vehicle/recording validation |
| 32920-03H0 | Not confirmed | Static: no vehicle/recording validation |
| 32920-05H0 | Not confirmed | Static: no vehicle/recording validation |
| 32920-05H3 | Not confirmed | Static: no vehicle/recording validation |
| 32920-06G4 | Not confirmed | Static: no vehicle/recording validation |
| 32920-06G5 | Not confirmed | Static: no vehicle/recording validation |
| 32920-06H1 | Not confirmed | Static: no vehicle/recording validation |
| 32920-06H4 | Not confirmed | Static: no vehicle/recording validation |
| 32920-10F0 | Not confirmed | Static: no vehicle/recording validation |
| 32920-10F1 | Suzuki Intruder C90 (2007) | Vehicle: idle core readings only, reference version; PAIR audible + ACK: owner report; new Beta acceptance open |
| 32920-10G0 | Not confirmed | Static: no vehicle/recording validation |
| 32920-10G1 | Not confirmed | Static: no vehicle/recording validation |
| 32920-10GA | Not confirmed | Static: no vehicle/recording validation |
| 32920-10GB | Not confirmed | Static: no vehicle/recording validation |
| 32920-10GG | Not confirmed | Static: no vehicle/recording validation |
| 32920-10GK | Not confirmed | Static: no vehicle/recording validation |
| 32920-11H0 | Not confirmed | Static: no vehicle/recording validation |
| 32920-12F0 | Not confirmed | Static: no vehicle/recording validation |
| 32920-12H0 | Not confirmed | Static: no vehicle/recording validation |
| 32920-12HA | Not confirmed | Static: no vehicle/recording validation |
| 32920-13G0 | Not confirmed | Static: no vehicle/recording validation |
| 32920-13G1 | Not confirmed | Static: no vehicle/recording validation |
| 32920-14G0 | Not confirmed | Static: no vehicle/recording validation |
| 32920-15G0 | Not confirmed | Static: no vehicle/recording validation |
| 32920-15H0 | GSX-1300R K8 | Recording: core readings checked |
| 32920-15H2 | Not confirmed | Static: no vehicle/recording validation |
| 32920-16G0 | Not confirmed | Static: no vehicle/recording validation |
| 32920-16G1 | Not confirmed | Static: no vehicle/recording validation |
| 32920-16GD | Not confirmed | Static: no vehicle/recording validation |
| 32920-16GE | Not confirmed | Static: no vehicle/recording validation |
| 32920-16H0 | Not confirmed | Static: no vehicle/recording validation |
| 32920-17G0 | Not confirmed | Static: no vehicle/recording validation |
| 32920-18G0 | Not confirmed | Static: no vehicle/recording validation |
| 32920-18H0 | GSF-650S K9 | Recording: core readings checked |
| 32920-18H2 | Not confirmed | Static: no vehicle/recording validation |
| 32920-18H3 | Not confirmed | Static: no vehicle/recording validation |
| 32920-20H0 | Not confirmed | Static: no vehicle/recording validation |
| 32920-21H0 | GSX-R1000 K7 | Recording: core readings checked |
| 32920-21H2 | Not confirmed | Static: no vehicle/recording validation |
| 32920-21HR | Not confirmed | Static: no vehicle/recording validation |
| 32920-22H0 | Not confirmed | Static: no vehicle/recording validation |
| 32920-22H2 | Not confirmed | Static: no vehicle/recording validation |
| 32920-23H0 | Not confirmed | Static: no vehicle/recording validation |
| 32920-23H2 | Not confirmed | Static: no vehicle/recording validation |
| 32920-26G0 | Not confirmed | Static: no vehicle/recording validation |
| 32920-26G1 | Not confirmed | Static: no vehicle/recording validation |
| 32920-27G0 | Not confirmed | Static: no vehicle/recording validation |
| 32920-27GA | Not confirmed | Static: no vehicle/recording validation |
| 32920-27GC | Not confirmed | Static: no vehicle/recording validation |
| 32920-28H0 | Not confirmed | Static: no vehicle/recording validation |
| 32920-29G0 | Not confirmed | Static: no vehicle/recording validation |
| 32920-31G0 | Not confirmed | Static: no vehicle/recording validation |
| 32920-31H0 | Not confirmed | Static: no vehicle/recording validation |
| 32920-33H0 | Not confirmed | Static: no vehicle/recording validation |
| 32920-37H0 | GSX-R750 K9 | Recording: core readings checked |
| 32920-37H2 | Not confirmed | Static: no vehicle/recording validation |
| 32920-37HR | Not confirmed | Static: no vehicle/recording validation |
| 32920-39H0 | Not confirmed | Static: no vehicle/recording validation |
| 32920-40H0 | Not confirmed | Static: no vehicle/recording validation |
| 32920-40H1 | Not confirmed | Static: no vehicle/recording validation |
| 32920-40H2 | Not confirmed | Static: no vehicle/recording validation |
| 32920-41F0 | Not confirmed | Static: no vehicle/recording validation |
| 32920-41F1 | Not confirmed | Static: no vehicle/recording validation |
| 32920-41FA | Not confirmed | Static: no vehicle/recording validation |
| 32920-41FB | Not confirmed | Static: no vehicle/recording validation |
| 32920-41FC | Not confirmed | Static: no vehicle/recording validation |
| 32920-41G0 | Not confirmed | Static: no vehicle/recording validation |
| 32920-41GR | Not confirmed | Static: no vehicle/recording validation |
| 32920-42F4 | Not confirmed | Static: no vehicle/recording validation |
| 32920-44F0 | Not confirmed | Static: no vehicle/recording validation |
| 32920-44G0 | Not confirmed | Static: no vehicle/recording validation |
| 32920-44GA | Not confirmed | Static: no vehicle/recording validation |
| 32920-44H0 | Not confirmed | Static: no vehicle/recording validation |
| 32920-44H2 | Not confirmed | Static: no vehicle/recording validation |
| 32920-45G0 | Not confirmed | Static: no vehicle/recording validation |
| 32920-48G0 | Not confirmed | Static: no vehicle/recording validation |
| 32920-48G1 | Not confirmed | Static: no vehicle/recording validation |
| 32920-48G5 | Not confirmed | Static: no vehicle/recording validation |
| 55600-10G0 | Not confirmed | Static: no vehicle/recording validation |
| 55600-27G0 | Not confirmed | Static: no vehicle/recording validation |

## Helping validate another motorcycle

Search the exact identity under **Vehicle profiles**. Reproducible diagnostic captures and accurate vehicle details are more useful than assuming equal data from a similar model name. See [Contributing](EN-Contributing.md) for the procedure and privacy guidance. Submitting a recording does not automatically publish or approve a new profile.

---

[Wiki](Home.md) · [Deutsch](DE-Unterstuetzte-Motorraeder.md) · [Previous: Getting started](EN-Getting-started.md) · [Next: Diagnostic adapters](EN-Diagnostic-adapters.md)


## Public Beta: workshop test mode

Settings → Workshop test mode → Enable workshop test mode. Read the warning and explicitly select its checkbox; only then can Enable test mode be selected. Disabled by default. Acknowledgement applies to the current connection only and expires after restart, connection loss or a new connection. It is never persisted. Disabling an active test still follows the existing cancellation/reset path.

Actuator tests remains visible offline. Simulation is independent of workshop mode. This mode grants no additional physical commands: only the existing C90 PAIR profile for exact ECU 32920-10F1 remains eligible, together with fresh live safety data, a stationary motorcycle, engine off, neutral, the time limit and automatic monitoring. All 398 mappings remain; other actions are simulation.

The owner reports a physical PAIR test on his 2007 Suzuki Intruder C90: audible valve operation and captured response telegrams. This is owner-reported evidence, not independent repeat vehicle validation of this Beta. A positive ACK is not independently verified mechanical reset. Unconfirmed reset is logged persistently and blocks further physical tests after restart and reconnection. Do not remove lock files to bypass this protection.
