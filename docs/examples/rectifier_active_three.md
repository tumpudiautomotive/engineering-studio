# Active rectifier, three-phase

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-26.

## What it is
Three-phase active rectifier: 10 V RMS per phase (star point left open), 2 mH line inductors, three LM5109B half bridges with six IRLZ44N, 1000 uF bus, 20 ohm load at 34 V. Two INA240A1 on 15 mohm shunts measure the phase currents; an STM32F4 Discovery runs a voltage loop and three current loops so the currents are sine waves in phase with the voltages. A 4.7 nF capacitor with 680 ohm from each line to the DC minus keeps the open mains side quiet when the switches change over. The mains comes in through a noise filter: a 47 µH coil in each wire between two film capacitors of 4.7 µF (class X2 for mains). Cpe from ground to the metal case (net pe) gives the noise of the switching wires a short way back. This is allowed because a safety transformer makes the low voltage.

## How to use it
1. In the Studio choose **File > Examples > Mains, rectifiers and inverters > Active rectifier, three-phase**. An AI assistant uses `get_example` with the key `rectifier_active_three`.
2. Press **Run** and confirm that you trust the program. It simulates 35 ms and can take up to about 300 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Output voltage (Cout, pin P): 34.1 V (31.6 to 34.4)
- Voltage at LA, pin P: 15.1 V (-17.9 to 35.1)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Switching frequency:** 5.1 kHz, so one period takes 196 µs. A higher frequency would allow a smaller LA and smaller capacitors, but the switches lose power at every edge. A lower one would need larger parts.
- **Noise filter:** Cx1A, LfiltA, Cx2A, Cx1B, LfiltB, Cx2B, Cx1C and more keep the switching noise off the supply cable. Calculated result: 15 dB below the limit for homes (CISPR 32 class B). The wires of your real layout change this, so it is only a first idea.
- **Heat:** The hottest part for its limit is Load: about 80 °C, allowed are 155 °C, without a heat sink. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the gate voltage of Q1C: 12.1 V of 16 V, 75 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 35 ms, in steps of at most 5 µs: at least 39 points in every switching period, and the edges are calculated finer. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Mains | - | The input: 10 V, 50 Hz, three phases. This low voltage comes from a safety transformer, so the circuit can be tried without touching mains voltage. | - |
| Cx1A, Cx2A, Cx1B, Cx2B, Cx1C, Cx2C | 4.7 µF | Part of the noise filter at the input: it short-circuits the noise between the wires. | Rating: 100 V voltage, 19 % used (19.4 V); 3 A ripple current, 13 % used (399 mA) in the tested run. |
| LfiltA, LfiltB, LfiltC | 47 µH | Coil of the noise filter at the input. It holds the switching noise back and lets the supply current through. With Cx1A (4.7 µF) it works above about 11 kHz, the circuit switches at 5.1 kHz. | Rating: 15 A peak current, 55 % used (8.26 A) in the tested run. |
| Cpe | 1 µF | Gives the noise that reaches the metal case over the winding and the heat sinks a short way back, so it does not travel along the cables. 1 µF is allowed here because the circuit runs on a safe low voltage. On the mains such a capacitor must stay very small. | - |
| Rpe | 1 MΩ | Keeps the metal case (net pe) from charging up. 1 MΩ is far too large to carry any useful current, so it changes nothing else. | - |
| RlineA, RlineB, RlineC | 200 mΩ | Stands for the resistance of the wires and the source (200 mΩ). Without it the simulation would show currents that are too good to be true. | Rating: 5 W power, 30 % used (1.5 W) in the tested run. Heat: 1.5 W, about 55 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| LA, LB, LC | 2 mH | Smooths the mains current, so that it can follow the shape of the mains voltage. 2 mH at 5.1 kHz keeps the current ripple moderate: half the value would double the ripple, twice the value would need a larger coil. | Rating: 6 A peak current, 69 % used (4.17 A) in the tested run. |
| DriverA, DriverB, DriverC | - | Makes strong gate signals from the weak signal of the controller. A controller pin gives 3.3 V or 5 V and a few milliamperes. The gates need about 12 V and a short, strong current. | - |
| RbootA, RbootB, RbootC | 2.2 Ω | Limits the current that refills the bootstrap capacitor at each period, so that the supply of the driver does not dip. | Rating: 250 mW power, under 1 % used (33 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| BootDA, BootDB, BootDC | STPS1H100 | Refills the bootstrap capacitor while the output wire is low, and blocks when the upper switch lifts that wire. It has to be fast and to hold the full voltage of the power stage. | Rating: 100 V reverse voltage, 35 % used (34.5 V) in the tested run. |
| BootCA, BootCB, BootCC | 1 µF | Holds the voltage for the gate of the upper switch, whose source moves up and down. 1 µF is many times the charge one gate needs, so the voltage hardly falls until it is refilled in the next period. | Rating: 25 V voltage, 49 % used (12.3 V); 1 A ripple current, 1 % used (10.2 mA) in the tested run. |
| Rg1A, Rg2A, Rg1B, Rg2B, Rg1C, Rg2C | 4.7 Ω | Sets how fast Q1A switches on. A small value (4.7 Ω) keeps the switching loss low and still damps the ringing of the gate. | Rating: 250 mW power, under 1 % used (614 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Q1A, Q1B, Q1C | - | Upper switch: it connects the output wire to the plus side. Its on-resistance of 22 mΩ keeps the loss while it is on small. | Rating: 16 V gate voltage, 75 % used (12.1 V); 55 V voltage, 64 % used (35 V) in the tested run. Heat: 120 mW, about 32 °C (allowed: 175 °C). Some values behind this are assumed, so it is only a first idea. |
| Q2A, Q2B, Q2C | - | Lower switch: it connects the output wire to the minus side. Its on-resistance of 22 mΩ keeps the loss while it is on small. | Rating: 16 V gate voltage, 75 % used (12 V); 55 V voltage, 63 % used (34.8 V) in the tested run. Heat: 92.7 mW, about 31 °C (allowed: 175 °C). Some values behind this are assumed, so it is only a first idea. |
| RsnA, RsnB, RsnC | 4.7 Ω | Damps the ringing of the wire at each switching edge, together with CsnA. A smaller value would let it ring on, a larger one would cut CsnA off. Together they react in 4.7 ns, much shorter than one switching period. | Rating: 1 W power, under 1 % used (1.98 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| CsnA, CsnB, CsnC | 1 nF | Takes the ringing of the wire at each switching edge into RsnA, where it ends as a little heat. It is charged and emptied at each edge, so a larger value would only make more heat. | Rating: 50 V voltage, 70 % used (34.8 V); 500 mA ripple current, 4 % used (20.6 mA) in the tested run. |
| RshA, RshB | 15 mΩ | Measures the current: every ampere gives 15 mV. SenseA makes that large enough for the controller. The value is small so that little is lost: 82.4 mW in the tested run. | Rating: 1 W power, 11 % used (107 mW) in the tested run. Heat: 107 mW, about 36 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| SenseA, SenseB | INA240A1 current-sense amplifier | Makes the small voltage of the current shunt 20 times larger, so that the controller can read it. This type also ignores the fast jumps of a switched wire. | - |
| RfiA, RfiB | 1 kΩ | Smooths the measured signal together with CfiA: they let changes slower than about 160 kHz through and stop only short spikes, so the measurement is hardly delayed. | Rating: 250 mW power, under 1 % used (2.12 nW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| CfiA, CfiB | 1 nF | Smooths the measured signal together with RfiA: they let changes slower than about 160 kHz through and stop only short spikes, so the measurement is hardly delayed. | Rating: 16 V voltage, 17 % used (2.71 V) in the tested run. |
| RshC | 15 mΩ | Measures the current: every ampere gives 15 mV. The controller or the protection reads it. The value is small so that little is lost: 100 mW in the tested run. | Rating: 1 W power, 10 % used (100 mW) in the tested run. Heat: 100 mW, about 35 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Cvs | 100 nF | Sits right at the supply pin of the amplifier and covers its short current needs. 100 nF is the usual value for a chip that takes little current. | Rating: 16 V voltage, 21 % used (3.3 V) in the tested run. |
| Cout | 1 mF | Steadies the output voltage between two switching periods and when the load changes. | Rating: 3 A ripple current, 55 % used (1.65 A); 63 V voltage, 55 % used (34.4 V) in the tested run. |
| Load | 20 Ω | The load that uses the output: 20 Ω. | Rating: 100 W power, 55 % used (55 W) in the tested run. Heat: 55 W, about 80 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Rv1A, Rv1B, Rv1O | 120 kΩ | Upper half of a voltage divider with Rv2A. It divides the voltage by 13, so that the part that measures it gets only a few volts. The large value wastes little: 7.69 µA per volt. | Rating: 250 mW power, 3 % used (7.81 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rv2A, Rv2B, Rv2O | 10 kΩ | Lower half of the voltage divider with Rv1A. The two values together set the ratio: the voltage is divided by 13. | Rating: 250 mW power, under 1 % used (285 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RvfA, RvfB, RvfO | 1 kΩ | Smooths the measured signal together with CvfA: they let changes slower than about 16 kHz through and stop only short spikes, so the measurement is hardly delayed. | Rating: 250 mW power, under 1 % used (1.4 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| CvfA, CvfB, CvfO | 1 nF | Smooths the measured signal together with RvfA: they let changes slower than about 16 kHz through and stop only short spikes, so the measurement is hardly delayed. | Rating: 16 V voltage, 18 % used (2.85 V) in the tested run. |
| Drail1, Drail2, Drail3 | 1N4007 | Rectifies a little mains power for the control electronics. | Heat: 72.6 mW, about 32 °C (allowed: 150 °C). Some values behind this are assumed, so it is only a first idea. |
| Craw | 470 µF | Smooths the rectified mains between two peaks, so that the small regulator always has enough input voltage. | Rating: 50 V voltage, 72 % used (36.2 V); 500 mA ripple current, 44 % used (218 mA) in the tested run. |
| U2 | LM7812 | Makes 12 V for the gate drivers from the input. MOSFETs of this kind are fully on at about 10 V, and their gates break above 16 V to 20 V, so 12 V is a good middle. | Heat: 452 mW, about 48 °C (allowed: 125 °C). |
| C12 | 1 µF | Smooths the output of the small supply and keeps its regulator stable. 1 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 48 % used (12 V); 500 mA ripple current, 2 % used (8.27 mA) in the tested run. |
| U3 | TLV1117-33 | Makes the 3.3 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 80.6 mW, about 33 °C (allowed: 125 °C). |
| C5 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 10 V voltage, 33 % used (3.3 V) in the tested run. |
| U1 | STM32F4DISCOVERY | Runs the control program and drives DriverA, DriverB, DriverC. A ready board is used, because it can be bought and programmed as it is. | - |
| RcmA, RcmB, RcmC | 680 Ω | Gives fast noise on the mains wire a way to ground, together with its capacitor, without loading the mains. | Rating: 1 W power, 1 % used (10.5 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| CcmA, CcmB, CcmC | 4.7 nF | Gives fast noise on the mains wire a way to ground. It is small (4.7 nF), so the slow mains voltage hardly sends any current through it. | Rating: 400 V voltage, 9 % used (35.2 V); 500 mA ripple current, under 1 % used (3.98 mA) in the tested run. |

## Parts
87 parts: IRLZ44N MOSFET × 6; LM5109B gate driver × 3; STPS1H100 × 3; 1N4007 × 3; INA240A1 current-sense amplifier × 2; Three-phase AC power source; LM7812; TLV1117-33; 34 resistors, 26 capacitors, 6 inductors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Three-phase active rectifier (boost, unity power factor), 10 V RMS per phase -> 34 V DC, on a STM32F4DISCOVERY (16 MHz).
PWM 5 kHz, 250 ns dead time, all from TIM1: leg A CH1 PA8 / CH1N PA7, leg B CH2 PA9 / CH2N PB0, leg C CH3 PA10 / CH3N PB1.
No output starts until the first control step is ready.
TIM2 at 10 kHz reads: line A and line B against the DC minus (PA0, PA1, x13), the DC bus (PA4, x13), and the
currents of phases A and B from two INA240A1 (PC1, PC0: 1.65 V at zero, 0.3 V per A).
The line angle follows the A-B voltage: it is set again at each zero crossing of it. A voltage loop sets the current
amplitude; each phase current follows a sine in phase with its voltage (the third current is minus the other two).
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
