# SCR full-wave rectifier

> Real parts, controlled by a program on an Arduino Uno. Tested on 2026-12-26.

## What it is
Full-wave controlled rectifier from an 18-0-18 V centre-tapped secondary: two BT151-800R SCRs with their cathodes on the common ground (so the Arduino drives the gates directly), 10 ohm load from ground to the centre tap, firing angle 60 degrees. The mains comes in through a noise filter: a 47 µH coil in each wire between two film capacitors of 4.7 µF (class X2 for mains).

## How to use it
1. In the Studio choose **File > Examples > Mains, rectifiers and inverters > SCR full-wave rectifier**. An AI assistant uses `get_example` with the key `rectifier_scr_center`.
2. Press **Run** and confirm that you trust the program. It simulates 100 ms and can take up to about 30 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at Load, pin N: -11.7 V (-23.8 to 0)
- Voltage at SCR1, pin A: -15 V (-49.3 to 18.9)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Noise filter:** Cx1A, LfiltA, Cx2A, Cx1B, LfiltB, Cx2B keep the switching noise off the supply cable. Calculated result: 29 dB below the limit for homes (CISPR 32 class B). The wires of your real layout change this, so it is only a first idea.
- **Heat:** The hottest part for its limit is Load: about 68 °C, allowed are 155 °C, without a heat sink. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the voltage of C5: 5 V of 10 V, 50 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 100 ms, in steps of at most 20 µs. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Mains | - | The input: 18 V, 50 Hz. This low voltage comes from a safety transformer, so the circuit can be tried without touching mains voltage. | - |
| Cx1A, Cx2A, Cx1B, Cx2B | 4.7 µF | Part of the noise filter at the input: it short-circuits the noise between the wires. | Rating: 100 V voltage, 26 % used (25.9 V); 3 A ripple current, 2 % used (59.6 mA) in the tested run. |
| LfiltA, LfiltB | 47 µH | Coil of the noise filter at the input. It holds the switching noise back and lets the supply current through. With Cx1A (4.7 µF) it works above about 11 kHz. | Rating: 15 A peak current, 21 % used (3.19 A) in the tested run. |
| RwA, RwB | 200 mΩ | Stands for the resistance of the wires and the source (200 mΩ). Without it the simulation would show currents that are too good to be true. | Rating: 5 W power, 5 % used (263 mW) in the tested run. Heat: 263 mW, about 30 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| SCR1, SCR2 | BT151-800R | Switches on with a gate pulse at a chosen moment of the mains wave and goes off by itself when the current ends. The later the pulse, the less voltage reaches the load. | - |
| Load | 10 Ω | The load that uses the output: 10 Ω. | Rating: 50 W power, 43 % used (21.7 W) in the tested run. Heat: 21.7 W, about 68 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Rg1, Rg2 | 220 Ω | Limits the gate current to what the part and the controller pin can take (220 Ω). | Rating: 250 mW power, under 1 % used (694 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rgk1, Rgk2 | 1 kΩ | Holds the gate at rest, so that noise on the wire cannot switch the part on by accident. | Rating: 250 mW power, under 1 % used (4.32 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Drail1, Drail2 | 1N4007 | Rectifies a little mains power for the control electronics. | - |
| Craw | 470 µF | Smooths the rectified mains between two peaks, so that the small regulator always has enough input voltage. | Rating: 50 V voltage, 37 % used (18.5 V); 500 mA ripple current, 17 % used (87 mA) in the tested run. |
| U2 | LM7812 | Makes 12 V for the control side from the input. | Heat: 169 mW, about 33 °C (allowed: 125 °C). |
| C12 | 1 µF | Smooths the output of the small supply and keeps its regulator stable. 1 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 48 % used (12 V) in the tested run. |
| U3 | TLV1117-50 | Makes the 5 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 60 mW, about 31 °C (allowed: 125 °C). |
| C5 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 10 V voltage, 50 % used (5 V) in the tested run. |
| RzA, RzB | 47 kΩ | Upper half of a voltage divider with RzbA. It divides the voltage by 5.7, so that the part that measures it gets only a few volts. The large value wastes little: 17.5 µA per volt. | Rating: 500 mW power, 3 % used (12.6 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RzbA, RzbB | 10 kΩ | Lower half of the voltage divider with RzA. The two values together set the ratio: the voltage is divided by 5.7. | Rating: 250 mW power, under 1 % used (152 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RzfA, RzfB | 1 kΩ | Limits the current into the controller pin, so that the small diode can hold the voltage within its limits. | Rating: 250 mW power, under 1 % used (183 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| DzA, DzB | 1N4148 | Keeps the voltage at the controller pin within its limits during the negative half wave. | - |
| U1 | Arduino Uno / ATmega328P | Runs the control program. A ready board is used, because it can be bought and programmed as it is. | - |

## Parts
32 parts: BT151-800R × 2; 1N4007 × 2; 1N4148 × 2; Centre-tapped AC source; LM7812; TLV1117-50; 13 resistors, 7 capacitors, 2 inductors; Arduino Uno.

## The program
Written in C++ (Arduino). From its first lines:

```
Centre-tap SCR rectifier: SCR1 on D9 (winding end A on A0), SCR2 on D10 (end B on A1)
Phase control at a fixed firing angle. The sketch keeps reading the zero-cross dividers; when a half wave starts it waits
for the firing angle and gives the gate a 200 us pulse.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
