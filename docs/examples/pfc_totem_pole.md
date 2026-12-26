# Totem-pole PFC

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-26.

## What it is
Bridgeless totem-pole PFC: fast leg and slow leg of IRLZ44N, each through an LM5109B with bootstrap; INA240A1 on a 10 mohm shunt in the line; 18 V RMS in, 32 V 13 W out. The mains comes in through a noise filter: a 47 µH coil in the live wire between two film capacitors of 4.7 µF (class X2 for mains). Cpe from ground to the metal case (net pe) gives the noise of the switching wires a short way back. This is allowed because a safety transformer makes the low voltage.

## How to use it
1. In the Studio choose **File > Examples > Mains, rectifiers and inverters > Totem-pole PFC**. An AI assistant uses `get_example` with the key `pfc_totem_pole`.
2. Press **Run** and confirm that you trust the program. It simulates 40 ms and can take up to about 340 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Output voltage (Cout, pin P): 30.4 V (28.6 to 31.7)
- Voltage at L1, pin N: 14.1 V (-0.643 to 31.8)
- Voltage at Mains, pin N: 30.3 V (0.0106 to 31.7)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Switching frequency:** 20 kHz, so one period takes 50 µs. A higher frequency would allow a smaller L1 and smaller capacitors, but the switches lose power at every edge. A lower one would need larger parts.
- **Noise filter:** Cx1, Lfilt, Cx2, Cpe keep the switching noise off the supply cable. Calculated result: 45 dB below the limit for homes (CISPR 32 class B). The wires of your real layout change this, so it is only a first idea.
- **Heat:** The hottest part for its limit is Load: about 69 °C, allowed are 155 °C, without a heat sink. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the ripple current of Craw: 436 mA of 500 mA, 87 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 40 ms, in steps of at most 2 µs: at least 25 points in every switching period, and the edges are calculated finer. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Mains | - | The input: 18 V, 50 Hz. This low voltage comes from a safety transformer, so the circuit can be tried without touching mains voltage. | - |
| Cx1, Cx2 | 4.7 µF | Part of the noise filter at the input: it short-circuits the noise between the wires. | Rating: 100 V voltage, 26 % used (26.1 V); 3 A ripple current, 15 % used (449 mA) in the tested run. |
| Lfilt | 47 µH | Coil of the noise filter at the input. It holds the switching noise back and lets the supply current through. With Cx1 (4.7 µF) it works above about 11 kHz, the circuit switches at 20 kHz. | Rating: 15 A peak current, 26 % used (3.95 A) in the tested run. |
| Cpe | 1 µF | Gives the noise that reaches the metal case over the winding and the heat sinks a short way back, so it does not travel along the cables. 1 µF is allowed here because the circuit runs on a safe low voltage. On the mains such a capacitor must stay very small. | - |
| Rpe | 1 MΩ | Keeps the metal case (net pe) from charging up. 1 MΩ is far too large to carry any useful current, so it changes nothing else. | - |
| Rline | 200 mΩ | Stands for the resistance of the wires and the source (200 mΩ). Without it the simulation would show currents that are too good to be true. | Rating: 5 W power, 4 % used (178 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. Heat: 178 mW, about 29 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Rshunt | 10 mΩ | Measures the current: every ampere gives 10 mV. Sense makes that large enough for the controller. The value is small so that little is lost: 7.6 mW in the tested run. | Rating: 1 W power, under 1 % used (7.6 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Sense | INA240A1 current-sense amplifier | Makes the small voltage of the current shunt 20 times larger, so that the controller can read it. This type also ignores the fast jumps of a switched wire. | - |
| Rfi | 1 kΩ | Smooths the measured signal together with Cfi: they let changes slower than about 160 kHz through and stop only short spikes, so the measurement is hardly delayed. | Rating: 250 mW power, under 1 % used (6.14 nW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Cfi | 1 nF | Smooths the measured signal together with Rfi: they let changes slower than about 160 kHz through and stop only short spikes, so the measurement is hardly delayed. | Rating: 16 V voltage, 12 % used (1.93 V) in the tested run. |
| Cvs | 100 nF | Sits right at the supply pin of the amplifier and covers its short current needs. 100 nF is the usual value for a chip that takes little current. | Rating: 16 V voltage, 21 % used (3.3 V) in the tested run. |
| L1 | 1 mH | Smooths the mains current, so that it can follow the shape of the mains voltage. 1 mH at 20 kHz keeps the current ripple moderate: half the value would double the ripple, twice the value would need a larger coil. | Rating: 3 A peak current, 50 % used (1.5 A) in the tested run. |
| DriverF, DriverS | - | Makes strong gate signals from the weak signal of the controller. A controller pin gives 3.3 V or 5 V and a few milliamperes. The gates need about 12 V and a short, strong current. | - |
| RbootF, RbootS | 2.2 Ω | Limits the current that refills the bootstrap capacitor at each period, so that the supply of the driver does not dip. | Rating: 250 mW power, under 1 % used (87.4 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| BootDF, BootDS | STPS1H100 | Refills the bootstrap capacitor while the output wire is low, and blocks when the upper switch lifts that wire. It has to be fast and to hold the full voltage of the power stage. | Rating: 100 V reverse voltage, 32 % used (32.1 V) in the tested run. |
| BootCF, BootCS | 1 µF | Holds the voltage for the gate of the upper switch, whose source moves up and down. 1 µF is many times the charge one gate needs, so the voltage hardly falls until it is refilled in the next period. | Rating: 25 V voltage, 47 % used (11.8 V); 1 A ripple current, 2 % used (18.4 mA) in the tested run. |
| Rg1F, Rg2F, Rg1S, Rg2S | 4.7 Ω | Sets how fast Q1F switches on. A small value (4.7 Ω) keeps the switching loss low and still damps the ringing of the gate. | Rating: 250 mW power, under 1 % used (2.12 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Q1F, Q1S | - | Upper switch: it connects the output wire to the plus side. Its on-resistance of 22 mΩ keeps the loss while it is on small. | Rating: 16 V gate voltage, 74 % used (11.8 V); 55 V voltage, 59 % used (32.5 V) in the tested run. |
| Q2F, Q2S | - | Lower switch: it connects the output wire to the minus side. Its on-resistance of 22 mΩ keeps the loss while it is on small. | Rating: 16 V gate voltage, 75 % used (12 V); 55 V voltage, 59 % used (32.4 V) in the tested run. |
| RsnF, RsnS | 4.7 Ω | Damps the ringing of the wire at each switching edge, together with CsnF. A smaller value would let it ring on, a larger one would cut CsnF off. Together they react in 4.7 ns, much shorter than one switching period. | Rating: 1 W power, under 1 % used (4.45 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| CsnF, CsnS | 1 nF | Takes the ringing of the wire at each switching edge into RsnF, where it ends as a little heat. It is charged and emptied at each edge, so a larger value would only make more heat. | Rating: 50 V voltage, 67 % used (33.5 V); 500 mA ripple current, 8 % used (38.3 mA) in the tested run. |
| Cout | 1 mF | Steadies the output voltage between two switching periods and when the load changes. | Rating: 2 A ripple current, 55 % used (1.1 A); 63 V voltage, 50 % used (31.8 V) in the tested run. |
| Load | 80 Ω | The load that uses the output: 80 Ω. | Rating: 25 W power, 44 % used (11.1 W) in the tested run. Heat: 11.1 W, about 69 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Rv1L, Rv1N, Rv1O | 100 kΩ | Upper half of a voltage divider with Rv2L. It divides the voltage by 11, so that the part that measures it gets only a few volts. The large value wastes little: 9.09 µA per volt. | Rating: 250 mW power, 3 % used (7.35 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rv2L, Rv2N, Rv2O | 10 kΩ | Lower half of the voltage divider with Rv1L. The two values together set the ratio: the voltage is divided by 11. | Rating: 250 mW power, under 1 % used (243 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RvfL, RvfN, RvfO | 1 kΩ | Smooths the measured signal together with CvfL: they let changes slower than about 16 kHz through and weaken the 20 kHz of the switching to about 62 %. | Rating: 250 mW power, under 1 % used (50.9 nW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| CvfL, CvfN, CvfO | 1 nF | Smooths the measured signal together with RvfL: they let changes slower than about 16 kHz through and weaken the 20 kHz of the switching to about 62 %. | Rating: 16 V voltage, 18 % used (2.86 V) in the tested run. |
| Drail1 | 1N4007 | Rectifies a little mains power for the control electronics. | - |
| Craw | 470 µF | Smooths the rectified mains between two peaks, so that the small regulator always has enough input voltage. | Rating: 500 mA ripple current, 87 % used (436 mA); 50 V voltage, 65 % used (32.6 V) in the tested run. There is little reserve: a stronger part would last longer. |
| U2 | LM7812 | Makes 12 V for the gate drivers from the input. MOSFETs of this kind are fully on at about 10 V, and their gates break above 16 V to 20 V, so 12 V is a good middle. | Heat: 335 mW, about 42 °C (allowed: 125 °C). |
| C12 | 1 µF | Smooths the output of the small supply and keeps its regulator stable. 1 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 48 % used (12 V); 500 mA ripple current, 2 % used (8.33 mA) in the tested run. |
| U3 | TLV1117-33 | Makes the 3.3 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 70.6 mW, about 32 °C (allowed: 125 °C). |
| C5 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 10 V voltage, 33 % used (3.3 V) in the tested run. |
| U1 | NUCLEO-F401RE | Runs the control program and drives DriverF, DriverS. A ready board is used, because it can be bought and programmed as it is. | - |

## Parts
54 parts: IRLZ44N MOSFET × 4; LM5109B gate driver × 2; STPS1H100 × 2; AC power source; INA240A1 current-sense amplifier; 1N4007; LM7812; TLV1117-33; 22 resistors, 16 capacitors, 2 inductors; NUCLEO-F401RE.

## The program
Written in C. From its first lines:

```
Totem-pole PFC, 18 V RMS -> 32 V, on a NUCLEO-F401RE (STM32F401RE, 16 MHz).
Fast leg: TIM1 CH1 on PA8 (D7) -> LM5109B HI (upper switch), CH1N on PA7 (D11) -> LI (lower switch), 20 kHz, 250 ns dead time.
Slow leg: PA10 (D2) -> second LM5109B HI, PB5 (D4) -> LI, switched at each zero crossing of the line.
TIM2 interrupts every 50 us: line wire L (PA0, A0), line wire N (PB0, A3), output (PA1, A1), inductor current from the
INA240A1 (PA4, A2: 1.65 V at zero, 0.2 V per A).
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
