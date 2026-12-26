# Boost PFC, voltage loop only

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-26.

## What it is
Boost converter behind a mains-type rectifier with a voltage loop only. The output is steady, but the input current follows the input voltage only roughly. Compare it with the closed-loop version. It is asynchronous: a MUR460 diode leads to the output, not a second MOSFET. Why: the load takes only about 0.4 A, so the diode loss stays small, and one low-side gate signal per stage is enough. The synchronous way, without a diode bridge, is shown in the example "Totem-pole PFC". The mains comes in through a noise filter: a 47 µH coil in the live wire between two film capacitors of 4.7 µF (class X2 for mains). Cpe from ground to the metal case (net pe) gives the noise of the switching wires a short way back. This is allowed because a safety transformer makes the low voltage.

## How to use it
1. In the Studio choose **File > Examples > Mains, rectifiers and inverters > Boost PFC, voltage loop only**. An AI assistant uses `get_example` with the key `pfc_boost`.
2. Press **Run** and confirm that you trust the program. It simulates 50 ms and can take up to about 255 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Output voltage (Cout, pin P): 35.6 V (34.2 to 36.9)
- Voltage at Rshunt, pin N: -0.0455 V (-0.206 to 0.00439)
- Voltage at D1, pin K: 13.6 V (0.00207 to 24.8)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Switching frequency:** 50 kHz, so one period takes 20 µs. A higher frequency would allow a smaller L1 and smaller capacitors, but the switches lose power at every edge. A lower one would need larger parts.
- **Noise filter:** Cx1, Lfilt, Cx2, Cpe keep the switching noise off the supply cable. Calculated result: 29 dB below the limit for homes (CISPR 32 class B). The wires of your real layout change this, so it is only a first idea.
- **Heat:** The hottest part for its limit is Load: about 87 °C, allowed are 155 °C, without a heat sink. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the gate voltage of Q1: 12.7 V of 16 V, 79 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 50 ms, in steps of at most 1 µs: at least 20 points in every switching period, and the edges are calculated finer. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Mains | - | The input: 18 V, 50 Hz. This low voltage comes from a safety transformer, so the circuit can be tried without touching mains voltage. | - |
| Cx1, Cx2 | 4.7 µF | Part of the noise filter at the input: it short-circuits the noise between the wires. | Rating: 3 A ripple current, 28 % used (840 mA); 100 V voltage, 26 % used (26.3 V) in the tested run. |
| Lfilt | 47 µH | Coil of the noise filter at the input. It holds the switching noise back and lets the supply current through. With Cx1 (4.7 µF) it works above about 11 kHz, the circuit switches at 50 kHz. | Rating: 15 A peak current, 19 % used (2.89 A) in the tested run. |
| Cpe | 1 µF | Gives the noise that reaches the metal case over the winding and the heat sinks a short way back, so it does not travel along the cables. 1 µF is allowed here because the circuit runs on a safe low voltage. On the mains such a capacitor must stay very small. | - |
| Rpe | 1 MΩ | Keeps the metal case (net pe) from charging up. 1 MΩ is far too large to carry any useful current, so it changes nothing else. | - |
| Rline | 200 mΩ | Stands for the resistance of the wires and the source (200 mΩ). Without it the simulation would show currents that are too good to be true. | Rating: 5 W power, 8 % used (396 mW) in the tested run. Heat: 396 mW, about 33 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| D1, D2, D3, D4 | 1N5408 | Part of the mains rectifier: it lets the current through in one direction only. A slow, robust type is right here, because the mains changes slowly. | Heat: 304 mW, about 43 °C (allowed: 150 °C). Some values behind this are assumed, so it is only a first idea. |
| Rshunt | 50 mΩ | Measures the current: every ampere gives 50 mV. The controller or the protection reads it. The value is small so that little is lost: 98.9 mW in the tested run. | Rating: 1 W power, 10 % used (98.9 mW) in the tested run. Heat: 98.9 mW, about 35 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Rvr1 | 100 kΩ | Upper half of a voltage divider with Rvr2. It divides the voltage by 11, so that the part that measures it gets only a few volts. The large value wastes little: 9.09 µA per volt. | Rating: 250 mW power, under 1 % used (2.33 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rvr2 | 10 kΩ | Lower half of the voltage divider with Rvr1. The two values together set the ratio: the voltage is divided by 11. | Rating: 250 mW power, under 1 % used (233 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rfr, Rfo | 1 kΩ | Smooths the measured signal together with Cfr: they let changes slower than about 16 kHz through and weaken the 50 kHz of the switching to about 30 %. | Rating: 250 mW power, under 1 % used (28.1 nW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Cfr, Cfo | 1 nF | Smooths the measured signal together with Rfr: they let changes slower than about 16 kHz through and weaken the 50 kHz of the switching to about 30 %. | Rating: 16 V voltage, 19 % used (2.98 V) in the tested run. |
| Cr | 1 µF | Smooths only the switching ripple behind the rectifier. It is small on purpose: the voltage must follow the mains, so that the current can follow it too. | Rating: 500 mA ripple current, 45 % used (227 mA); 63 V voltage, 39 % used (24.8 V) in the tested run. |
| Cout | 1 mF | Steadies the output voltage between two switching periods and when the load changes. | Rating: 63 V voltage, 62 % used (38.8 V); 3 A ripple current, 38 % used (1.15 A) in the tested run. |
| Load | 80 Ω | The load that uses the output: 80 Ω. | Rating: 25 W power, 62 % used (15.4 W) in the tested run. Heat: 15.4 W, about 87 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Rvo1 | 120 kΩ | Upper half of a voltage divider with Rvo2. It divides the voltage by 13, so that the part that measures it gets only a few volts. The large value wastes little: 7.69 µA per volt. | Rating: 250 mW power, 4 % used (8.76 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rvo2 | 10 kΩ | Lower half of the voltage divider with Rvo1. The two values together set the ratio: the voltage is divided by 13. | Rating: 250 mW power, under 1 % used (730 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Drail1 | 1N4007 | Rectifies a little mains power for the control electronics. | - |
| Craw | 470 µF | Smooths the rectified mains between two peaks, so that the small regulator always has enough input voltage. | Rating: 50 V voltage, 48 % used (23.9 V); 500 mA ripple current, 38 % used (191 mA) in the tested run. |
| U2 | LM7812 | Makes 12 V for the gate drivers from the input. MOSFETs of this kind are fully on at about 10 V, and their gates break above 16 V to 20 V, so 12 V is a good middle. | Heat: 277 mW, about 39 °C (allowed: 125 °C). |
| C12 | 1 µF | Smooths the output of the small supply and keeps its regulator stable. 1 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 48 % used (12 V); 500 mA ripple current, 2 % used (11.7 mA) in the tested run. |
| U3 | TLV1117-33 | Makes the 3.3 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 60 mW, about 31 °C (allowed: 125 °C). |
| C5 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 10 V voltage, 33 % used (3.3 V) in the tested run. |
| U1 | NUCLEO-F401RE | Runs the control program and drives Driver1. A ready board is used, because it can be bought and programmed as it is. | - |
| Driver1 | - | Makes strong gate signals from the weak signal of the controller. A controller pin gives 3.3 V or 5 V and a few milliamperes. The gates need about 12 V and a short, strong current. | - |
| L1 | 33 µH | Smooths the mains current, so that it can follow the shape of the mains voltage. 33 µH at 50 kHz keeps the current ripple moderate: half the value would double the ripple, twice the value would need a larger coil. | Rating: 8 A peak current, 60 % used (4.78 A) in the tested run. |
| Rg1 | 4.7 Ω | Sets how fast Q1 switches on. A small value (4.7 Ω) keeps the switching loss low and still damps the ringing of the gate. | Rating: 250 mW power, 2 % used (5.3 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Q1 | - | The main switch of the circuit. Its on-resistance of 22 mΩ keeps the loss while it is on small. | Rating: 16 V gate voltage, 79 % used (12.7 V); 55 V voltage, 72 % used (39.9 V) in the tested run. Heat: 114 mW, about 32 °C (allowed: 175 °C). Some values behind this are assumed, so it is only a first idea. |
| Rsn1 | 10 Ω | Damps the ringing of the wire at each switching edge, together with Csn1. A smaller value would let it ring on, a larger one would cut Csn1 off. Together they react in 10 ns, much shorter than one switching period. | Rating: 1 W power, 1 % used (14.8 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Csn1 | 1 nF | Takes the ringing of the wire at each switching edge into Rsn1, where it ends as a little heat. It is charged and emptied at each edge, so a larger value would only make more heat. | Rating: 100 V voltage, 40 % used (40.3 V); 500 mA ripple current, 8 % used (41.5 mA) in the tested run. |
| Dboost1 | MUR460 | Carries the coil current to the output while the MOSFET is off. A fast type is needed, because it is switched off at full speed. | Heat: 635 mW, about 63 °C (allowed: 175 °C). Some values behind this are assumed, so it is only a first idea. |

## Parts
37 parts: 1N5408 × 4; AC power source; 1N4007; LM7812; TLV1117-33; LM5109B gate driver; IRLZ44N MOSFET; MUR460; 12 resistors, 11 capacitors, 2 inductors; NUCLEO-F401RE.

## The program
Written in C. From its first lines:

```
Boost PFC, voltage loop only, on a NUCLEO-F401RE (STM32F401RE, 16 MHz).
TIM1 CH1 on PA8 (D7) -> LM5109B LI, 50 kHz.
TIM2 interrupts every 50 us: read the rectified input (PA0, A0) and the output (PA1, A1).
The voltage loop sets the duty (g); there is no current loop, so the current only roughly follows the input voltage.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
