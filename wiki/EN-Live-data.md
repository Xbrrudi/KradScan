# Live data

**SDS Doctor 0.1.23 – public Beta.** Free compiled Windows application; application source stays private. [Release and checksums](https://github.com/Xbrrudi/SDS-Doctor/releases/tag/v0.1.23). Connect using a suitable **USB-KKL interface** or **Bluetooth through suitable ELM327/Veepeak adapters providing a Windows serial SPP/COM port**. This does not promise support for BLE-only devices without a serial port.

The catalog contains **84 ECU profiles**, not 84 physically tested motorcycles. Additional Windows 10/11 systems and motorcycles are part of public Beta testing. Automated checks, recordings, owner reports and untested definitions remain distinguished. No additional physical actuator permissions.

[Setup](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Setup-win-x64.exe) · [Portable](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Portable-win-x64.zip) · [SHA256](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SHA256SUMS.txt) · [Manual DE](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-DE.pdf) · [Manual EN](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-EN.pdf)

---

[Wiki](Home.md) · [Deutsch](DE-Live-Daten.md) · [Previous: Diagnostic adapters](EN-Diagnostic-adapters.md) · [Next: Fault memory](EN-Fault-memory.md)

## Reading measurements

**Overview** shows the latest supported core readings. **Live data** adds a sensor table and measurement comparisons. Depending on the exact ECU profile, available signals may include engine speed, vehicle speed, throttle angle, intake pressure, temperature, battery voltage, gear or other readings. A field in a profile does not by itself establish a vehicle-verified measurement channel.

| Reading | Common unit | Meaning and limit |
|---|---|---|
| Engine speed | rpm | Converted using the approved field for the particular ECU |
| Vehicle speed | km/h | Requires an available, supported SDS signal; not promised for C90 |
| Throttle angle | ° | Profile-specific conversion, rather than a universal actuator value |
| Intake pressure | kPa | Profile conversion; no additional physical calibration claimed |
| Temperature | °C | Vehicle-specific label; C90: oil temperature |
| Battery voltage | V | ECU reading; not equivalent to a separate multimeter measurement |
| Gear | Text / number | Unambiguous profile mapping only; C90 gears 1–5 not yet checked while riding |

The table also shows the raw value and mapping evidence. Invalid, unavailable or unknown readings are not estimated. Static or unknown live profiles may therefore show an empty measurement view despite incoming raw frames. Availability bars are not calibrated measurement ranges.

## Using charts

Select up to **six numeric signals** with the measurement buttons. The default selection is engine speed, throttle angle, intake pressure and battery voltage. Unobserved signals do not receive invented data points. Text values such as gear/neutral are not plotted as artificial numeric curves.

Charts share a record axis but have independent Y scales and units. **Enlarge** expands a single plot; **All charts** or the corresponding shrink control returns to comparison. Current value, minimum, maximum and sample count are shown. Extrema come from numeric readings actually received since the last ECU identification or playback restart. The plot keeps a moving window of up to 350 points.

Animation smooths presentation rather than modifying stored raw data. The X axis represents **records, not seconds**. Playback speed is synthetic and does not reconstruct verified original time intervals.

## Freshness and session changes

In a live connection, outdated current readings are hidden after a connection loss or missing updates. Connecting clears current displays and identifies the ECU again. Recorded history remains distinguishable from current data. At the end of playback, the final recorded values may remain visible as recorded values; they are not current measurements from a motorcycle.

Save required readings through [Recordings](EN-Recordings.md) before closing. The chart window is bounded, whereas an export may contain additional readings captured earlier.

## Screenshot

![Recorded measurement view](images/en-live.png)

*Measurement view of the running C# application SDS Doctor 0.1.23, English: WebView2 CapturePreview from the production WinForms MainWindow using Fixed WebView2 159.0.4402.78. The source is the synthetic file “SIMULATION - GSX-R750 K9 - APS Fehler.SDS”. Values are simulated playback readings rather than current live vehicle data.*

---

[Wiki](Home.md) · [Deutsch](DE-Live-Daten.md) · [Previous: Diagnostic adapters](EN-Diagnostic-adapters.md) · [Next: Fault memory](EN-Fault-memory.md)
