# Interleaved boost PFC

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-26.

## What it is
Two boost stages that switch half a period apart. Their current ripples partly cancel, so the input current is smoother than with one stage. It is asynchronous: a MUR460 diode leads to the output, not a second MOSFET. Why: the load takes only about 0.4 A, so the diode loss stays small, and one low-side gate signal per stage is enough. The synchronous way, without a diode bridge, is shown in the example "Totem-pole PFC".

## How to use it
1. In the Studio choose **File > Examples > Mains, rectifiers and inverters > Interleaved boost PFC**. An AI assistant uses `get_example` with the key `pfc_interleaved`.
2. Press **Run** and confirm that you trust the program. It simulates 50 ms and can take up to about 175 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Output voltage (Cout, pin P): 37.5 V (35.6 to 39.1)
- Voltage at Rshunt, pin N: -0.0505 V (-0.101 to 0)
- Voltage at D1, pin K: 13.6 V (-0.0225 to 23.9)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Switching frequency:** 50 kHz, so one period takes 20 µs. A higher frequency would allow a smaller L1 and smaller capacitors, but the switches lose power at every edge. A lower one would need larger parts.
- **Heat:** The hottest part for its limit is Load: about 94 °C, allowed are 155 °C, without a heat sink. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the gate voltage of Q1: 12.5 V of 16 V, 78 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 50 ms, in steps of at most 1 µs: at least 20 points in every switching period, and the edges are calculated finer. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Mains | - | The input: 18 V, 50 Hz. This low voltage comes from a safety transformer, so the circuit can be tried without touching mains voltage. | - |
| Rline | 200 mΩ | Stands for the resistance of the wires and the source (200 mΩ). Without it the simulation would show currents that are too good to be true. | Rating: 5 W power, 6 % used (298 mW) in the tested run. Heat: 298 mW, about 31 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| D1, D2, D3, D4 | 1N5408 | Part of the mains rectifier: it lets the current through in one direction only. A slow, robust type is right here, because the mains changes slowly. | Heat: 342 mW, about 46 °C (allowed: 150 °C). Some values behind this are assumed, so it is only a first idea. |
| Rshunt | 50 mΩ | Measures the current: every ampere gives 50 mV. Sense makes that large enough for the controller. The value is small so that little is lost: 74.6 mW in the tested run. | Rating: 1 W power, 7 % used (74.6 mW) in the tested run. Heat: 74.6 mW, about 32 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Rvr1 | 100 kΩ | Upper half of a voltage divider with Rvr2. It divides the voltage by 11, so that the part that measures it gets only a few volts. The large value wastes little: 9.09 µA per volt. | Rating: 250 mW power, under 1 % used (2.32 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rvr2 | 10 kΩ | Lower half of the voltage divider with Rvr1. The two values together set the ratio: the voltage is divided by 11. | Rating: 250 mW power, under 1 % used (232 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rfr, Rfo | 1 kΩ | Smooths the measured signal together with Cfr: they let changes slower than about 16 kHz through and weaken the 50 kHz of the switching to about 30 %. | Rating: 250 mW power, under 1 % used (243 pW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Cfr, Cfo | 1 nF | Smooths the measured signal together with Rfr: they let changes slower than about 16 kHz through and weaken the 50 kHz of the switching to about 30 %. | Rating: 16 V voltage, 19 % used (2.98 V) in the tested run. |
| Cr | 1 µF | Smooths only the switching ripple behind the rectifier. It is small on purpose: the voltage must follow the mains, so that the current can follow it too. | Rating: 63 V voltage, 39 % used (24.5 V); 500 mA ripple current, 1 % used (6.72 mA) in the tested run. |
| Cout | 1 mF | Steadies the output voltage between two switching periods and when the load changes. | Rating: 63 V voltage, 62 % used (39.1 V); 8 A ripple current, 40 % used (3.17 A) in the tested run. |
| Load | 80 Ω | The load that uses the output: 80 Ω. | Rating: 25 W power, 69 % used (17.2 W) in the tested run. Heat: 17.2 W, about 94 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Rvo1 | 120 kΩ | Upper half of a voltage divider with Rvo2. It divides the voltage by 13, so that the part that measures it gets only a few volts. The large value wastes little: 7.69 µA per volt. | Rating: 250 mW power, 4 % used (9.8 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rvo2 | 10 kΩ | Lower half of the voltage divider with Rvo1. The two values together set the ratio: the voltage is divided by 13. | Rating: 250 mW power, under 1 % used (816 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Drail1 | 1N4007 | Rectifies a little mains power for the control electronics. | - |
| Craw | 470 µF | Smooths the rectified mains between two peaks, so that the small regulator always has enough input voltage. | Rating: 50 V voltage, 47 % used (23.7 V); 500 mA ripple current, 11 % used (54.1 mA) in the tested run. |
| U2 | LM7812 | Makes 12 V for the gate drivers from the input. MOSFETs of this kind are fully on at about 10 V, and their gates break above 16 V to 20 V, so 12 V is a good middle. | Heat: 377 mW, about 44 °C (allowed: 125 °C). |
| C12 | 1 µF | Smooths the output of the small supply and keeps its regulator stable. 1 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 48 % used (12 V); 500 mA ripple current, 3 % used (13 mA) in the tested run. |
| U3 | TLV1117-33 | Makes the 3.3 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 60 mW, about 31 °C (allowed: 125 °C). |
| C5 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 10 V voltage, 33 % used (3.3 V) in the tested run. |
| U1 | NUCLEO-F401RE | Runs the control program and drives Driver1, Driver2. A ready board is used, because it can be bought and programmed as it is. | - |
| Sense | - | Makes the small voltage of the current shunt 20 times larger, so that the controller can read it. | - |
| Rfi | 1 kΩ | Smooths the measured signal together with Cfi: they let changes slower than about 160 kHz through and stop only short spikes, so the measurement is hardly delayed. | Rating: 250 mW power, under 1 % used (40.6 nW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Cfi | 1 nF | Smooths the measured signal together with Rfi: they let changes slower than about 160 kHz through and stop only short spikes, so the measurement is hardly delayed. | Rating: 16 V voltage, 18 % used (2.84 V) in the tested run. |
| Driver1, Driver2 | - | Makes strong gate signals from the weak signal of the controller. A controller pin gives 3.3 V or 5 V and a few milliamperes. The gates need about 12 V and a short, strong current. | - |
| L1, L2 | 2.2 mH | Smooths the mains current, so that it can follow the shape of the mains voltage. 2.2 mH at 50 kHz keeps the current ripple moderate: half the value would double the ripple, twice the value would need a larger coil. | Rating: 3 A peak current, 64 % used (1.91 A) in the tested run. |
| Rg1, Rg2 | 4.7 Ω | Sets how fast Q1 switches on. A small value (4.7 Ω) keeps the switching loss low and still damps the ringing of the gate. | Rating: 250 mW power, 2 % used (6.05 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Q1, Q2 | - | The main switch of the circuit. Its on-resistance of 22 mΩ keeps the loss while it is on small. | Rating: 16 V gate voltage, 78 % used (12.5 V); 55 V voltage, 74 % used (41 V) in the tested run. Heat: 147 mW, about 34 °C (allowed: 175 °C). Some values behind this are assumed, so it is only a first idea. |
| Rsn1, Rsn2 | 10 Ω | Damps the ringing of the wire at each switching edge, together with Csn1. A smaller value would let it ring on, a larger one would cut Csn1 off. Together they react in 10 ns, much shorter than one switching period. | Rating: 1 W power, 2 % used (21.1 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Csn1, Csn2 | 1 nF | Takes the ringing of the wire at each switching edge into Rsn1, where it ends as a little heat. It is charged and emptied at each edge, so a larger value would only make more heat. | Rating: 100 V voltage, 41 % used (41.5 V); 500 mA ripple current, 11 % used (56 mA) in the tested run. |
| Dboost1, Dboost2 | MUR460 | Carries the coil current to the output while the MOSFET is off. A fast type is needed, because it is switched off at full speed. | Heat: 676 mW, about 66 °C (allowed: 175 °C). Some values behind this are assumed, so it is only a first idea. |

## Parts
42 parts: 1N5408 × 4; LM5109B gate driver × 2; IRLZ44N MOSFET × 2; MUR460 × 2; AC power source; 1N4007; LM7812; TLV1117-33; INA180A1 current-sense amplifier; 14 resistors, 10 capacitors, 2 inductors; NUCLEO-F401RE.

## The program
Written in C. From its first lines:

```
Interleaved boost PFC, two phases, on a NUCLEO-F401RE (STM32F401RE, 16 MHz).
TIM1 CH1 on PA8 (D7) -> LM5109B LI, 50 kHz; TIM3 CH1 on PB4 (D5) -> second LM5109B LI, half a period later.
TIM2 interrupts every 50 us: read the rectified input (PA0, A0), the output (PA1, A1) and the input current (PA4, A2).
The voltage loop sets how much current to draw (g, amps per input volt); the current loop makes the input current follow the input voltage.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
