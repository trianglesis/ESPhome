# Shopping list

Prices and stock are from RCS Components, checked on 22 December 2026. Check them again before ordering.

| Summary | Value |
|---|---|
| Total with VAT, without delivery, UAH | 1,959.12 |
| Total, USD | 43.41 |
| Left from the budget, USD | 56.59 |
| Budget, USD | 100.00 |
| UAH for 1 USD (National Bank, 23 Dec 2026) | 45.13 |

## Capacitors

| Part | Qty | Price, UAH | Total, UAH | What it is for | Shop link | Priority | In stock |
|---|---|---|---|---|---|---|---|
| Ceramic capacitor 100 nF 50 V | 40 | 3.72 | 148.80 | Filters noise. Put one next to the power pins of every chip, sensor and ESP32 board. | [RCS 2894](https://www.rcscomponents.kiev.ua/product/100nf-50v-x7r-k-10-r15w104k1hl2-l-hitano_2894.html) | Must have | 4616 |
| Ceramic capacitor 1 µF 50 V | 17 | 3.72 | 63.24 | Extra filtering for sensors and at converter inputs. | [RCS 41883](https://www.rcscomponents.kiev.ua/product/1uf-50v-z5u-z-20-80-r15y105z1hl2-l-hitano_41883.html) | Must have | 416 |
| Ceramic capacitor 10 nF 500 V | 15 | 4.20 | 63.00 | Smooths button bounce and noisy signal lines. | [RCS 3318](https://www.rcscomponents.kiev.ua/product/10nf-500v-x7r-m-20-r20w103m2hh5-l-hitano_3318.html) | Useful | 8159 |
| Ceramic capacitor 1 nF 50 V | 19 | 3.24 | 61.56 | Removes false pulses from the fan tachometer wire. | [RCS 2901](https://www.rcscomponents.kiev.ua/product/1nf-50v-np0-j-5-r15n102j1hl2-l-hitano_2901.html) | Useful | 4024 |
| Electrolytic capacitor 10 µF 50 V | 36 | 1.68 | 60.48 | Small supply buffer, and the output capacitor for the LD1117V33 regulator. | [RCS 126877](https://www.rcscomponents.kiev.ua/product/10uf-50v-ehr-5x11mm-ehr100m50b-hitano-elektrolitychnyi-kondensator_126877.html) | Must have | 3461 |
| Electrolytic capacitor 47 µF 25 V | 42 | 1.44 | 60.48 | Supply buffer for displays and small modules. | [RCS 3479](https://www.rcscomponents.kiev.ua/product/47uf-25v-ehr-5x11mm-ehr470m25b-hitano-elektrolitychnyi-kondensator_3479.html) | Useful | 9210 |
| Electrolytic capacitor 100 µF 25 V | 36 | 1.68 | 60.48 | Supply buffer near the ESP32 (Wi-Fi current peaks) and the LD2450 radar. | [RCS 6694](https://www.rcscomponents.kiev.ua/product/100uf-25v-ehr-6-3x11mm-ehr101m25b-hitano-elektrolitychnyi-kondensator_6694.html) | Must have | 4655 |
| Electrolytic capacitor 220 µF 25 V | 27 | 2.28 | 61.56 | Supply buffer for relays and one 12 V fan. | [RCS 2973](https://www.rcscomponents.kiev.ua/product/220uf-25v-ecr-8x12mm-ecr221m25b-hitano-elektrolitychnyi-kondensator_2973.html) | Useful | 9087 |
| Electrolytic capacitor 470 µF 25 V | 15 | 4.20 | 63.00 | Main buffer at the 5 V input, if the ESP32 resets when loads switch on. | [RCS 3032](https://www.rcscomponents.kiev.ua/product/470uf-25v-ehr-10x13mm-ehr471m25ba-hitano-elektrolitychnyi-kondensator_3032.html) | Must have | 5872 |
| Electrolytic capacitor 1000 µF 25 V | 10 | 6.96 | 69.60 | Main buffer at the 12 V input for fans and LED strips. | [RCS 2989](https://www.rcscomponents.kiev.ua/product/1000uf-25v-ehr-13x21mm-ehr102m25b-hitano-elektrolitychnyi-kondensator_2989.html) | Must have | 142 |

## Diodes and protection

| Part | Qty | Price, UAH | Total, UAH | What it is for | Shop link | Priority | In stock |
|---|---|---|---|---|---|---|---|
| Diode 1N4007 1000 V 1 A | 100 | 0.72 | 72.00 | Goes across a bare relay coil to protect the transistor. | [RCS 176822](https://www.rcscomponents.kiev.ua/product/1n4007_176822.html) | Must have | 51659 |
| Schottky diode 1N5819 40 V 1 A | 34 | 1.80 | 61.20 | Pin protection: with a 1 kΩ resistor, a pair of these keeps accidental 5 V or 12 V away from an ESP32 pin. Also goes across a PWM fan, and stops current flowing back between two power sources. | [RCS 172113](https://www.rcscomponents.kiev.ua/product/1n5819_172113.html) | Must have | 662 |
| Surge protection diode P6KE18A | 7 | 9.60 | 67.20 | Goes across the 12 V input to absorb voltage spikes. | [RCS 31479](https://www.rcscomponents.kiev.ua/product/p6ke18a_31479.html) | Useful | 408 |
| Resettable fuse 0.5 A (RXEF050) | 5 | 13.20 | 66.00 | Shuts off a small 12 V line, such as one or two fans, when it is shorted. It recovers by itself. | [RCS 102234](https://www.rcscomponents.kiev.ua/product/zapobizhnyk-shcho-samovidnovliuietsia-rxef050_102234.html) | Must have | 462 |
| Resettable fuse 1.6 A (RXEF160) | 3 | 21.60 | 64.80 | Shuts off a stronger 12 V line, such as a short LED strip, when it is shorted. | [RCS 81614](https://www.rcscomponents.kiev.ua/product/zapobizhnyk-shcho-samovidnovliuietsia-rf2637-000-rxef160_81614.html) | Useful | 33 |
| Resettable fuse 0.9 A (30R090UU) | 5 | 14.40 | 72.00 | Shuts off the 5 V line to an ESP32 board when something is shorted. Works together with the P6KE6.8A. | [RCS 160382](https://www.rcscomponents.kiev.ua/product/zapobizhnyk-shcho-samovidnovliuietsia-30r090uu_160382.html) | Must have | 215 |
| Surge protection diode P6KE6.8A | 13 | 4.80 | 62.40 | Goes across the 5 V line. If 12 V gets there by mistake, it holds the voltage down until the fuse shuts off. | [RCS 123350](https://www.rcscomponents.kiev.ua/product/p6ke6-8a-e3-73_123350.html) | Must have | 310 |

## Transistors and chips

| Part | Qty | Price, UAH | Total, UAH | What it is for | Shop link | Priority | In stock |
|---|---|---|---|---|---|---|---|
| NPN transistor 2N2222A | 20 | 3.00 | 60.00 | Pin protection: the ESP32 pin only drives the transistor, never the 12 V side. Drives a bare relay coil and a fan's PWM wire, or reads a 5 V or 12 V signal. | [RCS 213005](https://www.rcscomponents.kiev.ua/product/2n2222a_213005.html) | Must have | 3918 |
| Logic-level MOSFET IRLZ44N | 4 | 54.00 | 216.00 | Switches or dims 12 V LED strips and 2-wire fans, up to about 2 A from a 3.3 V pin. | [RCS 35365](https://www.rcscomponents.kiev.ua/product/irlz44npbf_35365.html) | Must have | 674 |
| Relay driver chip ULN2803APG | 3 | 29.40 | 88.20 | Pin protection: stands between the ESP32 and up to 8 bare relays, without separate transistors and diodes. | [RCS 34513](https://www.rcscomponents.kiev.ua/product/uln2803apg_34513.html) | Useful | 114 |
| Optocoupler PC817A | 12 | 5.28 | 63.36 | Pin protection, the safest way to read a 5 V or 12 V signal: it passes by light, with no electrical connection to the ESP32. | [RCS 226139](https://www.rcscomponents.kiev.ua/product/pc817a_226139.html) | Useful | 948 |
| 3.3 V regulator LD1117V33 | 5 | 14.40 | 72.00 | Makes 3.3 V from 5 V for sensors, so a shorted sensor wire does not overload the ESP32 board's own 3.3 V. Do not feed it from 12 V. | [RCS 4267](https://www.rcscomponents.kiev.ua/product/ld1117v33_4267.html) | Useful | 219 |
| Logic level converter, 8 channels | 2 | 48.00 | 96.00 | Connects 5 V signals to the 3.3 V ESP32 pins. It does not protect against 12 V. | [RCS 62426](https://www.rcscomponents.kiev.ua/product/peretvoriuvach-lohichnykh-rivniv-8-kanalnyi_62426.html) | Must have | 100 |

## Controls

| Part | Qty | Price, UAH | Total, UAH | What it is for | Shop link | Priority | In stock |
|---|---|---|---|---|---|---|---|
| Trimmer resistor 10 kΩ (3296W) | 5 | 12.00 | 60.00 | Sets a threshold by hand, for example a fan start point. | [RCS 98325](https://www.rcscomponents.kiev.ua/product/10-kohm-3296w-kls4-3296w-103_98325.html) | Useful | 448 |

## Mains 220 V

| Part | Qty | Price, UAH | Total, UAH | What it is for | Shop link | Priority | In stock |
|---|---|---|---|---|---|---|---|
| Film safety capacitor X2 100 nF 275 VAC | 16 | 3.96 | 63.36 | Mains only: with a 100 Ω 2 W resistor it reduces sparks on relay contacts that switch motors or pumps. | [RCS 204452](https://www.rcscomponents.kiev.ua/product/mpx-100nf-275vac-k-10-p-15mm-5x11x18mm-x2-104k275vacd1-yy-kondensator-plivkovyi_204452.html) | Must have | 1064 |
| Resistor 100 Ω 2 W | 20 | 3.12 | 62.40 | Mains only: the pair for the X2 capacitor. Resistors from an ordinary box are too weak here. | [RCS 55150](https://www.rcscomponents.kiev.ua/product/100-ohm-5-2w-vyv-mfr200ssjtb-100r-hitano_55150.html) | Must have | 781 |
