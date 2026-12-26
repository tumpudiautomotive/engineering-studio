# Field discharge

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-26.

## What it is
Switching off a field winding that holds 13 J at 3 A. The current goes on through a diode and an 8.2 ohm resistor and dies out in 0.2 s instead of 0.43 s with the diode alone. The transistor sees 49 V; a larger resistor would be faster, but would go beyond its 55 V.

## How to use it
1. In the Studio choose **File > Examples > Motor control > Field discharge**. An AI assistant uses `get_example` with the key `control_field_discharge`.
2. Press **Run** and confirm that you trust the program. It simulates 500 ms and can take up to about 65 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at Alternator, pin U: 2.41 V (-59.2 to 62.9)
- Speed of Alternator: 141 rad/s
- Voltage at Alternator, pin FN: 28.9 V (27.6 to 30.5)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Heat:** The hottest part for its limit is Dfree: about 55 °C, allowed are 150 °C, without a heat sink. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the voltage of Q1: 50.3 V of 55 V, 91 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 500 ms, in steps of at most 100 µs. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Alternator | EM Brno SVY 132M-4 wound-field synchronous machine | The generator that is controlled. Synchronous machine with a field winding on slip rings, 400 V, 20 A, 11 kW, 1500 rpm, field up to 5 A. | - |
| Tacho | maxon DCT 22 DC tachometer (118909) | Measures the speed: 0.52 V for every 1000 rpm. | - |
| Rtacho | 10 kΩ | A light load for the output of the sensor or meter, so that its voltage is well defined. 10 kΩ takes almost no current, so the reading stays right. | Rating: 250 mW power, under 1 % used (49.1 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RlU, RlV, RlW | 200 Ω | Loads the generator, one for each phase. The machine under test then has to work against a real torque. | Rating: 1 kW power, 1 % used (13.7 W) in the tested run. It is hardly loaded, so the smallest usual size is enough. Heat: 13.7 W, about 26 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Supply | - | The input supply of the whole circuit: 24 V. Everything else, also the controller, gets its power from here. | - |
| Cin | 470 µF | Delivers the current pulses of the switches, so that the supply sees an almost steady current. | Rating: 35 V voltage, 69 % used (24 V) in the tested run. |
| U2 | LM7812 | Makes 12 V for the control side from the input. | Heat: 252 mW, about 38 °C (allowed: 125 °C). |
| C12in | 330 nF | Sits at the input of the 12 V regulator. Its maker asks for about 330 nF there, so that the regulator does not swing. | Rating: 50 V voltage, 48 % used (24 V) in the tested run. |
| C12, C33 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 48 % used (12 V) in the tested run. |
| U3 | TLV1117-33 | Makes the 3.3 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 60 mW, about 31 °C (allowed: 125 °C). |
| U1 | STM32F4DISCOVERY | Runs the control program. A ready board is used, because it can be bought and programmed as it is. | - |
| Dfree | MBR10100 | Gives the current of the winding a way to go on when the switch opens. Without it the voltage would rise until something breaks. | Rating: 100 V reverse voltage, 24 % used (23.8 V) in the tested run. Heat: 478 mW, about 55 °C (allowed: 150 °C). Some values behind this are assumed, so it is only a first idea. |
| Rdis | 8.2 Ω | Takes up the energy of the field winding when it is switched off. A larger value empties it faster but gives a higher voltage peak. | Rating: 50 W power, 11 % used (5.71 W) in the tested run. Heat: 5.71 W, about 36 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Rsn | 4.7 Ω | Damps the voltage peak when the current is cut off, together with Csn (1 µF). | Rating: 2 W power, under 1 % used (6.46 nW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Csn | 1 µF | Takes the ringing of the wire at each switching edge into Rsn, where it ends as a little heat. | Rating: 100 V voltage, 50 % used (50.3 V) in the tested run. |
| Q1 | - | The main switch of the circuit. Its on-resistance of 22 mΩ keeps the loss while it is on small. | Rating: 55 V voltage, 91 % used (50.3 V); 16 V gate voltage, 21 % used (3.3 V) in the tested run. There is little reserve: a stronger part would last longer. |
| RgQ1 | 100 Ω | Limits the current of the controller pin while the gate fills. The pin drives this MOSFET directly, because it switches slowly or seldom. | Rating: 250 mW power, under 1 % used (1.23e-14 W) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RpdQ1 | 100 kΩ | Keeps the switch off while nothing drives its gate, for example during the start. 100 kΩ is small enough to hold the gate and large enough not to load the driver. | Rating: 250 mW power, under 1 % used (1.93e-17 W) in the tested run. It is hardly loaded, so the smallest usual size is enough. |

## Parts
21 parts: EM Brno SVY 132M-4 wound-field synchronous machine; maxon DCT 22 DC tachometer (118909); DC supply; LM7812; TLV1117-33; MBR10100; IRLZ44N MOSFET; 8 resistors, 5 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Field switch of a synchronous machine, on an STM32F4DISCOVERY: field on, and after 100 ms off again.  PB13: IRLZ44N.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
