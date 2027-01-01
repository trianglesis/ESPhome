# Step 4: capture CAN, read only

**Status 2027-01-01: 📝 method written and corrected, firmware choice decided, nothing captured yet.** Part of the [roadmap](Elevator_Plan.md#roadmap). Before: [step 3, measure](Step3_Measure.md). Next: [step 5, ready](Step5_Ready.md).

| | |
| --- | --- |
| **Goal** | Record the traffic of CAN0 while we do known actions, then decode floor, direction, doors and calls at home |
| **Who** | The technician connects. You run the laptop |
| **Begin when** | 🔴 [Part B of step 2](Step2_Prepare.md#part-b-prove-that-our-devices-are-silent) passed, and the bit rate is known from step 3 |
| **Importance** | Medium. **The lock doesn't need it.** It gives monitoring, and later the proof that the elevator obeyed |

> [!CAUTION]
> **Corrected 2027-01-01.** The earlier version of this page started the adapter with `slcand -o`. That opens it in **normal** mode: it would have answered on the elevator bus. The commands below replace it.
>
> We never send on the elevator bus, see the [danger reference](danger_path.md).

## Tools

| Tool | For |
| --- | --- |
| Laptop **on battery**, kali ready | Recording |
| UTC-T01, switch on `0R` | Main capture, full speed |
| ATOM with CAN base, [elevator-esp32-can.yaml](../../my_proj/elevator-esp32-can.yaml), power bank | Second choice. It is isolated, but its USB log may be too slow (gap 10) |
| The three wires from step 3 | Tap on JP1 |
| Phone on a stand | Films the display the whole time |
| Helper | Presses the buttons |

🔴 **The adapter is not isolated:** its CAN ground is the ground of the laptop ([schematic](https://files.seeedstudio.com/Bazaar/product_pdf/100030768.pdf), page 5). At the cabinet the laptop has no charger, no network cable, no dock and no screen connected. Use one device at a time on the tap.

What must be running before the wires are connected: kali with the adapter attached, `can0` up and showing `LISTEN-ONLY`, the marker window open, the film started.

## USB-CAN adapter firmware

Files and links: [software/README.md](../../software/README.md). Facts: [inventory](../ESPHome-tech.md#firmware-canable-compatible).

| Firmware | Listen-only | Use |
| --- | --- | --- |
| PCAN, as delivered | ⚠️ Linux accepts the setting, but skips it **without a message** if the adapter reports revision 3 or lower | ✅ Test first: no flashing. Use it only if B3 and B4 pass |
| candleLight | The firmware offers it, Linux sets it and shows it | If PCAN isn't silent. 📝 Our file is made for the CANable, not tested on this adapter |
| SLCAN | ⚠️ Only with `M1` before opening. `slcand -l` sends `L`, which this firmware doesn't know | Last choice |

The user agreed to this order on 2027-01-01, see [decision 2](#decisions).

SavvyCAN (Windows build in `software/usb-can-fw/`) is for looking at the logs at home. 📝 Not started or tested here yet.

## Start listen-only

`<busid>` is shown by `usbipd list`, `<rate>` is the measured bit rate, for example `125000`. 📝 Not tested with the adapter yet: test C3 of step 2. The log and marker commands below were tested in kali on a virtual CAN bus, 2027-01-01: 11-bit and 29-bit frames were recorded.

| # | Where | Command |
| --- | --- | --- |
| 1 | PowerShell as administrator, once | `usbipd bind --busid <busid>` |
| 2 | PowerShell | `usbipd attach --wsl kali-linux --busid <busid>` |
| 3 | kali | `sudo ip link set can0 down` |
| 4 | kali | `sudo ip link set can0 type can bitrate <rate> listen-only on` |
| 5 | kali | `sudo ip link set can0 up` |
| 6 | 🔴 kali | `ip -d link show can0` must show `LISTEN-ONLY`. If not: stop |

With the PCAN firmware also read `sudo dmesg`: it shows the revision of the adapter.

## Record

| Window | Command |
| --- | --- |
| 1, log | `candump -L can0,0:0,#FFFFFFFF > can0_$(date +%H%M).log` (all frames and errors) |
| 2, live view | `cansniffer -c can0` |
| 3, markers | `while read -r n; do echo "$(date +%s.%N) $n"; done >> markers.txt` — type what happens, press Enter |

The log and the markers use the same clock. Film this clock once at the start, so that the film can be matched too.

## Steps at the cabinet

| # | Name | What to do | Time |
| --- | --- | --- | --- |
| 1 | 🔴 Out of service | Technician. Connect the free end: `H`, `L`, `G` go by the terminal number, not by colour | |
| 2 | First look | Frames come, no errors. Only errors: wrong bit rate, back to step 3 | 1 min |
| 3 | Normal service | Technician: no new fault, light `CAN0` flashes | 1 min |
| 4 | At rest | Doors closed, nobody calls | 5 min |
| 5 | Hall calls | One floor, up. Then down. Then two other floors | 10 min |
| 6 | Car calls | Ride to three floors, one after the other, all floors if there is time | 15 min |
| 7 | Doors | Open and close by button, three times | 5 min |
| 8 | Repeat | Steps 5 to 7 again, in the same order | 30 min |
| 9 | `F187` | Technician reads it. Not higher than before in step 3 | |
| 10 | 🔴 End | Out of service, power off. The technician removes the wires, then normal service | |

Left out on purpose: fire test, overload, and the lock on `X16`. They are tests of the elevator, not of the bus, and belong to the [installation](Step5_Ready.md#order-of-the-installation).

**CAN1 (JP2):** not in this visit. It probably links another elevator, so a mistake would hit two. Only if step 1 shows that it matters for the lock.

## Decode at home

| # | What | Done when |
| --- | --- | --- |
| 1 | List all IDs: length, how often, which bytes change | Every ID is in the table |
| 2 | Compare before and after each marker | Each action has candidate bytes |
| 3 | Match with the film: floor, direction, doors. `F10` and `F11` turn the number into the shown floor | The same rule fits all rides |
| 4 | Write a DBC file, decode the **second** round with it | It predicts the film without changes |
| 5 | Put the rules into [elevator-esp32-can.yaml](../../my_proj/elevator-esp32-can.yaml), facts into [Elevator.md](Elevator.md) | Home Assistant shows the right floor |

## Stop when

| Result | Then |
| --- | --- |
| ✅ At the cabinet: two full rounds with markers and film, no errors in the log, `F187` not higher | Enough data. Go home, don't wait for "everything" |
| ✅ At home: floor, direction and doors are decoded and proven on the second round | This topic is closed. Unknown IDs may stay unknown |
| 🔴 Any new fault, the `CAN0` light stops, or `LISTEN-ONLY` is not shown | Disconnect the free end at once, tell the technician |
| ⚠️ Frames but no pattern after both rounds | Save the logs and close. The lock goes on without CAN, and [LKDS MQTT](LKDS_MQTT.md) can give the same data |

**Undo:** the technician removes the three wires. No setting is changed.
**Afterwards:** logs, markers and film go to `<elevator_files_path>`, not in the repo.

## Decisions

| # | Question | Suggestion | Answer | Date |
| --- | --- | --- | --- | --- |
| 1 | Where to keep the raw logs | Outside the repo | ✅ `<elevator_files_path>`. Only the decoding table and the DBC are committed | 2027-01-01 |
| 2 | Which firmware | SLCAN first, then PCAN | ✅ Changed: test the factory PCAN firmware first, flash candleLight only if it isn't silent, SLCAN last. The first answer, "SLCAN first", was based on wrong information | 2027-01-01 |
| 3 | SavvyCAN as a second viewer | Yes | ✅ Yes, downloaded by the user | 2027-01-01 |
| 4 | Second CAN device for the bench | ATOM and one more | ✅ Answered 2027-01-01. Corrected: ATOM and adapter are enough, see [part B](Step2_Prepare.md#part-b-prove-that-our-devices-are-silent) | 2027-01-01 |
