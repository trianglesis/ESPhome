# Resistors

Values to look for in the resistor box.

| Value | Check you have | Use it for |
|---|---|---|
| 120 Ω | 4 | Ends of an RS-485 or CAN line. |
| 220 Ω | 20 | Between an ESP32 pin and a MOSFET gate. In I2C wires, to protect the pins. |
| 330 Ω | 40 | In every wire from an output pin, to protect it from a short. A single LED on 3.3 V or 5 V. |
| 470 Ω | 10 | Base of a 2N2222A that drives a relay. |
| 1 kΩ | 40 | In input wires, together with two 1N5819, to protect the pin. Base of a transistor with a light load, an LED on 12 V, the input of a PC817A at 5 V. |
| 2.2 kΩ | 5 | Input of a PC817A at 12 V. |
| 4.7 kΩ | 10 | Pull-up for I2C and for a DS18B20 thermometer. |
| 10 kΩ | 30 | Pull-up for buttons, the fan tachometer and a PC817A output, gate to GND on a MOSFET, voltage dividers, reading 5 V or 12 V through a 2N2222A. |
| 20 kΩ | 5 | With 10 kΩ it lowers 5 V to 3.3 V on one slow signal. |
| 100 kΩ | 5 | Dividers that should draw little current. |
