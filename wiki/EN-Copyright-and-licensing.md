# Copyright and licensing

**SDS Doctor 0.1.23 – public Beta.** Free compiled Windows application; application source stays private. [Release and checksums](https://github.com/Xbrrudi/SDS-Doctor/releases/tag/v0.1.23). Connect using a suitable **USB-KKL interface** or **Bluetooth through suitable ELM327/Veepeak adapters providing a Windows serial SPP/COM port**. This does not promise support for BLE-only devices without a serial port.

The catalog contains **84 ECU profiles**, not 84 physically tested motorcycles. Additional Windows 10/11 systems and motorcycles are part of public Beta testing. Automated checks, recordings, owner reports and untested definitions remain distinguished. No additional physical actuator permissions.

[Setup](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Setup-win-x64.exe) · [Portable](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Portable-win-x64.zip) · [SHA256](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SHA256SUMS.txt) · [Manual DE](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-DE.pdf) · [Manual EN](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-EN.pdf)

---

[Wiki](Home.md) · [Deutsch](DE-Copyright-und-Lizenzhinweise.md) · [Previous: Version history](EN-Version-history.md)

## Project and copyright notice

The existing project notice is **© 2026 Xbrrudi – SDS Doctor**. The application identifies the project as [github.com/Xbrrudi/SDS-Doctor](https://github.com/Xbrrudi/SDS-Doctor). This local wiki and development version 0.1.23 will be published only after explicit approval.

**SDS Doctor is free of charge and closed source.** Its program source code is not publicly provided. Free-of-charge distribution does not grant open-source rights in that source code; no MIT, GPL or comparable project license is claimed. Use and redistribution follow the terms of the explicitly approved package. Third-party rights and license terms apply independently.

## Third-party components

The application uses .NET and Microsoft WebView2 and may include other components listed in its package. Their respective manufacturer and package license terms apply. Preserve the license texts/notices supplied with the actual distribution and carry them along when redistributing it. This wiki makes no blanket licensing promise on behalf of Microsoft or other rights holders.

Suzuki, SDS, FTDI, Veepeak, ELM327 and other product/manufacturer names are used to describe vehicles or interfaces factually. Their owners retain rights in names and trademarks. No official manufacturer affiliation, certification or approval is claimed.

## Profiles, recordings and screenshots

Technical runtime definitions derive from the existing project collection and supplied data. The specifically reviewed old technical definitions and short factual DTC descriptions were assessed as reasonable to publish on 31 December 2026; that assessment does not extend to manufacturer programs, manuals or private original recordings. This wiki provides user-facing descriptions and an ECU/validation inventory, rather than complete profile files.

Private regression captures, internal protocol analyses, full development source, proprietary manufacturer files and third-party software packages **do not belong in the public wiki**. A user-supplied file is not automatically cleared for publication. Approved synthetic samples must be labelled as such.

Screenshots must come from the application actually running and correctly describe its version, language and data source. Playback or simulation must not be presented as a live vehicle measurement. Remove personal information before publication without misrepresenting the source of a screenshot or capture.

## Questions and corrections

Do not publicly upload affected files while their rights are unclear. Ask the project for clarification first, without attaching confidential material. Reports of incorrect attribution or origin notices should identify the exact file/page for review. The binding project model is free-of-charge closed-source distribution. It does not grant additional permission to share third-party data, recordings or manufacturer files.

---

[Wiki](Home.md) · [Deutsch](DE-Copyright-und-Lizenzhinweise.md) · [Previous: Version history](EN-Version-history.md)


Packages retain the unchanged licence and notice texts from the actual .NET/WindowsDesktop runtime, WebView2 SDK and System.IO.Ports packages under `licenses/`. The Fixed WebView2 runtime also retains its vendor files and bundled third-party notice viewer. The software bill of materials (SBOM) identifies components present only in Setup as well. A component inventory does not constitute a licence clearance.

0.1.23: SQLite is provided by Windows; PDF uses the existing WebView2 engine. FTDI/CH340/CH341 are not included. The earlier blanket profile/DTC/artwork reservation is replaced by the specific 31 December 2026 assessment below.


## Usage and liability notice

SDS Doctor is independently developed motorcycle diagnostic software provided free of charge. It is not an official diagnostic product of Suzuki Motor Corporation.

The software is under development and evaluation. Error-free operation and full compatibility with every listed vehicle and control unit cannot be guaranteed.

The application does not replace manufacturer instructions or professional vehicle diagnostics.

The user is responsible for using the software properly and observing the necessary safety precautions.

Liability claims that cannot be excluded by law remain unaffected.

This usage notice has not yet been reviewed by a lawyer.

## Font in the offline manuals

The complete PDF user manuals embed subsets of the Bitstream Vera font. The unchanged licence text is included as `help/Bitstream-Vera-License.txt` and additionally as `licenses/Bitstream-Vera-License.txt` in the application package. ReportLab and markdown-it-py are documentation-generation tools only, not application runtime dependencies. Diagnostic reports generated inside the application continue to use the WebView2 print engine.

## Component terms and source record, 31 December 2026

The rights and licence review dated 31 December 2026 considers publication of the reviewed technical profile/DTC data and listed components with the added licence material reasonable. Inno Setup 6.7.4 permits commercial use. Microsoft WebView2 terms and SmartScreen/privacy disclosures are included in the package and consent; complete Inno-adapted is7z sources accompany the distribution. Name searches found no identical SDS Doctor result; earlier SDS marks create residual trademark risk. No worldwide trademark clearance or binding legal guarantee is claimed.

Use requires agreement to the displayed component terms. Complete Microsoft terms are provided in German and English. SDS Doctor includes Microsoft Defender SmartScreen through WebView2, which sends end-user information to Microsoft. Details: [Microsoft privacy](https://aka.ms/privacy) and [SmartScreen](https://learn.microsoft.com/en-us/microsoft-edge/privacy-whitepaper#smartscreen). Evergreen updates automatically; Fixed Runtime updates accompany application packages.

Rights to modify/replace is7z and reverse engineer to debug such modifications remain intact. Complete Inno-adjusted source is included in the application package as `licenses/is7z-inno-25.01-source.zip`, with build notes in `licenses/is7z-SOURCE.md`. Separate SDS Doctor application source remains private. [Corresponding third-party source](https://github.com/jrsoftware/is7z/tree/889d8a21719ba7f375a967f168cb4e3fd45ffb78).

This assessment does not permit bundling Suzuki software, original manuals or manufacturer logos. Manufacturer approval and new physical vehicle validation are not claimed.
