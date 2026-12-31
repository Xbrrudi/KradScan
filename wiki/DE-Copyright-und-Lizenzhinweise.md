# Copyright und Lizenzhinweise

[Wiki](Home.md) · [English](EN-Copyright-and-licensing.md) · [Zurück: Versionshistorie](DE-Versionshistorie.md)

## Projekt und Urhebervermerk

Der vorhandene Projektvermerk lautet **© 2026 Xbrrudi – SDS Doctor**. Das Projekt ist in der Anwendung unter [github.com/Xbrrudi/SDS-Doctor](https://github.com/Xbrrudi/SDS-Doctor) eingetragen. Diese lokale Wiki und der Entwicklungsstand 0.1.23 werden erst nach ausdrücklicher Freigabe veröffentlicht.

**SDS Doctor ist kostenlos und Closed Source.** Der Programmquellcode wird nicht öffentlich bereitgestellt. Die kostenlose Bereitstellung räumt keine Open-Source-Rechte am Quellcode ein; es wird keine MIT-, GPL- oder vergleichbare Projektlizenz behauptet. Die konkrete Nutzung und Weitergabe richten sich nach den Bedingungen des ausdrücklich freigegebenen Pakets. Rechte und Lizenzbedingungen Dritter bleiben davon unabhängig.

## Bestandteile Dritter

Die Anwendung verwendet .NET und Microsoft WebView2 sowie gegebenenfalls weitere im Paket aufgeführte Komponenten. Für diese gelten die jeweiligen Hersteller- und Paketlizenzbedingungen. Lizenztexte und Hinweise aus dem tatsächlich ausgelieferten Paket erhalten und bei dessen Weitergabe mitführen. Diese Wiki enthält keine pauschale Lizenzzusage im Namen von Microsoft oder anderer Rechteinhaber.

Suzuki, SDS, FTDI, Veepeak, ELM327 und weitere genannte Produkt-/Herstellernamen dienen der sachlichen Beschreibung von Fahrzeugen oder Schnittstellen. Rechte an Namen und Marken verbleiben bei den jeweiligen Inhabern. Es wird keine offizielle Herstellerverbindung, Zertifizierung oder Freigabe behauptet.

## Profile, Aufzeichnungen und Screenshots

Technische Laufzeitdefinitionen beruhen auf dem bisherigen Projektbestand und bereitgestellten Daten. Ihre Aufbereitung klärt die Herkunfts-, Lizenz- oder Datenbankrechte nicht abschließend. Die Rechteprüfung vor einer öffentlichen Distribution bleibt erforderlich. Diese Wiki enthält nur benutzerbezogene Funktionsbeschreibungen und das ECU-/Prüfstatusinventar, keine vollständigen Profildateien.

Private Referenzaufzeichnungen, interne Protokollanalysen, vollständige Entwicklungsquellcodes, proprietäre Herstellerdateien und fremde Softwarepakete gehören **nicht** in die öffentliche Wiki. Auch eine vom Benutzer bereitgestellte Datei ist nicht automatisch zur Veröffentlichung freigegeben. Freigegebene synthetische Beispiele sind als solche zu kennzeichnen.

Screenshots dürfen nur aus der tatsächlich laufenden Anwendung stammen und müssen Version, Sprache und Datenquelle korrekt beschreiben. Replay oder Simulation darf nicht als Live-Fahrzeugmessung erscheinen. Persönliche Informationen vor Veröffentlichung entfernen; die Herkunft eines Bildes oder einer Testaufzeichnung nicht durch die Bearbeitung verfälschen.

## Kontakt und Korrekturen

Bei unklaren Rechten keine betroffenen Dateien öffentlich hochladen. Zunächst über das Projekt eine Klärung anfragen, ohne vertrauliches Material anzuhängen. Gemeldete Fehler in Urheber- oder Herkunftshinweisen sollen mit genauer Datei-/Seitenangabe geprüft werden. Das verbindliche Projektmodell ist die kostenlose Closed-Source-Bereitstellung. Daraus folgt keine zusätzliche Freigabe fremder Daten, Aufzeichnungen oder Herstellerdateien.

---

[Wiki](Home.md) · [English](EN-Copyright-and-licensing.md) · [Zurück: Versionshistorie](DE-Versionshistorie.md)


Die Pakete bewahren die unveränderten Lizenz- und Hinweistexte der tatsächlich verwendeten .NET-/WindowsDesktop-Laufzeit, des WebView2-SDK und von System.IO.Ports im Ordner `licenses/` auf. Die feste WebView2-Laufzeit enthält zusätzlich ihre Herstellerdateien und die beigefügte Anzeige der Drittanbieterhinweise. Die Stückliste (SBOM) nennt auch die ausschließlich im Setup enthaltenen Komponenten. Eine Stückliste ersetzt keine Lizenzfreigabe.

0.1.23: SQLite stammt aus Windows; PDF verwendet die vorhandene WebView2-Engine. FTDI/CH340/CH341 werden nicht mitgeliefert. Weitergaberechte an Profilen/DTC-Daten/Grafiken sind vor Veröffentlichung gesondert zu bestätigen.


## Nutzungs- und Haftungshinweis

SDS Doctor ist eine unabhängig entwickelte, kostenlos bereitgestellte Motorrad-Diagnosesoftware und kein offizielles Diagnoseprodukt der Suzuki Motor Corporation.

Die Software befindet sich in der Entwicklungs- und Erprobungsphase. Eine fehlerfreie Funktion sowie die vollständige Kompatibilität mit allen aufgeführten Fahrzeugen und Steuergeräten können nicht garantiert werden.

Die Anwendung ersetzt weder die Herstellervorgaben noch eine fachgerechte Fahrzeugdiagnose.

Der Anwender ist für die sachgemäße Verwendung der Software und die Einhaltung der erforderlichen Sicherheitsmaßnahmen verantwortlich.

Gesetzlich zwingende Haftungsansprüche bleiben unberührt.

Dieser Nutzungshinweis wurde noch nicht anwaltlich geprüft.

## Schrift in den Offline-Handbüchern

Die vollständigen PDF-Benutzerhandbücher enthalten eingebettete Teilmengen der Bitstream-Vera-Schrift. Der unveränderte Lizenztext liegt in `help/Bitstream-Vera-License.txt` und im Anwendungspaket zusätzlich unter `licenses/Bitstream-Vera-License.txt`. ReportLab und markdown-it-py dienen nur der Dokumentationserstellung und sind keine Laufzeitabhängigkeiten der Anwendung. Die innerhalb der Anwendung erstellten Diagnoseberichte verwenden weiterhin die WebView2-Druckengine.
