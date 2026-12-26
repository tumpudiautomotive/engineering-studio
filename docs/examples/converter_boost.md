# Boost converter

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-26.

## What it is
12 V to 24 V, 0.5 A boost: IRLZ44N low-side switch through the LM5109B low side, Schottky output diode. It is asynchronous: the Schottky diode D1 carries the current to the output, not a second MOSFET. Why: at 0.5 A output the diode costs only about 0.2 W of the 12 W output, and the one MOSFET has its source at ground, so its gate is easy to drive. A MOSFET in place of D1 would need a high-side drive with a bootstrap capacitor and a dead time. Choose the synchronous form when the current is several amperes or the output voltage is low, because there the diode loss counts. The example "Synchronous boost converter" shows it. Input filter: Lfilt and Cfilt keep the pulsed input current out of the supply wires, so the conducted noise stays inside the limits of CISPR 32 class B.

## How to use it
1. In the Studio choose **File > Examples > DC converters > Boost converter**. An AI assistant uses `get_example` with the key `converter_boost`.
2. Press **Run** and confirm that you trust the program. It simulates 12 ms and can take up to about 50 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Output voltage (Cout, pin P): 24 V
- Voltage at Q2, pin D: 12.3 V (-0.0184 to 24.7)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Switching frequency:** 50 kHz, so one period takes 20 µs. A higher frequency would allow a smaller L1 and smaller capacitors, but the switches lose power at every edge. A lower one would need larger parts.
- **Noise filter:** Cfilt, Lfilt keep the switching noise off the supply cable. Calculated result: 15 dB below the limit for homes (CISPR 32 class B). The wires of your real layout change this, so it is only a first idea.
- **Heat:** The hottest part for its limit is Load: about 73 °C, allowed are 155 °C, without a heat sink. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the gate voltage of Q2: 12.4 V of 16 V, 78 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 12 ms, in steps of at most 1 µs: at least 20 points in every switching period, and the edges are calculated finer. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Supply | - | The input supply of the whole circuit: 12 V. Everything else, also the controller, gets its power from here. | - |
| Cfilt | 10 µF | Part of the noise filter at the input: it keeps the noise of the switching away from the supply cable. With Lfilt (10 µH) it blocks everything well above 16 kHz. | Rating: 50 V voltage, 24 % used (12 V) in the tested run. |
| Lfilt | 10 µH | Coil of the noise filter at the input. It holds the switching noise back and lets the supply current through. With Cfilt (10 µF) it works above about 16 kHz, the circuit switches at 50 kHz. | Rating: 10 A peak current, 28 % used (2.8 A) in the tested run. |
| Cin | 100 µF | Delivers the current pulses of the switches, so that the supply sees an almost steady current. | Rating: 35 V voltage, 35 % used (12.4 V); 1.5 A ripple current, 24 % used (362 mA) in the tested run. |
| U3 | TLV1117-33 | Makes the 3.3 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 60 mW, about 31 °C (allowed: 125 °C). |
| C33 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 10 V voltage, 33 % used (3.3 V) in the tested run. |
| U1 | NUCLEO-F401RE | Runs the control program and drives Driver. A ready board is used, because it can be bought and programmed as it is. | - |
| Driver | - | Makes strong gate signals from the weak signal of the controller. A controller pin gives 3.3 V or 5 V and a few milliamperes. The gates need about 12 V and a short, strong current. | - |
| L1 | 100 µH | Stores energy while the switch is on and gives it out while it is off. That is how the voltage is changed. 100 µH at 50 kHz keeps the current ripple moderate: half the value would double the ripple, twice the value would need a larger coil. | Rating: 5 A peak current, 66 % used (3.29 A) in the tested run. |
| Rg2 | 4.7 Ω | Sets how fast Q2 switches on. A small value (4.7 Ω) keeps the switching loss low and still damps the ringing of the gate. | Rating: 250 mW power, 2 % used (5.19 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Q2 | - | The main switch of the circuit. Its on-resistance of 22 mΩ keeps the loss while it is on small. | Rating: 16 V gate voltage, 78 % used (12.4 V); 55 V voltage, 45 % used (24.8 V) in the tested run. Heat: 52.5 mW, about 28 °C (allowed: 175 °C). Some values behind this are assumed, so it is only a first idea. |
| Rsn | 4.7 Ω | Damps the ringing of the wire at each switching edge, together with Csn. A smaller value would let it ring on, a larger one would cut Csn off. Together they react in 4.7 ns, much shorter than one switching period. | Rating: 1 W power, under 1 % used (6.09 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Csn | 1 nF | Takes the ringing of the wire at each switching edge into Rsn, where it ends as a little heat. It is charged and emptied at each edge, so a larger value would only make more heat. | Rating: 50 V voltage, 51 % used (25.5 V); 500 mA ripple current, 8 % used (41.7 mA) in the tested run. |
| D1 | 1N5822 | Carries the coil current while the MOSFET is off. A Schottky type is used, because it loses little voltage and has no charge to clear away when the MOSFET turns on again. | Rating: 40 V reverse voltage, 62 % used (24.6 V) in the tested run. Heat: 123 mW, about 32 °C (allowed: 150 °C). Some values behind this are assumed, so it is only a first idea. |
| Cout | 220 µF | Steadies the output voltage between two switching periods and when the load changes. | Rating: 50 V voltage, 49 % used (24.3 V); 1.5 A ripple current, 38 % used (573 mA) in the tested run. |
| Load | 48 Ω | The load that uses the output: 48 Ω. | Rating: 25 W power, 48 % used (12 W) in the tested run. Heat: 12 W, about 73 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Rtop | 100 kΩ | Upper half of a voltage divider with Rbot. It divides the voltage by 11, so that the part that measures it gets only a few volts. The large value wastes little: 9.09 µA per volt. | Rating: 250 mW power, 2 % used (4.75 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rbot | 10 kΩ | The output of this circuit is negative, and the controller can read only positive voltages. This resistor holds the other end of the divider at 3.3 V, which lifts the measured voltage into the range of the controller. | Rating: 250 mW power, under 1 % used (475 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rf | 1 kΩ | Smooths the measured signal together with Cf: they let changes slower than about 1.6 kHz through and weaken the 50 kHz of the switching to about 3 %. | Rating: 250 mW power, under 1 % used (96.9 pW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Cf | 10 nF | Smooths the measured signal together with Rf: they let changes slower than about 1.6 kHz through and weaken the 50 kHz of the switching to about 3 %. | Rating: 16 V voltage, 14 % used (2.2 V) in the tested run. |

## Parts
20 parts: DC supply; TLV1117-33; LM5109B gate driver; IRLZ44N MOSFET; 1N5822; 6 resistors, 6 capacitors, 2 inductors; NUCLEO-F401RE.

## The program
Written in C. From its first lines:

```
Boost 12 V -> 24 V, 0.5 A, on a NUCLEO-F401RE (STM32F401RE, 16 MHz HSI clock after reset).
TIM1 CH1 on PA8 (D7) -> LM5109B LI (low side), 50 kHz. HI is tied to ground: a Schottky diode passes the energy.
TIM2 interrupts every 100 us: read the output through its divider on PA0 (A0), integral control with
feed-forward, active damping of the output filter (KD), and a 5 ms soft start.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
