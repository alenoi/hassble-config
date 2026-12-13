# hassble-config

Personal configuration repo for the [HassBle](https://github.com/eigger/hassble-android) Android app.

- `config.yaml` – gateway defaults, no devices.
- `templates.yaml` – one template, `Škoda Rapid 1.2 TSI`: standard OBD-II PIDs plus MAP (0B), barometric pressure (33), wide-range O2 (34) and fuel system status (03).

In the app: set the repo to `alenoi/hassble-config`, branch `main`, then `Import template`. Bind the ELM327 adapter in the app. Home Assistant URL, token and the adapter MAC are never stored here.
