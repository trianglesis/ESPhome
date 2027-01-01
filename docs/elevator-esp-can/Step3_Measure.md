# Step 3: measure, with multimeter and oscilloscope

**Status 2027-01-01: 📝 to do.** Part of the [roadmap](Elevator_Plan.md#roadmap). Before: [step 2](Step2_Prepare.md). Next, in the same visit: [step 4, capture](CAN_Dump_Plan.md).

| | |
| --- | --- |
| **Goal** | Read the settings, prove that the terminals are what we think, and find the bit rate |
| **Who** | 🔴 The technician does everything inside the cabinet. You measure only at the free end of our three wires |
| **Begin when** | [Step 1](Step1_Look.md) is closed, and the technician is there with their own rated meter |
| **Importance** | 🔴 Part A is needed for the lock. Part B is needed only for CAN |

Measuring changes no setting, but it is not fully "hands off": three wires are added to JP1. They are added with the power off, beside the existing wires.

## Tools

| Tool | Who | For |
| --- | --- | --- |
| Rated meter, CAT III | Technician | Everything that may carry 110 V, and JP9, JP10 |
| FNIRSI 2C53T on battery, two 10X probes | You | Only our three wires. See [how to use it](#using-the-fnirsi) |
| Three wires with an insulated connector | Technician connects | The tap on JP1 |
| Phone | You | Photo of every value |

## Part A: settings and the lock input

Nothing of ours is connected in this part.

| # | Name | Where | What to do | Expect |
| --- | --- | --- | --- | --- |
| A1 | 🔴 `F09`, `F26`, `F124`, `F163` | Operator panel | The technician reads and **changes nothing**. Photo of each | Factory: 1, 2, 0, 0 |
| A2 | `F10`, `F11`, `F23`, `F35`, `F44`, `F77`, `F181`, `F187` | Operator panel | The same | For decoding, and as proof of the state before us |
| A3 | 🔴 JP9 `05` | Controller | Technician looks: is it empty | Empty, as on the photo |
| A4 | 🔴 JP10 `07` to `08` | Controller, power on | Technician's meter, DC volts | About 24 V: inputs switch to `08` (0 V). About 0 V: inputs switch to `06` (24 V). [Why](Elevator.md#input-common) |
| A5 | Fault counter | `F187` | Write down the value | Compared at the end of step 4 |

### Questions for the technician

1. 🔴 Does `F124` = 2 work on this controller, and does the car first finish its trip (gap 24)?
2. 🔴 Which elevator is for firefighters, and is it linked to this one over `CAN1` (gap 27)?
3. Is there a battery levelling device (gap 28)?
4. Is there a wiring diagram we may photograph (gap 16)?

## Part B: the CAN0 bus

| # | Name | Where | What to do | Expect |
| --- | --- | --- | --- | --- |
| B1 | 🔴 Elevator out of service, power off | Cabinet | Technician, checks with their own meter | Dead |
| B2 | JP1 `02` to `03` | Controller | Ohms | About 60 Ω |
| B3 | Our three wires | JP1 `01`, `02`, `03` | Technician adds them, no old wire is removed. The free end goes out of the cabinet, away from JP4 | |
| B4 | 🔴 Power on, still out of service | Free end | Technician's meter first | A few volts DC, no 110 V |
| B5 | DC volts | Free end, FNIRSI | `02` to `01`, then `03` to `01` | About 2.6 V and 2.4 V |
| B6 | Oscilloscope | Free end, FNIRSI | [Settings](#settings), screenshots at rest | `02` goes up, `03` goes down |
| B7 | Shortest pulse | The same | Three screenshots, then [the table](#bit-rate-from-the-shortest-pulse) | The bit rate |
| B8 | Normal service | Cabinet | Technician | No new fault, light `CAN0` flashes as before |
| B9 | Busy bus | Free end | Screenshots with a hall call, a car call and a moving car | How full the bus is |

## Stop when

| Result | Then |
| --- | --- |
| ✅ A1 to A4 have values, and questions 1 and 2 an answer | The lock part is closed, also without part B |
| ✅ B2, B5 and B7 have values, three screenshots agree on one bit rate | The CAN part is closed. Go on with [step 4](CAN_Dump_Plan.md) |
| 🔴 B2 is not about 60 Ω | Write it down, connect nothing |
| 🔴 B4 or B5 shows more than 5 V | Power off, the technician removes the wires |
| 🔴 B8 shows a new fault, or the `CAN0` light stops | Power off, the technician removes the wires. No step 4 |

**Undo:** the technician removes the three wires. If step 4 follows directly, they stay until its end.
**Not to do:** port scans of the LKDS block, a factory reset, a firmware update, a computer on its `Mini USB`, unplugging `DB1`, changing any parameter.

## Using the FNIRSI

Data and limits of the device are in the [tech inventory](../ESPHome-tech.md#measuring-tools). It shows the bit rate, the levels, and which wire is CANH. It can't decode frames: that is the job of [step 4](CAN_Dump_Plan.md). It is fast enough for every bit rate below. It keeps only 1000 points per capture, so zoom in on a few bits instead of a whole frame.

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
