# Diagnoseadapter

**SDS Doctor 0.1.23 – öffentliche Beta.** Kostenlose kompilierte Windows-Anwendung; Quellcode privat. [Release und Prüfsummen](https://github.com/Xbrrudi/SDS-Doctor/releases/tag/v0.1.23). Verbindung über geeignetes **USB-KKL-Interface** oder **Bluetooth über geeignete ELM327-/Veepeak-Adapter mit seriellem Windows-SPP/COM-Port**. Reine BLE-Geräte ohne seriellen Port sind damit nicht zugesagt.

Der Katalog enthält **84 ECU-Profile**, keine 84 praktisch geprüften Motorräder. Weitere Windows-10/11-Systeme und Motorräder werden während der öffentlichen Beta geprüft. Automatisierte Tests, Aufzeichnungen, Besitzerberichte und noch ungeprüfte Profile bleiben getrennt. Keine neuen realen Stellgliedfreigaben.

[Setup](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Setup-win-x64.exe) · [Portable](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Portable-win-x64.zip) · [SHA256](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SHA256SUMS.txt) · [Handbuch DE](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-DE.pdf) · [Manual EN](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-EN.pdf)

---

[Wiki](Home.md) · [English](EN-Diagnostic-adapters.md) · [Zurück: Unterstützte Motorräder](DE-Unterstuetzte-Motorraeder.md) · [Weiter: Live-Daten](DE-Live-Daten.md)

## Unterstützte Adapterwege

SDS Doctor verwendet serielle Adapter für Suzuki SDS / K-Line. Ein OBD-Stecker oder der Markenname eines Adapters allein belegt keine Kompatibilität. CAN-Diagnose und reine Bluetooth-LE-Geräte ohne seriellen Windows-Port werden von diesen Adapterwegen nicht zugesagt.

| Adapter | Windows-Anbindung | Voraussetzung | Aussage des Adaptertests |
|---|---|---|---|
| USB-KKL | USB / virtueller COM-Port | Bestätigtes FTDI-Interface 0403:6001, passendes Fahrzeugkabel | Öffnen des Ports mit 10400 Baud, 8N1; keine ECU-Abfrage |
| Veepeak / ELM327 | Serieller Bluetooth-SPP-Port | Kopplung in Windows, ausgehender COM-Port und passende Firmware | ELM-Kennung und Versorgungsspannungsantwort; keine ECU-Verbindung bestätigt |

Der in der Referenz implementierte Verbindungsweg wurde mit simulierten seriellen Antworten geprüft. KKL-Signaltiming und Firmwareverhalten des konkreten ELM-Geräts, besonders bei langen Antworten, müssen am Fahrzeug validiert werden. Die vorhandene C90-Leerlaufaufzeichnung ist keine allgemeine Adapterfreigabe.

## USB-KKL und FTDI-Treiber

Adapter anstecken und im Windows-Geräte-Manager unter den seriellen Anschlüssen nachsehen. Wenn kein funktionsfähiger COM-Port erscheint, den für das konkrete FTDI-Gerät vorgesehenen Treiber aus einer vertrauenswürdigen Herstellerquelle verwenden. Diese Wiki enthält kein Treiberpaket und fordert keine Installation beliebiger Fremdtreiber.

**Adapter** zeigt sämtliche erkannten Ports. Nur ein bestätigtes FTDI-Interface erhält die KKL-Freigabe; ein nur über die Registry sichtbarer Anschluss wird nicht automatisch als FTDI behandelt. Bei genau einem geeigneten FTDI-Port kann dieser vorausgewählt werden. Bestehende gültige Auswahlen bleiben erhalten.

## Veepeak / ELM327

Gerät in Windows koppeln und den **ausgehenden** seriellen Bluetooth-Port bestimmen. Ein zusätzlicher eingehender Port kann ebenfalls sichtbar sein, muss aber nicht zum Adapter führen. Unterstützte PC-seitige Baudraten sind 9600, 38400 und 115200; sie sind nicht mit der K-Line-Fahrzeugbaudrate gleichzusetzen. Bei Unsicherheit die Adapterunterlagen prüfen.

**Adapter testen** muss die ELM-Kennung erhalten. Der Test allein beweist weder funktionierende Fahrzeugverkabelung noch eine SDS-Verbindung. Meldet die Anwendung eine fehlende ELM-Eingabeaufforderung, werden keine weiteren Befehle in die unklare Kommunikationslage gestellt. Verbindung geordnet beenden und Ursache klären.

## Portwechsel und Automatik

Die Liste wird auf der Adapterseite etwa jede Sekunde aktualisiert. Einstecken oder Ausstecken aktualisiert die Auswahl und öffnet allein keinen Port. Eine aktivierte Verbindungsautomatik kann hingegen den zuletzt erfolgreich mit der ECU verwendeten Adapter erneut ansprechen.

Die Automatik speichert Adaptertyp, Port, Baudrate und verfügbare Hardwarekennung erst nach erfolgreicher ECU-Erkennung. Bei einem Verlust wird nach einem fehlgeschlagenen Versuch fünf Sekunden gewartet und nur dieser gespeicherte Anschluss erneut versucht. Geänderte Hardwarekennungen werden nicht stillschweigend übernommen. **Trennen**, Ausschalten der Automatik, Adaptertest oder Wechsel zur Wiedergabe beenden den Wiederverbindungszyklus. Ein Stellgliedtest wird durch Wiederverbindung niemals erneut gestartet.

## Treiber bei Setup, Update und Deinstallation

Der optionale FTDI-Schritt im Windows-Setup bietet nur einen Hersteller-Informations-/Downloadlink. Er installiert und überschreibt keine Treiber. Falls ein Treiber fehlt, zuerst Windows Update bzw. die [offizielle FTDI-VCP-Seite](https://ftdichip.com/drivers/vcp-drivers/) für das tatsächliche Gerät verwenden. Keine pauschale Weitergabeberechtigung für FTDI-Pakete wird behauptet. Ein Setup darf einen vorhandenen neueren passenden Treiber nicht absichtlich zurückstufen und darf Windows-Signatur-/Treiberprüfungen nicht abschalten.

Beim Aktualisieren oder Entfernen von SDS Doctor einen funktionierenden gemeinsam verwendeten Treiber nicht ohne eigenen Grund entfernen. Das könnte andere Programme und Geräte betreffen. Nach einem Treiberwechsel COM-Port und Hardwarekennung erneut prüfen; alte Verbindungsdaten allein beweisen nicht, dass derselbe Adapter verfügbar ist.

## Screenshot

![Adapterseite](images/de-adapter.png)

*Adapterseite der tatsächlich laufenden C#-Anwendung SDS Doctor 0.1.23, Deutsch: WebView2-CapturePreview aus dem Produktions-MainWindow mit WinForms und Fixed WebView2 159.0.4402.78. Der Sitzungskontext stammt aus „SIMULATION - GSX-R750 K9 - APS Fehler.SDS“. Die Ansicht bestätigt keine physische Adapter- oder Fahrzeugvalidierung.*

---

[Wiki](Home.md) · [English](EN-Diagnostic-adapters.md) · [Zurück: Unterstützte Motorräder](DE-Unterstuetzte-Motorraeder.md) · [Weiter: Live-Daten](DE-Live-Daten.md)
