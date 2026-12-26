# Vienna rectifier, three-phase

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-26.

## What it is
Three-phase Vienna rectifier: draws sine-wave currents from the mains with only three switched points, and makes a DC bus split into two halves. The control runs at 10 kHz and the switching at 5 kHz. The two bus capacitors start at 20 V each, as when the rectifier is already running, so the run stays short. The mains comes in through a noise filter: a 47 µH coil in each wire between two film capacitors of 4.7 µF (class X2 for mains). Cpe from ground to the metal case (net pe) gives the noise of the switching wires a short way back. This is allowed because a safety transformer makes the low voltage.

## How to use it
1. In the Studio choose **File > Examples > Mains, rectifiers and inverters > Vienna rectifier, three-phase**. An AI assistant uses `get_example` with the key `rectifier_vienna`.
2. Press **Run** and confirm that you trust the program. It simulates 25 ms and can take up to about 350 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at Cup, pin P: 41.3 V (37.1 to 43.1)
- Voltage at Cup, pin N: 20.2 V (18.1 to 21.4)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Noise filter:** Cx1A, LfiltA, Cx2A, Cx1B, LfiltB, Cx2B, Cx1C and more keep the switching noise off the supply cable. Calculated result: 23 dB below the limit for homes (CISPR 32 class B). The wires of your real layout change this, so it is only a first idea.
- **Heat:** The hottest part for its limit is DdnA: about 129 °C, allowed are 175 °C, without a heat sink. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the power of Load: 34.7 W of 50 W, 69 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 25 ms, in steps of at most 5 µs. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Mains | - | The input: 10 V, 50 Hz, three phases. This low voltage comes from a safety transformer, so the circuit can be tried without touching mains voltage. | - |
| Cx1A, Cx2A, Cx1B, Cx2B, Cx1C, Cx2C | 4.7 µF | Part of the noise filter at the input: it short-circuits the noise between the wires. | Rating: 100 V voltage, 20 % used (20.2 V); 3 A ripple current, 8 % used (231 mA) in the tested run. |
| LfiltA, LfiltB, LfiltC | 47 µH | Coil of the noise filter at the input. It holds the switching noise back and lets the supply current through. With Cx1A (4.7 µF) it works above about 11 kHz. | Rating: 15 A peak current, 63 % used (9.42 A) in the tested run. |
| Cpe | 1 µF | Gives the noise that reaches the metal case over the winding and the heat sinks a short way back, so it does not travel along the cables. 1 µF is allowed here because the circuit runs on a safe low voltage. On the mains such a capacitor must stay very small. | - |
| Rpe | 1 MΩ | Keeps the metal case (net pe) from charging up. 1 MΩ is far too large to carry any useful current, so it changes nothing else. | - |
| RlineA, RlineB, RlineC | 200 mΩ | Stands for the resistance of the wires and the source (200 mΩ). Without it the simulation would show currents that are too good to be true. | Rating: 5 W power, 39 % used (1.93 W) in the tested run. Heat: 1.93 W, about 64 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| RshA, RshB | 15 mΩ | Measures the current: every ampere gives 15 mV. SenseA makes that large enough for the controller. The value is small so that little is lost: 134 mW in the tested run. | Rating: 1 W power, 13 % used (134 mW) in the tested run. Heat: 134 mW, about 38 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| LA, LB, LC | 2 mH | Smooths the mains current, so that it can follow the shape of the mains voltage. | Rating: 12 A peak current, 63 % used (7.52 A) in the tested run. |
| DupA, DdnA, DupB, DdnB, DupC, DdnC | MUR460 | Carries the coil current to the upper or lower half of the output while the switch is off. | Heat: 333 mW, about 45 °C (allowed: 175 °C). Some values behind this are assumed, so it is only a first idea. |
| IsoSA, IsoSB, IsoSC | UCC14141-Q1 | Makes an isolated supply for one gate driver, because the switch it feeds sits on a wire that moves with the mains. | - |
| CviSA, CviSB, CviSC | 10 µF | Feeds the isolated gate supply, which takes its current in pulses. | Rating: 25 V voltage, 48 % used (12 V) in the tested run. |
| RpgSA, RpgSB, RpgSC | 10 kΩ | Holds the "power good" wire high until the isolated supply pulls it down. | Rating: 250 mW power, under 1 % used (1.07 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RfaSA, RfaSB, RfaSC | 69.8 kΩ | Sets the output voltage of the isolated gate supply together with its partner: the supply compares their middle with 2.5 V. | Rating: 250 mW power, 2 % used (4.42 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RfbSA, RfbSB, RfbSC | 10 kΩ | Sets the output voltage of the isolated gate supply together with its partner: the supply compares their middle with 2.5 V. | Rating: 250 mW power, under 1 % used (633 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RfcSA, RfdSA, RfcSB, RfdSB, RfcSC, RfdSC | 10 kΩ | Sets the negative side of the isolated gate supply (its middle is compared with 2.5 V). A small negative gate voltage keeps the switch safely off. | Rating: 250 mW power, under 1 % used (628 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RlimSA, RlimSB, RlimSC | 1 kΩ | Lets the isolated supply balance its plus and minus side. | Rating: 250 mW power, under 1 % used (629 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| CposSA, CposSB, CposSC | 10 µF | Holds the positive gate voltage. The gate is filled from this capacitor. | Rating: 25 V voltage, 60 % used (15.1 V); 500 mA ripple current, 5 % used (26.8 mA) in the tested run. |
| CnegSA, CnegSB, CnegSC | 33 µF | Holds the negative gate voltage, which keeps the switch safely off. | Rating: 16 V voltage, 31 % used (5.03 V); 500 mA ripple current, 8 % used (40.7 mA) in the tested run. |
| DrvSA, DrvSB, DrvSC | UCC5390SC | Drives a switch across an isolation gap. The controller stays on the safe side although the switch sits at mains or bus voltage. | - |
| Cd1SA, Cd1SB, Cd1SC | 100 nF | Covers the short current needs of the driver on the controller side. | Rating: 16 V voltage, 21 % used (3.3 V) in the tested run. |
| Cd2SA, Cd2SB, Cd2SC | 1 µF | Sits right at the gate driver and delivers the short gate current. | Rating: 50 V voltage, 40 % used (20.1 V); 500 mA ripple current, 2 % used (9.35 mA) in the tested run. |
| RonSA0, RonSB0, RonSC0 | 10 Ω | Sets how fast the switch turns on. 10 Ω keeps the edge from ringing. | Rating: 250 mW power, 4 % used (9.2 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RoffSA0, RoffSB0, RoffSC0 | 4.7 Ω | Sets how fast the switch turns off. It is smaller than the resistor for switching on, so the switch is off before the next one turns on. | Rating: 250 mW power, 4 % used (9.42 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RgsSA0, RgsSB0, RgsSC0 | 10 kΩ | Keeps the switch off while nothing drives its gate, for example during the start. 10 kΩ is small enough to hold the gate and large enough not to load the driver. | Rating: 250 mW power, 6 % used (14.9 mW) in the tested run. |
| QaA, QbA, QaB, QbB, QaC, QbC | IRF540N | One of the switches of the power stage. | Rating: 100 V voltage, 24 % used (24.5 V) in the tested run. Heat: 148 mW, about 34 °C (allowed: 150 °C). Some values behind this are assumed, so it is only a first idea. |
| SenseA, SenseB | INA240A1 current-sense amplifier | Makes the small voltage of the current shunt 20 times larger, so that the controller can read it. This type also ignores the fast jumps of a switched wire. | - |
| RfiA, RfiB | 1 kΩ | Smooths the measured signal together with CfiA: they let changes slower than about 160 kHz through and stop faster noise. | Rating: 250 mW power, under 1 % used (1.53 nW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| CfiA, CfiB | 1 nF | Smooths the measured signal together with RfiA: they let changes slower than about 160 kHz through and stop faster noise. | Rating: 16 V voltage, 18 % used (2.89 V) in the tested run. |
| RshC | 15 mΩ | Measures the current: every ampere gives 15 mV. The controller or the protection reads it. The value is small so that little is lost: 90.5 mW in the tested run. | Rating: 1 W power, 9 % used (90.5 mW) in the tested run. Heat: 90.5 mW, about 34 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Cvs | 100 nF | Sits right at the supply pin of the amplifier and covers its short current needs. 100 nF is the usual value for a chip that takes little current. | Rating: 16 V voltage, 21 % used (3.3 V) in the tested run. |
| Cup, Clo | 1 mF | Half of the bus. The two halves make the middle voltage that this circuit needs. | Rating: 3 A ripple current, 64 % used (1.91 A); 35 V voltage, 61 % used (21.4 V) in the tested run. |
| Load | 40 Ω | The load that uses the output: 40 Ω. | Rating: 50 W power, 69 % used (34.7 W) in the tested run. Heat: 34.7 W, about 94 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Rv1A, Rv1B, Rv1O, Rv1M | 120 kΩ | Upper half of a voltage divider with Rv2A. It divides the voltage by 13, so that the part that measures it gets only a few volts. The large value wastes little: 7.69 µA per volt. | Rating: 250 mW power, 4 % used (9.85 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rv2A, Rv2B, Rv2O, Rv2M | 10 kΩ | Lower half of the voltage divider with Rv1A. The two values together set the ratio: the voltage is divided by 13. | Rating: 250 mW power, under 1 % used (231 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RvfA, RvfB, RvfO, RvfM | 1 kΩ | Smooths the measured signal together with CvfA: they let changes slower than about 16 kHz through and stop faster noise. | Rating: 250 mW power, under 1 % used (675 nW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| CvfA, CvfB, CvfO, CvfM | 1 nF | Smooths the measured signal together with RvfA: they let changes slower than about 16 kHz through and stop faster noise. | Rating: 16 V voltage, 21 % used (3.31 V) in the tested run. |
| Drail1, Drail2, Drail3 | 1N4007 | Rectifies a little mains power for the control electronics. | Heat: 126 mW, about 38 °C (allowed: 150 °C). Some values behind this are assumed, so it is only a first idea. |
| Craw | 470 µF | Smooths the rectified mains between two peaks, so that the small regulator always has enough input voltage. | Rating: 50 V voltage, 66 % used (33 V); 1 A ripple current, 59 % used (595 mA) in the tested run. |
| U2 | LM7812 | Makes 12 V for the control side from the input. | Heat: 3.17 W, about 81 °C, with the heat sink chosen under Cooling (allowed: 125 °C). Some values behind this are assumed, so it is only a first idea. |
| C12 | 1 µF | Smooths the output of the small supply and keeps its regulator stable. 1 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 48 % used (12 V) in the tested run. |
| U3 | TLV1117-33 | Makes the 3.3 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 133 mW, about 38 °C (allowed: 125 °C). |
| C5 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 10 V voltage, 33 % used (3.3 V) in the tested run. |
| U1 | NUCLEO-F401RE | Runs the control program and drives DrvSA, DrvSB, DrvSC. A ready board is used, because it can be bought and programmed as it is. | - |

## Parts
116 parts: MUR460 × 6; IRF540N × 6; UCC14141-Q1 × 3; UCC5390SC × 3; 1N4007 × 3; INA240A1 current-sense amplifier × 2; Three-phase AC power source; LM7812; TLV1117-33; 49 resistors, 34 capacitors, 6 inductors; NUCLEO-F401RE.

## The program
Written in C. From its first lines:

```
Vienna rectifier, 10 V RMS per phase -> 40 V DC split by two capacitors, unity power factor, on a NUCLEO-F401RE (16 MHz).
Each phase has a two-way switch (two MOSFETs back to back, one UCC5390SC isolated driver) from the phase node to the middle
point: on, the phase node is at the middle; off, the current flows through a diode to + (current positive) or - (negative).
So the switch on-time sets the phase voltage: d = 1 - |v| / (Vdc / 2). PWM 5 kHz on TIM1 CH1 PA8 (D7), CH2 PA9 (D8),
CH3 PA10 (D2). TIM2 at 10 kHz reads line A and line B against the minus rail (PA0 A0, PA1 A1, x13), the bus (PA4 A2, x13),
the middle point (PB0 A3, x13) and the currents of phases A and B from two INA240A1 (PC1 A4, PC0 A5: 1.65 V at zero, 0.3 V
per A). The angle locks to both zero crossings of the A-B voltage; a voltage loop sets the current amplitude, a current loop
per phase sets its voltage, and a small common offset keeps the middle point at half the bus.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
