# Software

Local installers, firmware and tools for the project. **The files here are gitignored — only this `README.md` is tracked.** Keep this list updated whenever something is added to the folder.

The repo is public: never put licensed installers, keys or anything private here. These are links to freely downloadable third-party tools plus a note of what we use them for.

## Contents

### `usb-can-fw/` — UTC-T01 USB-CAN adapter firmware (CANable 1.0)

Firmware for the [UTC-T01 USB-CAN adapter](../docs/ESPHome-tech.md#usb-to-can-adapter-utc-t01), used to capture and decode the elevator's CAN bus — see the [CAN dump plan](../docs/elevator-esp-can/CAN_Dump_Plan.md). The UTC-T01 is CANable-1.0-class (classic CAN 2.0A), so these are the **CANable 1.0** builds, not `canable2/`. 🔴 Confirm the board markings before flashing.

| File | Firmware | What for |
| --- | --- | --- |
| `gsusb_canable_a8a0757.bin` | candleLight (`gs_usb`) | Plug-and-play SocketCAN in kali — the capture mode we use |
| `canable-1205aa6.bin`, `.dfu` | SLCAN | SocketCAN via `slcand` over serial (the fallback) |
| `pcan_canable_hw-449dc73.bin` | PCAN | Factory default / restore; Windows PCAN-View |

- Download: <https://canable.io/builds/> · sources [canable-fw](https://github.com/normaldotcom/canable-fw) (SLCAN), [candleLight_fw](https://github.com/normaldotcom/candleLight_fw) (candleLight).
- Flash: web updater <https://canable.io/updater> (Chrome), or `dfu-util` with the DIP set to `BOOT`. Guide: [canable.io/getting-started](https://canable.io/getting-started.html).

### SavvyCAN (Windows)

`usb-can-fw/SavvyCAN-Windows_x64_CIBuild.zip` — GUI for reverse-engineering CAN captures and editing DBC files; optional aid to the [CAN dump plan](../docs/elevator-esp-can/CAN_Dump_Plan.md). Portable build: unzip and run, no install. Windows x64 CI build (downloaded by the user, 2027-01-01).

- Download: <https://github.com/collin80/SavvyCAN/releases> (official, MIT; Windows/Linux/macOS).

## Other tools (links only)

None yet — list tools we use but don't store here.
