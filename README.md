# Oasis – offene Ladetarife

Von der Community gepflegte, maschinenlesbare Tarife von Ladekarten-Anbietern (EMPs)
in Deutschland, dazu eine Liste der Betreiber von Ladepunkten (CPOs).
Frei nutzbar für jede App (CC0).

- Tarife: [`tariffs.json`](tariffs.json)
- Betreiber: [`operators.json`](operators.json)
- Preis geändert? → [Issue „Preis melden“](../../issues/new?template=preis-melden.yml)
  oder Pull Request.

## Aufbau eines Tarifs (`tariffs.json`)

| Feld | Bedeutung |
|---|---|
| `id` | eindeutig, `anbieter-tarif` |
| `provider`, `plan` | Anbieter und Tarifname |
| `monthly_fee_eur` | Grundgebühr pro Monat |
| `prices[]` | je `network` (`own` = eigenes Netz, `roaming` = Fremdnetz, `any`): `eur_per_kwh` oder Spanne `eur_per_kwh_min`/`eur_per_kwh_max`; optional `current` (`AC`/`DC`) |
| `blocking_fee` | `after_minutes`, `eur_per_minute`, `max_eur`, `condition` (Text) oder `null` |
| `own_network_operator_ids` | EVSE-Operator-IDs des eigenen Netzes, z. B. `DE*EBW`; leer = unbekannt |
| `valid_from` | gültig ab (falls bekannt) |
| `checked` | zuletzt geprüft |
| `source` | Link zur Quelle |
| `verified` | `true` nur, wenn direkt auf der Anbieterseite bestätigt |

Werte `null` bedeuten: unbekannt. Apps sollten Spannen mit dem oberen Wert rechnen.

## Aufbau eines Betreibers (`operators.json`)

Datenquellen nennen denselben Betreiber unterschiedlich, z. B. „Aral pulse“ und „BP Europa SE“.
Die Datei ordnet diese Namen und Kennungen einem Betreiber zu; anwenden müssen die Apps sie selbst.

| Feld | Bedeutung |
|---|---|
| `id` | eindeutig und dauerhaft, ändert sich auch bei neuem Markennamen nicht |
| `brand` | Markenname, wie ihn Fahrer kennen |
| `operator_ids` | EVSE-Operator-IDs, z. B. `DE*EBW` (Schreibweise wie `own_network_operator_ids`) |
| `names` | bekannte Namen aus den Datenquellen, zeichengenau; manche Quellen melden eine Kennung als Namen, z. B. `DE*EWE` |

Jeder Name und jede Kennung gehört zu höchstens einem Betreiber. Die Kennungen folgen der
[amtlichen Liste der EVSE-Operator-IDs](https://bdew-codes.de/Codenumbers/EMobilityId/OperatorIdList);
nur `DE*TSL` (Tesla) fehlt dort und stammt aus den Datenquellen. Vereinzelt melden auch andere
Betreiber Ladepunkte unter einer dieser Kennungen: Apps sollten deshalb zuerst nach dem Namen
zuordnen. Die Liste ist nicht vollständig: Fehlt ein Betreiber, gilt der Name aus der Quelle.

Lizenz: CC0 1.0 – die Daten sind gemeinfrei. Angaben ohne Gewähr.
