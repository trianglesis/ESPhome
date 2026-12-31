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

## Removed duplicates

Removed on 2026-12-31, each was identical to the file on the right.

| Removed | Same content in |
| --- | --- |
| `docs/displays/5631AS/esp32-c6-2_7seg_display` | `my_proj/esp32-c6-2_7seg_display` |
| `examples_dummy/led-1` | `esphome/tuya_wb5_rgb_cct_led_1` |
| `examples_dummy/led-strip` | `examples_dummy/SCW-WB-CB003_custom` |
| `examples_dummy/athom-sw03` | `athom-3gang-switch-89c3bb` in HA |
| `examples_dummy/led-2`, `led-3`, `constructions/co2_sensors/bedroom_co2` | The old `esphome/` copies of `tuya_wb5_rgb_cct_led_2`, `_3` and `bedroom-co2`, removed earlier: git history (`eecf0af`) |

## Validation

| Config | Result |
| --- | --- |
| `public_co2`, `public_co2_Seed`, `sendspin_short` | Fixed 2026-12-31, all three compile |
| `examples_dummy/esp_sendspin_example_2` | **Fails**, also before its password was moved |
| The rest of `my_proj/` and `my_proj/esphome/` | Valid |

`constructions/` was not validated, `examples_dummy/` only in part.

What was wrong with those three: they replaced ESPHome components with old pull request code (`i2c` from PR 8283, `sendspin` and `mdns` from PR 12284), which doesn't work with ESPHome 2026.11.2. The built-in components do the job now. `public_co2_Seed` also had the wrong board: `D4` and `D5` exist only with `seeed_xiao_esp32c6`, which has 4 MB flash.

Open on `public_co2_Seed`: its status light is on GPIO8, the RGB LED of the DevKit. The XIAO's own LED is a plain one on GPIO15.

Deprecated in `public_co2*`: `rgb_order` (`esp32_rmt_led_strip`), removed in 2027.3.0, use `channel_colors: GRB`.

Deprecated options in `esphome/easun` and `esphome/invertor_example`:

- `command_throttle` (`modbus_controller`): removed in 2027.2.0, use `turnaround_time` of `modbus`
- `register_count` (`easun` only): removed in 2027.3.0

## Tracker

| # | Item | Status |
| --- | --- | --- |
| 1 | Decide which project owns the configs of devices in use | Done: HomeAssistant |
| 2 | Remove the outdated copies | Done 2026-12-31 |
| 2a | Remove the copies that are still the same as in HA | Done 2026-12-31 |
| 2b | Move credentials from configs to `!secret` | Done 2026-12-31, values reviewed by the user |
| 3 | Remove exact duplicates | Done 2026-12-31, see below |
| 4 | Fix `public_co2`, `public_co2_Seed` | Fixed, both compile. Not tested on a board |
| 5 | Fix `sendspin_short` | Fixed, compiles. Not tested on a board |
| 6 | Move configs here from an OTA password to OTA encryption | To do |
| 7 | Fix 8 broken links in `docs` | Done 2026-12-31 |
| 8 | `my_components`: two submodule entries without `.gitmodules`, both folders empty. Restore or remove | To do |
| 9 | HomeAssistant project: renew the OTA credentials of `bedroom-co2` and `kitchen-co2`, best by moving them to OTA encryption | TODO, not urgent (user, 2026-12-31) |
