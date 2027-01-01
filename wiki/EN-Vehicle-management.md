# My vehicles and local history

**SDS Doctor 0.1.23 – public Beta.** Free compiled Windows application; application source stays private. [Release and checksums](https://github.com/Xbrrudi/SDS-Doctor/releases/tag/v0.1.23). Connect using a suitable **USB-KKL interface** or **Bluetooth through suitable ELM327/Veepeak adapters providing a Windows serial SPP/COM port**. This does not promise support for BLE-only devices without a serial port.

The catalog contains **84 ECU profiles**, not 84 physically tested motorcycles. Additional Windows 10/11 systems and motorcycles are part of public Beta testing. Automated checks, recordings, owner reports and untested definitions remain distinguished. No additional physical actuator permissions.

[Setup](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Setup-win-x64.exe) · [Portable](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Portable-win-x64.zip) · [SHA256](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SHA256SUMS.txt) · [Manual DE](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-DE.pdf) · [Manual EN](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-EN.pdf)

---

Public Beta 0.1.23. These workflows have automated coverage; additional practical system and vehicle tests are Beta work.

Under **My vehicles → Add vehicle**, enter a name, manufacturer, model, variant and model year. VIN, registration, odometer, ECU identifier, profile and notes are optional. **Save** selects the vehicle. Details can be edited later. Check the selected vehicle before starting diagnosis.

Multiple motorcycles may share an ECU identifier. An ECU identifier does not uniquely identify a motorcycle. The last selection is remembered but does not automatically confirm today's connected motorcycle. Explicitly select the correct vehicle before a new session, or associate an unassigned active session under **My vehicles → Confirm for this session**. The detected ECU must match; an empty ECU/profile field can be populated automatically. Automatic reconnection within the same confirmed session preserves its association. A confirmed active session cannot silently be reassigned to another vehicle.

**Vehicle history** contains diagnostic sessions, faults, freeze frames, recordings, clearing requests, actuator events, comparisons, reports and notes. Filter by vehicle, search text, event type and date range. Additional entries are paginated. Fault counts represent queries reporting a fault, not independent component failures. Faults remain in local history after the ECU stops reporting them.

Use **Assign an existing recording** to import an SDS, CSV or ZIP recording into the selected vehicle's history. For CSV files without ECU context, prefer a full diagnostic ZIP containing its related events. Unknown raw data remains unknown; the application does not invent a vehicle profile.

**Back up all vehicle data** creates a local ZIP containing the vehicle database and associated files. It contains private vehicle information and is not uploaded automatically. **Export this vehicle** exports only the selected vehicle. **Import vehicle data** adds imported vehicles with separate identifiers and preserves existing entries. **Restore backup** replaces the local vehicle database after confirmation; the previous database is also retained in a backup folder. Stop diagnosis and recording first. Keep backups separately. Adapter and application settings outside the vehicle database are not included in this vehicle-data export.

Deletion requires confirmation. Deleting a vehicle initially keeps its history without a vehicle assignment. Before permanently deleting a history entry, decide whether to create a backup. These records are never transmitted automatically.

Imported freeze frames receive individual history entries. Identical recordings are recognized by content per vehicle and do not add duplicate fault observations. Recovered files retain their recovery flag in recording metadata.

Date filters refer to the Windows user's local calendar day. Unknown older timestamps are displayed as unknown. Fault history includes the observed status bytes. Consecutive local exports/backups are supported; the application only permits its own local export downloads.

![SDS Doctor 0.1.23](images/en-vehicles.png)

Actual running application using synthetic SIMULATION data; no vehicle test.

Assigning an imported recording also assigns its linked freeze frames and fault observations. An explicit later reassignment moves the previously associated entries together. History freeze details show fault code, status and translated description alongside measurements.
