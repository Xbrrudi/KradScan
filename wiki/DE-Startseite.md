# SDS Doctor

**SDS Doctor 0.1.23 – öffentliche Beta.** Kostenlose kompilierte Windows-Anwendung; Quellcode privat. [Release und Prüfsummen](https://github.com/Xbrrudi/SDS-Doctor/releases/tag/v0.1.23). Verbindung über geeignetes **USB-KKL-Interface** oder **Bluetooth über geeignete ELM327-/Veepeak-Adapter mit seriellem Windows-SPP/COM-Port**. Reine BLE-Geräte ohne seriellen Port sind damit nicht zugesagt.

Der Katalog enthält **84 ECU-Profile**, keine 84 praktisch geprüften Motorräder. Weitere Windows-10/11-Systeme und Motorräder werden während der öffentlichen Beta geprüft. Automatisierte Tests, Aufzeichnungen, Besitzerberichte und noch ungeprüfte Profile bleiben getrennt. Keine neuen realen Stellgliedfreigaben.

[Setup](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Setup-win-x64.exe) · [Portable](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Portable-win-x64.zip) · [SHA256](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SHA256SUMS.txt) · [Handbuch DE](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-DE.pdf) · [Manual EN](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-EN.pdf)

---

[English](EN-Home.md) · [Installation](DE-Installation.md) · [Erste Schritte](DE-Erste-Schritte.md)

Kostenlose Closed-Source-Diagnoseanwendung für Suzuki SDS über K-Line. SDS Doctor entstand als Nebenprodukt des Intruder-Dashboard-Projekts aus dem Umfeld des [Intruderforums](https://www.intruderforum.de/). Offizielle öffentliche Anlaufstelle: [Xbrrudi/SDS-Doctor](https://github.com/Xbrrudi/SDS-Doctor). **0.1.23 ist als öffentliche Beta freigegeben; weitere System- und Fahrzeugprüfungen bleiben offen.**

84 exakte ECU-Profile; USB-KKL und ELM327/Veepeak; automatische Verbindung/Wiederverbindung, Live-Daten und Diagramme, Fehlerstatus/Freeze-Frames, Aufzeichnung und Wiedergabe. Neu sind [Fahrzeugverwaltung und Historie](DE-Fahrzeugverwaltung.md), [Aufzeichnungsregeln](DE-Aufzeichnungsregeln.md), [Vergleich](DE-Aufzeichnungsvergleich.md) und [PDF-Berichte](DE-Berichte.md). Deutsch und Englisch wechseln ohne Neustart. Alle Diagnosefunktionen arbeiten lokal; nur die optionale Updateprüfung benötigt Internet.

Unterstützung ist nach Nachweis getrennt: ein C90-Kernprofil mit Besitzeraufzeichnungen, vier Replay-Kernprofile und 79 statische Definitionen. Eine Definition ist keine praktische Freigabe; siehe [alle 84 Profile](DE-Unterstuetzte-Motorraeder.md). Simulation und Replay sind keine Live-Fahrzeugmessung. Es werden keine neuen realen Stellgliedfunktionen freigeschaltet.

Automatisierte Regressionen und native DE/EN-Oberfläche/PDF werden geprüft. Saubere Windows-10-/11-Offline-Neuinstallation und praktische Abnahme der neuen Version bleiben offen; Veröffentlichung erst nach ausdrücklicher Freigabe. Ein Fehlercode beweist keinen Bauteildefekt, ein ACK keine mechanische Rückstellung.

![Startseite der laufenden Anwendung](images/de-start.png)

Tatsächliche 0.1.23-Anwendung mit Fixed WebView2 und synthetischen SIMULATION-Beispielen. Keine neue physische Fahrzeugmessung. [Fehler melden und freiwillig Aufzeichnungen bereitstellen](DE-Projekt-unterstuetzen.md); vor Upload persönliche Angaben prüfen.


## Nutzungs- und Haftungshinweis

SDS Doctor ist eine unabhängig entwickelte, kostenlos bereitgestellte Motorrad-Diagnosesoftware und kein offizielles Diagnoseprodukt der Suzuki Motor Corporation.

Die Software befindet sich in der Entwicklungs- und Erprobungsphase. Eine fehlerfreie Funktion sowie die vollständige Kompatibilität mit allen aufgeführten Fahrzeugen und Steuergeräten können nicht garantiert werden.

Die Anwendung ersetzt weder die Herstellervorgaben noch eine fachgerechte Fahrzeugdiagnose.

Der Anwender ist für die sachgemäße Verwendung der Software und die Einhaltung der erforderlichen Sicherheitsmaßnahmen verantwortlich.

Gesetzlich zwingende Haftungsansprüche bleiben unberührt.

Dieser Nutzungshinweis wurde noch nicht anwaltlich geprüft.

## Ergänzte Komponentenbedingungen

Der oben wiedergegebene allgemeine Nutzungshinweis wird im aktuellen Paket durch vollständige Microsoft-Komponentenbedingungen und SmartScreen-/Datenschutzhinweise ergänzt. Für die Zustimmung ist der vollständige im Setup beziehungsweise Programm angezeigte Text maßgeblich. Siehe [Lizenzhinweise](DE-Copyright-und-Lizenzhinweise.md).
