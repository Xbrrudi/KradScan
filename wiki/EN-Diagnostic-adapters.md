# Diagnostic adapters

**SDS Doctor 0.1.23 – public Beta.** Free compiled Windows application; application source stays private. [Release and checksums](https://github.com/Xbrrudi/SDS-Doctor/releases/tag/v0.1.23). Connect using a suitable **USB-KKL interface** or **Bluetooth through suitable ELM327/Veepeak adapters providing a Windows serial SPP/COM port**. This does not promise support for BLE-only devices without a serial port.

The catalog contains **84 ECU profiles**, not 84 physically tested motorcycles. Additional Windows 10/11 systems and motorcycles are part of public Beta testing. Automated checks, recordings, owner reports and untested definitions remain distinguished. No additional physical actuator permissions.

[Setup](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Setup-win-x64.exe) · [Portable](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Portable-win-x64.zip) · [SHA256](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SHA256SUMS.txt) · [Manual DE](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-DE.pdf) · [Manual EN](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-EN.pdf)

---

[Wiki](Home.md) · [Deutsch](DE-Diagnoseadapter.md) · [Previous: Supported motorcycles](EN-Supported-motorcycles.md) · [Next: Live data](EN-Live-data.md)

## Supported adapter paths

SDS Doctor uses serial adapters for Suzuki SDS / K-Line. An OBD connector or an adapter brand name alone does not establish compatibility. These adapter paths do not promise CAN diagnostics or Bluetooth Low Energy devices without a Windows serial port.

| Adapter | Windows connection | Requirement | Meaning of an adapter-test success |
|---|---|---|---|
| USB-KKL | USB / virtual COM port | Confirmed FTDI interface 0403:6001 and correct vehicle cable | Port opens at 10400 baud, 8N1; no ECU query |
| Veepeak / ELM327 | Serial Bluetooth SPP port | Windows pairing, outgoing COM port and suitable firmware | ELM identity and supply-voltage response; ECU communication not confirmed |

The reference connection paths were checked with simulated serial responses. KKL signal timing and the concrete ELM device's firmware behaviour, particularly for long responses, still require vehicle validation. The existing C90 idle capture is not universal adapter approval.

## USB-KKL and FTDI drivers

Plug in the adapter and inspect the serial-port section in Windows Device Manager. If no working COM port appears, use the driver intended for that particular FTDI device from a trusted manufacturer source. This wiki includes no driver package and does not direct users to install arbitrary third-party drivers.

**Adapter** lists all detected ports. KKL access requires a confirmed FTDI interface; a registry-only port is not automatically treated as FTDI. If exactly one suitable FTDI port is available, it may be preselected. Existing valid selections are retained.

## Veepeak / ELM327

Pair the device in Windows and identify the **outgoing** serial Bluetooth port. A separate incoming port may also appear but may not lead to the adapter. Supported PC-side baud rates are 9600, 38400 and 115200; these are distinct from the vehicle's K-Line baud rate. Consult the adapter documentation if uncertain.

**Test adapter** must receive an ELM identity. Success alone proves neither vehicle wiring nor an SDS ECU connection. If the application reports a missing ELM prompt, it sends no further commands into that uncertain communication state. End the connection normally and investigate the cause.

## Hotplug and automatic connection

The Adapter page refreshes its port list roughly once per second. Plugging in or removing a device updates the selection and does not by itself open a port. Enabled connection automation may separately attempt to use the last adapter that successfully reached an ECU.

The application saves adapter type, port, baud rate and available hardware identity only after successful ECU identification. Following a loss, a failed attempt is followed by a five-second wait, then another attempt on that saved port only. Changed hardware identities are not silently accepted. **Disconnect**, disabling automation, testing an adapter or switching to playback cancels reconnection. Reconnecting never restarts an actuator test.

## Drivers during setup, updating and removal

The optional FTDI step in the Windows installer provides only a manufacturer information/download link. It neither installs nor overwrites drivers. If a driver is missing, use Windows Update or the [official FTDI VCP page](https://ftdichip.com/drivers/vcp-drivers/) for the actual device. This wiki claims no blanket right to redistribute FTDI packages. Setup must not deliberately downgrade an existing newer suitable driver or disable Windows driver/signature verification.

Do not remove a working shared driver merely because SDS Doctor is updated or uninstalled; other applications and devices may rely on it. After changing a driver, recheck the COM port and hardware identity. Old connection settings alone do not prove that the same adapter is available.

## Screenshot

![Adapter page](images/en-adapter.png)

*Adapter page of the running C# application SDS Doctor 0.1.23, English: WebView2 CapturePreview from the production WinForms MainWindow using Fixed WebView2 159.0.4402.78. The session context comes from “SIMULATION - GSX-R750 K9 - APS Fehler.SDS”. The view does not establish physical adapter or vehicle validation.*

---

[Wiki](Home.md) · [Deutsch](DE-Diagnoseadapter.md) · [Previous: Supported motorcycles](EN-Supported-motorcycles.md) · [Next: Live data](EN-Live-data.md)
