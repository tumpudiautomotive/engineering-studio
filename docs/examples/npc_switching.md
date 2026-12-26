# Three-level (NPC) inverter leg

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-26.

## What it is
One leg of a three-level (NPC) inverter: a 24 V bus split by two 2200 uF capacitors, four IRF540N with UCC5390SC isolated drivers and UCC14141-Q1 isolated supplies, two MUR460 clamp diodes, and a 10 ohm load to the middle point. A NUCLEO-F401RE makes a 50 Hz sine wave from three voltage levels at 1 kHz and keeps the middle point balanced. The capacitor Cpe from ground to the metal case (net pe) gives the noise of the fast wires a short way back; Rpe keeps the case from charging up.

## How to use it
1. In the Studio choose **File > Examples > Mains, rectifiers and inverters > Three-level (NPC) inverter leg**. An AI assistant uses `get_example` with the key `npc_switching`.
2. Press **Run** and confirm that you trust the program. It simulates 24 ms and can take up to about 90 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at LoadA, pin P: 5.15 V (0.0891 to 23.9)
- Voltage at Cup, pin N: 12 V (11.7 to 12.6)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Switching frequency:** 1 kHz, so one period takes 1 ms.
- **Noise filter:** Cpe keep the switching noise off the supply cable. Calculated result: 14 dB below the limit for homes (CISPR 32 class B). The wires of your real layout change this, so it is only a first idea.
- **Heat:** The hottest part for its limit is U2: about 104 °C, allowed are 125 °C, with the heat sink chosen under Cooling. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the voltage of Cin: 24 V of 35 V, 69 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 24 ms, in steps of at most 5 µs: at least 200 points in every switching period, and the edges are calculated finer. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Supply | - | The input supply of the whole circuit: 24 V. Everything else, also the controller, gets its power from here. | - |
| Cpe | 1 µF | Gives the noise that reaches the metal case over the winding and the heat sinks a short way back, so it does not travel along the cables. 1 µF is allowed here because the circuit runs on a safe low voltage. On the mains such a capacitor must stay very small. | - |
| Rpe | 1 MΩ | Keeps the metal case (net pe) from charging up. 1 MΩ is far too large to carry any useful current, so it changes nothing else. | - |
| Cin | 100 µF | Delivers the current pulses of the switches, so that the supply sees an almost steady current. | Rating: 35 V voltage, 69 % used (24 V) in the tested run. |
| U2 | LM7812 | Makes 12 V for the control side from the input. | Heat: 2.64 W, about 104 °C, with the heat sink chosen under Cooling (allowed: 125 °C). Some values behind this are assumed, so it is only a first idea. |
| C12in | 330 nF | Sits at the input of the 12 V regulator. Its maker asks for about 330 nF there, so that the regulator does not swing. | Rating: 50 V voltage, 48 % used (24 V) in the tested run. |
| C12 | 1 µF | Smooths the output of the small supply and keeps its regulator stable. 1 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 48 % used (12 V) in the tested run. |
| U3 | TLV1117-33 | Makes the 3.3 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 131 mW, about 37 °C (allowed: 125 °C). |
| C33 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 10 V voltage, 33 % used (3.3 V) in the tested run. |
| Cup, Clo | 2.2 mF | Half of the bus. The two halves make the middle voltage that this circuit needs. | Rating: 35 V voltage, 38 % used (13.4 V); 3 A ripple current, 11 % used (329 mA) in the tested run. |
| IsoL, IsoA1, IsoA2, IsoA3 | UCC14141-Q1 | Makes an isolated supply for one gate driver, because the switch it feeds sits on a wire that moves with the mains. | - |
| CviL, CviA1, CviA2, CviA3 | 10 µF | Feeds the isolated gate supply, which takes its current in pulses. | Rating: 25 V voltage, 48 % used (12 V) in the tested run. |
| RpgL, RpgA1, RpgA2, RpgA3 | 10 kΩ | Holds the "power good" wire high until the isolated supply pulls it down. | Rating: 250 mW power, under 1 % used (1.07 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RfaL, RfaA1, RfaA2, RfaA3 | 69.8 kΩ | Sets the output voltage of the isolated gate supply together with its partner: the supply compares their middle with 2.5 V. | Rating: 250 mW power, 2 % used (4.42 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RfbL, RfbA1, RfbA2, RfbA3 | 10 kΩ | Sets the output voltage of the isolated gate supply together with its partner: the supply compares their middle with 2.5 V. | Rating: 250 mW power, under 1 % used (633 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RfcL, RfdL, RfcA1, RfdA1, RfcA2, RfdA2 and more | 10 kΩ | Sets the negative side of the isolated gate supply (its middle is compared with 2.5 V). A small negative gate voltage keeps the switch safely off. | Rating: 250 mW power, under 1 % used (628 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RlimL, RlimA1, RlimA2, RlimA3 | 1 kΩ | Lets the isolated supply balance its plus and minus side. | Rating: 250 mW power, under 1 % used (739 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| CposL, CposA1, CposA2, CposA3 | 10 µF | Holds the positive gate voltage. The gate is filled from this capacitor. | Rating: 25 V voltage, 60 % used (15.1 V); 500 mA ripple current, 2 % used (7.8 mA) in the tested run. |
| CnegL, CnegA1, CnegA2, CnegA3 | 33 µF | Holds the negative gate voltage, which keeps the switch safely off. | Rating: 16 V voltage, 31 % used (5.03 V); 500 mA ripple current, 2 % used (11.4 mA) in the tested run. |
| DrvA1, DrvA2, DrvA3, DrvA4 | UCC5390SC | Drives a switch across an isolation gap. The controller stays on the safe side although the switch sits at mains or bus voltage. | - |
| Cd1A1, Cd1A2, Cd1A3, Cd1A4 | 100 nF | Covers the short current needs of the driver on the controller side. | Rating: 16 V voltage, 21 % used (3.3 V) in the tested run. |
| Cd2A1, Cd2A2, Cd2A3, Cd2A4 | 1 µF | Sits right at the gate driver and delivers the short gate current. | Rating: 50 V voltage, 40 % used (20.1 V) in the tested run. |
| RonA10, RonA20, RonA30, RonA40 | 10 Ω | Sets how fast the switch turns on. 10 Ω keeps the edge from ringing. | Rating: 250 mW power, under 1 % used (237 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RoffA10, RoffA20, RoffA30, RoffA40 | 4.7 Ω | Sets how fast the switch turns off. It is smaller than the resistor for switching on, so the switch is off before the next one turns on. | Rating: 250 mW power, under 1 % used (221 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RgsA10, RgsA20, RgsA30, RgsA40 | 10 kΩ | Keeps the switch off while nothing drives its gate, for example during the start. 10 kΩ is small enough to hold the gate and large enough not to load the driver. | Rating: 250 mW power, 9 % used (22.2 mW) in the tested run. |
| QA1, QA2, QA3, QA4 | IRF540N | One of the switches of the power stage. | Rating: 100 V voltage, 15 % used (14.6 V) in the tested run. |
| DcuA, DclA | MUR460 | Holds the switch that is off at half of the bus voltage. That is what makes the third voltage level possible. | - |
| LoadA | 10 Ω | The load that uses the output: 10 Ω. | Rating: 25 W power, 32 % used (7.92 W) in the tested run. Heat: 7.92 W, about 57 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Rv1B, Rv1M | 90 kΩ | Upper half of a voltage divider with Rv2B. It divides the voltage by 10, so that the part that measures it gets only a few volts. The large value wastes little: 10 µA per volt. | Rating: 250 mW power, 2 % used (5.18 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rv2B, Rv2M | 10 kΩ | Lower half of the voltage divider with Rv1B. The two values together set the ratio: the voltage is divided by 10. | Rating: 250 mW power, under 1 % used (576 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RvfB, RvfM | 1 kΩ | Smooths the measured signal together with CvfB: they let changes slower than about 1.6 kHz through and stop only short spikes, so the measurement is hardly delayed. | Rating: 250 mW power, under 1 % used (2.3e-14 W) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| CvfB, CvfM | 10 nF | Smooths the measured signal together with RvfB: they let changes slower than about 1.6 kHz through and stop only short spikes, so the measurement is hardly delayed. | Rating: 16 V voltage, 15 % used (2.4 V) in the tested run. |
| U1 | NUCLEO-F401RE | Runs the control program and drives DrvA1, DrvA2, DrvA3, DrvA4. A ready board is used, because it can be bought and programmed as it is. | - |

## Parts
91 parts: UCC14141-Q1 × 4; UCC5390SC × 4; IRF540N × 4; MUR460 × 2; DC supply; LM7812; TLV1117-33; 44 resistors, 29 capacitors; NUCLEO-F401RE.

## The program
Written in C. From its first lines:

```
One leg of a three-level NPC inverter (single-phase, load to the middle point), 24 V bus split by two capacitors, 50 Hz sine PWM at 1 kHz, on a NUCLEO-F401RE.
Each leg has four switches Q1..Q4 (from + to -) and two clamp diodes to the middle point. Positive half: Q2 on, Q1 pulses,
Q3 is its complement. Negative half: Q3 on, Q4 pulses, Q2 is its complement. Every switch has its own UCC5390SC isolated driver.
Timers count at 1 MHz (1000 ticks a period). TIM1 and TIM4 (PWM1) drive Q1 and Q4; TIM2 and TIM3 (PWM2) drive the complements
Q3 and Q2 and run 2 us ahead, so every complement turns on 2 us after its partner turns off and off 2 us before it turns on.
leg A: Q1 TIM1 CH1 PA8 (D7)   Q3 TIM2 CH1 PA0 (A0)   Q4 TIM1 CH2 PA9 (D8)   Q2 TIM2 CH2 PA1 (A1)
leg B: Q1 TIM1 CH3 PA10 (D2)  Q3 TIM2 CH3 PA2 (D1)   Q4 TIM4 CH1 PB6 (D10)  Q2 TIM2 CH4 PA3 (D0)
leg C: Q1 TIM4 CH3 PB8 (D15)  Q3 TIM3 CH1 PA6 (D12)  Q4 TIM4 CH4 PB9 (D14)  Q2 TIM3 CH2 PA7 (D11)
(D0 and D1 are also the ST-LINK serial port: open SB13/SB14 on a real board.)
Feedback: the bus on PA4 (A2) and the middle point on PC1 (A4), both through 10:1 dividers. A small common offset added to all
three references moves charge between the two capacitors and keeps the middle point at half the bus.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
