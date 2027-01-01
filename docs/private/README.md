# docs/private — private values for the docs

This folder holds **document-specific private values**. The real values live in `secrets.yaml` in this folder, which is **gitignored**. This repo is public: **never commit values**. Only this `README.md` (key names, no values) is tracked.

The docs refer to these by **key name** — either as a placeholder like `<elevator_files_path>`, or by naming the key (for example "`elevator_lkds_mac` in `docs/private/secrets.yaml`"). The value itself is only in the gitignored file.

These are **not** ESPHome secrets: no config resolves them with `!secret`. ESPHome runtime secrets (Wi-Fi, OTA, `api_key`, per-device keys, MQTT, `lift_*`) stay in [`my_proj/secrets.yaml`](../../my_proj/secrets.yaml).

## WSL paths

Agents access project and referenced files through WSL, not Windows paths (see the guardrails in [`AGENTS.md`](../../AGENTS.md)). So a path key that holds a Windows path (like `elevator_files_path` = `D:\...`) also has a `_wsl` variant with the same folder under `/mnt/...` (like `elevator_files_path_wsl` = `/mnt/d/...`). **Use the `_wsl` variant when reading the files.**

## Setup

Copy the keys below into `docs/private/secrets.yaml` and fill in your own values.

## Keys (names only — no values)

| Key | What it is |
| --- | --- |
| `elevator_files_path` | Local folder with the elevator files (captures, LKDS documents, site copy) — Windows path |
| `elevator_files_path_wsl` | The same folder on the WSL side (e.g. `/mnt/d/...`) — use this one when accessing the files |
| `elevator_docs_path` | Folder of the elevator manuals |
| `elevator_net_device_ip` | Capture device local IP |
| `elevator_net_device_port` | Capture device port |
| `elevator_net_server_1` | Server the device talks to (1) |
| `elevator_net_server_2` | Server the device talks to (2) |
| `elevator_net_router_model` | Router model |
| `elevator_net_router_ip` | Router local IP |
| `elevator_net_router_hw_ver` | Router hardware version (`Ver`), from the backplate label |
| `elevator_net_router_mac` | Router MAC, from the backplate label |
| `elevator_net_router_sn` | Router serial number |
| `elevator_net_router_default_ssid` | Router default SSID |
| `elevator_net_router_default_ssid_password` | Router default wireless password / WPS PIN |
| `elevator_lkds_mac` | LKDS block MAC, from its label |
| `elevator_lkds_id` | LKDS block ID, from its label |
| `elevator_lkds_label` | LKDS block label number |

## Related

- Water meters keep their own private notes in [`docs/water-meters/private/`](../water-meters/private/) (also gitignored).
- Project privacy rules: see the "Private data" section in [`CLAUDE.md`](../../CLAUDE.md) / [`AGENTS.md`](../../AGENTS.md).
