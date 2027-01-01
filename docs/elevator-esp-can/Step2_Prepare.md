# Step 2: prepare at home

**Status 2027-01-01: 📝 to do. All firmware is written and compiles, nothing is flashed.** Part of the [roadmap](Elevator_Plan.md#roadmap). Before: [step 1](Step1_Look.md). Next: [step 3, measure](Step3_Measure.md).

| | |
| --- | --- |
| **Goal** | Everything that can fail has already failed at home, and the bag is packed |
| **Who** | You and Claude. No elevator, no technician |
| **Begin when** | Now. Parts A, B and C don't depend on each other |
| **Importance** | 🔴 High: part B is a condition for connecting anything to CAN |

> [!IMPORTANT]
> **Bring to the next session:** ATOM Lite with the CAN base and USB cable, UTC-T01, FNIRSI, the isolated relay, the 120 Ω resistor. The user, 2027-01-01.

## Tools

| Tool | Part | Have it |
| --- | --- | --- |
| M5Stack ATOM Lite, USB cable | A, B | ✅ |
| ATOMIC CANBus Base | B | ✅ |
| [UTC-T01](../ESPHome-tech.md#usb-to-can-adapter-utc-t01) USB-CAN adapter | B, C | ✅ |
| [FNIRSI 2C53T](../ESPHome-tech.md#measuring-tools), two 10X probes | A, B | ✅ |
| 120 Ω resistor, three short wires | B | 📝 The user checks the resistor |
| Laptop with `kali-linux` and [its tools](../ESPHome-tech.md#can--network-debug-environment-kali-linux-wsl2) | B, C | ✅ |
| Relay module, isolated contact | A, step 7 | ✅ The user, 2027-01-01. 📝 Check that it switches on at high level |

## Part A: the lock device

Importance: 🔴 it is the main goal. Needs the ATOM and the relay module.

Follow the [desk test](ESP32_Lock.md#desk-test-with-the-atom). **Stop when** all 8 rows pass, the relay module doesn't click while the ATOM starts, and the multimeter shows no connection between the relay contact and the ground or supply of the ESP.

## Part B: prove that our devices are silent

🔴 No device goes near the elevator bus before it passes here. A normal CAN device confirms every frame (ACK) and reports errors, so it takes part in the bus even if it "only reads".

**Two devices are enough.** A sender that gets no ACK repeats its frame without end. So if the listener is really silent, the sender keeps repeating. If the repeating stops, the listener has answered.

Bench bus: ATOM `H`, `L`, `G` to adapter `CANH`, `CANL`, `GND`. 120 Ω between `H` and `L` at the ATOM, and the adapter's switch on `120R`. This is the only place where `120R` is allowed.

Sender: [can-bench-sender.yaml](../../my_proj/examples_dummy/can-bench-sender.yaml), 125 kbit/s, no Wi-Fi. It sends nothing after power on (red light). Each press of the button goes one further: 11-bit frames (green), 29-bit frames (blue), off (red).

🔴 **The sender stays on the desk.** Before the ATOM goes into the bag, flash the listen-only config over it and repeat B1.

| # | Test | How | Pass |
| --- | --- | --- | --- |
| B0 | The FNIRSI itself | Unplug both probes, hold `AUTO` for the baseline correction. Then 10X on probes and channels, DC, measure a battery | The voltage is right on both channels |
| B1 | ATOM: no pulse at start. Done last, or repeated last | [elevator-esp32-can.yaml](../../my_proj/elevator-esp32-can.yaml) on the ATOM, adapter disconnected. FNIRSI: CH1 to `H`, CH2 to `L`, clips to `G`, trigger `Normal`. Switch on, restart, flash | No pulse at any moment |
| B2 | Control: the test can see an ACK | ATOM with the sender, green. Adapter in **normal** mode | Each frame appears once. `candump` shows it |
| B3 | 🔴 Adapter is silent | The same, adapter in **listen-only** ([commands](CAN_Dump_Plan.md#start-listen-only)) | On the FNIRSI the frame repeats without end. The adapter's `TXD` light stays off |
| B4 | 🔴 Adapter is silent at a wrong bit rate | As B3, adapter at another bit rate | The signal looks the same as in B3 |
| B5 | 🔴 ATOM is silent | Swap roles: adapter sends with `cansend`, ATOM runs the listen-only config | The adapter's frame repeats, `ip -s -d link show can0` shows `ERROR-PASSIVE` |
| B6 | 29-bit IDs | As B2, sender on blue | `candump` shows 8 hex digits |

⚠️ In B3 to B5 the listener may show only errors and no frames. That is normal: without an ACK the frame is never complete. Receiving is tested in B2 and B6.

**Stop when** B0 to B5 pass. If B3 or B4 fails with the factory firmware, flash candleLight and repeat. If it still fails, the adapter stays at home and the ATOM does the capture.

## Part C: the laptop

There may be no internet at the cabinet, so everything is installed and rehearsed before.

| # | Name | What to do |
| --- | --- | --- |
| C1 | `usbipd` | Attach the adapter to kali once. 📝 Not tested: a warning on this laptop says that `USBPcap` needs `bind --force` |
| C2 | `sudo` | Know the kali password: `ip link` needs it |
| C3 | Capture and markers | Run the [capture commands](CAN_Dump_Plan.md#record) on the bench bus, with Wi-Fi off |
| C4 | `esphome logs` | Works with the ATOM on USB, with Wi-Fi off |
| C5 | Battery | At least 2 hours without the charger. 🔴 The adapter has no isolation, so the charger stays unplugged at the cabinet |
| C6 | Offline copies | This repo, manual V2.0, [Elevator.md](Elevator.md) |

**Stop when** C3 has written a log and a marker file with Wi-Fi off.

Not urgent, only for the final device: measure the SN65HVD230 board between CANH and CANL, not connected. About 120 Ω means that its resistor has to come off (gap 21).

## Part D: the bag

| For | Take |
| --- | --- |
| Measuring | FNIRSI charged, two 10X probes, multimeter leads |
| The tap | Three wires of different colours, `H` and `L` twisted, shorter than 3 m, with an insulated 3-pole connector at the free end. Ferrules |
| Capture | Laptop charged, UTC-T01 with its switch on `0R`, ATOM with CAN base and the **listen-only** firmware, USB cable, power bank |
| Record | Phone with a stand to film the display, paper, pen, tape for labels |
| The technician brings | Their own rated meter (CAT III), tools, access to the operator panel |

**Agree with the technician before the visit:** read the 12 parameters, add three wires to JP1, have the elevator out of service twice for a short time. Ask the questions from [step 3](Step3_Measure.md#questions-for-the-technician).

## Stop when

✅ Parts A, B and C have passed, the bag is packed and the technician has a date. Then this step is closed. Without B, you can still do [step 3](Step3_Measure.md), but not [step 4](CAN_Dump_Plan.md).
