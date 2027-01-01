# Unterstützte Motorräder

**SDS Doctor 0.1.23 – öffentliche Beta.** Kostenlose kompilierte Windows-Anwendung; Quellcode privat. [Release und Prüfsummen](https://github.com/Xbrrudi/SDS-Doctor/releases/tag/v0.1.23). Verbindung über geeignetes **USB-KKL-Interface** oder **Bluetooth über geeignete ELM327-/Veepeak-Adapter mit seriellem Windows-SPP/COM-Port**. Reine BLE-Geräte ohne seriellen Port sind damit nicht zugesagt.

Der Katalog enthält **84 ECU-Profile**, keine 84 praktisch geprüften Motorräder. Weitere Windows-10/11-Systeme und Motorräder werden während der öffentlichen Beta geprüft. Automatisierte Tests, Aufzeichnungen, Besitzerberichte und noch ungeprüfte Profile bleiben getrennt. Keine neuen realen Stellgliedfreigaben.

[Setup](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Setup-win-x64.exe) · [Portable](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Portable-win-x64.zip) · [SHA256](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SHA256SUMS.txt) · [Handbuch DE](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-DE.pdf) · [Manual EN](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-EN.pdf)

---

[Wiki](Home.md) · [English](EN-Supported-motorcycles.md) · [Zurück: Erste Schritte](DE-Erste-Schritte.md) · [Weiter: Diagnoseadapter](DE-Diagnoseadapter.md)

## Exakte ECU-Kennung statt Modellvermutung

SDS Doctor enthält 84 ECU-Profile für Suzuki SDS / K-Line. Die Anwendung ordnet die **tatsächlich empfangene Steuergerätekennung** exakt zu. Die Liste ist ein Profilinventar, keine pauschale Fahrzeugfreigabe. Bei unbekannter Kennung wird kein ähnliches Profil geraten. Für 79 statische Profile ist im Katalog kein bestätigter Modellname hinterlegt; hier werden bewusst keine Modell- oder Baujahrszuordnungen erfunden.

| Stufe | Anzahl | Tatsächlicher Nachweis und Grenze |
|---|---:|---|
| Fahrzeug-Kernprofil | 1 | C90-Leerlaufaufzeichnung der Referenzversion; keine vollständige Funktions- oder Fahrtvalidierung der C#-Version |
| Replay-Kernprofil | 4 | Kernmesswerte anhand bereitgestellter SDS-Aufzeichnungen geprüft; kein eigener physischer Fahrzeugtest |
| Statisches Profil | 79 | Technische Definition vorhanden; kein bestätigter Live-Messwertbetrieb |

Die Stufen betreffen den Decoder-Nachweis, nicht alle denkbaren Diagnosefunktionen. DTC-Zugriff, Freeze-Frames, Adapterkommunikation und Schreibfunktionen benötigen jeweils eigene Bestätigung. Erfolgreiche synthetische Beispiele erhöhen den Fahrzeug-Prüfstatus nicht.

## Besonderheiten der C90

Für **Suzuki Intruder C90 (2007), ECU 32920-10F1**, liegen ausgewählte Leerlauf-Kernwerte aus einer tatsächlichen Fahrzeugaufzeichnung vor. Die Temperatur wird als **Öltemperatur** angezeigt. Die Neutralstellung wurde im Leerlauf geprüft. Die Gangzuordnung 1–5 ist noch nicht bei Fahrt bestätigt. Ein SDS-Geschwindigkeitssignal wird für dieses Profil nicht zugesagt. C90-Fehlerspeicherzugriff, Löschfunktion und PAIR-Werkstattpfad sind weiterhin experimentell und nicht durch diese Leerlaufmessung physisch validiert.


Besitzeraufzeichnungen vom 28.12.2026 enthalten Gang 1/2, passende Neutralzustände und zwei PAIR-ACK-Verläufe; hörbares Schalten wurde vom Besitzer gemeldet. Dies sind Aufzeichnungs-/Besitzerbelege des damaligen Stands, keine neue physische 0.1.23-Abnahme. Fahrtkalibrierung, mechanische Rückstellung und sämtliche Funktionen bleiben gesondert zu prüfen.

## Vollständiger Profilbestand

Die Tabelle übernimmt nur ECU, Modellname und Prüfstatus aus dem Laufzeitkatalog. Sie enthält keine Herstellerdateien oder internen Protokollanalysen.

| ECU | Modell laut Katalog | Prüfstatus |
|---|---|---|
| 32910-10G0 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32910-31H0 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-01H0 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-01H1 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-01HR | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-03H0 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-05H0 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-05H3 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-06G4 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-06G5 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-06H1 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-06H4 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-10F0 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-10F1 | Suzuki Intruder C90 (2007) | Leerlauf-Kernwerte: Referenz; PAIR hörbar + ACK: Besitzerbericht; neue Beta-Abnahme offen |
| 32920-10G0 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-10G1 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-10GA | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-10GB | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-10GG | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-10GK | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-11H0 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-12F0 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-12H0 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-12HA | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-13G0 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-13G1 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-14G0 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-15G0 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-15H0 | GSX-1300R K8 | Aufzeichnung: Kernwerte geprüft |
| 32920-15H2 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-16G0 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-16G1 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-16GD | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-16GE | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-16H0 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-17G0 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-18G0 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-18H0 | GSF-650S K9 | Aufzeichnung: Kernwerte geprüft |
| 32920-18H2 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-18H3 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-20H0 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-21H0 | GSX-R1000 K7 | Aufzeichnung: Kernwerte geprüft |
| 32920-21H2 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-21HR | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-22H0 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-22H2 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-23H0 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-23H2 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-26G0 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-26G1 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-27G0 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-27GA | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-27GC | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-28H0 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-29G0 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-31G0 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-31H0 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-33H0 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-37H0 | GSX-R750 K9 | Aufzeichnung: Kernwerte geprüft |
| 32920-37H2 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-37HR | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-39H0 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-40H0 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-40H1 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-40H2 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-41F0 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-41F1 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-41FA | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-41FB | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-41FC | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-41G0 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-41GR | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-42F4 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-44F0 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-44G0 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-44GA | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-44H0 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-44H2 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-45G0 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-48G0 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-48G1 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 32920-48G5 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 55600-10G0 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |
| 55600-27G0 | Nicht bestätigt | Statisch: kein Fahrzeug-/Replay-Nachweis |

## Ein anderes Fahrzeug prüfen lassen

Unter **Fahrzeugprofile** kann nach der exakten Kennung gesucht werden. Für eine Erweiterung sind reproduzierbare Diagnoseaufzeichnungen und sichere Angaben zum Fahrzeug hilfreicher als die Annahme gleicher Daten aufgrund eines ähnlichen Modellnamens. Vorgehen und Datenschutz stehen unter [Projekt unterstützen](DE-Projekt-unterstuetzen.md). Es gibt keine automatische Veröffentlichung oder Freigabe neuer Profile durch einen Upload.

---

[Wiki](Home.md) · [English](EN-Supported-motorcycles.md) · [Zurück: Erste Schritte](DE-Erste-Schritte.md) · [Weiter: Diagnoseadapter](DE-Diagnoseadapter.md)


## Public Beta: Werkstatt-Testmodus

Einstellungen → Werkstatt-Testmodus → Werkstatt-Testmodus aktivieren. Den Warnhinweis lesen und ausdrücklich die Checkbox bestätigen; erst dann ist „Testmodus aktivieren“ bedienbar. Standardmäßig deaktiviert. Die Bestätigung gilt nur für die aktuelle Verbindung und verfällt bei Programmneustart, Verbindungsabbruch und neuer Verbindung. Sie wird nicht dauerhaft gespeichert. Deaktivieren folgt bei laufendem Test weiterhin dem bestehenden Abbruch-/Rückstellpfad.

„Stellgliedtests“ bleibt auch ohne Verbindung sichtbar. Die Simulation ist unabhängig vom Werkstattmodus verfügbar. Der Modus erweitert keine realen Befehlsfreigaben: Nur das vorhandene C90-PAIR-Profil zur exakten ECU 32920-10F1 kommt weiterhin infrage, zusätzlich zu frischen Live-Freigabedaten, stehendem Fahrzeug, Motor aus, Leerlauf, Zeitlimit und automatischer Überwachung. Alle 398 Zuordnungen bleiben erhalten; weitere Aktionen sind Simulation.

Der Eigentümer berichtet einen praktischen PAIR-Test an seiner Suzuki Intruder C90, Baujahr 2007: Ventilbetätigung hörbar, Antworttelegramme aufgezeichnet. Dies ist ein Besitzerbericht, keine unabhängige erneute Fahrzeugvalidierung dieser Beta. Ein positiver ACK belegt keine unabhängig mechanisch geprüfte Rückstellung. Unbestätigte Rückstellung bleibt dauerhaft protokolliert und sperrt weitere reale Tests auch nach Neustart und Wiederverbindung. Sperrdateien nicht zur Umgehung entfernen.
