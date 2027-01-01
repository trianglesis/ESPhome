# Route 1 — ESP lock on STEP `X16` (main)

**Status 2027-01-01: the main route. Firmware written and logic tested, not flashed. Nothing is connected to the elevator yet.**

The primary way to reach the [main goal](Elevator_Plan.md#goal): an ESP32 takes the elevator out of service on generator power by closing a dry contact on the controller's **backup-power input `X16`**, and it also **listens** on CAN0 to show the floor and doors. Ranked [route 1](Elevator_Plan.md#routes-and-priority). The direct-contact version without the ESP is [route 2](Relay_Lock.md); the LKDS route is [route 3](LKDS_Lock.md). Facts: [Elevator.md](Elevator.md#backup-power-and-locking). Roadmap and safety: [Elevator_Plan.md](Elevator_Plan.md). Gate before the installation: [step 5](Step5_Ready.md).

Configs: lock device [elevator-lock.yaml](../../my_proj/elevator-lock.yaml); listen/discovery device [elevator-esp32-can.yaml](../../my_proj/elevator-esp32-can.yaml).

## Out of service on generator power

**Decided by the user, 2027-01-01: the ESP controls it.** The contact directly from the transfer switch is kept as [route 2](Relay_Lock.md). Starting with unit A; unit B is only for reference.

The controller already has a function for this: **building backup power**. A contact on input `X16` tells it that the building runs on the generator. It returns to the base floor and stops there. When the contact opens, it works normally again. The ESP closes this contact with a relay. It sends nothing on CAN.

```text
"on generator" signal  ->  ESP32  ->  relay, dry contact  ->  X16 (JP9 05), F124 = 2, F163 = 0
                             |
                             +->  Home Assistant: state, manual control
```

### What the ESP does

| Situation | ESP | Elevator |
| --- | --- | --- |
| Grid | Relay open | Normal service |
| On the generator, signal steady for 2 s | Relay closed | Returns to the base floor, out of service |
| Grid back, signal steady for 60 s | Relay open | Normal service |
| No Wi-Fi, no Home Assistant | The same: the decision is made in the ESP | The same |
| ESP without power or broken | Relay open | Normal service (user, 2027-01-01). The generator is **not** protected. Home Assistant alerts the manager |
| ESP restarts while on the generator | Relay open until it has started and read the signal for 2 s | May take a call in this time. To be tested |

The times are suggestions. Manual control in Home Assistant: `Auto`, `Out of service`, `Normal service`. After a restart always `Auto`.

### What it needs

| Part | Requirement |
| --- | --- |
| Signal | From the transfer switch, or a relay that detects the grid. Open, see [gap 25](Elevator_Plan.md#gaps) |
| Relay | One per elevator, normally open contact, no voltage from us. It must not switch while the ESP starts |
| Power for the ESP | A supply that the generator feeds too. With a small battery backup it is ready before the elevator starts again |
| Number of devices | One per machine room. Each needs the signal by wire, not only over Wi-Fi |
| Config | `reboot_timeout: 0s`, all logic on the device |

### Where the ESP connects (unit A)

A close photo of unit A (2027-01-01) with the points marked — 1 JP1 (listen), 2 JP9/X16 (relay), 3 DB1 (LKDS, do not unplug), 4/5/6 do-not-touch. Full size and zoom crops: [wiring_preview.html](wiring_preview.html).

[![Unit A board with the connection points marked](unit-a-controller-marked.jpg)](wiring_preview.html)

> [!WARNING]
> Photo read again 2027-01-01: **JP9 05 (`X16`) has no wire**, so it looks free. The technician confirms it in [step 3](Step3_Measure.md). If it is taken after all, use the elevator-locking input. JP1 (CAN0) has wires in 01 to 03, ours are added beside them.

| Job | Terminal | Signal | Confirmed | Notes |
| --- | --- | --- | --- | --- |
| Listen | JP1 01 | `GND` | ✅ unit A | Ground reference for the CAN transceiver |
| Listen | JP1 02 | `CANH0` | ✅ | Car and hall traffic |
| Listen | JP1 03 | `CANL0` | ✅ | |
| Control (lock) | JP9 05 | `X16` backup-power input | ⏳ empty on the photo | The relay dry contact closes here |
| Control return | JP10 `08` (0 V) or `06` (24 V) | [input common](Elevator.md#input-common) | 📝 gap 36 | The other side of the dry contact. It is the elevator's own voltage, so the relay contact must be isolated from the ESP |
| Power | — | 5 V USB, generator-fed | 📝 | 🔴 Never the elevator's 24 V |

Terminals to check at the visit, because one may serve instead of or beside `X16`:

- **Is `X16` (JP9 05) free?** If it is already used for emergency levelling, use the **elevator-locking input** instead: a key-switch contact on a hall-display board, or a redefinable input set to function 7. See [ways to do it](#ways-to-do-it).
- **Transfer-switch contact:** a free "on generator" dry contact, for [route 2](Relay_Lock.md) or as the real source of the signal (gap 25).
- **The return terminal** for the relay contact: JP10 `08` or `06`, see [input common](Elevator.md#input-common). `F26` only sets normally open or closed.

🔴 Never the relay on JP4 or JP5 (110 V safety circuit, high voltage) — see [safety rules](Elevator_Plan.md#safety-rules). Connection diagrams for all three routes: [Elevator_Plan.md](Elevator_Plan.md#connection-diagrams).

### Firmware

| File | What |
| --- | --- |
| [elevator-lock.yaml](../../my_proj/elevator-lock.yaml) | The device: M5Stack ATOM Lite, relay on GPIO26, signal on GPIO32 (Grove socket) |
| [elevator-lock-logic.yaml](../../my_proj/elevator-lock-logic.yaml) | The logic, used by the device and the test |
| [elevator-lock-test.yaml](../../my_proj/examples_dummy/elevator-lock-test.yaml) | Automatic test without hardware |
| [ha_elevator_lock.yaml](ha_elevator_lock.yaml) | Draft alerts for the manager: ESP failed, manual control forgotten |

⚠️ `desk_test: "true"` is set: the button of the ATOM stands in for the generator signal. It has to be `"false"` before the device goes to the elevator. Home Assistant shows it as `Desk test mode`.

⚠️ A broken signal wire looks like "grid", so the elevator would stay in service. The `Out of service command` in Home Assistant is what we tell the elevator, not proof that it obeyed.

#### Desk test with the ATOM

Nothing is connected to the elevator. No relay is needed: the light of the ATOM shows its state.

**1. Requirements:** ATOM Lite, USB cable, Wi-Fi of `wifi_ssid`. **2. Files:** none to copy.

**3. Steps**

| # | Name | Where | What to do |
| --- | --- | --- | --- |
| 1 | `venv\Scripts\esphome.exe run my_proj\elevator-lock.yaml` | PowerShell, repo root | Choose the USB port. It flashes, then shows the log |
| 2 | Button | ATOM | Press. The log says `DESK TEST: generator signal on`, after 2 s `OUT OF SERVICE`, the light is red |
| 3 | Button | ATOM | Press. After 60 s `NORMAL SERVICE`, the light is green |
| 4 | GPIO32 to GND | Grove socket, white and black wire | Bridge them: the same as step 2. This is the real input |
| 5 | Wi-Fi off | Router or phone hotspot | Repeat steps 2 and 3. They work the same, and the ATOM doesn't restart after 15 minutes |
| 6 | `Control mode` | Home Assistant, device `Elevator lock` | Try `Out of service`, `Normal service`, `Auto` |
| 7 | GPIO26 | FNIRSI to GND, `Single` trigger | Restart the ATOM: there must be no pulse that would switch the relay |
| 8 | USB cable | ATOM | Unplug for 3 minutes. Home Assistant shows the device as unavailable, the alert comes if it is installed |

### Ways to do it

How the ESP (or route 2) takes the elevator out of service. The route-level comparison is in [Elevator_Plan.md](Elevator_Plan.md#routes-and-priority).

| # | Way | For | Against |
| --- | --- | --- | --- |
| 1 | ESP relay on the **backup power input** `X16`, `F124` = 2, `F163` = 0 | Made for this case. One contact, two parameters | `X16` may already be used for emergency levelling. How it treats car calls is not described. Values of `F124` are from the older manual |
| 2 | ESP relay on the **elevator locking** input | The behaviour is described in full: passengers finish their trip first | Needs the lock input of a hall board, or a spare input. It may already have a key switch |
| 3 | [LKDS block or its Modbus adapter](LKDS_Lock.md) | Already there | A lock command is not confirmed. Depends on the operator and the network, which can be down in a blackout |
| ❌ | Inspection ("maintenance") switch | | 🔴 Takes the car out of automatic mode, also between floors with people inside |
| ❌ | Cutting the power, safety circuit, contactors, `X29` base blocking | | 🔴 Stops the car where it is, people are trapped |
| ❌ | CAN frames | | 🔴 Protocol unknown, can disturb the car and door traffic |

Suggestion: way 1, and way 2 if the technician finds `X16` in use.

### Rules for the design

1. **The ESP decides alone.** Wi-Fi and Home Assistant only show the state and allow manual control: in a blackout the network may be down.
2. **The signal means "the load is on the generator"**, not "the grid is there". The grid can be back before the switch changes over.
3. **Dry contact only**, isolated from the transfer switch. No voltage from us on the input.
4. **People first:** the car must reach a floor and open the doors before it goes out of service. So the generator has to carry at least one trip, for several elevators one after another.
5. **Fire functions stay first.** The elevator for firefighters and evacuation is a different one and stays in service. The maintenance company confirms which one it is. On ours, fire return must still work.
6. A labelled bypass switch in the cabinet between relay and input, so that the technician can switch the function off without the ESP.
7. The technician sets the parameters and does the wiring. Old values are written down first.

### Test, with the technician

| # | Case | Expected |
| --- | --- | --- |
| 1 | Contact on, car empty at another floor | Goes to the base floor, takes no calls |
| 2 | Contact on during a trip with a person inside | Stops at a floor, doors open, the person can get out |
| 3 | Contact off | Takes calls again without a reset |
| 4 | Contact on and off quickly, several times | No fault, no stop between floors |
| 5 | Fire return while the contact is on | Fire return works |
| 6 | ESP loses power, and restarts, while the contact is on | Elevator goes back to normal service without a fault, then out of service again when the ESP is ready |
| 6a | Wi-Fi and Home Assistant off | Cases 1 to 3 work the same |
| 7 | Real change to the generator and back | As 1 to 3. Generator holds the load of the return trip |

## CAN listen and discovery

The lock does not need CAN. Listening on CAN0 is a second, independent job of the ESP: it shows the floor and the doors in Home Assistant and, later, confirms the elevator obeyed. It can wait. The data-source options (MQTT vs CAN vs RS485) are compared in [Ways to get the data](Elevator_Plan.md#ways-to-get-the-data).

Config: [elevator-esp32-can.yaml](../../my_proj/elevator-esp32-can.yaml), `esp32_can` in `LISTENONLY`. Measuring the bus and finding the bit rate: [Using the FNIRSI](Step3_Measure.md#using-the-fnirsi) and [Step 3, part B](Step3_Measure.md#part-b-the-can0-bus).

For calling the elevator (later, not a current goal), a relay contact in parallel with a hall call button is safer than sending CAN frames: the controller sees a normal button press. Installed by the technician.

### Going live: connect to CAN0

🔴 Only with the technician, elevator out of service. First close [step 2, part B](Step2_Prepare.md#part-b-prove-that-our-devices-are-silent) and [step 3](Step3_Measure.md).

#### 1. Requirements

| # | Requirement | Status |
| --- | --- | --- |
| 1 | Consent of the owner and the maintenance company | ✅ The user, 2027-01-01 |
| 2 | A technician does the wiring, elevator out of service | 📝 |
| 3 | Bench test passed (tracker 5) | 📝 |
| 4 | Wi-Fi at the cabinet, or a laptop on USB | Check |
| 5 | Power from USB, not from the elevator's 24 V | Check |

#### 2. Files

| # | From (repo) | | To | Status |
| --- | --- | --- | --- | --- |
| 1 | [elevator-esp32-can.yaml](../../my_proj/elevator-esp32-can.yaml) | ➡️ | ATOM Lite, over USB | 📝 |

#### 3. Steps

| # | Name | Where | What to do |
| --- | --- | --- | --- |
| 1 | `venv\Scripts\esphome.exe run my_proj\elevator-esp32-can.yaml` | PowerShell, repo root. Not Git Bash: ESP-IDF refuses it | Set `can_bit_rate` to the [measured value](Step3_Measure.md#using-the-fnirsi), then flash the ATOM Lite over USB, on the desk |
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

## Tests and gaps

The consolidated [tests](Elevator_Plan.md#tests) and [gaps](Elevator_Plan.md#gaps) are in the shared plan. In short: the lock logic passed the automatic test; nothing is tested on the board, the bus or the elevator; and still open are the side of the input common (gap 36), and if `F124`=2 behaves on the AS380S as the older manual says (gap 24). `X16` looks free on the photo (gap 23).
