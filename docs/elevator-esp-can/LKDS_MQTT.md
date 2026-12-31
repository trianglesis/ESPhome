# LKDS lift block: MQTT data

**Status 2026-12-31: draft.** Written from the LKDS documents. Nothing is connected, MQTT is not turned on in our block. The [plan](Elevator_ESP_CAN_Plan.md) has the steps, [Elevator.md](Elevator.md) the facts about the block. Draft sensors: [ha_elevator_mqtt.yaml](ha_elevator_mqtt.yaml).

## Settings in the block

Tab `MQTT` of `ConfigLBPro`. It needs the key of the block, so its operator does this.

| Setting | Value |
| --- | --- |
| `Разрешить MQTT` | On |
| `Имя MQTT брокера`, `Порт брокера` | Our broker. `1883`, or `8883` for TLS |
| `LOGIN`, `PASSWORD` | A separate user on our broker, only for these topics |
| `TOPIC DESCRIPTOR` | First part of the topic (`asset_id`). In the LKDS example `LU` and the ID of the block, so for us it is private |

MQTT has its own tab, apart from the connections to the dispatcher (`Связи`). So both should work together. To confirm with the operator.

Data is sent when it changes or periodically. The period is not stated. Each message is JSON with a UTC time `t` and one array of numbers from 0 to 255.

## `tag1`: state

Example from LKDS: `{"t":"2022-02-20T11:14:12Z","tag1":[0,10,5,4,255,2,31,2,0,15,7,0,0,0,0]}`: 10 stops, at stop 5, doors closed, no second door, moving up, load 15 %, no error.

| Position | What | Values |
| --- | --- | --- |
| 0 | Floors below the first | Bits 0 to 6: number of negative floors. Bit 7: there is a floor 0 |
| 1 | Number of stops | 1 to 128 |
| 2 | Current stop | 1 to 128, counted from the lowest (our reading, to check live) |
| 3, 4 | Doors 1 and 2 | 1 opening, 2 open, 3 closing, 4 closed, 5 not fully closed, 254 locked, 255 no door, 0 unknown. +64: the light barrier is interrupted |
| 5 | Movement | 1 moving, 2 up, 3 down, 4 stopped. 128 to 130, 131 to 133 (energy saving), 134 to 136 (auto): stopped, up, down |
| 6 | Safety circuit, 1 = voltage present | Bit 0 start, 1 after the safety devices, 2 after the car door, 3 after the hall doors, 4 end. Bit 7: hall doors open |
| 7 | Flags | Bit 0: no information, all other data is invalid. Bit 1: link to the controller works. Bit 2: out of service |
| 8 | Mode | See below |
| 9 | Load, % | 255 = no load sensor |
| 10, 11 | Type of controller | 64 iAStar, 69 AS380 |
| 12, 13, 14 | Error: table, prefix, suffix | Table 0 = no error. Shown as `table:prefix suffix` in hex, for example `1:001D` |

| Mode | Meaning | Mode | Meaning |
| --- | --- | --- | --- |
| 0 | Normal | 15 | Hospital |
| 1 | Loading | 16 | Emergency stop, fault |
| 2 | Fire danger | 17 | Out of service |
| 3 | Inspection | 18 | Fire alarm |
| 4, 5, 7 | Control from the machine room | 19 | Firemen |
| 6 | Parameter input | 20 | Evacuation |
| 8 | Calibration run | 21 | VIP |
| 9, 10 | Morning, evening mode | 22 | Independent |
| 11 | With attendant | 23 | Parking |
| 12 | Switched off remotely | 24, 25 | Hall calls first, car calls first |
| 13 | Fault mode | 26 | Escalator stop |
| 14 | Earthquake | 27 | Sleep |

## Other topics

| Topic | Content |
| --- | --- |
| `tag3` | Relay model. Byte 3: bit 0 doors open, 1 up, 2 down, 3 more than 15 kg in the car, 4 load 90 %, 5 load 110 %, 6 fault, 7 exact stop. Byte 2 bit 6: mains present. Byte 4 bit 0: power output for the elevator |
| `tag4` | Registered calls, 8 bytes each: 0 to 7 car calls, 8 to 15 up, 16 to 23 down (side A), 24 to 31 up, 32 to 39 down (side B). Bit 0 of the first byte = stop 1 |
| `tag5` | Four counters of 4 bytes, lowest first: starts of the main drive, its run time in s, starts of the door drive, its run time in s |
| `tag11` | The LKDS dispatch program's own model, not needed |

## To confirm

- Which of these fields our block fills in for the AS380S. LKDS doesn't say
- How the three error bytes map to the STEP fault codes
- If the block accepts calls over MQTT: the MQTT document lists only data sent by the block, calls are described for the Modbus adapters only. So plan MQTT as read only

## Sources

LKDS manual, `https://lkds.ru/manual/`, read 2026-12-31: `mqtt.htm`, the pages of `tag1`, `tag3`, `tag4`, `tag5`, `konfigurirovanie.htm`. `MQTT_LKDS_RU.pdf`, rev. 0.4, 2024-05-30: the same formats and examples. Copies: `<elevator_files_path>\OBb` and `<elevator_files_path>\LKDS_site`.
