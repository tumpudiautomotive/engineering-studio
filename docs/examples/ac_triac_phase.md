# TRIAC lamp dimmer

> Real parts, controlled by a program on an Arduino Uno. Tested on 2026-12-26.

## What it is
24 V AC lamp dimmer: BT136-600E triac (made for direct microcontroller drive) with T1 on the common ground, 12 ohm 50 W load (a 24 V 50 W lamp), firing angle 60 degrees in both half waves. One divider sees the positive half; the end of the positive half starts the negative one. The mains comes in through a noise filter: a 47 µH coil in the live wire between two film capacitors of 4.7 µF (class X2 for mains).

## How to use it
1. In the Studio choose **File > Examples > Mains, rectifiers and inverters > TRIAC lamp dimmer**. An AI assistant uses `get_example` with the key `ac_triac_phase`.
2. Press **Run** and confirm that you trust the program. It simulates 100 ms and can take up to about 25 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at Load, pin P: -4.24 V (-34.6 to 33.4)
- Voltage at Load, pin N: -0.148 V (-30.6 to 31.1)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Noise filter:** Cx1, Lfilt, Cx2 keep the switching noise off the supply cable. Calculated result: 29 dB below the limit for homes (CISPR 32 class B). The wires of your real layout change this, so it is only a first idea.
- **Heat:** The hottest part for its limit is Load: about 88 °C, allowed are 155 °C, without a heat sink. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the voltage of Craw: 32.5 V of 50 V, 65 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 100 ms, in steps of at most 20 µs. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Mains | - | The input: 24 V, 50 Hz. This low voltage comes from a safety transformer, so the circuit can be tried without touching mains voltage. | - |
| Cx1, Cx2 | 4.7 µF | Part of the noise filter at the input: it short-circuits the noise between the wires. | Rating: 100 V voltage, 35 % used (35.2 V); 3 A ripple current, 4 % used (128 mA) in the tested run. |
| Lfilt | 47 µH | Coil of the noise filter at the input. It holds the switching noise back and lets the supply current through. With Cx1 (4.7 µF) it works above about 11 kHz. | Rating: 15 A peak current, 27 % used (4.06 A) in the tested run. |
| Rline | 200 mΩ | Stands for the resistance of the wires and the source (200 mΩ). Without it the simulation would show currents that are too good to be true. | Rating: 5 W power, 11 % used (539 mW) in the tested run. Heat: 539 mW, about 36 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Load | 12 Ω | The load that uses the output: 12 Ω. | Rating: 50 W power, 63 % used (31.6 W) in the tested run. Heat: 31.6 W, about 88 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Triac | BT136-600E | Switches alternating current in both directions. The moment of the gate pulse in each half wave sets how much power gets through. | - |
| Rg | 220 Ω | Limits the gate current to what the part and the controller pin can take (220 Ω). | Rating: 250 mW power, under 1 % used (1.66 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rgt | 1 kΩ | Holds the gate at rest, so that noise on the wire cannot switch the part on by accident. | Rating: 250 mW power, under 1 % used (14.1 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Drail1 | 1N4007 | Rectifies a little mains power for the control electronics. | - |
| Craw | 470 µF | Smooths the rectified mains between two peaks, so that the small regulator always has enough input voltage. | Rating: 50 V voltage, 65 % used (32.5 V); 500 mA ripple current, 13 % used (63.6 mA) in the tested run. |
| U2 | LM7812 | Makes 12 V for the control side from the input. | Heat: 360 mW, about 43 °C (allowed: 125 °C). |
| C12 | 1 µF | Smooths the output of the small supply and keeps its regulator stable. 1 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 48 % used (12 V) in the tested run. |
| U3 | TLV1117-50 | Makes the 5 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 60 mW, about 31 °C (allowed: 125 °C). |
| C5 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 10 V voltage, 50 % used (5 V) in the tested run. |
| RzA | 68 kΩ | Upper half of a voltage divider with RzbA. It divides the voltage by 7.8, so that the part that measures it gets only a few volts. The large value wastes little: 12.8 µA per volt. | Rating: 500 mW power, 1 % used (7.14 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RzbA | 10 kΩ | Lower half of the voltage divider with RzA. The two values together set the ratio: the voltage is divided by 7.8. | Rating: 250 mW power, under 1 % used (404 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RzfA | 1 kΩ | Limits the current into the controller pin, so that the small diode can hold the voltage within its limits. | Rating: 250 mW power, under 1 % used (41.2 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| DzA | 1N4148 | Keeps the voltage at the controller pin within its limits during the negative half wave. | - |
| U1 | Arduino Uno / ATmega328P | Runs the control program. A ready board is used, because it can be bought and programmed as it is. | - |

## Parts
20 parts: AC power source; BT136-600E; 1N4007; LM7812; TLV1117-50; 1N4148; 7 resistors, 5 capacitors, 1 inductor; Arduino Uno.

## The program
Written in C++ (Arduino). From its first lines:

```
Triac dimmer: gate on D9, line divider on A0
Phase control at a fixed firing angle. The sketch keeps reading the zero-cross dividers; when a half wave starts it waits
for the firing angle and gives the gate a 200 us pulse.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
