# Meine Fahrzeuge und lokale Historie

**SDS Doctor 0.1.23 – öffentliche Beta.** Kostenlose kompilierte Windows-Anwendung; Quellcode privat. [Release und Prüfsummen](https://github.com/Xbrrudi/SDS-Doctor/releases/tag/v0.1.23). Verbindung über geeignetes **USB-KKL-Interface** oder **Bluetooth über geeignete ELM327-/Veepeak-Adapter mit seriellem Windows-SPP/COM-Port**. Reine BLE-Geräte ohne seriellen Port sind damit nicht zugesagt.

Der Katalog enthält **84 ECU-Profile**, keine 84 praktisch geprüften Motorräder. Weitere Windows-10/11-Systeme und Motorräder werden während der öffentlichen Beta geprüft. Automatisierte Tests, Aufzeichnungen, Besitzerberichte und noch ungeprüfte Profile bleiben getrennt. Keine neuen realen Stellgliedfreigaben.

[Setup](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Setup-win-x64.exe) · [Portable](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Portable-win-x64.zip) · [SHA256](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SHA256SUMS.txt) · [Handbuch DE](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-DE.pdf) · [Manual EN](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-EN.pdf)

---

Öffentliche Beta 0.1.23. Die folgenden Abläufe wurden automatisiert geprüft; weitere praktische System- und Fahrzeugprüfungen sind Beta-Arbeit.

Unter **Meine Fahrzeuge → Fahrzeug anlegen** Namen, Hersteller, Modell, Variante und Baujahr erfassen. Fahrgestellnummer, Kennzeichen, Kilometerstand, ECU-Kennung, Profil und Notizen sind optional. Mit **Speichern** wird das Fahrzeug ausgewählt. Angaben können später bearbeitet werden. Vor einer Diagnose prüfen, welches Fahrzeug ausgewählt ist.

Mehrere Motorräder dürfen dieselbe ECU-Kennung besitzen. Eine ECU-Kennung allein ist keine eindeutige Fahrzeugidentifikation. Der zuletzt gewählte Eintrag wird gespeichert, bestätigt aber nicht automatisch das heute angeschlossene Motorrad. Vor einer neuen Sitzung das richtige Fahrzeug ausdrücklich auswählen oder die noch unzugeordnete laufende Sitzung unter **Meine Fahrzeuge → Für diese Sitzung bestätigen** zuordnen. Die tatsächlich erkannte ECU muss zum Eintrag passen; ein noch leeres ECU-/Profilfeld kann dabei automatisch ergänzt werden. Eine automatische Wiederverbindung innerhalb derselben bestätigten Sitzung erhält die Zuordnung. Eine bereits bestätigte laufende Sitzung kann nicht stillschweigend einem anderen Fahrzeug zugeordnet werden.

Die **Fahrzeughistorie** zeigt Diagnosesitzungen, Fehler, Freeze-Frames, Aufzeichnungen, Löschanforderungen, Stellgliedereignisse, Vergleiche, Berichte und eigene Notizen. Fahrzeug, Suchtext, Ereignisart und Zeitraum lassen sich filtern. Weitere Einträge werden seitenweise geladen. Die Fehlerhäufigkeit zählt Abfragen, die einen Fehler meldeten, keine unabhängigen Defekte. Ein nicht mehr gemeldeter Fehler bleibt in der lokalen Historie erhalten.

Über **Vorhandene Aufzeichnung zuordnen** eine SDS-, CSV- oder ZIP-Aufzeichnung in die Historie des gewählten Fahrzeugs importieren. Für CSV-Dateien ohne ECU-Kontext möglichst das vollständige Diagnose-ZIP mit den zugehörigen Ereignissen verwenden. Unbekannte Rohdaten bleiben unbekannt; es wird kein Fahrzeugprofil hinzuerfunden.

**Alle Fahrzeugdaten sichern** erstellt eine lokale ZIP-Sicherung der Fahrzeugdatenbank und zugehöriger Dateien. Sie enthält private Fahrzeugangaben und wird nicht automatisch übertragen. **Dieses Fahrzeug exportieren** exportiert nur das gewählte Fahrzeug. **Fahrzeugdaten importieren** ergänzt importierte Fahrzeuge mit eigenen Kennungen und erhält bestehende Einträge. **Sicherung wiederherstellen** ersetzt nach Bestätigung die lokale Fahrzeugdatenbank; der bisherige Stand bleibt zusätzlich in einem Sicherungsordner erhalten. Diagnose und Aufzeichnung vorher beenden. Sicherungen separat aufbewahren. Adapter- und Programmeinstellungen außerhalb der Fahrzeugdatenbank sind kein Bestandteil dieses Fahrzeugdatenexports.

Das Löschen erfordert eine Bestätigung. Beim Löschen eines Fahrzeugs bleibt die Historie zunächst ohne Zuordnung erhalten. Beim endgültigen Löschen eines Historieneintrags vorher prüfen, ob eine Sicherung benötigt wird. Es findet keine automatische Übertragung dieser Daten statt.

Importierte Freeze-Frames erhalten eigene Historieneinträge. Identische Aufzeichnungen werden pro Fahrzeug anhand ihres Inhalts erkannt und nicht erneut als Fehlerbeobachtungen gezählt. Wiedergewonnene Dateien bleiben als solche in den Aufnahmemetadaten gekennzeichnet.

Datumsfilter beziehen sich auf den lokalen Kalendertag des Windows-Benutzers. Unbekannte ältere Zeitangaben werden als unbekannt angezeigt. Der Fehlerverlauf enthält die beobachteten Statusbytes. Mehrere lokale Exporte/Sicherungen hintereinander sind möglich; die Anwendung erlaubt dafür ausschließlich eigene lokale Exportdownloads.

![SDS Doctor 0.1.23](images/de-vehicles.png)

Tatsächliche laufende Anwendung, synthetische SIMULATION-Daten; kein Fahrzeugtest.

Beim Zuordnen einer importierten Aufzeichnung werden ihre verknüpften Freeze-Frames und Fehlerbeobachtungen gemeinsam zugeordnet. Eine bewusste spätere Neuzuordnung nimmt die bisher zugehörigen Einträge mit. Freeze-Details in der Historie zeigen Fehlercode, Status und übersetzte Beschreibung zusätzlich zu den Messwerten.
