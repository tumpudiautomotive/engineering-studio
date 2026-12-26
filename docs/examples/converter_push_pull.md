# Push-pull converter

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-26.

## What it is
24 V to 12 V, 1 A isolated push-pull: two IRF640N (200 V) on a centre-tapped custom transformer, one LM5109B driving both (HS tied to ground, so HO is a second low-side output), full-wave rectifier with MUR120 ultrafast diodes, 100 uH, TL431 + PC817 feedback. The output uses two diodes, not synchronous rectifiers. Why: MOSFETs in their place would need gate signals on the isolated side, timed to the switches on the input side. The price is about 0.9 W in the diodes, near 7 % of the output power; at higher currents or lower output voltages synchronous rectifiers pay off. Input filter: Lfilt and Cfilt keep the pulsed input current out of the supply wires, so the conducted noise stays inside the limits of CISPR 32 class B. The ceramic capacitor Chf takes the fast part of the input current. Cy joins the two grounds for fast noise only, so it does not leave over the cables. This is allowed here because the 24 V input is a safe low voltage; between mains and output use a small safety capacitor (class Y). Cpe and Rpe join the ground to the earthed case (PE), so the noise of the fast wires goes back without the cables.

## How to use it
1. In the Studio choose **File > Examples > DC converters > Push-pull converter**. An AI assistant uses `get_example` with the key `converter_push_pull`.
2. Press **Run** and confirm that you trust the program. It simulates 12 ms and can take up to about 320 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Output voltage (Cout, pin P): 12 V (11.8 to 12.3)
- Voltage at Q1, pin D: 24.1 V (-0.0354 to 61.8)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Switching frequency:** 50 kHz, so one period takes 20 µs. A higher frequency would allow a smaller L1 and smaller capacitors, but the switches lose power at every edge. A lower one would need larger parts.
- **Noise filter:** Cfilt, Lfilt, Chf, Cpe keep the switching noise off the supply cable. Calculated result: 24 dB below the limit for homes (CISPR 32 class B). The wires of your real layout change this, so it is only a first idea.
- **Heat:** The hottest part for its limit is D2: about 76 °C, allowed are 150 °C, without a heat sink. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the voltage of Cin: 24.2 V of 35 V, 69 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 12 ms, in steps of at most 1 µs: at least 20 points in every switching period, and the edges are calculated finer. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Supply | - | The input supply of the whole circuit: 24 V. Everything else, also the controller, gets its power from here. | - |
| Cfilt | 10 µF | Part of the noise filter at the input: it keeps the noise of the switching away from the supply cable. With Lfilt (10 µH) it blocks everything well above 16 kHz. | Rating: 50 V voltage, 48 % used (24 V) in the tested run. |
| Lfilt | 10 µH | Coil of the noise filter at the input. It holds the switching noise back and lets the supply current through. With Cfilt (10 µF) it works above about 16 kHz, the circuit switches at 50 kHz. | Rating: 10 A peak current, 14 % used (1.41 A) in the tested run. |
| Cin | 100 µF | Delivers the current pulses of the switches, so that the supply sees an almost steady current. | Rating: 35 V voltage, 69 % used (24.2 V); 1.5 A ripple current, 21 % used (318 mA) in the tested run. |
| Chf | 10 µF | Takes the fast part of the switching current. A small ceramic capacitor does that much better than the large Cin, whose inner resistance is higher. | Rating: 50 V voltage, 48 % used (24.2 V); 3 A ripple current, 7 % used (212 mA) in the tested run. |
| U2 | LM7812 | Makes 12 V for the gate drivers from the input. MOSFETs of this kind are fully on at about 10 V, and their gates break above 16 V to 20 V, so 12 V is a good middle. | Heat: 334 mW, about 42 °C (allowed: 125 °C). |
| C12in | 330 nF | Sits at the input of the 12 V regulator. Its maker asks for about 330 nF there, so that the regulator does not swing. | Rating: 50 V voltage, 48 % used (24.2 V); 500 mA ripple current, 2 % used (8.11 mA) in the tested run. |
| C12 | 1 µF | Smooths the output of the small supply and keeps its regulator stable. 1 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 48 % used (12 V); 500 mA ripple current, 2 % used (11.9 mA) in the tested run. |
| U3 | TLV1117-33 | Makes the 3.3 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 61.3 mW, about 31 °C (allowed: 125 °C). |
| C33 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 10 V voltage, 33 % used (3.3 V) in the tested run. |
| U1 | NUCLEO-F401RE | Runs the control program and drives Driver. A ready board is used, because it can be bought and programmed as it is. | - |
| Driver | - | Makes strong gate signals from the weak signal of the controller. A controller pin gives 3.3 V or 5 V and a few milliamperes. The gates need about 12 V and a short, strong current. | - |
| Rg1, Rg2 | 10 Ω | Sets how fast Q1 switches on. A small value (10 Ω) keeps the switching loss low and still damps the ringing of the gate. | Rating: 250 mW power, 7 % used (18.4 mW) in the tested run. |
| Q1, Q2 | IRF640N | One of the two switches that feed the transformer in turns, so that its core is used in both directions. | Rating: 200 V voltage, 39 % used (77.2 V) in the tested run. Heat: 59.5 mW, about 29 °C (allowed: 150 °C). Some values behind this are assumed, so it is only a first idea. |
| Rsa, Rsb, RsD2, RsD3 | 47 Ω | Damps the ringing of the wire at each switching edge, together with Csa. A smaller value would let it ring on, a larger one would cut Csa off. Together they react in 47 ns, much shorter than one switching period. | Rating: 500 mW power, 10 % used (49.3 mW) in the tested run. |
| Csa, Csb, CsD2, CsD3 | 1 nF | Takes the ringing of the wire at each switching edge into Rsa, where it ends as a little heat. It is charged and emptied at each edge, so a larger value would only make more heat. | Rating: 100 V voltage, 67 % used (66.7 V); 500 mA ripple current, 7 % used (35.8 mA) in the tested run. |
| T1 | HF transformer, 4 windings (custom wound) | Changes the voltage and isolates the output from the input. Because it works at high frequency it can be small. | Heat: 62.1 mW, about 29 °C (allowed: 150 °C). Some values behind this are assumed, so it is only a first idea. |
| D2, D3 | MUR120 | Carries the current to the output while the switch is off or the transformer changes its direction. | Rating: 200 V reverse voltage, 33 % used (66.2 V) in the tested run. Heat: 509 mW, about 76 °C (allowed: 150 °C). Some values behind this are assumed, so it is only a first idea. |
| L1 | 100 µH | Stores energy while the switch is on and gives it out while it is off. That is how the voltage is changed. 100 µH at 50 kHz keeps the current ripple moderate: half the value would double the ripple, twice the value would need a larger coil. | Rating: 4 A peak current, 68 % used (2.73 A) in the tested run. |
| Cout | 470 µF | Steadies the output voltage between two switching periods and when the load changes. | Rating: 25 V voltage, 50 % used (12.5 V); 2 A ripple current, 26 % used (516 mA) in the tested run. |
| Load | 12 Ω | The load that uses the output: 12 Ω. | Rating: 25 W power, 48 % used (12.1 W) in the tested run. Heat: 12.1 W, about 73 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Rled | 4.7 kΩ | Gives the light diode of the optocoupler its current from the output. Its value also sets how strongly the regulator reacts. | Rating: 250 mW power, 2 % used (5.54 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rbias | 1 kΩ | Gives the reference part the small current it needs to work, also when the optocoupler is nearly dark. | Rating: 250 mW power, under 1 % used (890 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| U4 | PC817 | Brings the control signal across the isolation gap with light, so that both sides stay apart. | - |
| U5 | TL431 | Compares the output with its own precise 2.5 V and corrects it through the optocoupler. That keeps the output steady. | - |
| Rtop | 38.1 kΩ | Upper half of a voltage divider with Rbot. It divides the voltage by 4.81, so that the part that measures it gets only a few volts. The large value wastes little: 20.8 µA per volt. | Rating: 250 mW power, under 1 % used (2.39 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rbot | 10 kΩ | Lower half of the voltage divider with Rtop. The two values together set the ratio: the voltage is divided by 4.81. | Rating: 250 mW power, under 1 % used (616 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rz | 10 kΩ | Together with its capacitor it sets how quickly the output is corrected. It keeps the regulator calm. | Rating: 250 mW power, under 1 % used (100 nW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Cz | 47 nF | Together with Rz it sets how quickly the output is corrected. A larger value makes the regulator calmer and slower. | Rating: 50 V voltage, 7 % used (3.61 V) in the tested run. |
| Rpu | 4.7 kΩ | Pulls the signal up to the supply when nothing pulls it down, so that the level is always defined. | Rating: 250 mW power, under 1 % used (96.8 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rf | 1 kΩ | Smooths the measured signal together with Cf: they let changes slower than about 16 kHz through and weaken the 50 kHz of the switching to about 30 %. | Rating: 250 mW power, under 1 % used (74.7 nW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Cf | 10 nF | Smooths the measured signal together with Rf: they let changes slower than about 16 kHz through and weaken the 50 kHz of the switching to about 30 %. | Rating: 16 V voltage, 21 % used (3.3 V) in the tested run. |
| Riso | 1 GΩ | Only for the calculation: 1 GΩ ties the isolated side to a fixed point. In a real device this is the insulation itself. | Rating: 250 mW power, under 1 % used (3e-27 W) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Cy | 1 µF | Connects the two isolated sides for noise only, so that it does not have to travel along the cables. | Rating: 100 V voltage, under 1 % used (4.77 nV) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Cpe | 470 nF | Gives the noise that reaches the metal case over the winding and the heat sinks a short way back, so it does not travel along the cables. 470 nF is allowed here because the circuit runs on a safe low voltage. On the mains such a capacitor must stay very small. | - |
| Rpe | 1 MΩ | Keeps the metal case (net pe) from charging up. 1 MΩ is far too large to carry any useful current, so it changes nothing else. | - |

## Parts
45 parts: IRF640N × 2; MUR120 × 2; DC supply; LM7812; TLV1117-33; LM5109B gate driver; HF transformer, 4 windings (custom wound); PC817; TL431; 16 resistors, 15 capacitors, 2 inductors; NUCLEO-F401RE.

## The program
Written in C. From its first lines:

```
Push-pull 24 V -> 12 V, 1 A, isolated, on a NUCLEO-F401RE (STM32F401RE, 16 MHz HSI clock after reset).
TIM1 CH1 on PA8 (D7) -> LM5109B LI -> Q1; CH2 on PA9 (D8, PWM2 mode) -> HI -> Q2. Each at most 44 % of the 50 kHz period, at opposite ends, so the core is driven both ways.
The output is measured on the isolated side by a TL431 and sent across with a PC817 optocoupler. The more the output
rises, the more the opto pulls PA0 down, and the shorter the pulses. This is what the COMP pin of a PWM controller does.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
