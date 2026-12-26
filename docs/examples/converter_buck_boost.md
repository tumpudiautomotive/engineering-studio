# Inverting buck-boost converter

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-26.

## What it is
24 V to -12 V, 1 A inverting buck-boost: high-side P-channel FQP27P06 with a transistor level shifter and a gate buffer, 100 uH inductor to ground, Schottky diode. It is asynchronous: the Schottky diode D1 does the work of a second switch. Why: one gate signal is enough and no dead time is needed. The price is about 0.6 W in the diode, near 5 % of the 12 W output. A MOSFET in place of D1 would save most of that, but its source sits at the negative output, so it needs a gate drive that follows that voltage. Input filter: Lfilt and Cfilt keep the pulsed input current out of the supply wires, so the conducted noise stays inside the limits of CISPR 32 class B. The ceramic capacitor Chf takes the fast part of the input current.

## How to use it
1. In the Studio choose **File > Examples > DC converters > Inverting buck-boost converter**. An AI assistant uses `get_example` with the key `converter_buck_boost`.
2. Press **Run** and confirm that you trust the program. It simulates 12 ms and can take up to about 70 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at Cout, pin N: -12 V (-12.3 to -11.7)
- Voltage at Q1, pin D: 0.185 V (-12.9 to 24)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Switching frequency:** 50 kHz, so one period takes 20 µs. A higher frequency would allow a smaller L1 and smaller capacitors, but the switches lose power at every edge. A lower one would need larger parts.
- **Noise filter:** Cfilt, Lfilt, Chf keep the switching noise off the supply cable. Calculated result: 9 dB below the limit for homes (CISPR 32 class B). The wires of your real layout change this, so it is only a first idea.
- **Heat:** The hottest part for its limit is Load: about 73 °C, allowed are 155 °C, without a heat sink. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the voltage of Cin: 24.1 V of 35 V, 69 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 12 ms, in steps of at most 1 µs: at least 20 points in every switching period, and the edges are calculated finer. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Supply | - | The input supply of the whole circuit: 24 V. Everything else, also the controller, gets its power from here. | - |
| Cfilt | 10 µF | Part of the noise filter at the input: it keeps the noise of the switching away from the supply cable. With Lfilt (10 µH) it blocks everything well above 16 kHz. | Rating: 50 V voltage, 48 % used (24 V) in the tested run. |
| Lfilt | 10 µH | Coil of the noise filter at the input. It holds the switching noise back and lets the supply current through. With Cfilt (10 µF) it works above about 16 kHz, the circuit switches at 50 kHz. | Rating: 10 A peak current, 10 % used (981 mA) in the tested run. |
| Cin | 100 µF | Delivers the current pulses of the switches, so that the supply sees an almost steady current. | Rating: 35 V voltage, 69 % used (24.1 V); 1.5 A ripple current, 47 % used (704 mA) in the tested run. |
| Chf | 10 µF | Takes the fast part of the switching current. A small ceramic capacitor does that much better than the large Cin, whose inner resistance is higher. | Rating: 50 V voltage, 48 % used (24.1 V); 3 A ripple current, 9 % used (267 mA) in the tested run. |
| U2 | LM7812 | Makes 12 V for the control side from the input. | Heat: 259 mW, about 38 °C (allowed: 125 °C). |
| C12in | 330 nF | Sits at the input of the 12 V regulator. Its maker asks for about 330 nF there, so that the regulator does not swing. | Rating: 50 V voltage, 48 % used (24.1 V); 500 mA ripple current, 4 % used (18.4 mA) in the tested run. |
| C12 | 1 µF | Smooths the output of the small supply and keeps its regulator stable. 1 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 48 % used (12 V) in the tested run. |
| U3 | TLV1117-33 | Makes the 3.3 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 62.3 mW, about 31 °C (allowed: 125 °C). |
| C33 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 10 V voltage, 33 % used (3.3 V) in the tested run. |
| U1 | NUCLEO-F401RE | Runs the control program. A ready board is used, because it can be bought and programmed as it is. | - |
| Rb | 1 kΩ | Limits the base current of the transistor to what the controller pin can give. | Rating: 250 mW power, under 1 % used (2.08 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rbe | 10 kΩ | Keeps the transistor off while the controller gives no signal. | Rating: 250 mW power, under 1 % used (18.4 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Q3, Q4, Q5 | PN2222A | A small transistor that makes the weak controller signal stronger for the next part. | Rating: 40 V voltage, 61 % used (24.6 V) in the tested run. |
| Rc | 220 Ω | Limits the current while the gate is pulled down. | Rating: 1 W power, 21 % used (207 mW) in the tested run. Heat: 207 mW, about 46 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Rpu | 330 Ω | Pulls the signal up to the supply when nothing pulls it down, so that the level is always defined. | Rating: 1 W power, 15 % used (148 mW) in the tested run. Heat: 148 mW, about 40 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| DZ | 1N4742A | Limits the gate voltage of the P-channel MOSFET to about 12 V, because the gate would not survive the full input voltage. | Heat: 66.6 mW, about 32 °C (allowed: 150 °C). Some values behind this are assumed, so it is only a first idea. |
| Rg | 10 Ω | Sets how fast Q1 switches on. A small value (10 Ω) keeps the switching loss low and still damps the ringing of the gate. | Rating: 250 mW power, 1 % used (2.57 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Q1 | FQP27P06 | The main switch of the circuit. | Rating: 60 V voltage, 63 % used (37.7 V) in the tested run. Heat: 208 mW, about 38 °C (allowed: 150 °C). Some values behind this are assumed, so it is only a first idea. |
| L1 | 100 µH | Stores energy while the switch is on and gives it out while it is off. That is how the voltage is changed. 100 µH at 50 kHz keeps the current ripple moderate: half the value would double the ripple, twice the value would need a larger coil. | Rating: 5 A peak current, 67 % used (3.35 A) in the tested run. |
| Rsn | 4.7 Ω | Damps the ringing of the wire at each switching edge, together with Csn. A smaller value would let it ring on, a larger one would cut Csn off. Together they react in 4.7 ns, much shorter than one switching period. | Rating: 1 W power, 1 % used (13.5 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Csn | 1 nF | Takes the ringing of the wire at each switching edge into Rsn, where it ends as a little heat. It is charged and emptied at each edge, so a larger value would only make more heat. | Rating: 100 V voltage, 24 % used (24 V); 500 mA ripple current, 11 % used (56.7 mA) in the tested run. |
| D1 | SB360 | Carries the coil current while the MOSFET is off. A Schottky type is used, because it loses little voltage and has no charge to clear away when the MOSFET turns on again. | Rating: 60 V reverse voltage, 61 % used (36.9 V) in the tested run. Heat: 576 mW, about 60 °C (allowed: 150 °C). Some values behind this are assumed, so it is only a first idea. |
| Cout | 220 µF | Steadies the output voltage between two switching periods and when the load changes. | Rating: 1.5 A ripple current, 57 % used (851 mA); 25 V voltage, 52 % used (13 V) in the tested run. |
| Load | 12 Ω | The load that uses the output: 12 Ω. | Rating: 25 W power, 48 % used (12 W) in the tested run. Heat: 12 W, about 73 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Rtop | 10 kΩ | The output of this circuit is negative, and the controller can read only positive voltages. This resistor holds the other end of the divider at 3.3 V, which lifts the measured voltage into the range of the controller. | Rating: 250 mW power, under 1 % used (721 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rbot | 47 kΩ | Brings the negative output to the divider. Together with Rtop it gives the controller a positive voltage that follows the output. | Rating: 250 mW power, 1 % used (3.39 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rf | 1 kΩ | Smooths the measured signal together with Cf: they let changes slower than about 1.7 kHz through and weaken the 50 kHz of the switching to about 3 %. | Rating: 250 mW power, under 1 % used (2.3 nW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Cf | 10 nF | Smooths the measured signal together with Rf: they let changes slower than about 1.7 kHz through and weaken the 50 kHz of the switching to about 3 %. | Rating: 16 V voltage, 16 % used (2.63 V) in the tested run. |

## Parts
31 parts: DC supply; LM7812; TLV1117-33; PN2222A; 1N4742A; BC337; BC327; FQP27P06; SB360; 10 resistors, 9 capacitors, 2 inductors; NUCLEO-F401RE.

## The program
Written in C. From its first lines:

```
Inverting buck-boost 24 V -> -12 V, 1 A, on a NUCLEO-F401RE (STM32F401RE, 16 MHz HSI clock after reset).
TIM1 CH1 on PA8 (D7) -> PN2222A level shifter -> BC337/BC327 gate buffer -> P-channel gate, 50 kHz. The output is negative: its divider is referred to 3.3 V.
TIM2 interrupts every 100 us: read the output through its divider on PA0 (A0), integral control with
feed-forward, active damping of the output filter (KD), and a 5 ms soft start.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
