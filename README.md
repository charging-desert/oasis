# Oasis – offene Ladetarife

Von der Community gepflegte, maschinenlesbare Tarife von Ladekarten-Anbietern (EMPs)
in Deutschland. Frei nutzbar für jede App (CC0).

- Daten: [`tariffs.json`](tariffs.json)
- Preis geändert? → [Issue „Preis melden“](../../issues/new?template=preis-melden.yml)
  oder Pull Request.

## Aufbau eines Eintrags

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

Lizenz: CC0 1.0 – die Daten sind gemeinfrei. Angaben ohne Gewähr.
