# Router password recovery (without losing the config)

**Status 2027-01-01: saved to act on later, not committed. Backplate values now recorded (hardware version, MAC, S/N, default SSID + wireless password) under `elevator_net_router_*` in `docs/private/secrets.yaml`, gitignored.** The router runs the LKDS network; its model, LAN IP and servers are private (`elevator_net_*`). Below, "the router" and `<router_ip>` stand for those values. Facts: [Elevator.md](Elevator.md#router).

Goal: regain admin access **without a factory reset** — the running config is what keeps the LKDS block linked to its dispatcher.

## 🔴 What NOT to do

- **Do not hold the `WPS/Reset` button >10 s.** It is a single button: a short press = WPS, a long press = **factory reset** (erases SSID, DHCP, port forwards, the LKDS network config). The block would lose its dispatcher.
- **Cell 88 risk:** if cell 88 is active on the block, losing the network switches the elevator off **16 s after the cable drops / 240 s after the dispatcher is lost**. Confirm cell 88 = off before any power cycle (docs: off by default, to confirm).

## Backplate label — recorded ✅

The backplate values are now in `docs/private/secrets.yaml` (gitignored), not in this public repo: hardware version, MAC, S/N, default SSID and the default wireless password (`elevator_net_router_*`).

| Field | Use |
| --- | --- |
| Hardware version | ⭐ The value to quote when looking up the exact UART header/pinout and the matching firmware |
| MAC address | Identifies the router in the DHCP list / `arp` — it is **not** `elevator_lkds_mac`, so the router and the block are now told apart |
| S/N | Firmware / support lookup |
| Default SSID + wireless password | 🔴 The label's 8-digit "wireless password" is the **Wi-Fi key / WPS PIN**, not the admin login. Admin default stays `admin`/`admin` |

## The ladder (best first)

### 1. Try default / common credentials (zero risk)

`admin` / `admin`, then `admin` + blank, `admin` / `password`, `admin` / `1234`, `admin` / `12345678`, and any usual personal passwords. This touches nothing.

### 2. Recover without a reset — serial console (UART) ⭐ best

The router has a **4-pin UART header** (usually `TX RX GND VCC` or `J1`). A 3.3 V USB‑UART gives a root shell on the running firmware, with the config intact:

1. Power off (⚠️ brief outage — confirm cell 88 first).
2. Open the case, find the UART header.
3. Connect at **3.3 V, 115200 8N1**: `TX↔RX`, `RX↔TX`, `GND↔GND` (leave `VCC` unconnected).
4. Boot, watch the console, get the root shell.
5. Read the stored admin password from the config (nvram / config partition), or set a new one.

This leaves the running config **100% intact** — the LKDS network settings are never lost.

### 3. Config backup first, then (only if needed) reset + restore

If a full config backup can be pulled first (via the UART shell, or an unauthenticated download endpoint on the old firmware), factory-reset and **restore that backup**, then set a known password. **Never factory-reset without the backup** — the LKDS network config would have to be rebuilt by hand.

## Network note (checked 2027-01-01)

The PC's active wired adapter was on a **different subnet** from the router's LAN. To reach the router, plug into its LAN and take an address on the `<router_ip>` subnet (DHCP from it, or static).

## How Claude can help

- Try default/known credentials over HTTP and probe for an unauthenticated config-download endpoint.
- Decode a config backup if one is obtained (TP‑Link config backups contain the admin password, usually XOR‑obfuscated).
- Walk through the UART wiring and commands step by step.

## To confirm before acting

- cell 88 = off on the LKDS block.
- Which route: try the default login first, or go straight for the UART recovery.
