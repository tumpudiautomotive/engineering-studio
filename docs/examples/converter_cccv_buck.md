# Battery charger, 24 V to 2 cells (buck)

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-26.

## What it is
CC-CV charger for a 2S lithium-ion pack (two Molicel INR-18650-P28A, 8.4 V) from 24 V: buck with an IRLZ44N high-side switch through the LM5109B, a second IRLZ44N as the low-side switch (synchronous, 250 ns dead time), 50 mohm shunt + INA240A1 for the charge current. The pack starts half full, so the charger runs in its constant-current phase at 1.5 A. The output capacitor starts at the pack voltage (pack connected). Why synchronous here: the pack is only about 7.4 V and the charge current is 1.5 A, so a diode would carry the current for more than half of each cycle and waste about 0.4 W. The lower MOSFET drops far less voltage. The current loop measures the charge current all the time, so the program can keep it from flowing back out of the pack. Input filter: Lfilt and Cfilt keep the pulsed input current out of the supply wires, so the conducted noise stays inside the limits of CISPR 32 class B. The ceramic capacitor Chf takes the fast part of the input current. R12in keeps the current pulses of the switches out of the 12 V regulator and its capacitor.

## How to use it
1. In the Studio choose **File > Examples > DC converters > Battery charger, 24 V to 2 cells (buck)**. An AI assistant uses `get_example` with the key `converter_cccv_buck`.
2. Press **Run** and confirm that you trust the program. It simulates 15 ms and can take up to about 165 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at Rsh, pin N: 7.42 V
- Voltage at Q2, pin D: 7.72 V (-0.735 to 24.4)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Switching frequency:** 50 kHz, so one period takes 20 µs. A higher frequency would allow a smaller L1 and smaller capacitors, but the switches lose power at every edge. A lower one would need larger parts.
- **Noise filter:** Cfilt, Lfilt, Chf keep the switching noise off the supply cable. Calculated result: 11 dB below the limit for homes (CISPR 32 class B). The wires of your real layout change this, so it is only a first idea.
- **Heat:** The hottest part for its limit is U2: about 39 °C, allowed are 125 °C, without a heat sink.
- **Ratings:** The most heavily used rating is the ripple current of Chf: 2.93 A of 3 A, 98 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 15 ms, in steps of at most 800 ns: at least 25 points in every switching period, and the edges are calculated finer. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Supply | - | The input supply of the whole circuit: 24 V. Everything else, also the controller, gets its power from here. | - |
| Cfilt | 10 µF | Part of the noise filter at the input: it keeps the noise of the switching away from the supply cable. With Lfilt (10 µH) it blocks everything well above 16 kHz. | Rating: 50 V voltage, 48 % used (24 V) in the tested run. |
| Lfilt | 10 µH | Coil of the noise filter at the input. It holds the switching noise back and lets the supply current through. With Cfilt (10 µF) it works above about 16 kHz, the circuit switches at 50 kHz. | Rating: 10 A peak current, 6 % used (574 mA) in the tested run. |
| Cin | 100 µF | Delivers the current pulses of the switches, so that the supply sees an almost steady current. | Rating: 35 V voltage, 69 % used (24.1 V); 1.5 A ripple current, 45 % used (676 mA) in the tested run. |
| Chf | 10 µF | Takes the fast part of the switching current. A small ceramic capacitor does that much better than the large Cin, whose inner resistance is higher. | Rating: 3 A ripple current, 98 % used (2.93 A); 50 V voltage, 48 % used (24.1 V) in the tested run. There is little reserve: a stronger part would last longer. |
| U2 | LM7812 | Makes 12 V for the gate drivers from the input. MOSFETs of this kind are fully on at about 10 V, and their gates break above 16 V to 20 V, so 12 V is a good middle. | Heat: 287 mW, about 39 °C (allowed: 125 °C). |
| R12in | 10 Ω | Keeps the switching noise of the power stage away from the small regulator. | Rating: 1 W power, under 1 % used (3.15 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| C12in | 330 nF | Sits at the input of the 12 V regulator. Its maker asks for about 330 nF there, so that the regulator does not swing. | Rating: 50 V voltage, 48 % used (24 V); 500 mA ripple current, 5 % used (24.3 mA) in the tested run. |
| C12 | 1 µF | Smooths the output of the small supply and keeps its regulator stable. 1 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 48 % used (12 V); 500 mA ripple current, 2 % used (12.1 mA) in the tested run. |
| U3 | TLV1117-33 | Makes the 3.3 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 70.6 mW, about 32 °C (allowed: 125 °C). |
| C33 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 10 V voltage, 33 % used (3.3 V) in the tested run. |
| U1 | NUCLEO-F401RE | Runs the control program and drives Driver. A ready board is used, because it can be bought and programmed as it is. | - |
| Driver | - | Makes strong gate signals from the weak signal of the controller. A controller pin gives 3.3 V or 5 V and a few milliamperes. The gates need about 12 V and a short, strong current. | - |
| Rboot | 2.2 Ω | Limits the current that refills the bootstrap capacitor at each period, so that the supply of the driver does not dip. | Rating: 250 mW power, under 1 % used (333 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| BootD | STPS1H100 | Refills the bootstrap capacitor while the output wire is low, and blocks when the upper switch lifts that wire. It has to be fast and to hold the full voltage of the power stage. | Rating: 100 V reverse voltage, 25 % used (24.7 V) in the tested run. |
| BootC | 1 µF | Holds the voltage for the gate of the upper switch, whose source moves up and down. 1 µF is many times the charge one gate needs, so the voltage hardly falls until it is refilled in the next period. | Rating: 25 V voltage, 47 % used (11.8 V); 1 A ripple current, 3 % used (31.9 mA) in the tested run. |
| Rg1, Rg2 | 4.7 Ω | Sets how fast Q1 switches on. A small value (4.7 Ω) keeps the switching loss low and still damps the ringing of the gate. | Rating: 250 mW power, 2 % used (5.94 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Q1 | - | Upper switch: it connects the output wire to the plus side. Its on-resistance of 22 mΩ keeps the loss while it is on small. | Rating: 16 V gate voltage, 74 % used (11.8 V); 55 V voltage, 46 % used (25 V) in the tested run. Heat: 133 mW, about 33 °C (allowed: 175 °C). Some values behind this are assumed, so it is only a first idea. |
| Q2 | - | The main switch of the circuit. Its on-resistance of 22 mΩ keeps the loss while it is on small. | Rating: 16 V gate voltage, 75 % used (12 V); 55 V voltage, 45 % used (25 V) in the tested run. Heat: 88.4 mW, about 30 °C (allowed: 175 °C). Some values behind this are assumed, so it is only a first idea. |
| Rsn | 4.7 Ω | Damps the ringing of the wire at each switching edge, together with Csn. A smaller value would let it ring on, a larger one would cut Csn off. Together they react in 4.7 ns, much shorter than one switching period. | Rating: 1 W power, under 1 % used (9.99 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Csn | 1 nF | Takes the ringing of the wire at each switching edge into Rsn, where it ends as a little heat. It is charged and emptied at each edge, so a larger value would only make more heat. | Rating: 50 V voltage, 53 % used (26.3 V); 500 mA ripple current, 12 % used (58.1 mA) in the tested run. |
| L1 | 220 µH | Stores energy while the switch is on and gives it out while it is off. That is how the voltage is changed. 220 µH at 50 kHz keeps the current ripple moderate: half the value would double the ripple, twice the value would need a larger coil. | Rating: 3 A peak current, 62 % used (1.87 A) in the tested run. |
| Cout | 470 µF | Steadies the output voltage between two switching periods and when the load changes. | Rating: 25 V voltage, 31 % used (7.74 V); 2 A ripple current, 5 % used (102 mA) in the tested run. |
| Rsh | 50 mΩ | Measures the current: every ampere gives 50 mV. Sense makes that large enough for the controller. The value is small so that little is lost: 114 mW in the tested run. | Rating: 1 W power, 11 % used (114 mW) in the tested run. Heat: 114 mW, about 36 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Sense | INA240A1 current-sense amplifier | Makes the small voltage of the current shunt 20 times larger, so that the controller can read it. This type also ignores the fast jumps of a switched wire. | - |
| Rfi | 1 kΩ | Smooths the measured signal together with Cfi: they let changes slower than about 7.2 kHz through and weaken the 50 kHz of the switching to about 14 %. | Rating: 250 mW power, under 1 % used (1.18 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Cfi | 22 nF | Smooths the measured signal together with Rfi: they let changes slower than about 7.2 kHz through and weaken the 50 kHz of the switching to about 14 %. | Rating: 16 V voltage, 20 % used (3.25 V) in the tested run. |
| B1, B2 | INR-18650-P28A | The battery that is charged or that feeds the circuit. | - |
| Rtop | 39 kΩ | Upper half of a voltage divider with Rbot. It divides the voltage by 4.9, so that the part that measures it gets only a few volts. The large value wastes little: 20.4 µA per volt. | Rating: 250 mW power, under 1 % used (893 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rbot | 10 kΩ | The output of this circuit is negative, and the controller can read only positive voltages. This resistor holds the other end of the divider at 3.3 V, which lifts the measured voltage into the range of the controller. | Rating: 250 mW power, under 1 % used (229 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rf | 1 kΩ | Smooths the measured signal together with Cf: they let changes slower than about 1.8 kHz through and weaken the 50 kHz of the switching to about 4 %. | Rating: 250 mW power, under 1 % used (1.06 pW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Cf | 10 nF | Smooths the measured signal together with Rf: they let changes slower than about 1.8 kHz through and weaken the 50 kHz of the switching to about 4 %. | Rating: 16 V voltage, 9 % used (1.51 V) in the tested run. |

## Parts
34 parts: IRLZ44N MOSFET × 2; INR-18650-P28A × 2; DC supply; LM7812; TLV1117-33; LM5109B gate driver; STPS1H100; INA240A1 current-sense amplifier; 10 resistors, 11 capacitors, 2 inductors; NUCLEO-F401RE.

## The program
Written in C. From its first lines:

```
CC-CV charger, buck 24 V -> 2S Li-ion (8.4 V, 1.5 A), on a NUCLEO-F401RE (STM32F401RE, 16 MHz).
TIM1 CH1 on PA8 (D7) -> LM5109B HI and CH1N on PA7 (D11) -> LI, 50 kHz, 250 ns dead time.
Every 100 us: pack voltage from the divider on PA0 (A0), charge current from the INA240A1 on PA1 (A1: 1.65 V at zero,
1 V per A with the 50 mohm shunt). CC: the current loop holds ICC. CV: when the pack reaches VCV the voltage loop lowers
the current reference, so the pack stays at VCV and the current falls as the cells fill. Soft start of the current in 2 ms.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
