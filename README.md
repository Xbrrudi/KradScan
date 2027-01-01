# SDS Doctor 0.1.23 - Public Beta

**SDS Doctor 0.1.23 – öffentliche Beta.** Kostenlose kompilierte Windows-Anwendung; Quellcode privat. [Release und Prüfsummen](https://github.com/Xbrrudi/SDS-Doctor/releases/tag/v0.1.23). Verbindung über geeignetes **USB-KKL-Interface** oder **Bluetooth über geeignete ELM327-/Veepeak-Adapter mit seriellem Windows-SPP/COM-Port**. Reine BLE-Geräte ohne seriellen Port sind damit nicht zugesagt.

Der Katalog enthält **84 ECU-Profile**, keine 84 praktisch geprüften Motorräder. Weitere Windows-10/11-Systeme und Motorräder werden während der öffentlichen Beta geprüft. Automatisierte Tests, Aufzeichnungen, Besitzerberichte und noch ungeprüfte Profile bleiben getrennt. Keine neuen realen Stellgliedfreigaben.

[Setup](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Setup-win-x64.exe) · [Portable](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Portable-win-x64.zip) · [SHA256](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SHA256SUMS.txt) · [Handbuch DE](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-DE.pdf) · [Manual EN](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-EN.pdf)

**SDS Doctor 0.1.23 – public Beta.** Free compiled Windows application; application source stays private. [Release and checksums](https://github.com/Xbrrudi/SDS-Doctor/releases/tag/v0.1.23). Connect using a suitable **USB-KKL interface** or **Bluetooth through suitable ELM327/Veepeak adapters providing a Windows serial SPP/COM port**. This does not promise support for BLE-only devices without a serial port.

The catalog contains **84 ECU profiles**, not 84 physically tested motorcycles. Additional Windows 10/11 systems and motorcycles are part of public Beta testing. Automated checks, recordings, owner reports and untested definitions remain distinguished. No additional physical actuator permissions.

[Setup](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Setup-win-x64.exe) · [Portable](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Portable-win-x64.zip) · [SHA256](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SHA256SUMS.txt) · [Manual DE](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-DE.pdf) · [Manual EN](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-EN.pdf)

---

**Diagnosesoftware für Suzuki-Motorräder · Suzuki Motorcycle Diagnostics**

Kostenlose, unabhängig entwickelte Windows-Diagnosesoftware mit Schwerpunkt Suzuki SDS/K-Line. Früherer Entwicklungsname: KradScan. Kein offizielles oder von Suzuki autorisiertes Produkt. **SDS Doctor 0.1.23 wird als öffentliche Beta bereitgestellt.** Downloads in den [offiziellen Releases](https://github.com/Xbrrudi/SDS-Doctor/releases).

## Deutsch

### Entstehung

SDS Doctor entstand ursprünglich als Nebenprodukt der Emulatoren und Testwerkzeuge, die zur Entwicklung meines digitalen Zusatzcockpits für die Suzuki Intruder C90 benötigt wurden. Das Werkzeug wurde zunächst zum Auslesen, Aufzeichnen und Testen von Live-Daten verwendet und anschließend zu einer eigenständigen Windows-Diagnosesoftware weiterentwickelt. Das Projekt stammt aus dem Umfeld des [Intruderforums](https://www.intruderforum.de/). Das unabhängige [Intruder-Cockpit-Projekt](https://github.com/Xbrrudi/Intruder-Cockpit) bleibt ein eigenständiges Projekt.

### Funktionsumfang und Kosten

Die kompilierte Anwendung ist kostenlos und Closed Source: keine Registrierung, kein Abonnement, keine Telemetrie und kein automatischer Upload von Diagnoseaufzeichnungen. Freiwillige Fehlerberichte und Aufzeichnungen können nach eigener Datenschutzprüfung über [Issues](https://github.com/Xbrrudi/SDS-Doctor/issues) bereitgestellt werden.

- 84 exakte Steuergeräteprofile; automatische ECU-Erkennung über SDS/K-Line.
- USB-KKL sowie ELM327/Veepeak mit geeigneten Windows-Treibern und fahrzeugspezifischem Anschlusskabel.
- Live-Daten, Einheiten, animierte Messwertverläufe und drei Darstellungsgrößen: Kompakt, Normal, Groß.
- Fehlercodes, Fehlerstatus, Fehleraufzeichnung, Freeze-Frames und gesperrtes/fahrzeugspezifisch freigegebenes Löschen.
- Stellgliedsimulation und ausdrücklich bestätigter Werkstatt-Testmodus; vorhandene fahrzeugspezifische Bedingungen, Zeitgrenzen, Abbruchüberwachung und Rückstellsperren bleiben verbindlich. Keine zusätzlichen realen Stellgliedfreigaben.
- Fahrzeugverwaltung und Fahrzeughistorie, manuelle/automatische Aufzeichnungen mit Auslösern, Export und Wiedergabe alter und neuer Aufzeichnungen.
- Aufzeichnungsvergleich, lokale Diagnoseberichte, PDF-Ausgabe, Druck und Sicherung/Wiederherstellung.
- Sofortige deutsche/englische Sprachwahl, lokale Einstellungen und optionale automatische tägliche bzw. manuelle Updateprüfung.

DTC-Korrektur vom 31.12.2026: Die unbelegte Kandidatenzuordnung P0135 → C45 wurde entfernt. P0135 → C44 sowie die modellabhängigen Kandidaten P0130 → C44/C45 bleiben erhalten. P0135 bezeichnet den Heizkreis der Lambdasonde Bank 1, Sensor 1; P0130 den zugehörigen Sensorkreis. Allgemeine C-Code-Kandidaten ersetzen keine Bestätigung für die konkrete ECU.

### Installation, Daten und Updates

Windows 10 22H2 x64 oder Windows 11 x64. `SDS-Doctor-0.1.23-Setup-win-x64.exe` ist der vollständige Offline-Installer. Neuinstallationen verwenden standardmäßig `C:\Program Files\SDS Doctor`; dafür sind Administratorrechte erforderlich. Eine bestehende Installation wird mit derselben Installationsidentität, demselben Installationsbereich und grundsätzlich demselben Verzeichnis aktualisiert. Eine ausdrücklich gewählte Installation nur für den aktuellen Benutzer ist möglich.

Alternativ `SDS-Doctor-0.1.23-Portable-win-x64.zip` vollständig entpacken und `SDSDoctor.exe` ohne Administratorrechte starten. Beide Pakete enthalten self-contained .NET und Fixed WebView2; Setup enthält zusätzlich den vollständigen Evergreen-Standalone-Offlineinstaller. Keine Python- oder separate .NET-Installation. Installation, lokale Diagnose, Wiedergabe und PDF benötigen kein Internet. Passende Adaptertreiber müssen vor dem Offlineeinsatz vorhanden sein; FTDI/CH340/CH341 sind nicht gebündelt. Eine geeignete neuere Runtime bzw. ein neuerer geeigneter Treiber wird nicht zurückgestuft.

Bestehende persönliche Daten und Rückstellsperren behalten ihre kompatiblen Speicherorte und Formate. Vor einem Installationswechsel bzw. ersten Programmstart erfolgt eine geprüfte, nur kopierende Sicherung vorhandener Daten; bei Fehlern werden Originaldaten nicht verschoben oder gelöscht. Ein erzwungener Wechsel zwischen Benutzer-/Maschineninstallation wird bei vorhandener Installation abgelehnt. Details: [Migration Deutsch](https://github.com/Xbrrudi/SDS-Doctor/wiki/DE-Migration).

Updates verwenden ausschließlich tatsächlich veröffentlichte Releases aus `Xbrrudi/SDS-Doctor`, prüfen SHA256 und erfordern vor Installation ausdrückliche Zustimmung sowie beendete Diagnose, Aufzeichnung und Stellgliedtests. Entwürfe werden nicht angeboten. Beta-Versionen sind optional. Überspringen und später erinnern bleiben möglich; Netzfehler blockieren keine Diagnose.

### Prüfstatus, Sicherheit und Rechte

84 Profildefinitionen sind keine Bestätigung von 84 praktisch geprüften Motorrädern. Die [Fahrzeugliste](https://github.com/Xbrrudi/SDS-Doctor/wiki/DE-Unterstuetzte-Motorraeder) unterscheidet automatisierte Tests, Aufzeichnungen, Besitzerberichte und noch ungeprüfte Profile. Historische C90-Aufzeichnungen und der Besitzerbericht zum PAIR-Test sind kein neuer unabhängiger Fahrzeugtest dieser Beta. Saubere Windows-10-/11-Offline-Systeme und neue praktische Fahrzeug-/Adapterabnahmen bleiben offen. Simulation ist keine Fahrzeugvalidierung.

Nutzungshinweise beim ersten normalen Start und im Setup lesen. Herstelleranweisungen und fachgerechte Diagnose bleiben maßgeblich; Stellgliedtests nie während der Fahrt. Rückstellfehler und persistente Sperren beachten. Die Software ist nicht als fehlerfrei oder universell fahrzeugkompatibel abgenommen. Der Nutzungshinweis wurde nicht anwaltlich geprüft. Die Rechte- und Lizenzprüfung vom 31.12.2026 bewertet die Veröffentlichung des geprüften technischen Profil-/DTC-Bestands und der benannten Komponenten mit den ergänzten Lizenzunterlagen als vertretbar. Inno Setup 6.7.4 erlaubt auch kommerzielle Nutzung. Microsoft-WebView2-Bedingungen und SmartScreen-/Datenschutzhinweise sind im Paket und in der Zustimmung enthalten; die vollständigen Inno-angepassten is7z-Quellen werden mitgeliefert. Die Namenssuche ergab keinen identischen Treffer für SDS Doctor; ältere SDS-Marken begründen ein verbleibendes Kennzeichenrisiko. Es wird keine weltweite Markenfreiheit oder anwaltliche Garantie behauptet.

[Deutsche Wiki](https://github.com/Xbrrudi/SDS-Doctor/wiki/DE-Startseite) · [Installation](https://github.com/Xbrrudi/SDS-Doctor/wiki/DE-Installation) · [Fehlerbehebung](https://github.com/Xbrrudi/SDS-Doctor/wiki/DE-Fehlerbehebung). Die vollständige zweisprachige Wiki und PDF-Handbücher liegen auch offline im Paket. Drittanbieterhinweise: `THIRD-PARTY-NOTICES.md` und `licenses/`.

## English

### Origins

SDS Doctor originally grew out of the emulators and test tools needed to develop my digital add-on cockpit for the Suzuki Intruder C90. It was first used to read, record and test live data, then developed into standalone Windows diagnostic software. The project originated in the [Intruderforum community](https://www.intruderforum.de/). The separate [Intruder Cockpit project](https://github.com/Xbrrudi/Intruder-Cockpit) remains independent.

### Features and availability

The compiled application is free of charge and closed source: no registration, no subscription, no telemetry and no automatic upload of diagnostic recordings. Voluntary feedback and recordings may be submitted through [Issues](https://github.com/Xbrrudi/SDS-Doctor/issues) after checking them for private information. This is independent software, not an official or Suzuki-authorized product. **The Public Beta is prepared but not yet approved for public distribution.** Only owner-approved packages will appear in [official releases](https://github.com/Xbrrudi/SDS-Doctor/releases).

- 84 exact ECU profiles, automatic ECU detection and SDS/K-Line diagnostics.
- USB-KKL and ELM327/Veepeak with suitable Windows drivers and vehicle-specific cabling.
- Live measurements, units, animated charts and Compact, Normal and Large display modes.
- Fault codes/status, fault recording, freeze frames and guarded vehicle-specific clearing.
- Actuator simulation and explicit workshop-mode confirmation; existing vehicle requirements, duration limits, disconnect monitoring and persistent reset locks remain mandatory. No additional physical actuator permissions.
- Vehicle management/history, manual and triggered automatic recording, export and playback of existing recordings.
- Recording comparison, local diagnostic reports, PDF/printing, backup and restore.
- Immediate German/English switching, persistent preferences and optional daily/manual update checks.

DTC correction, 31 December 2026: the unsupported P0135 → C45 candidate mapping was removed. P0135 → C44 and the model-dependent P0130 → C44/C45 candidates are retained. P0135 identifies the oxygen sensor heater circuit, bank 1 sensor 1; P0130 identifies the corresponding sensor circuit. Generic C-code candidates do not replace confirmation for the specific ECU.

### Installation, preserved data and updates

Windows 10 22H2 x64 or Windows 11 x64. `SDS-Doctor-0.1.23-Setup-win-x64.exe` is the complete offline installer. Fresh installations default to `C:\Program Files\SDS Doctor` and require administrator rights. Existing installations retain their identity, install scope and normally their existing directory. An explicitly selected current-user installation is also supported.

Alternatively, fully extract `SDS-Doctor-0.1.23-Portable-win-x64.zip` and run `SDSDoctor.exe` without elevation. Both packages contain self-contained .NET and Fixed WebView2; Setup additionally contains the full Evergreen standalone offline installer. No Python or separate .NET installation is needed. Installation, local diagnostics, playback and PDF generation work without internet. Obtain adapter drivers before offline use; FTDI/CH340/CH341 are not bundled. Suitable newer runtimes/drivers are not downgraded.

Personal data, preferences and reset locks retain their compatible locations and formats. Existing data receives a verified copy-only backup before an installation transition or first application start; failures never move or delete originals. Forced switches between per-user and machine-wide installation are refused when another scope is already registered. See [English migration guide](https://github.com/Xbrrudi/SDS-Doctor/wiki/EN-Migration).

Updates exclusively use published releases from `Xbrrudi/SDS-Doctor`, verify SHA256, require explicit approval and remain blocked during diagnostics, recording or actuator activity. Drafts are ignored. Beta selection, skipped versions and reminders remain available. Network failures do not interrupt diagnostics.

### Evidence, safety and rights

84 profile definitions do not mean 84 physically validated motorcycles. The [vehicle list](https://github.com/Xbrrudi/SDS-Doctor/wiki/EN-Supported-motorcycles) distinguishes automated tests, recordings, owner reports and untested profiles. Historic C90 captures and the owner's PAIR report are not new independent physical validation of this Beta. Clean Windows 10/11 offline acceptance and new vehicle/adapter tests remain open. Simulation is not physical validation.

Read the usage notice on first normal startup and in Setup. Manufacturer instructions and professional diagnostics remain essential; never perform actuator tests while riding. Observe reset failures and persistent interlocks. Error-free operation or universal vehicle compatibility is not claimed. The usage notice has not received legal review. The rights and licence review dated 31 December 2026 considers publication of the reviewed technical profile/DTC data and listed components with the added licence material reasonable. Inno Setup 6.7.4 permits commercial use. Microsoft WebView2 terms and SmartScreen/privacy disclosures are included in the package and consent; complete Inno-adapted is7z sources accompany the distribution. Name searches found no identical SDS Doctor result; earlier SDS marks create residual trademark risk. No worldwide trademark clearance or binding legal guarantee is claimed.

[English wiki](https://github.com/Xbrrudi/SDS-Doctor/wiki/EN-Home) · [Installation](https://github.com/Xbrrudi/SDS-Doctor/wiki/EN-Installation) · [Troubleshooting](https://github.com/Xbrrudi/SDS-Doctor/wiki/EN-Troubleshooting). Complete bilingual Wiki content and PDF manuals are also included offline. Third-party notices: `THIRD-PARTY-NOTICES.md` and `licenses/`.

© 2026 Xbrrudi · SDS Doctor
