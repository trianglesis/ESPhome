# Danger path: ESP32 → CAN (capture, and theoretical control)

**Status 2027-01-01: theoretical exploration only, saved to recheck later. This is NOT the project's plan.** The approved design is listen-only on CAN + control via the `X16` relay ([ESP32_Lock.md](ESP32_Lock.md)); transmitting on the STEP CAN is ruled out (❌, see [Elevator_Plan.md](Elevator_Plan.md#routes-and-priority)). This page records the theoretical way to (a) capture the STEP CAN buses with an ESP32 to reverse-engineer the protocol, and (b) which JP terminals to tap — and, hypothetically, to transmit on later. Facts: [Elevator.md](Elevator.md).

> [!CAUTION]
> **Why this is the "danger path".** The dangerous part is **transmitting** on the STEP CAN buses (JP1/JP2). CAN0 is a **life-safety bus**: a wrong frame — or `NORMAL` mode opened at the wrong bit rate — can **stop the car (fault 08), make it move, or jam the doors**, with people inside and no undo. That is why the project **never leaves `LISTENONLY`** and never switches the ESP to `NORMAL`.
>
> **Listening is allowed; controlling is not.** A device that is really silent doesn't disturb the bus. "Really silent" has to be [proven on the bench](Step2_Prepare.md#part-b-prove-that-our-devices-are-silent) first: a setting alone is not proof. Everything about *sending* on this page is kept only as a **record of what not to do** and why. Control stays on the documented `X16` relay ([route 1](ESP32_Lock.md)) — no CAN transmit is ever needed.
>
> 🔴 Never touch JP4 (110 V safety), JP5 (HV brake/contactor) or DB1 (LKDS link).

## Part 1 — Capturing CAN with an ESP32 to understand the protocol

### Hardware (already in the project)

- The ESP32 has a built-in TWAI (CAN) controller; ESPHome exposes it as `esp32_can`.
- Transceiver options:
  - M5Stack ATOM Lite + ATOMIC CANBus Base (isolated CA-IS3050G, no 120 Ω terminator) — the discovery device.
  - ESP32-C6/C3 + SN65HVD230 module (its board usually has a 120 Ω resistor that must come off).

### The tap (listen-only on CAN0)

| ESP / CAN base | STEP JP1 | Signal |
| --- | --- | --- |
| `G` | JP1 01 | `GND` |
| `H` | JP1 02 | `CANH0` |
| `L` | JP1 03 | `CANL0` |
| — | JP1 04 | `ADDMODE` (leave empty) |

No 120 Ω terminator on our side — the bus should already have its two (about 60 Ω between 02 and 03, not measured yet).

### Protocol-recovery procedure

1. Find the bit rate first (scope on JP1 02/03, shortest pulse width), or brute-force the usual rates (50k / 100k / 125k / 250k / 500k / 800k / 1000k) and pick the one where frames grow but errors stay 0.
2. Flash `esp32_can` in `LISTENONLY` with the measured `can_bit_rate` (the existing `elevator-esp32-can.yaml`).
3. Capture frames (ID + data + timestamp) to the USB log or into Home Assistant via `canbus`.
4. Correlate against the display (documented in [Elevator.md](Elevator.md#display)): direction `U`/`d`/`-`, floor, doors `][`/`[]`.
5. Mark events: press the ATOM button before each hall/car call and door action; film the display simultaneously.
6. Classify frames: periodic status broadcasts (repeating IDs), call frames, door/floor changes.
7. Diff the data bytes to isolate fields (floor, direction, door state, call registration); use `F10`/`F11` to map raw floor → shown floor.

## Part 2 — Which JP for dumping all CAN, and for later control

The STEP has two CAN buses. "All elevator CAN" = both.

| JP | Bus | Pins | Carries | Dump? | Control later (theoretical)? |
| --- | --- | --- | --- | --- | --- |
| JP1 | CAN0 | 01 GND, 02 CANH0, 03 CANL0, 04 ADDMODE (empty) | car + hall calls, doors, floor, status | ✅ main tap | ✅ same pins (bidirectional) — 🔴 |
| JP2 | CAN1 | 01 GND, 02 CANH1, 03 CANL1 | parallel / group control | ✅ second tap | ✅ same pins (theoretical) |
| JP3 | CAN1 / RS485 | 485A+, 485B- (empty on unit A) | same CAN1 bus + RS485 monitoring | ◻️ redundant CAN1 tap; RS485 monitoring only | ⚠️ RS485 ≠ control |
| 🔴 JP4 | — | 01–07 | 110 V AC safety circuit | never | never |
| 🔴 JP5 | — | 01–05 | high-voltage brake / contactor | never | never |
| 🔴 DB1 | serial | 9-pin | hand-held operator / LKDS link | don't unplug | not ours |

- Dump all elevator CAN = tap JP1 (CAN0) + JP2 (CAN1). JP3 is the same CAN1 bus (and empty, so a convenient second tap) plus RS485 monitoring pins.
- Control later = same JP1/JP2 pins (CAN is bidirectional). Theoretically switch `LISTENONLY` → `NORMAL` and transmit once the protocol is decoded.

## The safety line

Theoretically ESP32→CAN control is possible on JP1/JP2 after decoding, but this project rules it out:

- A wrong frame on CAN0 can stop the car (fault 08) or make it move — a life-safety bus.
- In `NORMAL` mode a wrong bit rate destroys the bus traffic (in `LISTENONLY` it is harmless).
- The controller already has a documented, safe control input `X16` (backup power), used by route 1 via a relay — no CAN transmit needed.

So: listen-only on JP1 (+JP2) to decode; control stays on the `X16` relay.

## Appendix — review of a 4-step "CAN-monitor-then-lock" idea (2027-01-01)

A review of the idea to first decode the CAN buses, then use the decoded state to decide when to lock `X16`.

### 1. Dump all CAN to understand the protocol (no control yet)

✅ Agree. This is the listen-only plan. Naming fix: the buses are **CAN0 = JP1** (car + hall traffic) and **CAN1 = JP2** (parallel/group) — not "CAN1,2". "All" = JP1 + JP2; JP3 is the same CAN1 bus plus RS485 (empty, so an easy second tap for CAN1).

### 2. After decoding, monitor state + usage statistics, understand when in use

✅ Agree, with a shortcut. Most of this does **not** need CAN decoding: **LKDS MQTT (Way A)** already gives floor, doors, mode, load %, and usage counters (main/door drive starts + runtime, `tag5`) once the operator turns MQTT on. CAN adds the raw car/hall traffic (who pressed what) on top of that.

### 3. Lock `X16` (JP9-05) when the elevator is in standby → ignore commands and stay standby

⚠️ Right idea, two corrections:

- **`X16` does not "remain in standby".** With `F124=2, F163=0`, closing the contact means "building on backup power": the controller **parks the car first** (returns to base if empty; stops at a floor and opens doors to let people out if occupied), *then* goes out of service and ignores calls (status code 25). It never locks the car in place mid-run — "people first".
- **Don't gate the relay on CAN-detected standby.** The `X16` function already finishes the current trip gracefully on its own. Coupling the lock to an undecoded (and possibly misread) CAN state adds risk. The project drives the relay from the **"on generator" signal** and lets the controller do the graceful part.

Optional nuance: if the goal is literally "ignore new commands and end in standby", the **elevator-locking input** (function 7 / key switch) is the semantically exact function ("deletes hall calls, finishes car calls, parks, out of service"). `X16` backup-power is the project's choice because it is *made* for generator mode. Both park gracefully; neither locks in place.

### 4. When grid is back → unlock `X16` → elevator resumes commands

✅ Correct. Opening the relay (X16 opens) returns normal service; it takes calls again without a reset. Two refinements:

- **Debounce:** keep the relay closed until the grid has been back steadily for ~60 s (no flapping on a short outage).
- **Fail-safe:** the relay is normally-open, so "ESP dead → relay open → elevator usable again" (good for people; the generator is then unprotected, so Home Assistant alerts the manager).

### Bottom line

The 4 steps are the project's plan in a "smart-sequenced" form. The one real correction: **don't make the lock wait on CAN-detected standby** — close `X16` on the "on generator" signal and let `X16`'s own "park then stop" do the graceful part; keep CAN (steps 1–2) as a *separate* monitoring/confirmation layer, not the trigger.
