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

## To confirm

- `sendspin_short` and `seed-studio-xiao-s3` have LRCLK and BCLK the other way round. Which one matches the wiring?
- `sendspin` sets quad PSRAM, the other two S3 configs octal. Is it a different board?
- `public_co2_Seed`: is a WS2812 LED connected to GPIO8?
