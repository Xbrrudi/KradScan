# Stellgliedtests

**SDS Doctor 0.1.23 – öffentliche Beta.** Kostenlose kompilierte Windows-Anwendung; Quellcode privat. [Release und Prüfsummen](https://github.com/Xbrrudi/SDS-Doctor/releases/tag/v0.1.23). Verbindung über geeignetes **USB-KKL-Interface** oder **Bluetooth über geeignete ELM327-/Veepeak-Adapter mit seriellem Windows-SPP/COM-Port**. Reine BLE-Geräte ohne seriellen Port sind damit nicht zugesagt.

Der Katalog enthält **84 ECU-Profile**, keine 84 praktisch geprüften Motorräder. Weitere Windows-10/11-Systeme und Motorräder werden während der öffentlichen Beta geprüft. Automatisierte Tests, Aufzeichnungen, Besitzerberichte und noch ungeprüfte Profile bleiben getrennt. Keine neuen realen Stellgliedfreigaben.

[Setup](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Setup-win-x64.exe) · [Portable](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Portable-win-x64.zip) · [SHA256](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SHA256SUMS.txt) · [Handbuch DE](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-DE.pdf) · [Manual EN](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-EN.pdf)

---

[Wiki](Home.md) · [English](EN-Actuator-tests.md) · [Zurück: Freeze-Frames](DE-Freeze-Frames.md) · [Weiter: Aufzeichnungen](DE-Aufzeichnungen.md)

## Simulation und realer Werkstattpfad

Die Seite **Stellgliedtests** enthält zwei getrennte Bereiche. Der Katalog bietet eine **Offline-Simulation** für profilbezogene Funktionen. Daneben existiert ein einzelner **experimenteller realer C90-PAIR-Test**. Eine erfüllte Bedingungsanzeige im Katalog schaltet keine weiteren realen Stellgliedfunktionen frei.

Der Bestand umfasst 104 Definitionen mit 1548 Parameteroptionen und 398 ECU-Zuordnungen für 82 der 84 Profile. Zwei Profile besitzen keine Stellglieddefinition. Alle allgemeinen Definitionen bleiben ohne behauptete physische Freigabe. Manche Rückstellwerte sind lediglich statische Kandidaten und dürfen nicht als bestätigte Laufzeit- oder Bewegungswerte verstanden werden.

## Offline-Simulation bedienen

1. Fahrzeugverbindung trennen und laufende Wiederverbindungsversuche beenden.
2. ECU-Profil und Stellglied auswählen.
3. Parameter und **Simulierte ECU-Reaktion** auswählen.
4. **Simulation starten** wählen und Bedingungsanzeige sowie Simulationsprotokoll beobachten.
5. Über **Simulation stoppen** vorzeitig beenden oder das synthetische Zeitlimit von fünf Sekunden abwarten.

Szenarien umfassen ACK, Ablehnung, Timeout, nicht erfüllte Bedingungen, fehlende/abgelehnte Rückstellantwort, Bedingungsverlust, Datenverlust und Verbindungsabbruch. Die Simulation erzeugt synthetische Daten und hat keinen Fahrzeugtransportzugriff. Ihre Ergebnisse werden nicht als Fahrzeuglog ausgegeben. Ein simuliertes ACK ist kein Beleg für eine reale Bewegung.

Bedingungen werden vor dem Start und laufend im Hintergrund geprüft. Fehlende, ungültige oder mindestens drei Sekunden alte Live-Freigabedaten gelten nicht als erfüllt. Replay kann Bedingungen veranschaulichen, berechtigt aber nicht zu realen Schreibvorgängen. Stopp, Grenzverletzung, Datenverlust, Seiten-/Sitzungswechsel oder Zeitlimit führen in den vorgesehenen Rückstellpfad. Bei simuliertem Verbindungsverlust wird keine nicht übertragbare Rückstellung erfunden.

## Experimenteller C90-PAIR-Werkstattmodus

Dieser feste Test gilt ausschließlich für die **live exakt identifizierte ECU 32920-10F1**, über KKL oder Veepeak/ELM327. Vor dem manuellen Start sind frische vollständige Live-Daten mit Motor-aus- und Gang-0-Rohwert, eine persönliche Werkstattbestätigung und ein separater Startklick erforderlich. Der Rohwert ersetzt nicht die persönliche Prüfung von Leerlauf und sicherem Fahrzeugzustand. Die fahrzeugspezifischen Werkstattunterlagen gelten weiterhin.

Die Sollzeit beträgt **eine Sekunde ab Beginn des Aktivierungsversuchs**; reale Dauer und Rückstellversuch hängen von Betriebssystem, serieller Kommunikation und ECU ab. Es gibt keinen unabhängigen Hardware-Watchdog. Der serielle Worker versucht bei Zeitlimit, **STOPP / Rückstellung**, Verlust der Freigabe, Kommunikationsfehler und regulärem Beenden die Rückstellung. Seitenwechsel fordert einen Stopp an. Eine Wiederverbindung aktiviert den Test nicht erneut.

Vor einer Aktivierung werden ein dauerhaftes Journal und ein Sperrmarker angelegt. Das Journal liegt im Unterordner `Werkstatt-…/Stellgliedtest.jsonl` des angezeigten Aufnahmeorts (portabel: `KradScan-Logs` neben dem Programm; installiert: `%LOCALAPPDATA%\KradScan\Recordings`). Ein positives ACK bestätigt nur den Protokollvorgang, **keine mechanische Rückstellung**. Fehlen eindeutige Aktivierungs-/Rückstellbestätigungen oder schlägt die Protokollierung fehl, bleibt `Werkstatt-Rueckstellung-offen.json` als dauerhafte Sperre auch nach Neustart bestehen. Weitere Aktivierungen bleiben gesperrt.

Die offene Rückstellsperre wird zusätzlich benutzerbezogen unter `%LOCALAPPDATA%\KradScan\Werkstatt-Rueckstellung-offen.json` gespiegelt. Vorhandene Marker in bisherigen Logordnern werden konservativ erkannt und übernommen. Ein Update, ein anderer Aufnahmeordner oder eine Neuinstallation hebt die Sperre nicht automatisch auf. Die ursprünglichen Marker und Aufzeichnungen werden nicht als vermeintlich erledigt entfernt.

## Wenn die Rückstellung unbestätigt bleibt

Keine weiteren Tests starten und den Marker nicht als Abkürzung zur Freigabe löschen. Journal sichern, Fahrzeug nach Werkstatthandbuch sichern und den Zustand fachlich vor Ort prüfen lassen. Bei physischem Verbindungsverlust kann keine Rückstellung garantiert werden. Leitungen während eines aktiven Tests nicht absichtlich unterbrechen.

**PAIR-Wirkung, mechanische Rückstellung, echte C90-Antworten und ECU-Watchdog sind noch nicht physisch validiert.** Die bisherigen Prüfungen der Werkstattpfade verwendeten simulierte serielle Antworten. Sie stellen keine neue Fahrzeugfreigabe der C#-Portierung dar.

## Screenshot

![Stellgliedseite ohne reale Freigabe](images/de-stellglieder.png)

*Stellgliedseite der tatsächlich laufenden C#-Anwendung SDS Doctor 0.1.23, Deutsch: WebView2-CapturePreview aus dem Produktions-MainWindow mit WinForms und Fixed WebView2 159.0.4402.78. Geladen ist „SIMULATION - GSX-R750 K9 - APS Fehler.SDS“. Der Katalog dient der Simulation; die reale C90-Werkstattfreigabe bleibt in diesem Replay gesperrt. Kein realer Stellgliedtest.*

---

[Wiki](Home.md) · [English](EN-Actuator-tests.md) · [Zurück: Freeze-Frames](DE-Freeze-Frames.md) · [Weiter: Aufzeichnungen](DE-Aufzeichnungen.md)


## Public Beta: Werkstatt-Testmodus

Einstellungen → Werkstatt-Testmodus → Werkstatt-Testmodus aktivieren. Den Warnhinweis lesen und ausdrücklich die Checkbox bestätigen; erst dann ist „Testmodus aktivieren“ bedienbar. Standardmäßig deaktiviert. Die Bestätigung gilt nur für die aktuelle Verbindung und verfällt bei Programmneustart, Verbindungsabbruch und neuer Verbindung. Sie wird nicht dauerhaft gespeichert. Deaktivieren folgt bei laufendem Test weiterhin dem bestehenden Abbruch-/Rückstellpfad.

„Stellgliedtests“ bleibt auch ohne Verbindung sichtbar. Die Simulation ist unabhängig vom Werkstattmodus verfügbar. Der Modus erweitert keine realen Befehlsfreigaben: Nur das vorhandene C90-PAIR-Profil zur exakten ECU 32920-10F1 kommt weiterhin infrage, zusätzlich zu frischen Live-Freigabedaten, stehendem Fahrzeug, Motor aus, Leerlauf, Zeitlimit und automatischer Überwachung. Alle 398 Zuordnungen bleiben erhalten; weitere Aktionen sind Simulation.

Der Eigentümer berichtet einen praktischen PAIR-Test an seiner Suzuki Intruder C90, Baujahr 2007: Ventilbetätigung hörbar, Antworttelegramme aufgezeichnet. Dies ist ein Besitzerbericht, keine unabhängige erneute Fahrzeugvalidierung dieser Beta. Ein positiver ACK belegt keine unabhängig mechanisch geprüfte Rückstellung. Unbestätigte Rückstellung bleibt dauerhaft protokolliert und sperrt weitere reale Tests auch nach Neustart und Wiederverbindung. Sperrdateien nicht zur Umgehung entfernen.


![Public Beta · tatsächliche Offline-Ansicht, Normal](images/de-workshop-warning.png)
