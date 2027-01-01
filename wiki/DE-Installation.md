# Installation, Updates und Deinstallation

**SDS Doctor 0.1.23 – öffentliche Beta.** Kostenlose kompilierte Windows-Anwendung; Quellcode privat. [Release und Prüfsummen](https://github.com/Xbrrudi/SDS-Doctor/releases/tag/v0.1.23). Verbindung über geeignetes **USB-KKL-Interface** oder **Bluetooth über geeignete ELM327-/Veepeak-Adapter mit seriellem Windows-SPP/COM-Port**. Reine BLE-Geräte ohne seriellen Port sind damit nicht zugesagt.

Der Katalog enthält **84 ECU-Profile**, keine 84 praktisch geprüften Motorräder. Weitere Windows-10/11-Systeme und Motorräder werden während der öffentlichen Beta geprüft. Automatisierte Tests, Aufzeichnungen, Besitzerberichte und noch ungeprüfte Profile bleiben getrennt. Keine neuen realen Stellgliedfreigaben.

[Setup](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Setup-win-x64.exe) · [Portable](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Portable-win-x64.zip) · [SHA256](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SHA256SUMS.txt) · [Handbuch DE](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-DE.pdf) · [Manual EN](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-EN.pdf)

---

[Wiki](Home.md) · [English](EN-Installation.md) · [Erste Schritte](DE-Erste-Schritte.md)

SDS Doctor 0.1.23 wird als öffentliche Beta bereitgestellt. Ausschließlich [offizielle Releases von SDS Doctor](https://github.com/Xbrrudi/SDS-Doctor/releases) verwenden und SHA256SUMS.txt prüfen. Die kostenlose kompilierte Anwendung ist Closed Source; Benutzer benötigen keinen Zugriff auf die private Entwicklung.

## Voraussetzungen

Windows 10 22H2 x64 oder Windows 11 x64 mit Unterstützung für .NET 10/WebView2; Windows ARM64 und andere Betriebssysteme sind nicht abgenommen. Für Entpacken/Installation einschließlich temporärer Startprüfung mehrere GiB freien Speicher vorsehen (empfohlen mindestens 8 GiB, zusätzlich Platz für Aufzeichnungen). Programmdateien benötigen ungefähr 1,1 GB. Ein passender Diagnoseadapter mit Windows-Treiber und fahrzeugspezifischem Kabel wird nur für Live-Diagnose benötigt.

**Kein Python, Node.js, Entwicklungswerkzeug, separates .NET oder Internet für Installation, Wiedergabe, Fahrzeugverwaltung und PDF nötig.** Beide Pakete enthalten self-contained .NET 10.0.16 und Fixed WebView2 159.0.4402.78. Setup enthält zusätzlich den vollständigen signierten Microsoft-Evergreen-Offlineinstaller. Kein WebView2-Onlinebootstrapper.

Saubere Windows-10-/11-Systeme ohne Netz und ohne Laufzeiten sind bislang **nicht praktisch abgenommen**, weil keine Test-VMs verfügbar sind. Der Entwicklerhost und Actions ersetzen diese Prüfung nicht; weitere Systeme werden während der öffentlichen Beta geprüft.

## Setup vollständig offline

1. Setup-EXE und SHA256SUMS zu Hause herunterladen, Prüfsumme kontrollieren und auf das Zielgerät kopieren.
2. Diagnose/Recording beenden und persönliche Daten sichern. SDS Doctor schließen.
3. SDS-Doctor-0.1.23-Setup-win-x64.exe starten, Deutsch oder English wählen. Neuinstallation: standardmäßig C:\Program Files\SDS Doctor mit Administratorrechten; alternativ ausdrücklich nur für den aktuellen Benutzer. Vorhandene Installationen behalten automatisch ihren bisherigen Installationsbereich und ihr Verzeichnis.
4. Eine ausreichend neue installierte Evergreen-Runtime wird erkannt und nicht zurückgestuft. Sonst wird das vollständige mitgelieferte Microsoft-Paket ausgeführt. Eventuelle Windows-Berechtigungs-/Neustarthinweise beachten. Die enthaltene Fixed-Runtime steht als lokaler Rückfall bereit.
5. Setup entpackt den Kandidaten zunächst temporär und prüft tatsächlichen Renderer, JavaScript und lokale Datenbank, bevor eine vorhandene Installation verändert wird. Nach Installation erfolgt eine weitere Startprüfung im Zielordner. Ein fehlgeschlagener Test darf nicht als Erfolg bestätigt werden. Protokoll aufbewahren und bei Fehlern nicht mit Live-Diagnose fortfahren.
6. Nach erfolgreichem Abschluss starten und ein mit SIMULATION gekennzeichnetes Beispiel abspielen. Sprache, Datenpfade und Fahrzeugauswahl kontrollieren.

Setup selbst lädt keine Komponenten nach. Der optionale FTDI-Informationslink öffnet nur auf ausdrücklichen Wunsch die Herstellerseite; für eine Garage ohne Netz Treiber vorher beschaffen. FTDI und CH340/CH341 sind nicht gebündelt, da Weitergaberechte nicht abschließend geprüft sind. Offizielle passende Treiber bzw. Windows Update verwenden; keine neueren geeigneten Treiber ersetzen. [Diagnoseadapter](DE-Diagnoseadapter.md).

## Portable ZIP

SDS-Doctor-0.1.23-Portable-win-x64.zip vollständig in einen eigenen Ordner entpacken; alle Unterordner erhalten, nicht aus der ZIP starten. SDSDoctor.exe öffnen. Fixed WebView2 ist bereits enthalten; keine installierte Evergreen-Runtime erforderlich. Der Programmstart setzt die erforderlichen Windows-AppContainer-Leseberechtigungen für seine mitgelieferte Runtime selbst. Bei Startproblemen die konkrete Fehlermeldung und den entpackten Ordner prüfen. Sicherheitsmechanismen nicht deaktivieren. Portable-Updates immer als vollständiges neues Paket in einen neuen Ordner entpacken.

## Persönliche Daten und Sicherung

| Daten | Speicherort |
|---|---|
| Sprache, Adapter und Anzeige | %LOCALAPPDATA%\KradScan\connection.json, preferences.json |
| Updateoptionen | %LOCALAPPDATA%\KradScan\update-settings.json |
| Fahrzeuge, Historie, Regeln und Berichte | %LOCALAPPDATA%\KradScan\Fleet |
| Browserprofil | %LOCALAPPDATA%\KradScan\WebView2 |
| Installierte Aufnahmen | %LOCALAPPDATA%\KradScan\Recordings |
| Portable-Aufnahmen | KradScan-Logs neben dem Programmordner |
| Zusätzliche Rückstellsperre | %LOCALAPPDATA%\KradScan\Werkstatt-Rueckstellung-offen.json |

Die Oberfläche zeigt den tatsächlichen Aufnahmeort. Vorhandene ältere Aufnahmen werden zusätzlich lesend gefunden. Fahrzeugbackup unter Meine Fahrzeuge sichert Fleet und seine Anlagen. Programmeinstellungen und externe Aufnahmeordner separat kopieren. Eine ECU-Kennung allein identifiziert kein Motorrad.

## Automatische Updateprüfung

![Updateeinstellungen der laufenden Anwendung](images/de-updates.png)

Tatsächliche Aufnahme von 0.1.23 mit synthetischem Replay und HTTP-Testantwort, kein Fahrzeug- oder öffentlicher Updateinstallationstest.

Asynchron beim Start, maximal einmal in 24 Stunden; unter Einstellungen abschaltbar und manuell auslösbar. Stable/Beta, SemVer, Release Notes, Setup/Portable-Auswahl, Version überspringen und morgen erinnern sind verfügbar. Nur öffentliche freigegebene Releases von Xbrrudi/SDS-Doctor werden angeboten; Entwürfe bleiben unsichtbar. Netzwerkfehler beeinträchtigen Diagnose und Start nicht. Original-Releasenotizen behalten ihre veröffentlichte Sprache.

Programminterne Downloads werden gegen SHA256SUMS geprüft und vor Verwendung erneut gehasht. Keine automatische Installation: zusätzliche Zustimmung erforderlich. Jede geladene Diagnose-/Replay-Sitzung, Aufnahme, Wiederverbindung, Transport-/Werkstatt-/Simulationsaktivität sowie Datenwartung sperrt Verwendung. Erst Daten sichern, trennen, Vorgänge beenden und Sitzung schließen. Setup startet interaktiv; Portable öffnet nur den Explorer zum manuellen Entpacken. Keine Fahrzeugdatenübertragung und keine Telemetrie.

## Update und Deinstallation

Updates erhalten Fahrzeugdaten, Historie, Berichte, Trigger, Einstellungen, Adapterdaten, Aufnahmen und Sperrmarker. Beim Wechsel Portable/Setup werden externe Aufzeichnungen nicht automatisch verschoben. Nicht mehrere Versionen denselben COM-Port benutzen lassen.

Deinstallation über Windows → Einstellungen → Apps → SDS Doctor. Der Dialog fragt, ob persönliche Daten behalten oder gelöscht werden sollen; **Nein behält die Daten**, Abbrechen bricht ab. Löschung betrifft nur bekannte eigene Daten des aktuellen Windows-Benutzers. Externe Aufnahmeordner und gemeinsame Laufzeiten/Treiber bleiben erhalten. **Offene Rückstellsperren bleiben auch bei gewählter Datenlöschung bestehen.** Neuinstallation oder Entfernen eines Markers ist keine Bestätigung einer mechanischen Rückstellung. Silent-Uninstall behält Daten standardmäßig; explizite administrative Automation ist gesondert dokumentiert.

Portable besitzt keinen Uninstaller. Nach normalem Beenden ausschließlich den Programmordner entfernen, benachbarte Aufnahmen und benutzerbezogene Daten zuvor sichern. [Fehlerbehebung](DE-Fehlerbehebung.md).

Bei Updates bleibt der vorherige Programmordner als benachbarte before-update-Rettungskopie erhalten. Er benötigt zusätzlichen Speicher und enthält keine automatische Bestätigung eines Fahrzeugzustands. Erst nach geprüfter neuer Installation und Sicherung benötigter eigener Dateien kann diese alte Programmkopie manuell entfernt werden. Bei fehlgeschlagener Zielstartprüfung werden Vorversion und ihre Registrierung ausdrücklich zurückgesichert; Setup-Protokoll und getrennte fehlgeschlagene Kopie aufbewahren.

Laufzeitauswahl: Die Anwendung verwendet bevorzugt die vollständig mitgelieferte Fixed-WebView2-Laufzeit. Evergreen bleibt als installierte Alternative verfügbar und wird durch SDS Doctor nicht zurückgestuft. Die mitgelieferte Fixed-Version benötigt Sicherheitsupdates durch neue vollständige SDS-Doctor-Pakete.

## Update von 0.1.22 auf 0.1.23

Die Oberflächenpräferenz wird als zusätzliches Feld in den bisherigen lokalen Einstellungen gespeichert. Alte Dateien ohne Darstellungsgröße starten im kompakten Modus. Einstellungen, Fahrzeuge, Trigger und Aufzeichnungen werden beim Update nicht gelöscht. Der vollständig offline bereitgestellte Installationsmechanismus und die erforderlichen Adaptertreiber bleiben unverändert.


## Public Beta: Offline-Setup und Fortschritt

Setup und Portable enthalten self-contained .NET und Fixed WebView2; das Setup enthält zusätzlich den vollständigen Evergreen-Standalone-Installer x64. Keine Online-Bootstrapper. Eine geeignete vorhandene Evergreen-Version wird nicht neu installiert oder zurückgestuft. Falls Evergreen nicht verfügbar ist, wird der mitgelieferte Fixed-Renderer tatsächlich gestartet und zusammen mit der lokalen Datenbank geprüft. Eine fehlgeschlagene Startprüfung bestätigt keinen Erfolg.

Das Setup zeigt abgeschlossene Phasen und den aktuellen Schritt. Ein messbares Entpacken/Kopieren verwendet tatsächliche Datei-/Bytefortschritte; Startprüfungen und Abhängigkeitsinstallation verwenden einen animierten Warteindikator ohne Zeitprognose. Das Installationsprotokoll lässt sich im Setup öffnen und wird benutzerbezogen unter SDS Doctor/Installation aufbewahrt. Fehlercode, Komponente und ggf. Neustartbedarf beachten. Auf der Abschlussseite sind Start und Desktopverknüpfung wählbar.

Beim ersten normalen Programmstart – auch Portable – ist der Nutzungshinweis ausdrücklich zu bestätigen. Die Bestätigung wird mit Hinweisversion lokal gespeichert. Eine wesentlich geänderte Hinweisversion erfordert erneute Bestätigung. Sie erteilt keine Werkstattfreigabe. Unter Einstellungen ist der Hinweis jederzeit lesbar.

Updates erhalten Einstellungen, Adapterkonfigurationen, Fahrzeuge, Aufzeichnungen, Fehlerhistorien und Rückstellsperren außerhalb des Programmordners. Bei fehlgeschlagenem Update wird die vorherige Programmfassung soweit möglich wiederhergestellt; Sicherungsordner und Protokoll bis zur Klärung aufbewahren. Deinstallation bietet Behalten/Löschen persönlicher Daten; offene Rückstellsperren bleiben erhalten. Externe Aufnahmeordner, gemeinsame Laufzeiten und Treiber werden nicht entfernt.

Saubere Offline-Neuinstallation auf Windows 10/11 und Portable auf einem sauberen Windows sind mangels Testsystem offen. Ein COM-Adapter benötigt zusätzlich einen passenden vorhandenen Windows-Treiber. FTDI wird bis zur paketbezogenen Rechte-/Signaturprüfung nicht gebündelt und nicht automatisch installiert; vorhandene Treiber bleiben unberührt.


Der erste Public-Beta-Entwurf verwendet den Tag `v0.1.23` und das GitHub-Prerelease-Merkmal. Der stabile Updatekanal bietet ihn nicht an; für Beta-Angebote unter Einstellungen „Beta- und andere Vorabversionen berücksichtigen“ aktivieren. Entwürfe werden nie angeboten.


Bereits im ersten Nutzungshinweis kann Deutsch oder Englisch gewählt werden. Ein Sprachwechsel setzt dessen Checkbox zurück. Die bestätigte Sprache wird für die anschließende Anwendung gespeichert; Diagnose-/Adaptereinstellungen bleiben erhalten.


### Programmsymbol

Das neue freigegebene Motiv erscheint als Programm-, Fenster-, Taskleisten- und Verknüpfungssymbol. Bestehende Verknüpfungen auf dieselbe EXE übernehmen das Symbol beim Austausch der Programmdateien. Bei veraltetem Windows-Symbolcache die Verknüpfung neu erstellen bzw. eine alte Taskleistenanheftung lösen und neu anheften. Die aktuellen Screenshots stammen aus der tatsächlich laufenden Anwendung SDS Doctor mit synthetischen SIMULATION-Daten.

Aktuelle Ansicht der tatsächlich laufenden Anwendung mit freigegebenem Icon. Datenquelle: synthetische SIMULATION, kein Fahrzeugtest.

![SDS Doctor 0.1.23 – DE – SIMULATION](images/de-icon-start.png)


Die äußeren weißen Icon-Ecken sind transparent, einschließlich geglätteter Kontur ohne weißen Rand. Das Motiv bleibt erhalten. PNG und alle sieben 32-Bit-ICO-Größen enthalten echten Alpha. Versionsnummer weiterhin 0.1.23.


## Umbenennung und vorhandene Installationen

[Migration bisheriger KradScan-Installationen](DE-Migration.md). Die stabile Installationsidentität bleibt erhalten; ein erzwungener Bereichswechsel wird abgelehnt. Anwenderdaten werden nicht verschoben. Vor dem Wechsel werden vorhandene Daten kopiert und anhand von SHA256 verifiziert; bei Fehlern bleiben Originaldaten und die bisherige Installation erhalten. Der normale Programmstart prüft die Sicherung ebenfalls. Bei einer systemweiten Neuinstallation verarbeitet der Installer keine Daten des erhöht gestarteten Kontos; persönliche Daten gehören dem jeweiligen später startenden Benutzer.

Die benutzerbezogene Deinstallation kann persönliche Daten nach ausdrücklicher Auswahl entfernen; ausstehende Rückstellsperren und Migrationssicherungen bleiben erhalten. Die systemweite Deinstallation entfernt keine persönlichen Benutzerprofile.

## Ergänzte Komponentenbedingungen 31.12.2026

Setup und der erste normale Programmstart zeigen die vollständigen Microsoft-Komponentenbedingungen sowie SmartScreen-/Datenschutzhinweise. Die neue Zustimmungskennung `2026-12-31.1` erfordert auch bei zuvor bestätigter Version eine erneute Zustimmung. Ohne Zustimmung wird der normale Programmstart abgebrochen. Es werden dadurch keine Diagnose-Schreibrechte erteilt. LGPL-Rechte für is7z bleiben erhalten; Quellen und Originaltexte liegen im Ordner `licenses`.
