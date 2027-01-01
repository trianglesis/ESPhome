# Elevator: shared plan

**Status 2027-01-01: main goal is to take the extra elevators out of service on generator power. Three routes, ranked below. Route 1 (ESP) firmware written and logic tested, not flashed. Route 3 (LKDS) approved, adapter to be bought. Nothing is connected to the elevator yet.**

This is the cross-route plan: the route ranking, safety, the visit, measurement, decisions, tracker, tests and gaps. Each path has its own doc, and the facts are in [Elevator.md](Elevator.md).

| Doc | What |
| --- | --- |
| [Elevator.md](Elevator.md) | Main hub and the facts inventory (terminals, voltages, LKDS data, sources) |
| **Elevator_Plan.md** (this) | Shared plan: routes, safety, visit, measurement, decisions, tracker, gaps |
| [ESP32_Lock.md](ESP32_Lock.md) | **Route 1**: ESP relay on `X16`, plus CAN listen/discovery |
| [Relay_Lock.md](Relay_Lock.md) | **Route 2**: direct transfer-switch contact on `X16`, no ESP |
| [LKDS_Lock.md](LKDS_Lock.md) | **Route 3**: lock by block/unblock over the LKDS Modbus adapter |
| [LKDS_MQTT.md](LKDS_MQTT.md) | LKDS MQTT data fields and draft sensors |
| [CAN_Dump_Plan.md](CAN_Dump_Plan.md) | **Optional method**: full CAN protocol dump with the USB-CAN adapter + kali (steps 7–8, deeper) |

Pins of the ESP boards are in the [tech inventory](../ESPHome-tech.md).

## Goal

User, 2026-12-31: a controller for the elevator, an ESP device with CAN. First a discovery and proof-of-concept device: M5Stack ATOM Lite with the ATOMIC CANBus Base. When it proves itself, the final device: ESP32-C6 or C3 with an SN65HVD230 CAN module. The elevator controller is a STEP AS380S.

**Purpose of the finished device**, user, 2027-01-01: control the "maintenance lock" of the elevator in a blackout. While the building runs on the generator, the elevator ignores calls, so that it doesn't overload the generator. As soon as the grid is back, it takes calls again. The generator feeds only a few elevators; another elevator stays for firefighters and evacuation (🔴 our device is never connected to that one).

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

### Before setup: multimeter and scope checks

With the FNIRSI (limits and settings: [Using the FNIRSI](#using-the-fnirsi)). 🔴 The FNIRSI has no CAT rating: the technician uses their own rated meter for anything that may carry 110 V or mains. Our device touches only JP1 01/02/03 and our own relay wires.

| # | Check | Where | Power | Expect |
| --- | --- | --- | --- | --- |
| 1 | Bus resistance | JP1 02–03 | 🔴 off | ~60 Ω (two 120 Ω terminators) |
| 2 | No mains on our terminals | JP1 01/02/03, `X16` | technician's meter | a few V DC only, no 110 V |
| 3 | Bus at rest | JP1 02/03 to 01 | on, out of service | ~2.5 V each |
| 4 | CANH vs CANL during traffic | JP1 02/03 | on | 02 rises, 03 falls during a bit |
| 5 | Bit rate | JP1, scope | on | shortest pulse width → [table](#bit-rate-from-the-shortest-pulse) |
| 6 | ESP stays silent | our ATOM, on the bench | — | no pulse on start, restart or flash ([silence test](#at-home-before-the-visit)) |
| 7 | SN65HVD230 resistor | the module, off the bus | — | ~120 Ω means its resistor must come off |
| 8 | Relay contact is dry | our relay, before wiring | — | isolated: no continuity to the ESP ground or supply |

These feed the detailed steps in [Next visit part 2](#part-2-measure-can0-with-the-technician) and the [desk test](ESP32_Lock.md#desk-test-with-the-atom).

### TODO, across all routes

The full trackers are in each doc; this is the short path.

| # | Do | Route | Where |
| --- | --- | --- | --- |
| 1 | Desk-test the ESP lock logic on the ATOM (no elevator) | 1 | [desk test](ESP32_Lock.md#desk-test-with-the-atom) |
| 2 | Set `reboot_timeout: 0s`, re-flash | 1 | decision 5 |
| 3 | Visit part 1: photos, is `X16` free, transfer switch, network | 1/2/3 | [part 1](#part-1-look-photos-network) |
| 4 | Visit part 2 with the technician: read `F124`/`F163`/`F09`/`F26`, measure CAN0 | 1 | [part 2](#part-2-measure-can0-with-the-technician) |
| 5 | ✅ Owner approved the LKDS route and buying the adapter (Q21, Q22, 2027-01-01) | 3 | [LKDS_Lock](LKDS_Lock.md) |
| 6 | Price and order one `АМБ` adapter, then bench-test block/unblock on one elevator | 3 | [LKDS_Lock](LKDS_Lock.md#tracker) |
| 7 | Ask the LKDS operator: cell 88, firmware, MQTT (Q5, postponed) | 3 and monitoring | [status](../project/Status.md) |

## Safety rules

🔴 An elevator carries people. These rules apply to every route and every step.

1. **Listen only on CAN.** The discovery config uses `mode: LISTENONLY`. The CAN0 bus carries the car commands, hall calls and door signals. A wrong frame or a disturbed bus can stop the elevator (fault 08) or make it act. We never command the elevator over CAN.
2. **Only a qualified elevator technician opens the cabinet and connects the wires**, with the elevator out of service and the consent of its owner.
3. **CAN0 is JP1: 02 = CANH0, 03 = CANL0, 01 = GND.** For unit A the photo and manual V2.0 agree, see [Our units](Elevator.md#our-units). Unit A only: nothing is connected to unit B. The cover has no signal names. 🔴 JP4, a few centimetres to the right, is the 110 V AC safety circuit. Use only manual V2.0 for wiring: in the paper manual V1.00, JP1 is the 110 V circuit, and on other AS380 boards JP4 is CAN. The technician checks JP1 with **their own rated meter** before connecting: a few volts DC to GND, no 110 V. Our FNIRSI has no CAT rating, so it is not for this check.
4. **Never connect the 24 V wire (TXV+) to the ESP or the CAN module.** It is in the same 4-wire cable.
5. **No 120 Ω resistor on our device.** The bus already has its two.
6. **Never unplug the CAN connector of a running elevator.**
7. Never unplug, restart or reset the LKDS block: it is wired to the module that switches the elevator's contactor.
8. Our devices never use the inspection input, the power supply or the safety circuit to stop the elevator, see [the ESP design](ESP32_Lock.md#out-of-service-on-generator-power).
9. The FNIRSI touches only our three wires from JP1 01, 02 and 03, see [how to use it](#using-the-fnirsi). Its signal generator is never connected to the elevator.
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
| 5 | The device restarts every 15 minutes without Home Assistant, see [gap 9](#gaps) | Set `reboot_timeout: 0s` for `api` and `wifi` | Yes, next time. The user, 2027-01-01. Not changed yet |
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
| 5 | Bench test with a second CAN device | 📝 | |
| 5a | [Next visit](#next-visit), part 1: look, photos, network by cable | 📝 | |
| 5b | [Next visit](#next-visit), part 2: measure CAN0 with the technician | 📝 | |
| 6 | Connect to CAN0 (technician) | 📝 | |
| 7 | Find the bit rate: with the oscilloscope in step 5b, then confirm with the ATOM | 📝 | |
| 8 | Capture with markers, decode floor, direction, doors, calls | 📝 | |
| 8a | Optional, deeper: full protocol dump with the USB-CAN adapter + kali, ending in a validated DBC — [CAN_Dump_Plan.md](CAN_Dump_Plan.md) | 📝 | |
| 9 | Sensors for Home Assistant | 📝 | |
| 10 | Final device | 📝 | |
| 11 | Decoding table and draft sensors for the [LKDS MQTT data](LKDS_MQTT.md) | ✅ Templates tested with the LKDS examples, not in Home Assistant | 2026-12-31 |
| 12 | Operator turns on MQTT, first real data | 📝 | |

## Next visit

Part 1 is only looking and needs no technician, as long as nothing in the cabinet is touched. Part 2 is done only with the technician. If there is no technician, do part 1 and stop.

### 1. Requirements

| # | Requirement | Status |
| --- | --- | --- |
| 1 | Consent of the owner and the maintenance company (Q6) | ✅ The user, 2027-01-01 |
| 2 | Technician present, with their own rated meter (CAT III) | 📝 Needed for part 2 |
| 3 | The operator has answered: cell 88, firmware, MQTT (Q5) | Postponed 2027-01-01. 🔴 Until then no cable of the router or the LKDS block is unplugged |
| 4 | FNIRSI charged, both probes tested at 10X, [bench test](#at-home-before-the-visit) done | 📝 |
| 5 | Laptop with network cable, admin password of the router, `my_proj/secrets.yaml` at hand | 📝 |
| 6 | Three wires for JP1: H and L as a twisted pair, G, in different colours, shorter than 3 m, with an insulated 3-pole connector at the free end | 📝 |

### 2. Files

None to copy for this visit. The ATOM is connected only in [Going live](ESP32_Lock.md#going-live-connect-to-can0).

### 3. Steps

#### At home, before the visit

| # | Name | Where | What to do |
| --- | --- | --- | --- |
| 1 | `reboot_timeout: 0s` | [elevator-esp32-can.yaml](../../my_proj/elevator-esp32-can.yaml) | Ask Claude to add it (decision 5), then flash the ATOM |
| 2 | Baseline correction | FNIRSI, oscilloscope | Unplug both probes, hold `AUTO`, wait until it is finished |
| 3 | Probe test | FNIRSI | 10X on both probes and both channels, DC coupling. Measure a known voltage, such as a battery |
| 4 | 🔴 Silence test of the ATOM | ATOM with CAN base alone, 120 Ω between `H` and `L` on the desk | CH1 to `H`, CH2 to `L`, clips to `G`, trigger `Normal`. Switch it on, restart it, flash it. There must be **no** pulse at any moment. A pulse: the ATOM doesn't go near the elevator. Remove the resistor afterwards |
| 5 | SN65HVD230 board | Multimeter, ohms, board not connected | Between CANH and CANL. About 120 Ω: it has a resistor that has to come off |
| 6 | Listening test | Two other CAN devices that talk to each other, ATOM as the third | `CAN frames` grows, the frames in the log are right. Repeat with a wrong `can_bit_rate`: the other two must go on without errors. Needs hardware we may not have yet |

#### Part 1: look, photos, network

| # | Name | Where | What to do |
| --- | --- | --- | --- |
| 1 | Unit | Cabinet | Check that it is unit A: `DB1` has the white cable to the LKDS block. Note which elevator it is |
| 2 | `CAN0`, `CAN1`, `485`, `STATE` | Lights on the controller, if visible | Film 20 seconds. `CAN1` flashes: the parallel bus is in use |
| 3 | `KAP` | Relay, bottom right | Photo of the light: green or orange |
| 4 | `РАБОТА`, `ОТКАЗ`, `СБРОС`, `Wi-Fi`, `1`, `2` | LKDS block | Film 20 seconds. A photo can't show blinking |
| 5 | JP1, JP2 | Controller | Sharp photos from the front: wire colours at 01, 02, 03. Is there a second wire in a terminal |
| 6 | JP9, JP10 | Controller | Sharp photos. Is there a wire in JP9 `05` (`X16`) |
| 6a | Transfer switch of the generator | Electrical room, door closed | Photo of the label and model. Don't open it |
| 6b | Key switch | Base floor, next to the hall buttons | Is there an elevator lock key |
| 6c | Wiring diagram | Cabinet door, machine room | Photograph every page, if there is one |
| 7 | Power supply, black adapter | Cabinet, left and bottom | Photo of the labels, and where the adapter's cables go |
| 8 | Cables | Router and LKDS block | Which port each cable is in, which cable goes to `U2` of the LKDS block |
| 9 | Free network port | Router | Plug in the laptop, not in the WAN port. ⚠️ Don't unplug any cable, don't press `WPS/Reset`. No free LAN port: stop |
| 10 | `ipconfig` | PowerShell | Note the address of the laptop and `Default Gateway` |
| 11 | `ping <elevator_net_device_ip>`, then `arp -a` | PowerShell | Compare the physical address with `elevator_lkds_mac` in `docs/private/secrets.yaml`. The same: it is the LKDS block. Don't write the address in the repo |
| 12 | The `Default Gateway` address | Browser | Log in, save a screenshot of the DHCP client list. Change nothing |
| 13 | Mobile signal, sockets | Room | Is there internet for the laptop, and a socket for the USB power supply |

#### Part 2: measure CAN0, with the technician

| # | Name | Where | What to do |
| --- | --- | --- | --- |
| 1 | `F09`, `F26`, `F124`, `F163`, `F187`, then `F10`, `F11`, `F23`, `F35`, `F44`, `F77`, `F181` | Operator panel of the controller | 🔴 The technician reads and changes nothing. Photo of each value |
| 2 | 🔴 Elevator out of service, power off | Cabinet | Technician. Makes sure it is off with their own meter |
| 3 | JP1 `02` to `03` | Controller | FNIRSI, ohms chosen by hand. About 60 Ω. If not, note the value and stop |
| 4 | Our three wires | JP1 `01`, `02`, `03` | The technician adds them without removing the old ones. The free end goes out of the cabinet, away from JP4 |
| 5 | 🔴 Power on, still out of service | Connector at the free end | The technician checks with their own meter: no 110 V, only a few volts DC |
| 6 | DC volts | Same place, FNIRSI | `02` to `01`, then `03` to `01`. Expected about 2.6 V and 2.4 V. More than 5 V: stop |
| 7 | Oscilloscope | Same place, FNIRSI | See [Using the FNIRSI](#using-the-fnirsi). Save screenshots |
| 8 | Normal service | Cabinet | Technician. No new fault, `CAN0` flashes as before |
| 9 | Screenshots while calling | Connector | At rest, then with a hall call, a car call and a moving car. Shows how busy the bus is |
| 10 | 🔴 End | Cabinet | Power off. The technician removes the wires, or insulates and fixes the free end and agrees that it stays. Then normal service, and `F187` = 2 again if it was used |

**Frame capture (optional, stronger than the ESP USB log):** instead of — or alongside — the ATOM, a laptop with the [UTC-T01 USB-CAN adapter](../ESPHome-tech.md#usb-to-can-adapter-utc-t01) can log CAN0 at full bus load with timestamps (SavvyCAN / python-can), so it needs no Wi-Fi or socket at the cabinet. 🔴 Set its DIP to `0R`, and enable and **verify listen-only** first (gap #33). It reads 11-bit IDs for sure; 29-bit is to confirm (gap #34), so keep the ATOM for ID-width. The laptop analysis environment (SocketCAN + `can-utils`, `python-can`, `wireshark`) is the [`kali-linux` WSL2 distro](../ESPHome-tech.md#can--network-debug-environment-kali-linux-wsl2), which also opens saved LKDS captures for gap #8.

> [!TIP]
> **A step you can choose next time at the control room: the full protocol dump.** For a complete capture-and-decode of CAN0/CAN1 — every ID, floor, direction, doors, calls, faults, lock state, ending in a validated DBC and ESP parsers — follow the dedicated method in **[CAN_Dump_Plan.md](CAN_Dump_Plan.md)**. It needs one bench session at home first (listen-only + 29-bit proof) and reuses the JP1 tap from part 2. This is the deeper version of tracker steps 7–8; the ATOM alone is enough for a first, lighter pass.

**Undo:** the technician removes the three wires. No setting is changed.
**Not to do:** port scans of the LKDS block, a factory reset, a firmware update, a computer on its `Mini USB`, unplugging `DB1`.
**Afterwards:** give Claude the photos, videos, screenshots and values. Private values go to the secrets, the rest to [Elevator](Elevator.md), and the bit rate into the config.

## Using the FNIRSI

Data and limits of the device are in the [tech inventory](../ESPHome-tech.md#measuring-tools). It shows the bit rate, the levels, and which wire is CANH. It can't decode frames: that is the job of the ATOM. It is fast enough for every bit rate below. It keeps only 1000 points per capture, so zoom in on a few bits instead of a whole frame.

| Use it for | Don't use it for |
| --- | --- |
| Resistance of the bus, **power off** | JP4, JP5, contactors, motor, `RZ1`, mains, transformer: no CAT rating |
| DC volts and signals at JP1 01, 02, 03 | Ohms, continuity, diode or capacitance on a live bus: they feed voltage into it |
| The silence test of our own device | Current: a lead in the `mA` or `10A` socket is a short circuit. The red lead goes in the voltage socket |
| | Signal generator on any elevator wire |

### Settings

| Setting | Value |
| --- | --- |
| Power | From its battery. No USB cable |
| Probes | 10X on the probe and on the screen |
| CH1, CH2 | CH1 to CANH (`02`), CH2 to CANL (`03`). **Both** ground clips to GND (`01`) |
| Coupling, scale | DC, 1 V per division |
| Trigger | `Normal`, CH1, rising edge, level about 3 V. For one frame: `Single` |
| Time base | Start with 20 µs per division, then zoom until the shortest pulse is one or two divisions wide |

⚠️ The FNIRSI manual shows a car bus with the ground clip on one of the two signal wires, and AC coupling. Don't do that here: it loads one wire of the bus, and hides the real voltage.

### What to expect

| Measurement | Good | Something else means |
| --- | --- | --- |
| Resistance 02 to 03, power off | About 60 Ω | 120 Ω: one terminator missing. 40 Ω: one too many. Near 0: short circuit |
| Bus at rest | Both lines about 2.5 V | Far from it: wrong terminals. Stop |
| During a bit | CANH goes **up** to about 3.5 V, CANL **down** to about 1.5 V | The other way round: CANH and CANL are swapped |
| Shape | Clean rectangles | Rounded or ringing: termination or long branch. Spikes when the car moves: noise from the drive |

The levels during a bit are the usual ones of high-speed CAN, not from a STEP document. The multimeter shows an average, so with traffic CANH reads a little higher and CANL a little lower.

### Bit rate from the shortest pulse

Measure the width of the shortest pulse, in several screenshots. Bit rate = 1 / width.

| Width | Bit rate | | Width | Bit rate |
| --- | --- | --- | --- | --- |
| 1 µs | 1000 kbit/s | | 10 µs | 100 kbit/s |
| 1.25 µs | 800 kbit/s | | 20 µs | 50 kbit/s |
| 2 µs | 500 kbit/s | | 40 µs | 25 kbit/s |
| 4 µs | 250 kbit/s | | 50 µs | 20 kbit/s |
| 8 µs | 125 kbit/s | | | |

⚠️ The last pulse of a frame, the acknowledge bit, can look longer or higher because several devices send it. Measure inside the frame.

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
| LKDS route | | **Not tested** — no adapter yet |
| On the board, on a CAN bus, on the elevator | | **Not tested** |

## Gaps

Rechecked 2026-12-31 against the manuals, the LKDS documents and the config. Answered gaps are removed, so numbers can be missing. "Blocks" says what can't be done without the answer.

| # | What we don't know | Blocks | How to find out |
| --- | --- | --- | --- |
| 2 | Bit rate of CAN0. Not in the manuals, not found on the internet | Capture | Oscilloscope, [visit part 2](#part-2-measure-can0-with-the-technician) |
| 3 | 11-bit or 29-bit IDs, meaning of the data | Sensors from CAN | Capture with the ATOM and markers |
| 4 | Which wire is really CANH: the manuals give different colours, and on unit A 01 and 03 of JP1 are both blue | Connecting | Terminal number, then the oscilloscope |
| 5 | That our ATOM stays silent while it starts, restarts and is flashed | 🔴 Connecting | Silence test at home |
| 6 | Cell 88 of the LKDS block: does it switch the elevator off when the network is lost | 🔴 Any work on the router or its cables | Operator (Q5), postponed |
| 7 | Firmware version of the LKDS block, and if the operator turns on MQTT | Way A, the easiest one | Operator (Q5), postponed |
| 8 | Is the device at `elevator_net_device_ip` the LKDS block. Which computer ran the captures of 2026-11-01 | Network part | Visit part 1. The user, for the computer |
| 9 | The config restarts the device after 15 minutes without Home Assistant, the default of `api` and `wifi` in ESPHome 2026.11.2. There may be no Wi-Fi at the cabinet | Long captures | Approved, to be changed next time (decision 5) |
| 10 | Can the USB log keep up. Our estimate: at 115200 baud about 150 frames per second, a busy bus can have more | Complete captures | `CAN frames missed`, and the traffic seen on the oscilloscope |
| 11 | Wi-Fi, internet and a socket at the cabinet | Way of capturing | Visit part 1 |
| 12 | What is on CAN1 (JP2) of unit A: another elevator, maybe unit B | Way D, and understanding calls of a pair | Light `CAN1`, `F23`, `F181` |
| 13 | Which elevator is unit A | Name in Home Assistant | Visit part 1 |
| 14 | Values of `F10`, `F11`, `F35`, `F44`, `F77` | Floor numbers in the data | Technician reads them |
| 15 | Does `F187` = 2 show the CAN fault counter on the AS380S too | Proof that our device does no harm | Technician reads it, before and after |
| 16 | Wiring diagram. Purpose of `KMZ` and `KAY`, colour of the `KAP` light, what the black adapter feeds | Nothing | Visit part 1 |
| 17 | Router: which port is WAN, where the four cables go, DHCP list | Network part | Visit part 1 |
| 18 | How the LKDS error fields map to STEP fault codes, and which fields our block fills in | Fault sensor | First real MQTT data |
| 19 | Protocol of the RS485 port, what `F77` = 1 sends, and whether it accepts any command (not just monitoring) | Ways C and D; rules out RS485 as a control path | Ask STEP or the technician |
| 20 | Board name (V2.0 shows `AS.T029`) | Nothing, the terminals match V2.0 | Only if the technician opens the cover |
| 21 | Is there a 120 Ω resistor on the user's SN65HVD230 board | Final device | Multimeter, at home |
| 23 | Is `X16` free on unit A, and the present values of `F09`, `F26`, `F124`, `F163` | 🔴 The lock | The [2027-01-01 photo](wiring_preview.html) shows JP9 densely wired, so pin 05 is likely used — technician confirms pin 05 and reads the values |
| 24 | Does `F124` = 2 work on the AS380S as in the older manual, and does the car finish its car calls first | 🔴 The lock | Technician or STEP, then the test |
| 25 | Is there an automatic transfer switch, and does it have a free contact "on generator" | The signal | Label, its manual, the electrician |
| 26 | Generator power, and can it carry one trip of the elevator | 🔴 Releasing people | Nameplates of generator and motor |
| 27 | Which elevator stays for firefighters and evacuation, and is it linked to unit A over CAN1 | 🔴 Blocking the wrong one. How a linked pair behaves when one is out of service | Maintenance company, light `CAN1`, `F23` |
| 28 | Is there emergency levelling with a battery | What happens before the generator starts | Technician |
| 29 | Which other elevators are to be disabled after unit A | Number of devices | The user, later |
| 30 | Has the elevator really obeyed | Trust in the function | An output of the controller, or the status from the LKDS block or CAN. Later |
| 31 | The whole LKDS lock route: does the controller obey block/unblock, does the adapter need the block's key, price | The second route | [LKDS_Lock.md](LKDS_Lock.md#gaps), test with the adapter |
| 32 | Full V2.0 digital I/O map of `JP6`–`JP9` (X inputs / Y outputs) beyond CAN0/CAN1/RS485 and the known `X0`/`X1`/`X15`/`X16`, and what `JP6`, `JP7`, `JP10` carry on unit A | A complete terminal reference; knowing which terminals are safe to probe with the FNIRSI | V2.0 table 4.2 (manual in `elevator_docs_path`), or the technician reads them / opens the cover |
| 33 | Does the `UTC-T01` USB-CAN adapter have a true listen-only / silent mode | 🔴 Using it on the live elevator bus safely | Bench test: open in listen-only, confirm it never ACKs or sends error frames. If unsure, use the ESP32 `esp32_can` `LISTENONLY` |
| 34 | Does the `UTC-T01` receive 29-bit extended IDs (datasheet says CAN 2.0A / 11-bit only) | ID-width discovery with the adapter | Bench test against a 29-bit source; otherwise use the ESP32 TWAI, which does both |
| 35 | Which `UTC-T01` firmware mode gives reliable listen-only capture in kali SocketCAN — SLCAN (`slcan.ko`), stock PCAN (`peak_usb`) or candlelight (`gs_usb`) | Choosing the capture tool for the [full dump](CAN_Dump_Plan.md) | Bench: try SLCAN first, confirm silent capture (ties to gap #33) |
