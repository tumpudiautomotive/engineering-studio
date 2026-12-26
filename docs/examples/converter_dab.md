# Dual active bridge converter

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-26.

## What it is
24 V to 12 V, 1 A dual active bridge: two LM5109B full bridges with eight IRLZ44N, and a custom 2 : 1 transformer whose 50 uH leakage inductance carries the energy across. Both bridges run at 20 kHz. A NUCLEO-F401RE measures the output and moves the timing of the second bridge to hold 12 V. Both sides share one ground, so this version is not isolated. Input filter: Lfilt and Cfilt keep the pulsed input current out of the supply wires, so the conducted noise stays inside the limits of CISPR 32 class B. The ceramic capacitor Chf takes the fast part of the input current.

## How to use it
1. In the Studio choose **File > Examples > DC converters > Dual active bridge converter**. An AI assistant uses `get_example` with the key `converter_dab`.
2. Press **Run** and confirm that you trust the program. It simulates 10 ms and can take up to about 160 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Output voltage (Cout, pin P): 12 V (11.5 to 12.6)
- Voltage at T1, pin P1: 12 V (-0.634 to 25)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Switching frequency:** 20 kHz, so one period takes 50 µs. A higher frequency would allow a smaller transformer and smaller capacitors, but the switches lose power at every edge.
- **Noise filter:** Cfilt, Lfilt, Chf keep the switching noise off the supply cable. Calculated result: 7 dB below the limit for homes (CISPR 32 class B). The wires of your real layout change this, so it is only a first idea.
- **Heat:** The hottest part for its limit is Load: about 73 °C, allowed are 155 °C, without a heat sink. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the gate voltage of Q1D: 12.7 V of 16 V, 80 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 10 ms, in steps of at most 400 ns: at least 125 points in every switching period, and the edges are calculated finer. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Supply | - | The input supply of the whole circuit: 24 V. Everything else, also the controller, gets its power from here. | - |
| Cfilt | 10 µF | Part of the noise filter at the input: it keeps the noise of the switching away from the supply cable. With Lfilt (10 µH) it blocks everything well above 16 kHz. | Rating: 50 V voltage, 48 % used (24 V) in the tested run. |
| Lfilt | 10 µH | Coil of the noise filter at the input. It holds the switching noise back and lets the supply current through. With Cfilt (10 µF) it works above about 16 kHz, the circuit switches at 20 kHz. | Rating: 10 A peak current, 21 % used (2.06 A) in the tested run. |
| Cin | 100 µF | Delivers the current pulses of the switches, so that the supply sees an almost steady current. | Rating: 35 V voltage, 70 % used (24.5 V); 1.5 A ripple current, 35 % used (519 mA) in the tested run. |
| Chf | 10 µF | Takes the fast part of the switching current. A small ceramic capacitor does that much better than the large Cin, whose inner resistance is higher. | Rating: 50 V voltage, 49 % used (24.5 V); 3 A ripple current, 11 % used (331 mA) in the tested run. |
| U2 | LM7812 | Makes 12 V for the gate drivers from the input. MOSFETs of this kind are fully on at about 10 V, and their gates break above 16 V to 20 V, so 12 V is a good middle. | Heat: 323 mW, about 41 °C (allowed: 125 °C). |
| C12in | 330 nF | Sits at the input of the 12 V regulator. Its maker asks for about 330 nF there, so that the regulator does not swing. | Rating: 50 V voltage, 49 % used (24.5 V); 500 mA ripple current, 31 % used (156 mA) in the tested run. |
| C12 | 1 µF | Smooths the output of the small supply and keeps its regulator stable. 1 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 48 % used (12 V); 500 mA ripple current, 3 % used (13.4 mA) in the tested run. |
| U3 | TLV1117-33 | Makes the 3.3 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 60 mW, about 31 °C (allowed: 125 °C). |
| C33 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 10 V voltage, 33 % used (3.3 V) in the tested run. |
| U1 | NUCLEO-F401RE | Runs the control program and drives DriverA, DriverB, DriverC, DriverD. A ready board is used, because it can be bought and programmed as it is. | - |
| DriverA, DriverB, DriverC, DriverD | - | Makes strong gate signals from the weak signal of the controller. A controller pin gives 3.3 V or 5 V and a few milliamperes. The gates need about 12 V and a short, strong current. | - |
| RbootA, RbootB, RbootC, RbootD | 2.2 Ω | Limits the current that refills the bootstrap capacitor at each period, so that the supply of the driver does not dip. | Rating: 250 mW power, under 1 % used (43.3 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| BootDA, BootDB, BootDC, BootDD | STPS1H100 | Refills the bootstrap capacitor while the output wire is low, and blocks when the upper switch lifts that wire. It has to be fast and to hold the full voltage of the power stage. | Rating: 100 V reverse voltage, 25 % used (25.1 V) in the tested run. |
| BootCA, BootCB, BootCC, BootCD | 1 µF | Holds the voltage for the gate of the upper switch, whose source moves up and down. 1 µF is many times the charge one gate needs, so the voltage hardly falls until it is refilled in the next period. | Rating: 25 V voltage, 49 % used (12.2 V); 1 A ripple current, 1 % used (14.1 mA) in the tested run. |
| Rg1A, Rg2A, Rg1B, Rg2B, Rg1C, Rg2C and more | 4.7 Ω | Sets how fast Q1A switches on. A small value (4.7 Ω) keeps the switching loss low and still damps the ringing of the gate. | Rating: 250 mW power, under 1 % used (2.26 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Q1A, Q1B, Q1C, Q1D | - | Upper switch: it connects the output wire to the plus side. Its on-resistance of 22 mΩ keeps the loss while it is on small. | Rating: 16 V gate voltage, 80 % used (12.7 V); 55 V voltage, 25 % used (13.9 V) in the tested run. Heat: 71.2 mW, about 29 °C (allowed: 175 °C). Some values behind this are assumed, so it is only a first idea. |
| Q2A, Q2B, Q2C, Q2D | - | Lower switch: it connects the output wire to the minus side. Its on-resistance of 22 mΩ keeps the loss while it is on small. | Rating: 16 V gate voltage, 79 % used (12.7 V); 55 V voltage, 25 % used (13.9 V) in the tested run. Heat: 70.8 mW, about 29 °C (allowed: 175 °C). Some values behind this are assumed, so it is only a first idea. |
| RsnA, RsnB, RsnC, RsnD | 4.7 Ω | Damps the ringing of the wire at each switching edge, together with CsnA. A smaller value would let it ring on, a larger one would cut CsnA off. Together they react in 4.7 ns, much shorter than one switching period. | Rating: 1 W power, under 1 % used (4.61 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| CsnA, CsnB, CsnC, CsnD | 1 nF | Takes the ringing of the wire at each switching edge into RsnA, where it ends as a little heat. It is charged and emptied at each edge, so a larger value would only make more heat. | Rating: 50 V voltage, 55 % used (27.7 V); 500 mA ripple current, 7 % used (35.7 mA) in the tested run. |
| Cbus | 10 µF | Steadies the DC bus of the inverter: it covers the current pulses of the switches. | Rating: 50 V voltage, 49 % used (24.5 V); 3 A ripple current, 6 % used (185 mA) in the tested run. |
| T1 | HF transformer, 2 windings (custom wound) | Changes the voltage and isolates the output from the input. Because it works at high frequency it can be small. | Heat: 55.2 mW, about 28 °C (allowed: 150 °C). Some values behind this are assumed, so it is only a first idea. |
| Cout | 470 µF | Steadies the output voltage between two switching periods and when the load changes. | Rating: 25 V voltage, 52 % used (13.1 V); 3 A ripple current, 43 % used (1.3 A) in the tested run. |
| Load | 12 Ω | The load that uses the output: 12 Ω. | Rating: 25 W power, 48 % used (11.9 W) in the tested run. Heat: 11.9 W, about 73 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Rtop | 39 kΩ | Upper half of a voltage divider with Rbot. It divides the voltage by 4.9, so that the part that measures it gets only a few volts. The large value wastes little: 20.4 µA per volt. | Rating: 250 mW power, under 1 % used (2.32 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rbot | 10 kΩ | The output of this circuit is negative, and the controller can read only positive voltages. This resistor holds the other end of the divider at 3.3 V, which lifts the measured voltage into the range of the controller. | Rating: 250 mW power, under 1 % used (595 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rf | 1 kΩ | Smooths the measured signal together with Cf: they let changes slower than about 1.8 kHz through and weaken the 20 kHz of the switching to about 9 %. | Rating: 250 mW power, under 1 % used (6.66 nW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Cf | 10 nF | Smooths the measured signal together with Rf: they let changes slower than about 1.8 kHz through and weaken the 20 kHz of the switching to about 9 %. | Rating: 16 V voltage, 15 % used (2.47 V) in the tested run. |

## Parts
59 parts: IRLZ44N MOSFET × 8; LM5109B gate driver × 4; STPS1H100 × 4; DC supply; LM7812; TLV1117-33; HF transformer, 2 windings (custom wound); 20 resistors, 17 capacitors, 1 inductor; NUCLEO-F401RE.

## The program
Written in C. From its first lines:

```
Dual active bridge 24 V -> 12 V, 1 A, common ground, on a NUCLEO-F401RE (STM32F401RE, 16 MHz HSI clock after reset).
Primary: TIM1 CH2 on PA9 (D8) -> leg B HI and leg A LI; TIM1 CH3 on PA10 (D2) -> leg A HI and leg B LI. Secondary: TIM3 CH1 on PA6 (D12) -> leg C HI and leg D LI; TIM4 CH1 on PB6 (D10) -> leg D HI and leg C LI. PA0 (A0) <- output divider (x4.9).
Each bridge gets two pulses of 46 % of the period, half a period apart, with a 2 us pause after each, so the two
switches of a leg are never on together. The secondary timers run SHIFT ticks behind the primary: more shift -> more
power to the output.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
