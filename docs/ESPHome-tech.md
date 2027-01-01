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
| [elevator-lock](../my_proj/elevator-lock.yaml) | M5Stack ATOM Lite (`m5stack-atom`) | 4 MB | Relay: GPIO26. Generator signal to GND: GPIO32. Button: GPIO39. LED: GPIO27 |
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
| M5Stack ATOMIC RS485 Base (SP3485EE) | We own one. On the ATOM Lite: TX GPIO22, RX GPIO19 — the **same pins and base slot as the CANBus Base**, so use one base or the other, not both at once. 4-pin VH-3.96 A/B port, no built-in 120 Ω terminator, built-in DC/DC. Direction control looks automatic (no DE GPIO listed) — confirm before relying | [M5Stack](https://docs.m5stack.com/en/atom/Atomic%20RS485%20Base), [SKU A131](https://docs.m5stack.com/en/products/sku/A131), 2027-01-01 |
| CAN bus pins, highest rating | CA-IS3050G: -40 to 40 V. SN65HVD230: -4 to 16 V | Datasheets, 2026-12-31 |
| ESP32, S2, S3, C3 | In listen-only CAN mode the chip can still disturb the bus on errors. ESP-IDF has a fix, on by default (`TWAI_ERRATA_FIX_LISTEN_ONLY_DOM`). The C6 is not on that list | ESP-IDF 5.5, `Kconfig.twai` |

## Measuring tools

FNIRSI **2C53T**: handheld oscilloscope, multimeter and signal generator (model from the user, 2027-01-01). Used for debugging only, it isn't part of any device.

| | 2C53T |
| --- | --- |
| Oscilloscope | 2 channels, 50 MHz, 250 MS/s |
| Points per capture | 1 000 |
| Time base | 10 ns to 20 s |
| Trigger | Auto, Normal, Single. Rising or falling edge |
| Cursors | Yes |
| Highest input, oscilloscope | 80 V at 1X, more only at 10X. 400 V at the socket |
| Multimeter, DC volts | From 1.9999 V, ±(0.5 % + 3) |
| Multimeter, resistance | From 199.99 Ω. ±(0.5 % + 3) or ±(2 % + 3), the table is not clear for the lowest range |
| Saves | Screenshots (BMP), read over USB. No raw data export in the manual |
| CAN or serial decoding | Not in the manual |

Source: [maker's manual](https://cdn.shopify.com/s/files/1/0694/8310/2426/files/2C53T_User_Manual_4_Languages.pdf), read 2026-12-31.

- 🔴 **No CAT rating** in the manual. So not for mains, 110 V control circuits, motors or drives, although the manual shows a mains measurement.
- 🔴 Both oscilloscope grounds are connected inside. Both clips go to the same point, or something burns.
- 🔴 Don't measure while it charges or is connected to a computer: the manual forbids power from the USB of the tested device, as it joins the grounds.
- 1X loads the signal with 100 to 300 pF, 10X with 10 to 30 pF. Use 10X on a bus, and set 10X on the probe **and** the screen.
- The automatic multimeter mode doesn't work below 0.7 V ([Elektor](https://www.elektormagazine.com/review/fnirsi-2c23t-oscilloscope-multimeter-generator), tested on the sister model 2C23T). Choose DC volts or ohms by hand.

### USB-to-CAN adapter (UTC-T01)

USB-to-CAN dongle (user, 2027-01-01), for laptop-based CAN capture and analysis. STM32-based, ships as a PCAN-USB device; can be re-flashed to SLCAN or candlelight/gs_usb.

| | UTC-T01 |
| --- | --- |
| Chip | STM32F072, CAN transceiver PCA82C250 (schematic in the datasheet, page 5) |
| Isolation | 🔴 **None.** CAN `GND` is the USB ground of the laptop |
| Protocol | CAN 2.0A (11-bit IDs) per the datasheet. The chip can do 29-bit too, **to confirm** (gap 34) |
| Bit rate | 5 kbps–1 Mbps, custom |
| Terminals | 3-pin screw: `CANH`, `CANL`, `GND` |
| DIP switch | `120R` / `0R` / `BOOT` — switchable 120 Ω terminator; `BOOT` for flashing |
| LEDs | PWR, TXD, RXD |
| Host software | PCAN-View / PCAN-Explorer / TS-Master (PCAN firmware); SavvyCAN / python-can / SocketCAN (SLCAN or candlelight) |

Source: device datasheet `USB-To-CAN.pdf` (user's file, not in the repo), read 2027-01-01.

- 🔴 **Set the DIP to `0R`** on the STEP bus — it should already have its two 120 Ω (about 60 Ω, not measured yet). `120R` would add a third one.
- 🔴 **Laptop on battery** while it is connected to the elevator: no charger, network cable, dock or screen, as the adapter has no isolation.
- 🔴 **Listen-only / silent mode must be enabled and verified** (silence test on a bench bus) before touching the live elevator bus — a CAN node ACKs frames and sends error frames on a wrong bit rate. Not guaranteed on this clone (gap #33). If unsure, use the ESP32 `esp32_can` `LISTENONLY` instead.
- Complements the ESP32 ATOM: the adapter is the discovery/capture tool on a laptop (no ESPHome or Wi-Fi needed at the cabinet); the ATOM stays the permanent Home Assistant monitor, and handles 29-bit IDs.

#### Firmware (CANable-compatible)

Seeed sells the UTC-T01 as "PCAN / CANable compatible", and the [datasheet](https://files.seeedstudio.com/Bazaar/product_pdf/100030768.pdf) says that SLCAN and candleLight can be flashed. It names no files. The builds below are made for the **CANable 1.0**; `canable2/` is for another chip. 📝 None was tested on this adapter.

| Firmware | Use | CANable 1.0 build |
| --- | --- | --- |
| PCAN (factory) | Linux `peak_usb`, Windows PCAN-View. Ships by default. ⚠️ The file is for the CANable: it may differ from the factory firmware | `pcan-firmware/pcan_canable_hw-449dc73.bin` |
| candleLight (`gs_usb`) | Linux `gs_usb`, offers listen-only | `candlelight-firmware/gsusb_canable_a8a0757.bin` |
| SLCAN | Serial `/dev/ttyACM*`. 🔴 `slcand -o` is **normal** mode. Silent only with `M1` before `O`, `slcand -l` doesn't work with it ([commands](https://github.com/normaldotcom/canable-fw)) | `slcan-firmware/canable-1205aa6.bin` (`.dfu` also there) |

- Download folder: <https://canable.io/builds/> (sub-folders `candlelight-firmware/`, `slcan-firmware/`, `pcan-firmware/`; CAN-FD boards only: `canable2/`). Sources: SLCAN [normaldotcom/canable-fw](https://github.com/normaldotcom/canable-fw), candleLight [normaldotcom/candleLight_fw](https://github.com/normaldotcom/candleLight_fw). Guide: [canable.io/getting-started](https://canable.io/getting-started.html).
- **Flashing:** set the DIP to `BOOT`, replug → the STM32 DFU bootloader. Easiest: the web updater <https://canable.io/updater> (Chrome). It asks for the device: choose `CANable / CANable Pro 0.4 and older`. Or DFU by hand: `sudo dfu-util -d 0483:df11 -c 1 -i 0 -a 0 -s 0x08000000 -D <file>.bin`. Set the DIP back and replug afterwards.
- Local copies: [software/README.md](../software/README.md). Which one to use, and how listen-only differs: [step 4](elevator-esp-can/CAN_Dump_Plan.md#usb-can-adapter-firmware).

### CAN / network debug environment (kali-linux WSL2)

The `kali-linux` WSL2 distro is the project's environment for passive CAN and network analysis (verified 2027-01-01). Run commands with `wsl.exe -d kali-linux -- <command>`. Policy, uses and limits are in [`AGENTS.md`](../AGENTS.md); this is the verified inventory.

**Project venv:** `/home/user/esphome-experiments/venv` (Python 3.14.7). Activate: `source /home/user/esphome-experiments/venv/bin/activate`. Pinned in `/home/user/esphome-experiments/requirements.txt`.

| Package | Version | For |
| --- | --- | --- |
| `python-can` | 4.7.0 | CAN bus access; we use `socketcan`. `gs_usb` doesn't load (`pyusb` is missing), `pcan` is not tested |
| `cantools` | 46.0.0 | DBC parsing, frame decode |
| `can-isotp` | 2.0.7 | ISO-TP (multi-frame) |
| `pyserial` | 3.5 | serial backend for SLCAN dongles |
| `scapy` | 2.8.0 | packet crafting/analysis, pcap reading |
| `pyshark` | 0.6 | Python wrapper over `tshark` for pcap analysis |

| Environment | Status (2027-01-01) |
| --- | --- |
| WSL | WSL2, kernel `6.18.33.2-microsoft-standard-WSL2` |
| SocketCAN kernel modules | `can`, `can-raw`, `can-bcm`, `can-isotp`, `can-dev`, `slcan`, `vcan`, `gs_usb`, `peak_usb`, `ucan` — all present |
| CAN tools (system) | `can-utils 2023.03`: `candump`, `cansniffer`, `cangen`, `cansend`, `slcand` |
| Network tools (system) | `tcpdump 4.99.6`, `tshark`/`wireshark 4.6.6`, `dumpcap`, `tcpreplay` |
| USB passthrough | `usbipd-win 5.3.0` on the Windows side |
| Windows drives | `/mnt/c`, `/mnt/d` mounted — existing captures readable directly |

- `sudo` is needed for `ip link` / `modprobe` (bringing up `can0`, loading `vcan`).
- kali is **not** the default WSL distro — attach the UTC-T01 with `usbipd attach --wsl kali-linux --busid <busid>` (syntax from `usbipd attach --help`, 2027-01-01, not tested with the adapter). `usbipd` warns that `USBPcap` on this laptop needs `bind --force`.
- Missing in kali: `dfu-util` (only for flashing by hand), `mosquitto_sub`.
- Best for **offline analysis** (decode saved CAN logs; open LKDS captures in `tshark`/`wireshark`) and **CAN** with the UTC-T01, or a replay on `vcan`. **Not** for live LAN sniffing at the cabinet — WSL2 NAT doesn't see the physical LAN; capture there with Windows Wireshark, then analyse in kali.
- Passive, read-only only, as the [`AGENTS.md`](../AGENTS.md) guardrails require. The UTC-T01 safety rules above (DIP `0R`, verified listen-only) apply here too.

## Other devices

- STEP AS380S elevator and LKDS lift block: [facts](elevator-esp-can/Elevator.md)
- Wired M-Bus modules of water meters: [facts](water-meters/Water-Meters_Facts.md)

## To confirm

I2S pins and PSRAM of the ESP32-S3 configs, and the LED of `public_co2_Seed`: see the [open questions](project/Status.md#open-questions).
