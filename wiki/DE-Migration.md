# Migration zu SDS Doctor 0.1.23

**SDS Doctor 0.1.23 – öffentliche Beta.** Kostenlose kompilierte Windows-Anwendung; Quellcode privat. [Release und Prüfsummen](https://github.com/Xbrrudi/SDS-Doctor/releases/tag/v0.1.23). Verbindung über geeignetes **USB-KKL-Interface** oder **Bluetooth über geeignete ELM327-/Veepeak-Adapter mit seriellem Windows-SPP/COM-Port**. Reine BLE-Geräte ohne seriellen Port sind damit nicht zugesagt.

Der Katalog enthält **84 ECU-Profile**, keine 84 praktisch geprüften Motorräder. Weitere Windows-10/11-Systeme und Motorräder werden während der öffentlichen Beta geprüft. Automatisierte Tests, Aufzeichnungen, Besitzerberichte und noch ungeprüfte Profile bleiben getrennt. Keine neuen realen Stellgliedfreigaben.

[Setup](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Setup-win-x64.exe) · [Portable](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Portable-win-x64.zip) · [SHA256](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SHA256SUMS.txt) · [Handbuch DE](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-DE.pdf) · [Manual EN](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-EN.pdf)

---

[Wiki](Home.md) · [English](EN-Migration.md) · [Installation](DE-Installation.md)

Der frühere Entwicklungsname KradScan wird durch SDS Doctor ersetzt. Die Versionsnummer bleibt 0.1.23. Verwenden Sie nur den nach Abnahme freigegebenen `SDS-Doctor-0.1.23-Setup-win-x64.exe` bzw. die vollständig entpackte `SDS-Doctor-0.1.23-Portable-win-x64.zip` mit `SDSDoctor.exe` und kontrollieren Sie SHA256SUMS.txt.

## Vorher sichern und beenden

Beenden Sie Diagnose, Aufzeichnung und Stellgliedtests ordnungsgemäß. Offene Rückstellsperren sind zu klären und dürfen nicht gelöscht werden. Schließen Sie die bisherige Anwendung. Behalten Sie vorhandene Datensicherungen und externe Aufnahmeordner. Die Anwendung erzeugt zusätzlich eine geprüfte Sicherung, die keine manuelle Sicherung ersetzen soll.

## Installiertes Programm aktualisieren

Der Installer verwendet dieselbe Inno-AppId wie bisher. Er erkennt die vorherige Installation, behält deren Installationsbereich und normalerweise deren Verzeichnis und ersetzt Programmdateien erst nach erfolgreicher Offline-Startprüfung. Erzwingen Sie keinen Wechsel mit `/ALLUSERS` bzw. `/CURRENTUSER`; eine bereits im jeweils anderen Bereich registrierte Installation wird sicher abgewiesen. Neuinstallationen verwenden standardmäßig `C:\Program Files\SDS Doctor`; portable Nutzung erfordert keine Administratorrechte.

Vorhandene verifizierbare Desktop-/Startmenü-Verknüpfungen werden nach erfolgreichem Abschluss auf SDS Doctor umgestellt. Fremde Verknüpfungen werden nicht pauschal gelöscht. Es wird kein zusätzlicher unabhängiger Deinstallationseintrag angelegt. Bei Rollback bleiben alte Programmdateien und Registrierung erhalten.

## Daten bleiben kompatibel

Die bewährten benutzerbezogenen Speicherorte bleiben absichtlich erhalten: `%LOCALAPPDATA%\KradScan`, bestehende benachbarte `KradScan-Logs`-Ordner und ausdrücklich konfigurierte externe Aufnahmeordner. Der alte Name an diesen Stellen ist eine stabile technische Kompatibilitätsidentität. Fahrzeuge, Historie, Regeln, Fehler, Einstellungen, COM-Port-/Adapterwahl, Sprache, Darstellung, Updates, Sicherungen und ausstehende Rückstellsperren werden nicht verschoben oder in ein neues Format umgeschrieben. CSV-Spalten, ZIP-Inhalte, ECU-Kennungen und Rohdaten bleiben unverändert lesbar.

Beim ersten Übergang wird ein ausschließlich kopierender SHA256-geprüfter Snapshot außerhalb des Datenordners unter `%LOCALAPPDATA%\SDSDoctor-MigrationBackups\before-SDSDoctor-...` abgelegt. Enthalten sind sämtliche persönlichen Daten und Sicherheitsmarker; der austauschbare WebView2-Browsercache wird nicht kopiert, tatsächliche Einstellungen liegen separat in JSON-Dateien. Die Sicherung enthält ein `backup-complete.json`; der lokale Umstellungsnachweis `sdsdoctor-brand-state.json` verhindert unnötige Wiederholungen. Gesperrte Datenbanken, Quelländerungen während des Kopierens, beschädigte Nachweise, Links oder Kopierfehler führen zum Abbruch. Ein unvollständiger Sicherungsordner ist kein gültiger Snapshot.

Bei Fehlern keine Originaldaten, Nachweise oder Rückstellsperren löschen. Laufende ältere Programme schließen, freien Platz und Rechte prüfen, Protokoll und unvollständige Sicherung aufbewahren. Originaldaten bleiben am bisherigen Ort, und die vorhandene Installation wird nicht ersetzt bzw. wiederhergestellt. Eine erneute erfolgreiche Ausführung ist vorgesehen. Persönliche Sicherungen bleiben auch bei Deinstallation erhalten.

## Portable und Updates

Portable immer vollständig in einen eigenen Ordner entpacken. Eine alte Verknüpfung auf einen anderen EXE-Pfad muss auf `SDSDoctor.exe` aktualisiert werden. Bei einem alten zwischengespeicherten Symbol die Verknüpfung neu erstellen bzw. die Taskleistenanheftung lösen und neu anheften. Kein systemweites Löschen des Iconcaches ist erforderlich.

Die neue Anwendung prüft ausschließlich veröffentlichte Releases aus `Xbrrudi/SDS-Doctor`; Entwürfe sind keine Updates. Alte Clients werden nicht durch eine Umleitung des Updateziels zu ungeprüften Paketen verleitet: Der geprüfte neue Installer ist der vorgesehene Migrationsweg. Beta-Wahl, übersprungene Versionen, Erinnerungen und Prüfsummen bleiben wirksam.

## Prüfstatus

Automatisierte Kopier-, Fehler-, Wiederholungs- und Rückstellsperrentests werden getrennt von tatsächlichen Installer-Upgrades dokumentiert. Saubere Windows-10/11-Offline-Zielsysteme und neue Fahrzeugtests bleiben offen, sofern sie nicht ausdrücklich mit tatsächlichem Ergebnis bestätigt werden. Keine zusätzliche reale Stellgliedfreigabe durch die Umbenennung.
