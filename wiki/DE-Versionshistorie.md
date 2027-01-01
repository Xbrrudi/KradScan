# Versionshistorie

**SDS Doctor 0.1.23 – öffentliche Beta.** Kostenlose kompilierte Windows-Anwendung; Quellcode privat. [Release und Prüfsummen](https://github.com/Xbrrudi/SDS-Doctor/releases/tag/v0.1.23). Verbindung über geeignetes **USB-KKL-Interface** oder **Bluetooth über geeignete ELM327-/Veepeak-Adapter mit seriellem Windows-SPP/COM-Port**. Reine BLE-Geräte ohne seriellen Port sind damit nicht zugesagt.

Der Katalog enthält **84 ECU-Profile**, keine 84 praktisch geprüften Motorräder. Weitere Windows-10/11-Systeme und Motorräder werden während der öffentlichen Beta geprüft. Automatisierte Tests, Aufzeichnungen, Besitzerberichte und noch ungeprüfte Profile bleiben getrennt. Keine neuen realen Stellgliedfreigaben.

[Setup](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Setup-win-x64.exe) · [Portable](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Portable-win-x64.zip) · [SHA256](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SHA256SUMS.txt) · [Handbuch DE](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-DE.pdf) · [Manual EN](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-EN.pdf)

---

[Wiki](Home.md) · [English](EN-Version-history.md) · [Zurück: FAQ](DE-FAQ.md) · [Weiter: Copyright und Lizenzhinweise](DE-Copyright-und-Lizenzhinweise.md)

Diese Übersicht beschreibt Benutzerfunktionen. Frühere Versionsangaben beruhen auf der vorhandenen Projektdokumentation; sie sind keine neue Fahrzeugvalidierung der C#-Portierung. SDS Doctor wird kostenlos als Closed-Source-Anwendung bereitgestellt. Version 0.1.21 ist vorerst ein lokaler Entwicklungs- und Abnahmestand, kein veröffentlichter GitHub-Release.

| Version | Benutzerrelevante Änderung |
|---|---|
| 0.1.21 · lokaler Abnahmestand | Kostenlose Closed-Source-Portierung nach C# mit .NET 10 LTS und WebView2; Windows-x64-Portable und zweisprachiges Setup. DE/EN-Sprachwahl, automatische Live-Abschlusssicherung, Erkennung älterer Aufnahmen und dauerhafte Rückstellsperre. Neu lokal integriert: öffentliche Updateprüfung mit 24-h-Startintervall, manueller Prüfung, optionalen Vorabversionen, SemVer, Original-Releasenotizen, Paketempfehlung und SHA256SUMS-Prüfung. Behoben: Ein während einer mehrseitigen Prüfung geänderter stabiler/Beta-Kanal konnte das Updateangebot verlieren. Die Auswahl erfolgt jetzt mit dem beim Abschluss aktuellen Kanal; beide Wechselrichtungen sind automatisiert geprüft. Keine automatische Installation; weitere Bestätigung und vollständige Diagnosesperren. Der vollständige lokale Softwarelauf sowie HTTP-/SHA256-/DE/EN-GUI-Prüfungen und 32 Setup-Hostprüfungen sind bestanden. Die Updateprüfung nutzt synthetische Angebote/Testdateien; kein real veröffentlichtes Update wurde installiert. Die zweistündige Simulation des korrigierten Updater-Stands ist bestanden, einschließlich Offlinefehlern der Updateprüfung und Sprachwechsel während Diagnose. Die abschließende Releasefreigabe bleibt offen; keine neue Fahrzeugfreigabe oder Veröffentlichung. |
| 0.1.20 | Eigenständiger Laufzeitkatalog mit allen 84 ECU-Profilen; bisherige technische Zuordnungen und Schreibsperren beibehalten. Synthetische öffentliche Beispieldateien vom privaten Referenzbestand getrennt. |
| 0.1.19 | Deutsch/English, dauerhafte Sprachwahl, Copyright-/Projektverweis und freiwilliges Teilen von Logs; eng begrenzter experimenteller C90-Löschpfad mit Vorher-Archiv und Nachleseprüfung. |
| 0.1.18 | Getrennter experimenteller C90-PAIR-Werkstattmodus mit manueller Bestätigung, kurzer Sollzeit, Rückstellversuch, dauerhaftem Journal und Sperre bei unbestätigtem Ausgang. |
| 0.1.17 | Profilbezogene Freigabeüberwachung und Simulations-Rückstelllogik für Bedingungs-, Daten- und Verbindungsverlust. |
| 0.1.16 | Stellgliedkatalog und Offline-Simulation mit wählbaren Antwort-/Fehlerszenarien; keine allgemeine reale Stellgliedfreigabe. |
| 0.1.15 | Wiederverbindung nach unbeabsichtigtem Verlust über denselben gespeicherten Adapter; getrennte Diagnoseabschnitte und erhaltener Fehlerverlauf. |
| 0.1.14 | Benutzerbezogen gespeicherter letzter erfolgreicher Adapter und abschaltbare automatische Verbindung. |
| 0.1.13 | ECU-Kontext in Telegrammaufzeichnungen; vorhandene Identitätsantwort beim später gestarteten Mitschnitt erhalten. |
| 0.1.12 | Getrennte experimentelle C90-DTC-Lesevariante; weitere Versuche bei fehlender/ungültiger Antwort für die Sitzung beenden. |
| 0.1.11 | Ausgewählte C90-Kernwerte anhand einer Fahrzeug-Leerlaufaufzeichnung: Öltemperatur und Neutralanzeige; Fahrt-/Gangvalidierung offen. |
| 0.1.10 | Fehlergruppen nach ECU/Sitzung/Code, Statusvarianten und passende Freeze-Frame-Verknüpfungen. |
| 0.1.9 | Vergleich von bis zu sechs Messwertkurven, echte Minima/Maxima und vergrößerte Einzelansicht. |
| 0.1.8 | Eigene gespeicherte Aufzeichnungen erneut öffnen; Import von Telegramm-CSV und SDS-Doctor-ZIP; portable Buildvorbereitung der damaligen Python-Version. |
| 0.1.7 | Manuelle Live-Aufzeichnung fortlaufend auf Festplatte, einschließlich Adapterdialog und fehlgeschlagener Verbindungsversuche. |
| 0.1.6 | COM-Port-Aktualisierung beim ersten Seitenaufruf korrigiert. |
| 0.1.5 | Vollständige Windows-COM-Liste und ergänzende Registry-Erkennung ohne ungeprüfte FTDI-Freigabe. |
| 0.1.4 | Automatische COM-Port-Aktualisierung mit Hotplug und erhaltener gültiger Auswahl. |
| 0.1.3 | Lesende SDS-Live-Verbindung über KKL und ELM327, explizite Freeze-Abfrage und Adapterprotokoll im Export. |
| 0.1.2 | Fließender Messwertverlauf in Übersicht und Live-Daten mit gleitendem 350-Datensatzfenster, stabiler Skalierung und animierter Darstellung zwischen Replay-Schritten. |
| 0.1.1 | SDS-Doctor-Name und vollständige Weboberfläche mit Unterseiten, Filtern und Export. |
| 0.1.0 | Erste eigenständige Diagnoseanwendung mit Offline-Replay, Profilidentifikation, Messwerten, Fehlern, Freeze-Frames und CSV-Export. |

Änderungen an Bedienung, Profilen, Sicherheitsbedingungen oder Paketanforderungen werden in beiden Wiki-Sprachen gemeinsam mit der Funktion aktualisiert. Eine Änderung der Software erhöht den Prüfstatus eines Fahrzeugs nicht automatisch.

## Veröffentlichungsmodell

Im öffentlichen [Projekt SDS Doctor](https://github.com/Xbrrudi/SDS-Doctor) erscheinen ausschließlich ausdrücklich freigegebene fertige Pakete und Benutzerinformationen. Die Entwicklung einschließlich Quellcode, Tests, interner Dokumentation und Buildautomatisierung bleibt privat. GitHub Actions gehören ausschließlich in das private Entwicklungsrepository. Einzelne Veröffentlichungsdateien dürfen nach Tests und gesonderter Freigabe als Release-Entwurf vorbereitet werden; erst die abschließende Benutzerfreigabe erlaubt die Veröffentlichung. Ein bestandener Test oder eine vorbereitete Wiki-Seite löst keine Veröffentlichung aus.

---

[Wiki](Home.md) · [English](EN-Version-history.md) · [Zurück: FAQ](DE-FAQ.md) · [Weiter: Copyright und Lizenzhinweise](DE-Copyright-und-Lizenzhinweise.md)

## 0.1.23 – lokaler Abnahmekandidat

Ein zentraler Inhalts-Scrollbereich, kompakte Standardansicht, drei sofort wirksame gespeicherte Darstellungsgrößen und responsive Seiten/Dialoge. Vorhandene Diagnosefunktionen, Profile und Sicherheitsfreigaben unverändert. Keine öffentliche Veröffentlichung.


## 0.1.23 – Public Beta (Entwurf / draft), 30.12.2026

- Kompakt, Normal und Groß sofort unter Einstellungen wählbar. Zentraler Inhalts-Scrollbereich, feststehende Navigation und Statusleisten.
- Zusätzliche ausdrückliche Bestätigung des Werkstatt-Testmodus pro Verbindung. Neustart und Verbindungsunterbrechung widerrufen die Freigabe. Bestehende C90-PAIR-Grenzen, automatische Überwachung und Rückstellsperren bleiben erhalten; keine weiteren realen Aktionen.
- Versionierter Nutzungshinweis beim ersten Start (auch Portable), im Setup und unter Einstellungen. Vollständige deutsche und englische Texte.
- Offline-Installer mit sichtbaren Phasen, echtem Entpack-/Kopierfortschritt, animierten Startprüfungen, zugänglichem Protokoll und Wiederherstellung bei Fehlern. Self-contained .NET, Fixed WebView2 und vollständiger Evergreen-Standalone-Installer enthalten.
- Alle 84 Profile und 398 Stellgliedzuordnungen erhalten. Keine Telemetrie oder automatische Fahrzeugdatenübertragung. Sechs vorbereitete zweisprachige Feedbackvorlagen.
- Saubere Windows-10-/11-Offlineprüfung, praktische Beta-Fahrzeugabnahme und offene Rechtefragen bleiben gesondert zu klären. Nur unveröffentlichter Prerelease-Entwurf; Veröffentlichung erfordert Eigentümerfreigabe.

### English

- Immediately switch between Compact, Normal and Large. One content scroller, fixed navigation and status bars.
- Explicit workshop-mode acknowledgement for each connection, revoked after restart or connection loss. Existing C90 PAIR guards, monitoring and reset locks remain; no further physical actuator actions.
- Versioned first-launch usage notice, including Portable, Setup and Settings, in German and English.
- Offline installer with visible phases, measured extraction/copy progress, animated startup checks, accessible logs and recovery after failure. Self-contained .NET, Fixed WebView2 and the complete Evergreen standalone installer included.
- All 84 profiles and 398 actuator mappings retained. No telemetry or automatic vehicle-data upload. Six prepared bilingual feedback templates.
- Clean offline Windows 10/11, practical Beta vehicle acceptance and outstanding rights review remain separate requirements. Unpublished prerelease draft only; publication requires owner approval.



### Programmsymbol

Das neue freigegebene Motiv erscheint als Programm-, Fenster-, Taskleisten- und Verknüpfungssymbol. Bestehende Verknüpfungen auf dieselbe EXE übernehmen das Symbol beim Austausch der Programmdateien. Bei veraltetem Windows-Symbolcache die Verknüpfung neu erstellen bzw. eine alte Taskleistenanheftung lösen und neu anheften. Die aktuellen Screenshots stammen aus der tatsächlich laufenden Anwendung SDS Doctor mit synthetischen SIMULATION-Daten.


Die äußeren weißen Icon-Ecken sind transparent, einschließlich geglätteter Kontur ohne weißen Rand. Das Motiv bleibt erhalten. PNG und alle sieben 32-Bit-ICO-Größen enthalten echten Alpha. Versionsnummer weiterhin 0.1.23.


## 0.1.23 - Umbenennung zu SDS Doctor

Produkt, EXE, Installer, Portable, Updateziel und Dokumentation wurden konsistent umbenannt. Die Versionsnummer bleibt vor der ersten öffentlichen Freigabe gleich. Das abgenommene transparente Motiv bleibt bytegleich erhalten. Vorhandene Installationsidentität, Datenspeicher, Aufzeichnungsformate und Sicherheitsgrenzen bleiben kompatibel; der Übergang erhält eine geprüfte kopierende Sicherung. Alle aktuellen Programmabbildungen wurden mit der umbenannten Anwendung neu aufgenommen. Neu erstellte Offline-Handbücher enthalten den vollständigen Wiki-Inhalt. Praktische Fahrzeug- und saubere Windows-Offline-Abnahme bleiben technische Aufgaben. Die Rechte-/Lizenzbewertung vom 31.12.2026 ist unten abgeschlossen dokumentiert.

## 0.1.23 – DTC Korrektur (31.12.2026)

DTC-Korrektur vom 31.12.2026: Die unbelegte Kandidatenzuordnung P0135 → C45 wurde entfernt. P0135 → C44 sowie die modellabhängigen Kandidaten P0130 → C44/C45 bleiben erhalten. P0135 bezeichnet den Heizkreis der Lambdasonde Bank 1, Sensor 1; P0130 den zugehörigen Sensorkreis. Allgemeine C-Code-Kandidaten ersetzen keine Bestätigung für die konkrete ECU.

## 0.1.23 – Abschluss der Rechteprüfung (31.12.2026)

Die Rechte- und Lizenzprüfung vom 31.12.2026 bewertet die Veröffentlichung des geprüften technischen Profil-/DTC-Bestands und der benannten Komponenten mit den ergänzten Lizenzunterlagen als vertretbar. Inno Setup 6.7.4 erlaubt auch kommerzielle Nutzung. Microsoft-WebView2-Bedingungen und SmartScreen-/Datenschutzhinweise sind im Paket und in der Zustimmung enthalten; die vollständigen Inno-angepassten is7z-Quellen werden mitgeliefert. Die Namenssuche ergab keinen identischen Treffer für SDS Doctor; ältere SDS-Marken begründen ein verbleibendes Kennzeichenrisiko. Es wird keine weltweite Markenfreiheit oder anwaltliche Garantie behauptet.
