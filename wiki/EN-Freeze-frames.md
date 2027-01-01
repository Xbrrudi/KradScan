# Freeze frames

**SDS Doctor 0.1.23 – public Beta.** Free compiled Windows application; application source stays private. [Release and checksums](https://github.com/Xbrrudi/SDS-Doctor/releases/tag/v0.1.23). Connect using a suitable **USB-KKL interface** or **Bluetooth through suitable ELM327/Veepeak adapters providing a Windows serial SPP/COM port**. This does not promise support for BLE-only devices without a serial port.

The catalog contains **84 ECU profiles**, not 84 physically tested motorcycles. Additional Windows 10/11 systems and motorcycles are part of public Beta testing. Automated checks, recordings, owner reports and untested definitions remain distinguished. No additional physical actuator permissions.

[Setup](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Setup-win-x64.exe) · [Portable](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Portable-win-x64.zip) · [SHA256](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SHA256SUMS.txt) · [Manual DE](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-DE.pdf) · [Manual EN](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-EN.pdf)

---

[Wiki](Home.md) · [Deutsch](DE-Freeze-Frames.md) · [Previous: Fault memory](EN-Fault-memory.md) · [Next: Actuator tests](EN-Actuator-tests.md)

## What a freeze frame contains

A freeze frame is an ECU-provided snapshot of stored operating conditions. It may contain temperature, engine speed, pressure or other profile-specific values around fault detection. Available values and their labels depend on the exact ECU and the definitions available for it. The application does not reconstruct missing readings.

## Requesting and viewing snapshots

1. Establish a matching live connection or open a recording containing freeze-frame responses.
2. Select **Freeze frames**.
3. In a live session with a definition, choose **Request freeze frames**. This is explicitly a read operation and does not delete ECU data.
4. Select a snapshot. Details include its identity, moment, fault association, readings, units, raw values and raw data.
5. Follow the link to the associated fault or select another snapshot in the list.

The application queries the twelve existing snapshot identities. Nonresponding identities remain empty. A profile does not necessarily support every snapshot type, so the query may produce fewer than twelve valid results.

## Understanding associations

SDS Doctor links a snapshot to a fault group only using **the same ECU, the same session segment and a valid fault code explicitly reported in the snapshot**. Similar measurements or neighbouring records are not treated as proof of the same event. A snapshot may occur before a subsequent DTC query in the recording and still be associated using these keys.

Empty or unresolved snapshots remain visible in the separate list. No invented measurement details are supplied without a valid fault association. Repeated snapshots remain separate evidence; their count is not automatically the number of physical defects.

Moments such as “Before detection,” “At detection,” “After detection” and “Fixing” come from snapshot classification. They are not verified absolute timestamps. A record number is not a time in seconds either. Units and conversions are profile definitions, rather than an additional physical reference measurement.

## Saving and limitations

The diagnostic export contains a freeze-frame overview and a separate freeze-measurement file. Active live recording also writes received snapshots incrementally. Save required data before clearing fault memory or switching sessions.

Existing definitions and recording tests establish software interpretation of the supplied data. They do not confirm complete physical operation for every profile. See [Supported motorcycles](EN-Supported-motorcycles.md).

---

[Wiki](Home.md) · [Deutsch](DE-Freeze-Frames.md) · [Previous: Fault memory](EN-Fault-memory.md) · [Next: Actuator tests](EN-Actuator-tests.md)
