# Elevator: full CAN protocol dump (USB-CAN + kali)

**Status 2027-01-01: method written, nothing captured yet. Needs one bench session (at home) and one live session (control room, with the technician). Listen-only, read-only — it never sends on the elevator bus.**

A deep-dive **capture-and-decode** method, separate from the lock routes. Goal: record every CAN frame on the elevator's CAN0 (and CAN1) and reverse-engineer the protocol — floor, direction, doors, calls, faults, backup-power/lock state — so the ESP32 can parse it and so we understand what the controller reports.

- **Tool:** the [UTC-T01 USB-CAN adapter](../ESPHome-tech.md#usb-to-can-adapter-utc-t01) on a laptop, driven from the [`kali-linux` WSL2 environment](../ESPHome-tech.md#can--network-debug-environment-kali-linux-wsl2) (SocketCAN + `can-utils` + the `python-can`/`cantools` venv).
- **Facts** (bus, display, parameters): [Elevator.md](Elevator.md#step-as380s).
- **Parent plan:** this is the optional, stronger path for tracker steps 7–8 of the [shared plan](Elevator_Plan.md#tracker); it reuses the [visit part 2](Elevator_Plan.md#part-2-measure-can0-with-the-technician) CAN0 tap.

> [!WARNING]
> Capture only. We **never transmit** on the elevator bus. The adapter's DIP is set to `0R` (the bus already has its two 120 Ω), and listen-only/silent mode is **enabled and proven on a bench bus first** (gap #33). Sending CAN frames to the controller stays ❌ out of scope — protocol unknown, can disturb the car and doors (see [routes](Elevator_Plan.md#routes-and-priority)).

## Why this, alongside the ATOM and the FNIRSI

| Tool | Job | Limit |
| --- | --- | --- |
| FNIRSI 2C53T scope | Bit rate, levels, which wire is CANH | Can't decode frames |
| ESP32 ATOM (CAN base) | Permanent Home Assistant monitor; handles 11- and 29-bit | USB log may not keep up on a busy bus (gap #10); needs Wi-Fi/socket for long runs (gaps #9, #11) |
| **UTC-T01 + kali (this plan)** | **Full-rate, timestamped raw dump of the whole bus on a laptop; offline reverse-engineering** | 29-bit support to confirm (gap #34); needs a laptop at the cabinet |

The adapter captures at full bus load with hardware timestamps and no Wi-Fi/socket at the cabinet, then kali (`cantools`, `python-can`, `cansniffer`, SavvyCAN on the side) decodes it offline. This is the most thorough way to close gaps **#2** (bit rate), **#3** (ID width and data meaning), and to cross-check **#10** (throughput) and **#12** (what is on CAN1).

## What we will produce

1. **Raw logs** — `candump -L` / `.asc` files of CAN0 (and CAN1), with a synchronized **marker log** of the actions we performed and the display state at each moment.
2. **A decoding table** — per CAN ID: period, DLC, and which bytes carry floor, direction, door state, hall/car calls, fault code, status code 25 (backup power), lock state.
3. **A DBC file** (`cantools`) describing the decoded signals, validated by replaying the dump and matching the logged display.
4. **ESP parsers** — the decoded IDs/bytes fed into [elevator-esp32-can.yaml](../../my_proj/elevator-esp32-can.yaml) so the ATOM becomes the permanent HA monitor.
5. **Facts** — the decoded protocol written back into [Elevator.md](Elevator.md#step-as380s).

## USB-CAN adapter firmware

Full facts, links and the flashing command are in the [tool inventory](../ESPHome-tech.md#firmware-canable-compatible). In short: the UTC-T01 is **CANable-1.0-class** (classic CAN 2.0A, no CAN-FD), so use the **CANable 1.0** builds, never `canable2/`. 🔴 Confirm the board markings before flashing (gap #35).

| Mode | When | Build (CANable 1.0) |
| --- | --- | --- |
| candleLight (`gs_usb`) | **kali capture** — plug-and-play SocketCAN | `gsusb_canable_a8a0757.bin` |
| SLCAN | SocketCAN via `slcand` (decision 2, tried first) | `canable-1205aa6.bin` |
| PCAN | factory default; restore / Windows PCAN-View | `pcan_canable_hw-449dc73.bin` |

- Flash with the web updater <https://canable.io/updater> (Chrome) or `dfu-util` after setting the DIP to `BOOT`.
- **Local copies:** the three binaries above were downloaded 2027-01-01. Save them with the elevator files (`elevator_files_path`); re-download anytime from <https://canable.io/builds/>.
- **Reverse-engineering GUI (decision 3):** SavvyCAN — [releases](https://github.com/collin80/SavvyCAN/releases) (Windows/Linux, MIT). Optional; kali stays the system of record.

## Method

### Phase A — Bench prep (at home, no elevator)

> [!NOTE]
> **Bring to the bench session (decision 4), so you don't have to improvise next time:** the ATOM + a **second** CAN node — i.e. **two nodes that talk to each other**. Needed to prove the adapter stays silent (A4) and to test 29-bit reception (A5). A loopback or a single node alone can't test ACK behaviour.

| # | Step | How | Closes |
| --- | --- | --- | --- |
| A1 | Pick the adapter firmware mode | SLCAN (`slcand` + `slcan.ko`), stock PCAN (`peak_usb`), or candlelight (`gs_usb`) — all kernel modules present in kali. Start with SLCAN (simplest, serial `/dev/ttyACM*`) | gap #35 |
| A2 | Pass the USB device into kali | Windows: `usbipd bind` then `usbipd attach --wsl --distribution kali-linux` (kali is not the default distro). Confirm `/dev/ttyACM*` appears | — |
| A3 | Bring up `can0` (listen-only) | SLCAN: `sudo slcand -o -c -s<rate> /dev/ttyACM0 can0` then `sudo ip link set can0 up`; gs_usb: `sudo ip link set can0 up type can bitrate <r> listen-only on`. Needs `sudo` | — |
| A4 | 🔴 **Silence test** | On a 2-node bench bus (e.g. the ATOM + a second CAN device) with a scope: confirm the adapter **never** sends — no ACK, no error frames — and that the two nodes keep running when `can0` is opened at a **wrong** bit rate. The adapter-side mirror of the ATOM silence test | gap #33 |
| A5 | 29-bit check | Against a known 29-bit (extended ID) source, confirm `candump` shows the extended frames. If not, keep the ESP32 TWAI for ID-width | gap #34 |
| A6 | Build the capture kit | `candump -L can0 > dump.log` (timestamped log); `cansniffer -c can0` (live grouped view, colours changing bytes); `python-can` logger to `.asc`/`.blf`; a tiny marker script that writes `timestamp + note` to a side log synced to the candump clock. Store in the kali venv dir | — |

### Phase B — Live capture (control room, with the technician)

Reuses the three wires on JP1 `01/02/03` from [visit part 2](Elevator_Plan.md#part-2-measure-can0-with-the-technician). Do this **after** the scope checks (no 110 V at the tap, ~2.5 V idle), with the adapter DIP on `0R`.

| # | Step | How |
| --- | --- | --- |
| B1 | Bit rate | Use the rate the FNIRSI measured (gap #2). If unknown, run a **listen-only bit-rate scan**: try each standard rate (1M…20k), bring `can0` up listen-only for a few seconds, and keep the rate that yields clean frames with no error counter rise. Safe only because listen-only is proven (A4) |
| B2 | Baseline | Car at rest, doors closed: record 2–5 min of CAN0 to see the idle/periodic traffic |
| B3 | Marker-driven capture | Perform known actions **in sequence** and drop a marker + note the display ([decode](Elevator.md#display)) at each: hall call up/down floor X, car call floor Y, car moving up, moving down, doors opening, doors closing, arrival, (if safe and agreed) overload, fire test, and the `X16` backup-power lock |
| B4 | CAN1 | Move the tap to JP2 and capture the group/parallel bus separately (gap #12) |
| B5 | Save | Copy the raw logs + marker log off the laptop. Film the display through the whole capture so the decode can be checked frame-for-second |

### Phase C — Decode (kali, offline)

| # | Step | How |
| --- | --- | --- |
| C1 | Inventory the IDs | List every ID, its period and DLC (`cansniffer`, or a `python-can` script). Separate periodic "state" frames from event frames |
| C2 | Diff analysis | For each marker, compute which bytes of which IDs changed vs baseline (`python-can` + a short script). This localises floor, direction, door and call bytes |
| C3 | Map signals | Match changing bytes to the logged display and calls: floor (apply `F10`/`F11` offset), direction (`U`/`d`/`-`), doors (`][`/`[]`/`--`), hall/car call registers, fault code (chapter 7), status 25 backup power, lock state |
| C4 | Build the DBC | Describe the signals in a `cantools` DBC. **Validate**: replay the dump through `cantools decode` and check the decoded values match the filmed display at each marker |
| C5 | Reverse-engineering aid (optional) | SavvyCAN (GUI, Windows or Linux) for interactive signal hunting and DBC editing alongside kali |

### Phase D — Deliver

| # | Step | How |
| --- | --- | --- |
| D1 | ESP parsers | Put the decoded IDs/bytes into [elevator-esp32-can.yaml](../../my_proj/elevator-esp32-can.yaml) as lambda parsers; the ATOM becomes the permanent HA monitor |
| D2 | Facts | Write the decoded protocol into [Elevator.md](Elevator.md#step-as380s) (new "CAN0 decoded" section); commit the DBC |
| D3 | Close gaps | Mark gaps #2, #3 (and #10, #12 as cross-checked) in the [shared plan](Elevator_Plan.md#gaps) |

## Decisions

| # | Question | Suggestion | Answer | Date |
| --- | --- | --- | --- | --- |
| 1 | Where to store the **raw capture logs** (they can be large, but hold no personal data) | Outside the repo, under `<elevator_files_path>` (WSL `elevator_files_path_wsl`); commit only the decoding table + DBC | ✅ OK — outside the repo, under `elevator_files_path` | 2027-01-01 |
| 2 | Which UTC-T01 **firmware mode** to use in kali | SLCAN first (simplest, `slcan.ko` confirmed); fall back to stock PCAN (`peak_usb`) if SLCAN is unreliable | ✅ SLCAN first, PCAN fallback. Firmware downloaded — see [USB-CAN adapter firmware](#usb-can-adapter-firmware) | 2027-01-01 |
| 3 | Also use **SavvyCAN** on Windows as a GUI reverse-engineering aid | Yes, optional — it speeds up signal hunting and DBC editing; kali stays the system of record | ✅ Yes. Download: [SavvyCAN releases](https://github.com/collin80/SavvyCAN/releases) (official, MIT) | 2027-01-01 |
| 4 | How to get a **bench traffic source** for the A4/A5 tests (two talking nodes) | Use the ATOM + a second cheap CAN node, or two UTC-T01-class dongles; a loopback alone won't test ACK behaviour | ✅ ATOM + a second CAN node. Standing reminder below | 2027-01-01 |

## Tracker

| Step | Status | Date |
| --- | --- | --- |
| A Bench prep (firmware, usbip, listen-only + 29-bit proof, capture kit) | 📝 | |
| B Live capture with markers (control room, technician) | 📝 | |
| C Decode, diff analysis, build + validate DBC | 📝 | |
| D ESP parsers, facts, close gaps | 📝 | |

## Going live (the capture session)

### 1. Requirements

| # | Requirement | Status |
| --- | --- | --- |
| 1 | Everything in [visit part 2 requirements](Elevator_Plan.md#1-requirements) (technician, rated meter, JP1 wires, scope checks) | 📝 |
| 2 | UTC-T01 DIP on `0R`; listen-only proven on a bench bus (A4) | 📝 gap #33 |
| 3 | 29-bit reception confirmed, or the ESP32 kept for ID-width (A5) | 📝 gap #34 |
| 4 | Laptop with kali WSL2, the adapter attached (`usbipd`), `can0` brought up at the bit rate | 📝 |
| 5 | Phone/camera to film the display through the whole capture | 📝 |

### 2. Files

None to copy to the elevator. The capture scripts and the venv live in kali at `/home/user/esphome-experiments/`; raw logs go to `<elevator_files_path>` (decision 1), not the repo.

### 3. Steps

Follow **Phase A** at home, then **Phase B** at the control room (the rows above are the steps). At the cabinet, only the technician touches the JP1 tap; the adapter connects at the insulated free end, never inside the cabinet.

**Undo:** the technician removes the three JP1 wires (same as the visit). Nothing is written to the controller, no setting changes.
**Not tested:** everything — no capture has been taken yet. Listen-only and 29-bit are bench-tests still to do (gaps #33, #34).
Tell me when the bench session or the capture is done, and send the logs + the display video; I'll run the decode in kali and write the results into [Elevator.md](Elevator.md) and the DBC.

## Gaps this plan touches

| # | In short | Where it is tracked |
| --- | --- | --- |
| 2 | Bit rate of CAN0 | resolved by FNIRSI or the B1 listen-only scan |
| 3 | 11/29-bit IDs, meaning of the data | the whole of Phase C |
| 10 | Can the USB log keep up | cross-checked: the adapter logs at full rate |
| 12 | What is on CAN1 | step B4 |
| 33 | UTC-T01 true listen-only | step A4 (🔴 before any live bus) |
| 34 | UTC-T01 29-bit reception | step A5 |
| 35 | Which adapter firmware mode is reliable for listen-only capture in kali | step A1 |

Full list and status: [Elevator_Plan.md](Elevator_Plan.md#gaps).
