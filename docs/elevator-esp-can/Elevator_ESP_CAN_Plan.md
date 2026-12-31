# Elevator ESP CAN: plan

**Status 2026-12-31: research done and rechecked, listen-only discovery config written. Nothing is connected to the elevator yet. Next: the [preparation at home](#next-visit), then the visit.**

Facts (terminals, voltages, LKDS data) and sources are in [Elevator](Elevator.md). Pins of the ESP boards are in the [tech inventory](../ESPHome-tech.md).

## Goal

User, 2026-12-31: a controller for the elevator, an ESP device with CAN. First a discovery and proof-of-concept device: M5Stack ATOM Lite with the ATOMIC CANBus Base. When it proves itself, the final device: ESP32-C6 or C3 with an SN65HVD230 CAN module. The elevator controller is a STEP AS380S.

Config: [elevator-esp32-can.yaml](../../my_proj/elevator-esp32-can.yaml)

## Safety rules

🔴 An elevator carries people. These rules apply to every step.

1. **Listen only.** The config uses `mode: LISTENONLY`. The CAN0 bus carries the car commands, hall calls and door signals. A wrong frame or a disturbed bus can stop the elevator (fault 08) or make it act.
2. **Only a qualified elevator technician opens the cabinet and connects the wires**, with the elevator out of service and the consent of its owner.
3. **CAN0 is JP1: 02 = CANH0, 03 = CANL0, 01 = GND.** For unit A the photo and manual V2.0 agree, see [Our units](Elevator.md#our-units). Unit A only: nothing is connected to unit B. The cover has no signal names. 🔴 JP4, a few centimetres to the right, is the 110 V AC safety circuit. Use only manual V2.0 for wiring: in the paper manual V1.00, JP1 is the 110 V circuit, and on other AS380 boards JP4 is CAN. The technician checks JP1 with **their own rated meter** before connecting: a few volts DC to GND, no 110 V. Our FNIRSI has no CAT rating, so it is not for this check.
4. **Never connect the 24 V wire (TXV+) to the ESP or the CAN module.** It is in the same 4-wire cable.
5. **No 120 Ω resistor on our device.** The bus already has its two.
6. **Never unplug the CAN connector of a running elevator.**
7. Never unplug, restart or reset the LKDS block: it is wired to the module that switches the elevator's contactor.
8. The FNIRSI touches only our three wires from JP1 01, 02 and 03, see [how to use it](#using-the-fnirsi). Its signal generator is never connected to the elevator.
9. Never touch the safety circuit, door locks, brake or inspection inputs, or the orange cable of unit B (probably the fire alarm).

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
| 5 | The device restarts every 15 minutes without Home Assistant, see [gap 9](#gaps) | Set `reboot_timeout: 0s` for `api` and `wifi` | Open |

Open questions for the user are Q4 to Q6 in the [project status](../project/Status.md#open-questions).

## Tracker

| # | Step | Status | Date |
| --- | --- | --- | --- |
| 1 | Collect manuals and facts | ✅ | 2026-12-31 |
| 2 | Write the listen-only config | ✅ Valid | 2026-12-31 |
| 3 | Compile | ✅ Compiles | 2026-12-31 |
| 4 | Answer Q4 to Q6 | 📝 | |
| 5 | Bench test with a second CAN device | 📝 | |
| 5a | [Next visit](#next-visit), part 1: look, photos, network by cable | 📝 | |
| 5b | [Next visit](#next-visit), part 2: measure CAN0 with the technician | 📝 | |
| 6 | Connect to CAN0 (technician) | 📝 | |
| 7 | Find the bit rate: with the oscilloscope in step 5b, then confirm with the ATOM | 📝 | |
| 8 | Capture with markers, decode floor, direction, doors, calls | 📝 | |
| 9 | Sensors for Home Assistant | 📝 | |
| 10 | Final device | 📝 | |
| 11 | Decoding table and draft sensors for the [LKDS MQTT data](LKDS_MQTT.md) | ✅ Templates tested with the LKDS examples, not in Home Assistant | 2026-12-31 |
| 12 | Operator turns on MQTT, first real data | 📝 | |

## Next visit

Part 1 is only looking and needs no technician, as long as nothing in the cabinet is touched. Part 2 is done only with the technician. If there is no technician, do part 1 and stop.

### 1. Requirements

| # | Requirement | Status |
| --- | --- | --- |
| 1 | Consent of the owner and the maintenance company (Q6) | 📝 Needed for part 2 |
| 2 | Technician present, with their own rated meter (CAT III) | 📝 Needed for part 2 |
| 3 | The operator has answered: cell 88, firmware, MQTT (Q5) | 📝 Best before the visit |
| 4 | FNIRSI charged, both probes tested at 10X, [bench test](#at-home-before-the-visit) done | 📝 |
| 5 | Laptop with network cable, admin password of the router, `my_proj/secrets.yaml` at hand | 📝 |
| 6 | Three wires for JP1: H and L as a twisted pair, G, in different colours, shorter than 3 m, with an insulated 3-pole connector at the free end | 📝 |

### 2. Files

None to copy for this visit. The ATOM is connected only in [Going live](#going-live).

### 3. Steps

#### At home, before the visit

| # | Name | Where | What to do |
| --- | --- | --- | --- |
| 1 | Model label | FNIRSI | Read whether it is a `2C53T` or a `2C23T`, and tell Claude |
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
| 6 | Wiring diagram | Cabinet door, machine room | Photograph every page, if there is one |
| 7 | Power supply, black adapter | Cabinet, left and bottom | Photo of the labels, and where the adapter's cables go |
| 8 | Cables | Router and LKDS block | Which port each cable is in, which cable goes to `U2` of the LKDS block |
| 9 | Free network port | Router | Plug in the laptop, not in the WAN port. ⚠️ Don't unplug any cable, don't press `WPS/Reset`. No free LAN port: stop |
| 10 | `ipconfig` | PowerShell | Note the address of the laptop and `Default Gateway` |
| 11 | `ping <elevator_net_device_ip>`, then `arp -a` | PowerShell | Compare the physical address with `elevator_lkds_mac` in the secrets. The same: it is the LKDS block. Don't write the address in the repo |
| 12 | The `Default Gateway` address | Browser | Log in, save a screenshot of the DHCP client list. Change nothing |
| 13 | Mobile signal, sockets | Room | Is there internet for the laptop, and a socket for the USB power supply |

#### Part 2: measure CAN0, with the technician

| # | Name | Where | What to do |
| --- | --- | --- | --- |
| 1 | `F187`, then `F10`, `F11`, `F23`, `F35`, `F44`, `F77`, `F181` | Operator panel of the controller | 🔴 The technician reads and changes nothing. Photo of each value |
| 2 | 🔴 Elevator out of service, power off | Cabinet | Technician. Makes sure it is off with their own meter |
| 3 | JP1 `02` to `03` | Controller | FNIRSI, ohms chosen by hand. About 60 Ω. If not, note the value and stop |
| 4 | Our three wires | JP1 `01`, `02`, `03` | The technician adds them without removing the old ones. The free end goes out of the cabinet, away from JP4 |
| 5 | 🔴 Power on, still out of service | Connector at the free end | The technician checks with their own meter: no 110 V, only a few volts DC |
| 6 | DC volts | Same place, FNIRSI | `02` to `01`, then `03` to `01`. Expected about 2.6 V and 2.4 V. More than 5 V: stop |
| 7 | Oscilloscope | Same place, FNIRSI | See [below](#using-the-fnirsi). Save screenshots |
| 8 | Normal service | Cabinet | Technician. No new fault, `CAN0` flashes as before |
| 9 | Screenshots while calling | Connector | At rest, then with a hall call, a car call and a moving car. Shows how busy the bus is |
| 10 | 🔴 End | Cabinet | Power off. The technician removes the wires, or insulates and fixes the free end and agrees that it stays. Then normal service, and `F187` = 2 again if it was used |

**Undo:** the technician removes the three wires. No setting is changed.
**Not to do:** port scans of the LKDS block, a factory reset, a firmware update, a computer on its `Mini USB`, unplugging `DB1`.
**Afterwards:** give Claude the photos, videos, screenshots and values. Private values go to the secrets, the rest to [Elevator](Elevator.md), and the bit rate into the config.

## Using the FNIRSI

Data and limits of the device are in the [tech inventory](../ESPHome-tech.md#measuring-tools). It shows the bit rate, the levels, and which wire is CANH. It can't decode frames: that is the job of the ATOM. Both models are fast enough for every bit rate below.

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
| 1 | `venv\Scripts\esphome.exe run my_proj\elevator-esp32-can.yaml` | PowerShell, repo root. Not Git Bash: ESP-IDF refuses it | Set `can_bit_rate` to the [measured value](#using-the-fnirsi), then flash the ATOM Lite over USB, on the desk |
| 2 | 🔴 Elevator out of service, power off | Cabinet | Technician |
| 3 | JP1 `02` and JP1 `03` | Controller, top left. Not by the paper manual V1.00, there JP1 is 110 V | Measure the resistance between them: about 60 Ω. If not, stop |
| 4 | `H` ➡️ JP1 `02` (CANH0, green wire) | CAN base ➡️ controller | ⚠️ Go by the letters, not colours: STEP uses green for CANH and blue for CANL, the label of the base has blue for H and green for L |
| 5 | `L` ➡️ JP1 `03` (CANL0, blue wire) | CAN base ➡️ controller | Twisted pair with step 4, at most 3 m |
| 6 | `G` ➡️ JP1 `01` (GND) | CAN base ➡️ controller | The terminals are in use: add our wires without removing the old ones. Leave the terminal marked `X` empty |
| 7 | Power on, normal service | Cabinet | Technician. There must be no new fault, and the CAN0 light must flash as before |
| 8 | `CAN frames`, `CAN bus errors` | Home Assistant, or the USB log if there is no Wi-Fi | Frames grow: the bit rate is right. Only errors grow: next value of `can_bit_rate`, then flash again |
| 9 | `venv\Scripts\esphome.exe logs my_proj\elevator-esp32-can.yaml` | PowerShell | Save the log. Press the ATOM button before each action: call, door, floor. Film the display of the controller at the same time: it shows direction, floor and doors |

**Undo:** the technician removes the three wires. Nothing is changed in the controller.

A wrong bit rate does no harm in listen-only mode. In normal mode it would destroy the traffic of the bus.

## Tests

| What | How | Result |
| --- | --- | --- |
| Config | `esphome config`, 2026.11.2 | ✅ Valid, 2026-12-31 |
| Firmware | `esphome compile`, ESP-IDF 5.5.6 | ✅ Compiles, flash 47 %, RAM 25 %, 2026-12-31. The listen-only fix is on in the build |
| On the board, on a CAN bus, on the elevator | | **Not tested** |

## Gaps

Rechecked 2026-12-31 against the manuals, the LKDS documents and the config. "Blocks" says what can't be done without the answer.

| # | What we don't know | Blocks | How to find out |
| --- | --- | --- | --- |
| 1 | Consent of the owner and the maintenance company (Q6) | Everything in the cabinet | Ask them |
| 2 | Bit rate of CAN0. Not in the manuals, not found on the internet | Capture | Oscilloscope, [visit part 2](#next-visit) |
| 3 | 11-bit or 29-bit IDs, meaning of the data | Sensors from CAN | Capture with the ATOM and markers |
| 4 | Which wire is really CANH: the manuals give different colours, and on unit A 01 and 03 of JP1 are both blue | Connecting | Terminal number, then the oscilloscope |
| 5 | That our ATOM stays silent while it starts, restarts and is flashed | 🔴 Connecting | Silence test at home |
| 6 | Cell 88 of the LKDS block: does it switch the elevator off when the network is lost | 🔴 Any work on the router or its cables | Operator (Q5) |
| 7 | Firmware version of the LKDS block, and if the operator turns on MQTT | Way A, the easiest one | Operator (Q5) |
| 8 | Is the device at `elevator_net_device_ip` the LKDS block. Which computer ran the captures of 2026-11-01 | Network part | Visit part 1. The user, for the computer |
| 9 | The config restarts the device after 15 minutes without Home Assistant, the default of `api` and `wifi` in ESPHome 2026.11.2. There may be no Wi-Fi at the cabinet | Long captures | Decision 5 |
| 10 | Can the USB log keep up. Our estimate: at 115200 baud about 150 frames per second, a busy bus can have more | Complete captures | `CAN frames missed`, and the traffic seen on the oscilloscope |
| 11 | Wi-Fi, internet and a socket at the cabinet | Way of capturing | Visit part 1 |
| 12 | What is on CAN1 (JP2) of unit A: another elevator, maybe unit B | Way D, and understanding calls of a pair | Light `CAN1`, `F23`, `F181` |
| 13 | Which elevator is unit A | Name in Home Assistant | Visit part 1 |
| 14 | Values of `F10`, `F11`, `F35`, `F44`, `F77` | Floor numbers in the data | Technician reads them |
| 15 | Does `F187` = 2 show the CAN fault counter on the AS380S too | Proof that our device does no harm | Technician reads it, before and after |
| 16 | Wiring diagram. Purpose of `KMZ` and `KAY`, colour of the `KAP` light, what the black adapter feeds | Nothing | Visit part 1 |
| 17 | Router: which port is WAN, where the four cables go, DHCP list | Network part | Visit part 1 |
| 18 | How the LKDS error fields map to STEP fault codes, and which fields our block fills in | Fault sensor | First real MQTT data |
| 19 | Protocol of the RS485 port, what `F77` = 1 sends | Ways C and D | Ask STEP or the technician |
| 20 | Board name (V2.0 shows `AS.T029`) | Nothing, the terminals match V2.0 | Only if the technician opens the cover |
| 21 | Is there a 120 Ω resistor on the user's SN65HVD230 board | Final device | Multimeter, at home |
| 22 | Which FNIRSI model the user has (Q13) | Nothing, both are enough | Label |
