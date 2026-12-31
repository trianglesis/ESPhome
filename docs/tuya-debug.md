# Debug Tuya-WB5-WiFi-5in1-LED-Controller

- <https://devices.esphome.io/devices/tuya-wb5-wifi-5in1-led-controller/>
- <https://esphome.io/components/tuya/>
- <https://github.com/DzurisHome/Tuya-Data-Points>

## help topics

### Initialization failed at init_state 0

- <https://community.home-assistant.io/t/tuya-esphome-initialization-failed-current-init-state-0/883789/8>
- <https://github.com/esphome/esphome/issues/11563>
- <https://github.com/esphome/esphome/pull/8953>
- <https://github.com/esphome/esphome/issues/11631>

### Initialization failed at init_state 4

And flood at UART!

- <https://github.com/esphome/issues/issues/6503#issuecomment-7335565101>

### Initialization failed at init_state 1

WHAT?

And flood at UART!

### IMPORTANT

When using ESP32 with USB debug - UART may be flooded!
Isolate USB UART OR power ESP32 from external source AND montor if via WEB!

## Beken - ESP32

Disoldered native beken chip and replaced it by ESP32 C6

[ESP based](../my_proj/tuya_led_esp.yaml)

## Datapoints

[from repo](https://raw.githubusercontent.com/DzurisHome/Tuya-Data-Points/refs/heads/main/README.md)

> Version 3.3 - Light Type (RGB)

| DP ID | Function Point  | Type     | Range     | Units     |
|------ | --------------- | -------- | --------- | --------- |
| 20    | Switch          | bool     | True/False|           |
| 21    | Mode            | enum     | white, colour, scene, music |
| 22    | Bright          | integer  | 10-1000* |           |
| 23    | Color Temp      | integer  | 0-1000   |           |
| 24    | Color           | hexstring | h:0-360, s:0-1000, v:0-1000 | hsv |
| 25    | Scene           | string   | n/a       |           |
| 26    | Left time       | integer  | 0-86400   | s         |
| 27    | Music           | string   | n/a       |           |
| 28    | Debugger        | string   | n/a       |           |
| 29    | Debug           | string   | n/a       |           |


## Log

```log
[19:15:17.650][C][tuya:062]: Tuya:
[19:15:17.650][C][tuya:079]:   Datapoint 20: switch (value: OFF)
[19:15:17.650][C][tuya:085]:   Datapoint 21: enum (value: 1)
[19:15:17.653][C][tuya:081]:   Datapoint 22: int value (value: 1000)
[19:15:17.653][C][tuya:081]:   Datapoint 23: int value (value: 1000)
[19:15:17.653][C][tuya:083]:   Datapoint 24: string value (value: 00e403e803e8)
[19:15:17.653][C][tuya:076]:   Datapoint 33: raw (value: 00:01:00:00:00:00:00:00:00:00:00:00)
[19:15:17.655][C][tuya:081]:   Datapoint 26: int value (value: 0)
[19:15:17.656][C][tuya:079]:   Datapoint 34: switch (value: OFF)
[19:15:17.656][C][tuya:097]:   Product: '{"p":"oav4ic10rcjzx8uw","v":"1.0.0","m":2,"mt":10}'
[19:15:17.669][C][debug:017]: Debug component:
[19:15:17.672][D][debug:031]: ESPHome version 2026.9.1
[19:15:17.672][D][debug:035]: Free Heap Size: 289376 bytes
[19:15:17.673][D][debug:260]: ESP32 debug info:
[19:15:17.673][D][debug:260]:   Chip: ESP32-C6
[19:15:17.673][D][debug:260]:   Cores: 1
[19:15:17.673][D][debug:260]:   Revision: 2
[19:15:17.673][D][debug:260]:   CPU Frequency: 160 MHz
[19:15:17.673][D][debug:260]:   ESP-IDF Version: v5.5.5
[19:15:17.673][D][debug:260]:   EFuse MAC: E8:F6:0A:FD:2F:B0
[19:15:17.673][D][debug:260]:   Reset Reason: USB peripheral
[19:15:17.673][D][debug:260]:   Wakeup Cause: undefined
[19:15:17.673][D][debug:280]:   Framework: ESP-IDF
[19:15:17.673][C][debug:163]: Partition table:
[19:15:17.673][C][debug:163]:   Name         Type Subtype  Address    Size      
[19:15:17.673][C][debug:170]:   otadata      1    0        0x00009000 0x00002000
[19:15:17.828][C][debug:170]:   phy_init     1    1        0x0000B000 0x00001000
[19:15:17.828][C][debug:170]:   app0         0    16       0x00010000 0x003C0000
[19:15:17.828][C][debug:170]:   app1         0    17       0x003D0000 0x003C0000
[19:15:17.828][C][debug:170]:   nvs          1    2        0x00790000 0x00070000
[19:15:18.448][VV][api.service:020]: on_ping_request: {}
[19:15:18.448][VV][api.service:013]: send_message ping_response: PingResponse {}
[19:15:29.609][V][tuya:512]: Sending Tuya: CMD=0x00 VERSION=0 DATA=[] INIT_STATE=5
[19:15:29.617][D][uart_debug:113]: >>> 55:AA:00:00:00:00:FF
[19:15:29.629][V][tuya:150]: Received Tuya: CMD=0x00 VERSION=3 DATA=[01] INIT_STATE=5
[19:15:29.629][V][tuya:179]: MCU Heartbeat (0x01)
[19:15:29.814][D][uart_debug:113]: <<< 55:AA:03:00:00:01:01:04

```
