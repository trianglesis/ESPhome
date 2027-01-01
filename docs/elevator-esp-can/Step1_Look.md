# Step 1: look and trace, touch nothing

**Status 2027-01-01: 📝 to do. Partly answered at home from the photos and manual V2.0.** Part of the [roadmap](Elevator_Plan.md#roadmap). Next: [step 2, prepare](Step2_Prepare.md).

| | |
| --- | --- |
| **Goal** | Know which wires exist and where they go, before anyone measures or connects |
| **Who** | You. No technician, as long as nothing in the cabinet is touched |
| **Begin when** | You have access to the room. Nothing else is needed, so this step can be done first |
| **Importance** | 🔴 High: it decides if the [lock on `X16`](ESP32_Lock.md) is possible |

🔴 Hands stay out of the cabinet: JP4 to JP7 and the contactors can carry dangerous voltage. No wire is pulled, pushed or moved to see better: use the zoom. If a wire can't be seen, write "not visible" and leave it for the technician.

## Already answered at home, only confirm

Read from [the photo](unit-a-controller.jpg) and manual V2.0 on 2027-01-01. Full table: [terminals of unit A](Elevator.md#unit-a-in-detail).

| What | The photo shows | Confirm by |
| --- | --- | --- |
| `X16` (JP9 05), our lock input | **No wire in the terminal.** Also empty: JP9 02 and 12 | A sharp, straight photo |
| Light of `X16` behind the red window | Seems to be off. By the manual's board picture, each input `X0` to `X23` has its own light in the left column, top to bottom | Photo of the whole column |
| `Y12` (JP6 05, 06), blackout levelling output | Empty. Together with the empty `X16`, it suggests there is no battery levelling device | Look for a box with a battery (often "ARD") |
| JP10 08 (`DC0V`) | A wire is in it. JP10 03 to 07 are hidden behind the cables | See check 2 below |

## Tools

| Tool | For |
| --- | --- |
| Phone with a good camera and zoom, charged | Photos, film |
| Torch | Terminals in shadow |
| Paper and pen, or a printed [terminal table](Elevator.md#unit-a-in-detail) | Ticking off terminals |
| Laptop, network cable, admin password of the router | Checks 12 to 14 only |

## Steps

🔴 = needed for the lock. The rest is for CAN, the network, or the record.

| # | Name | Where | What to do | Gap |
| --- | --- | --- | --- | --- |
| 1 | 🔴 `JP9` | Controller, left side | Straight, sharp photo. Is `05` empty | 23 |
| 2 | 🔴 `JP10` `06`, `07`, `08` | Controller, bottom left | Photo from below and from the side. Which terminal is joined to `07`: `06` or `08`. This decides where the second wire of our relay goes | 36 |
| 3 | 🔴 Transfer switch | Electrical room, door closed | Photo of the label and model. Don't open it | 25 |
| 4 | 🔴 Generator, elevator motor | Nameplates | Photo of both | 26 |
| 5 | 🔴 Which elevator is which | Cabinets, floors | Is this unit A (`DB1` has the white cable). Which elevator is for firefighters | 13, 27 |
| 6 | Lights `CAN0`, `CAN1`, `485`, `STATE`, and the column of input lights | Behind the red window | Film 20 seconds, then a photo. `CAN1` flashes: another elevator is linked | 12, 27 |
| 7 | `JP1`, `JP2` | Controller, top left | Photo. Follow the wires of 01, 02, 03 with your eyes as far as you can. Is there a second wire in a terminal | 4 |
| 8 | Lock key switch | Base floor, next to the hall buttons | Is there one | 23 |
| 9 | Wiring diagram | Cabinet door, machine room | Photograph every page | 16, 23 |
| 10 | `РАБОТА`, `ОТКАЗ`, `СБРОС`, `Wi-Fi` | LKDS block | Film 20 seconds: a photo can't show blinking | 7 |
| 11 | `KAP`, power supply, black adapter | Cabinet | Photo of the light and labels | 16 |
| 12 | Cables of the router | Router and LKDS block | Which port each cable is in. ⚠️ Unplug nothing, don't press `WPS/Reset` | 17 |
| 13 | `ipconfig`, `ping <elevator_net_device_ip>`, `arp -a` | Laptop in a **free** LAN port, PowerShell. No free port: skip | Compare the physical address with `elevator_lkds_mac` in `docs/private/secrets.yaml` | 8 |
| 14 | The `Default Gateway` address | Browser | Screenshot of the DHCP list. Change nothing | 17 |
| 15 | Room | | Socket, mobile signal, Wi-Fi, a place for the laptop away from JP4 and JP5 | 11 |

## Stop when

| Result | Then |
| --- | --- |
| ✅ Checks 1 to 9 have a photo, or a note "not there" or "not visible" | This step is closed. Go to [step 2](Step2_Prepare.md) |
| ⚠️ `X16` has a wire after all | Stop planning the relay on `X16`. Use the [elevator-locking input](ESP32_Lock.md#ways-to-do-it) instead: `X23` (JP9 12) is listed as spare and redefinable |
| 🔴 Unit A turns out to be the firefighters' elevator | Stop the whole project for this unit |
| Checks 10 to 15 missing | Not a reason to wait. They don't block the lock |

**Afterwards:** give Claude the photos and films. Private values go to the secrets, facts to [Elevator.md](Elevator.md).
