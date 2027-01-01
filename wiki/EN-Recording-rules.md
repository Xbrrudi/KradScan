# Automatic recording rules

**SDS Doctor 0.1.23 – public Beta.** Free compiled Windows application; application source stays private. [Release and checksums](https://github.com/Xbrrudi/SDS-Doctor/releases/tag/v0.1.23). Connect using a suitable **USB-KKL interface** or **Bluetooth through suitable ELM327/Veepeak adapters providing a Windows serial SPP/COM port**. This does not promise support for BLE-only devices without a serial port.

The catalog contains **84 ECU profiles**, not 84 physically tested motorcycles. Additional Windows 10/11 systems and motorcycles are part of public Beta testing. Automated checks, recordings, owner reports and untested definitions remain distinguished. No additional physical actuator permissions.

[Setup](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Setup-win-x64.exe) · [Portable](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Portable-win-x64.zip) · [SHA256](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SHA256SUMS.txt) · [Manual DE](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-DE.pdf) · [Manual EN](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-EN.pdf)

---

Development status 0.1.23; new features are undergoing local acceptance. Manual recording remains separately available.

1. Select the vehicle and stop diagnosis before editing rules.
2. Under **Recording rules**, select that vehicle and choose **Create rule**.
3. Enter a name and enable the rule.
4. Add events or measurement conditions. AND requires simultaneous matches; OR requires any match.
5. Set pre-trigger, post-trigger, minimum duration, maximum duration and cooldown, then save.

Triggers include new faults, changed status bytes, thresholds, valid measurement changes including gear changes, observed engine starts/stops, connection loss/restoration and actuator events. An engine already running at the first measurement is not an observed start. Measurements and speed are available only when the profile supplies valid data. Missing measurements cannot satisfy thresholds. Thresholds use the displayed physical unit.

Hysteresis prevents toggling near a threshold. Hold time is supported only for measurement thresholds; event conditions require zero hold time. Minimum and post-trigger durations apply after triggering; pre-trigger data is additional. Pre-trigger buffering is limited to 120 seconds and recording after a trigger to one hour. Cooldown and rearming prevent continuous retriggering. Further matches of an active rule may extend its post-trigger interval within its maximum duration.

The pre-trigger buffer and writer queue are bounded. At most 16 automatic captures run simultaneously. File size, file count and total storage have limits; old captures are never deleted without asking. Storage and queue failures produce an error indication. Check the recordings and free storage. Partial captures found after a crash are marked as recovered; their last incomplete CSV line is discarded.

Rules record data only. They never send actuator commands or extend write permissions. Automatic captures are associated with their vehicle and replayable as CSV files. The associated metadata file identifies the rule and trigger events.

![SDS Doctor 0.1.23](images/en-triggers.png)

Actual running application using synthetic SIMULATION data; no vehicle test.
