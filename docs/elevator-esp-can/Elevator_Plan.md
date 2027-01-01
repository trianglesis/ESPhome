# Elevator: shared plan

**Status 2027-01-01: main goal is to take the extra elevators out of service on generator power. Three routes, ranked below. Route 1 (ESP) firmware written and logic tested, not flashed. Route 3 (LKDS) approved, adapter to be bought. Nothing is connected to the elevator yet. Next: [step 1](Step1_Look.md) and [step 2](Step2_Prepare.md).**

This is the cross-route plan: the roadmap, the route ranking, safety, decisions, tracker, tests and gaps. Each path has its own doc, and the facts are in [Elevator.md](Elevator.md).

| Doc | What |
| --- | --- |
| [Elevator.md](Elevator.md) | Main hub and the facts inventory (terminals, voltages, LKDS data, sources) |
| **Elevator_Plan.md** (this) | Shared plan: roadmap, routes, safety, decisions, tracker, gaps |
| [Step 1](Step1_Look.md), [2](Step2_Prepare.md), [3](Step3_Measure.md), [4](CAN_Dump_Plan.md), [5](Step5_Ready.md) | One plan per step: tools, where to begin, what to do, when to stop |
| [ESP32_Lock.md](ESP32_Lock.md) | **Route 1**: ESP relay on `X16`, plus CAN listen/discovery |
| [Relay_Lock.md](Relay_Lock.md) | **Route 2**: direct transfer-switch contact on `X16`, no ESP |
| [LKDS_Lock.md](LKDS_Lock.md) | **Route 3**: lock by block/unblock over the LKDS Modbus adapter |
| [LKDS_MQTT.md](LKDS_MQTT.md) | LKDS MQTT data fields and draft sensors |

Pins of the ESP boards are in the [tech inventory](../ESPHome-tech.md).

## Goal

User, 2026-12-31: a controller for the elevator, an ESP device with CAN. First a discovery and proof-of-concept device: M5Stack ATOM Lite with the ATOMIC CANBus Base. When it proves itself, the final device: ESP32-C6 or C3 with an SN65HVD230 CAN module. The elevator controller is a STEP AS380S.

**Purpose of the finished device**, user, 2027-01-01: control the "maintenance lock" of the elevator in a blackout. While the building runs on the generator, the elevator ignores calls, so that it doesn't overload the generator. As soon as the grid is back, it takes calls again. The generator feeds only a few elevators; another elevator stays for firefighters and evacuation (🔴 our device is never connected to that one).

## Roadmap

Reviewed 2027-01-01. Goal: collect everything needed before the park-lock is installed. "Stop" means the topic is closed and we have enough.

| Step | What | Importance | How hard | Who | Begin when | Stop when |
| --- | --- | --- | --- | --- | --- | --- |
| [1. Look](Step1_Look.md) | Photos, trace wires, labels. Touch nothing | 🔴 For the lock | Easy, about one visit | You | Now | Checks 1 to 9 have a photo or a note |
| [2. Prepare](Step2_Prepare.md) | Desk test of the lock, prove that the CAN devices are silent, laptop, bag | 🔴 For the lock (A), for CAN (B, C) | Medium, at home | You, Claude | Now, beside step 1 | Parts A to C pass |
| [3. Measure](Step3_Measure.md) | Read parameters. Multimeter and oscilloscope | 🔴 Part A for the lock, part B for CAN | Medium, needs a date | Technician, you | Step 1 closed | Parameters noted, one bit rate |
| [4. Capture](CAN_Dump_Plan.md) | Record CAN0, read only, decode at home | Medium: monitoring only | Hard, decoding can take long | Technician, you, a helper | Step 2 B passed, bit rate known | Two rounds recorded, floor and doors decoded |
| [5. Ready](Step5_Ready.md) | Check the results against the gate | 🔴 Before any installation | Easy | You, Claude, technician | Steps 1 to 3 closed | All 🔴 rows have a yes |
| Then | [Install the lock](ESP32_Lock.md) | | | | Step 5 closed | |

```mermaid
flowchart LR
  S1["1 Look"] --> S3A["3A Parameters<br/>and X16"]
  S2A["2A Desk test<br/>of the lock"] --> S5{"5 Gate"}
  S3A --> S5
  S5 ==> L["Install the lock"]
  S2B["2B Devices silent<br/>2C laptop"] --> S4["4 Capture CAN"]
  S3B["3B Measure CAN0"] --> S4
  S1 --> S3B
  S4 -.->|later: proof that it obeyed| L
```

- **The lock doesn't wait for CAN.** The short way is 1, 2A, 3A, 5. If time with the technician is short, do 3A first.
- Steps 3 and 4 fit in one visit, if step 2 is closed before. Otherwise only step 3.
- Separate and without the elevator: the [LKDS adapter](LKDS_Lock.md#tracker) is to be priced and ordered, the [operator](../project/Status.md#open-questions) to be asked (Q5, postponed).

## Routes and priority

**Reviewed 2027-01-01.** Three ways to take unit A out of service in a blackout, ranked by how sure we are they work and how little they need.

> [!WARNING]
> **The wired network we already have into the LKDS system** (the [router](Elevator.md#router)) reaches the block's **Ethernet port only**, and that port carries **MQTT data, read-only** — and only if the operator turns MQTT on. It **cannot lock the elevator.** The one documented way to send a lock/unlock command through LKDS is the separate **Modbus adapter `АМБ`**, bought and wired onto the block's CAN bus. So the LKDS route needs an extra device and new wiring: the network alone is not enough. Details: [LKDS_Lock.md](LKDS_Lock.md#does-the-network-we-have-help).

| Priority | Route | How it locks | Extra hardware | New wiring | Confirmed it works | Doc |
| --- | --- | --- | --- | --- | --- | --- |
| **1** | **ESP relay on STEP `X16`** (backup power) | ESP closes a dry contact on `X16`, `F124`=2, `F163`=0 | ESP + one relay | One contact in the STEP cabinet (JP9 05) | Function is in the STEP manual; values from the older manual, to verify | [ESP32_Lock](ESP32_Lock.md) |
| 2 | **Direct contact on `X16`** (no ESP) | Transfer-switch contact closes `X16` through an isolated relay | One relay | Same `X16`, plus a free contact at the transfer switch | Same as route 1 | [Relay_Lock](Relay_Lock.md) |
| 3 | **LKDS Modbus adapter** | HA or ESP writes block/unblock over Modbus | `АМБ` adapter, bought from LKDS | Onto the block's live CAN bus (`XP5`) | 🔴 Not confirmed for our controller ("significantly limited") | [LKDS_Lock](LKDS_Lock.md) |
| ❌ | ESP sends CAN frames to lock | — | — | — | 🔴 Protocol unknown, can disturb the car and doors | [danger_path](danger_path.md) |

Why this order, against the first guess that LKDS is easiest:

- Routes 1 and 2 use a function the manual describes and need **one dry contact**. Nothing is bought, and there is no work on a live dispatch bus. The relay is the only part that touches the elevator.
- Route 3 is attractive because the network is already there and it needs no work in the STEP cabinet, **but** it still needs the bought adapter, physical work on the live LKDS CAN bus, and the lock command is not confirmed for the AS380S. It ranks below the input route until that is proven on one elevator.
- CAN frames to command the elevator stay ❌ (protocol unknown).

**The ESP's two jobs are separate, and it does both at once.** The ESP **listens** on CAN0 (JP1) only to read the floor and doors, and later to confirm the elevator obeyed. The ESP **locks** through the relay on `X16`, never over CAN. Where the ESP connects, terminal by terminal: [ESP32_Lock.md](ESP32_Lock.md#where-the-esp-connects-unit-a).

### Connection diagrams

> [!TIP]
> Polished rendered version: **[preview_wiring.png](preview_wiring.png)** — open **[wiring_preview.html](wiring_preview.html)** for the interactive page (it also has the marked photos of the [controller](unit-a-controller-marked.jpg) and the [LKDS block](lkds-block-marked.jpg)). The mermaid diagrams below render directly on GitHub.

[![Elevator lock wiring diagrams](preview_wiring.png)](wiring_preview.html)

**Route 1 — ESP relay on X16 (main).** The ESP listens on JP1 and locks through the relay on X16, both at once.

```mermaid
flowchart LR
  SIG["On-generator signal<br/>dry input → GPIO32"] --> ESP["M5Stack ATOM Lite<br/>+ ATOMIC CAN base<br/>5 V USB, generator-fed"]
  ESP -.->|listen only| JP1["STEP JP1<br/>01 GND · 02 CANH0 · 03 CANL0"]
  ESP ==>|relay dry contact GPIO26| X16["STEP JP9-05 = X16<br/>F124=2 · F163=0"]
```

**Route 2 — direct contact (no ESP).**

```mermaid
flowchart LR
  TS["Transfer switch<br/>on generator contact"] ==>|isolated relay| X16["STEP JP9-05 = X16<br/>same input and parameters"]
```

**Route 3 — LKDS Modbus adapter (second option).**

```mermaid
flowchart LR
  CTRL["HA / ESP<br/>blackout logic"] ==>|Modbus TCP via router| AMB["АМБ adapter<br/>buy + wire to XP5"]
  AMB ==>|CAN| BLK["LKDS block<br/>installed"]
  BLK ==>|RS232 XP2/DB9| STEP["STEP AS380S<br/>reads unit A"]
  BLK -.->|U2 Ethernet MQTT read-only| RO(["cannot lock"])
```

## Safety rules

🔴 An elevator carries people. These rules apply to every route and every step.

1. **Listen only on CAN.** The discovery config uses `mode: LISTENONLY`. Any device is first [proven silent on the bench](Step2_Prepare.md#part-b-prove-that-our-devices-are-silent). The CAN0 bus carries the car commands, hall calls and door signals. A wrong frame or a disturbed bus can stop the elevator (fault 08) or make it act. We never command the elevator over CAN.
2. **Only a qualified elevator technician opens the cabinet and connects the wires**, with the elevator out of service and the consent of its owner.
3. **CAN0 is JP1: 02 = CANH0, 03 = CANL0, 01 = GND.** For unit A the photo and manual V2.0 agree, see [Our units](Elevator.md#our-units). Unit A only: nothing is connected to unit B. The cover has no signal names. 🔴 JP4, a few centimetres to the right, is the 110 V AC safety circuit. Use only manual V2.0 for wiring: in the paper manual V1.00, JP1 is the 110 V circuit, and on other AS380 boards JP4 is CAN. The technician checks JP1 with **their own rated meter** before connecting: a few volts DC to GND, no 110 V. Our FNIRSI has no CAT rating, so it is not for this check.
4. **Never connect the 24 V wire (TXV+) to the ESP, the CAN module or the USB adapter.** It is in the same 4-wire cable.
5. **No 120 Ω resistor on our device.** The bus already has its two.
6. **Never unplug the CAN connector of a running elevator.**
7. Never unplug, restart or reset the LKDS block: it is wired to the module that switches the elevator's contactor.
8. Our devices never use the inspection input, the power supply or the safety circuit to stop the elevator, see [the ESP design](ESP32_Lock.md#out-of-service-on-generator-power).
9. The FNIRSI touches only our three wires from JP1 01, 02 and 03, see [how to use it](Step3_Measure.md#using-the-fnirsi). Its signal generator is never connected to the elevator.
10. Never touch the safety circuit, door locks, brake or inspection inputs, or the orange cable of unit B (probably the fire alarm).

## What exists

| What | Finding |
| --- | --- |
| STEP CAN protocol | Not published. Bit rate, IDs and data are not in any manual found. They have to be captured |
| Local captures (`<elevator_files_path>`, 2026-11-01) | IP traffic of one device, not CAN frames. It looks encrypted: no readable content. The addresses are `elevator_net_*` in the gitignored `docs/private/secrets.yaml` |
| Saved LKDS documents (`<elevator_files_path>\OBb`) | Documentation of the LKDS "Обь" dispatch system, with open MQTT and Modbus interfaces |
| `my_proj/lift.yaml` | An empty base config called `lift`, older. Not changed |

### The LKDS lift block already reads the controller

LKDS makes a lift block for this controller: version "iAStar", for iAStar and AS380. It reads the controller over **RS232**, not CAN. It can pass on the floor, doors, direction, mode, load and error code by MQTT or Modbus. Through Modbus it also accepts calls, if the elevator controller supports them.

**Confirmed 2026-12-31:** an LKDS lift block 7.2 "iAStar" is installed, connected to Ethernet, and shows no fault on its link to the elevator controller. See [the block](Elevator.md#lkds-обь-lift-block-7x). If its operator turns on MQTT, Home Assistant gets the status without touching the elevator bus.

Not confirmed: that it is the device in the captures (`elevator_net_device_ip`), and its firmware version. It reads unit A, [confirmed by the cable](Elevator.md#unit-a-in-detail).

⚠️ LKDS devices have their own CAN bus, at 125 kbit/s with 9 to 24 V on it. It is a different bus from the STEP one. Its bit rate says nothing about the STEP bus.

## Ways to get the data

For monitoring (floor, doors, faults), separate from the lock.

| # | Way | For | Against |
| --- | --- | --- | --- |
| A | MQTT from the LKDS block | Documented, no wiring in the cabinet, the block is already there | Needs its operator to turn MQTT on, and firmware that has it |
| B | Listen to STEP CAN0 | Independent, all car and hall traffic | Protocol unknown, has to be decoded. Wiring in the cabinet |
| C | RS485 port of the AS380S for monitoring (JP3 `485A+`/`485B-`, **empty on unit A** — a free port to tap, reconfirmed by photo 2027-01-01) | Meant for monitoring, separate from the control bus | **Monitoring only — not a control or lock path.** Protocol not published, depends on the board version |
| D | CAN1 with parameter `F77` = 1, "remote intelligent diagnostics" | The controller sends data by itself, meant for remote monitoring | What it sends is not described. A changed setting in the controller. On unit A CAN1 is in use, probably by another elevator, and the effect on it is unknown |
| E | LKDS adapter ModBUS TCP/RTU on the CAN bus of the block. Also **blocks and unblocks calls**: this is [route 3](LKDS_Lock.md) | Documented. Ethernet, no work in the STEP cabinet, can shed several elevators from one place | The adapter has to be bought. 🔴 Block/unblock not confirmed for our controller. Work on the live dispatch bus |

🔴 `F77` is only an idea to ask the technician or STEP about. Nobody changes it for a test.

Suggestion: A first. Keep B (the [CAN listen device](ESP32_Lock.md#can-listen-and-discovery)) for what A cannot give, or if the operator refuses.

> [!IMPORTANT]
> **RS485 cannot control or lock the elevator, so it does not replace CAN for control.** On the AS380S both the RS485 port (JP3) and the CAN buses are **monitoring / read** interfaces for us — CAN (Way B) is a listen-only tap for floor and doors, and RS485 (Way C) is a status port whose protocol is unpublished. RS485 could at most be an *alternative to CAN for reading status*, nothing more. The lock stays the `X16` dry contact ([route 1](ESP32_Lock.md)); transmitting commands on the STEP CAN was ruled out as unsafe. That JP3 is empty is convenient for a future monitoring tap, but it does not make RS485 a control path. Whether the port accepts any command at all is part of gap #19 — to confirm with STEP.

## Decisions

| # | Question | Suggestion | Answer |
| --- | --- | --- | --- |
| 1 | Discovery hardware | ATOM Lite and ATOMIC CANBus Base: isolated, no terminator | Chosen by the user, 2026-12-31 |
| 2 | Final chip: C6 or C3 | C6. The C3 needs a software fix in ESP-IDF to stay silent in listen-only mode, the C6 is not on that list | Open |
| 3 | Final CAN module: SN65HVD230 | An isolated one instead. The SN65HVD230 has no isolation, survives only -4 to 16 V on the bus (the cable carries 24 V), and its boards usually have a 120 Ω resistor that would have to come off | Chosen by the user, 2026-12-31. To discuss |
| 4 | Which controller | Unit A | Unit A. Unit B is in another room. The user, 2026-12-31 |
| 5 | The device restarts every 15 minutes without Home Assistant, gap 9, closed | Set `reboot_timeout: 0s` for `api` and `wifi` | Yes, the user, 2027-01-01. ✅ Changed 2027-01-01 |
| 6 | Measuring tool | FNIRSI 2C53T | For debugging only, not part of the device. The user, 2027-01-01 |
| 7 | Ask the LKDS operator about firmware, MQTT and cell 88 | Before the visit | Postponed. The user, 2027-01-01 |
| 8 | Purpose of the finished device | | Out of service on generator power, normal service when the grid is back. The user, 2027-01-01 |
| 9 | How: backup power input `X16`, worked by the transfer switch, the ESP only watches | Yes | Kept as the alternative ([route 2](Relay_Lock.md)). **The ESP controls it.** The user, 2027-01-01 |
| 10 | Which elevators | | The extra ones. Another one stays for firefighters and evacuation. The user, 2027-01-01 |
| 11 | If the ESP fails: normal service, or out of service | Normal service | Normal service. Home Assistant shows the failure to the manager. The user, 2027-01-01 |
| 12 | Which elevator first | Unit A | Unit A. B only for reference, to learn about the controller and its CAN terminals. The user, 2027-01-01 |
| 13 | Also build the LKDS route as a second option | Yes | Yes (user, 2027-01-01). The STEP `X16` input stays the first choice. [LKDS_Lock](LKDS_Lock.md) |
| 14 | Buy one LKDS `АМБ` Modbus adapter for a bench test | Yes | Yes (user, 2027-01-01). To price and order from LKDS |

Open questions for the user are Q5, Q16 and Q17 in the [project status](../project/Status.md#open-questions).

## Tracker

| # | Step | Status | Date |
| --- | --- | --- | --- |
| 1 | Collect manuals and facts | ✅ | 2026-12-31 |
| 2 | Write the listen-only config | ✅ Valid | 2026-12-31 |
| 3 | Compile | ✅ Compiles | 2026-12-31 |
| 4 | Answer Q4 to Q6 | ⏳ Q4 and Q6 answered, Q5 postponed | 2027-01-01 |
| 4a | [ESP lock](ESP32_Lock.md#out-of-service-on-generator-power): answer Q16, then check `X16` and the parameters at the visit | 📝 | |
| 4b | [ESP lock](ESP32_Lock.md) firmware: written, compiles, logic tested | ✅ | 2027-01-01 |
| 4c | [Desk test with the ATOM](ESP32_Lock.md#desk-test-with-the-atom) | 📝 | |
| 4d | [LKDS lock route](LKDS_Lock.md): approved as the 2nd route (Q21), adapter approved to buy (Q22). Next: price and order the `АМБ`, then bench-test block/unblock | ⏳ | 2027-01-01 |
| 5 | [Step 2](Step2_Prepare.md), part B: prove that ATOM and adapter are silent. [Sender](../../my_proj/examples_dummy/can-bench-sender.yaml) written. Next session: bring the ATOM | 📝 | |
| 5a | [Step 1](Step1_Look.md): look, photos, network by cable | ⏳ `X16` and the terminal table answered from the photo and the manual | 2027-01-01 |
| 5b | [Step 3](Step3_Measure.md): parameters, measure CAN0 with the technician | 📝 | |
| 6 | Connect to CAN0 (technician) | 📝 | |
| 7 | Find the bit rate: with the oscilloscope in step 5b, then confirm with the ATOM | 📝 | |
| 8 | [Step 4](CAN_Dump_Plan.md): capture with markers, decode floor, direction, doors, calls | 📝 Commands corrected 2027-01-01. Log commands tested on a virtual bus, the adapter not | |
| 8a | [Step 5](Step5_Ready.md): gate before the lock is installed | 📝 | |
| 9 | Sensors for Home Assistant | 📝 | |
| 10 | Final device | 📝 | |
| 11 | Decoding table and draft sensors for the [LKDS MQTT data](LKDS_MQTT.md) | ✅ Templates tested with the LKDS examples, not in Home Assistant | 2026-12-31 |
| 12 | Operator turns on MQTT, first real data | 📝 | |

## LKDS manual, read 2026-12-31

Over a VPN, public pages only. Copies in `<elevator_files_path>\LKDS_site`.

| Question | Answer |
| --- | --- |
| Which port is DB1 | The one LKDS uses, also in the connection drawing `LB7_connect.pdf`, page 7: version -48, AS380, `DB1`, [settled](Elevator.md#unit-a-in-detail) |
| Does losing the network stop the elevator | Off by default, our setting to be confirmed, [details](Elevator.md#lkds-обь-lift-block-7x) |
| How to turn MQTT on | [LKDS_MQTT.md](LKDS_MQTT.md). The operator needs `ConfigLBPro` and the key |
| Firmware | 7.3.6 exists for our version |
| Is the captured traffic LKDS | Yes, most likely: the port of the device is the default data port of LKDS programs. But the capture tool normally shows the traffic of its own PC, so the device may be a PC with an LKDS program instead of the block |
| Wiring of the interface cable | `ЛНГС.465213.060.610-08`, a crossed 3-wire serial cable, [details](Elevator.md#unit-a-in-detail) |
| Network requirements | The page is empty |
| Calls over MQTT | Not described. The MQTT document (rev. 0.4, 2024-05-30) lists only data that the block sends. Calls are possible with the Modbus adapters |

## Tests

| What | How | Result |
| --- | --- | --- |
| Discovery config | `esphome config`, 2026.11.2 | ✅ Valid, 2026-12-31 |
| Discovery firmware | `esphome compile`, ESP-IDF 5.5.6 | ✅ Compiles, flash 47 %, RAM 25 %, 2026-12-31. The listen-only fix is on in the build |
| Lock: config and firmware | `esphome config` and `compile`, 2026.11.2 | ✅ Flash 48 %, RAM 26 %, 2027-01-01 |
| Lock: logic | [elevator-lock-test.yaml](../../my_proj/examples_dummy/elevator-lock-test.yaml) as a Linux program, four parts, real delays: short pulse, generator, grid back after 57 and 63 s, grid lost again, manual modes, start while on the generator | ✅ All passed, 2027-01-01. A wrong version with 40 s was detected. The first run found a bug, fixed: a start while on the generator did not lock |
| Lock: alerts for Home Assistant | Only read as YAML | **Not tested** in Home Assistant |
| Discovery firmware with `reboot_timeout: 0s` | `esphome config` and `compile`, 2026.11.2 | ✅ Flash 47 %, RAM 25 %, 2027-01-01 |
| Log and marker commands of step 4 | Virtual CAN bus in kali, one 11-bit and one 29-bit frame | ✅ Both recorded, 2027-01-01. An error filter of `0~0` was found to drop all data, corrected |
| [Bench sender](../../my_proj/examples_dummy/can-bench-sender.yaml), desk only | `esphome compile`, 2026.11.2 | ✅ Compiles, 2027-01-01. **Not tested** on the board |
| USB adapter: attach to kali, listen-only, silence | | **Not tested** |
| LKDS route | | **Not tested** — no adapter yet |
| On the board, on a CAN bus, on the elevator | | **Not tested** |

## Gaps

Sorted by importance 2027-01-01. Answered gaps are removed, so numbers can be missing. Closed 2027-01-01: 9 (restart without Home Assistant, config changed) and 32 (terminal table, now in [Elevator.md](Elevator.md#inputs-and-outputs-jp6-to-jp10)).

### First: needed for the lock

| # | What we don't know | Blocks | How to find out | Step |
| --- | --- | --- | --- | --- |
| 36 | Is JP10 `07` (input common) joined to `06` (24 V) or `08` (0 V) | 🔴 The lock: where the second wire of the relay goes | Photo in step 1, voltage in step 3 A4. [Facts](Elevator.md#input-common) | 1, 3 |
| 23 | Is `X16` free on unit A, and the present values of `F09`, `F26`, `F124`, `F163` | 🔴 The lock | **Photo read again 2027-01-01: no wire in JP9 05.** The earlier "likely used" was wrong. Technician confirms and reads the values | 1, 3 |
| 24 | Does `F124` = 2 work on the AS380S as in the older manual, and does the car finish its car calls first | 🔴 The lock | V2.0 itself lists "2 = backup power supply" in table 4.3, which fits. Technician, then the test by hand (step 5) | 3 |
| 25 | Is there an automatic transfer switch, and does it have a free contact "on generator" | The signal | Label, its manual, the electrician | 1 |
| 26 | Generator power, and can it carry one trip of the elevator | 🔴 Releasing people | Nameplates of generator and motor | 1 |
| 27 | Which elevator stays for firefighters and evacuation, and is it linked to unit A over CAN1 | 🔴 Blocking the wrong one. How a linked pair behaves when one is out of service | Maintenance company, light `CAN1`, `F23` | 1, 3 |

### Second: needed for CAN

| # | What we don't know | Blocks | How to find out | Step |
| --- | --- | --- | --- | --- |
| 33 | Is the `UTC-T01` really silent in listen-only | 🔴 Using it on the live bus | Tests B3 and B4 of step 2 | 2 |
| 5 | That our ATOM stays silent while it starts, restarts and is flashed | 🔴 Connecting | Tests B1 and B5 of step 2 | 2 |
| 2 | Bit rate of CAN0. Not in the manuals, not found on the internet | Capture | Oscilloscope, step 3 B7 | 3 |
| 4 | Which wire is really CANH: the manuals give different colours, and on unit A 01 and 03 of JP1 are both blue | Connecting | Terminal number, then the oscilloscope | 1, 3 |
| 35 | Which firmware for the `UTC-T01`. Order decided 2027-01-01: factory PCAN, then candleLight | Capture | [Comparison](CAN_Dump_Plan.md#usb-can-adapter-firmware), then tests B3 and B4 | 2 |
| 3 | 11-bit or 29-bit IDs, meaning of the data | Sensors from CAN | Capture with markers, step 4 | 4 |
| 10 | Can the USB log keep up. Our estimate: at 115200 baud about 150 frames per second, a busy bus can have more | Complete captures | `CAN frames missed`, and the traffic seen on the oscilloscope | 4 |
| 34 | Does the `UTC-T01` receive 29-bit IDs. The datasheet says CAN 2.0A, but its chip (STM32F072) can do both | ID width with the adapter | Test B6 of step 2 | 2 |
| 14 | Values of `F10`, `F11`, `F35`, `F44`, `F77` | Floor numbers in the data | Technician reads them | 3 |
| 15 | Does `F187` = 2 show the CAN fault counter on the AS380S too | Proof that our device does no harm | Technician reads it, before and after | 3 |
| 12 | What is on CAN1 (JP2) of unit A: another elevator, maybe unit B | Way D, and understanding calls of a pair | Light `CAN1`, `F23`, `F181` | 1, 3 |
| 11 | Wi-Fi, internet and a socket at the cabinet | Way of capturing | Step 1 | 1 |

### Third: good to know, other routes

| # | What we don't know | Blocks | How to find out | Step |
| --- | --- | --- | --- | --- |
| 6 | Cell 88 of the LKDS block: does it switch the elevator off when the network is lost | 🔴 Any work on the router or its cables | Operator (Q5), postponed | Operator |
| 7 | Firmware version of the LKDS block, and if the operator turns on MQTT | Way A, the easiest one | Operator (Q5), postponed | Operator |
| 8 | Is the device at `elevator_net_device_ip` the LKDS block. Which computer ran the captures of 2026-11-01 | Network part | Step 1. The user, for the computer | 1 |
| 13 | Which elevator is unit A | Name in Home Assistant | Step 1 | 1 |
| 16 | Wiring diagram. Purpose of `KMZ` and `KAY`, colour of the `KAP` light, what the black adapter feeds | Nothing | Step 1 | 1 |
| 17 | Router: which port is WAN, where the four cables go, DHCP list | Network part | Step 1 | 1 |
| 18 | How the LKDS error fields map to STEP fault codes, and which fields our block fills in | Fault sensor | First real MQTT data | Later |
| 19 | Protocol of the RS485 port, what `F77` = 1 sends, and whether it accepts any command (not just monitoring) | Ways C and D; rules out RS485 as a control path | Ask STEP or the technician | Ask STEP |
| 20 | Board name (V2.0 shows `AS.T029`) | Nothing, the terminals match V2.0 | Only if the technician opens the cover | — |
| 21 | Is there a 120 Ω resistor on the user's SN65HVD230 board | Final device | Multimeter, at home | 2 |
| 28 | Is there emergency levelling with a battery | What happens before the generator starts | Technician. The photo suggests no: `X16` and `Y12` have no wires | 1, 3 |
| 29 | Which other elevators are to be disabled after unit A | Number of devices | The user, later | Later |
| 30 | Has the elevator really obeyed | Trust in the function | An output of the controller, or the status from the LKDS block or CAN. Later | 4 |
| 31 | The whole LKDS lock route: does the controller obey block/unblock, does the adapter need the block's key, price | The second route | [LKDS_Lock.md](LKDS_Lock.md#gaps), test with the adapter | Adapter |
