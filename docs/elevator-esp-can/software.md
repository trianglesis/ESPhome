# LKDS software: what we have and what it is for

**Status 2027-01-01: we now have access to the LKDS device and its ports for test and diagnostics. This page lists the software in `<elevator_files_path>\OBb_Soft` (= `D:\LIFT\OBb_Soft`), what each program is, and what the new access unlocks. The lock route is in [LKDS_Lock.md](LKDS_Lock.md), the MQTT data in [LKDS_MQTT.md](LKDS_MQTT.md), and the block's ports in [Elevator.md](Elevator.md#lkds-обь-lift-block-7x).**

The software was downloaded by the user (2026-12-31 / 2027-01-01). None of it has been installed or run here. The descriptions are from the saved LKDS programs page and the LKDS documents in `<elevator_files_path>\OBb` and `<elevator_files_path>\LKDS_site`.

> [!WARNING]
> The elevator and the LKDS block are part of a life-safety system. "Access for test and diagnostics" does **not** remove the safety rules: some of these programs change the block and need its key, and a wrong setting can take the elevator or the dispatch link down. Read [Safety that still applies](#safety-that-still-applies) before running anything.

## What each program is for

| File (in `OBb_Soft`) | What LKDS says it is | Used in our project? | My comment |
| --- | --- | --- | --- |
| `ModBusTCPConfig.exe` (26.6 MB, 2025-09-25) | Sets up and configures the **`АМБ` Modbus TCP/RTU adapter** (IP, node address) | ✅ **Yes — the key one** | The tool we run ourselves to commission the adapter for the [lock route](LKDS_Lock.md). Connect to the `АМБ` directly by COM, or through the block's CAN bus. Needed only once the `АМБ` is on `XP5`. |
| `CanStatus.exe` (563 KB, v2.0.4.0) | Analyzes the state of the **LKDS CAN bus** | ✅ Useful diagnostics | With access to `XP5`, confirm the block (and later the `АМБ`) are on the bus, their addresses and health — before and after adding the adapter. |
| `LKDSDrv.msi` (74 MB, v4.7.2) | Full "Обь" suite: `LKDSDisp`, `LKDSDomain`, `LKDSPro`, OPC server, `ConfigLBPro`, `MProgPro`, `NVRAMCheckerX`, `LKDSVisualizer`, `Param Read/Write` | ⚠️ Partial — mostly operator-only | Not one program. The parts that matter for us are in [Inside LKDSDrv.msi](#inside-lkdsdrvmsi--the-parts-that-matter-with-access). |
| `SPultDst.msi` (29.7 MB) | Dispatcher client (server extension) | ❌ No | The operator's screen; not for locking or monitoring. |
| `WSPult Installer.exe` (813 KB, v1.4.9) | `SPult` analog for Windows 10 tablets, monitoring only | ❌ No | Viewing only, no configuration. |
| `SmartHouseInstall1972.exe` (37.5 MB, v1.9.7.2) | "Обь" SUD software: control and visualization of engineering-system sensors | ❌ No | Dispatch and intercom; not needed for the elevator lock. |
| `MultiProg7.exe` (1.2 MB, v2.0.0.9) | Automates **firmware updates** across several devices | 🔴 **No** | Changes firmware and needs the block's key. Only a qualified person, and never against the live block. |
| `NodeTool.rar` (896 KB, v4.7.2.9) | Configures the **KLSh-KSL monoblock** | ◻️ Not needed | The intercom monoblock, unrelated to the elevator lock. |
| `VCP_v140.rar` (2.2 MB) | USB virtual COM-port driver | ◻️ Optional | Only if a tool has to be connected by USB (e.g. the block's `Mini USB` diagnostics). |
| `Rin.rar`, `SD_RIN.rar`, `mmi_voice_tm_21206.rar` (with `RinRec`) | Voice / intercom software and data | ❌ No | Voice informer; not needed. |

There are two byte-identical duplicates in the folder that can be deleted: `SmartHouseInstall1972(1).exe` and `VCP_v140(1).rar`.

## Inside `LKDSDrv.msi` — the parts that matter with access

`LKDSDrv.msi` is the distribution of the "Обь" dispatch suite. These are the programs inside it that become usable now that we have access:

| Program | What it does | Use in our project | My comment |
| --- | --- | --- | --- |
| `ConfigLBPro` / `LConfigPro` | Configures the lift block itself (MQTT on/off, cell 88, read firmware version, block settings) | ⚠️ **Yes, but operator-only** | The way to turn **MQTT** on ([monitoring Way A](LKDS_MQTT.md)), read the **firmware version**, and confirm **cell 88**. Needs the block's key. 🔴 A wrong setting can take the elevator or dispatch link down. |
| OPC DA / UA server | Exports block data into SCADA systems (OPC UA recommended; OPC DA not recommended) | ◻️ Alternative read path | A second, read-only way to get floor/doors/error into Home Assistant if MQTT is not available. UA is the modern one. |
| `NVRAMCheckerX` | Periodically reads chosen NVRAM areas of added blocks and compares them with the last confirmed snapshot, shows changes | ✅ Useful diagnostic | Prove that nothing changed during our tests, or catch an unexpected setting change. Read-only. |
| `LKDSVisualizer` / `VisualizerX` | Visualizes live data received from the lift block | ✅ Useful for verification | A quick live readout (floor, doors, mode) to cross-check that our MQTT/OPC values match reality. |
| `Param Read/Write` | Package for **cloning / saving / restoring** block settings | ✅ **Make a backup first** | Before any change to the block, save its settings. This is the cheapest insurance against a mistake. |
| `LKDSDisp`, `LKDSDomain`, `LKDSPro` | Dispatch server/client parts of "Обь" | ❌ No | Operator infrastructure, not for us. |
| `MProgPro` | Programmer for block firmware/settings | 🔴 **No** | Changes the block, needs its key. Not to be run against the live block. |

## What full access unlocks — ports → tools → purpose

The ports are identified in [Elevator.md](Elevator.md#lkds-обь-lift-block-7x) (`1` `XP2`, `2` `U2`, `3` `XP3`, `4` `XP5`, `5` `XP4`).

| Port | What it is | With access you can | Tool |
| --- | --- | --- | --- |
| `U2` (Ethernet) | MQTT (read-only) + `ConfigLBPro`/OPC path | Turn MQTT on, read firmware version, confirm cell 88, get data by OPC | `ConfigLBPro`, OPC server |
| `XP5` (CAN) | The block's own CAN bus (125 kbit/s, 9–24 V on `CAN-P`/`CAN-G`) | Add the `АМБ` adapter, inspect bus devices and addresses | `ModBusTCPConfig`, `CanStatus` |
| `XP2` (DB9) | RS232 link to the STEP controller | Passively observe the STEP↔LKDS serial protocol (floor/doors/error) without touching the elevator's CAN0 | scope / logic analyzer, read-only 🔴 do not unplug |
| `Mini USB` | Diagnostic port — while a computer is connected, the block stops working with its CAN devices (intercom) | Deep diagnostics/config of the block, **offline** | `VCP_v140` + `ConfigLBPro`/`MProgPro` 🔴 offline only |
| `XP3` | Drives the contactor-switch module (`ВКЛ.ЛИФТ`) | 🔴 Nothing for "test" — it can switch the elevator off | — |
| `XP4` | 11-pin; pins 1–3 are the battery jumper | Nothing for us | — |

The biggest practical win from the access is that **monitoring (Way A)** and **diagnostics** no longer depend on the operator being present: with the block's key we can enable MQTT and read the firmware/cell-88 values ourselves, and `CanStatus`/`NVRAMCheckerX` let us watch the block without touching the STEP cabinet at all.

## Safety that still applies

1. **`MultiProg7`, `MProgPro` and `ConfigLBPro` change the block and need its key.** Only a qualified person runs them, and `ConfigLBPro` changes are made deliberately, one at a time, after a `Param Read/Write` backup.
2. **Never unplug or restart the block**, and never unplug `XP2` (the block would lose the controller) or the network cable (see cell 88, [Elevator.md](Elevator.md#power-off-when-the-dispatcher-is-lost)).
3. **`XP3` and the `Вкл. лифт` button are not "test" points** — they switch the elevator's contactor.
4. **`Mini USB` is offline diagnostics**: while connected, the block stops working with the devices on its CAN bus (the intercom, for example).
5. **Never block the elevator kept for firefighters and evacuation.** This applies to any lock command reached through the `АМБ` too.
6. The `АМБ` adapter is `ЛНГС.465213.274` (Modbus **TCP/RTU**). Don't confuse it with the RTU-only `ЛНГС.465213.271` described on the `adapter_modbus_.htm` page — that one has no Ethernet.

## Sources

- Saved LKDS programs page: `<elevator_files_path>\OBb\Программы _ Лифт-Комплекс ДС.htm`, read 2027-01-01.
- Adapter manual `ModBUS_TCP_RTU_re.pdf` (`ЛНГС.465213.274 РЭ`, изм. 0, 2026-08-12): confirms the `АМБ` is configured with the `ModBusTCPConfig` utility.
- Saved LKDS pages `konfigurator_modbustcpconfig.htm`, `opc_server.htm`, `_configlbpro___lconfigpro____konfigurirovanie_liftovogo_bloka___kontsentratora_.txt`.
- Project docs: [LKDS_Lock.md](LKDS_Lock.md), [Elevator.md](Elevator.md), [Elevator_Plan.md](Elevator_Plan.md).
