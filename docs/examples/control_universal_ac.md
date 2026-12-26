# Universal motor AC (TRIAC)

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-26.

## What it is
Speed setting of a universal motor on 120 V, 60 Hz with a triac that switches on later or earlier in each half wave. The triac and the neutral wire sit on the +15 V rail, so the gate current flows out of the triac in both half waves. The electronics are connected to the mains: not safe to touch.

## How to use it
1. In the Studio choose **File > Examples > Motor control > Universal motor AC (TRIAC)**. An AI assistant uses `get_example` with the key `control_universal_ac`.
2. Press **Run** and confirm that you trust the program. It simulates 500 ms and can take up to about 130 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 413 rad/s (403 to 423)
- Voltage at Triac, pin T2: 10.2 V (-155 to 185)
- Voltage at Q1, pin B: 0.238 V (0 to 0.78)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Heat:** The hottest part for its limit is Rload: about 84 °C, allowed are 155 °C, without a heat sink. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the voltage of C15: 15 V of 25 V, 60 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 500 ms, in steps of at most 50 µs. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Mains | - | The input: 120 V, 60 Hz. This is mains voltage: dangerous to touch in a real build. | - |
| Aux | MEAN WELL IRM-10-15 supply module | Makes 15 V for the control side directly from the high bus voltage. It is a ready, isolated module, which is safer than building this small supply again. | - |
| C15 | 470 µF | Smooths the output of the small supply and keeps its regulator stable. 470 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 60 % used (15 V); 500 mA ripple current, 1 % used (6.3 mA) in the tested run. |
| U2 | LM7812 | Makes 12 V for the control side from the input. | Heat: 135 mW, about 32 °C (allowed: 125 °C). |
| C12, C33 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 48 % used (12 V) in the tested run. |
| U3 | TLV1117-33 | Makes the 3.3 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 61.4 mW, about 31 °C (allowed: 125 °C). |
| Motor | SX9525 universal motor (120 V, 1.5 kW) | The motor that is driven. Universal motor, 120 V, 1.5 kW, 20,000 rpm: field and armature in series, so it runs on AC and on DC, as in vacuum cleaners and power tools. | - |
| Generator | maxon RE 40 DC motor (148867) | A second machine on the same shaft. It works as a generator and loads the motor, like the brake on a test bench. Brushed DC motor, 24 V, 150 W. | - |
| Rload | 2 Ω | Loads the generator on the shaft. The electrical power it takes is the torque the motor has to deliver. A smaller value would load the motor more. | Rating: 100 W power, 59 % used (58.9 W) in the tested run. Heat: 58.9 W, about 84 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Tacho | maxon DCT 22 DC tachometer (118909) | Measures the speed: 0.52 V for every 1000 rpm. | - |
| Rtacho | 10 kΩ | A light load for the output of the sensor or meter, so that its voltage is well defined. 10 kΩ takes almost no current, so the reading stays right. | Rating: 250 mW power, under 1 % used (418 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rf | 1 kΩ | Smooths the measured signal together with Cf: they let changes slower than about 1.6 kHz through and stop faster noise. | Rating: 250 mW power, under 1 % used (466 nW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Cf | 100 nF | Smooths the measured signal together with Rf: they let changes slower than about 1.6 kHz through and stop faster noise. | Rating: 16 V voltage, 13 % used (2.14 V) in the tested run. |
| U1 | STM32F4DISCOVERY | Runs the control program. A ready board is used, because it can be bought and programmed as it is. | - |
| Rz1 | 1 MΩ | Upper half of a voltage divider with Rz3. It divides the voltage by 201, so that the part that measures it gets only a few volts. The large value wastes little: 995 nA per volt. | Rating: 250 mW power, 6 % used (14.4 mW) in the tested run. |
| Rz2 | 10 kΩ | Together with its capacitor it sets how quickly the output is corrected. It keeps the regulator calm. | Rating: 250 mW power, under 1 % used (286 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rz3 | 10 kΩ | Lower half of the voltage divider with Rz1. The two values together set the ratio: the voltage is divided by 201. | Rating: 250 mW power, under 1 % used (330 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rb | 470 Ω | Limits the base current of the transistor to what the controller pin can give. | Rating: 250 mW power, 1 % used (3.72 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Q1 | 2N2222 | A small transistor that makes the weak controller signal stronger for the next part. | - |
| Rg | 120 Ω | Limits the gate current to what the part and the controller pin can take (120 Ω). | Rating: 2 W power, 23 % used (469 mW) in the tested run. Heat: 469 mW, about 48 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Rgt | 1 kΩ | Holds the gate at rest, so that noise on the wire cannot switch the part on by accident. | Rating: 250 mW power, under 1 % used (533 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Triac | BTA16-600B | Switches alternating current in both directions. The moment of the gate pulse in each half wave sets how much power gets through. | - |
| Rsn | 100 Ω | Damps the voltage peak when the current is cut off, together with Csn (100 nF). | Rating: 2 W power, 9 % used (179 mW) in the tested run. Heat: 179 mW, about 34 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Csn | 100 nF | Takes the ringing of the wire at each switching edge into Rsn, where it ends as a little heat. | Rating: 630 V voltage, 31 % used (195 V); 500 mA ripple current, 8 % used (42.5 mA) in the tested run. |

## Parts
25 parts: AC power source; MEAN WELL IRM-10-15 supply module; LM7812; TLV1117-33; SX9525 universal motor (120 V, 1.5 kW); maxon RE 40 DC motor (148867); maxon DCT 22 DC tachometer (118909); 2N2222; BTA16-600B; 10 resistors, 5 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Speed control of a universal motor with a triac, on an STM32F4DISCOVERY (16 MHz HSI clock after reset).
Every half wave the triac is fired a little later or earlier: later means less voltage.
PA1: tachometer, 0.52 V per 1000 rpm.  PA4: the mains through 1 Mohm, 1.716 V when it crosses zero.
PB13: base of the 2N2222 that pulls gate current out of the BTA16-600B.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
