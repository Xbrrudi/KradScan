# FAQ

**SDS Doctor 0.1.23 – öffentliche Beta.** Kostenlose kompilierte Windows-Anwendung; Quellcode privat. [Release und Prüfsummen](https://github.com/Xbrrudi/SDS-Doctor/releases/tag/v0.1.23). Verbindung über geeignetes **USB-KKL-Interface** oder **Bluetooth über geeignete ELM327-/Veepeak-Adapter mit seriellem Windows-SPP/COM-Port**. Reine BLE-Geräte ohne seriellen Port sind damit nicht zugesagt.

Der Katalog enthält **84 ECU-Profile**, keine 84 praktisch geprüften Motorräder. Weitere Windows-10/11-Systeme und Motorräder werden während der öffentlichen Beta geprüft. Automatisierte Tests, Aufzeichnungen, Besitzerberichte und noch ungeprüfte Profile bleiben getrennt. Keine neuen realen Stellgliedfreigaben.

[Setup](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Setup-win-x64.exe) · [Portable](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Portable-win-x64.zip) · [SHA256](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SHA256SUMS.txt) · [Handbuch DE](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-DE.pdf) · [Manual EN](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-EN.pdf)

---

[Wiki](Home.md) · [English](EN-FAQ.md) · [Zurück: Projekt unterstützen](DE-Projekt-unterstuetzen.md) · [Weiter: Versionshistorie](DE-Versionshistorie.md)

### Benötige ich Python oder .NET auf dem Diagnose-Laptop?

Beide Windows-x64-Ausgaben enthalten ihre .NET-Laufzeit und benötigen kein Python. Die portable Ausgabe enthält Fixed WebView2 für den Offline-Start. Das Setup erkennt WebView2 Evergreen und installiert bei Bedarf die mitgelieferte Microsoft-Offline-Runtime. Alle Paketunterordner entsprechend der Installationsanleitung erhalten. Die private Entwicklungsfassung und ältere Python-Pakete sind davon zu unterscheiden.

### Kann ich SDS Doctor ohne Motorrad ausprobieren?

Ja. Eine ausdrücklich als Simulation bezeichnete Beispieldatei oder eine rechtmäßig bereitgestellte Aufzeichnung öffnen. Die Wiedergabe sendet keine Fahrzeugbefehle. Synthetische Werte sind keine Fahrzeugvalidierung.

### Bedeutet „84 Profile“ Unterstützung für 84 komplett getestete Motorräder?

Nein. Es sind 84 exakte ECU-Identitäten: ein C90-Leerlauf-Kernprofil aus der Referenz, vier anhand von Aufzeichnungen geprüfte Kernprofile und 79 statische Profile. Die vollständige Liste steht unter [Unterstützte Motorräder](DE-Unterstuetzte-Motorraeder.md).

### Warum fehlen Messwerte, obwohl Telegramme ankommen?

Unbekannte oder statische Live-Profile erhalten keine geratenen Kernwerte. Auch ungültige Felder und nicht verfügbare Sensoren bleiben leer. Die tatsächlich erkannte ECU und den Prüfstatus kontrollieren.

### Ist ein erfolgreicher Adaptertest schon eine ECU-Verbindung?

Nein. KKL prüft das Öffnen des Ports; ELM prüft Adapterkennung und Spannungsantwort. Erst eine gültige ECU-Identifikation bestätigt die SDS-Verbindung. Die Verbindung zum Fahrzeug separat starten.

### Wird nach Zündungswechsel wieder verbunden?

Bei aktivierter Automatik wird nach Verlust ausschließlich der zuletzt erfolgreich verwendete Adapter erneut versucht, mit Wartezeit nach Fehlschlägen. **Trennen** beendet den Zyklus. Die physische Zündungswechselprüfung der C#-Version steht aus. Stellgliedtests starten dabei niemals erneut.

### Bedeutet „Keine DTC-Antwort“, dass keine Fehler vorliegen?

Nein. Der Fehlerzustand ist unbekannt. Nur eine gültige leere ECU-Antwort erlaubt die Meldung, dass keine Fehler gemeldet wurden. Historische Meldungen bleiben separat erhalten.

### Kann ich alle Fehler löschen oder alle Stellglieder ansteuern?

Nein. Es gibt keinen allgemeinen Schreibzugriff. Löschen und ein einzelner PAIR-Werkstattpfad sind eng auf C90 32920-10F1 beschränkt und experimentell. Alle übrigen Stellglieddefinitionen dienen der Offline-Simulation. Die angezeigten Bedingungen sind keine mechanische Sicherheitszertifizierung.

### Ist ein positives ACK ein Beleg für Bewegung oder Rückstellung?

Nein. Es bestätigt einen Protokollvorgang. Mechanische Wirkung und Rückstellung müssen gesondert am Fahrzeug geprüft werden. Ein offener Rückstellmarker bleibt eine Sperre auch nach Neustart und wird zusätzlich pro Benutzer gespiegelt; ein Update oder neuer Aufnahmeordner hebt ihn nicht auf. Ihn nicht als Umgehung löschen.

### Warum zeigt das Diagramm keine Sekunden?

Die vorhandenen Replay-Dateien liefern keine nachgewiesenen Originalzeitabstände. Die gemeinsame Achse verwendet Datensatznummern. Die Animation verändert nicht die gespeicherten Rohdaten.

### Kann ich meine bisherigen Aufzeichnungen weiterverwenden?

SDS-Dateien, SDS-Doctor-ZIPs und `Telegramme.csv` werden unterstützt. Bei alten Mitschnitten ohne ECU-Kontext kann die zugehörige `Ereignisse.csv` nötig sein. Größenlimits und genau eine Telegrammdatei je ZIP beachten. Einzelne Adapterlogs ohne Telegramme sind nicht abspielbar.

### Speichert SDS Doctor die Sitzung automatisch beim Schließen?

Ja: Die aktuelle Live-Sitzung mit Telegrammen wird beim regulären Beenden als wiederabspielbarer Ordner `SDS-Auto-…` im Aufnahmeort gesichert. Die Fehlerhistorie bleibt damit über Updates erhalten und kann unter **Eigene Aufzeichnungen** erneut ausgewertet werden. Alte Werte werden dabei nicht als aktuelle ECU-Antworten wiederhergestellt. Eine gestartete manuelle Live-Aufzeichnung schreibt zusätzlich fortlaufend; sie bleibt für vollständige Mitschnitte vor dem Verbinden sinnvoll. Die Abschlusssicherung setzt reguläres Beenden und erfolgreichen Schreibzugriff voraus.

### Werden Diagnosedaten automatisch an GitHub gesendet?

Nein. Export und Aufzeichnungen bleiben lokal. Ein Issue kann freiwillig erstellt werden. Private Originalaufzeichnungen nicht öffentlich anhängen; eine vertrauliche Übergabe gegebenenfalls vorab vereinbaren. Öffentlich werden nur ausdrücklich dafür freigegebene und geprüfte Inhalte geteilt.

### Ist SDS Doctor ein offizielles Suzuki-Werkzeug oder frei lizenzierte Herstellerdatenbank?

Eine offizielle Herstellerfreigabe wird nicht behauptet. SDS Doctor ist kostenlos und Closed Source; der Quellcode bleibt privat. Die kostenlose Bereitstellung ist keine Open-Source-Freigabe. Details unter [Copyright und Lizenzhinweise](DE-Copyright-und-Lizenzhinweise.md).


### Wie funktioniert die neue Updateprüfung?

Sie ist lokal integriert; der vollständige lokale Softwarelauf sowie die automatisierten HTTP-/SHA256- und DE/EN-GUI-Prüfungen sind bestanden. Die Darstellungsänderungen von 0.1.23 werden separat abgenommen; eine Veröffentlichungsfreigabe liegt weiterhin nicht vor. Die asynchrone Startprüfung läuft höchstens einmal innerhalb von 24 Stunden; unter **Einstellungen** können Sie manuell prüfen oder die Automatik abschalten. Beta-/Vorabversionen sind optional. Ein Wechsel zwischen stabil und Beta ist auch während der Prüfung möglich; das Ergebnis richtet sich nach der beim Abschluss aktuellen Kanalwahl. Der Hinweis erscheint neben der Versionsanzeige, Versionen werden nach SemVer verglichen, und Original-Releasenotizen bleiben in ihrer veröffentlichten Sprache erhalten.

### Warum kann ich während einer Replay-Sitzung kein Update verwenden?

Prüfen und Download sind parallel möglich. Verwenden/Installieren bleibt bei jeder geladenen Diagnose- oder Replay-Sitzung sowie bei Aufnahme, Wiederverbindung, Transporttask, Simulation oder Werkstatttest gesperrt. Daten sichern, die Sitzung schließen und aktive Vorgänge regulär beenden. Ein pausiertes oder bereits beendetes Replay gilt weiterhin als geladen.

### Wird nach dem Download automatisch installiert?

Nein. Downloads stammen nur aus offiziellen öffentlichen SDS-Doctor-Release-Assets bzw. zugelassenen GitHub-CDN-Weiterleitungen. Erst nach erfolgreicher Prüfung gegen `SHA256SUMS` und einer weiteren ausdrücklichen Bestätigung wird das Setup interaktiv gestartet oder bei Portable nur der Explorer geöffnet. Portable-Dateien müssen Sie nach regulärem Schließen der Anwendung selbst in einen eigenen Ordner entpacken.

### Was bewirken Überspringen und Morgen erinnern?

Überspringen gilt für diese Version bis zu einer manuellen Prüfung oder einer neueren Version. Morgen erinnern verschiebt den Hinweis auf morgen und kann eine frühere Überspringen-Auswahl für dieselbe Version ersetzen. Die Auswahl liegt lokal in `%LOCALAPPDATA%\KradScan\update-settings.json`. Fahrzeugdaten oder Telemetrie werden nicht an den Updateanbieter übertragen; bestehende Aufnahmen, Adapterdaten und Rückstellsperren bleiben erhalten.

---

[Wiki](Home.md) · [English](EN-FAQ.md) · [Zurück: Projekt unterstützen](DE-Projekt-unterstuetzen.md) · [Weiter: Versionshistorie](DE-Versionshistorie.md)

### Wie ändere ich die Darstellungsgröße?

Unter **Einstellungen → Darstellung** zwischen **Kompakt – Standard**, **Normal** und **Groß** wählen. Schrift, Abstände, Karten und Bedienelemente passen sich sofort an; die Auswahl bleibt beim Neustart erhalten. Eine laufende Diagnose wird nicht neu verbunden. Diagrammhöhen und Rohdaten bleiben erhalten.

### Warum scrollt die linke Navigation bei einem kleinen Fenster?

Nur wenn die vollständige Navigation nicht in die verbleibende Höhe passt, lässt sie sich separat scrollen. Copyright und Supportlinks bleiben unten sichtbar. Der Hauptinhalt hat einen eigenen vertikalen Scrollbereich; breite Tabellen können horizontal scrollen.

### Darstellungsgrößen im Vergleich

Echte Aufnahmen der laufenden Version 0.1.23. WebView2-Bildausschnitt: 1264 × 821 Pixel. Quelle: synthetischer Offline-Prüfstand, kein angeschlossenes Fahrzeug.

![Kompakt](images/de-appearance-compact.png)

![Normal](images/de-appearance-normal.png)

![Groß](images/de-appearance-large.png)


## Public Beta: Werkstatt-Testmodus

Einstellungen → Werkstatt-Testmodus → Werkstatt-Testmodus aktivieren. Den Warnhinweis lesen und ausdrücklich die Checkbox bestätigen; erst dann ist „Testmodus aktivieren“ bedienbar. Standardmäßig deaktiviert. Die Bestätigung gilt nur für die aktuelle Verbindung und verfällt bei Programmneustart, Verbindungsabbruch und neuer Verbindung. Sie wird nicht dauerhaft gespeichert. Deaktivieren folgt bei laufendem Test weiterhin dem bestehenden Abbruch-/Rückstellpfad.

„Stellgliedtests“ bleibt auch ohne Verbindung sichtbar. Die Simulation ist unabhängig vom Werkstattmodus verfügbar. Der Modus erweitert keine realen Befehlsfreigaben: Nur das vorhandene C90-PAIR-Profil zur exakten ECU 32920-10F1 kommt weiterhin infrage, zusätzlich zu frischen Live-Freigabedaten, stehendem Fahrzeug, Motor aus, Leerlauf, Zeitlimit und automatischer Überwachung. Alle 398 Zuordnungen bleiben erhalten; weitere Aktionen sind Simulation.

Der Eigentümer berichtet einen praktischen PAIR-Test an seiner Suzuki Intruder C90, Baujahr 2007: Ventilbetätigung hörbar, Antworttelegramme aufgezeichnet. Dies ist ein Besitzerbericht, keine unabhängige erneute Fahrzeugvalidierung dieser Beta. Ein positiver ACK belegt keine unabhängig mechanisch geprüfte Rückstellung. Unbestätigte Rückstellung bleibt dauerhaft protokolliert und sperrt weitere reale Tests auch nach Neustart und Wiederverbindung. Sperrdateien nicht zur Umgehung entfernen.

### Warum wird P0135 nicht C45 zugeordnet?

Für diese Zuordnung fehlt ein Beleg; der C45-Kandidat von P0135 wurde deshalb entfernt. P0135 (Lambdasondenheizung) behält C44. P0130 (Lambdasonden-Sensorkreis) behält die modellabhängigen Kandidaten C44/C45. Maßgeblich bleibt die konkrete ECU; Kandidaten sind keine pauschale Fahrzeugbestätigung.

### Warum muss ich nach dem Update erneut zustimmen?

Die Komponentenbedingungen und Microsoft-SmartScreen-Hinweise wurden vervollständigt. Die Bestätigung einer älteren Fassung gilt dafür nicht automatisch. Die Zustimmung ist von der Werkstattfreigabe getrennt. Siehe [Lizenzhinweise](DE-Copyright-und-Lizenzhinweise.md).
