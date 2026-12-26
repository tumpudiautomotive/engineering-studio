# Three-phase inverter in overmodulation

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-26.

## What it is
Three-phase two-level inverter, 24 V bus, three LM5109B half bridges with six IRLZ44N, 10 ohm star load, driven in overmodulation (1.2 x the linear limit) by an STM32F4 Discovery. The supply comes in through a noise filter (Cfilt, Lfilt, Chf). The capacitor Cpe from ground to the metal case (net pe) gives the noise from the motor winding a short way back; Rpe keeps the case from charging up.

## How to use it
1. In the Studio choose **File > Examples > Mains, rectifiers and inverters > Three-phase inverter in overmodulation**. An AI assistant uses `get_example` with the key `overmod_switching`.
2. Press **Run** and confirm that you trust the program. It simulates 40 ms and can take up to about 230 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at LoadA, pin P: 1.95 V (0.0215 to 24)
- Voltage at LoadA, pin N: 11.3 V (7.99 to 16)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Switching frequency:** 10 kHz, so one period takes 100 µs.
- **Noise filter:** Cfilt, Lfilt, Chf, Cpe keep the switching noise off the supply cable. Calculated result: 57 dB below the limit for homes (CISPR 32 class B). The wires of your real layout change this, so it is only a first idea.
- **Heat:** The hottest part for its limit is LoadC: about 76 °C, allowed are 155 °C, without a heat sink. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the gate voltage of Q2A: 12 V of 16 V, 75 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 40 ms, in steps of at most 2 µs: at least 50 points in every switching period, and the edges are calculated finer. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Supply | - | The input supply of the whole circuit: 24 V. Everything else, also the controller, gets its power from here. | - |
| Cfilt | 10 µF | Part of the noise filter at the input: it keeps the noise of the switching away from the supply cable. With Lfilt (10 µH) it blocks everything well above 16 kHz. | Rating: 50 V voltage, 48 % used (24 V) in the tested run. |
| Lfilt | 10 µH | Coil of the noise filter at the input. It holds the switching noise back and lets the supply current through. With Cfilt (10 µF) it works above about 16 kHz, the circuit switches at 10 kHz. | Rating: 20 A peak current, 8 % used (1.62 A) in the tested run. |
| Chf | 10 µF | Takes the fast part of the switching current. A small ceramic capacitor does that much better than the large Cin, whose inner resistance is higher. | Rating: 50 V voltage, 48 % used (24 V); 3 A ripple current, 5 % used (146 mA) in the tested run. |
| Cpe | 1 µF | Gives the noise that reaches the metal case over the winding and the heat sinks a short way back, so it does not travel along the cables. 1 µF is allowed here because the circuit runs on a safe low voltage. On the mains such a capacitor must stay very small. | - |
| Rpe | 1 MΩ | Keeps the metal case (net pe) from charging up. 1 MΩ is far too large to carry any useful current, so it changes nothing else. | - |
| Cin | 1 mF | Delivers the current pulses of the switches, so that the supply sees an almost steady current. | Rating: 35 V voltage, 69 % used (24 V); 3 A ripple current, 1 % used (32.6 mA) in the tested run. |
| U2 | LM7812 | Makes 12 V for the gate drivers from the input. MOSFETs of this kind are fully on at about 10 V, and their gates break above 16 V to 20 V, so 12 V is a good middle. | Heat: 261 mW, about 38 °C (allowed: 125 °C). |
| C12in | 330 nF | Sits at the input of the 12 V regulator. Its maker asks for about 330 nF there, so that the regulator does not swing. | Rating: 50 V voltage, 48 % used (24 V); 500 mA ripple current, 4 % used (19.1 mA) in the tested run. |
| C12 | 1 µF | Smooths the output of the small supply and keeps its regulator stable. 1 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 48 % used (12 V); 500 mA ripple current, 1 % used (6.46 mA) in the tested run. |
| U3 | TLV1117-33 | Makes the 3.3 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 60 mW, about 31 °C (allowed: 125 °C). |
| C33 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 10 V voltage, 33 % used (3.3 V) in the tested run. |
| DriverA, DriverB, DriverC | - | Makes strong gate signals from the weak signal of the controller. A controller pin gives 3.3 V or 5 V and a few milliamperes. The gates need about 12 V and a short, strong current. | - |
| RbootA, RbootB, RbootC | 2.2 Ω | Limits the current that refills the bootstrap capacitor at each period, so that the supply of the driver does not dip. | Rating: 250 mW power, under 1 % used (12.9 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| BootDA, BootDB, BootDC | STPS1H100 | Refills the bootstrap capacitor while the output wire is low, and blocks when the upper switch lifts that wire. It has to be fast and to hold the full voltage of the power stage. | Rating: 100 V reverse voltage, 23 % used (23.5 V) in the tested run. |
| BootCA, BootCB, BootCC | 1 µF | Holds the voltage for the gate of the upper switch, whose source moves up and down. 1 µF is many times the charge one gate needs, so the voltage hardly falls until it is refilled in the next period. | Rating: 25 V voltage, 46 % used (11.5 V); 1 A ripple current, under 1 % used (7.65 mA) in the tested run. |
| Rg1A, Rg2A, Rg1B, Rg2B, Rg1C, Rg2C | 4.7 Ω | Sets how fast Q1A switches on. A small value (4.7 Ω) keeps the switching loss low and still damps the ringing of the gate. | Rating: 250 mW power, under 1 % used (343 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Q1A, Q1B, Q1C | - | Upper switch: it connects the output wire to the plus side. Its on-resistance of 22 mΩ keeps the loss while it is on small. | Rating: 16 V gate voltage, 72 % used (11.5 V); 55 V voltage, 44 % used (24 V) in the tested run. |
| Q2A, Q2B, Q2C | - | Lower switch: it connects the output wire to the minus side. Its on-resistance of 22 mΩ keeps the loss while it is on small. | Rating: 16 V gate voltage, 75 % used (12 V); 55 V voltage, 44 % used (24 V) in the tested run. |
| RsnA, RsnB, RsnC | 4.7 Ω | Damps the ringing of the wire at each switching edge, together with CsnA. A smaller value would let it ring on, a larger one would cut CsnA off. Together they react in 4.7 ns, much shorter than one switching period. | Rating: 1 W power, under 1 % used (410 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| CsnA, CsnB, CsnC | 1 nF | Takes the ringing of the wire at each switching edge into RsnA, where it ends as a little heat. It is charged and emptied at each edge, so a larger value would only make more heat. | Rating: 50 V voltage, 48 % used (24.1 V); 500 mA ripple current, 2 % used (9.37 mA) in the tested run. |
| LoadA, LoadB, LoadC | 10 Ω | The load that uses the output: 10 Ω. | Rating: 25 W power, 51 % used (12.7 W) in the tested run. Heat: 12.7 W, about 76 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| U1 | STM32F4DISCOVERY | Runs the control program and drives DriverA, DriverB, DriverC. A ready board is used, because it can be bought and programmed as it is. | - |

## Parts
46 parts: IRLZ44N MOSFET × 6; LM5109B gate driver × 3; STPS1H100 × 3; DC supply; LM7812; TLV1117-33; 16 resistors, 13 capacitors, 1 inductor; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Three-phase inverter in overmodulation, 24 V bus, 50 Hz, on a STM32F4DISCOVERY (16 MHz).
TIM1 10 kHz: CH1 PA8 / CH1N PA7 -> leg A HI / LI, CH2 PA9 / CH2N PB0 -> leg B, CH3 PA10 / CH3N PB1 -> leg C.
One timer makes all six signals and puts the dead time in by itself, so the two switches of a leg are never on together.
Dead time 250 ns. TIM2 interrupts every 100 us and sets the duties: space-vector modulation (min-max injection) at
1.2 x the largest linear amplitude, so the peaks are clipped: the output has more fundamental and some 5th and 7th harmonics.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
