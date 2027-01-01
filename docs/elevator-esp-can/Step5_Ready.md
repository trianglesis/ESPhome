# Step 5: what we have, and when the lock may be installed

**Status 2027-01-01: 📝 not ready: steps 1 to 3 are open.** Part of the [roadmap](Elevator_Plan.md#roadmap). This page is the gate between collecting and installing. The installation itself is in [ESP32_Lock.md](ESP32_Lock.md).

| | |
| --- | --- |
| **Goal** | One look shows if we can start with the park-lock |
| **Who** | You, Claude and the technician |
| **Begin when** | Steps 1 to 3 are closed. Step 4 is **not** needed for the lock |
| **Tools** | None, only the results |

## What we will have

| From | Result | Used for |
| --- | --- | --- |
| [Step 1](Step1_Look.md) | Photos of the terminals, labels of transfer switch, generator and motor | Wiring of the relay, source of the signal |
| [Step 2](Step2_Prepare.md) | Lock device tested on the desk, both CAN devices proven silent | Installing without surprises |
| [Step 3](Step3_Measure.md) | Old values of 12 parameters, side of the input common, bit rate | Setting up `X16`, undo, capture |
| [Step 4](CAN_Dump_Plan.md) | Raw logs, decoding table, DBC file | Floor and doors in Home Assistant, proof that the elevator obeyed |

## Gate: may we install the lock

All 🔴 rows need a yes. One no means: don't install.

| # | Question | Gap | From | Answer |
| --- | --- | --- | --- | --- |
| 1 | 🔴 `X16` is free, or the other input is chosen | 23 | Steps 1, 3 | ⏳ Empty on the photo, technician confirms |
| 2 | 🔴 We know which terminal is the other side of the contact | 36 | Steps 1, 3 | 📝 |
| 3 | 🔴 The old values of `F09`, `F26`, `F124`, `F163` are written down | 23 | Step 3 | 📝 |
| 4 | 🔴 The technician confirms `F124` = 2 and agrees to set it | 24 | Step 3 | 📝 |
| 5 | 🔴 Unit A is not the firefighters' elevator. The effect on a linked elevator is known | 27 | Steps 1, 3 | ⏳ Another one is for that (user, 2027-01-01). The link is open |
| 6 | 🔴 The generator can carry one trip | 26 | Step 1 | 📝 |
| 7 | 🔴 There is a signal "on generator" | 25 | Step 1 | 📝 |
| 8 | 🔴 The desk test passed, `desk_test` is `"false"` | | Step 2 | 📝 |
| 9 | 🔴 The relay contact is isolated from the ESP, and a labelled bypass switch is there | | Step 2 | 📝 |
| 10 | Decoded CAN data, or the LKDS status, shows that the elevator obeyed | 30 | Step 4 | Later. Until then look at the display |

## Order of the installation

Each row is done only if the one before passed. Details: [design rules](ESP32_Lock.md#rules-for-the-design), [test with the technician](ESP32_Lock.md#test-with-the-technician).

1. The technician sets `F124` = 2. Nothing is connected yet.
2. The technician closes `X16` **by hand** with a short wire, car empty. The light of `X16` goes on, status code 25, the car parks at the base floor. This proves the function without our device.
3. The wire is removed: normal service without a reset.
4. Relay and bypass switch are connected, the ESP is switched by hand from Home Assistant.
5. The generator signal is connected, test with the real generator.

## Stop when

✅ All 🔴 rows have a yes: this topic is closed and the work goes on in [ESP32_Lock.md](ESP32_Lock.md). If row 4 is a no, take the [elevator-locking input](ESP32_Lock.md#ways-to-do-it). If row 6 or 7 is a no, solve that first: no wiring in the cabinet makes sense before.
