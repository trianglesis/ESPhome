# Water meters: facts

Wired M-Bus modules on Apator Powogaz water meters. Goal, options and tracker: [plan](Water-Meters_Plan.md). Notes about an existing reader: [Water-Meters_Reader.md](private/Water-Meters_Reader.md), private and ignored by git, so the link works only on the user's computer.

**Privacy:** this repo is public. Never add the location, the operator, the users, server addresses, meter or module numbers, or real readings here, not even in the secrets file. Samples below are invented or from public documents.

## Sources

| Mark | Source | Read on |
| --- | --- | --- |
| S1 | Datasheet APT-MBUS-NA-1, Apator Telemetria, KK2019051501GCh, English | 2026-12-31 |
| S2 | [Datasheet APT-MBUS-NA-1, KK2024032001JK, German](https://www.apator.com/sites/default/files/documents/apt-mbus-na-1-katalog-de.pdf) | 2026-12-31 |
| S3 | Product page "Wired M-Bus Module", dmsltd.com, saved copy | 2026-12-31 |
| S4 | [Register list, APT-MBUS-NA v3.2, 2019-08-27, Polish](https://github.com/user-attachments/files/27065640/M-bus.-.spis.rejestrow_nakladka.pdf) | 2026-12-31 |
| S5 | [M-Bus frame of AT-MBUS 01 and 03](https://github.com/user-attachments/files/27065639/M-Bus.frame.pdf) | 2026-12-31 |
| S6 | [wmbusmeters issue 1866](https://github.com/wmbusmeters/wmbusmeters/issues/1866) and [pull request 1875](https://github.com/wmbusmeters/wmbusmeters/pull/1875) | 2026-12-31 |
| S7 | [wmbusmeters driver `aptmbusna`](https://github.com/wmbusmeters/wmbusmeters/blob/master/drivers/src/aptmbusna.xmq) | 2026-12-31 |
| S9 | [M-Bus UART converter, TaaraLabs](https://taaralabs.eu/m-bus-uart-converter/) and its schematic | 2026-12-31 |
| S10 | Blog of @tomasmcguinness: [build](https://tomasmcguinness.com/2026/07/08/building-an-m-bus-adapter-with-onboard-esp32/), [booster](https://tomasmcguinness.com/2026/08/04/mbus-esp32-adapter-update-voltage-booster-now-works/), [first test](https://tomasmcguinness.com/2026/08/07/mbus-esp32-adapter-first-mbus-test/), [real meter](https://tomasmcguinness.com/2026/09/10/mbus-esp32-adapter-reading-a-kamstrup-403/) | 2026-12-31 |
| S11 | [hn/esphome-mbus](https://github.com/hn/esphome-mbus), README and wired example | 2026-12-31 |
| S12 | Photo of one installed module, from the user. Private, not in this repo | 2026-12-31 |

S8, S13 and S14 are sources of the private notes.

## Module

**Our module is an APT-MBUS-NA-1 C**, from the label of one installed module (S12): `HW: 2`, `FW: 1.1`, `IP: 65`, "Made in Poland". Only one label was seen, others may differ.

| On the photo (S12) | Meaning |
| --- | --- |
| Number next to the square code | The module number, used as the secondary address |
| `PID` | A second number, meaning unknown |
| Number under the barcode on the dial | Number of the water meter |
| Dial | 5 black digits for m³, 3 red ones for litres |
| Mounting | Clipped on the dial, which stays readable. One grey cable |

The older AT-MBUS-01 has the same housing: a shop shows it with the label `AT-MBUS-01`, `SW: 1` on the APT-MBUS-NA-1 page (S3). The values below are for APT-MBUS-NA-1.

| Parameter | Value | Source |
| --- | --- | --- |
| How it reads | Optical sensors on the meter dial, also detects the flow direction. Not affected by external magnetic fields | S1 |
| Protocol | M-Bus, PN-EN 13757-3 | S1 |
| Speed | 300, 2400 or 9600 bit/s, configurable | S1 |
| Addressing | Primary and secondary | S1 |
| Load on the bus | One unit load, 1.5 mA | S1 |
| Supply | From the bus. Backup: 3 V lithium battery, 1000 mAh | S1 |
| Battery life | Up to 10 years on the bus, 5 years without it at 25 °C | S1, S2 |
| Cable | YTLY 2 x 0.14 mm², 1.5, 2.3, 3.0 or 6.0 m | S1 |
| Size and weight | 26.2 mm high, 65.5 mm wide. 0.061 kg (S1) or 0.065 kg (S2) | S1, S2 |
| Protection, temperature | IP65, 0 to 60 °C | S1 |

| Module | Fits | Source |
| --- | --- | --- |
| APT-MBUS-NA-1 | JS Smart+ and Smart C+: 1.6, 2.5, 4.0 | S1, S3 |
| APT-MBUS-NA-2 | JS Master+ and Master C+: 6.3, 10, 16 | S3 |
| APT-MBUS-NA-4 | MWN 40 to 300 | S1, S3 |

## Telegram

The module answers a request with one long frame, unencrypted (S6). Manufacturer code `APA` (bytes `01 06`), medium `07`, water. The version byte is `03` for AT-MBUS-01 and -03 (S5), and `15` for the APT-MBUS-NA-1-C in S6.

| DIF | VIF | Content | Format | In S5 | In S6 |
| --- | --- | --- | --- | --- | --- |
| `0C` | `78` | Factory number (S5 calls it client number) | 8 digit BCD | Yes | Yes |
| `04` | `6D` | Module date and time | Type F | Yes | Yes |
| `04` | `13` | **Total volume, litres** | 32 bit | Yes | Yes |
| `02` | `3B` | Flow, l/h | 16 bit | Yes | Yes |
| `44` | `13` | Stored volume, litres | 32 bit | Yes | Yes |
| `42` | `6C` | Date of the stored volume | Type G | Yes | Yes |
| `02` | `27` | Days of operation | 16 bit | Yes | Yes |
| `03` | `FD 17` | Event flags, see below | 24 bit | Yes | Yes |
| `04` | `FF 0A` | Optics diagnostics, meaning unknown | 32 bit | No | Yes |
| `02` | `FF 0B` | Oscillator diagnostics, meaning unknown | 16 bit | No | Yes |
| `03` | `FF 0C` | Power supply diagnostics, meaning unknown | 24 bit | No | Yes |
| `0F` | | Manufacturer data, meaning unknown | 10 bytes | No | Yes |

- The register list (S4) has 40 entries. Among them are the network address (`01 7A`), the client number (`0C 79`), the event thresholds, the day of the month when the volume is stored (`01 FF 01`) and the firmware version (`04 FF 25`).
- ⚠️ The example frame in S5 can't be used as a parser test: it declares 86 bytes but has 57, and its checksum is `7D` where the bytes add up to `D7`. The S7 driver has two test telegrams. The one checked here has the right length and checksum.

## Event flags

24 bits, the lowest byte is sent first. The bit order comes from the driver (S7), the names also from the register list (S4).

| Event | Stored | Now |
| --- | --- | --- |
| Magnetic field | `000001` | `010000` |
| Strong light | `000002` | `020000` |
| Module disconnected | `000004` | `040000` |
| No change of the reading | `000008` | `080000` |
| Flow below minimum | `000010` | `100000` |
| Flow above maximum | `000020` | `200000` |
| Reverse flow | `000040` | `400000` |
| Leak | `000080` | `800000` |
| Processor reset | `000100` | |
| Dial pointer error | `000200` | |
| Low battery | `000400` | |
| Detector fault | `000800` | |

Example: `00029C` = no event now. Stored: disconnected, no change, minimum flow, leak, pointer error.

- **Stored flags stay set** until they are cleared with Apator's Windows program (S6). Alarms should use the "now" bits, and low battery or detector fault from the stored ones.
- This meaning of the bits was checked with real readings, see the private notes.
- "Leak now" means that the water never stands still for long, not that there is a leak. On a main meter it can be on nearly all the time. An alarm should also look at the flow at night.

## Bus master hardware

A module needs a master that supplies the bus with 24 to 36 V and converts it to UART levels (S11). An ESP32 pin can't be connected to the bus directly.

### Simple converter, TaaraLabs (S9)

| Item | Value |
| --- | --- |
| Supply, bus | 5 V in, 34 V on the bus, 3.3 V UART |
| Modules | 1 to 3 |
| Protection | 500 mA fuse. **No short circuit protection**. Isolation isn't mentioned |
| Booster | AP3015, L1 10 µH, D1 SS14, feedback 1 MΩ / 37 kΩ, C 4.7 µF in, 10 µF + 1 µF out |
| Transmit | Q1 BC807 (PNP), Q2 BC817, divider 39 kΩ / 22 kΩ, 1 kΩ in series |
| Receive | Q3 BC817, 82 Ω current sensor, divider 33 kΩ / 3.3 kΩ, 1 kΩ in series |
| Design files | [taaralabs/MBusUART](https://github.com/taaralabs/MBusUART) |

### ESP32-C6 board with the same circuit (S10)

- ESP32-C6-MINI-1U, AP3015 booster. Measured on the bus: 34 V, and 22 V while sending a 0.
- Read a real Kamstrup 403 heat meter on 2026-09-10, 205 bytes with a correct checksum.
- For one meter only, the author says it "wouldn't manage many slaves".
- Files: [matter-esp32-mbus-adapter](https://github.com/tomasmcguinness/matter-esp32-mbus-adapter). The firmware is for Matter, not ESPHome.

| Mistake there | Result |
| --- | --- |
| Booster `SW` pin connected after the diode, not between coil and diode | No bus voltage |
| Booster diode soldered the wrong way round | -1.1 V on the bus |
| Q1 fitted as NPN, it has to be PNP | Wrong bus levels |
| 3.3 V regulator MCP1700 | Too weak for the C6 with WiFi. A 600 mA type works |
| USB serial adapter set to 5 V | ESP32 destroyed |
| Other side set to 300 baud, master to 2400 | No answer |

## Software

| Option | Facts |
| --- | --- |
| [hn/esphome-mbus](https://github.com/hn/esphome-mbus) (S11) | ESPHome component for wired M-Bus over UART: 2400 baud, 8E1. Primary or secondary address. Sensors are matched by DIF and VIF, flags by bit. Tested by its author on a real two-wire bus with one meter, several meters only simulated. Can't search the bus for modules. **Needs ESPHome 2026.12**, this project has 2026.11.2 |
| [wmbusmeters](https://github.com/wmbusmeters/wmbusmeters) (S6, S7) | Linux program with MQTT output. Driver `aptmbusna` detects version `15`. Our model, APT-MBUS-NA-1 C, is the one it was written for. The older version `03` isn't in its detection list. A user reads two modules into Home Assistant with it |
| ESPHome itself | No wired M-Bus component in 2026.11.2 (component list in `venv`) |

## To confirm

- Our module should send the long telegram with version `15`, like the same model in S6. Check with a real answer.
- Speed of our module: 2400 baud is expected. Not checked on the module itself.
- What do the upper three bits of the status byte in the header mean? They were set in every telegram in S6.
