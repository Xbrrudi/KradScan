# SDS Doctor

**SDS Doctor 0.1.23 – public Beta.** Free compiled Windows application; application source stays private. [Release and checksums](https://github.com/Xbrrudi/SDS-Doctor/releases/tag/v0.1.23). Connect using a suitable **USB-KKL interface** or **Bluetooth through suitable ELM327/Veepeak adapters providing a Windows serial SPP/COM port**. This does not promise support for BLE-only devices without a serial port.

The catalog contains **84 ECU profiles**, not 84 physically tested motorcycles. Additional Windows 10/11 systems and motorcycles are part of public Beta testing. Automated checks, recordings, owner reports and untested definitions remain distinguished. No additional physical actuator permissions.

[Setup](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Setup-win-x64.exe) · [Portable](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Portable-win-x64.zip) · [SHA256](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SHA256SUMS.txt) · [Manual DE](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-DE.pdf) · [Manual EN](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-EN.pdf)

---

[Deutsch](DE-Startseite.md) · [Installation](EN-Installation.md) · [Getting started](EN-Getting-started.md)

A free-of-charge, closed-source diagnostic application for Suzuki SDS over K-Line. SDS Doctor originated as a by-product of the Intruder Dashboard project in the [Intruderforum](https://www.intruderforum.de/) community. Official public contact: [Xbrrudi/SDS-Doctor](https://github.com/Xbrrudi/SDS-Doctor). **0.1.23 is a local acceptance candidate, not a public release.**

84 exact ECU profiles; USB-KKL and ELM327/Veepeak; automatic connection/reconnection, live measurements and charts, fault status/freeze frames, recording and playback. New features include [vehicles and history](EN-Vehicle-management.md), [recording rules](EN-Recording-rules.md), [comparison](EN-Recording-comparison.md) and [PDF reports](EN-Reports.md). German/English switching requires no restart. Diagnostics operate locally; only optional update checks need internet access.

Support levels are explicit: one C90 core profile with owner recordings, four replay core profiles and 79 static definitions. A definition is not practical validation; see [all 84 profiles](EN-Supported-motorcycles.md). Simulation/playback are not live vehicle measurements. No additional real actuator functions are enabled.

Automated regressions and native DE/EN pages/PDF are checked. Clean Windows 10/11 offline installation and practical acceptance of the new version remain open; public publication requires explicit approval. A fault code does not establish component failure and an ACK does not establish mechanical reset.

![Home page of the running application](images/en-start.png)

Actual 0.1.23 application with Fixed WebView2 and synthetic SIMULATION examples. No new physical vehicle measurement. [Report issues and voluntarily contribute recordings](EN-Contributing.md); review personal details before upload.


## Usage and liability notice

SDS Doctor is independently developed motorcycle diagnostic software provided free of charge. It is not an official diagnostic product of Suzuki Motor Corporation.

The software is under development and evaluation. Error-free operation and full compatibility with every listed vehicle and control unit cannot be guaranteed.

The application does not replace manufacturer instructions or professional vehicle diagnostics.

The user is responsible for using the software properly and observing the necessary safety precautions.

Liability claims that cannot be excluded by law remain unaffected.

This usage notice has not yet been reviewed by a lawyer.

## Added component terms

The general usage notice above is supplemented in the current package by complete Microsoft component terms and SmartScreen/privacy disclosures. The complete text displayed in Setup or the application governs consent. See [Licensing](EN-Copyright-and-licensing.md).
