# Elevator: main doc and facts

The **main hub** for the elevator project: it links each route, and it holds the one place for facts (terminals, voltages, LKDS data, sources). Plans, steps and open items live in the linked docs. Stable facts only here; decisions, steps and what is still to confirm are in the [shared plan](Elevator_Plan.md).

## Documents and routes by priority

The goal is to take the extra elevators out of service on generator power. Three routes, in priority order (full comparison and why: [Elevator_Plan.md](Elevator_Plan.md#routes-and-priority)).

| Priority | Path | Doc | In short |
| --- | --- | --- | --- |
| **1** | ESP lock on `X16` | [ESP32_Lock.md](ESP32_Lock.md) | ESP closes a dry contact on the backup-power input; also listens on CAN. **Main route** |
| 2 | Direct contact on `X16` | [Relay_Lock.md](Relay_Lock.md) | Transfer-switch contact on the same input, no ESP. Fallback |
| 3 | LKDS Modbus adapter | [LKDS_Lock.md](LKDS_Lock.md) | Block/unblock calls through the LKDS block. Approved, adapter to buy |
| — | Shared plan | [Elevator_Plan.md](Elevator_Plan.md) | **Start here**: roadmap in five steps, route ranking, safety, decisions, tracker, gaps |
| — | Steps | [1 Look](Step1_Look.md), [2 Prepare](Step2_Prepare.md), [3 Measure](Step3_Measure.md), [4 Capture](CAN_Dump_Plan.md), [5 Ready](Step5_Ready.md) | Tools, where to begin, when to stop |
| — | Facts | this page | Terminals, voltages, LKDS block, router, sources |
| — | LKDS MQTT | [LKDS_MQTT.md](LKDS_MQTT.md) | MQTT data fields and draft sensors |
| — | LKDS software | [software.md](software.md) | LKDS PC tools, the `АМБ` Modbus adapter and its config utility |
| — | Wiring preview | [wiring_preview.html](wiring_preview.html) | Diagrams and the marked photos of the controller and the block |
| ❌ | Danger reference | [danger_path.md](danger_path.md) | Why transmitting on the STEP CAN is ruled out, and the listen-only capture taps. **NOT the plan** |

## System overview

What is installed today (only existing links; the planned ESP and Modbus adapter are in the [shared plan](Elevator_Plan.md#routes-and-priority)).

```mermaid
flowchart LR
  STEP["STEP AS380S<br/>unit A · UFC/iAStar"] -- "DB1 ↔ XP2 · RS232" --> LKDS["LKDS block 7.2<br/>ЛНГС.465213.270-48"]
  STEP --- BUS["JP1 CAN0 car/hall<br/>JP2 CAN1 group"]
  LKDS -- "U2 Ethernet" --> RTR["router"]
  LKDS --- LCAN["XP5 · own CAN 125k<br/>intercom, modules"]
  RTR -. "MQTT, if enabled" .-> HA["Home Assistant"]
```

A marked photo of unit A's terminals is in [wiring_preview.html](wiring_preview.html) ([image](unit-a-controller-marked.jpg)).

## Our units

There are at least **two controllers**, seen on two photos by the user, received 2026-12-31. The names A and B are ours. Which elevator is which is not known yet.

**The project is for unit A** (the user, 2026-12-31). Unit B is in another room and is kept here for reference only.

| | Unit A | Unit B |
| --- | --- | --- |
| Rating label, partly hidden | `038.0…SPW01EN01` | `03…NSPW@401EN01` |
| Terminal blocks | Match V2.0 | Match V2.0 |
| JP1 (CAN0) | Connected | Hidden behind the wires |
| JP2 (CAN1) | Connected | Hidden behind the wires |
| JP3 | Empty | Empty |
| JP11 | Empty | 01 (`0V`) connected, see the orange cable |
| DB1 | White cable to the LKDS block | Grey cable with a moulded plug, no print visible |
| Display on the photo | `d.11.][`: down, floor 11, doors closed | `d.-1.][`: down, floor -1, doors closed |

**Orange cable, unit B:** two wires, not in the factory bundle. One goes to JP11 01 (`0V`), the other looks like JP9 04. In V2.0 that is `X15`, the fire return or firemen switch. So it is probably the fire alarm contact of the building. 🔴 Don't touch or move it.

### Unit A in detail

> [!NOTE]
> A close, sharp photo of unit A (2027-01-01) confirms the board is **`AStar` / `iAStar`** (label `AStar`, panel `UFC`), rating `038.0…SPW01EN01`, display `d.11.][`, and the top row **JP1 JP2 JP3 JP4 JP5** with pin counts 4·3·4·7·5 — matching manual V2.0. DB1 carries the white LKDS cable. JP9 has wires tagged JP9.1 to JP9.11, but **none in `05` (`X16`)**, nor in 02 and 12 (photo read again 2027-01-01; to be confirmed on site). Marked image: [wiring_preview.html](wiring_preview.html).

Compared with manual V2.0, table 4.2. The front cover shows only JP and terminal numbers, **not** the signal names. The product label reads `AStar`; the board's silk-screen name (V2.0 shows `AS.T029`) is not clearly readable.

| Terminals | Signal in V2.0 | Seen on the photo |
| --- | --- | --- |
| JP1 01, 02, 03 | CAN0: `GND`, `CANH0`, `CANL0` | Connected. 02 green, 03 blue, as V2.0 gives for CANH and CANL. 01 blue |
| JP1 04 | `ADDMODE` | Empty |
| JP2 01, 02, 03 | CAN1: `GND`, `CANH1`, `CANL1` | Connected: yellow, green, blue. So the parallel or group bus is wired, probably to another elevator |
| JP3 01 to 04 | CAN1 / RS485 (`485A+`, `485B-`). V2.0 lists only 3 terminals | **Empty** — reconfirmed on the close photo, 2027-01-01 (zoom of [unit-a-controller.jpg](unit-a-controller.jpg): JP1, JP2, JP4, JP5 wired, JP3 slots open) |
| 🔴 JP4 01 to 07 | 110 V AC safety and door lock circuit | Connected, right next to JP3 |
| 🔴 JP5 01 to 05 | High voltage: brake and main contactor | Connected |
| JP6 01 to 12 | Relay outputs `Y10` to `Y14`, see [below](#inputs-and-outputs-jp6-to-jp10) | Wires in 01 to 04 and 07 to 09. Empty: 05, 06, 10 to 12 |
| JP7 01 to 10 | Relay outputs `Y15` to `Y19` | Wires in 01 to 04, 07, 08. Empty: 05, 06, 09, 10 |
| JP8 01 to 12 | Inputs `X0` to `X11`. 🔴 01, 02 inspection | Connected |
| JP9 01 to 12 | Inputs `X12` to `X23`. 04 `X15` fire return, **05 `X16` backup power** | **05 is empty**, also 02 and 12. The others have wires |
| JP10 01 to 08 | Inputs `X24` to `X29`, and the [input common](#input-common) | Wires in 01 and 08. 02 empty. 03 to 07 hidden behind the cables |
| JP11 01 to 03 | Analog load input | Empty |
| DB1 | 9-pin port. V2.0, figure 4.3: hand-held operator | White cable to the LKDS block, see below |

### Inputs and outputs, JP6 to JP10

V2.0, table 4.2, pages 13 to 15, read as an image 2027-01-01. Nothing here is touched except `X16`.

- JP8, JP9 and JP10 are inputs at 24 V DC.
- 🔴 **JP6 and JP7 are relay contacts, made for up to 250 V AC** (V2.0, technical data). What is wired to them on unit A is not known, so treat them as dangerous, also with the controller off.

| Terminal | Signal | Terminal | Signal |
| --- | --- | --- | --- |
| JP6 01, 02 | `Y10` star contactor | JP8 09 | `X8` main contactor check |
| JP6 03, 04 | `Y11` door pre-opening | JP8 10 | `X9` brake contactor check |
| JP6 05, 06 | `Y12` blackout levelling | JP8 11, 12 | `X10`, `X11` brake switches |
| JP6 07, 08, 09 | `Y13` fire signal: NO, NC, common | JP9 01 | `X12` motor temperature |
| JP6 10, 11, 12 | `Y14` spare: NO, NC, common | JP9 02 | `X13` door pre-opening relay check |
| JP7 01 to 10 | `Y15` to `Y19` spare, each with its common | JP9 03 | `X14` door zone |
| 🔴 JP8 01, 02 | `X0`, `X1` inspection, closed = automatic | 🔴 JP9 04 | `X15` fire return or firemen switch |
| 🔴 JP8 03, 04 | `X2`, `X3` up and down by hand | **JP9 05** | **`X16` blackout levelling or backup power** |
| JP8 05, 06 | `X4`, `X5` slow-down switches | JP9 06 | `X17` door lock relay check |
| JP8 07, 08 | `X6`, `X7` levelling switches | JP9 07, 08 | `X18`, `X19` slow-down switches 2 |
| JP9 09, 10 | `X20` brake contactor 2, `X21` star contactor | JP9 11 | `X22` door bypass |
| JP9 12 | `X23` spare | JP10 01 to 04 | `X24` to `X27` spare |
| 🔴 JP10 05 | `X29` base blocking | JP10 06, 07, 08 | `DC24V`, `VCOM`, `DC0V` |

`X15` to `X18` and `X20` to `X26` can be given another function. "Spare" is the manual's word: some of these terminals have wires on unit A. Each input has its own light on the board (figure 4.3), visible through the red window.

#### Input common

JP10 `07` (`VCOM`) is the common side of all inputs. An outside bridge decides how they switch. The manual calls these terminals "JP9.6 to JP9.8" in this row, by position it means JP10.

| Bridge | An input is on when it is joined to |
| --- | --- |
| `07` with `06` (24 V) | `08`, 0 V |
| `07` with `08` (0 V) | `06`, 24 V |

Which one unit A has is not known (gap 36). One wire is in `08` on the photo.

#### DB1

**DB1 cable: it goes to the LKDS block.** Confirmed 2026-12-31 by two photos from the user:

- The print at DB1 reads `ЛНГС.465213.060.610-08` (an earlier blurry photo was misread as `160.810`). The cable at `XP2` of the LKDS block is white, with the same kind of plug and print, only the upper part of the print is hidden.
- LKDS lists this cable for our block version, -48 "iAStar" (`lb_modern.pdf`, appendix 2).
- Not followed by eye over its whole length. The drawing gives a length of 2.5 m.

| Cable `…060.610-08` | Value |
| --- | --- |
| Plugs | DB9 female on both ends |
| Wires | Three: 2 to 3, 3 to 2, 5 to 5. A crossed serial cable: data both ways and ground, which fits RS232 |
| Source | [LKDS drawing](https://lkds.ru/manual/lngs_465213_060_610_08_f_f_nhs.htm), read 2026-12-31 |

On the wide photo of the cabinet the cable leaves to the left, over the cable duct above `SM-11-A`.

**What DB1 is: the port for the LKDS block.** The LKDS manual, page –48 "iAStar", has a photo of the same controller cover (`AStar`, label `NSPW@401EN01`) with DB1 marked as the port to connect to (read 2026-12-31). It agrees with figure 4.3 of V2.0, the hand-held operator port. Table 4.2 of both manuals calls DB1 the link to the drive: that does not fit our units, where the encoder has its own port on the drive. 🔴 Still never unplug it: the LKDS block would lose the controller.

### Cabinet of unit A

One wide photo by the user, 2026-12-31. The names are the labels in the cabinet. What a part does is our reading of its look, unless it says "label". No wiring diagram is visible.

| Label | Where | What it looks like |
| --- | --- | --- |
| `UFC` | Top right | The AS380S. Display: down, floor 10, doors closed |
| `RZ1` | Top left | Green power resistor, probably for braking. 🔴 Can be hot and under high voltage |
| `UR1` | Top middle | Bridge rectifier |
| `OCB1`, `OCB2` | Left | Circuit breakers |
| `SM-11-A` | Left | Relay board, three large relays and a small one. The AS380 manual V2.12 names an `SM-11-A` board as needed for opening the doors early and for re-levelling at the floor |
| `KMB2`, `KMZ` | Left, below | Contactors. `KMB1` and `KMB2` are the brake contactors in V2.0 (fault 38). `KMZ` is not in the manuals |
| No label visible | Left, below the contactors | Power supply in a metal mesh case. Voltage not readable |
| `KAP` | Bottom right | Relay with an orange light. In V2.0, 9.3.2, `KAP` is the phase sequence relay, and its **green** light means the phases are right. The photo shows orange |
| `KAY`, `KMY` | Bottom right | Relay or small contactor, contactor. `KMY` is probably the main contactor between drive and motor: V2.0 lists it next to the brake contactor `KMB` in its checks. `KAY` is not in the manuals |
| No label visible | Bottom left | Black power adapter with a green light and red and black wires. Added later by its look. The router has the same wire colours, so it may feed the router |

### Which manual fits

The user's paper manual is V1.00: its table of contents, page numbers included, is the same as in the web copy (compared 2026-12-31). 🔴 **Its terminal numbers don't fit our units.** V2.0 fits.

| | V1.00 (paper) | V2.0 | Unit A |
| --- | --- | --- | --- |
| 🔴 JP1 | 5 terminals, **110 V AC safety circuit** | 4 terminals, CAN0 | 4 terminals, green and blue wires on 02 and 03 |
| CAN0 | JP4: 1 `GND`, 2 `CANH0`, 3 `CANL0`, 4 `ADDMODE` | JP1, same order | JP1 |
| CAN1 | JP5 | JP2 | JP2 |
| RS485 | JP6: 1 `GND`, 2 `RDA`, 3 `RDB` | No port of its own, see JP3 | JP3 is empty |
| `X15`, fire return | JP8 06 | JP9 04 | |
| 🔴 JP9 04 | `X24`, **door lock signal** | `X15`, fire return | |
| JP10 | `DEBUG` port | A terminal block | A terminal block, on unit B too |
| JP11 | Not in the table | Analog load input | Yes, on unit B too |

V1.00 from photos of its pages 11 to 14 by the user, 2026-12-31. Use V1.00 for descriptions only, never for wiring.

### Display

V2.0, chapter 8.3.2. The start screen shows the true state, useful for decoding the CAN data.

| Position | Values |
| --- | --- |
| Digit 1 | `U` up, `d` down, `-` stopped |
| Digits 2 and 3 | Floor. Basements with a minus: `-1` |
| Digits 4 and 5 | Doors. Full-height brackets: `][` closed, `[]` open. Half-height: the same shapes, closing or opening. `--` door lock not closed |

## STEP AS380S

"V2.0" and "V1.00" are AS380S manuals, "AS380" is the older series.

🔴 JP numbers differ between boards: use only the table of unit A above, not the other manuals.

| Fact | Value | Source |
| --- | --- | --- |
| CAN0: car and hall calls | V2.0: JP1. 1 `GND`, 2 `CANH0`, 3 `CANL0`, 4 `ADDMODE` (hall call address learning) | V2.0, table 4.2 |
| CAN1: parallel and group control | V2.0: JP2. 1 `GND`, 2 `CANH1`, 3 `CANL1`. JP3 is the same, also marked 485A+ and 485B- | V2.0, table 4.2 |
| JP4 | AS380S V2.0: 110 V AC safety and door lock circuit. AS380: CAN0 | V2.0, table 4.2; AS380 V3.0 |
| RS485 | A **monitoring** port (read), **not a control or lock path**. V1.00: own port `GND`, `RDA`, `RDB` for community monitoring and IoT. V2.0: only the `485A+` and `485B-` marks on JP3 (empty on unit A). Protocol not published (gap #19) | V1.00 and V2.0, table 4.2 |
| F44 | Address for monitoring by a PC, 255 = no monitoring | V2.0; AS380 V2.12 |
| F77 | "Remote intelligent diagnostics enables CAN2 active transmission", 0 or 1, factory setting 0. What it sends is not described. "CAN2" is the port with TXA1+ and TXA1-, so CAN1 in the terminal table. Not in V1.00 | V2.0, pages 43 and 88 |
| F187 | Which value the start screen shows. AS380 V2.12: 0 number of runs, 2 fault counter of the car and hall CAN, 3 fault counter of the parallel or group CAN. 0 = good, 96 = big problem. AS380S has the same parameter, but its manuals don't list the values | AS380 V2.12; V1.00, page 45; V2.0, chapter 6 |
| F10, F11 | Offset floor (factory 0), preset number of floors (factory 18, 2 to 64). Needed to turn floor numbers in the data into the shown floor | V1.00, page 40; V2.0, chapter 6 |
| F23, F181 | Group control mode (0 to 3), number of the elevator in a parallel pair (0 or 1). They show if the elevators are linked over CAN1 | V1.00, pages 40 and 45 |
| F35 | Fire mode. Bit 3: input X15 is 0 = fire return, 1 = fireman switch | V1.00, page 41 |
| Interference | The drive can disturb CAN at low speed. The maker's remedy is the PWM mode, F247 with F245 = 2 in V1.00. For the technician only | V1.00, page 49; also in V2.0, chapter 6 |
| Bus wires | 24 V red (TXV+), GND yellow (TXV-), CANH green (TXA+), CANL blue (TXA-) | V2.0, chapter 5 |
| ⚠️ Colours are not proof | For unshielded cable the older manual recommends **yellow** for TXA+ and **green** for TXA-, so there green is CANL. Go by the terminal number, and check with a measurement | AS380 V2.12, 4.3.1 |
| Terminators | 120 Ω at each end, so a measurement between TXA+ and TXA- should give 60 Ω. Not measured on unit A yet. The same for the parallel bus. This chapter calls CAN0 "CAN1" and CAN1 "CAN2" | V2.0, 9.5.3 |
| 24 V supply | 24.0 V ± 0.3 V DC | V2.0, 9.3.2 |
| Idle voltage to TXV- | TXA+ 2.6 V, TXA- 2.4 V | AS380 V3.0, table 9.1 |
| Cable | Bus up to 500 m, branches up to 3 m, twisted pair | AS380 V2.12, 4.3.2 |
| Boards on CAN0 | SM.02/H car top, SM.02/G car panel, SM-04 hall and car displays. SM-04 address: 0 in the car, from 1 at the lowest floor | V2.0, chapters 5 and 9 |
| Lights `CAN0` (D50), `CAN1` (D51), `485` (D52) | Flash with traffic, off without. CAN0: car and hall. CAN1: parallel or group. 485: community monitoring | V2.0, table 8.1 |
| Light `STATE` (D58) | Quick flash: normal. Medium: self-learning. Slow: elevator fault | V2.0, table 8.1 |
| Light `POWER` (D53) | On: the board has its 3.3 V | V2.0, table 8.1 |
| Fault 08 | CAN communication | V2.0, chapter 7 |
| Drive faults 76 to 88 | 76 output torque too high, 77 speed deviation, 78 bus over-voltage, 79 bus under-voltage, 80 open phase at the output, 81 motor overcurrent at low speed, 82 encoder, 83 current at stop, 84 speed reversed while running, 85 speed at stop, 86 motor phase order, 87 overspeed in the same direction, 88 overspeed in the reverse direction | V1.00, pages 64 and 65 (photos by the user, 2026-12-31). The same in V2.0, chapter 7.2, which has the full list up to 120 |

### Backup power and locking

Functions of the controller that take the elevator out of service in an orderly way. Read 2027-01-01. Whether they are set up or wired on unit A is not known.

| Fact | Value | Source |
| --- | --- | --- |
| Input for building backup power | `X16`, JP9 05, low-voltage input: "Blackout emergency leveling input / backup power supply" | V2.0, table 4.2 |
| `F124` | What `X16` does: 0 = emergency levelling in a blackout (factory), 1 = earthquake, 2 = **building backup power** | Values: AS380 V2.12, page 166. V2.0 has the same range, 0 to 2, and its table 4.3 lists the same three functions under the same numbers |
| `F163` | On backup power, after returning to the base floor: 0 = **stop** (factory), 1 = may continue running. For a single elevator or a parallel pair | V2.0, chapter 6; AS380 V2.12, page 167 |
| Status code 25 | "Backup power supply", on the operator panel | V2.0, table 8.5 |
| Groups with the group board `SM-GC` | On backup power the elevators return to the base floor one by one | AS380 V2.12, 6.6.3 |
| Elevator locking | Deletes the hall calls and takes no new ones. Finishes the car calls, goes to the base floor, opens the doors, switches light and fan off, closes after 10 s, out of service. Works again when the switch is reset | V2.0, 9.7, item 7; AS380 V2.12, function 28 |
| `F09` | Base floor for locking, factory 1 | V2.0, chapter 6 |
| Input for locking | A key switch contact on a hall display board, or a redefinable input with function 7 | AS380 V2.12, 6.5; V2.0, table 4.3 |
| Redefinable inputs | 2 = backup power supply, 7 = elevator locking. Which parameter assigns them is not stated | V2.0, table 4.3 |
| `F26` | Normally open or closed, for inputs from `X16`. The lowest bit is `X16`, 1 = normally closed. Factory 2, so `X16` is normally open | V2.0, chapter 6 and table 9.3; bits: AS380 V2.12, page 159 |
| 🔴 `X0`, `X1`, JP8 01 and 02 | Inspection mode, used for maintenance. Not a lock: in this mode the car is moved by hand | V2.0, table 4.2 |

## LKDS "Обь" lift block 7.x

**We have one**, seen on two photos by the user, received 2026-12-31. It reads **unit A**, see [the DB1 cable](#unit-a-in-detail).

> [!NOTE]
> A marked photo of the block's connectors (2027-01-01) is in [wiring_preview.html](wiring_preview.html) ([image](lkds-block-marked.jpg)): **1** `XP2` serial DB9 to the controller · **2** `U2` Ethernet (MQTT, read-only) · **3** `XP3` small 2-pin (drives the contactor-switch module) · **4** `XP5` the block's own CAN bus (where the `АМБ` adapter would tap) · **5** `XP4` 11-pin, pins 1–3 battery jumper. Connector IDs confirm on the LKDS LB7.2 manual (p. 17).

| Our block | Value | Source |
| --- | --- | --- |
| Model | Lift block 7.2 "iAStar", `ЛНГС.465213.270-48`, made 12/2021 | Label |
| Link to the controller | No fault shown: `ОТКАЗ` is off. It is steady red when the serial link is lost | Photo, LKDS manual p. 15 |
| Interface board | Seems to work: light `1` is green. A photo cannot show whether it blinks | Photo, manual p. 14 |
| Ethernet (`U2`) | Cable connected, port lights on | Photo |
| Intercom | `КАБИНА` lit: car connected. `ПРИЯМОК` not lit: no link to the pit intercom | Photo, manual p. 15 |
| 🔴 `XP3` | Connected. It drives the module that switches the elevator's contactor, `ВКЛ.ЛИФТ` lit = command "on". So this block may be able to switch the elevator off | Photo, manual p. 15 and 17 |
| `XP5`, its own CAN | In use, 4 wires. 1 `CAN-P` (9 to 24 V), 2 `CAN-L`, 3 `CAN-H`, 4 `CAN-G` | Photo, manual p. 17 |
| `XP4` 1 and 3 | Bridged: this connects its battery | Photo, manual p. 17 |

🔴 Don't unplug it, restart it, or press its buttons (LKDS manual, rev. 35, p. 13 and 14):

| Part | What happens |
| --- | --- |
| `Default` | Up to 3 s: restarts Wi-Fi. More than 3 s: erases the Wi-Fi and Ethernet settings. More than 10 s: switches to the bootloader |
| `Вкл. лифт` | Switches the elevator's contactor, when a service key is plugged in |
| `Mini USB` | With a computer connected, the block stops working with the devices on its CAN bus, the intercom for example |

What its lights say, without touching it (LKDS manual, rev. 35, table 3):

| Light | Meaning |
| --- | --- |
| `РАБОТА` | Steady green: mains power. Blinking: it runs on its battery |
| `ОТКАЗ` | Steady red: no link to the elevator controller. Series of flashes: the block has switched the elevator off, the number gives the reason |
| `СБРОС` | Flickering: battery bad or missing. Steady: battery empty, no mains |
| `Wi-Fi` | Off: Wi-Fi is switched off. Blinking all the time: Wi-Fi is not configured |
| `КАБИНА`, `ПРИЯМОК` | Off: no link to that intercom. Flickering: its battery is bad or missing |

General facts, from the saved LKDS documents unless a row says otherwise:

| Fact | Value |
| --- | --- |
| STEP controllers | Version "iAStar" (-48), for iAStar and AS380, interface RS232 (lift block 7.2 manual, 2025-06). Type codes: `0x40` iAStar, `0x45` AS380 |
| MQTT | Topics `<asset_id>/data/tag1`, `tag3`, `tag4`, `tag5`, `tag11`, JSON. Over Wi-Fi from firmware 7.1.9. TLS 1.2 on port 8883: over Ethernet from firmware 7.2.0, over Wi-Fi from 7.3.4. The lowest firmware for MQTT over Ethernet without TLS is not stated |
| Fields of the topics | See [LKDS_MQTT.md](LKDS_MQTT.md). The block passes on the error code of the controller unchanged, so look it up in chapter 7 of the STEP manual |
| Firmware for our version | 7.3.6 on the LKDS site, 2026-12-31. So an update to a version with MQTT and TLS exists. The version in our block is not known |
| Built-in battery | Lasts 2 to 3 years, then should be replaced (LKDS manual, 2.1.9). Our block was made in 12/2021. A flickering `СБРОС` light means it is bad or missing |
| Switching MQTT on | With `ConfigLBPro`, needs the key of the block |
| Its own CAN bus | 125 kbit/s, 9 to 24 V supply on the cable (`CAN-P`, `CAN-G`), up to 350 m. 120 Ω terminator at each end |

### Control over the Modbus adapter

The only documented way to send commands to the elevator through the LKDS block, including **blocking and unblocking calls**. It needs the separate **adapter ModBUS TCP/RTU `АМБ`, `ЛНГС.465213.274`** (the set also has a terminal block and the CAN cable `ЛНГС.465213.160.710-11`). It is its own node on the block's CAN bus, not part of the block. Read from the LKDS documents 2027-01-01. We don't have the adapter, and none of this is confirmed on our block or controller. Full route and caveats: [LKDS_Lock.md](LKDS_Lock.md).

| Fact | Value |
| --- | --- |
| Adapter | `АМБ ЛНГС.465213.274`. Supply 9 to 24 V DC. Up to 32 on one CAN bus |
| Connectors | `XP1` to the block's CAN bus, `XP3` RS-485 (Modbus RTU), `U2` Ethernet (Modbus TCP, IPv4 and IPv6). TCP and RTU work at the same time |
| RS-485 | 19200 bit/s, no parity, 1 stop bit, CRC-16. Node address 1 to 32 by DIP switches `A0`–`A4` |
| Functions | `04h` read data registers, `06h` write one parameter register |
| Configured by | `ModBusTCPConfig.exe` (IP, node) on the `U2` port. Whether it needs the block's key is not stated |
| Lift status registers | Read, offset `0x0000`, length `0x100`. Lift command registers: offset `0x0100`, length `0x20`. CAN-device registers: offset `0x1000` |
| Blocked-calls registers (read `04h`) | `0x0080`–`0x0083` car calls floors 1–64, `0x0084`/`0x0088` hall up/down side A, `0x008C`/`0x0090` side B. Bit = 1: that call is blocked |
| Command register (write `06h`) | `0x0111`. The command is the high byte, the floor (1–64) the low byte |
| Call commands | `0x01` car call, `0x02` hall up A, `0x03` hall down A, `0x04` hall up B, `0x05` hall down B |
| 🔴 Block / unblock commands | `0x11`–`0x15` **block** (car, hall up/down A, hall up/down B), `0x21`–`0x25` **unblock** the same |
| Reset register | `0x0110`: high byte `0x01` reset states, low byte `0x55` as the parameter |
| ⚠️ Support | The LKDS document marks every block/unblock command with "the list of lift controllers that support these commands is **significantly limited**". Not confirmed for the STEP AS380S |
| Commands to CAN devices | A separate register at each device's offset `+0x0F`: `0x01` restart, `0x04`/`0x05` output off/on, and so on. Not the lift itself |

#### Power-off when the dispatcher is lost

(LKDS manual, read 2026-12-31): the block can switch the elevator off when it loses the dispatcher. **By default this is not active.** Our setting is not known.

| Detail | Value |
| --- | --- |
| Setting | Cell 88: 1 = never, 0 = active |
| After | 240 s without the dispatcher, or 16 s after the Ethernet cable is pulled out |
| How | Not at once: the car finishes the trip, stops at a floor and lets people out, then the power goes off |

🔴 Until the operator confirms cell 88, don't unplug or restart the router or the network cable of the block.

## Router

There is a router for the network of the LKDS block and the elevator (the user, 2026-12-31). Model, addresses and servers: `elevator_net_*` in `docs/private/secrets.yaml`, gitignored.

| Fact | Value | Source |
| --- | --- | --- |
| Cables | Power and four network cables. Where each one goes is not known | Photo by the user, 2026-12-31 |
| 🔴 `WPS/Reset` button | One button for both. Held for more than 10 seconds, it erases all settings, and the LKDS block may lose its connection to the dispatcher | Setup guide of the maker, for an older hardware version |

## Sources

| Source | Used for |
| --- | --- |
| Three photos of the controllers, one of them the whole cabinet of unit A, and two of the LKDS block (user, 2026-12-31, not in the repo) | Our units, our block |
| Close photo of unit A and of the connectors of the LKDS block (user, 2026-12-31, not in the repo) | DB1 cable |
| AS380S operation manual V2.0 (user's file, folder: `elevator_docs_path` in `docs/private/secrets.yaml`) | Terminals, lights, faults, resistance check |
| Wittur iAStar AS380 manual `09b94d.pdf` (same folder) | Bus overview, behaviour with CAN unplugged |
| AS380 manual V2.12, `1-18.pdf` (same folder) | Cable, branch length, terminators, F44 |
| [AS380S manual V1.00, web copy](https://pdfcoffee.com/manual-step-as380s-pdf-free.html) | RS485 port. Same version as the user's paper manual |
| AS380S manual V1.00, paper: photos of pages 11 to 14, 40 to 53, 64 and 65 (user, 2026-12-31, not in the repo) | JP numbers of V1.00, parameters, drive faults. Printed factory settings only, no notes by hand |
| [AS380 manual V3.0](https://file.globalso.com/file_manage/1579/20240913/as380-series-elevator-integrated-controller-operation-manual-v3-0-2015-2-6-express-a5-r15000855.pdf) | Idle bus voltages |
| `<elevator_files_path>\OBb` | LKDS MQTT, Modbus, CAN |
| [LKDS lift block 7.2 manual, 2025-06](https://xn----8sba1acekfy8bv9f.xn--p1ai/LB7_re__06.2025_.pdf) | iAStar version uses RS232, pages 7 and 55 |
| [Atomic CAN Base](https://docs.m5stack.com/en/atom/Atomic_CAN_Base), [UiFlow example](https://docs.m5stack.com/en/uiflow/blockly/atomic_base/can), [tutorial](https://docs.m5stack.com/ja/arduino/projects/atomic/atomic_can_base) | Pins, terminals, no terminator |
| [SN65HVD230 datasheet](https://www.ti.com/lit/ds/symlink/sn65hvd230.pdf), [CA-IS3050G datasheet](https://m5stack.oss-cn-shenzhen.aliyuncs.com/resource/docs/datasheet/unit/CA-IS3050G.pdf) | Voltage limits |

LKDS documents downloaded 2026-12-31 to `<elevator_files_path>\LKDS_site\pdf`: connection drawings `LB7_connect.pdf`, lift block manual `LB7_re.pdf`, `MQTT_LKDS_RU.pdf`, Modbus TCP adapter, firmware update, block upgrade, CAN. The programs in `<elevator_files_path>\OBb_Soft` were not run.
