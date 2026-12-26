# Wound-field AVR

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-26.

## What it is
Voltage regulator of an alternator: it changes the field current until the phases reach 195 V peak, and holds them there while the rotor slows down. The field circuit runs from 24 V. The supply comes in through a noise filter (Cfilt, Lfilt, Chf). The capacitor Cpe from ground to the metal case (net pe) gives the noise from the motor winding a short way back; Rpe keeps the case from charging up.

## How to use it
1. In the Studio choose **File > Examples > Motor control > Wound-field AVR**. An AI assistant uses `get_example` with the key `control_wound_alternator_avr`.
2. Press **Run** and confirm that you trust the program. It simulates 150 ms and can take up to about 125 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at Alternator, pin U: 6.33 V (-194 to 196)
- Speed of Alternator: 152 rad/s
- Current sensor signal (Amp, pin OUT): 1.85 V

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Switching frequency:** 5 kHz, so one period takes 200 µs. The winding of the motor smooths the current within that time. It is low on purpose, because the switches lose power at every edge. The motor can be heard at this frequency.
- **Noise filter:** Cfilt, Lfilt, Chf, Cpe keep the switching noise off the supply cable. Calculated result: 29 dB below the limit for homes (CISPR 32 class B). The wires of your real layout change this, so it is only a first idea.
- **Heat:** The hottest part for its limit is Dfree: about 54 °C, allowed are 150 °C, without a heat sink. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the voltage of Cin: 24.2 V of 35 V, 69 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 150 ms, in steps of at most 20 µs: at least 10 points in every switching period, and the edges are calculated finer. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Alternator | EM Brno SVY 132M-4 wound-field synchronous machine | The generator that is controlled. Synchronous machine with a field winding on slip rings, 400 V, 20 A, 11 kW, 1500 rpm, field up to 5 A. | - |
| Tacho | maxon DCT 22 DC tachometer (118909) | Measures the speed: 0.52 V for every 1000 rpm. | - |
| Rtacho | 10 kΩ | A light load for the output of the sensor or meter, so that its voltage is well defined. 10 kΩ takes almost no current, so the reading stays right. | Rating: 250 mW power, under 1 % used (57.3 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RlU, RlV, RlW | 200 Ω | Loads the generator, one for each phase. The machine under test then has to work against a real torque. | Rating: 1 kW power, 10 % used (97.8 W) in the tested run. Heat: 97.8 W, about 35 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Supply | - | The input supply of the whole circuit: 24 V. Everything else, also the controller, gets its power from here. | - |
| Cfilt | 10 µF | Part of the noise filter at the input: it keeps the noise of the switching away from the supply cable. With Lfilt (10 µH) it blocks everything well above 16 kHz. | Rating: 50 V voltage, 48 % used (24 V) in the tested run. |
| Lfilt | 10 µH | Coil of the noise filter at the input. It holds the switching noise back and lets the supply current through. With Cfilt (10 µF) it works above about 16 kHz, the circuit switches at 5 kHz. | Rating: 20 A peak current, 11 % used (2.12 A) in the tested run. |
| Chf | 10 µF | Takes the fast part of the switching current. A small ceramic capacitor does that much better than the large Cin, whose inner resistance is higher. | Rating: 50 V voltage, 48 % used (24.2 V); 3 A ripple current, 3 % used (82 mA) in the tested run. |
| Cpe | 1 µF | Gives the noise that reaches the metal case over the winding and the heat sinks a short way back, so it does not travel along the cables. 1 µF is allowed here because the circuit runs on a safe low voltage. On the mains such a capacitor must stay very small. | - |
| Rpe | 1 MΩ | Keeps the metal case (net pe) from charging up. 1 MΩ is far too large to carry any useful current, so it changes nothing else. | - |
| Cin | 470 µF | Delivers the current pulses of the switches, so that the supply sees an almost steady current. | Rating: 35 V voltage, 69 % used (24.2 V); 3 A ripple current, 38 % used (1.13 A) in the tested run. |
| U2 | LM7812 | Makes 12 V for the control side from the input. | Heat: 345 mW, about 42 °C (allowed: 125 °C). |
| C12in | 330 nF | Sits at the input of the 12 V regulator. Its maker asks for about 330 nF there, so that the regulator does not swing. | Rating: 50 V voltage, 48 % used (24.2 V); 500 mA ripple current, under 1 % used (2.88 mA) in the tested run. |
| C12, C33, C5 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 48 % used (12 V) in the tested run. |
| U3 | TLV1117-33 | Makes the 3.3 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 83.2 mW, about 33 °C (allowed: 125 °C). |
| U4 | TLV1117-50 | Makes the 5 V for the parts that need 5 V. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 60 mW, about 31 °C (allowed: 125 °C). |
| Rs | 5 mΩ | Measures the current: every ampere gives 5 mV. Amp makes that large enough for the controller. The value is small so that little is lost: 20.5 mW in the tested run. | Rating: 2 W power, 1 % used (20.5 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Camp | 100 nF | Sits right at the supply pin of the amplifier and covers its short current needs. 100 nF is the usual value for a chip that takes little current. | Rating: 16 V voltage, 21 % used (3.3 V) in the tested run. |
| Amp | INA240A1 current-sense amplifier | Makes the small voltage of the current shunt 20 times larger, so that the controller can read it. This type also ignores the fast jumps of a switched wire. | - |
| U1 | STM32F4DISCOVERY | Runs the control program. A ready board is used, because it can be bought and programmed as it is. | - |
| Dfree | MBR1060 | Gives the current of the winding a way to go on when the switch opens. Without it the voltage would rise until something breaks. | Rating: 60 V reverse voltage, 40 % used (24 V) in the tested run. Heat: 472 mW, about 54 °C (allowed: 150 °C). Some values behind this are assumed, so it is only a first idea. |
| Q1 | - | The main switch of the circuit. Its on-resistance of 22 mΩ keeps the loss while it is on small. | Rating: 55 V voltage, 45 % used (24.9 V); 16 V gate voltage, 21 % used (3.32 V) in the tested run. Heat: 351 mW, about 47 °C (allowed: 175 °C). Some values behind this are assumed, so it is only a first idea. |
| RgQ1 | 100 Ω | Limits the current of the controller pin while the gate fills. The pin drives this MOSFET directly, because it switches slowly or seldom. | Rating: 250 mW power, under 1 % used (174 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RpdQ1 | 100 kΩ | Keeps the switch off while nothing drives its gate, for example during the start. 100 kΩ is small enough to hold the gate and large enough not to load the driver. | Rating: 250 mW power, under 1 % used (69.4 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RmU, RmV, RmW | 1 MΩ | Upper half of a voltage divider with RgU. It divides the voltage by 607, so that the part that measures it gets only a few volts. The large value wastes little: 998 nA per volt. | Rating: 250 mW power, 8 % used (19.5 mW) in the tested run. |
| RhU, RhV, RhW | 3.3 kΩ | Lifts the measured mains voltage to the middle of the input range, so that the controller can read both half waves. | Rating: 250 mW power, under 1 % used (848 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RgU, RgV, RgW | 3.3 kΩ | Lower half of the voltage divider with RmU. The two values together set the ratio: the voltage is divided by 607. | Rating: 250 mW power, under 1 % used (835 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rn | 1 MΩ | Ties the middle of the machine to ground for the calculation. Its value is so large that no useful current flows. | Rating: 250 mW power, under 1 % used (1.46 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |

## Parts
38 parts: EM Brno SVY 132M-4 wound-field synchronous machine; maxon DCT 22 DC tachometer (118909); DC supply; LM7812; TLV1117-33; TLV1117-50; INA240A1 current-sense amplifier; MBR1060; IRLZ44N MOSFET; 18 resistors, 9 capacitors, 1 inductor; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Voltage regulator of an alternator, on an STM32F4DISCOVERY (16 MHz HSI clock after reset).
TIM1 PA8: IRLZ44N in the field circuit, 5 kHz.  PA1, PA2, PA3: phase voltages through 1 Mohm and 3.3 kohm around 1.65 V.
PA4: field current, 0.1 V per ampere around 1.65 V (INA240A1 on 5 mohm).
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
