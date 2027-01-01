# Aufzeichnungen

**SDS Doctor 0.1.23 – öffentliche Beta.** Kostenlose kompilierte Windows-Anwendung; Quellcode privat. [Release und Prüfsummen](https://github.com/Xbrrudi/SDS-Doctor/releases/tag/v0.1.23). Verbindung über geeignetes **USB-KKL-Interface** oder **Bluetooth über geeignete ELM327-/Veepeak-Adapter mit seriellem Windows-SPP/COM-Port**. Reine BLE-Geräte ohne seriellen Port sind damit nicht zugesagt.

Der Katalog enthält **84 ECU-Profile**, keine 84 praktisch geprüften Motorräder. Weitere Windows-10/11-Systeme und Motorräder werden während der öffentlichen Beta geprüft. Automatisierte Tests, Aufzeichnungen, Besitzerberichte und noch ungeprüfte Profile bleiben getrennt. Keine neuen realen Stellgliedfreigaben.

[Setup](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Setup-win-x64.exe) · [Portable](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Portable-win-x64.zip) · [SHA256](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SHA256SUMS.txt) · [Handbuch DE](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-DE.pdf) · [Manual EN](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-EN.pdf)

---

[Wiki](Home.md) · [English](EN-Recordings.md) · [Zurück: Stellgliedtests](DE-Stellgliedtests.md) · [Weiter: Fehlerbehebung](DE-Fehlerbehebung.md)

## Live-Aufzeichnung erstellen

Unter **Aufzeichnungen → Live-Aufzeichnung auf Festplatte** vor einem Adaptertest oder Verbindungsversuch **Aufzeichnung starten** wählen. Die Kopfzeile zeigt die aktive Aufnahme. Nach der Diagnose **Aufzeichnung beenden** wählen und den angezeigten Speicherort prüfen.

Jeder Start erzeugt einen neuen Ordner `SDS-…`. Bei der portablen Ausgabe liegt er in `KradScan-Logs` neben dem Programmordner, bei der installierten Ausgabe unter `%LOCALAPPDATA%\KradScan\Recordings`. **Aufzeichnungen** zeigt den tatsächlich verwendeten Aufnahmeort. Die Aufnahme bleibt bei Seitenwechseln, Trennen und erneutem Verbinden aktiv, bis sie ausdrücklich oder beim regulären Programmende beendet wird. Sie kann mehrere Diagnoseabschnitte enthalten. Ein fehlgeschlagener Verbindungsversuch ist als Diagnosebeleg ebenfalls wertvoll.

| Datei | Inhalt |
|---|---|
| `Ereignisse.csv` | Start/Stopp, Status, Verbindungsversuche und Fehler |
| `Adapterprotokoll.txt` | Rohdialog des Adapters einschließlich Initialisierung |
| `Telegramme.csv` | Tatsächlich erfasste Telegramme mit Richtung und bekanntem ECU-Kontext |
| `Messwerte.csv` | Dekodierte Messwerte mit Einheit, Rohwert und Zuordnung |
| `Fehler.csv` | Tatsächlich empfangene DTC-Antworten |
| `Freeze-Frames.jsonl` | Empfangene Snapshots einschließlich Rohdaten |

Die Dateien werden fortlaufend geschrieben und synchronisiert. Ein harter Stromausfall kann dennoch noch nicht dauerhaft gespeicherte Daten kosten. Ein Speicherfehler beendet die Aufnahme und wird angezeigt; die fortlaufende Aufnahme ist dann nicht vollständig gespeichert. Prüfen Sie nach dem Start, dass keine Fehlermeldung vorliegt.

## Automatische Sicherungen

Beim **regulären Beenden** wird die aktuelle Live-Sitzung mit empfangenen Telegrammen zusätzlich automatisch als vollständig wiederabspielbares Aufnahmeverzeichnis `SDS-Auto-…` im Aufnahmeordner gesichert. Dazu gehören die Rohtelegramme, Messwerte, Fehlerhistorie, Freeze-Frames und der vorhandene Adapterdialog. Diese Verzeichnisse bleiben über Updates erhalten und lassen sich unter **Eigene Aufzeichnungen** erneut öffnen. Die Wiedergabe rekonstruiert den gespeicherten Verlauf; sie stellt keine alten Werte als neue ECU-Antworten oder als aktuelle Fahrzeugverbindung wieder her.

Diese Abschlusssicherung ersetzt nicht die fortlaufende manuelle Aufnahme vor dem Verbinden. Sie benötigt einen beschreibbaren Aufnahmeort und ein reguläres Programmende; bei Absturz oder Stromausfall ist sie nicht zugesagt. Offline-Replay wird nicht als neue Live-Aufzeichnung gesichert. Der C90-Werkstattmodus legt sein Journal weiterhin automatisch an; vor einem zulässigen C90-Löschauftrag werden Diagnosearchiv und erforderliche Live-Aufzeichnung angelegt bzw. geprüft.

## Diagnose exportieren

**Exportieren** erzeugt eine ZIP der Sitzungsdaten mit Telegrammen, Messwerten, Fehlerverlauf sowie Freeze-Übersicht und Freeze-Messwerten. Bei Live-Sitzungen kommt das Adapterprotokoll hinzu. Der Export löscht weder ECU-Daten noch lokale Dateien. Er ist auch nach einem fehlgeschlagenen Verbindungsaufbau hilfreich, wenn Adapterdialog vorhanden ist.

Der Export sichert den Zustand zum Exportzeitpunkt. Für einen vollständigen Live-Mitschnitt ist die fortlaufende Aufnahme geeigneter; starten Sie diese möglichst vor dem Verbindungsversuch. Beenden und exportieren Sie vor einem bewussten Sitzungswechsel, wenn die bisherige Diagnose erhalten bleiben soll.

## Vorhandene Aufzeichnungen abspielen

Unter **Eigene Aufzeichnungen** erscheinen gespeicherte Aufnahmeordner einschließlich `SDS-Auto-…` auch nach einem Neustart.

Zusätzlich werden Aufnahmen aus den benutzerbezogen konfigurierten früheren Aufnahmeorten schreibgeschützt in **Eigene Aufzeichnungen** gefunden. Die Originalordner und Dateien werden dabei nicht verändert oder verschoben. Neue Aufnahmen der installierten Ausgabe entstehen weiterhin unter `%LOCALAPPDATA%\KradScan\Recordings`. Für ein Backup den tatsächlich angezeigten Aufnahmeort und gegebenenfalls den alten Ordner berücksichtigen.

 Eine noch aktive Aufnahme kann nicht gleichzeitig als gespeicherte Aufnahme geöffnet werden. Über **Datei auswählen** lassen sich außerdem folgende Formate laden:

- Ursprüngliche `.SDS`-Dateien: vollständige 65-Byte-Datensätze, maximal 5 MiB.
- Einzelne `Telegramme.csv` aus einem SDS-Doctor-Mitschnitt oder Export.
- SDS-Doctor-Diagnose-ZIP oder ZIP mit genau einer `Telegramme.csv`, maximal 32 MiB und 60000 Telegramme.

ZIPs werden nicht als beliebige Dateien auf die Festplatte entpackt. Reine Adapterprotokolle ohne Telegramme sind kein Replay-Format. Die Wiedergabe dekodiert die gespeicherten **Rohtelegramme erneut**; sie vertraut nicht auf exportierte Messwertspalten und sendet keine Fahrzeugbefehle.

Neue Telegrammdateien enthalten den bekannten ECU-Kontext. Alte Mitschnitte ohne Identitätsantwort oder ECU-Spalte können die passende `Ereignisse.csv` benötigen. Den ursprünglichen Ordner zusammenlassen oder vollständig als Original-ZIP bereitstellen; ECU-Zuordnung wird nicht geraten. Ein aufgezeichneter Sitzungswechsel setzt die ECU-Zuordnung zurück.

Die Steuerung bietet Abspielen/Pause, Einzelschritt, Von vorn und Alles auswerten. Tempo und Animation folgen Datensatznummern, nicht belegten Originalzeitabständen. Das Replay-Ende zeigt die letzten gespeicherten Werte, keine aktuellen Fahrzeugdaten. Die In-Memory-Live-Sitzung ist auf 30000 Telegramme und das Adapterprotokoll auf 4 MiB begrenzt; ein vollständiger Festplattenmitschnitt ist davon zu unterscheiden.

---

[Wiki](Home.md) · [English](EN-Recordings.md) · [Zurück: Stellgliedtests](DE-Stellgliedtests.md) · [Weiter: Fehlerbehebung](DE-Fehlerbehebung.md)

## Funktionen 0.1.23 – weitere praktische Prüfung in der öffentlichen Beta
Die lokale Fahrzeugdatenbank und Aufzeichnungsregeln befinden sich in Integration. Fahrzeuge dürfen dieselbe ECU-Kennung haben. Vor der Diagnose das richtige Fahrzeug auswählen. Grenzwerte gelten nur für tatsächlich gelieferte Messwerte; fehlende Werte lösen keinen Grenzwert aus. Regeln erzeugen ausschließlich Aufzeichnungen, keine Stellgliedbefehle. Vorlauf ist durch Zeit und Speicher begrenzt; ein Speicher- oder Warteschlangenfehler wird angezeigt. Bestehende manuelle Aufzeichnungen bleiben getrennt verfügbar. Vollständige Abnahmetests stehen noch aus.

Volle Sitzungspuffer werden im Hintergrund archiviert, ohne den Adapter neu zu öffnen. Ein Schreibfehler wird im Programm angezeigt; der fehlgeschlagene Puffer bleibt zusätzlich im Arbeitsspeicher. Beim Beenden kann erneut gespeichert oder ein anderer Sicherungsordner gewählt werden. **Ohne Sicherung beenden** verwirft ausdrücklich noch ungesicherte Daten. Ein solcher Fehler ist keine Stromausfallgarantie: vor einem erzwungenen Prozessabbruch zuerst sichern.

Vorhandene CSV-Spalten und Rohtelegramme bleiben kompatibel. Zusätzliche `DisplayName`-/`DisplayUnit`- und Beschreibungsfelder enthalten übersetzte Anzeigen. Wiederholter Import derselben Datei in dieselbe Fahrzeughistorie erzeugt keinen zweiten Eintrag. Fehlende Aufnahmezeitstempel bleiben unbekannt; das Importdatum wird nicht als Fehlerzeitpunkt ausgegeben. Ein optionaler Begleitdatensatz erhält aufgezeichnete Stellgliedereignisse für Wiedergabe und Vergleich.


Ältere Aufnahmeorte werden benutzerbezogen in `legacy-recording-roots.json` gespeichert; Entwicklungsverzeichnisse sind nicht im Programm fest hinterlegt. Der bisherige benachbarte Aufnahmeordner bleibt automatisch lesbar. Nicht angeschlossene lokale Laufwerke bleiben konfiguriert. Updates erhalten diese Liste; externe Aufnahmen werden durch Deinstallation nicht gelöscht.

Nach erfolgreicher Archivierung und Übernahme in die Fahrzeughistorie muss die vorherige Sitzung nicht dauerhaft im Arbeitsspeicher bleiben. Gesicherte Dateien und deren Wiedergabe bleiben vollständig erhalten. Bei einem Schreibfehler bleibt der ungesicherte Puffer weiterhin vollständig bis zur erfolgreichen Wiederherstellung erhalten; die Fehleranzeige und Wiederherstellung dürfen nicht umgangen werden.
