# LLC converter, 8 V output

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-26.

## What it is
Isolated 24 V to 8 V resonant converter. The switches always run at half and half; the program keeps the output steady by changing the frequency. The output is sent back across the isolation with a TL431 and an optocoupler. The output uses two diodes, not synchronous rectifiers. Why: MOSFETs in their place would need gate signals on the isolated side, timed to the switches on the input side. The price is about 0.7 W in the diodes, near 8 % of the output power; at higher currents or lower output voltages synchronous rectifiers pay off. Input filter: Lfilt and Cfilt keep the pulsed input current out of the supply wires, so the conducted noise stays inside the limits of CISPR 32 class B. The ceramic capacitor Chf takes the fast part of the input current. Cy joins the two grounds for fast noise only, so it does not leave over the cables. This is allowed here because the 24 V input is a safe low voltage; between mains and output use a small safety capacitor (class Y). Cpe and Rpe join the ground to the earthed case (PE), so the noise of the fast wires goes back without the cables.

## How to use it
1. In the Studio choose **File > Examples > DC converters > LLC converter, 8 V output**. An AI assistant uses `get_example` with the key `converter_llc_frequency`.
2. Press **Run** and confirm that you trust the program. It simulates 12 ms and can take up to about 295 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Output voltage (Cout, pin P): 8.26 V (8.11 to 8.46)
- Voltage at Lr, pin P: 12 V (-0.638 to 24.7)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Switching frequency:** 62 kHz, so one period takes 16.1 µs. A higher frequency would allow a smaller Lr and smaller capacitors, but the switches lose power at every edge. A lower one would need larger parts.
- **Noise filter:** Cfilt, Lfilt, Chf, Cpe keep the switching noise off the supply cable. Calculated result: 16 dB below the limit for homes (CISPR 32 class B). The wires of your real layout change this, so it is only a first idea.
- **Heat:** The hottest part for its limit is Load: about 60 °C, allowed are 155 °C, without a heat sink. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the gate voltage of Q2: 12 V of 16 V, 75 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 12 ms, in steps of at most 1 µs: at least 16 points in every switching period, and the edges are calculated finer. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Supply | - | The input supply of the whole circuit: 24 V. Everything else, also the controller, gets its power from here. | - |
| Cfilt | 10 µF | Part of the noise filter at the input: it keeps the noise of the switching away from the supply cable. With Lfilt (10 µH) it blocks everything well above 16 kHz. | Rating: 50 V voltage, 48 % used (24 V) in the tested run. |
| Lfilt | 10 µH | Coil of the noise filter at the input. It holds the switching noise back and lets the supply current through. With Cfilt (10 µF) it works above about 16 kHz, the circuit switches at 62 kHz. | Rating: 10 A peak current, 12 % used (1.16 A) in the tested run. |
| Cin | 100 µF | Delivers the current pulses of the switches, so that the supply sees an almost steady current. | Rating: 35 V voltage, 69 % used (24.2 V); 1.5 A ripple current, 15 % used (228 mA) in the tested run. |
| Chf | 10 µF | Takes the fast part of the switching current. A small ceramic capacitor does that much better than the large Cin, whose inner resistance is higher. | Rating: 50 V voltage, 48 % used (24.2 V); 3 A ripple current, 25 % used (750 mA) in the tested run. |
| U2 | LM7812 | Makes 12 V for the gate drivers from the input. MOSFETs of this kind are fully on at about 10 V, and their gates break above 16 V to 20 V, so 12 V is a good middle. | Heat: 277 mW, about 39 °C (allowed: 125 °C). |
| C12in | 330 nF | Sits at the input of the 12 V regulator. Its maker asks for about 330 nF there, so that the regulator does not swing. | Rating: 500 mA ripple current, 72 % used (362 mA); 50 V voltage, 48 % used (24.2 V) in the tested run. |
| C12 | 1 µF | Smooths the output of the small supply and keeps its regulator stable. 1 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 48 % used (12 V); 500 mA ripple current, 3 % used (13.3 mA) in the tested run. |
| U3 | TLV1117-33 | Makes the 3.3 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 60.4 mW, about 31 °C (allowed: 125 °C). |
| C33 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 10 V voltage, 33 % used (3.3 V) in the tested run. |
| U1 | NUCLEO-F401RE | Runs the control program and drives Driver. A ready board is used, because it can be bought and programmed as it is. | - |
| Driver | - | Makes strong gate signals from the weak signal of the controller. A controller pin gives 3.3 V or 5 V and a few milliamperes. The gates need about 12 V and a short, strong current. | - |
| Rboot | 2.2 Ω | Limits the current that refills the bootstrap capacitor at each period, so that the supply of the driver does not dip. | Rating: 250 mW power, under 1 % used (450 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| BootD | STPS1H100 | Refills the bootstrap capacitor while the output wire is low, and blocks when the upper switch lifts that wire. It has to be fast and to hold the full voltage of the power stage. | Rating: 100 V reverse voltage, 25 % used (24.6 V) in the tested run. |
| BootC | 1 µF | Holds the voltage for the gate of the upper switch, whose source moves up and down. 1 µF is many times the charge one gate needs, so the voltage hardly falls until it is refilled in the next period. | Rating: 25 V voltage, 47 % used (11.7 V); 1 A ripple current, 3 % used (30.8 mA) in the tested run. |
| Rg1, Rg2 | 4.7 Ω | Sets how fast Q1 switches on. A small value (4.7 Ω) keeps the switching loss low and still damps the ringing of the gate. | Rating: 250 mW power, 2 % used (5.6 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Q1 | - | Upper switch: it connects the output wire to the plus side. Its on-resistance of 22 mΩ keeps the loss while it is on small. | Rating: 16 V gate voltage, 73 % used (11.7 V); 55 V voltage, 45 % used (24.9 V) in the tested run. |
| Q2 | - | The main switch of the circuit. Its on-resistance of 22 mΩ keeps the loss while it is on small. | Rating: 16 V gate voltage, 75 % used (12 V); 55 V voltage, 45 % used (24.9 V) in the tested run. Heat: 51.9 mW, about 28 °C (allowed: 175 °C). Some values behind this are assumed, so it is only a first idea. |
| Rsn | 4.7 Ω | Damps the ringing of the wire at each switching edge, together with Csn. A smaller value would let it ring on, a larger one would cut Csn off. Together they react in 4.7 ns, much shorter than one switching period. | Rating: 1 W power, under 1 % used (9.4 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Csn, CsD2, CsD3 | 1 nF | Takes the ringing of the wire at each switching edge into Rsn, where it ends as a little heat. It is charged and emptied at each edge, so a larger value would only make more heat. | Rating: 100 V voltage, 60 % used (59.6 V); 500 mA ripple current, 4 % used (22.2 mA) in the tested run. |
| Cs1, Cs2 | 10 µF | Half of the input voltage: the two capacitors make the middle point that the transformer returns to. They also keep direct current out of it. | Rating: 50 V voltage, 25 % used (12.4 V); 3 A ripple current, 19 % used (564 mA) in the tested run. |
| Lr | 10 µH | Swings with Cr, which gives the current its rounded shape and lets the switches turn on with little loss. | Rating: 5 A peak current, 46 % used (2.31 A) in the tested run. |
| Cr | 390 nF | Swings together with Lr (10 µH) at about 81 kHz. The circuit switches at 62 kHz, close to it. There the current is almost a sine, and the switches turn on with little loss. | Rating: 3 A ripple current, 35 % used (1.06 A); 63 V voltage, 29 % used (18.5 V) in the tested run. |
| T1 | HF transformer, 3 windings (custom wound) | Changes the voltage and isolates the output from the input. Because it works at high frequency it can be small. | - |
| D2, D3 | SB3H100 | Carries the current to the output while the switch is off or the transformer changes its direction. A Schottky type is used, because it loses little voltage and has no charge to clear away when the MOSFET turns on again. | Rating: 100 V reverse voltage, 61 % used (61.4 V) in the tested run. Heat: 339 mW, about 45 °C (allowed: 150 °C). Some values behind this are assumed, so it is only a first idea. |
| RsD2, RsD3 | 47 Ω | Damps the ringing of the wire at each switching edge, together with CsD2. A smaller value would let it ring on, a larger one would cut CsD2 off. Together they react in 47 ns, much shorter than one switching period. | Rating: 500 mW power, 4 % used (21.4 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| L1 | 100 µH | Stores energy while the switch is on and gives it out while it is off. That is how the voltage is changed. 100 µH at 62 kHz keeps the current ripple moderate: half the value would double the ripple, twice the value would need a larger coil. | Rating: 3 A peak current, 72 % used (2.17 A) in the tested run. |
| Cout | 470 µF | Steadies the output voltage between two switching periods and when the load changes. | Rating: 25 V voltage, 34 % used (8.52 V); 2 A ripple current, 3 % used (69.4 mA) in the tested run. |
| Load | 8 Ω | The load that uses the output: 8 Ω. | Rating: 25 W power, 35 % used (8.72 W) in the tested run. Heat: 8.72 W, about 60 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Rled | 4.7 kΩ | Gives the light diode of the optocoupler its current from the output. Its value also sets how strongly the regulator reacts. | Rating: 250 mW power, 2 % used (3.99 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rbias | 1 kΩ | Gives the reference part the small current it needs to work, also when the optocoupler is nearly dark. | Rating: 250 mW power, under 1 % used (756 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| U4 | PC817 | Brings the control signal across the isolation gap with light, so that both sides stay apart. | - |
| U5 | TL431 | Compares the output with its own precise 2.5 V and corrects it through the optocoupler. That keeps the output steady. | - |
| Rtop | 22.1 kΩ | Upper half of a voltage divider with Rbot. It divides the voltage by 3.21, so that the part that measures it gets only a few volts. The large value wastes little: 31.2 µA per volt. | Rating: 250 mW power, under 1 % used (1.56 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rbot | 10 kΩ | Lower half of the voltage divider with Rtop. The two values together set the ratio: the voltage is divided by 3.21. | Rating: 250 mW power, under 1 % used (615 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rz | 10 kΩ | Together with its capacitor it sets how quickly the output is corrected. It keeps the regulator calm. | Rating: 250 mW power, under 1 % used (2.73 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Cz | 47 nF | Together with Rz it sets how quickly the output is corrected. A larger value makes the regulator calmer and slower. | Rating: 50 V voltage, 5 % used (2.38 V) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rpu | 4.7 kΩ | Pulls the signal up to the supply when nothing pulls it down, so that the level is always defined. | Rating: 250 mW power, under 1 % used (16.1 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rf | 1 kΩ | Smooths the measured signal together with Cf: they let changes slower than about 16 kHz through and weaken the 62 kHz of the switching to about 25 %. | Rating: 250 mW power, under 1 % used (914 pW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Cf | 10 nF | Smooths the measured signal together with Rf: they let changes slower than about 16 kHz through and weaken the 62 kHz of the switching to about 25 %. | Rating: 16 V voltage, 21 % used (3.3 V) in the tested run. |
| Riso | 1 GΩ | Only for the calculation: 1 GΩ ties the isolated side to a fixed point. In a real device this is the insulation itself. | Rating: 250 mW power, under 1 % used (5.08e-28 W) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Cy | 1 µF | Connects the two isolated sides for noise only, so that it does not have to travel along the cables. | Rating: 100 V voltage, under 1 % used (73.6 nV) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Cpe | 470 nF | Gives the noise that reaches the metal case over the winding and the heat sinks a short way back, so it does not travel along the cables. 470 nF is allowed here because the circuit runs on a safe low voltage. On the mains such a capacitor must stay very small. | - |
| Rpe | 1 MΩ | Keeps the metal case (net pe) from charging up. 1 MΩ is far too large to carry any useful current, so it changes nothing else. | - |

## Parts
50 parts: IRLZ44N MOSFET × 2; SB3H100 × 2; DC supply; LM7812; TLV1117-33; LM5109B gate driver; STPS1H100; HF transformer, 3 windings (custom wound); PC817; TL431; 16 resistors, 18 capacitors, 3 inductors; NUCLEO-F401RE.

## The program
Written in C. From its first lines:

```
LLC 24 V -> 8 V, isolated, on a NUCLEO-F401RE (STM32F401RE, 16 MHz HSI clock after reset).
TIM1 CH1 on PA8 (D7) -> LM5109B HI, CH1N on PA7 (D11) -> LI, 50 % with 250 ns dead time, 60 to 150 kHz.
A resonant converter is controlled by its frequency, not its pulse width: both switches stay at 50 %. The output is
measured on the isolated side by a TL431 and sent across with a PC817; the lower PA0, the higher the frequency.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
