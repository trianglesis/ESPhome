# Project status

Started with the analysis of 2026-12-31. Configs were checked with `esphome config`, ESPHome 2026.11.2.

## Decisions (user, 2026-12-31)

- **The HomeAssistant project owns the configs of live devices** (`HA/esphome`). This project is for experiments, new devices and docs. Edit and flash live devices from there, not from here.
- **Treat this repo as public:** no passwords, keys or tokens in configs or docs, only `!secret`. The HomeAssistant repo is private and stays so.

## Environments

| Where | State | Use |
| --- | --- | --- |
| `venv` (Windows) | Python 3.14, ESPHome 2026.11.2 | Validates this project's configs |
| `/home/user/esphome-experiments` (WSL `OracleLinux_9_5`) | Python 3.13, ESPHome 2026.11.2 | Fallback, only for this project. Created 2026-12-31, see [ESPHome from WSL](../esphome_from_wsl.md) |
| `/home/user/esphome` (same WSL) | Belongs to the HomeAssistant project | Don't use it: its script overwrites `src/` |

- The Samsung AC component can fail to check out on Windows with `Filename too long`. Setting `core.longpaths=true` for git fixes it.

## Removed copies of live devices

Removed on 2026-12-31; they remain in the git history (`eecf0af`).

- Outdated: `fancontroller`, `bedroom-co2`, `boxcooler`, and in `esphome/` the ACs, CO2 sensors, `led-strip`, `athom-ar01-ir*`, `tuya_wb5_rgb_cct_led_2`, `_3`. Three IR codes that existed only there are in [LED_Remote.md](../ir_remotes/LED_Remote.md).
- Same as in HA: `led-2`, `led-3` (`tuya_wb5_rgb_cct_led_2`, `_3` in HA), `tuya_led_esp_seed` (`tuya-led-esp-seed` in HA), `esphome/sonoff-basic-r2-1` to `-4`, `esphome/athom-3gang-switch-89c3bb`.

## Validation

| Config | Result |
| --- | --- |
| `public_co2`, `public_co2_Seed` | **Fail:** the `i2c` override from PR 8283 doesn't load with this ESPHome |
| `sendspin_short` | **Fails:** `fixed_delay` is no longer an option of `media_source.sendspin` |
| `examples_dummy/esp_sendspin_example_2` | **Fails**, also before its password was moved |
| The rest of `my_proj/` and `my_proj/esphome/` | Valid |

`constructions/` was not validated, `examples_dummy/` only in part.

Deprecated options in `esphome/easun` and `esphome/invertor_example`:

- `command_throttle` (`modbus_controller`): removed in 2027.2.0, use `turnaround_time` of `modbus`
- `register_count` (`easun` only): removed in 2027.3.0

## Tracker

| # | Item | Status |
| --- | --- | --- |
| 1 | Decide which project owns the configs of devices in use | Done: HomeAssistant |
| 2 | Remove the outdated copies | Done 2026-12-31 |
| 2a | Remove the copies that are still the same as in HA | Done 2026-12-31 |
| 2b | Move credentials from configs to `!secret` | Done 2026-12-31. The user reviews the values in the gitignored `my_proj/secrets_WARNING.yaml` |
| 3 | Remove exact duplicates (`examples_dummy/led-1` to `-3`, `athom-sw03`, `constructions/co2_sensors/bedroom_co2` and others) | To do |
| 4 | Fix `public_co2`, `public_co2_Seed`: try without the PR override | To do |
| 5 | Fix `sendspin_short` | To do |
| 6 | Move configs here from an OTA password to OTA encryption | To do |
| 7 | Fix 8 broken links in `docs` | To do |
| 8 | `my_components`: two submodule entries without `.gitmodules`, both folders empty. Restore or remove | To do |
