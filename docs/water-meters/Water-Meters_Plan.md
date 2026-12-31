# Water meters: plan

**Status 2026-12-31: facts collected and reviewed. Nothing is designed or built.**

## Goal

User, 2026-12-31: "Let's start the project for new device related to water meters". First step: collect all facts about the module and an existing reader, without anything that shows where it is or who uses it.

What the new device should do is still open, see the questions.

## What exists

Modules, telegram, flags and the hardware options: [facts](Water-Meters_Facts.md). The existing reader: [Water-Meters_Reader.md](private/Water-Meters_Reader.md), private and ignored by git.

## Options

| Option | Fits | Limits |
| --- | --- | --- |
| A. ESP32 with a simple converter and `esphome-mbus` | One module, up to 3 | Component needs ESPHome 2026.12. No short circuit protection |
| B. ESP32 with a bought M-Bus master and `esphome-mbus` | A whole line | The master has to supply 1.5 mA per module, for example 150 mA for 100 modules. Several modules on one bus are not tested with the component |
| C. Linux with an M-Bus master and wmbusmeters | A whole line | Not an ESPHome device |
| D. Take the readings from the existing reader over the network | All modules, no new hardware on the bus | Needs access to it and the owner's permission. Not an ESPHome device |

## Decisions

| Question | Answer | Date |
| --- | --- | --- |
| Where does this topic live? | In its own folder, `docs/water-meters/`, like the elevator. All updates go here (user) | 2026-12-31 |
| Where does its private data go? | Not in git and not in the secrets. Notes about the dump are in the ignored folder `private/`, other docs only link to them (user) | 2026-12-31 |
| Are the description of the existing reader and the script for its dump public? | No. Both moved to `private/` before the first push (user) | 2026-12-31 |

The open questions are in the [project status](../project/Status.md#open-questions), marked "Water meters".

## Tracker

| # | Step | Status | Date |
| --- | --- | --- | --- |
| 1 | Collect the facts | ✅ | 2026-12-31 |
| 1a | Identify the module from a photo: APT-MBUS-NA-1 C | ✅ | 2026-12-31 |
| 1b | Identify the reader's computer from a photo, see the private notes | ⏳ | 2026-12-31 |
| 2 | Review by the user, then commit | ✅ | 2026-12-31 |
| 2a | Describe the dump: [Water-Meters_Dump.md](private/Water-Meters_Dump.md), ignored by git | ✅ | 2026-12-31 |
| 2b | Script for one clean table from the dump: [dump_to_table.py](private/dump_to_table.py), ignored by git like its output | ✅ | 2026-12-31 |
| 2c | Move the existing reader and the script to the private folder | ✅ | 2026-12-31 |
| 3 | Answer the open questions | 📝 | |
| 4 | Choose the hardware and write the design | 📝 | |
| 5 | Read one module on the bench, compare the telegram with the facts | 📝 | |

## Tests

- Checked: the flag table against real readings, length and checksum of two example frames.
- Checked: `dump_to_table.py` with an invented dump and the real one.
- **Not tested:** any hardware or ESPHome config. No raw telegram of our own module exists yet.
