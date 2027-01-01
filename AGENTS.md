# ESPHome experiments — agent instructions

> **This file mirrors [`CLAUDE.md`](CLAUDE.md).** Same project rules, plus the guardrails below. If you change one, change both.

ESPHome configs for experiments and new devices, and their docs. Live devices belong to the HomeAssistant project (`HA/esphome`). This repo is public: no credentials, only `!secret`.

## Guardrails for agents

These rules apply to any automated agent working in this repo, in addition to everything below. They come first.

### 1. Access project files only through WSL

- Reach the project through its WSL path `/mnt/d/Projects/GH/ESPhome`, **not** a Windows-native path (`D:\...`, `d:/...`). Read, edit, search and run commands from WSL.
- The WSL ESPHome environment is the fallback: `source /home/user/esphome-experiments/env.sh`. Don't use `/home/user/esphome`, it belongs to the HomeAssistant project.

### 2. Declare every out-of-scope path before touching it

- **In scope, no need to ask:** the project directory itself and the paths named in this file — the `docs/` tree, the configs in `my_proj/`, and the manuals, PDFs and captures those docs reference. Also the Kali project working dir and venv at `/home/user/esphome-experiments/` (see section 3).
- **Out of scope:** anything else — other folders on the machine, home directories, system paths, temp dirs, external or network drives, and any file given by an absolute path that is not already listed here.
- 🔴 Before reading, writing or running **anything at an out-of-scope path**, STOP. Show the user the exact full path and why you need it, and wait for approval. An approval counts once, for that path and that action only.

### 3. Kali Linux (WSL2) — allowed environment for debug/discovery

- The `kali-linux` WSL2 distro (Kali GNU/Linux Rolling) is an **allowed environment** for **debug and discovery of CAN and network signals** in this project. Run it with `wsl.exe -d kali-linux -- <command>`.
- Passive, read-only analysis only: capture and decode. It must not change the elevator, the router, the LKDS block or any live device.
- **Project venv (allowed path):** `/home/user/esphome-experiments/venv` — activate with `source /home/user/esphome-experiments/venv/bin/activate`. Holds `python-can`, `cantools`, `can-isotp`, `pyserial`, `scapy`, `pyshark`; pinned in `/home/user/esphome-experiments/requirements.txt`. This dir is in scope (section 2), no need to ask to read or run it.
- Verified present (2027-01-01): `can-utils` (`candump`, `cansniffer`, `cangen`, `cansend`, `slcand`), `tshark`/`wireshark`, `tcpdump`, `dumpcap`, `tcpreplay`, `socat`, `minicom`; SocketCAN kernel modules (`slcan`, `vcan`, `gs_usb`, `peak_usb`, `can-isotp`, …); `usbipd-win` on the Windows side for USB passthrough. Full inventory and caveats: [`docs/ESPHome-tech.md`](docs/ESPHome-tech.md#can--network-debug-environment-kali-linux-wsl2).
- Caveats: `sudo` is needed for `ip link` / `modprobe`; kali is not the default distro, so attach USB with `usbipd attach --wsl kali-linux --busid <busid>`; live LAN sniffing at the cabinet is not possible from WSL2 (NAT) — capture with Windows Wireshark, analyse in kali.
- Uses: CAN capture/decode with a USB-CAN adapter (`can-utils` / `python-can`, listen-only. 🔴 `slcand -o` is normal mode, never use it on the elevator); LAN discovery and finding the LKDS block by MAC (`arp-scan`, `netdiscover`); capture/debug MQTT (`tshark`; `paho-mqtt` and `mosquitto_sub` are not installed); Modbus to the `АМБ` adapter (`pymodbus`, not installed); serial taps (`socat`, `minicom`).
- 🔴 Off limits: `nmap` against the LKDS block (the docs forbid port scans of it), and `macchanger` / `bettercap` (identity/MITM tools, not for a life-safety network).
- Installing packages into Kali outside the project venv is a change outside the repo: ask first (exact packages and the command). Installing into the project venv above is in scope.

## Layout

- `my_proj/`: ESPHome configs. The real `secrets.yaml` is here, gitignored.
  - `esphome/`: configs of devices that are not in the HomeAssistant project. It has no `secrets.yaml` of its own.
  - `constructions/`: drafts and older builds; `examples_dummy/`: examples and tests.
  - `my_components/`: local external components, empty for now.
- `venv/`: ESPHome on Windows, gitignored. Fallback in WSL: `source /home/user/esphome-experiments/env.sh`. Don't use `/home/user/esphome`, it belongs to the HomeAssistant project.
- `backups/`: originals before changes, gitignored.
- `software/`: local installers, firmware and tools, gitignored. Only `software/README.md` is tracked; keep it updated when files are added.
- `docs/ESPHome-tech.md`: inventory of boards and pins.
- `docs/project/`: `Status.md`, the project plan: decisions, open questions, validation results and the tracker. Active.
- `docs/elevator-esp-can/`: STEP AS380S elevator. Main goal: take it out of service on generator power. The hub and the facts are in `Elevator.md`; it links each route doc, ranked by priority: route 1 `ESP32_Lock.md` (an ESP closes a dry contact on the `X16` backup-power input, `my_proj/elevator-lock.yaml`, logic in `elevator-lock-logic.yaml`, tested not flashed; also listens on CAN, `my_proj/elevator-esp32-can.yaml`); route 2 `Relay_Lock.md` (the transfer-switch contact wired to `X16` directly, no ESP); route 3 `LKDS_Lock.md` (block/unblock through the installed LKDS block over a Modbus adapter, adapter to buy). Roadmap, decisions and tracker in `Elevator_Plan.md`, with one plan per step: `Step1_Look.md`, `Step2_Prepare.md`, `Step3_Measure.md`, `CAN_Dump_Plan.md` (step 4), `Step5_Ready.md` (gate before the lock is installed); LKDS MQTT in `LKDS_MQTT.md`, LKDS software in `software.md`. Nothing is connected yet. To go back: disconnect it.
- `docs/starter-kit/`: ESP32 parts, shopping list, wiring and pin protection. Reference.
- `docs/ir_remotes/`: saved IR codes. Reference.
- `docs/Inverter/`: EASUN / SMG-II inverter, older notes; the live config is in the HomeAssistant project.
- `docs/water-meters/`: wired M-Bus modules on water meters. Everything about this topic goes here: facts in `Water-Meters_Facts.md`, design and tracker in `Water-Meters_Plan.md`. Facts collected, nothing built. Never add the location, users, meter numbers or real readings. Notes about the existing reader and its dump, and the script for the dump, are in `private/` there (gitignored); other docs name them only by link or file name.
- `docs/displays/`: 5631AS 7-segment display. Demo, doesn't show all three digits yet.
- `docs/eightree_tuya_smart_socket_metering/`: flashing the Eightree ET20 plug. Attempt, notes only.
- `docs/sound/`, `docs/hints/`, `docs/pinscan/`: links and hints.
- `docs/tuya-debug.md`, `docs/making_led.md`: LED controller notes.
- `docs/esphome_from_wsl.md`, `docs/esphome_win.md`: ESPHome setup.

## Docs and plans

### Structure
- One folder per topic: `docs/<topic>/`. List each one in the "Layout" section of this file, in one line: what it is, its status, and how to switch it off or go back.
- Small topic: one file, `<Topic>_Plan.md`. Big topic, separate files:
  - `<Topic>_Plan.md`: the design, reasons and decisions
  - `<Topic>_Implementation.md`: steps with a progress tracker
  - `<Topic>_Status.md`: short status, open items, reminders for the user
- Stable facts go in one inventory, `docs/ESPHome-tech.md`, not in the plans. Elevator facts go in `docs/elevator-esp-can/Elevator.md` instead, water meter facts in `docs/water-meters/Water-Meters_Facts.md`. No live states, plans or to-do items there.
- Files link to each other with relative Markdown links. Don't repeat the same content in two files; if it can't be avoided, name both here and change them together.

### What a plan contains (practice)
1. Status line at the top: state and date, for example `**Status 2026-12-31: live.**`
2. Goal, in the user's words, with the date
3. What exists now and what is wrong with it
4. Proposal: where everything goes, and what is left out and why
5. Decisions table: question, suggestion, the user's answer and date. Keep rejected options with the reason
6. Tracker: step, status (✅ done, 📝 to do, ⏳ in progress, ⚠️ problem), date
7. Going live: requirements, files, steps, undo
8. Tests: what was checked and how, and what was **not** tested
9. Log of live checks and findings

### Project plan
- The project plan is `docs/project/Status.md`: decisions, open questions and the tracker of the whole project.
- Check it at the start of each new feature, and whenever the user asks.
- Compare "Review on" of each open question with the current date. Ask the due ones, and any that affect the current work. Leave the postponed ones alone.
- Add new questions there with a suggestion, the date asked and a review date. To postpone one, change its review date.
- When a question is answered, write the answer and date into its row, and move the result to the config, the inventory or the tracker.

### Workflow
1. Read the topic's docs before any work on it. Don't rely on memory.
2. Review what exists and write the plan. Nothing is removed without the user's decision.
3. For anything visual: draw a preview first and save it as `docs/<topic>/<name>_preview.html` with a screenshot `preview_<name>.png`, linked in the plan. Never keep it only in a temp folder. Redraw it when the layout changes.
4. Ask the open questions, numbered, each with a suggestion.
5. Build only after the user approves. Write the answers into the decisions table.
6. Back up the originals to `backups/<YYYY-MM-DD>_<task>/` before changing them.
7. Test, then give the going-live instructions.
8. After the user deploys: compare live with the repo, and record the result.
9. Commit only when asked: a short summary line, then a bullet per file.

### Keeping docs up to date
- When a step, decision, deploy or live check changes, update the tracker and the status in the same task, without being asked.
- Every fact needs a source, and a date if it was measured or can change. Never guess: unknown values go in a "To confirm" section, and leave it once they are known.
- If a new fact contradicts a doc, tell the user and give both sources before replacing it. If the user gave the new fact, just update it.
- Look for a fact in this order: the inventory, the other docs and the code, manuals, the live system, the internet. Add what you find to the inventory.
- At the end, tell the user which facts changed.
- Never put secrets or private data in docs, see "Private data" below.

### Instructions for the user
Whenever the user has to do something, give it in this order, as tables:
1. **Requirements**: what must be true before starting, with the status of each
2. **Files**: number, from, ➡️, to, status. Local files as links relative to the repo root. If no files are needed, say so
3. **Steps**: numbered, one action per row: step, name exactly as shown on screen (in backticks), where, what to do

Use the same format in the "Going live" section of the plan.

### Style (practice)
- Simple, short sentences. Tables for facts, steps and comparisons.
- Dates as `YYYY-MM-DD`, never "today" or "last week".
- Say plainly what was tested, what wasn't, and what failed.


## Instructions for the user

Whenever the user has to do something (copy, paste, install, restart, set a value), give it in this order, as tables. Use the same format in the "Going live" section of a plan, with links relative to that file.

### 1. Requirements
What must be true before starting, with the status of each.

### 2. Files
Every file to copy, in the order it must be copied: number, from, ➡️, to, status.
- Always show the direction: repo ➡️ <target>, or <target> ➡️ repo. Use 📋➡️ for content the user pastes.
- Local files are always Markdown links relative to the repo root, so a click opens them. Targets are full paths, or the page URL and tab.
- Also list files that are already copied, marked ✅. If no files are needed, say so.

### 3. Steps
Numbered in the order they must be done: step, name, where, what to do.
- One action per row.
- The name is exactly what the screen shows, in backticks, so it's easy to copy. Values to enter are in backticks too.
- Say what the user should see after a step that can fail. (practice)

### After the tables (practice)
- **Undo:** how to go back, and where the backup is.
- **Not tested:** what the user has to look at themselves.
- What to tell the agent when it's done, and what the agent will check then.

### Rules
- Status marks: ✅ done, 📝 the user has to do it, ⏳ in progress, ⚠️ can cause problems, 🔴 dangerous (can lose data or access). Put ⚠️ and 🔴 before the step, with the reason.
- If something was done in the meantime, repeat the tables with the new status, without the finished steps. (practice)
- Questions for the user are numbered, each with a suggestion, so they can answer "1. yes, 2. no". (practice)
- Before the agent changes something outside the repo, it asks: what changes and why, full paths, the exact command, and how to undo it. An approval counts once, only for that action. (practice) See the guardrails above.

### Example

**1. Requirements**

| # | Requirement | Status |
| --- | --- | --- |
| 1 | Nobody is using the app: the restart takes about a minute | Check |
| 2 | The file on the server has no newer changes | ✅ Compared 2026-12-31 |

**2. Files**

| # | From (repo) | | To (server) | Status |
| --- | --- | --- | --- | --- |
| 1 | [app.yaml](config/app.yaml) | ➡️ | `/srv/app/config/app.yaml` | ✅ Copied |
| 2 | [home.yaml](pages/home.yaml) | 📋➡️ | `https://<server>/admin/pages`, tab `Home` | 📝 You paste |

**3. Steps**

| # | Name | Where | What to do |
| --- | --- | --- | --- |
| 1 | `Check configuration` | Settings → System | Press. There must be no errors |
| 2 | ⚠️ `Restart` | Settings → System | Press. The app is offline for about a minute |
| 3 | `Timeout` | Settings → Connection | Enter `30`, then `Save` |

**Undo:** copy the old file back from `backups/2026-12-31_app-config/`, then restart.
**Not tested:** how the page looks on a phone.
Tell me when it's done, and I'll compare the server with the repo.


## Private data

This repo is public. Anything private goes into `my_proj/secrets.yaml` (gitignored) and nowhere else in the repo: not in docs, configs, comments, file names or commit messages.

- **What:** passwords, tokens, keys, Wi-Fi names, phone numbers, serial numbers and device IDs, MAC addresses, public IP addresses, and anything specific to a real network: local IP addresses of devices, servers and ports, router model. Also private folder paths, locations and names of people.
- **How:** cut the value, save it as `<topic>_<what>` with a comment (source and date), and write only the key name in the doc. Configs use `!secret <key>`.
- **When:** at once, when it appears in a photo, a capture, a log or a message. Don't wait for the commit, and don't repeat the value in replies.
- **Photos and captures:** keep them out of the repo, or cover the private parts first.
- **Allowed:** general values that identify nobody, such as `127.0.0.1`, netmasks, public DNS servers and factory defaults in examples.
- **Exception:** the water meters. Their private data is never committed and doesn't go in the secrets either. Notes about the existing reader and its dump are in `docs/water-meters/private/` (gitignored); other docs refer to them only by link or file name.
- If a private value is already committed, tell the user: removing it from the file doesn't remove it from the git history.

## Before committing

- Scan the staged changes for credentials that aren't behind `!secret`, and for private data: IP and MAC addresses, serial numbers, IDs. If something is found, move it to the secrets first.
