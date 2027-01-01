# Diagnoseberichte, PDF und Druck

**SDS Doctor 0.1.23 – öffentliche Beta.** Kostenlose kompilierte Windows-Anwendung; Quellcode privat. [Release und Prüfsummen](https://github.com/Xbrrudi/SDS-Doctor/releases/tag/v0.1.23). Verbindung über geeignetes **USB-KKL-Interface** oder **Bluetooth über geeignete ELM327-/Veepeak-Adapter mit seriellem Windows-SPP/COM-Port**. Reine BLE-Geräte ohne seriellen Port sind damit nicht zugesagt.

Der Katalog enthält **84 ECU-Profile**, keine 84 praktisch geprüften Motorräder. Weitere Windows-10/11-Systeme und Motorräder werden während der öffentlichen Beta geprüft. Automatisierte Tests, Aufzeichnungen, Besitzerberichte und noch ungeprüfte Profile bleiben getrennt. Keine neuen realen Stellgliedfreigaben.

[Setup](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Setup-win-x64.exe) · [Portable](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Portable-win-x64.zip) · [SHA256](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SHA256SUMS.txt) · [Handbuch DE](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-DE.pdf) · [Manual EN](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-EN.pdf)

---

Entwicklungsstand 0.1.23. Die native PDF-Erzeugung wird lokal mit WebView2 geprüft; ein bestandener PDF-Test ist kein Nachweis eines erfolgreichen Papierdrucks.

Unter **Diagnosebericht** das Fahrzeug und die gewünschten Abschnitte auswählen: Fahrzeug und Quelle, Fehler und Status, aktuelle Messwerte, Freeze-Frames, Historie, Stellgliedereignisse, Aufzeichnungsvergleich und eigene Bemerkungen. Für einen Vergleich zuvor zwei Aufzeichnungen laden und den Vergleich erstellen. Die laufende Diagnose bzw. Wiedergabe liefert die übrigen aktuellen Diagnosedaten. Prüfen, ob das ausgewählte Fahrzeug zur tatsächlichen ECU-Kennung passt.

**PDF speichern** erzeugt lokal ein PDF. **Berichtsvorschau** öffnet ein eigenes Berichtsfenster mit PDF-Speicherung und Druckvorschau. Der Druckdialog erfordert die Auswahl bzw. Bestätigung durch den Anwender. Es werden keine Berichte automatisch gedruckt oder versendet.

Berichte verwenden A4, wiederholte Tabellenköpfe sowie Versions- und Seitenangaben. Sprache, Datenquelle und Zeitpunkt werden dokumentiert. Wiedergabe und Simulation bleiben als solche bezeichnet. Beschreibungen und Statusanzeigen werden übersetzt; ECU-Kennungen, Fehlercodes und Rohdaten bleiben unverändert. Ein Fehlercode beweist keinen Bauteildefekt. Eine Protokollbestätigung beweist keine mechanische Rückstellung.

Erstellte Berichte werden in der lokalen Historie gespeichert; bei PDF-Ausgabe mit zugehöriger PDF-Datei. Fahrzeugdaten und Bemerkungen können privat sein. Vor einer Weitergabe prüfen. Berichte und Druck funktionieren ohne Internetzugang, wenn die lokale Anwendung und ihre WebView2-Laufzeit vollständig installiert sind.

Der Abschnitt Historie enthält zusätzlich die zusammengefasste Fehlerhistorie des ausgewählten Fahrzeugs über den gesamten gespeicherten Zeitraum. Der Datumsfilter begrenzt die Ereignisliste, nicht diese ausdrücklich beschriftete Gesamtübersicht. Unbekannte Zeitpunkte älterer Aufzeichnungen bleiben leer. Die aktuelle Fehlerliste stammt dagegen aus der geöffneten Diagnosesitzung.

Ein übernommener Aufzeichnungsvergleich enthält neben Diagrammen und Statistik getrennte Fehler-, Freeze-Frame- und Stellgliedereignisse von A und B. Die Historien-Datumsgrenzen entsprechen lokalen Kalendertagen.

![SDS Doctor 0.1.23](images/de-reports.png)

Tatsächliche laufende Anwendung, synthetische SIMULATION-Daten; kein Fahrzeugtest.

Für einen Bericht aus gespeicherten Fahrzeugdaten die geladene Diagnosesitzung schließen und das Fahrzeug auswählen. Ohne geöffnete Sitzung werden Fahrzeugkennung und gespeicherte Freeze-Frames aus der gefilterten Historie verwendet. Stellgliedereignisse berücksichtigen denselben Zeitraum und die vollständige ausgewählte Ereignisliste bis zur dokumentierten 10000er-Grenze. Eine gespeicherte Beobachtung wird nicht als neue ECU-Antwort ausgegeben.
