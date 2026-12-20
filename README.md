# hassble-config

Personal configuration repo for the [HassBle](https://github.com/eigger/hassble-android) Android app.

- `config.yaml` – gateway defaults, no devices.
- `templates.yaml` – one template, `Škoda Rapid 1.2 TSI`: standard OBD-II PIDs plus MAP (0B), barometric pressure (33), wide-range O2 (34) and fuel system status (03).

In the app: set the repo to `alenoi/hassble-config`, branch `main`, then `Import template`. Bind the ELM327 adapter in the app. Home Assistant URL, token and the adapter MAC are never stored here.

## HA Rapid BLE fork (branch `ha-rapid-ble`)

The `ext:` block of `config.yaml` only works in the HA Rapid BLE fork. The original app rejects it.

- `ext.diag` (fork P4) turns on PID discovery, fault codes (modes 03, 07, 0A), the "Clear DTC" button and the VAG mode 22 DIDs of the Rapid.
- The DIDs in `config.yaml` are unconfirmed guesses from other VAG cars. The active set is a trial: misfire counts, knock retard, oil temperature and charge pressure. The other guesses are commented out.
- The clear button uploads a fault report to the HA media folder `/media/rapid_reports/` before it sends mode 04. The HA user in the app must be an administrator, and HA needs `media_dirs: local: /media`.
- The VIN stays out of the report (`report_vin: false`).
