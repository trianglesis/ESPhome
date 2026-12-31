# Setup

## Virtualenv

```shell
cd PROJECT_DIR
virtualenv --python=/usr/local/bin/python3.14 venv --system-site-packages
#
# Use
source venv/bin/activate
source venv/bin/deactivate
#
pip install esphome
# 
cd ESPHome/
source venv/bin/activate
```

## RUN

On Windows, from the project folder:

```shell
venv\Scripts\esphome.exe config my_proj\lift.yaml
venv\Scripts\esphome.exe compile my_proj\lift.yaml
```

Fallback in WSL (`OracleLinux_9_5`), in this project's own environment:

```shell
source /home/user/esphome-experiments/env.sh
esphome compile /mnt/d/Projects/GH/ESPhome/my_proj/lift.yaml
```

Live devices belong to the HomeAssistant project. See the [project status](project/Status.md).

## My ESPHome project examples

Working examples:

Doc:

- [ESP32 starter kit](starter-kit/README.md)
- [Water meters, wired M-Bus](water-meters/Water-Meters_Plan.md)
- [Elevator CAN discovery](elevator-esp-can/Elevator_ESP_CAN_Plan.md)
- [ESPHome at WSL](esphome_from_wsl.md)
- [EASUN solar inverter with ESPHome ESP32 to HomeAssistant](Inverter/inverter.md)
- [eightree smart plug et20](eightree_tuya_smart_socket_metering/eightree_tuya.md)