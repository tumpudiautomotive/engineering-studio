# Flyback converter

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-26.

## What it is
24 V to 12 V, 1 A isolated flyback: IRF640N with RCD clamp, custom 200 uH : 72 uH (1 : 0.6) transformer, TL431 + PC817 feedback. The output uses a Schottky diode, not a synchronous rectifier. Why: a MOSFET in its place would need a gate signal on the isolated side, timed to the switch on the input side. The price is about 0.7 W in the diode, near 6 % of the 12 W output; at higher currents a synchronous rectifier pays off. Input filter: Lfilt and Cfilt keep the pulsed input current out of the supply wires, so the conducted noise stays inside the limits of CISPR 32 class B. The ceramic capacitor Chf takes the fast part of the input current. Cy joins the two grounds for fast noise only, so it does not leave over the cables. This is allowed here because the 24 V input is a safe low voltage; between mains and output use a small safety capacitor (class Y). Cpe and Rpe join the ground to the earthed case (PE), so the noise of the fast wires goes back without the cables.

## How to use it
1. In the Studio choose **File > Examples > DC converters > Flyback converter**. An AI assistant uses `get_example` with the key `converter_flyback`.
2. Press **Run** and confirm that you trust the program. It simulates 12 ms and can take up to about 235 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Output voltage (Cout, pin P): 12 V (11.6 to 12.5)
- Voltage at Q1, pin D: 23.8 V (-0.0176 to 75.4)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Switching frequency:** 50 kHz, so one period takes 20 µs. A higher frequency would allow a smaller transformer and smaller capacitors, but the switches lose power at every edge.
- **Noise filter:** Cfilt, Lfilt, Chf, Cpe keep the switching noise off the supply cable. Calculated result: 14 dB below the limit for homes (CISPR 32 class B). The wires of your real layout change this, so it is only a first idea.
- **Heat:** The hottest part for its limit is D2: about 72 °C, allowed are 150 °C, without a heat sink. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the ripple current of Cout: 1.4 A of 2 A, 70 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 12 ms, in steps of at most 1 µs: at least 20 points in every switching period, and the edges are calculated finer. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Supply | - | The input supply of the whole circuit: 24 V. Everything else, also the controller, gets its power from here. | - |
| Cfilt | 10 µF | Part of the noise filter at the input: it keeps the noise of the switching away from the supply cable. With Lfilt (10 µH) it blocks everything well above 16 kHz. | Rating: 50 V voltage, 48 % used (24 V) in the tested run. |
| Lfilt | 10 µH | Coil of the noise filter at the input. It holds the switching noise back and lets the supply current through. With Cfilt (10 µF) it works above about 16 kHz, the circuit switches at 50 kHz. | Rating: 10 A peak current, 23 % used (2.25 A) in the tested run. |
| Cin | 100 µF | Delivers the current pulses of the switches, so that the supply sees an almost steady current. | Rating: 35 V voltage, 69 % used (24.3 V); 1.5 A ripple current, 43 % used (647 mA) in the tested run. |
| Chf | 10 µF | Takes the fast part of the switching current. A small ceramic capacitor does that much better than the large Cin, whose inner resistance is higher. | Rating: 50 V voltage, 49 % used (24.3 V); 3 A ripple current, 8 % used (236 mA) in the tested run. |
| U2 | LM7812 | Makes 12 V for the gate drivers from the input. MOSFETs of this kind are fully on at about 10 V, and their gates break above 16 V to 20 V, so 12 V is a good middle. | Heat: 289 mW, about 39 °C (allowed: 125 °C). |
| C12in | 330 nF | Sits at the input of the 12 V regulator. Its maker asks for about 330 nF there, so that the regulator does not swing. | Rating: 50 V voltage, 49 % used (24.3 V); 500 mA ripple current, 3 % used (13.5 mA) in the tested run. |
| C12 | 1 µF | Smooths the output of the small supply and keeps its regulator stable. 1 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 48 % used (12 V); 500 mA ripple current, 2 % used (8.54 mA) in the tested run. |
| U3 | TLV1117-33 | Makes the 3.3 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 61.9 mW, about 31 °C (allowed: 125 °C). |
| C33 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 10 V voltage, 33 % used (3.3 V) in the tested run. |
| U1 | NUCLEO-F401RE | Runs the control program and drives Driver. A ready board is used, because it can be bought and programmed as it is. | - |
| Driver | - | Makes strong gate signals from the weak signal of the controller. A controller pin gives 3.3 V or 5 V and a few milliamperes. The gates need about 12 V and a short, strong current. | - |
| Rg | 10 Ω | Sets how fast Q1 switches on. A small value (10 Ω) keeps the switching loss low and still damps the ringing of the gate. | Rating: 250 mW power, 8 % used (19.1 mW) in the tested run. |
| Q1 | IRF640N | The main switch of the circuit. | Rating: 200 V voltage, 60 % used (121 V) in the tested run. Heat: 235 mW, about 40 °C (allowed: 150 °C). Some values behind this are assumed, so it is only a first idea. |
| Dcl | MUR120 | Leads the energy of the stray field of the transformer into the clamp. It has to be fast, or the voltage peak would already be there. | Rating: 200 V reverse voltage, 60 % used (120 V) in the tested run. |
| Rcl | 4.7 kΩ | Uses up the energy that the stray field of the transformer leaves behind at each switching-off, so that the voltage on the MOSFET stays limited. | Rating: 2 W power, 15 % used (304 mW) in the tested run. Heat: 304 mW, about 40 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Ccl | 10 nF | Catches the energy of the stray field of the transformer at each switching-off, so that the voltage on the MOSFET stays limited. | Rating: 160 V voltage, 61 % used (96.9 V); 500 mA ripple current, 20 % used (98.5 mA) in the tested run. |
| T1 | HF transformer, 2 windings (custom wound) | Changes the voltage and isolates the output from the input. Because it works at high frequency it can be small. | Heat: 141 mW, about 34 °C (allowed: 150 °C). Some values behind this are assumed, so it is only a first idea. |
| D2 | SB3H100 | Carries the current to the output while the switch is off or the transformer changes its direction. A Schottky type is used, because it loses little voltage and has no charge to clear away when the MOSFET turns on again. | Rating: 100 V reverse voltage, 34 % used (33.8 V) in the tested run. Heat: 786 mW, about 72 °C (allowed: 150 °C). Some values behind this are assumed, so it is only a first idea. |
| RsD2 | 47 Ω | Damps the ringing of the wire at each switching edge, together with CsD2. A smaller value would let it ring on, a larger one would cut CsD2 off. Together they react in 47 ns, much shorter than one switching period. | Rating: 500 mW power, 5 % used (24.3 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| CsD2 | 1 nF | Takes the ringing of the wire at each switching edge into RsD2, where it ends as a little heat. It is charged and emptied at each edge, so a larger value would only make more heat. | Rating: 100 V voltage, 28 % used (27.6 V); 500 mA ripple current, 5 % used (23.2 mA) in the tested run. |
| Cout | 470 µF | Steadies the output voltage between two switching periods and when the load changes. | Rating: 2 A ripple current, 70 % used (1.4 A); 25 V voltage, 52 % used (13 V) in the tested run. |
| Load | 12 Ω | The load that uses the output: 12 Ω. | Rating: 25 W power, 48 % used (12 W) in the tested run. Heat: 12 W, about 73 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Rled | 4.7 kΩ | Gives the light diode of the optocoupler its current from the output. Its value also sets how strongly the regulator reacts. | Rating: 250 mW power, 3 % used (6.44 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rbias | 1 kΩ | Gives the reference part the small current it needs to work, also when the optocoupler is nearly dark. | Rating: 250 mW power, under 1 % used (926 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| U4 | PC817 | Brings the control signal across the isolation gap with light, so that both sides stay apart. | - |
| U5 | TL431 | Compares the output with its own precise 2.5 V and corrects it through the optocoupler. That keeps the output steady. | - |
| Rtop | 38.1 kΩ | Upper half of a voltage divider with Rbot. It divides the voltage by 4.81, so that the part that measures it gets only a few volts. The large value wastes little: 20.8 µA per volt. | Rating: 250 mW power, under 1 % used (2.37 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rbot | 10 kΩ | Lower half of the voltage divider with Rtop. The two values together set the ratio: the voltage is divided by 4.81. | Rating: 250 mW power, under 1 % used (616 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rz | 10 kΩ | Together with its capacitor it sets how quickly the output is corrected. It keeps the regulator calm. | Rating: 250 mW power, under 1 % used (349 nW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Cz | 47 nF | Together with Rz it sets how quickly the output is corrected. A larger value makes the regulator calmer and slower. | Rating: 50 V voltage, 6 % used (3.11 V) in the tested run. |
| Rpu | 4.7 kΩ | Pulls the signal up to the supply when nothing pulls it down, so that the level is always defined. | Rating: 250 mW power, under 1 % used (210 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rf | 1 kΩ | Smooths the measured signal together with Cf: they let changes slower than about 16 kHz through and weaken the 50 kHz of the switching to about 30 %. | Rating: 250 mW power, under 1 % used (179 nW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Cf | 10 nF | Smooths the measured signal together with Rf: they let changes slower than about 16 kHz through and weaken the 50 kHz of the switching to about 30 %. | Rating: 16 V voltage, 21 % used (3.3 V) in the tested run. |
| Riso | 1 GΩ | Only for the calculation: 1 GΩ ties the isolated side to a fixed point. In a real device this is the insulation itself. | Rating: 250 mW power, under 1 % used (5.46e-27 W) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Cy | 1 µF | Connects the two isolated sides for noise only, so that it does not have to travel along the cables. | Rating: 100 V voltage, under 1 % used (3.05 nV) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Cpe | 470 nF | Gives the noise that reaches the metal case over the winding and the heat sinks a short way back, so it does not travel along the cables. 470 nF is allowed here because the circuit runs on a safe low voltage. On the mains such a capacitor must stay very small. | - |
| Rpe | 1 MΩ | Keeps the metal case (net pe) from charging up. 1 MΩ is far too large to carry any useful current, so it changes nothing else. | - |

## Parts
38 parts: DC supply; LM7812; TLV1117-33; LM5109B gate driver; IRF640N; MUR120; HF transformer, 2 windings (custom wound); SB3H100; PC817; TL431; 13 resistors, 13 capacitors, 1 inductor; NUCLEO-F401RE.

## The program
Written in C. From its first lines:

```
Flyback 24 V -> 12 V, 1 A, isolated, on a NUCLEO-F401RE (STM32F401RE, 16 MHz HSI clock after reset).
TIM1 CH1 on PA8 (D7) -> LM5109B LI (low side), 50 kHz. PA0 (A0) <- PC817 collector.
The output is measured on the isolated side by a TL431 and sent across with a PC817 optocoupler. The more the output
rises, the more the opto pulls PA0 down, and the shorter the pulses. This is what the COMP pin of a PWM controller does.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
