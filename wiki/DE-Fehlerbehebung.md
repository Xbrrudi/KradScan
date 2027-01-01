# Fehlerbehebung

**SDS Doctor 0.1.23 – öffentliche Beta.** Kostenlose kompilierte Windows-Anwendung; Quellcode privat. [Release und Prüfsummen](https://github.com/Xbrrudi/SDS-Doctor/releases/tag/v0.1.23). Verbindung über geeignetes **USB-KKL-Interface** oder **Bluetooth über geeignete ELM327-/Veepeak-Adapter mit seriellem Windows-SPP/COM-Port**. Reine BLE-Geräte ohne seriellen Port sind damit nicht zugesagt.

Der Katalog enthält **84 ECU-Profile**, keine 84 praktisch geprüften Motorräder. Weitere Windows-10/11-Systeme und Motorräder werden während der öffentlichen Beta geprüft. Automatisierte Tests, Aufzeichnungen, Besitzerberichte und noch ungeprüfte Profile bleiben getrennt. Keine neuen realen Stellgliedfreigaben.

[Setup](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Setup-win-x64.exe) · [Portable](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Portable-win-x64.zip) · [SHA256](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SHA256SUMS.txt) · [Handbuch DE](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-DE.pdf) · [Manual EN](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-EN.pdf)

---

[Wiki](Home.md) · [English](EN-Troubleshooting.md) · [Zurück: Aufzeichnungen](DE-Aufzeichnungen.md) · [Weiter: Projekt unterstützen](DE-Projekt-unterstuetzen.md)

## Kein Programmfenster oder Startfehler

Die portable ZIP vollständig entpacken und alle Unterordner beibehalten. Prüfen, ob ein unterstütztes Windows-x64-System verwendet wird und der vollständige eingebettete Fixed-WebView2-Ordner vorhanden ist. Eine separate Python-Installation behebt keinen Startfehler der C#-Version. Bei einem Fehler Wortlaut, Programmversion und Windows-Version notieren; keine Diagnosefreigaben durch Umbenennen von Laufzeitdateien erzwingen.

## COM-Port fehlt oder verschwindet

1. Kabel, Stromversorgung und USB-Anschluss prüfen bzw. Bluetooth-Kopplung in Windows kontrollieren.
2. Im Geräte-Manager nach einem funktionierenden seriellen Port und Treiberfehlern sehen.
3. **COM-Ports aktualisieren** wählen; die automatische Aktualisierung benötigt etwa eine Sekunde.
4. Bei Bluetooth den ausgehenden Port bestimmen.
5. Andere Programme schließen, die denselben Port geöffnet halten könnten.

Eine sichtbare Portnummer beweist noch keinen geeigneten Adapter. Ein nicht bestätigter FTDI-Port bleibt für KKL gesperrt. COM-Nummern können sich ändern; nicht ungeprüft eine alte Nummer übernehmen.

## Adaptertest erfolgreich, ECU-Verbindung fehlt

Der KKL-Test prüft nur das Öffnen des seriellen Ports. Der ELM-Test prüft Adapterkennung und Versorgungsspannungsantwort. Fahrzeugkommunikation beginnt erst bei **Verbinden**. Korrektes Diagnosekabel, Anschluss, eingeschaltete Zündung und fahrzeugspezifische Voraussetzungen prüfen. Der Motor soll für den ersten Versuch ausgeschaltet bleiben.

Bei KKL können Fast-Init-Timing und Verkabelung, bei ELM konkrete Firmware und Antwortformat eine Rolle spielen. Meldungen wie Timeout, ungültige Prüfsumme oder fehlende ELM-Eingabeaufforderung mit vollständigem Mitschnitt aufbewahren. Nicht durch beliebige freie Befehle experimentieren.

## Keine Messwerte oder kein Fehlerstatus

Eine erkannte ECU mit statischem oder unbekanntem Live-Profil liefert möglicherweise nur Rohtelegramme. Das ist keine Aufforderung, ein ähnliches Profil zu erzwingen. **Keine DTC-Antwort** bedeutet unbekannter Zustand; es darf nicht als leerer Fehlerspeicher ausgelegt werden. Eine fehlende oder ungültige experimentelle C90-DTC-Antwort beendet weitere Versuche für den Sitzungsabschnitt.

Nach Verbindungsverlust blendet SDS Doctor aktuelle Live-Werte aus. Im Replay können letzte gespeicherte Werte am Ende stehenbleiben. Quelle und Status prüfen, bevor die Werte als aktuell interpretiert werden.

## Automatik verbindet immer wieder oder startet nicht

Unter **Adapter** die Option **Automatisch verbinden und wiederverbinden** prüfen. Es wird nur der zuletzt erfolgreich mit der ECU verwendete Adapter versucht, mit gespeicherter Hardwarekennung soweit verfügbar. Ein bloßer Adaptertest speichert keine erfolgreiche ECU-Verbindung. Eine geänderte Kennung blockiert die Automatik. **Trennen** oder Abschalten der Option beendet die Versuche; eine fehlgeschlagene Aufnahme- oder Portauswahl lässt sich nicht durch Aktivieren anderer Stellglieder beheben.

## Aufnahme-/Replay-Fehler

Bei Schreibfehlern freien Speicher und Rechte am angezeigten Aufnahmeordner prüfen. Eine sichtbare Diagnose ist kein Beweis, dass sie gespeichert wurde. Aktive Aufzeichnungen zuerst beenden. Größenlimits und genau eine `Telegramme.csv` je ZIP einhalten. Bei alten Aufzeichnungen den ursprünglichen ECU-Kontext und die zugehörige `Ereignisse.csv` erhalten. Keine bereits dekodierten Werte als Ersatz für fehlende Rohtelegramme verwenden.

## Rückstellung offen

Bei **Rückstellung offen – gesperrt** keinen weiteren Test starten. Den dauerhaften Marker nicht zur Freigabe löschen. Journal sichern und den Zustand nach Werkstatthandbuch fachlich klären. Der Neustart des Programms ist keine Rückstellbestätigung. Siehe [Stellgliedtests](DE-Stellgliedtests.md).

Bleibt ein Problem bestehen, nach [Projekt unterstützen](DE-Projekt-unterstuetzen.md) Version, Schritte, genaue Meldung und einen auf persönliche Daten geprüften Mitschnitt bereitstellen.

Zusätzlich werden Aufnahmen aus den benutzerbezogen konfigurierten früheren Aufnahmeorten schreibgeschützt in **Eigene Aufzeichnungen** gefunden. Die Originalordner und Dateien werden dabei nicht verändert oder verschoben. Neue Aufnahmen der installierten Ausgabe entstehen weiterhin unter `%LOCALAPPDATA%\KradScan\Recordings`. Für ein Backup den tatsächlich angezeigten Aufnahmeort und gegebenenfalls den alten Ordner berücksichtigen.

Die offene Rückstellsperre wird zusätzlich benutzerbezogen unter `%LOCALAPPDATA%\KradScan\Werkstatt-Rueckstellung-offen.json` gespiegelt. Vorhandene Marker in bisherigen Logordnern werden konservativ erkannt und übernommen. Ein Update, ein anderer Aufnahmeordner oder eine Neuinstallation hebt die Sperre nicht automatisch auf. Die ursprünglichen Marker und Aufzeichnungen werden nicht als vermeintlich erledigt entfernt.

## Setup, Update oder Deinstallation bleibt unvollständig

Bei einer WebView2-Installationsmeldung den genauen Fehler und die Setup-Sprache notieren. Die vom konkreten Paket verlangten Rechte und den genauen WebView2-Installationsfehler prüfen; der Microsoft-Offline-Installer ist im Setup enthalten. Eine vorhandene Edge-Browserinstallation allein bestätigt keine geeignete WebView2-Runtime. Nach Abbruch nicht voraussetzen, dass SDS Doctor vollständig installiert ist. Eine neuere Runtime oder einen neueren passenden FTDI-Treiber nicht zur Fehlersuche absichtlich zurückstufen.

Sind nach einem Update frühere Aufzeichnungen nicht sichtbar, zuerst den tatsächlich angezeigten Aufnahmeort und den zuvor gesicherten Ordner vergleichen. Eine Datenpfadänderung ist nicht automatisch ein Datenverlust. Keine Speicherordner oder offenen Werkstattmarker löschen, um einen Startfehler zu beheben. Hinweise zum Erhalt der Daten stehen unter [Installation](DE-Installation.md).

---

[Wiki](Home.md) · [English](EN-Troubleshooting.md) · [Zurück: Aufzeichnungen](DE-Aufzeichnungen.md) · [Weiter: Projekt unterstützen](DE-Projekt-unterstuetzen.md)


## Fahrzeugdaten, automatische Aufnahmen und Berichte

Vor Restore Diagnose/Aufnahme beenden; Backup der Fahrzeugdaten ist kein Backup externer Logordner oder Programmeinstellungen. Stimmen ECU und ausgewähltes Fahrzeug nicht überein, Zuordnung prüfen statt ein ähnliches Profil zu erzwingen. Ein gemerkter Eintrag muss für eine neue Sitzung bestätigt werden.

Bei Aufnahmefehlern Speicher/Rechte und angezeigte Quote prüfen. Trigger: höchstens 120 s/8 MiB Vorlauf, 16 parallele Aufnahmen, 60000 Frames/24 MiB je Datei und 500 Dateien/512 MiB Gesamtquote. Unvollständige Triggerdateien werden beim nächsten Start bis zur letzten vollständigen Zeile zurückgewonnen. Bei fehlgeschlagener Sitzungsarchivierung Beenden nicht erzwingen: Wiederholen oder einen anderen Speicherort wählen; ausdrückliches Verwerfen verliert die noch ungesicherten Puffer.

Vergleich ohne vollständige Zeitstempel verwendet Datensatznummern. Unterschiedliche Achsentypen nicht als synchronisierte Sekunden interpretieren. Multi-ECU-Quellen benötigen Auswahl. Fehlende Messwerte erzeugen Lücken. Bei zu großem Bericht Zeitraum, Abschnitte und Signale einschränken. Papierdruck zusätzlich am tatsächlichen Drucker prüfen.


## Public Beta: Offline-Setup und Fortschritt

Setup und Portable enthalten self-contained .NET und Fixed WebView2; das Setup enthält zusätzlich den vollständigen Evergreen-Standalone-Installer x64. Keine Online-Bootstrapper. Eine geeignete vorhandene Evergreen-Version wird nicht neu installiert oder zurückgestuft. Falls Evergreen nicht verfügbar ist, wird der mitgelieferte Fixed-Renderer tatsächlich gestartet und zusammen mit der lokalen Datenbank geprüft. Eine fehlgeschlagene Startprüfung bestätigt keinen Erfolg.

Das Setup zeigt abgeschlossene Phasen und den aktuellen Schritt. Ein messbares Entpacken/Kopieren verwendet tatsächliche Datei-/Bytefortschritte; Startprüfungen und Abhängigkeitsinstallation verwenden einen animierten Warteindikator ohne Zeitprognose. Das Installationsprotokoll lässt sich im Setup öffnen und wird benutzerbezogen unter SDS Doctor/Installation aufbewahrt. Fehlercode, Komponente und ggf. Neustartbedarf beachten. Auf der Abschlussseite sind Start und Desktopverknüpfung wählbar.

Beim ersten normalen Programmstart – auch Portable – ist der Nutzungshinweis ausdrücklich zu bestätigen. Die Bestätigung wird mit Hinweisversion lokal gespeichert. Eine wesentlich geänderte Hinweisversion erfordert erneute Bestätigung. Sie erteilt keine Werkstattfreigabe. Unter Einstellungen ist der Hinweis jederzeit lesbar.

Updates erhalten Einstellungen, Adapterkonfigurationen, Fahrzeuge, Aufzeichnungen, Fehlerhistorien und Rückstellsperren außerhalb des Programmordners. Bei fehlgeschlagenem Update wird die vorherige Programmfassung soweit möglich wiederhergestellt; Sicherungsordner und Protokoll bis zur Klärung aufbewahren. Deinstallation bietet Behalten/Löschen persönlicher Daten; offene Rückstellsperren bleiben erhalten. Externe Aufnahmeordner, gemeinsame Laufzeiten und Treiber werden nicht entfernt.

Saubere Offline-Neuinstallation auf Windows 10/11 und Portable auf einem sauberen Windows sind mangels Testsystem offen. Ein COM-Adapter benötigt zusätzlich einen passenden vorhandenen Windows-Treiber. FTDI wird bis zur paketbezogenen Rechte-/Signaturprüfung nicht gebündelt und nicht automatisch installiert; vorhandene Treiber bleiben unberührt.


### Programmsymbol

Das neue freigegebene Motiv erscheint als Programm-, Fenster-, Taskleisten- und Verknüpfungssymbol. Bestehende Verknüpfungen auf dieselbe EXE übernehmen das Symbol beim Austausch der Programmdateien. Bei veraltetem Windows-Symbolcache die Verknüpfung neu erstellen bzw. eine alte Taskleistenanheftung lösen und neu anheften. Die aktuellen Screenshots stammen aus der tatsächlich laufenden Anwendung SDS Doctor mit synthetischen SIMULATION-Daten.


Die äußeren weißen Icon-Ecken sind transparent, einschließlich geglätteter Kontur ohne weißen Rand. Das Motiv bleibt erhalten. PNG und alle sieben 32-Bit-ICO-Größen enthalten echten Alpha. Versionsnummer weiterhin 0.1.23.
