# How to connect

## Pin safety: every time you build

- **Parts:** Multimeter
- **How:** 1. Wire with all power off. 2. Check that 3.3 V, 5 V and 12 V are not shorted to GND or to each other. 3. Turn power on without the ESP32 and measure the voltage at each of its sockets. 4. Plug the ESP32 in with power off.
- **Watch out:** Keep 12 V on a separate breadboard and give it its own wire color. With a bench supply, set a low current limit first, about 0.3 to 0.5 A.

## Pin safety: a wire from an output pin

- **Parts:** 330 Ω
- **How:** Pin → 330 Ω → wire. If the wire touches GND, only about 10 mA flows, which the pin survives.
- **Watch out:** For I2C use 100 to 220 Ω. The resistor alone does not protect against 12 V.

## Pin safety: an input that may touch 5 V or 12 V by mistake

- **Parts:** 1 kΩ, two 1N5819
- **How:** Wire → 1 kΩ → pin. At the pin: one diode to 3.3 V, stripe towards 3.3 V, and one diode to GND, stripe towards the pin.
- **Watch out:** For accidents, not for a constant 12 V signal. Use it for buttons and slow signals, not for SPI or accurate analog readings.

## Pin safety: read a real 5 V or 12 V signal

- **Parts:** PC817A, 1 kΩ (5 V) or 2.2 kΩ (12 V), 10 kΩ
- **How:** Signal → resistor → leg 1. Leg 2 → signal GND. Leg 3 → ESP32 GND. Leg 4 → ESP32 pin, with 10 kΩ from the pin to 3.3 V.
- **Watch out:** The reading is inverted: signal on gives LOW. Leg 1 is next to the dot on the case.

## Pin safety: the same with a transistor

- **Parts:** 2N2222A, two 10 kΩ
- **How:** Signal → 10 kΩ → base. Emitter → common GND. Collector → ESP32 pin, with 10 kΩ from the pin to 3.3 V.
- **Watch out:** Also inverted. Cheaper than an optocoupler, but the grounds are joined.

## Pin safety: protect the 5 V line of an ESP32

- **Parts:** 0.9 A resettable fuse, P6KE6.8A
- **How:** 5 V from the converter → fuse → 5V pin of the board. P6KE6.8A from that pin to GND, stripe towards 5 V.
- **Watch out:** It protects only when you power the board through its 5V pin. Keep a fuse on the 12 V line too.

## Pin safety: feed sensors with 3.3 V

- **Parts:** LD1117V33, 100 nF, 10 µF
- **How:** Take sensor power from a separate LD1117V33 on the 5 V line, not from the board's 3.3 V pin. Join the grounds.
- **Watch out:** Nothing in this kit saves an ESP32 if 12 V touches its 3.3 V pin. Keep 12 V wires far from it.

## Pin safety: USB and a converter at the same time

- **Parts:** 1N5819
- **How:** Converter 5 V → diode → 5V pin of the board, stripe towards the board.
- **Watch out:** Without the diode, current can flow back into your computer or the converter.

## Power an ESP32 board steadily

- **Parts:** 100 nF, 100 µF (or 470 µF)
- **How:** Put both capacitors between 5 V and GND, close to the board. Add 100 nF next to every sensor and chip.
- **Watch out:** On electrolytic capacitors the striped side is minus. Reversed, they can burst.

## Drive a bare 5 V relay

- **Parts:** 2N2222A, 470 Ω, 1N4007
- **How:** ESP32 pin → 470 Ω → base. Emitter → GND. Collector → relay coil → 5 V. Diode across the coil, stripe towards 5 V.
- **Watch out:** Check the transistor's pin order with the multimeter. It differs between makers.

## Drive several bare relays

- **Parts:** ULN2803APG
- **How:** ESP32 pins → inputs. Outputs → relay coils → 5 V. Pin 9 → GND, pin 10 → the coils' 5 V. The diodes are inside.
- **Watch out:** Keep the total current within what your USB supply can give: a 5 V relay often needs about 70 mA.

## Control a 4-wire PWM fan

- **Parts:** 2N2222A, 1 kΩ, 10 kΩ, 1 nF
- **How:** 12 V → fan plus. Pin → 1 kΩ → base, collector → fan PWM wire, emitter → GND. Use a 25 kHz signal. Tachometer wire → ESP32 pin, with 10 kΩ to 3.3 V and 1 nF to GND.
- **Watch out:** The transistor inverts the signal: 100% in code gives the lowest fan speed, 0% the highest. Join the grounds of the 12 V adapter and the ESP32.

## Control a 2-wire fan or a 12 V LED strip

- **Parts:** IRLZ44N, 220 Ω, 10 kΩ, 1N5819 (fan only), resettable fuse
- **How:** 12 V → fuse → load → drain. Source → GND. Pin → 220 Ω → gate, 10 kΩ from gate to GND. For a fan, 1N5819 across it, stripe towards 12 V.
- **Watch out:** Stay below about 2 A: a 3.3 V pin does not open this MOSFET fully. For quiet, smooth fan speed, use one of your buck-boost converters.

## Protect a 12 V input

- **Parts:** Resettable fuse, P6KE18A, 1000 µF, 100 nF
- **How:** Adapter plus → fuse → the 12 V line. P6KE18A from 12 V to GND, stripe towards 12 V. Both capacitors after the fuse.
- **Watch out:** Use capacitors rated 25 V here, not 16 V.

## Make 3.3 V from 5 V

- **Parts:** LD1117V33, 100 nF, 10 µF
- **How:** 5 V → input with 100 nF to GND. Output → sensors with 10 µF to GND.
- **Watch out:** Look up the pin order: the middle pin and the metal tab are the output, not GND.

## Connect a 5 V signal to the ESP32

- **Parts:** Logic level converter
- **How:** Low side → 3.3 V, high side → 5 V, common GND. Signals pass straight through.
- **Watch out:** ESP32 pins are damaged by 5 V. The converter does not protect against 12 V: use an optocoupler for that.

## End an RS-485 or CAN line

- **Parts:** 120 Ω
- **How:** One 120 Ω resistor between the two bus wires at each end of the line: two in total.
- **Watch out:** Many converter modules already have it. Measure between the bus wires with the power off.

## Switch 220 V

- **Parts:** Ready relay module. Not in this shopping list: closed box, 2 cable glands, fuse holder with fuse, varistor, mains connectors
- **How:** Live → fuse → relay COM. Relay NO → load. Neutral goes straight to the load. Varistor between live (after the fuse) and neutral.
- **Watch out:** Mains can kill. Unplug before opening the box and close it before plugging in. Never on a breadboard. Use mains cable of at least 0.75 mm², not hook-up wire, and connect the earth wire of the load straight through. Have an electrician check the first one.

## Reduce sparks when 220 V feeds a motor or pump

- **Parts:** X2 100 nF, 100 Ω 2 W
- **How:** Join the capacitor and resistor in series, then connect the pair across relay COM and NO.
- **Watch out:** A small current always flows through it, so an LED lamp may glow when off. Leave it out for LED lamps.
