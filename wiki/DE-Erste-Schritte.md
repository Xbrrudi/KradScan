# Erste Schritte

**SDS Doctor 0.1.23 – öffentliche Beta.** Kostenlose kompilierte Windows-Anwendung; Quellcode privat. [Release und Prüfsummen](https://github.com/Xbrrudi/SDS-Doctor/releases/tag/v0.1.23). Verbindung über geeignetes **USB-KKL-Interface** oder **Bluetooth über geeignete ELM327-/Veepeak-Adapter mit seriellem Windows-SPP/COM-Port**. Reine BLE-Geräte ohne seriellen Port sind damit nicht zugesagt.

Der Katalog enthält **84 ECU-Profile**, keine 84 praktisch geprüften Motorräder. Weitere Windows-10/11-Systeme und Motorräder werden während der öffentlichen Beta geprüft. Automatisierte Tests, Aufzeichnungen, Besitzerberichte und noch ungeprüfte Profile bleiben getrennt. Keine neuen realen Stellgliedfreigaben.

[Setup](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Setup-win-x64.exe) · [Portable](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Portable-win-x64.zip) · [SHA256](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SHA256SUMS.txt) · [Handbuch DE](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-DE.pdf) · [Manual EN](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-EN.pdf)

---

[Wiki](Home.md) · [English](EN-Getting-started.md) · [Zurück: Installation](DE-Installation.md) · [Weiter: Unterstützte Motorräder](DE-Unterstuetzte-Motorraeder.md)

## Zuerst ohne Fahrzeug ausprobieren

1. SDS Doctor starten und unter **Einstellungen** die Sprache wählen.
2. Auf der **Startseite** oder unter **Aufzeichnungen** eine synthetische Beispieldatei öffnen.
3. Die Wiedergabe über **Pause**, **Einzelschritt**, **Von vorn** und **Alles auswerten** bedienen.
4. **Übersicht**, **Live-Daten**, **Fehlerspeicher** und **Freeze-Frames** öffnen.
5. Einen Diagnoseexport erstellen und diesen erneut öffnen.

Eine Beispieldatei ist kein Fahrzeugnachweis. Messwerte einer Aufzeichnung beschreiben die gespeicherten Daten, nicht den Zustand eines jetzt angeschlossenen Motorrads. Die Wiedergabe sendet keine Fahrzeugbefehle.

## Fahrzeug vorbereiten

Das Motorrad standsicher abstellen und die fahrzeugspezifischen Werkstattvorgaben beachten. Das passende Anschlusskabel verwenden. Für den ersten Verbindungsversuch den Motor ausgeschaltet lassen und die Zündung einschalten. Nur einen Adapter gleichzeitig mit der ECU verbinden. SDS Doctor während der Bedienung nicht als Ablenkung beim Fahren verwenden.

Unter [Unterstützte Motorräder](DE-Unterstuetzte-Motorraeder.md) den bisherigen Prüfstatus prüfen. Eine ähnliche Modellbezeichnung ist kein Beleg für identische ECU-Daten. Keine fremden Profile durch Umbenennen einer Aufzeichnung erzwingen.

## Adapter wählen und verbinden

1. USB-KKL anstecken oder Veepeak/ELM327 unter Windows koppeln.
2. **Adapter** öffnen. Die COM-Port-Liste wird automatisch aktualisiert; bei Bedarf **COM-Ports aktualisieren** wählen.
3. Den tatsächlichen Anschluss auswählen. Bei Bluetooth üblicherweise den **ausgehenden** seriellen Port verwenden; feste COM-Nummern gelten nicht für andere Rechner.
4. Für ELM327 eine unterstützte Baudrate wählen: 9600, 38400 oder 115200. KKL verwendet 10400 Baud.
5. **Adapter testen** wählen. Ein erfolgreicher Adaptertest bestätigt die PC-Adapter-Verbindung, noch keine Kommunikation mit dem Motorrad.
6. **Verbinden** wählen und auf eine gültige Steuergerätekennung warten.
7. Unter **Übersicht** ECU-Kennung, Modell und Prüfstatus lesen. Ein unbekanntes oder statisches Profil kann Rohtelegramme liefern, ohne freigegebene Live-Messwerte anzuzeigen.

## Diagnose und Abschluss

Für einen nachvollziehbaren Mitschnitt vor dem Adaptertest unter **Aufzeichnungen → Aufzeichnung starten** beginnen. Dann Live-Daten ansehen, die letzte Fehlerabfrage und den Fehlerverlauf unterscheiden und Freeze-Frames bei Bedarf ausdrücklich abfragen. Fehler nicht allein zu Testzwecken löschen. Die Löschfunktion und der Werkstattmodus haben zusätzliche Bedingungen, die in ihren eigenen Wiki-Seiten erläutert werden.

Zum Abschluss **Trennen** wählen, das Ende der Verbindung abwarten, die Aufnahme beenden und benötigte Daten exportieren. Ein manueller Verbindungsabbruch stoppt auch automatische Wiederverbindungsversuche. Bei einem Fehler den vollständigen Mitschnitt behalten und [Fehlerbehebung](DE-Fehlerbehebung.md) lesen.

---

[Wiki](Home.md) · [English](EN-Getting-started.md) · [Zurück: Installation](DE-Installation.md) · [Weiter: Unterstützte Motorräder](DE-Unterstuetzte-Motorraeder.md)


Die Sprache lässt sich auch bei laufender Diagnose oder Wiedergabe unter Einstellungen umstellen. Schnell aufeinanderfolgende Sprachauswahlen werden der Reihe nach gespeichert; die zuletzt gewählte Sprache bleibt erhalten. Die Diagnosesitzung und ihre Rohdaten werden dabei nicht zurückgesetzt.

## Darstellung auf Werkstatt-Laptops

**Kompakt** ist voreingestellt. Unter Einstellungen → Darstellung bei Bedarf Normal oder Groß wählen; ein Neustart ist nicht nötig. Auf kleinen Fenstern nur den Inhalt scrollen. Ist die Navigation höher als der verfügbare Platz, kann auch sie gescrollt werden, während die Supportlinks sichtbar bleiben.
