# Freeze-Frames

**SDS Doctor 0.1.23 – öffentliche Beta.** Kostenlose kompilierte Windows-Anwendung; Quellcode privat. [Release und Prüfsummen](https://github.com/Xbrrudi/SDS-Doctor/releases/tag/v0.1.23). Verbindung über geeignetes **USB-KKL-Interface** oder **Bluetooth über geeignete ELM327-/Veepeak-Adapter mit seriellem Windows-SPP/COM-Port**. Reine BLE-Geräte ohne seriellen Port sind damit nicht zugesagt.

Der Katalog enthält **84 ECU-Profile**, keine 84 praktisch geprüften Motorräder. Weitere Windows-10/11-Systeme und Motorräder werden während der öffentlichen Beta geprüft. Automatisierte Tests, Aufzeichnungen, Besitzerberichte und noch ungeprüfte Profile bleiben getrennt. Keine neuen realen Stellgliedfreigaben.

[Setup](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Setup-win-x64.exe) · [Portable](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Portable-win-x64.zip) · [SHA256](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SHA256SUMS.txt) · [Handbuch DE](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-DE.pdf) · [Manual EN](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-EN.pdf)

---

[Wiki](Home.md) · [English](EN-Freeze-frames.md) · [Zurück: Fehlerspeicher](DE-Fehlerspeicher.md) · [Weiter: Stellgliedtests](DE-Stellgliedtests.md)

## Was ein Freeze-Frame ist

Ein Freeze-Frame ist ein von der ECU bereitgestellter Snapshot gespeicherter Betriebsbedingungen. Er kann Temperatur, Drehzahl, Druck oder andere profilbezogene Werte im Umfeld einer Fehlererkennung enthalten. Welche Werte vorliegen und wie sie bezeichnet werden, hängt von der exakt erkannten ECU und den verfügbaren Definitionen ab. Die Anzeige rekonstruiert keine fehlenden Messwerte.

## Abfragen und ansehen

1. Eine passende Live-Verbindung herstellen oder eine Aufzeichnung mit gespeicherten Freeze-Antworten öffnen.
2. **Freeze-Frames** wählen.
3. Bei einer Live-Sitzung mit vorhandener Definition **Freeze-Frames abfragen** wählen. Die Abfrage ist ausdrücklich lesend und löscht keine ECU-Daten.
4. Einen Snapshot auswählen. Die Detailansicht zeigt Kennung, Moment, Fehlerzuordnung, Messwerte, Einheiten, Rohwerte und Rohdaten.
5. Über die Verknüpfung zum passenden Fehler wechseln oder in der Liste weitere Snapshots ansehen.

Es werden die zwölf vorhandenen Snapshot-Kennungen abgefragt. Nicht antwortende Kennungen bleiben unbelegt. Ein Profil besitzt nicht automatisch alle Snapshot-Typen. Die Anfrage kann deshalb weniger als zwölf gültige Ergebnisse liefern.

## Zuordnung richtig verstehen

SDS Doctor verknüpft einen Snapshot mit einer Fehlergruppe nur anhand **derselben ECU, desselben Sitzungsabschnitts und eines im Snapshot ausdrücklich gemeldeten gültigen Fehlercodes**. Es wird nicht angenommen, dass ähnliche Messwerte oder benachbarte Datensätze dasselbe Ereignis beschreiben. Ein Snapshot kann bereits vor einer späteren DTC-Abfrage in der Aufzeichnung vorkommen und wird trotzdem anhand dieser Schlüssel zugeordnet.

Leere oder nicht geklärte Snapshots bleiben in der separaten Ansicht sichtbar. Ohne gültige Fehlerzuordnung erscheinen keine erfundenen Messwertdetails. Wiederholte Snapshots werden als eigene Belege erhalten; die Anzahl ist nicht automatisch die Anzahl physischer Defekte.

Die Momente wie „Vor Erkennung“, „Bei Erkennung“, „Nach Erkennung“ oder „Fixierung“ stammen aus der Snapshot-Klassifikation. Sie sind keine nachgewiesenen absoluten Uhrzeiten. Auch die Datensatznummer ist kein sekundengenauer Zeitstempel. Einheiten und Umrechnungen sind Profildefinitionen und keine zusätzliche physische Referenzmessung.

## Sichern und Grenzen

Der Diagnoseexport enthält eine Freeze-Übersicht und eine gesonderte Datei für Freeze-Messwerte. Eine aktive Live-Aufzeichnung speichert empfangene Snapshots zusätzlich fortlaufend. Vor dem Löschen des Fehlerspeichers oder dem Wechsel der Sitzung benötigte Daten sichern.

Die vorhandenen Freeze-Definitionen und Replay-Tests belegen die Softwareauswertung der bereitgestellten Daten. Sie bestätigen nicht die vollständige physische Funktion jedes Profils. Siehe [Unterstützte Motorräder](DE-Unterstuetzte-Motorraeder.md).

---

[Wiki](Home.md) · [English](EN-Freeze-frames.md) · [Zurück: Fehlerspeicher](DE-Fehlerspeicher.md) · [Weiter: Stellgliedtests](DE-Stellgliedtests.md)
