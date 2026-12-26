# Interleaved boost converter

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-26.

## What it is
12 V to 24 V, 1 A two-phase boost: two LM5109B low sides, two IRLZ44N, two Schottky diodes, two 100 uH inductors, half a period apart. It is asynchronous: each phase has a Schottky diode, not a second MOSFET. Why: each diode costs only about 0.2 W, under 2 % of the output in all, and two low-side gate signals are enough. A synchronous version would need four, two of them high-side, with dead times. Choose the synchronous form when the current is several amperes or the output voltage is low, because there the diode loss counts. Input filter: Lfilt and Cfilt keep the pulsed input current out of the supply wires, so the conducted noise stays inside the limits of CISPR 32 class B.

## How to use it
1. In the Studio choose **File > Examples > DC converters > Interleaved boost converter**. An AI assistant uses `get_example` with the key `converter_interleaved_boost`.
2. Press **Run** and confirm that you trust the program. It simulates 12 ms and can take up to about 120 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Output voltage (Cout, pin P): 24 V
- Voltage at Q2A, pin D: 11.7 V (-0.0106 to 24.6)
- Voltage at Q2B, pin D: 12.2 V (0.00154 to 24.6)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Switching frequency:** 50 kHz, so one period takes 20 µs. A higher frequency would allow a smaller LA and smaller capacitors, but the switches lose power at every edge. A lower one would need larger parts.
- **Noise filter:** Cfilt, Lfilt keep the switching noise off the supply cable. Calculated result: 12 dB below the limit for homes (CISPR 32 class B). The wires of your real layout change this, so it is only a first idea.
- **Heat:** The hottest part for its limit is Load: about 73 °C, allowed are 155 °C, without a heat sink. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the gate voltage of Q2B: 12.6 V of 16 V, 79 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 12 ms, in steps of at most 1 µs: at least 20 points in every switching period, and the edges are calculated finer. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Supply | - | The input supply of the whole circuit: 12 V. Everything else, also the controller, gets its power from here. | - |
| Cfilt | 10 µF | Part of the noise filter at the input: it keeps the noise of the switching away from the supply cable. With Lfilt (10 µH) it blocks everything well above 16 kHz. | Rating: 50 V voltage, 24 % used (12 V) in the tested run. |
| Lfilt | 10 µH | Coil of the noise filter at the input. It holds the switching noise back and lets the supply current through. With Cfilt (10 µF) it works above about 16 kHz, the circuit switches at 50 kHz. | Rating: 10 A peak current, 33 % used (3.3 A) in the tested run. |
| Cin | 100 µF | Delivers the current pulses of the switches, so that the supply sees an almost steady current. | Rating: 35 V voltage, 36 % used (12.6 V); 1.5 A ripple current, 3 % used (52.1 mA) in the tested run. |
| U3 | TLV1117-33 | Makes the 3.3 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 59.9 mW, about 31 °C (allowed: 125 °C). |
| C33 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 10 V voltage, 33 % used (3.3 V) in the tested run. |
| U1 | NUCLEO-F401RE | Runs the control program and drives DriverA, DriverB. A ready board is used, because it can be bought and programmed as it is. | - |
| DriverA, DriverB | - | Makes strong gate signals from the weak signal of the controller. A controller pin gives 3.3 V or 5 V and a few milliamperes. The gates need about 12 V and a short, strong current. | - |
| Rg2A, Rg2B | 4.7 Ω | Sets how fast Q2A switches on. A small value (4.7 Ω) keeps the switching loss low and still damps the ringing of the gate. | Rating: 250 mW power, 2 % used (6.11 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Q2A, Q2B | - | Lower switch: it connects the output wire to the minus side. Its on-resistance of 22 mΩ keeps the loss while it is on small. | Rating: 16 V gate voltage, 79 % used (12.6 V); 55 V voltage, 45 % used (24.7 V) in the tested run. Heat: 54 mW, about 28 °C (allowed: 175 °C). Some values behind this are assumed, so it is only a first idea. |
| RsnA, RsnB | 4.7 Ω | Damps the ringing of the wire at each switching edge, together with CsnA. A smaller value would let it ring on, a larger one would cut CsnA off. Together they react in 4.7 ns, much shorter than one switching period. | Rating: 1 W power, under 1 % used (6.36 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| CsnA, CsnB | 1 nF | Takes the ringing of the wire at each switching edge into RsnA, where it ends as a little heat. It is charged and emptied at each edge, so a larger value would only make more heat. | Rating: 100 V voltage, 26 % used (25.7 V); 500 mA ripple current, 8 % used (41.6 mA) in the tested run. |
| LA, LB | 100 µH | Stores energy while the switch is on and gives it out while it is off. That is how the voltage is changed. 100 µH at 50 kHz keeps the current ripple moderate: half the value would double the ripple, twice the value would need a larger coil. | Rating: 4 A peak current, 57 % used (2.27 A) in the tested run. |
| DA, DB | 1N5822 | Carries the coil current while the MOSFET is off. A Schottky type is used, because it loses little voltage and has no charge to clear away when the MOSFET turns on again. | Rating: 40 V reverse voltage, 61 % used (24.2 V) in the tested run. Heat: 187 mW, about 36 °C (allowed: 150 °C). Some values behind this are assumed, so it is only a first idea. |
| Cout | 220 µF | Steadies the output voltage between two switching periods and when the load changes. | Rating: 50 V voltage, 48 % used (24.2 V); 1.5 A ripple current, 27 % used (405 mA) in the tested run. |
| Load | 24 Ω | The load that uses the output: 24 Ω. | Rating: 50 W power, 48 % used (23.8 W) in the tested run. Heat: 23.8 W, about 73 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Rtop | 100 kΩ | Upper half of a voltage divider with Rbot. It divides the voltage by 11, so that the part that measures it gets only a few volts. The large value wastes little: 9.09 µA per volt. | Rating: 250 mW power, 2 % used (4.72 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rbot | 10 kΩ | The output of this circuit is negative, and the controller can read only positive voltages. This resistor holds the other end of the divider at 3.3 V, which lifts the measured voltage into the range of the controller. | Rating: 250 mW power, under 1 % used (472 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rf | 1 kΩ | Smooths the measured signal together with Cf: they let changes slower than about 1.6 kHz through and weaken the 50 kHz of the switching to about 3 %. | Rating: 250 mW power, under 1 % used (150 pW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Cf | 10 nF | Smooths the measured signal together with Rf: they let changes slower than about 1.6 kHz through and weaken the 50 kHz of the switching to about 3 %. | Rating: 16 V voltage, 14 % used (2.2 V) in the tested run. |

## Parts
27 parts: LM5109B gate driver × 2; IRLZ44N MOSFET × 2; 1N5822 × 2; DC supply; TLV1117-33; 8 resistors, 7 capacitors, 3 inductors; NUCLEO-F401RE.

## The program
Written in C. From its first lines:

```
Interleaved boost 12 V -> 24 V, 1 A, on a NUCLEO-F401RE (STM32F401RE, 16 MHz HSI clock after reset).
TIM1 CH1 on PA8 (D7) -> phase A driver LI, TIM3 CH1 on PA6 (D12) -> phase B driver LI, both 50 kHz.
TIM2 interrupts every 100 us: read the output through its divider on PA0 (A0), integral control with
feed-forward, active damping of the output filter (KD), and a 5 ms soft start.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
