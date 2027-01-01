# Project status

Started with the analysis of 2026-12-31. Configs were checked with `esphome config`, ESPHome 2026.11.2.

## Decisions (user, 2026-12-31)

> [!IMPORTANT]
> - **The HomeAssistant project owns the configs of live devices** (`HA/esphome`). This project is for experiments, new devices and docs. Edit and flash live devices from there, not from here.
> - **Treat this repo as public:** no passwords, keys or tokens in configs or docs, only `!secret`. The HomeAssistant repo is private and stays so.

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

> [!IMPORTANT]
> **Reminder for the user, next elevator session:** bring the ATOM Lite with the CAN base and its USB cable to the desk, for the physical tests of [step 2](../elevator-esp-can/Step2_Prepare.md). Also the UTC-T01, the FNIRSI, the isolated relay, and a 120 Ω resistor if there is one. Asked for by the user, 2027-01-01.

## Open questions

For the user's review. A question is due when its review date has come; until then it is postponed.

| # | Question | Suggestion | Asked | Review on | Answer |
| --- | --- | --- | --- | --- | --- |
| Q1 | `sendspin_short` has LRCLK on GPIO1 and BCLK on GPIO2, `seed-studio-xiao-s3` the other way round. Which one matches the wiring? | Check the board before flashing either | 2026-12-31 | 2027-01-03 | |
| Q2 | `sendspin` sets quad PSRAM, `sendspin_short` and `seed-studio-xiao-s3` octal. Is `sendspin` for a different board? | If it is the same XIAO, octal for all three | 2026-12-31 | 2027-01-03 | |
| Q3 | `public_co2_Seed`: is a WS2812 LED connected to GPIO8? | If not, remove the status light from the config | 2026-12-31 | 2027-01-03 | |
| Q4 | Elevator: should the device only show the status, or also call the elevator? | Status first. Calls later, by a relay in parallel with a hall button, not by CAN frames | 2026-12-31 | 2026-12-31 | Neither is the main goal: it takes the elevator out of service on generator power (user, 2027-01-01). [Proposal](../elevator-esp-can/ESP32_Lock.md#out-of-service-on-generator-power) |
| Q5 | Elevator: is the device in the captures (`elevator_net_device_ip` in `docs/private/secrets.yaml`) an LKDS lift block, and can its operator turn on MQTT for us? | Ask the operator: it may give the status without any wiring | 2026-12-31 | 2027-01-15 | Partly, photos 2026-12-31: an LKDS lift block 7.2 "iAStar" is installed, reads unit A and shows no fault on that link. It is behind a router, to be checked by cable at the next visit. Still open: is it that device, its firmware version, and MQTT. Asking the operator is postponed (user, 2027-01-01) |
| Q6 | Elevator: do the owner and the maintenance company agree, and will their technician connect it? | Get this before anything is connected | 2026-12-31 | 2026-12-31 | Both agree (user, 2027-01-01). Still to arrange: their technician for part 2 of the visit |
| Q7 | Elevator: which control board is in the cabinet, and what is printed at its CAN terminals? | A photo by the technician | 2026-12-31 | 2026-12-31 | Photo 2026-12-31: terminals match manual V2.0, CAN0 is JP1. [Details](../elevator-esp-can/Elevator.md#our-units) |
| Q8 | Water meters: what should the new device do: read one meter, read a whole line next to the existing reader, or replace that reader? | Start with one module on the bench, it answers the rest | 2026-12-31 | 2027-01-03 | |
| Q9 | Water meters: is there a spare APT-MBUS-NA-1 C for tests, not connected to the existing bus? Two masters on one bus disturb each other | Yes, use a spare one. Don't connect to the live bus | 2026-12-31 | 2027-01-03 | |
| Q10 | Water meters: which bus master: the simple converter (up to 3 modules, no short circuit protection) or a bought one for a whole line? | The simple converter for the bench test | 2026-12-31 | 2027-01-03 | |
| Q11 | Water meters: update ESPHome to 2026.12? `esphome-mbus` needs it, the project has 2026.11.2 | Yes, but in a separate environment, so that the other configs keep working | 2026-12-31 | 2027-01-03 | |
| Q12 | Elevator: the photos show two controllers, A and B. Which elevators are they, and which one is the project for? | Start with unit A: its CAN terminals are confirmed, and the LKDS block reads it | 2026-12-31 | 2026-12-31 | Unit A, 2026-12-31. Unit B is in another room |
| Q13 | Which FNIRSI is it, `2C53T` or `2C23T`? | Read the label. Both are enough for the elevator | 2026-12-31 | 2027-01-03 | `2C53T`, for debugging only, 2027-01-01 |
| Q14 | Elevator: may the config get `reboot_timeout: 0s` for `api` and `wifi`? Without Home Assistant the device now restarts every 15 minutes, which cuts a capture | Yes | 2026-12-31 | 2027-01-03 | Yes, 2027-01-01. Changed 2027-01-01 |
| Q15 | Elevator: use the backup power input of the controller, worked by the transfer switch, with the ESP only watching? | Yes | 2027-01-01 | 2027-01-03 | No: the ESP controls it. This way is kept as the alternative (user, 2027-01-01) |
| Q16 | Elevator: is there an automatic transfer switch, which model, and who looks after it? | Photo of the label | 2027-01-01 | 2027-01-15 | To be checked later (user, 2027-01-01) |
| Q17 | Elevator: generator power, and how many elevators does it feed? | Photo of the nameplate. It must carry one trip, to let people out | 2027-01-01 | 2027-01-15 | It feeds only a few elevators, the extra ones are to be disabled in a blackout (user, 2027-01-01). Still open: its power |
| Q18 | Elevator: must it work on backup power for firefighters or evacuation? | Ask the maintenance company before anything is built | 2027-01-01 | 2027-01-03 | No, another elevator is for that (user, 2027-01-01) |
| Q19 | Elevator: which ones are the extra ones to be disabled? Unit A only, or unit B too? | Start with unit A, then repeat | 2027-01-01 | 2027-01-03 | Unit A. B is only for reference (user, 2027-01-01) |
| Q20 | Elevator: if the ESP fails in a blackout, should the elevator be in normal service or out of service? | Normal service: a broken ESP must not take away the elevator when there is no blackout | 2027-01-01 | 2027-01-03 | Normal service. Home Assistant shows the failure to the manager (user, 2027-01-01) |
| Q21 | Elevator: also build the LKDS route (lock by blocking calls over a Modbus adapter), beside the STEP input? | Yes, as a second option: no work in the STEP cabinet, but the commands are not confirmed and an adapter must be bought | 2027-01-01 | 2027-01-08 | **Yes**, build it as a second option (user, 2027-01-01). The STEP `X16` input stays the first choice. [LKDS_Lock](../elevator-esp-can/LKDS_Lock.md) |
| Q23 | Elevator: adapter firmware. "SLCAN first" was answered on wrong information. Test the factory firmware first, and flash candleLight only if it isn't silent? | Yes | 2027-01-01 | 2027-01-08 | **Yes** (user, 2027-01-01) |
| Q24 | Elevator: may Claude write a small test firmware for the ATOM that sends frames on the bench? It must never be used at the elevator | Yes, it is needed to prove that the devices are silent | 2027-01-01 | 2027-01-08 | **Yes** (user, 2027-01-01). [Written](../../my_proj/examples_dummy/can-bench-sender.yaml), compiles, not flashed |
| Q25 | Elevator: is there a 120 Ω resistor for the bench bus? | Look in the parts, otherwise buy one | 2027-01-01 | 2027-01-08 | The user will check. The isolated relay is there (user, 2027-01-01) |
| Q22 | Elevator: buy one LKDS `АМБ` Modbus adapter for a bench test? | Yes, it is the only way to prove block/unblock on our controller | 2027-01-01 | 2027-01-08 | **Yes**, buy one for a bench test (user, 2027-01-01). Still to do: price and order from LKDS |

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
| 10 | Elevator CAN device, see the [hub](../elevator-esp-can/Elevator.md) | New goal 2027-01-01: the ESP takes the extra elevators out of service on generator power. Firmware written, logic tested, not flashed. Discovery config written, not connected. Facts rechecked 2026-12-31, [gaps](../elevator-esp-can/Elevator_Plan.md#gaps) and the next visit written. 2027-01-01: reorganised into a [roadmap of five steps](../elevator-esp-can/Elevator_Plan.md#roadmap); `X16` looks free on the photo. 2027-01-01: [routes ranked](../elevator-esp-can/Elevator_Plan.md#routes-and-priority) (STEP `X16` relay first, [LKDS block](../elevator-esp-can/LKDS_Lock.md) second), [wiring preview](../elevator-esp-can/wiring_preview.html) with the marked unit-A photo. Docs split into a hub plus one doc per route ([ESP32](../elevator-esp-can/ESP32_Lock.md), [relay](../elevator-esp-can/Relay_Lock.md), [LKDS](../elevator-esp-can/LKDS_Lock.md)) and a [shared plan](../elevator-esp-can/Elevator_Plan.md). Q21, Q22 answered yes 2027-01-01 |
| 11 | Water meters, see the [plan](../water-meters/Water-Meters_Plan.md) | Facts collected 2026-12-31, open questions Q8 to Q11 |
