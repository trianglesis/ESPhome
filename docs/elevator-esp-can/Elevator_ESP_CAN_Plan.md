# Elevator ESP CAN: plan

**Status 2026-12-31: research done, listen-only discovery config written. Nothing is connected to the elevator yet.**

Facts (terminals, voltages, LKDS data) and sources are in [Elevator](Elevator.md). Pins of the ESP boards are in the [tech inventory](../ESPHome-tech.md).

## Goal

User, 2026-12-31: a controller for the elevator, an ESP device with CAN. First a discovery and proof-of-concept device: M5Stack ATOM Lite with the ATOMIC CANBus Base. When it proves itself, the final device: ESP32-C6 or C3 with an SN65HVD230 CAN module. The elevator controller is a STEP AS380S.

Config: [elevator-esp32-can.yaml](../../my_proj/elevator-esp32-can.yaml)

## Safety rules

🔴 An elevator carries people. These rules apply to every step.

1. **Listen only.** The config uses `mode: LISTENONLY`. The CAN0 bus carries the car commands, hall calls and door signals. A wrong frame or a disturbed bus can stop the elevator (fault 08) or make it act.
2. **Only a qualified elevator technician opens the cabinet and connects the wires**, with the elevator out of service and the consent of its owner.
3. **CAN0 is JP1: 02 = CANH0, 03 = CANL0, 01 = GND.** For unit A the photo and manual V2.0 agree, see [Our units](Elevator.md#our-units). Unit A only: nothing is connected to unit B. The cover has no signal names. 🔴 JP4, a few centimetres to the right, is the 110 V AC safety circuit. Use only manual V2.0 for wiring: in the paper manual V1.00, JP1 is the 110 V circuit, and on other AS380 boards JP4 is CAN. The technician checks JP1 with a meter before connecting: a few volts DC to GND, no 110 V.
4. **Never connect the 24 V wire (TXV+) to the ESP or the CAN module.** It is in the same 4-wire cable.
5. **No 120 Ω resistor on our device.** The bus already has its two.
6. **Never unplug the CAN connector of a running elevator.**
7. Never unplug, restart or reset the LKDS block: it is wired to the module that switches the elevator's contactor.
8. Never touch the safety circuit, door locks, brake or inspection inputs, or the orange cable of unit B (probably the fire alarm).

## What exists

| What | Finding |
| --- | --- |
| STEP CAN protocol | Not published. Bit rate, IDs and data are not in any manual found. They have to be captured |
| Local captures (`<elevator_files_path>`, 2026-11-01) | IP traffic of one device, not CAN frames. It looks encrypted: no readable content. The addresses are `elevator_net_*` in the gitignored `my_proj/secrets.yaml` |
| Saved LKDS documents (`<elevator_files_path>\OBb`) | Documentation of the LKDS "Обь" dispatch system, with open MQTT and Modbus interfaces |
| `my_proj/lift.yaml` | An empty base config called `lift`, older. Not changed |

### The LKDS lift block already reads the controller

LKDS makes a lift block for this controller: version "iAStar", for iAStar and AS380. It reads the controller over **RS232**, not CAN. It can pass on the floor, doors, direction, mode, load and error code by MQTT or Modbus. Through Modbus it also accepts calls, if the elevator controller supports them.

**Confirmed 2026-12-31:** an LKDS lift block 7.2 "iAStar" is installed, connected to Ethernet, and shows no fault on its link to the elevator controller. See [the block](Elevator.md#lkds-обь-lift-block-7x). If its operator turns on MQTT, Home Assistant gets the status without touching the elevator bus.

Not confirmed: that it is the device in the captures (`elevator_net_device_ip`), and its firmware version. It reads unit A, [confirmed by the cable](Elevator.md#unit-a-in-detail).

⚠️ LKDS devices have their own CAN bus, at 125 kbit/s with 9 to 24 V on it. It is a different bus from the STEP one. Its bit rate says nothing about the STEP bus.

## Ways to get the data

| # | Way | For | Against |
| --- | --- | --- | --- |
| A | MQTT from the LKDS block | Documented, no wiring in the cabinet, the block is already there | Needs its operator to turn MQTT on, and firmware that has it |
| B | Listen to STEP CAN0 | Independent, all car and hall traffic | Protocol unknown, has to be decoded. Wiring in the cabinet |
| C | RS485 port of the AS380S for monitoring | Meant for monitoring, separate from the control bus | Protocol not published. Depends on the board version |
| D | CAN1 with parameter `F77` = 1, "remote intelligent diagnostics" | The controller sends data by itself, meant for remote monitoring | What it sends is not described. A changed setting in the controller. On unit A CAN1 is in use, probably by another elevator, and the effect on it is unknown |
| E | LKDS adapter ModBUS TCP/RTU, `ЛНГС.465213.274`, on the CAN bus of the LKDS block | Documented. Ethernet, status and calls. Home Assistant can read Modbus TCP | Has to be bought and connected to the block by its operator. Calls depend on the controller |

🔴 `F77` is only an idea to ask the technician or STEP about. Nobody changes it for a test.

Suggestion: A first. Keep B for what A cannot give, or if the operator refuses. That is what this config is for.

For calling the elevator, a relay contact in parallel with a hall call button is safer than sending CAN frames: the controller sees a normal button press. Installed by the technician.

## Decisions

| # | Question | Suggestion | Answer |
| --- | --- | --- | --- |
| 1 | Discovery hardware | ATOM Lite and ATOMIC CANBus Base: isolated, no terminator | Chosen by the user, 2026-12-31 |
| 2 | Final chip: C6 or C3 | C6. The C3 needs a software fix in ESP-IDF to stay silent in listen-only mode, the C6 is not on that list | Open |
| 3 | Final CAN module: SN65HVD230 | An isolated one instead. The SN65HVD230 has no isolation, survives only -4 to 16 V on the bus (the cable carries 24 V), and its boards usually have a 120 Ω resistor that would have to come off | Chosen by the user, 2026-12-31. To discuss |
| 4 | Which controller | Unit A | Unit A. Unit B is in another room. The user, 2026-12-31 |

Open questions for the user are Q4 to Q6 in the [project status](../project/Status.md#open-questions).

## Tracker

| # | Step | Status | Date |
| --- | --- | --- | --- |
| 1 | Collect manuals and facts | ✅ | 2026-12-31 |
| 2 | Write the listen-only config | ✅ Valid | 2026-12-31 |
| 3 | Compile | ✅ Compiles | 2026-12-31 |
| 4 | Answer Q4 to Q6 | 📝 | |
| 5 | Bench test with a second CAN device | 📝 | |
| 5a | [Look at the network by cable](#next-visit-look-at-the-network-by-cable) | 📝 | |
| 6 | Connect to CAN0 (technician) | 📝 | |
| 7 | Find the bit rate | 📝 | |
| 8 | Capture with markers, decode floor, direction, doors, calls | 📝 | |
| 9 | Sensors for Home Assistant | 📝 | |
| 10 | Final device | 📝 | |
| 11 | Decoding table and draft sensors for the [LKDS MQTT data](LKDS_MQTT.md) | ✅ Templates tested with the LKDS examples, not in Home Assistant | 2026-12-31 |
| 12 | Operator turns on MQTT, first real data | 📝 | |

## Next visit: look at the network by cable

Only looking, nothing is changed. With a laptop on a cable, not over Wi-Fi. The [router](Elevator.md#router) and its warnings are in the inventory.

| # | Name | Where | What to do |
| --- | --- | --- | --- |
| 1 | Free network port | Router | Plug in the laptop, not in the WAN port. ⚠️ Don't unplug any cable, don't press `WPS/Reset`. No free LAN port: stop |
| 2 | `ipconfig` | PowerShell | Note the address of the laptop and `Default Gateway` |
| 3 | `ping <elevator_net_device_ip>`, then `arp -a` | PowerShell | Both values are in `my_proj/secrets.yaml`. Compare the physical address of the device with `elevator_lkds_mac`. The same: it is the LKDS block. Don't write the address in the repo |
| 4 | The `Default Gateway` address | Browser | Log in with the router's admin password. Save a screenshot of the DHCP client list. Change nothing |
| 5 | Photos | Router and LKDS block | Which port each cable is in, and which cable goes to `U2` of the LKDS block |

Not to do: port scans of the LKDS block, a factory reset, a firmware update.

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

## Going live

### 1. Requirements

| # | Requirement | Status |
| --- | --- | --- |
| 1 | Consent of the owner and the maintenance company | 📝 |
| 2 | A technician does the wiring, elevator out of service | 📝 |
| 3 | Bench test passed (tracker 5) | 📝 |
| 4 | Wi-Fi at the cabinet, or a laptop on USB | Check |
| 5 | Power from USB, not from the elevator's 24 V | Check |

### 2. Files

| # | From (repo) | | To | Status |
| --- | --- | --- | --- | --- |
| 1 | [elevator-esp32-can.yaml](../../my_proj/elevator-esp32-can.yaml) | ➡️ | ATOM Lite, over USB | 📝 |

### 3. Steps

| # | Name | Where | What to do |
| --- | --- | --- | --- |
| 1 | `venv\Scripts\esphome.exe run my_proj\elevator-esp32-can.yaml` | PowerShell, repo root. Not Git Bash: ESP-IDF refuses it | Flash the ATOM Lite over USB, on the desk |
| 2 | 🔴 Elevator out of service, power off | Cabinet | Technician |
| 3 | JP1 `02` and JP1 `03` | Controller, top left. Not by the paper manual V1.00, there JP1 is 110 V | Measure the resistance between them: about 60 Ω. If not, stop |
| 4 | `H` ➡️ JP1 `02` (CANH0, green wire) | CAN base ➡️ controller | ⚠️ Go by the letters, not colours: STEP uses green for CANH and blue for CANL, the label of the base has blue for H and green for L |
| 5 | `L` ➡️ JP1 `03` (CANL0, blue wire) | CAN base ➡️ controller | Twisted pair with step 4, at most 3 m |
| 6 | `G` ➡️ JP1 `01` (GND) | CAN base ➡️ controller | The terminals are in use: add our wires without removing the old ones. Leave the terminal marked `X` empty |
| 7 | Power on, normal service | Cabinet | Technician. There must be no new fault, and the CAN0 light must flash as before |
| 8 | `CAN frames`, `CAN bus errors` | Home Assistant | Frames grow: the bit rate is right. Only errors grow: next value of `can_bit_rate`, then flash again |
| 9 | `venv\Scripts\esphome.exe logs my_proj\elevator-esp32-can.yaml` | PowerShell | Save the log. Press the ATOM button before each action: call, door, floor. Film the display of the controller at the same time: it shows direction, floor and doors |

**Undo:** the technician removes the three wires. Nothing is changed in the controller.

A wrong bit rate does no harm in listen-only mode. In normal mode it would destroy the traffic of the bus.

## Tests

| What | How | Result |
| --- | --- | --- |
| Config | `esphome config`, 2026.11.2 | ✅ Valid, 2026-12-31 |
| Firmware | `esphome compile`, ESP-IDF 5.5.6 | ✅ Compiles, flash 47 %, RAM 25 %, 2026-12-31. The listen-only fix is on in the build |
| On the board, on a CAN bus, on the elevator | | **Not tested** |

## To confirm

- Board name of our units (V2.0 shows `AS.T029`). The terminals match V2.0
- What is connected to CAN1 (JP2) of unit A: another elevator, maybe unit B
- Bit rate of CAN0, 11-bit or 29-bit IDs
- That the device at `elevator_net_device_ip` is the LKDS block
- Firmware version of the LKDS block
- Cell 88 of the LKDS block: is the power-off on losing the dispatcher active
- Which computer ran the captures of 2026-11-01, and if an LKDS program was running on it
- What the black power adapter at the bottom of cabinet A feeds, and where it gets its power
- If `F187` = 2 shows the CAN fault counter on the AS380S too. If yes, the technician reads it before and after connecting our device: it must not rise
- Wiring diagram of the cabinet
- Router: which port is WAN, where the four cables go, and its DHCP list
- How the LKDS error fields map to STEP fault codes
- Protocol of the RS485 port
- Present values of `F10`, `F11`, `F23`, `F35`, `F44`, `F77`, `F181` and `F187` on unit A, read by the technician, and what `F77` = 1 sends
- Whether the SN65HVD230 board of the user has a 120 Ω resistor: measure between CANH and CANL, disconnected
