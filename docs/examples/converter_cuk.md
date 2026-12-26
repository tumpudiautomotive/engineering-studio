# Ćuk converter

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-26.

## What it is
24 V to -12 V, 1 A Cuk: low-side IRLZ44N, two 100 uH inductors, 10 uF transfer capacitor; the output is negative. It is asynchronous: the Schottky diode D1 does the work of a second switch. Why: one gate signal is enough and no dead time is needed. The price is about 0.6 W in the diode, near 5 % of the 12 W output. A MOSFET in place of D1 would save most of that, but its source is not at ground, so it needs a floating gate drive. Input filter: Lfilt and Cfilt keep the pulsed input current out of the supply wires, so the conducted noise stays inside the limits of CISPR 32 class B. The ceramic capacitor Chf takes the fast part of the input current.

## How to use it
1. In the Studio choose **File > Examples > DC converters > Ćuk converter**. An AI assistant uses `get_example` with the key `converter_cuk`.
2. Press **Run** and confirm that you trust the program. It simulates 12 ms and can take up to about 65 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at Cout, pin N: -12.1 V (-12.4 to -11.9)
- Voltage at Q2, pin D: 22.2 V (-0.484 to 37.4)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Switching frequency:** 50 kHz, so one period takes 20 µs. A higher frequency would allow a smaller L1 and smaller capacitors, but the switches lose power at every edge. A lower one would need larger parts.
- **Noise filter:** Cfilt, Lfilt, Chf keep the switching noise off the supply cable. Calculated result: 5 dB below the limit for homes (CISPR 32 class B). The wires of your real layout change this, so it is only a first idea.
- **Heat:** The hottest part for its limit is Load: about 77 °C, allowed are 155 °C, without a heat sink. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the peak current of L2: 3.28 A of 4 A, 82 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 12 ms, in steps of at most 1 µs: at least 20 points in every switching period, and the edges are calculated finer. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Supply | - | The input supply of the whole circuit: 24 V. Everything else, also the controller, gets its power from here. | - |
| Cfilt | 10 µF | Part of the noise filter at the input: it keeps the noise of the switching away from the supply cable. With Lfilt (10 µH) it blocks everything well above 16 kHz. | Rating: 50 V voltage, 48 % used (24 V) in the tested run. |
| Lfilt | 10 µH | Coil of the noise filter at the input. It holds the switching noise back and lets the supply current through. With Cfilt (10 µF) it works above about 16 kHz, the circuit switches at 50 kHz. | Rating: 10 A peak current, 25 % used (2.51 A) in the tested run. |
| Cin | 100 µF | Delivers the current pulses of the switches, so that the supply sees an almost steady current. | Rating: 35 V voltage, 70 % used (24.7 V); 1.5 A ripple current, 30 % used (456 mA) in the tested run. |
| Chf | 10 µF | Takes the fast part of the switching current. A small ceramic capacitor does that much better than the large Cin, whose inner resistance is higher. | Rating: 50 V voltage, 49 % used (24.7 V); 3 A ripple current, 3 % used (87.1 mA) in the tested run. |
| U2 | LM7812 | Makes 12 V for the gate drivers from the input. MOSFETs of this kind are fully on at about 10 V, and their gates break above 16 V to 20 V, so 12 V is a good middle. | Heat: 315 mW, about 41 °C (allowed: 125 °C). |
| C12in | 330 nF | Sits at the input of the 12 V regulator. Its maker asks for about 330 nF there, so that the regulator does not swing. | Rating: 50 V voltage, 49 % used (24.7 V); 500 mA ripple current, under 1 % used (3.11 mA) in the tested run. |
| C12 | 1 µF | Smooths the output of the small supply and keeps its regulator stable. 1 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 48 % used (12 V); 500 mA ripple current, 2 % used (12.4 mA) in the tested run. |
| U3 | TLV1117-33 | Makes the 3.3 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 62.5 mW, about 31 °C (allowed: 125 °C). |
| C33 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 10 V voltage, 33 % used (3.3 V) in the tested run. |
| U1 | NUCLEO-F401RE | Runs the control program and drives Driver. A ready board is used, because it can be bought and programmed as it is. | - |
| L1, L2 | 100 µH | Stores energy while the switch is on and gives it out while it is off. That is how the voltage is changed. 100 µH at 50 kHz keeps the current ripple moderate: half the value would double the ripple, twice the value would need a larger coil. | Rating: 4 A peak current, 82 % used (3.28 A) in the tested run. There is little reserve: a stronger part would last longer. |
| Driver | - | Makes strong gate signals from the weak signal of the controller. A controller pin gives 3.3 V or 5 V and a few milliamperes. The gates need about 12 V and a short, strong current. | - |
| Rg2 | 4.7 Ω | Sets how fast Q2 switches on. A small value (4.7 Ω) keeps the switching loss low and still damps the ringing of the gate. | Rating: 250 mW power, 2 % used (5.96 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Q2 | - | The main switch of the circuit. Its on-resistance of 22 mΩ keeps the loss while it is on small. | Rating: 16 V gate voltage, 76 % used (12.1 V); 55 V voltage, 70 % used (38.6 V) in the tested run. Heat: 158 mW, about 35 °C (allowed: 175 °C). Some values behind this are assumed, so it is only a first idea. |
| Rsn | 4.7 Ω | Damps the ringing of the wire at each switching edge, together with Csn. A smaller value would let it ring on, a larger one would cut Csn off. Together they react in 4.7 ns, much shorter than one switching period. | Rating: 1 W power, 1 % used (11.5 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Csn | 1 nF | Takes the ringing of the wire at each switching edge into Rsn, where it ends as a little heat. It is charged and emptied at each edge, so a larger value would only make more heat. | Rating: 100 V voltage, 40 % used (40.1 V); 500 mA ripple current, 12 % used (60.6 mA) in the tested run. |
| Cc | 10 µF | Carries the whole power from the input side to the output side. That is why it needs a high ripple current rating. | Rating: 50 V voltage, 76 % used (38 V); 3 A ripple current, 30 % used (905 mA) in the tested run. |
| D1 | SB360 | Carries the coil current while the MOSFET is off. A Schottky type is used, because it loses little voltage and has no charge to clear away when the MOSFET turns on again. | Rating: 60 V reverse voltage, 64 % used (38.4 V) in the tested run. Heat: 219 mW, about 38 °C (allowed: 150 °C). Some values behind this are assumed, so it is only a first idea. |
| Cout | 220 µF | Steadies the output voltage between two switching periods and when the load changes. | Rating: 25 V voltage, 54 % used (13.4 V); 1.5 A ripple current, 33 % used (489 mA) in the tested run. |
| Load | 12 Ω | The load that uses the output: 12 Ω. | Rating: 25 W power, 52 % used (13 W) in the tested run. Heat: 13 W, about 77 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Rtop | 10 kΩ | The output of this circuit is negative, and the controller can read only positive voltages. This resistor holds the other end of the divider at 3.3 V, which lifts the measured voltage into the range of the controller. | Rating: 250 mW power, under 1 % used (769 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rbot | 47 kΩ | Brings the negative output to the divider. Together with Rtop it gives the controller a positive voltage that follows the output. | Rating: 250 mW power, 1 % used (3.6 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rf | 1 kΩ | Smooths the measured signal together with Cf: they let changes slower than about 1.7 kHz through and weaken the 50 kHz of the switching to about 3 %. | Rating: 250 mW power, under 1 % used (959 pW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Cf | 10 nF | Smooths the measured signal together with Rf: they let changes slower than about 1.7 kHz through and weaken the 50 kHz of the switching to about 3 %. | Rating: 16 V voltage, 15 % used (2.34 V) in the tested run. |

## Parts
26 parts: DC supply; LM7812; TLV1117-33; LM5109B gate driver; IRLZ44N MOSFET; SB360; 6 resistors, 10 capacitors, 3 inductors; NUCLEO-F401RE.

## The program
Written in C. From its first lines:

```
Cuk 24 V -> -12 V, 1 A, on a NUCLEO-F401RE (STM32F401RE, 16 MHz HSI clock after reset).
TIM1 CH1 on PA8 (D7) -> LM5109B LI (low side), 50 kHz. The output is negative: its divider is referred to 3.3 V.
TIM2 interrupts every 100 us: read the output through its divider on PA0 (A0), integral control with
feed-forward, active damping of the output filter (KD), and a 5 ms soft start.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
