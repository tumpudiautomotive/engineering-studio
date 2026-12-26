# Battery charger, 12 V to 4 cells (boost)

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-26.

## What it is
CC-CV charger for a 4S lithium-ion pack (four Molicel INR-18650-P28A, 16.8 V) from 12 V: boost with an IRLZ44N low-side switch through the LM5109B, Schottky output diode, 50 mohm shunt + INA240A1. The pack starts nearly full (99 %), so the charger holds 16.8 V and the current is below the 1.5 A limit: the constant-voltage phase. The output capacitor starts at the pack voltage (pack connected). It is asynchronous: a Schottky diode leads to the pack, not a second MOSFET. Why: the diode lets current flow only towards the battery, so the pack cannot discharge back into the supply through the converter, and one low-side gate signal is enough. A synchronous version loses less power but must switch its upper MOSFET off in time to stop that reverse current. Input filter: Lfilt and Cfilt keep the pulsed input current out of the supply wires, so the conducted noise stays inside the limits of CISPR 32 class B.

## How to use it
1. In the Studio choose **File > Examples > DC converters > Battery charger, 12 V to 4 cells (boost)**. An AI assistant uses `get_example` with the key `converter_cccv_boost`.
2. Press **Run** and confirm that you trust the program. It simulates 15 ms and can take up to about 215 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at Rsh, pin N: 16.8 V
- Voltage at Q2, pin D: 11.8 V (0.0231 to 17.3)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Switching frequency:** 50 kHz, so one period takes 20 µs. A higher frequency would allow a smaller L1 and smaller capacitors, but the switches lose power at every edge. A lower one would need larger parts.
- **Noise filter:** Cfilt, Lfilt keep the switching noise off the supply cable. Calculated result: 18 dB below the limit for homes (CISPR 32 class B). The wires of your real layout change this, so it is only a first idea.
- **Heat:** The hottest part for its limit is D1: about 52 °C, allowed are 150 °C, without a heat sink. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the gate voltage of Q2: 12.4 V of 16 V, 77 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 15 ms, in steps of at most 2 µs: at least 10 points in every switching period, and the edges are calculated finer. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Supply | - | The input supply of the whole circuit: 12 V. Everything else, also the controller, gets its power from here. | - |
| Cfilt | 10 µF | Part of the noise filter at the input: it keeps the noise of the switching away from the supply cable. With Lfilt (10 µH) it blocks everything well above 16 kHz. | Rating: 50 V voltage, 24 % used (12 V) in the tested run. |
| Lfilt | 10 µH | Coil of the noise filter at the input. It holds the switching noise back and lets the supply current through. With Cfilt (10 µF) it works above about 16 kHz, the circuit switches at 50 kHz. | Rating: 10 A peak current, 21 % used (2.09 A) in the tested run. |
| Cin | 100 µF | Delivers the current pulses of the switches, so that the supply sees an almost steady current. | Rating: 35 V voltage, 34 % used (12 V); 1.5 A ripple current, 7 % used (99.5 mA) in the tested run. |
| U3 | TLV1117-33 | Makes the 3.3 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 70.5 mW, about 32 °C (allowed: 125 °C). |
| C33 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 10 V voltage, 33 % used (3.3 V) in the tested run. |
| U1 | NUCLEO-F401RE | Runs the control program and drives Driver. A ready board is used, because it can be bought and programmed as it is. | - |
| Driver | - | Makes strong gate signals from the weak signal of the controller. A controller pin gives 3.3 V or 5 V and a few milliamperes. The gates need about 12 V and a short, strong current. | - |
| L1 | 220 µH | Stores energy while the switch is on and gives it out while it is off. That is how the voltage is changed. 220 µH at 50 kHz keeps the current ripple moderate: half the value would double the ripple, twice the value would need a larger coil. | Rating: 4 A peak current, 56 % used (2.25 A) in the tested run. |
| Rg2 | 4.7 Ω | Sets how fast Q2 switches on. A small value (4.7 Ω) keeps the switching loss low and still damps the ringing of the gate. | Rating: 250 mW power, 2 % used (4.7 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Q2 | - | The main switch of the circuit. Its on-resistance of 22 mΩ keeps the loss while it is on small. | Rating: 16 V gate voltage, 77 % used (12.4 V); 55 V voltage, 32 % used (17.5 V) in the tested run. Heat: 52.8 mW, about 28 °C (allowed: 175 °C). Some values behind this are assumed, so it is only a first idea. |
| Rsn | 4.7 Ω | Damps the ringing of the wire at each switching edge, together with Csn. A smaller value would let it ring on, a larger one would cut Csn off. Together they react in 4.7 ns, much shorter than one switching period. | Rating: 1 W power, under 1 % used (3.46 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Csn | 1 nF | Takes the ringing of the wire at each switching edge into Rsn, where it ends as a little heat. It is charged and emptied at each edge, so a larger value would only make more heat. | Rating: 50 V voltage, 37 % used (18.5 V); 500 mA ripple current, 6 % used (31.1 mA) in the tested run. |
| D1 | 1N5822 | Carries the coil current while the MOSFET is off. A Schottky type is used, because it loses little voltage and has no charge to clear away when the MOSFET turns on again. | Rating: 40 V reverse voltage, 44 % used (17.7 V) in the tested run. Heat: 444 mW, about 52 °C (allowed: 150 °C). Some values behind this are assumed, so it is only a first idea. |
| Cout | 470 µF | Steadies the output voltage between two switching periods and when the load changes. | Rating: 35 V voltage, 52 % used (18 V); 2 A ripple current, 30 % used (601 mA) in the tested run. |
| Rsh | 50 mΩ | Measures the current: every ampere gives 50 mV. Sense makes that large enough for the controller. The value is small so that little is lost: 59.2 mW in the tested run. | Rating: 1 W power, 6 % used (59.2 mW) in the tested run. Heat: 59.2 mW, about 31 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Sense | INA240A1 current-sense amplifier | Makes the small voltage of the current shunt 20 times larger, so that the controller can read it. This type also ignores the fast jumps of a switched wire. | - |
| Rfi | 1 kΩ | Smooths the measured signal together with Cfi: they let changes slower than about 7.2 kHz through and weaken the 50 kHz of the switching to about 14 %. | Rating: 250 mW power, under 1 % used (17.7 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Cfi | 22 nF | Smooths the measured signal together with Rfi: they let changes slower than about 7.2 kHz through and weaken the 50 kHz of the switching to about 14 %. | Rating: 16 V voltage, 19 % used (3.09 V) in the tested run. |
| B1, B2, B3, B4 | INR-18650-P28A | The battery that is charged or that feeds the circuit. | - |
| Rtop | 100 kΩ | Upper half of a voltage divider with Rbot. It divides the voltage by 11, so that the part that measures it gets only a few volts. The large value wastes little: 9.09 µA per volt. | Rating: 250 mW power, under 1 % used (2.33 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rbot | 10 kΩ | The output of this circuit is negative, and the controller can read only positive voltages. This resistor holds the other end of the divider at 3.3 V, which lifts the measured voltage into the range of the controller. | Rating: 250 mW power, under 1 % used (233 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rf | 1 kΩ | Smooths the measured signal together with Cf: they let changes slower than about 1.6 kHz through and weaken the 50 kHz of the switching to about 3 %. | Rating: 250 mW power, under 1 % used (10.2 pW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Cf | 10 nF | Smooths the measured signal together with Rf: they let changes slower than about 1.6 kHz through and weaken the 50 kHz of the switching to about 3 %. | Rating: 16 V voltage, 10 % used (1.53 V) in the tested run. |

## Parts
27 parts: INR-18650-P28A × 4; DC supply; TLV1117-33; LM5109B gate driver; IRLZ44N MOSFET; 1N5822; INA240A1 current-sense amplifier; 7 resistors, 7 capacitors, 2 inductors; NUCLEO-F401RE.

## The program
Written in C. From its first lines:

```
CC-CV charger, boost 12 V -> 4S Li-ion (16.8 V, 1.5 A), on a NUCLEO-F401RE (STM32F401RE, 16 MHz).
TIM1 CH1 on PA8 (D7) -> LM5109B LI (low side), 50 kHz. HI is tied to ground: a Schottky diode passes the energy.
Every 100 us: pack voltage from the divider on PA0 (A0), charge current from the INA240A1 on PA1 (A1: 1.65 V at zero,
1 V per A with the 50 mohm shunt). CC: the current loop holds ICC. CV: when the pack reaches VCV the voltage loop lowers
the current reference, so the pack stays at VCV and the current falls as the cells fill. Soft start of the current in 2 ms.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
