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

## Measuring tools

FNIRSI handheld with oscilloscope, multimeter and signal generator (user, 2026-12-31). The user named both models, `2C53T` and `2C23T`. Which one it is: see the [open questions](project/Status.md#open-questions).

| | 2C53T | 2C23T |
| --- | --- | --- |
| Oscilloscope | 2 channels, 50 MHz, 250 MS/s | 2 channels, 10 MHz, 50 MS/s |
| Points per capture | 1 000 | 32 000 (`32kb`) |
| Time base | 10 ns to 20 s | 50 ns to 10 s |
| Trigger | Auto, Normal, Single. Rising or falling edge | The same |
| Cursors | Yes | Mentioned in the manual, but a [comparison](https://www.onesdr.com/fnirsi-2c23t-vs-2c53t) says no |
| Highest input, oscilloscope | 80 V at 1X, more only at 10X. 400 V at the socket | The same |
| Multimeter, DC volts | From 1.9999 V, ±(0.5 % + 3) | From 9.999 V, ±(0.5 % + 3) |
| Multimeter, resistance | From 199.99 Ω. ±(0.5 % + 3) or ±(2 % + 3), the table is not clear for the lowest range | From 999.9 Ω, ±(0.5 % + 3) |
| Saves | Screenshots (BMP), read over USB. No raw data export in the manual | Screenshots |
| CAN or serial decoding | Not in the manual | Not in the manual |

Sources: maker's manuals of the [2C53T](https://cdn.shopify.com/s/files/1/0694/8310/2426/files/2C53T_User_Manual_4_Languages.pdf) and the [2C23T](https://static.chipdip.ru/lib/419/DOC037419066.pdf), read 2026-12-31.

- 🔴 **No CAT rating** in either manual. So not for mains, 110 V control circuits, motors or drives, although the manual shows a mains measurement.
- 🔴 Both oscilloscope grounds are connected inside. Both clips go to the same point, or something burns.
- 🔴 Don't measure while it charges or is connected to a computer: the manual forbids power from the USB of the tested device, as it joins the grounds.
- 1X loads the signal with 100 to 300 pF, 10X with 10 to 30 pF. Use 10X on a bus, and set 10X on the probe **and** the screen.
- The automatic multimeter mode doesn't work below 0.7 V ([Elektor](https://www.elektormagazine.com/review/fnirsi-2c23t-oscilloscope-multimeter-generator), 2C23T). Choose DC volts or ohms by hand.

## Other devices

- STEP AS380S elevator and LKDS lift block: [facts](elevator-esp-can/Elevator.md)
- Wired M-Bus modules of water meters: [facts](water-meters/Water-Meters_Facts.md)

## To confirm

I2S pins and PSRAM of the ESP32-S3 configs, and the LED of `public_co2_Seed`: see the [open questions](project/Status.md#open-questions).
