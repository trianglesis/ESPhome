# ESPHome tech inventory

Boards and pins of the configs in this project. Stable facts only: decisions, validation results and to-do items are in the [project status](project/Status.md). Live devices are described in the HomeAssistant project.

Source: the linked config, read on 2026-12-31, unless a row says otherwise. The pins are what the config uses, not checked on the hardware.

## ESP32

| Config | Board or chip | Flash | Pins |
| --- | --- | --- | --- |
| [public_co2](../my_proj/public_co2.yaml) | ESP32-C6 DevKitC-1 | 8 MB | SCD4x CO2 sensor (0x62): SDA GPIO6, SCL GPIO7. RGB LED WS2812: GPIO8 |
| [public_co2_Seed](../my_proj/public_co2_Seed.yaml) | Seeed XIAO ESP32C6 | 4 MB | SCD4x (0x62): SDA D4 (GPIO22), SCL D5 (GPIO23). WS2812: GPIO8 |
| [esp32-c6-2_7seg_display](../my_proj/esp32-c6-2_7seg_display.yaml) | ESP32-C6 DevKitC-1 | 8 MB | Digits 1, 2, 3: GPIO21, 18, 11. Dot: GPIO22. Segments: in the config. Display: [5631AS](displays/5631AS/readme.md) |
| [esp32-c6_two_relays_no_Interlock](../my_proj/esp32-c6_two_relays_no_Interlock.yaml) | ESP32-C6 DevKitC-1 | 8 MB | Relays: GPIO2, GPIO3 |
| [tuya_led_esp](../my_proj/tuya_led_esp.yaml) | ESP32-C6 DevKitC-1 | 8 MB | Tuya MCU, 9600 baud: TX GPIO1, RX GPIO0. See [Tuya debug](tuya-debug.md) |
| [sendspin](../my_proj/sendspin.yaml) | ESP32-S3, quad PSRAM | 8 MB | I2S: LRCLK GPIO2, BCLK GPIO1, DOUT GPIO3. Inputs with pull-up: GPIO4 to GPIO7 |
| [sendspin_short](../my_proj/sendspin_short.yaml) | ESP32-S3, octal PSRAM | 8 MB | I2S: LRCLK GPIO1, BCLK GPIO2, DOUT GPIO12 |
| [seed-studio-xiao-s3](../my_proj/seed-studio-xiao-s3.yaml) | ESP32-S3, octal PSRAM | 8 MB | I2S: LRCLK GPIO2, BCLK GPIO1, DOUT GPIO12 |
| [seeed-studio-xiao-esp32c6](../my_proj/seeed-studio-xiao-esp32c6.yaml) | ESP32-C6 | 4 MB | None set |
| [elevator-esp32-can](../my_proj/elevator-esp32-can.yaml) | M5Stack ATOM Lite (`m5stack-atom`, ESP32-PICO-D4) | 4 MB | CAN, ATOMIC CANBus Base: TX GPIO22, RX GPIO19. Button: GPIO39 |
| [lift](../my_proj/lift.yaml) | ESP32 | Not set | None set |
| [esphome/easun](../my_proj/esphome/easun.yaml) | `esp32dev` | Not set | Inverter, Modbus 9600 baud, address 0x01: TX GPIO16, RX GPIO17 |
| [esphome/invertor_example](../my_proj/esphome/invertor_example.yaml) | `wemos_d1_mini32` | Not set | The same as `easun` |

## Beken (Tuya)

| Config | Board | Pins |
| --- | --- | --- |
| [esphome/tuya_wb5_rgb_cct_led_1](../my_proj/esphome/tuya_wb5_rgb_cct_led_1.yaml) | `generic-bk7231n-qfn32-tuya` | Tuya MCU, 9600 baud: TX1, RX1 |

## Board facts

| Board | Fact | Source |
| --- | --- | --- |
| Seeed XIAO ESP32C6 | D4 = GPIO22, D5 = GPIO23. The LED on the board is GPIO15 | ESPHome 2026.11.2, `esp32/boards.py` |
| Seeed XIAO ESP32C6 | External antenna: GPIO3 low enables the switch, GPIO14 high selects it | HomeAssistant project, `bedroom-co2.yaml`, 2026-12-31 |
| M5Stack ATOM Lite | Button GPIO39, RGB LED GPIO27, IR GPIO12, Grove GPIO26 and GPIO32. Power 5 V | [M5Stack](https://docs.m5stack.com/en/core/ATOM%20Lite), 2026-12-31 |
| M5Stack ATOMIC CANBus Base (CA-IS3050G) | On the ATOM Lite: TX GPIO22, RX GPIO19. The tutorial's GPIO5 and GPIO6 are for the AtomS3 | [M5Stack UiFlow](https://docs.m5stack.com/en/uiflow/blockly/atomic_base/can), 2026-12-31 |
| M5Stack ATOMIC CANBus Base | Terminals: H, L, not used, G. Isolated, no 120 Ω resistor inside, up to 1 Mbit/s | [M5Stack tutorial](https://docs.m5stack.com/ja/arduino/projects/atomic/atomic_can_base), 2026-12-31 |
| CAN bus pins, highest rating | CA-IS3050G: -40 to 40 V. SN65HVD230: -4 to 16 V | Datasheets, 2026-12-31 |
| ESP32, S2, S3, C3 | In listen-only CAN mode the chip can still disturb the bus on errors. ESP-IDF has a fix, on by default (`TWAI_ERRATA_FIX_LISTEN_ONLY_DOM`). The C6 is not on that list | ESP-IDF 5.5, `Kconfig.twai` |

## Other devices

- STEP AS380S elevator and LKDS lift block: [facts](elevator-esp-can/Elevator.md)
- Wired M-Bus modules of water meters: [facts](water-meters/Water-Meters_Facts.md)

## To confirm

I2S pins and PSRAM of the ESP32-S3 configs, and the LED of `public_co2_Seed`: see the [open questions](project/Status.md#open-questions).
