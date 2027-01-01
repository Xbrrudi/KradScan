# Copyright und Lizenzhinweise

**SDS Doctor 0.1.23 – öffentliche Beta.** Kostenlose kompilierte Windows-Anwendung; Quellcode privat. [Release und Prüfsummen](https://github.com/Xbrrudi/SDS-Doctor/releases/tag/v0.1.23). Verbindung über geeignetes **USB-KKL-Interface** oder **Bluetooth über geeignete ELM327-/Veepeak-Adapter mit seriellem Windows-SPP/COM-Port**. Reine BLE-Geräte ohne seriellen Port sind damit nicht zugesagt.

Der Katalog enthält **84 ECU-Profile**, keine 84 praktisch geprüften Motorräder. Weitere Windows-10/11-Systeme und Motorräder werden während der öffentlichen Beta geprüft. Automatisierte Tests, Aufzeichnungen, Besitzerberichte und noch ungeprüfte Profile bleiben getrennt. Keine neuen realen Stellgliedfreigaben.

[Setup](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Setup-win-x64.exe) · [Portable](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Portable-win-x64.zip) · [SHA256](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SHA256SUMS.txt) · [Handbuch DE](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-DE.pdf) · [Manual EN](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-EN.pdf)

---

[Wiki](Home.md) · [English](EN-Copyright-and-licensing.md) · [Zurück: Versionshistorie](DE-Versionshistorie.md)

## Projekt und Urhebervermerk

Der vorhandene Projektvermerk lautet **© 2026 Xbrrudi – SDS Doctor**. Das Projekt ist in der Anwendung unter [github.com/Xbrrudi/SDS-Doctor](https://github.com/Xbrrudi/SDS-Doctor) eingetragen. Diese lokale Wiki und der Entwicklungsstand 0.1.23 werden erst nach ausdrücklicher Freigabe veröffentlicht.

**SDS Doctor ist kostenlos und Closed Source.** Der Programmquellcode wird nicht öffentlich bereitgestellt. Die kostenlose Bereitstellung räumt keine Open-Source-Rechte am Quellcode ein; es wird keine MIT-, GPL- oder vergleichbare Projektlizenz behauptet. Die konkrete Nutzung und Weitergabe richten sich nach den Bedingungen des ausdrücklich freigegebenen Pakets. Rechte und Lizenzbedingungen Dritter bleiben davon unabhängig.

## Bestandteile Dritter

Die Anwendung verwendet .NET und Microsoft WebView2 sowie gegebenenfalls weitere im Paket aufgeführte Komponenten. Für diese gelten die jeweiligen Hersteller- und Paketlizenzbedingungen. Lizenztexte und Hinweise aus dem tatsächlich ausgelieferten Paket erhalten und bei dessen Weitergabe mitführen. Diese Wiki enthält keine pauschale Lizenzzusage im Namen von Microsoft oder anderer Rechteinhaber.

Suzuki, SDS, FTDI, Veepeak, ELM327 und weitere genannte Produkt-/Herstellernamen dienen der sachlichen Beschreibung von Fahrzeugen oder Schnittstellen. Rechte an Namen und Marken verbleiben bei den jeweiligen Inhabern. Es wird keine offizielle Herstellerverbindung, Zertifizierung oder Freigabe behauptet.

## Profile, Aufzeichnungen und Screenshots

Technische Laufzeitdefinitionen beruhen auf dem bisherigen Projektbestand und bereitgestellten Daten. Der konkret geprüfte technische Altbestand und die kurzen DTC-Sachbeschreibungen wurden am 31.12.2026 als veröffentlichungsrechtlich vertretbar bewertet; diese Bewertung gilt nicht für Herstellerprogramme, Handbücher oder fremde Originalaufzeichnungen. Diese Wiki enthält nur benutzerbezogene Funktionsbeschreibungen und das ECU-/Prüfstatusinventar, keine vollständigen Profildateien.

Private Referenzaufzeichnungen, interne Protokollanalysen, vollständige Entwicklungsquellcodes, proprietäre Herstellerdateien und fremde Softwarepakete gehören **nicht** in die öffentliche Wiki. Auch eine vom Benutzer bereitgestellte Datei ist nicht automatisch zur Veröffentlichung freigegeben. Freigegebene synthetische Beispiele sind als solche zu kennzeichnen.

Screenshots dürfen nur aus der tatsächlich laufenden Anwendung stammen und müssen Version, Sprache und Datenquelle korrekt beschreiben. Replay oder Simulation darf nicht als Live-Fahrzeugmessung erscheinen. Persönliche Informationen vor Veröffentlichung entfernen; die Herkunft eines Bildes oder einer Testaufzeichnung nicht durch die Bearbeitung verfälschen.

## Kontakt und Korrekturen

Bei unklaren Rechten keine betroffenen Dateien öffentlich hochladen. Zunächst über das Projekt eine Klärung anfragen, ohne vertrauliches Material anzuhängen. Gemeldete Fehler in Urheber- oder Herkunftshinweisen sollen mit genauer Datei-/Seitenangabe geprüft werden. Das verbindliche Projektmodell ist die kostenlose Closed-Source-Bereitstellung. Daraus folgt keine zusätzliche Freigabe fremder Daten, Aufzeichnungen oder Herstellerdateien.

---

[Wiki](Home.md) · [English](EN-Copyright-and-licensing.md) · [Zurück: Versionshistorie](DE-Versionshistorie.md)


Die Pakete bewahren die unveränderten Lizenz- und Hinweistexte der tatsächlich verwendeten .NET-/WindowsDesktop-Laufzeit, des WebView2-SDK und von System.IO.Ports im Ordner `licenses/` auf. Die feste WebView2-Laufzeit enthält zusätzlich ihre Herstellerdateien und die beigefügte Anzeige der Drittanbieterhinweise. Die Stückliste (SBOM) nennt auch die ausschließlich im Setup enthaltenen Komponenten. Eine Stückliste ersetzt keine Lizenzfreigabe.

0.1.23: SQLite stammt aus Windows; PDF verwendet die vorhandene WebView2-Engine. FTDI/CH340/CH341 werden nicht mitgeliefert. Der frühere pauschale Vorbehalt zu Profil-/DTC-/Grafikrechten ist durch die konkrete Prüfung vom 31.12.2026 ersetzt.


## Nutzungs- und Haftungshinweis

SDS Doctor ist eine unabhängig entwickelte, kostenlos bereitgestellte Motorrad-Diagnosesoftware und kein offizielles Diagnoseprodukt der Suzuki Motor Corporation.

Die Software befindet sich in der Entwicklungs- und Erprobungsphase. Eine fehlerfreie Funktion sowie die vollständige Kompatibilität mit allen aufgeführten Fahrzeugen und Steuergeräten können nicht garantiert werden.

Die Anwendung ersetzt weder die Herstellervorgaben noch eine fachgerechte Fahrzeugdiagnose.

Der Anwender ist für die sachgemäße Verwendung der Software und die Einhaltung der erforderlichen Sicherheitsmaßnahmen verantwortlich.

Gesetzlich zwingende Haftungsansprüche bleiben unberührt.

Dieser Nutzungshinweis wurde noch nicht anwaltlich geprüft.

## Schrift in den Offline-Handbüchern

Die vollständigen PDF-Benutzerhandbücher enthalten eingebettete Teilmengen der Bitstream-Vera-Schrift. Der unveränderte Lizenztext liegt in `help/Bitstream-Vera-License.txt` und im Anwendungspaket zusätzlich unter `licenses/Bitstream-Vera-License.txt`. ReportLab und markdown-it-py dienen nur der Dokumentationserstellung und sind keine Laufzeitabhängigkeiten der Anwendung. Die innerhalb der Anwendung erstellten Diagnoseberichte verwenden weiterhin die WebView2-Druckengine.

## Komponentenbedingungen und Quellenstand 31.12.2026

Die Rechte- und Lizenzprüfung vom 31.12.2026 bewertet die Veröffentlichung des geprüften technischen Profil-/DTC-Bestands und der benannten Komponenten mit den ergänzten Lizenzunterlagen als vertretbar. Inno Setup 6.7.4 erlaubt auch kommerzielle Nutzung. Microsoft-WebView2-Bedingungen und SmartScreen-/Datenschutzhinweise sind im Paket und in der Zustimmung enthalten; die vollständigen Inno-angepassten is7z-Quellen werden mitgeliefert. Die Namenssuche ergab keinen identischen Treffer für SDS Doctor; ältere SDS-Marken begründen ein verbleibendes Kennzeichenrisiko. Es wird keine weltweite Markenfreiheit oder anwaltliche Garantie behauptet.

Die Nutzung erfordert Zustimmung zu den angezeigten Komponentenbedingungen. Die Microsoft-Bedingungen sind vollständig auf Deutsch/Englisch beigefügt. SDS Doctor enthält mit WebView2 Microsoft Defender SmartScreen; dabei werden Endnutzerinformationen an Microsoft übermittelt. Details: [Microsoft-Datenschutz](https://aka.ms/privacy) und [SmartScreen](https://learn.microsoft.com/en-us/microsoft-edge/privacy-whitepaper#smartscreen). Evergreen aktualisiert sich automatisch, die feste Runtime durch neue Anwendungspakete.

Die Rechte zum Ändern und Austauschen von is7z sowie zum Reverse Engineering zum Debuggen solcher Änderungen bleiben erhalten. Die vollständigen Inno-angepassten Quellen liegen im Anwendungspaket unter `licenses/is7z-inno-25.01-source.zip`, Bauhinweise unter `licenses/is7z-SOURCE.md`. Der separate eigene Programmquellcode bleibt privat. [Passender Drittanbieter-Quellstand](https://github.com/jrsoftware/is7z/tree/889d8a21719ba7f375a967f168cb4e3fd45ffb78).

Die Prüfung erlaubt keine Mitverteilung von Suzuki-Software, Originalhandbüchern oder Herstellerlogos. Eine Herstellerfreigabe und eine neue Fahrzeugabnahme werden nicht behauptet.
