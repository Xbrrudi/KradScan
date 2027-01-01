# Live-Daten

**SDS Doctor 0.1.23 – öffentliche Beta.** Kostenlose kompilierte Windows-Anwendung; Quellcode privat. [Release und Prüfsummen](https://github.com/Xbrrudi/SDS-Doctor/releases/tag/v0.1.23). Verbindung über geeignetes **USB-KKL-Interface** oder **Bluetooth über geeignete ELM327-/Veepeak-Adapter mit seriellem Windows-SPP/COM-Port**. Reine BLE-Geräte ohne seriellen Port sind damit nicht zugesagt.

Der Katalog enthält **84 ECU-Profile**, keine 84 praktisch geprüften Motorräder. Weitere Windows-10/11-Systeme und Motorräder werden während der öffentlichen Beta geprüft. Automatisierte Tests, Aufzeichnungen, Besitzerberichte und noch ungeprüfte Profile bleiben getrennt. Keine neuen realen Stellgliedfreigaben.

[Setup](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Setup-win-x64.exe) · [Portable](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Portable-win-x64.zip) · [SHA256](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SHA256SUMS.txt) · [Handbuch DE](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-DE.pdf) · [Manual EN](https://github.com/Xbrrudi/SDS-Doctor/releases/download/v0.1.23/SDS-Doctor-0.1.23-Handbuch-EN.pdf)

---

[Wiki](Home.md) · [English](EN-Live-data.md) · [Zurück: Diagnoseadapter](DE-Diagnoseadapter.md) · [Weiter: Fehlerspeicher](DE-Fehlerspeicher.md)

## Messwerte lesen

**Übersicht** zeigt die zuletzt empfangenen unterstützten Kernwerte. **Live-Daten** ergänzt eine Sensorwerttabelle und Messwertvergleiche. Je nach exakt erkanntem Profil können Drehzahl, Geschwindigkeit, Drosselklappenwinkel, Ansaugdruck, Temperatur, Batteriespannung, Gang oder weitere Signale vorhanden sein. Ein in der Tabelle aufgeführter Profilbestandteil ist noch kein am Fahrzeug verifizierter Messkanal.

| Anzeige | Übliche Einheit | Bedeutung und Grenze |
|---|---|---|
| Drehzahl | U/min | Aus dem jeweiligen freigegebenen ECU-Feld berechnet |
| Geschwindigkeit | km/h | Nur bei vorhandenem, unterstütztem SDS-Signal; C90 nicht zugesagt |
| Drosselklappenwinkel | ° | Profilbezogene Umrechnung, kein universeller Stellwert |
| Ansaugdruck | kPa | Aus dem Profil; keine zusätzliche physische Kalibrierung behauptet |
| Temperatur | °C | Bezeichnung abhängig vom Fahrzeug; C90: Öltemperatur |
| Batteriespannung | V | ECU-Messwert; nicht mit einer separaten Multimeterprüfung gleichsetzen |
| Gang | Text / Nummer | Nur eindeutige profilbezogene Zuordnung; C90-Gänge 1–5 noch nicht fahrend bestätigt |

Die Tabelle zeigt zusätzlich Rohwert und Zuordnungshinweis. Ungültige, nicht verfügbare oder unbekannte Messwerte werden nicht geschätzt. Statische oder unbekannte Live-Profile können deshalb trotz empfangener Rohtelegramme eine leere Messwertansicht haben. Verfügbarkeitsbalken sind keine kalibrierten Messbereiche.

## Diagramme bedienen

Bis zu **sechs numerische Signale** über die Messwert-Schaltflächen auswählen. Standardmäßig sind Drehzahl, Drosselklappenwinkel, Ansaugdruck und Batteriespannung vorgesehen. Nicht beobachtete Signale erhalten keine erfundenen Datenpunkte. Textwerte wie Gang/Neutral werden nicht als künstliche numerische Kurve gezeichnet.

Die Diagramme teilen sich eine Datensatzachse, verwenden aber eigene Y-Skalen und Einheiten. **Vergrößern** zeigt einen Verlauf in voller Breite; **Alle Diagramme** oder **Verkleinern** führt zurück. Angezeigt werden aktueller Wert, Minimum, Maximum und Messpunktzahl. Extremwerte beziehen sich auf tatsächlich empfangene numerische Werte seit der letzten ECU-Erkennung bzw. dem letzten Neustart der Wiedergabe. Die Kurve hält ein gleitendes Fenster von bis zu 350 Messpunkten.

Die Animation glättet die Darstellung, nicht die gespeicherten Rohdaten. Die X-Achse bezeichnet **Datensätze, keine Sekunden**. Das Replay-Tempo ist synthetisch und rekonstruiert keine nachgewiesenen Originalzeitabstände.

## Aktualität und Sitzungswechsel

Bei einer Live-Verbindung werden alte aktuelle Werte nach Verbindungsverlust bzw. fehlender Aktualität ausgeblendet. Ein Verbindungsaufbau setzt aktuelle Anzeigen zurück und identifiziert die ECU erneut. Der Verlauf einer bereits gespeicherten Aufzeichnung bleibt davon unterscheidbar. Am Replay-Ende bleiben die letzten aufgezeichneten Werte als solche stehen; sie sind keine aktuellen Fahrzeugmessungen.

Vor dem Schließen benötigte Werte unter [Aufzeichnungen](DE-Aufzeichnungen.md) sichern. Das Diagrammfenster ist begrenzt, der Export kann zusätzliche zuvor erfasste Messwerte enthalten.

## Screenshot

![Live-Daten im Replay](images/de-live.png)

*Messwertansicht der tatsächlich laufenden C#-Anwendung SDS Doctor 0.1.23, Deutsch: WebView2-CapturePreview aus dem Produktions-MainWindow mit WinForms und Fixed WebView2 159.0.4402.78. Quelle ist die synthetische Datei „SIMULATION - GSX-R750 K9 - APS Fehler.SDS“. Angezeigt werden simulierte Replay-Messwerte, keine aktuellen Live-Fahrzeugdaten.*

---

[Wiki](Home.md) · [English](EN-Live-data.md) · [Zurück: Diagnoseadapter](DE-Diagnoseadapter.md) · [Weiter: Fehlerspeicher](DE-Fehlerspeicher.md)
