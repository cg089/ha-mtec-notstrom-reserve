# M-TEC Notstrom-Reserve für Home Assistant

Hält den Batteriespeicher eines **M-TEC Energy Butler GEN3** (Hybrid-Wechselrichter) automatisch als Notstromreserve. Dafür wertet es die PV-Prognose für den nächsten Tag aus.

Im Winter steht der Speicher oft tagelang auf der Entladegrenze. Fällt dann der Strom aus, ist keine Reserve da. Dieses Paket regelt das so:

- **Bringt die PV morgen keinen nennenswerten Überschuss**, wird der Speicher gehalten (Standard: 90 %). Was drin ist, bleibt drin.
- **Bringt die PV morgen einen Überschuss**, darf der Speicher nur so weit entladen werden, wie die PV ihn am nächsten Tag wieder füllt.
- **Optional** lädt er in trüben Nächten (0–6 Uhr) aus dem Netz bis zu einem einstellbaren Stand nach, z. B. 50 %.
- **Schneebremse:** Kam gestern weniger als die Hälfte der prognostizierten PV, wird die Prognose entsprechend gekürzt. Keine PV-Prognose weiß, dass Schnee auf den Modulen liegt.

Das Paket stellt nur die **Entladegrenze am Netz** (Register 52503) des Wechselrichters ein. Die Firmware entlädt dann nicht weiter. Die Grenze steigt nie über den aktuellen Ladestand. Dadurch löst die Automatik selbst kein Netzladen aus, sie hält nur fest, was schon im Speicher ist.

## Beispiel

Speicher 16 kWh, *Verbrauch tagsüber* 15 kWh:

| PV-Prognose | erwartete Speicherladung | Ziel-Entladegrenze |
|---|---|---|
| 5 kWh | 0 kWh | 90 % (halten) |
| 15 kWh | 0 kWh | 90 % (halten) |
| 25 kWh | 10 kWh | 40 % |
| 40 kWh | 16 kWh | 20 % (normal) |

## Was du brauchst

| Was | Wofür | Hinweis |
|---|---|---|
| Home Assistant **2025.10 oder neuer** | `default_entity_id` in Template-Entitäten | |
| **Packages** aktiviert | Die YAML-Dateien sind Pakete | siehe Installation |
| **M-TEC Energy Butler GEN3** mit Modbus-Zugang | Ladestand lesen, Entladegrenze und Betriebsmodus schreiben | über Netzwerk-Dongle bzw. Modbus-TCP-Gateway, Slave-Adresse meist 252 |
| **Modbus-Integration** (Core) | Register lesen/schreiben | Datei `mtec_modbus_minimal.yaml` |
| **PV-Prognose**: [Solcast PV Forecast](https://github.com/BJReplay/ha-solcast-solar) (HACS) **oder** [Forecast.Solar](https://www.home-assistant.io/integrations/forecast_solar/) (Core) | Prognose heute/morgen in kWh | Solcast wird bevorzugt, Forecast.Solar ist der Ersatz |

### Benötigte Entitäten

Diese Entitäten muss es geben. Die Dateien unten legen alle an, außer den Prognose-Sensoren.

| Entität | Quelle |
|---|---|
| `sensor.mtec_ladezustand_der_batterie` | Modbus, Register 33000 |
| `sensor.mtec_entladegrenze_am_netz` | Modbus, Register 52503 |
| `sensor.mtec_betriebsart_roh` | Modbus, Register 50000 |
| `sensor.mtec_pv_erzeugung_heute` | Modbus, Register 11018 (tatsächliche PV heute, für die Schneebremse) |
| `sun.sun` | Core, ist normalerweise vorhanden |
| `sensor.mtec_ems_batterieleistung_soll_roh`, `sensor.mtec_ems_ac_obergrenze_roh`, `sensor.mtec_ems_ac_untergrenze_roh` | Modbus, Register 50207–50209 (nur für Netzladen) |
| `number.mtec_entladegrenze_am_netz_einstellung` | `mtec_steuerung.yaml` |
| `select.mtec_betriebsmodus` | `mtec_steuerung.yaml` (nur für Netzladen) |
| `number.mtec_batterieleistung_soll`, `number.mtec_max_einspeisung_wr`, `number.mtec_max_netzbezug_wr` | `mtec_steuerung.yaml` (nur für Netzladen) |
| Prognose heute/morgen, eine davon:<br>`sensor.solcast_pv_forecast_prognose_heute` / `_morgen` (Solcast, HA auf Deutsch)<br>`sensor.solcast_pv_forecast_forecast_today` / `_tomorrow` (Solcast, HA auf Englisch)<br>`sensor.energy_production_today` / `_tomorrow` (Forecast.Solar) | Prognose-Integration |

Nutzt du schon eine andere M-TEC-Anbindung, z. B. eine eigene Modbus-Konfiguration oder MQTT, brauchst du `mtec_modbus_minimal.yaml` nicht. Dann musst du die Entitäts-IDs in `mtec_steuerung.yaml` bzw. `mtec_notstrom_reserve.yaml` auf deine anpassen. Wichtig ist nur: Die Entladegrenze am Netz muss sich über eine `number`-Entität schreiben lassen. Fürs Netzladen muss sich zusätzlich der Betriebsmodus umschalten lassen.

## Dateien

```
packages/
  mtec_modbus_minimal.yaml     Modbus-Hub mit den 7 nötigen Registern (nur falls noch keiner da ist)
  mtec_steuerung.yaml          Betriebsmodus-Auswahl und Sollwerte als select/number
  mtec_notstrom_reserve.yaml   Helfer, Prognose-Sensoren, beide Automationen, Startwerte-Skript
custom_templates/
  mtec_notstrom.jinja          Makros: Ladetag, Prognosequelle, Korrekturfaktor
dashboard/
  notstrom_reserve_abschnitt.yaml   fertiger Dashboard-Abschnitt mit Kurzanleitung
```

## Installation

1. **Packages aktivieren**, falls noch nicht geschehen. In `configuration.yaml`:
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
2. Den Ordner `packages/` nach `/config/packages/` und `custom_templates/mtec_notstrom.jinja` nach `/config/custom_templates/` kopieren (Ordner ggf. anlegen).
3. **Anpassen:**
   - `mtec_modbus_minimal.yaml`: IP, Port und Verbindungsart (`rtuovertcp` oder `tcp`). Hast du schon einen Modbus-Hub für den M-TEC, diese Datei weglassen und die Sensoren in deinen Hub übernehmen.
   - `mtec_steuerung.yaml`: `hub:` und `slave:`, falls abweichend.
   - `mtec_notstrom_reserve.yaml`: im Skript `mtec_notstrom_standardwerte` deine **Speicherkapazität**. In der Automation „MTec: PV-Trefferquote merken“ ggf. `ist_entity` (tatsächliche PV heute).
   - `mtec_notstrom.jinja`: bei Bedarf die Liste der Prognose-Entitäten in `mtec_prognose_quelle`.
4. **Konfiguration prüfen** (Entwicklerwerkzeuge → YAML → Konfiguration prüfen) und Home Assistant **neu starten**.
5. Das Skript **„MTec Notstrom-Reserve: Standardwerte setzen“** einmal ausführen. Neue Helfer starten sonst auf ihrem Minimalwert, z. B. Verbrauch tagsüber 0 kWh.
6. Werte prüfen. Dann `input_boolean.mtec_notstrom_reserve_automatisch` einschalten.
7. Optional den Dashboard-Abschnitt einfügen und `input_boolean.mtec_reserve_aus_dem_netz_laden` einschalten.

### Recorder

Wenn dein `recorder:` mit `include:` arbeitet oder die Domänen `input_boolean` bzw. `input_number` ausschließt, nimm diese Entitäten auf. Sonst fehlen Verlauf und Diagramme:

```yaml
recorder:
  include:
    entities:
      - sensor.mtec_ladezustand_der_batterie
      - sensor.mtec_entladegrenze_am_netz
      - sensor.mtec_pv_prognose_naechster_ladetag
      - sensor.mtec_erwartete_speicherladung
      - sensor.mtec_ziel_entladegrenze
      - input_boolean.mtec_notstrom_reserve_automatisch
      - input_boolean.mtec_reserve_aus_dem_netz_laden
      - input_boolean.mtec_netzladen_aktiv
      - input_number.mtec_speicherkapazitaet
      - input_number.mtec_notstrom_reserve_soc
      - input_number.mtec_normale_entladegrenze
      - input_number.mtec_verbrauch_tagsuber
      - input_number.mtec_netzladen_bis_soc
      - input_number.mtec_netzladeleistung
      - input_number.mtec_pv_trefferquote
```

## Einstellungen

| Helfer | Standard | Bedeutung |
|---|---|---|
| MTec Speicherkapazität | 10 kWh | nutzbare Kapazität deines Speichers |
| MTec Notstrom-Reserve SOC | 90 % | auf diesen Stand wird an Haltetagen höchstens gehalten |
| MTec normale Entladegrenze | 20 % | Entladegrenze, wenn genug PV kommt oder die Automatik aus ist |
| MTec Verbrauch tagsüber | 15 kWh | so viel PV verbraucht das Haus, bevor etwas in den Speicher geht |
| MTec Netzladen bis SOC | 50 % | Ziel beim Nachladen aus dem Netz |
| MTec Netzladeleistung | 3000 W | Ladeleistung beim Netzladen |
| MTec PV-Trefferquote | 100 % | wird jeden Abend automatisch gesetzt; unter 50 % kürzt sie die Prognose. Von Hand auf 100 setzen hebt die Bremse sofort auf |

### Kalibrieren

Der wichtigste Wert ist **Verbrauch tagsüber**. Am besten ein paar Tage beobachten:

- **Der Speicher bleibt trotz Prognose leer:** Wert erhöhen.
- **Der Speicher wird gehalten, wäre aber voll geworden:** Wert senken.

Anhaltspunkt aus der Praxis (Einfamilienhaus, November):
- Bei bis zu ca. 12 kWh PV am Tag kam fast nichts im Speicher an.
- 25 kWh PV brachten rund +40 % Ladestand bei 16 kWh Speicher.

## Wie es funktioniert

1. **MTec PV-Prognose nächster Ladetag**
   - Bis zum Sonnenhöchststand gilt die Prognose für heute, danach die für morgen.
   - War der Speicher heute schon voll (≥ 98 %), gilt sofort die Prognose für morgen. Im Sommer ist das oft schon vormittags der Fall.
   - Lag die **PV-Trefferquote** von gestern unter 50 %, wird die Prognose mit ihr multipliziert. Beispiel: 42,5 kWh vorhergesagt, gestern kamen 9 % → 3,8 kWh.
   - Die Grenze bremst nur das **Entladen**. Laden aus PV-Überschuss ist immer möglich, egal welcher Tag gerade zählt.
   - Als Attribute stehen die Quelle und, bei Solcast, der pessimistische Wert (`estimate10`) dabei.
2. **MTec erwartete Speicherladung** = Prognose − Verbrauch tagsüber, begrenzt auf 0 bis Speicherkapazität.
3. **MTec Ziel-Entladegrenze** = 100 % − erwartete Ladung / Kapazität.
   - Wird auf 5 % aufgerundet.
   - Liegt mindestens bei der normalen Grenze und höchstens bei der Reserve.
   - Das Attribut `haltetag` ist `true`, wenn das Ziel die Reserve erreicht.
   - Das Attribut `grund` erklärt die Entscheidung im Klartext.
4. **Automation „MTec: PV-Trefferquote merken“** speichert um 23:55 tatsächliche PV ÷ Prognose (bei Prognosen unter 3 kWh bleibt der alte Wert).
5. **Automation „MTec: Notstrom-Reserve“** schreibt die Entladegrenze nach dem Sperrklinken-Prinzip:
   - Die Grenze steigt mit dem Ladestand in 5-%-Schritten, aber höchstens bis zum Ziel und nie über den aktuellen Ladestand.
   - Sie sinkt nur, wenn das Ziel sinkt oder der Ladestand mehr als 3 % darunter liegt, etwa nach einem Stromausfall. Kleine Schwankungen am Halteniveau senken sie nicht.
   - Geschrieben wird nur bei einer Änderung, um die Register zu schonen. Jede Änderung steht im Logbuch.
6. **Automation „MTec: Reserve aus dem Netz laden“**: Sie startet, wenn alle diese Punkte zutreffen:
   - der Schalter ist an und die Automatik ist an
   - der kommende Tag ist ein Haltetag
   - es ist zwischen 0 und 6 Uhr
   - der Ladestand liegt unter dem Ziel − 2 %

   Dann setzt sie den Wechselrichter in den **Manuellen Modus** (Register 50000 = 771) mit negativer Batterieleistung. Bei Erreichen des Ziels oder um 6 Uhr geht er zurück in den **Allgemeinen Modus**. Start und Ende werden als Benachrichtigung gemeldet. Die Push-Benachrichtigung kannst du in der Automation gern gegen `notify.mobile_app_…` tauschen.

## Hinweise

- Das Paket schreibt Register im Wechselrichter. Teste es erst mit dem Netzladen-Schalter aus und beobachte die Entladegrenze ein, zwei Tage. Nutzung auf eigene Gefahr.
- Die Entladegrenze **netzunabhängig** (Inselbetrieb, Register 52505) wird nicht verändert. Sie bestimmt, wie tief der Speicher während eines Stromausfalls entladen wird.
- Hat dein System noch andere Speicher oder eine eigene Lade-/Entladelogik, prüfe, dass die nicht gegen die Entladegrenze oder den Manuellen Modus arbeitet.

## Lizenz

MIT
