# Zwei Aufzeichnungen vergleichen

**SDS Doctor 0.1.23 – öffentliche Beta.** Kostenlose kompilierte Windows-Anwendung; Quellcode privat. [Release und Prüfsummen](https://github.com/Xbrrudi/SDS-Doctor/releases/tag/v0.1.23). Verbindung über geeignetes **USB-KKL-Interface** oder **Bluetooth über geeignete ELM327-/Veepeak-Adapter mit seriellem Windows-SPP/COM-Port**. Reine BLE-Geräte ohne seriellen Port sind damit nicht zugesagt.

Der Katalog enthält **84 ECU-Profile**, keine 84 praktisch geprüften Motorräder. Weitere Windows-10/11-Systeme und Motorräder werden während der öffentlichen Beta geprüft. Automatisierte Tests, Aufzeichnungen, Besitzerberichte und noch ungeprüfte Profile bleiben getrennt. Keine neuen realen Stellgliedfreigaben.

[Setup](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Setup-win-x64.exe) · [Portable](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Portable-win-x64.zip) · [SHA256](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SHA256SUMS.txt) · [Handbuch DE](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-DE.pdf) · [Manual EN](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-EN.pdf)

---

Entwicklungsstand 0.1.23, Abnahme läuft.

Unter **Aufzeichnungen vergleichen** die Dateien A und B laden. SDS, Diagnose-CSV und Diagnose-ZIP werden lokal gelesen. Bis zu sechs gemeinsame Messwerte mit kompatiblen Einheiten auswählen und **Vergleich aktualisieren** ausführen. Blau kennzeichnet A, Orange B. Die ECU-Kennungen beider Quellen bleiben sichtbar; eine ähnliche Kurve bestätigt keine fahrzeugspezifische Kalibrierung.

Aufnahmen mit Zeitstempeln verwenden Sekunden seit dem ersten Messwert. Alte Dateien ohne Zeitstempel verwenden ausdrücklich Datensatznummern. Zeit- und Datensatzachsen können nicht als gemeinsame Zeitachse verglichen werden. Eine fehlende Zeitbasis wird nicht geschätzt. Ein manueller Versatz oder ein gemeinsames aufgezeichnetes Ereignis richtet B relativ zu A aus.

Mit Von/Bis einen Ausschnitt wählen. Das Mausrad vergrößert oder verkleinert den Ausschnitt, Umschalt+Mausrad verschiebt ihn. Ein Klick in die Kurve setzt den Cursor. Minima, Maxima und Mittelwerte beziehen sich auf den gewählten Ausschnitt. Cursorwerte sind nahe gelegene tatsächlich aufgezeichnete Messpunkte; es wird nicht über Lücken interpoliert. Die Differenz ist B minus A. Prozentwerte fehlen bei Bezugswert null oder fehlenden Daten. Unterschiedliche Abtastraten werden nicht durch erfundene Messpunkte angeglichen.

Fehler und Freeze-Frames beider Quellen sind separat gegenübergestellt. **Vergleich exportieren** speichert eine JSON-Datei. Nach Fahrzeugauswahl kann der Vergleich in dessen Historie gespeichert und im Diagnosebericht ausgegeben werden. Exportierte Vergleiche können private Daten enthalten; vor einer Weitergabe prüfen.

![SDS Doctor 0.1.23](images/de-comparison.png)

Tatsächliche laufende Anwendung, synthetische SIMULATION-Daten; kein Fahrzeugtest.

![SDS Doctor comparison](images/de-comparison-chart.png)

Diagramme der tatsächlich laufenden Anwendung; zwei synthetische SIMULATION-Aufzeichnungen.
