# Fehlerspeicher

**SDS Doctor 0.1.23 – öffentliche Beta.** Kostenlose kompilierte Windows-Anwendung; Quellcode privat. [Release und Prüfsummen](https://github.com/Xbrrudi/SDS-Doctor/releases/tag/v0.1.23). Verbindung über geeignetes **USB-KKL-Interface** oder **Bluetooth über geeignete ELM327-/Veepeak-Adapter mit seriellem Windows-SPP/COM-Port**. Reine BLE-Geräte ohne seriellen Port sind damit nicht zugesagt.

Der Katalog enthält **84 ECU-Profile**, keine 84 praktisch geprüften Motorräder. Weitere Windows-10/11-Systeme und Motorräder werden während der öffentlichen Beta geprüft. Automatisierte Tests, Aufzeichnungen, Besitzerberichte und noch ungeprüfte Profile bleiben getrennt. Keine neuen realen Stellgliedfreigaben.

[Setup](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Setup-win-x64.exe) · [Portable](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Portable-win-x64.zip) · [SHA256](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SHA256SUMS.txt) · [Handbuch DE](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-DE.pdf) · [Manual EN](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-EN.pdf)

---

[Wiki](Home.md) · [English](EN-Fault-memory.md) · [Zurück: Live-Daten](DE-Live-Daten.md) · [Weiter: Freeze-Frames](DE-Freeze-Frames.md)

## Letzte Antwort und Fehlerverlauf unterscheiden

**Fehlerspeicher** zeigt einerseits die letzte gültige DTC-Antwort und andererseits den bisherigen Verlauf. **Keine DTC-Antwort** bedeutet, dass der Fehlerzustand nicht bestätigt ist. Erst eine gültige leere Antwort darf als „Keine Fehler gemeldet“ erscheinen. Eine ECU-Kennung oder laufende Live-Werte ersetzen keine Fehlerabfrage.

Ein Fehlercode wird mit Status, Kategorie, Zusatz und verfügbarer Definition angezeigt. Die Kategorien **Aktuell**, **Früher**, **Wartend (Profil prüfen)** und **Nicht klassifiziert** beruhen auf den vorhandenen SDS-Statusregeln. H/L wird nicht pauschal als elektrische Ursache interpretiert. Ein unbekannter Code bleibt unbekannt; eine Fehlermeldung allein beweist keine defekte Komponente.

Der Verlauf gruppiert nach ECU, Sitzungsabschnitt und Code. Auswahl eines Fehlers zeigt Statusvarianten, erste/letzte Meldung, Häufigkeit und zugeordnete Freeze-Frames. Filter reduzieren nur die Ansicht, nicht die Diagnoseaufzeichnung. **Nicht erneut gemeldet** beweist keine erfolgreiche Reparatur. Bei fehlender aktueller Antwort bleibt die Historie als Historie erhalten.

## Lesen und Freeze-Frames

Während einer unterstützten Live-Sitzung wird der Fehlerspeicher ungefähr alle zwei Sekunden gelesen. Für die C90 mit exakt **32920-10F1** existiert eine getrennte experimentelle Lesevariante. Sie wird erst nach gültigen Live-Daten versucht. Eine fehlende, abgelehnte oder formal ungültige Antwort beendet weitere C90-DTC-Versuche für diesen Sitzungsabschnitt; es wird kein leerer Speicher behauptet.

Ein Freeze-Frame wird nur anhand passender ECU, Sitzung und explizitem gemeldeten Fehlercode zugeordnet. Siehe [Freeze-Frames](DE-Freeze-Frames.md). Die Reihenfolge von Meldungen erlaubt allein keine Aussage zur tatsächlichen Ursache.

## Experimentelle C90-Löschfunktion

Das Löschen ist auf die exakt erkannte **C90-ECU 32920-10F1** begrenzt und noch nicht physisch am Fahrzeug validiert. Andere Profile erhalten keine allgemeine Löschfreigabe. Es gelten mindestens:

- Aktive passende Live-Verbindung, frische Motor-aus-/Gang-0-Daten und gültige aktuelle DTC-Antwort mit Fehlern.
- Kein laufender Werkstatttest, kein offener Rückstellzustand und kein bereits laufender Löschauftrag.
- Ausdrückliche Bestätigung durch den Benutzer.
- Erfolgreiche lokale Sicherung des Diagnoseexports im Unterordner `DTC-Archiv` des angezeigten Aufnahmeorts und aktive Live-Aufzeichnung vor dem Auftrag.

Vor dem einmaligen Löschversuch werden DTC-Zustand und Live-Bedingungen erneut geprüft. Danach wird der Fehlerspeicher separat nachgelesen. **Nur ein exaktes positives ACK zusammen mit einer gültigen leeren Nachleseantwort bestätigt den Löschvorgang.** ACK mit verbliebenen Fehlern bedeutet keine Fehlerfreiheit. Timeout oder Kommunikationsabbruch führen zu „nicht bestätigt“, ohne automatische Wiederholung. Der zuvor erfasste Fehlerverlauf bleibt erhalten.

Vor dem Löschen Diagnose sichern und Reparatur-/Werkstattvorgaben beachten. Eine fehlende Freigabe nicht durch Manipulation von Profilen, Rohdaten oder gespeicherten Einstellungen umgehen. Zum Melden eines Problems ist der gesicherte Diagnoseexport hilfreicher als wiederholtes Löschen.

## Screenshot

![Fehlerspeicher im Replay](images/de-fehler.png)

*Fehleransicht der tatsächlich laufenden C#-Anwendung SDS Doctor 0.1.23, Deutsch: WebView2-CapturePreview aus dem Produktions-MainWindow mit WinForms und Fixed WebView2 159.0.4402.78. Quelle ist die synthetische Datei „SIMULATION - GSX-R750 K9 - APS Fehler.SDS“. Fehler und Snapshots dienen der Software-Demonstration; kein neuer Fahrzeugtest.*

---

[Wiki](Home.md) · [English](EN-Fault-memory.md) · [Zurück: Live-Daten](DE-Live-Daten.md) · [Weiter: Freeze-Frames](DE-Freeze-Frames.md)

## Funktionen 0.1.23 – weitere praktische Prüfung in der öffentlichen Beta
Identische Fehler werden über erneute Verbindungen hinweg nach ECU, Code und Beschreibungsvariante zusammengefasst. Die ursprünglichen Sitzungsgruppen, Statusbytes und Freeze-Frame-Verknüpfungen bleiben erhalten. Häufigkeit bezeichnet die Anzahl der Abfragen mit diesem Fehler. Ein nicht mehr gemeldeter Fehler bleibt in der Historie sichtbar. Der neue Klartextkatalog erweitert die Anzeige; allgemeine Suzuki-C-Code-Kandidaten gelten nicht als fahrzeugspezifisch bestätigt. Ein Fehlercode beweist keinen defekten Bauteil.

## Zuordnung von P0130 und P0135

DTC-Korrektur vom 31.12.2026: Die unbelegte Kandidatenzuordnung P0135 → C45 wurde entfernt. P0135 → C44 sowie die modellabhängigen Kandidaten P0130 → C44/C45 bleiben erhalten. P0135 bezeichnet den Heizkreis der Lambdasonde Bank 1, Sensor 1; P0130 den zugehörigen Sensorkreis. Allgemeine C-Code-Kandidaten ersetzen keine Bestätigung für die konkrete ECU.
