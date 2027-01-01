# LKDS route: lock an elevator on generator power

**Status 2027-01-01: approved as the second route (user, Q21). The `АМБ` adapter is to be bought (Q22). Nothing is connected or tested yet; no command is confirmed on our block or controller. The STEP `X16` input stays the first choice.**

A second way to reach the [main goal](Elevator_Plan.md#goal): in a blackout, take the unused elevators out of service so the generator can run the rest to the end and nobody is trapped. The [first way](ESP32_Lock.md) uses the STEP controller's own backup-power input. This way goes through the **LKDS lift block** that is already installed. Ranked [route 3](Elevator_Plan.md#routes-and-priority).

The facts are in [Elevator.md](Elevator.md#control-over-the-modbus-adapter). The MQTT data of the block is in [LKDS_MQTT.md](LKDS_MQTT.md).

## Goal, in the user's words

User, 2027-01-01: "locking the elevator so it should not receive new commands, after finishing the last trip during blackout, and unlocking it back again." "When blackout comes: the system will lock all unused elevators using LKDS to allow remaining ones to finish their trip on generator so people will not stuck again."

## Why this route at all

The user says the maintenance company has probably lost control of the LKDS system and **refuses to help free trapped people**. So the building has to solve it itself. We already have a lift block; if it can block calls, we can shed the extra elevators without touching the STEP controller's wiring.

🔴 **This is a life-safety system.** An elevator that the maintenance company no longer controls, and that traps people, is a safety and legal problem in itself. The real fix is a maintenance contract that works; elevators must be maintained by law. This route is a stop-gap for the owner, and every step below needs the owner and a competent elevator person. Read the [safety rules](#safety-rules) before anything.

## How it would work

The LKDS block can **block a call**: the elevator then doesn't register that call any more. Blocking every call (car calls and hall calls, all floors, both sides) makes the elevator ignore new commands. The car still finishes the commands it already has, reaches a floor and lets people out. Unblocking returns it to normal. This is not a power cut, so nobody is trapped by it.

```text
"on generator" signal -> our controller (ESP or PC) -> Modbus TCP -> LKDS Modbus adapter -> CAN -> lift block -> STEP controller
                              |                                         (block / unblock calls, per floor)
                              +-> decides which elevators to shed, leaves the evacuation elevator alone
```

> [!TIP]
> This is route 3 in the shared wiring preview: **[preview_wiring.png](preview_wiring.png)** (interactive: [wiring_preview.html](wiring_preview.html), mermaid source in the [shared plan](Elevator_Plan.md#connection-diagrams)).

| On the generator | Our controller sends | The elevator |
| --- | --- | --- |
| Blackout starts | Block all calls on the extra elevators | Finishes its trip, lets people out, then takes no new calls |
| Grid back | Unblock all calls | Works normally again |

The decision logic is the same as the [ESP lock](ESP32_Lock.md#what-the-esp-does): a steady "on generator" signal, delays, a manual override, and fail-safe (if our controller dies, nothing stays blocked longer than it should).

## Does the network we have help?

We have a wired network into the LKDS system (the [router](Elevator.md#router)). It reaches the block's Ethernet port `U2`. 🔴 That port gives **MQTT data only, read-only** — floor, doors, error code — and only once the operator turns MQTT on. It **cannot lock or unlock** the elevator. A lock command needs the separate `АМБ` Modbus adapter added to the block's CAN bus. Once the adapter is in, its own Ethernet can sit on the same router, so the network we have is then useful for reaching the adapter over Modbus TCP — but the adapter and the CAN wiring have to be added first. The network by itself is not a lock route.

| Through the existing network | Gives | Can it lock |
| --- | --- | --- |
| Block Ethernet `U2` (MQTT) | Status data, read-only | No |
| Adapter Ethernet `U2` (Modbus TCP), after the adapter is installed | Read status and block/unblock | Yes, if the controller obeys |

So in the [route ranking](Elevator_Plan.md#routes-and-priority) this is route 3, below the STEP input, even though the network is already there.

## What it needs

| Part | Note |
| --- | --- |
| Adapter ModBUS TCP/RTU `АМБ ЛНГС.465213.274` | One per CAN bus of a block. Has to be bought from LKDS. Supply 9–24 V DC |
| Access to the block's CAN bus (`XP5`) | To plug the adapter in (`XP1`). 🔴 Physical work on the live dispatch bus |
| Ethernet or RS-485 to our controller | Modbus TCP on `U2`, or Modbus RTU (RS-485) on `XP3` |
| `ModBusTCPConfig.exe` | To set the adapter's IP and node address |
| Our controller | Home Assistant (native Modbus TCP) or an ESP with the `modbus_controller` component. The blackout logic lives here |

> [!NOTE]
> Confirmed 2027-01-01 by a close photo of the block's connectors: **only the block is installed** — `XP2` (grey DB9 serial to the STEP controller), `U2` (Ethernet, lit), `XP5` (4-wire CAN), `XP4` (11-pin, with the 1–3 battery jumper). **No `АМБ` adapter is present.** It still has to be bought and tapped onto `XP5`. Usefully, `XP5` already carries 9–24 V on `CAN-P`, which can power the adapter.

## Command summary

From the LKDS Modbus document, read 2027-01-01. Details and register addresses: [Elevator.md](Elevator.md#control-over-the-modbus-adapter).

- Write register `0x0111`, function `06h`. High byte = command, low byte = floor (1–64).
- Block: `0x11` car call, `0x12`/`0x13` hall up/down side A, `0x14`/`0x15` side B. Unblock: `0x21`–`0x25`.
- Read registers `0x0080`–`0x0093` to see which calls are blocked now. Use this to confirm a command worked.

🔴 **The biggest unknown:** the document says the list of controllers that support block/unblock is "significantly limited". Whether the STEP AS380S obeys these commands through our block is **not known** and must be proven on a test elevator before this route is trusted.

## Safety rules

🔴 An elevator carries people. These hold for every step.

1. **Never block a call on an elevator with a command already registered until the car has finished it, reached a floor and opened the doors.** Shed only idle elevators, or wait for the trip to end.
2. **Never block the elevator kept for firefighters and evacuation** ([the other one](Elevator_Plan.md#goal), the user, 2027-01-01).
3. **Fail open:** if our controller, its network or its power fails, no call stays blocked. Losing the blackout signal means unblock, not block.
4. **Reversible and visible:** every block is logged, and the manager can unblock everything from Home Assistant at once.
5. **Read back `0x0080`–`0x0093`** after each command, and show in Home Assistant what is really blocked. A command that isn't supported fails silently otherwise.
6. **A labelled manual bypass**, so a person on site can restore normal service without our system.
7. **Test on one elevator with the owner and a competent elevator engineer first.** Do not roll it out to several before the single case is proven over time.
8. Nothing here touches the intercom, the dispatcher link, or the block's configuration. We only add one CAN node and send call block/unblock commands.

## LKDS software we have

In `<elevator_files_path>\OBb_Soft` (the user downloaded these 2027-01-01). They are the maker's Windows programs. **Not run or installed here**; this is only what they are, from the LKDS programs page and the file names. They run on a PC and talk to the block or the adapter; none is needed on the ESP.

| File | What it is | Use for this route |
| --- | --- | --- |
| `ModBusTCPConfig.exe` | Configurator for the ModBUS TCP/RTU adapter: IP, node address | Yes, to set the adapter up |
| `CanStatus.exe` | Shows the state of the devices on the LKDS CAN bus | Helps to see the block and adapter on the bus |
| `LKDSDrv.msi` (72 MB, v4.7.2) | The full "Обь" Windows suite: `LKDSDisp`, `LKDSDomain`, `LKDSPro`, OPC server, `ConfigLBPro`, `MProgPro` | `ConfigLBPro` configures the block (needs its key); OPC server is another way to read data |
| `SPultDst.msi` (29 MB) | Dispatcher client (`SPult`) of the server part | Operator screen, not needed for locking |
| `WSPult Installer.exe` (v1.4.9) | `WSPult`, dispatcher client for Windows tablets, operator only, can't configure | Viewing only |
| `SmartHouseInstall1972.exe` | `SmartHouse` server and client: dispatch and intercom | Not needed for locking |
| `MultiProg7.exe` | `MProg` / programmer for the block's firmware and settings | 🔴 Changes the block. Needs its key. Not for us |
| `NodeTool.rar` | CAN node tool | Diagnostics |
| `VCP_v140.rar` | USB virtual COM-port driver (for a USB link to a device) | Only if we connect by USB |
| `Rin.rar`, `SD_RIN.rar` (588 MB), `mmi_voice_tm_21206.rar` | `RIN` / voice and intercom software and data | Not needed for locking |

🔴 `MProgPro` / `MultiProg7` and `ConfigLBPro` change the block itself and need its key. Don't run them against the live block: a wrong setting can take the elevator or the dispatch link down. The Modbus adapter route avoids them.

## This route vs. the STEP input route

| | STEP backup-power input (main) | LKDS Modbus adapter (this) |
| --- | --- | --- |
| Touches | The STEP controller, input `X16` | The LKDS block's CAN bus |
| Extra hardware | A relay | The `АМБ` adapter, bought from LKDS |
| Command confirmed | Function exists in the STEP manual | 🔴 Block/unblock not confirmed for our controller |
| Graceful (finishes the trip) | Yes, the controller parks the car | Yes, the car finishes, then no new calls |
| Works if LKDS is dead | Yes | No, it goes through the block |
| Good for | The sure, simple path | A path that needs no work in the STEP cabinet, if the commands work |

They are not exclusive. The STEP input is the safer first choice; this LKDS route is worth it if opening the STEP cabinet is not allowed, or to control several elevators from one place over the network.

## Tracker

| # | Step | Status | Date |
| --- | --- | --- | --- |
| 1 | Read the LKDS command and register documents | ✅ | 2027-01-01 |
| 2 | Catalogue the downloaded software | ✅ | 2027-01-01 |
| 3 | Owner's decision: is this route wanted beside the STEP one | ✅ Yes (user) | 2027-01-01 |
| 4 | Confirm the STEP AS380S accepts block/unblock through our block | 📝 | |
| 5 | Get the `АМБ` adapter | 📝 Approved to buy; price and order from LKDS | 2027-01-01 |
| 6 | Bench test: adapter + block + one elevator, read status over Modbus | 📝 | |
| 7 | Block one floor, read it back, unblock. Then all calls | 📝 | |
| 8 | Tie it to the blackout signal and the manual override | 📝 | |
| 9 | Real generator test with a competent engineer | 📝 | |

## Tests

Nothing tested. No hardware, no adapter, the commands not confirmed.

## Gaps

| # | What we don't know | Blocks | How to find out |
| --- | --- | --- | --- |
| 1 | Does the STEP AS380S obey block/unblock through the block | The whole route | Test with the adapter on one elevator |
| 2 | Does the adapter need the block's key to join the CAN bus | Whether we can add it without the operator | Ask LKDS, or try on the bench |
| 3 | Does blocking a call ever stop a car mid-trip, or only refuse new calls | 🔴 Safety | Test, watch the car |
| 4 | Price and delivery of the `АМБ` adapter | Cost | Ask LKDS |
| 5 | Is the block's CAN bus reachable at `XP5`, and is there a 9–24 V supply there | Connecting the adapter | Photo at the visit, [part 1](Elevator_Plan.md#next-visit) |
| 6 | Which elevators share one block or one CAN bus | How many adapters | The visit, and the maintenance company |
| 7 | Does the dispatcher keep working with our adapter on the bus | Not breaking what works | LKDS, and watch after connecting |

## Sources

LKDS manual, `https://lkds.ru/manual/`, read 2027-01-01, pages: "ЗАБЛОКИРОВАННЫЕ ВЫЗОВЫ/ПРИКАЗЫ ЛИФТА", "ПЕРЕДАЧА КОМАНД УПРАВЛЕНИЯ", "ИНТЕРФЕЙС RS-485", "MODBUS RTU". Adapter manual `ModBUS_TCP_RTU_re.pdf`, rev. 0, 2026-08-12. Programs page of the LKDS site. Copies in `<elevator_files_path>\OBb` and `<elevator_files_path>\LKDS_site`. Software in `<elevator_files_path>\OBb_Soft`.
