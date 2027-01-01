# Automatische Aufzeichnungsregeln

**SDS Doctor 0.1.23 – öffentliche Beta.** Kostenlose kompilierte Windows-Anwendung; Quellcode privat. [Release und Prüfsummen](https://github.com/Xbrrudi/SDS-Doctor/releases/tag/v0.1.23). Verbindung über geeignetes **USB-KKL-Interface** oder **Bluetooth über geeignete ELM327-/Veepeak-Adapter mit seriellem Windows-SPP/COM-Port**. Reine BLE-Geräte ohne seriellen Port sind damit nicht zugesagt.

Der Katalog enthält **84 ECU-Profile**, keine 84 praktisch geprüften Motorräder. Weitere Windows-10/11-Systeme und Motorräder werden während der öffentlichen Beta geprüft. Automatisierte Tests, Aufzeichnungen, Besitzerberichte und noch ungeprüfte Profile bleiben getrennt. Keine neuen realen Stellgliedfreigaben.

[Setup](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Setup-win-x64.exe) · [Portable](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Portable-win-x64.zip) · [SHA256](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SHA256SUMS.txt) · [Handbuch DE](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-DE.pdf) · [Manual EN](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-EN.pdf)

---

Entwicklungsstand 0.1.23; neue Funktionen werden lokal abgenommen. Die manuelle Aufzeichnung bleibt separat verfügbar.

1. Fahrzeug auswählen und die Diagnose beenden, bevor Regeln bearbeitet werden.
2. Unter **Aufzeichnungsregeln** dasselbe Fahrzeug auswählen und **Regel erstellen** öffnen.
3. Einen Namen vergeben und die Regel aktivieren.
4. Ereignisse oder Messwertbedingungen hinzufügen. Mit UND müssen alle Bedingungen gleichzeitig gelten; mit ODER genügt eine.
5. Vorlauf, Nachlauf, Mindestdauer, Maximaldauer und Wiederholsperre einstellen und speichern.

Unterstützt werden neue Fehler, geänderte Statusbytes, Messwertgrenzen, gültige Messwertänderungen einschließlich Gangwechsel, beobachteter Motorstart/-stopp, Verbindungsverlust/-wiederherstellung und Stellgliedereignisse. Ein bereits laufender Motor bei der ersten Messung ist kein nachgewiesener Start. Messwerte und Geschwindigkeit stehen nur zur Verfügung, wenn das gewählte Profil gültige Werte liefert. Fehlende Werte erfüllen keine Grenzwertbedingung. Grenzwerte verwenden die angezeigte physikalische Einheit.

Hysterese verhindert wiederholtes Umschalten am Grenzwert. Eine Haltezeit ist nur für Messwertgrenzen zulässig; Ereignisse haben Haltezeit null. Mindestdauer und Nachlauf beziehen sich auf die Aufnahme nach der Auslösung; der Vorlauf kommt hinzu. Vorlauf ist auf 120 Sekunden begrenzt, die Maximaldauer nach Auslösung auf eine Stunde. Die Wiederholsperre und erneute Freigabe der Bedingung verhindern dauernde Neuauslösung. Ein weiterer Treffer einer bereits laufenden Regel kann den Nachlauf innerhalb der Maximaldauer verlängern.

Vorlauf und Schreibwarteschlange sind begrenzt. Es laufen höchstens 16 automatische Aufzeichnungen gleichzeitig. Dateien, Dateianzahl und Gesamtspeicher besitzen Grenzen; alte Aufzeichnungen werden nicht ungefragt gelöscht. Bei Speicher- oder Warteschlangenfehlern erscheint eine Fehlermeldung. Aufzeichnungen prüfen und ausreichend freien Speicher schaffen. Eine nach einem Absturz wiedergefundene Teilaufzeichnung wird als wiederhergestellt gekennzeichnet; die letzte unvollständige CSV-Zeile wird verworfen.

Regeln zeichnen ausschließlich auf. Sie senden keine Stellgliedbefehle und erweitern keine Schreibfreigabe. Automatische Aufzeichnungen werden mit dem Fahrzeug verknüpft und können als CSV wiedergegeben werden. Die Auswahl der Regel und Auslöseereignisse stehen in der zugehörigen Metadatendatei.

![SDS Doctor 0.1.23](images/de-triggers.png)

Tatsächliche laufende Anwendung, synthetische SIMULATION-Daten; kein Fahrzeugtest.
