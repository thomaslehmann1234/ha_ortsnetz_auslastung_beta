# Ortsnetz-Auslastung Beta für Home Assistant

> **Beta 1.2.0b4:** Notstromwechsel werden bei Verbindungsverlust bis zu 70 Stunden lokal gepuffert.
> Für den regulären Einsatz installiere [die stabile Integration](https://github.com/thomaslehmann1234/ha_ortsnetz_auslastung) aus dem HACS-Standardkatalog.

## Projekt

[Ortsnetz-Auslastung](https://www.ortsnetz-auslastung.de) zeigt freiwillig übermittelte Netzspannungen, Netzfrequenz und optionale PV-Prognosen auf einer öffentlichen Karte. Die Integration liest vorhandene Entitäten und überträgt alle fünf Minuten Messwerte, ohne Access Token.

## Beta installieren und aktualisieren

1. Sichere deine Home-Assistant-Konfiguration und die Integrationsdateien. Eine separate HA-Testinstanz wird empfohlen.
2. Füge `https://github.com/thomaslehmann1234/ha_ortsnetz_auslastung_beta` in HACS als benutzerdefiniertes Repository der Kategorie **Integration** hinzu.
3. Lade **Ortsnetz-Auslastung Beta** herunter und starte Home Assistant neu.
4. Richte die Integration unter **Einstellungen → Geräte & Dienste** ein.

Stable und Beta verwenden dieselbe Domain `ortsnetz_auslastung` und dieselben Entitäts-IDs. Installiere nicht beide gleichzeitig und lösche beim Wechsel nicht den bestehenden Konfigurationseintrag. Wechsle die HACS-Quelle bewusst. Für die Rückkehr zu Stable stelle die stabilen Integrationsdateien wieder her und starte HA neu.

Eine Änderung der Beta-Version im Manifest startet Tests, hassfest und die HACS-Validierung. Nach erfolgreichem Durchlauf wird eine GitHub-Vorabversion erstellt. Vor dem Push wird nichts veröffentlicht.

## Voraussetzungen

- Home Assistant und HACS.
- Mindestens ein vorhandener Spannungssensor, der auf der öffentlichen Netzseite des Hausanschlusses misst.
- Eine HTTPS-API-Adresse; Standard ist `https://www.ortsnetz-auslastung.de`.
- Eine funktionierende Internetverbindung.

Verwende Spannung und Frequenz auf der Netzseite des Smartmeters, nicht am Wechselrichterausgang oder in einem Insel-/Notstromkreis. Übertrage niemals künstliche Testmessungen an das Produktionssystem.

## Konfiguration

| Feld | Bedeutung |
| --- | --- |
| API-Adresse | HTTPS-Basisadresse oder vollständiger Endpunkt `/v1/measurements`. Weiterleitungen werden nicht verfolgt. |
| L1, L2, L3 | Vorhandenen Spannungssensor auswählen. Nicht gemessene Phasen leer lassen oder **Phase nicht gemessen (-1)** wählen. Die direkte Eingabe `-1` wird ebenfalls unterstützt. Mindestens eine Phase muss konfiguriert bleiben. |
| **Publish battery and grid power at the measurement point** | Off by default. See [Publish energy data](docs/energy-data-publication.md). |
| Netzfrequenz | Optionaler vorhandener Frequenzsensor. |
| **Notstromstatus übertragen** | Optionaler Schalter. Ausschalten beendet die Übertragung und Ereignisüberwachung; Sensor und Zustandszuordnungen bleiben gespeichert. |
| **Notstrom-Statussensor** | Optionaler `sensor` oder `binary_sensor`. Bei Binärsensoren gilt standardmäßig **on = Notstrom**, **off = Netzbetrieb**. Die Zuordnung kann umgekehrt werden. |
| **Zustände: Notstrom aktiv / nicht aktiv** | Bei Statussensoren die tatsächlichen internen HA-Zustände in zwei getrennte Listen eintragen. Beide Listen sind anfangs leer; es gibt keine Herstellerprofile oder vorbelegten Werte. Unbekannte oder nicht zugeordnete Zustände werden nicht als inaktiv interpretiert. |
| Speicher-Ladezustand | Optionaler Sensor, 0–100 %; null Prozent ist gültig. |
| Nutzbare Batteriekapazität | Optionale feste Kapazität in kWh, 0–150. Keine Vorbelegung. Der Wert 0 bedeutet ausdrücklich kein Speicher. |
| Netzleistung | Optionale gesamte Wirkleistung am öffentlichen Netzanschluss: positiv = Bezug, negativ = Einspeisung. |
| Anlagengröße | Optionale installierte PV-Leistung in kWp; für die Übertragung einer PV-Prognose erforderlich. |
| PV-Forecast heute | Optionaler erwarteter Tagesertrag in kWh. Maximal 10 kWh/kWp pro Tag. Fehlende oder ungültige Prognosen verhindern keine gültige Spannungsübertragung. |
| Smartmeter Hersteller / Typ | Optionales durchsuchbares Auswahlfeld mit Freitext, maximal 120 Zeichen. |
| Breitengrad / Längengrad | Standardmäßig der HA-Standort; die Koordinaten lassen sich überschreiben. |

Dieselben Felder können unter **Konfigurieren** geändert oder geleert werden. Bestehende Konfigurationseinträge und IDs bleiben erhalten.

### Notstrommeldungen

Die Integration überträgt `emergency_power_active` nur, wenn die Übertragung eingeschaltet und ein Sensor ausgewählt ist:

- Binärsensoren melden standardmäßig bei `on` aktiven Notstrom und bei `off` Netzbetrieb. Meldet der Sensor `on` bei vorhandenem Netz, aktiviere **Zustand umkehren (nur Binärsensoren)**. Der Schalter ist standardmäßig aus.
- Statussensoren: Werte aus der Aktiv-Liste → `true`; Werte aus der Inaktiv-Liste → `false`. Alle anderen Werte → `null`. Groß-/Kleinschreibung und umgebende Leerzeichen werden ignoriert. Die Listen dürfen sich nicht überschneiden; unbekannte und nicht verfügbare Zustände dürfen nicht zugeordnet werden.
- Die Einrichtung erfolgt unter **Konfigurieren**. Neue Einträge starten mit ausgeschalteter Übertragung und leeren Zuordnungslisten. Bestehende Binärsensor-Konfigurationen behalten ihr Verhalten. Das Leeren der Sensorauswahl deaktiviert die Übertragung ebenfalls; beim Ausschalten bleiben die Einstellungen für später erhalten.
- `unknown`, `unavailable` oder eine fehlende Entität → `null`, niemals ein daraus abgeleiteter Stromausfall.
- Tatsächliche Zustandswechsel lösen zusätzlich zum Fünfminutenintervall eine sofortige Übertragung aus. Reine Attributänderungen lösen keine Übertragung aus.
- Bei aktivem Notstrom werden keine Spannung, Frequenz oder Netzleistung aus dem Inselnetz übertragen. Die Phasenwerte sind `-1`.
- Ein bekannter Aktiv-/Inaktiv-Zustand kann auch bei nicht verfügbaren oder unplausiblen Spannungssensoren gemeldet werden. Bei einer solchen reinen Statusmeldung erhalten alle Phasen `-1`.
- Ohne bekanntes, zugeordnetes Statussignal gelten weiterhin die bisherigen Plausibilitätsprüfungen für die Spannung.

Die API muss diese Erweiterung unterstützen, bevor die Beta installiert wird. Die Karte kennzeichnet ausdrückliche Notstrommeldungen mit einem durchgestrichenen Stecker und markiert veraltete Meldungen. **Notstrombetrieb ist eine Clientmeldung, kein Nachweis einer regionalen Netzstörung**; er kann auch bei einem Test oder manuell eingeschaltetem Inselbetrieb auftreten. `false` bedeutet Notstrom nicht aktiv, nicht unabhängig bestätigte Netzversorgung.

Die Karte behält ihre automatische Aktualisierung alle 15 Minuten bei. **Jetzt** lädt sofort neu; eine sofortige HA-Meldung löst keine automatische Aktualisierung bereits geöffneter Browser-Tabs aus.

Messhardware, HA-Rechner, Router/Modem und Internetverbindung müssen für Live-Meldungen weiterhin funktionieren. Ein gestoppter Client oder eine fehlende Übertragung beweist keinen Stromausfall.

Bei fehlender Verbindung speichert Home Assistant bestätigte Notstromwechsel lokal über einen Neustart hinweg. Bei der nächsten erfolgreichen Übertragung sendet die Integration zuerst den aktuellen Zustand, dann die gespeicherten Wechsel mit ihrem ursprünglichen Zeitstempel und ohne Spannungswerte. Einträge werden nach 70 Stunden verworfen. Zwischenliegende Zeitfenster werden nicht nachträglich aufgefüllt. Wechsel, die Home Assistant während eines eigenen Ausfalls nicht beobachtet, können nicht nachgemeldet werden.

#### Beispiel für Sigenergy

Schalte unter **Konfigurieren** die Option **Notstromstatus übertragen** ein und wähle den Sigenergy-Sensor **Grid connection status**. Übernimm dessen tatsächliche Entitäts-ID und interne Zustände aus den HA-Entwicklerwerkzeugen; Namen und Zustände können je nach Integrationsversion abweichen.

| Einstellung | Werte bei Integrationen mit den aktuellen Enum-Zuständen |
| --- | --- |
| Zustände: Notstrom aktiv | `off_grid_auto`, `off_grid_manual` |
| Zustände: Notstrom nicht aktiv | `on_grid` |

Beide Off-Grid-Zustände übertragen ausschließlich `"emergency_power_active": true`; automatisch und manuell werden nicht unterschieden. On-Grid überträgt `false`, unbekannt oder nicht verfügbar überträgt `null`. Ein YAML-Template oder Herstellerprofil ist nicht erforderlich.

Verwende nicht **Grid sensor status**: Dieser Sensor meldet die Kommunikation mit Zähler/Gateway, nicht den Notstrombetrieb. Alarm 1010 und `grid_available` sind nicht Bestandteil dieses ersten Schritts.

### Weitere optionale Messwerte

| Messgröße | Unterstützte Einheiten / Bedeutung |
| --- | --- |
| Leistungsfaktor | Betrag von 0–1 oder Prozent; wird bei 0 VA weggelassen. |
| Scheinleistung | VA oder kVA. |
| Stromstärke L1/L2/L3 | A oder mA; `-1` bedeutet nicht gemessen. |
| Spannung L1/L2/L3: Minimum/Maximum/Durchschnitt | Vorhandene Statistiksensoren für dasselbe Übertragungsintervall. |
| Frequenz: Minimum/Maximum/Durchschnitt | Vorhandene Statistiksensoren für dasselbe Übertragungsintervall. |

Die Integration berechnet keine Statistiken und fragt keine zusätzlichen Geräte ab. Sie rechnet Einheiten anhand von `unit_of_measurement` um: beispielsweise `230000 mV → 230 V`, `50010 mHz → 50.01 Hz`, kW → W, kVA → VA und mA → A. Kompatible Einheiten wie kV, µV und kHz werden unterstützt. Der Ausschlussmarker `-1` bleibt erhalten. Numerische Werte ohne Einheit werden als Werte in der jeweiligen Zieleinheit interpretiert.

Gemessene Spannungen müssen nach der Umrechnung zwischen 150 und 300 V liegen, Frequenzen zwischen 45 und 55 Hz. Fehlende, nicht endliche oder ungültige optionale Werte werden mit einem Protokollhinweis ausgelassen und nicht durch `0` ersetzt. Übertragene Statistiken müssen `Minimum ≤ Durchschnitt ≤ Maximum` erfüllen.

### Minimum, Maximum und Durchschnitt

Ordne unter **Konfigurieren → Weitere Messfelder (optional)** vorhandene Statistiksensoren für jede Phase und die Netzfrequenz zu. Durchschnitt, Mittelwert und die englische Bezeichnung Mean meinen dasselbe `_avg`-Feld.

| Messgröße | Minimum | Maximum | Durchschnitt | Einheit |
| --- | --- | --- | --- | --- |
| Spannung L1 | `l1_v_min` | `l1_v_max` | `l1_v_avg` | V |
| Spannung L2 | `l2_v_min` | `l2_v_max` | `l2_v_avg` | V |
| Spannung L3 | `l3_v_min` | `l3_v_max` | `l3_v_avg` | V |
| Netzfrequenz | `grid_frequency_hz_min` | `grid_frequency_hz_max` | `grid_frequency_hz_avg` | Hz |

Die Integration berechnet diese Statistiken nicht selbst. Alle zugeordneten Sensoren müssen dasselbe fünfminütige Übertragungsintervall abdecken, nicht einen ganzen Tag oder die Zeit seit dem Gerätestart. Auch die Zuordnung einzelner Felder ist möglich. Verfügbare Statistiken müssen `min <= avg <= max` erfüllen; andernfalls werden die Statistikfelder dieser Messgröße mit einem Protokollhinweis ausgelassen und die übrigen Daten weiter übertragen. Fehlende Werte werden nicht durch `0` ersetzt. Statistiken ersetzen nicht die Sensoren für die aktuellen Phasenspannungen.

### Start und Übertragung

Nach einem HA-Neustart warten die erste Übertragung, der Fünfminuten-Timer und die Ereignisüberwachung des Notstromstatus auf den vollständigen Start von Home Assistant. Bei Einrichtung oder Neuladen in einer bereits laufenden HA-Instanz beginnt die Übertragung sofort. Für einzelne nicht verfügbare Sensoren gelten weiterhin die oben beschriebenen Prüfungen.

## Rückmeldungsentitäten

Die Antwort auf die vorhandene Messübertragung aktualisiert **Netzspannungsstatus** (Normal / Warnung / Kritisch) und **Speicherladungsempfehlung** (Laden / Entladen / Keine Aktion). Ausgeschlossene Phasen erhalten einen nicht verfügbaren Phasenstatus. Es ist kein zusätzlicher API-Aufruf erforderlich.

Bei reinen Statusmeldungen ist keine Netzspannungsklassifizierung verfügbar; die API liefert einen nicht verfügbaren Spannungsstatus und keine Speicheraktion. Nach fehlgeschlagenen Anfragen bleiben die Rückmeldungen bis zur nächsten gültigen Antwort nicht verfügbar. HTTP 403/422 werden nicht unmittelbar wiederholt; vorübergehende Fehler führen zu einem erneuten Versuch nach fünf Sekunden. Das Entladen der Integration beendet die Ereignisüberwachung und ausstehende Übertragungen.

## Tests

Verwende Python 3.14, installiere `requirements_test.txt` und führe `pytest` aus. Die Tests decken Migration, Einrichtungs- und Optionsformulare, ausgeschlossene Phasen, Einheitenumrechnung, optionale Felder, Wiederholungen und Entladen, Notstrom-Zustandswechsel sowie den Vorabversions-Workflow ab.

## Datenschutz

Der Client sendet die konfigurierten Koordinaten, den Messzeitpunkt und die ausgewählten Werte an die eingestellte API. Öffentliche Koordinaten werden auf ungefähr 100 Meter gerastert; die an die API gesendeten Koordinaten werden nicht gerundet. Der optionale Notstromstatus wird öffentlich auf der Karte angezeigt. Konfiguriere eine Entität nur, wenn du dieser Veröffentlichung zustimmst.

## Projekt unterstützen

[Sponsor werden über Ko-fi](https://ko-fi.com/thomaslehmann1234).

## Kontakt

Fragen: [thomas.lehmann@gmx.info](mailto:thomas.lehmann@gmx.info).
