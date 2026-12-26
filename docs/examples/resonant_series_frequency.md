# Series resonant load, frequency control

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-26.

## What it is
Series resonant load (1 mH + 1 uF, about 5 kHz, 20 ohm) from a 24 V LM5109B half bridge with two IRLZ44N; the mid-point is two 47 uF capacitors. An INA240A1 on a 0.1 ohm shunt gives the load current to a NUCLEO-F401RE, which moves the frequency to hold 0.4 A RMS. Input filter: Lfilt and Cfilt keep the pulsed input current out of the supply wires, so the conducted noise stays inside the limits of CISPR 32 class B. The ceramic capacitor Chf takes the fast part of the input current.

## How to use it
1. In the Studio choose **File > Examples > Mains, rectifiers and inverters > Series resonant load, frequency control**. An AI assistant uses `get_example` with the key `resonant_series_frequency`.
2. Press **Run** and confirm that you trust the program. It simulates 20 ms and can take up to about 65 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at Load, pin P: 11.9 V (1.09 to 22.9)
- Voltage at Load, pin N: 12 V (11.8 to 12.2)
- Voltage at Cr, pin P: 11.9 V (-7.72 to 31.9)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Switching frequency:** 6.7 kHz, so one period takes 149 µs. A higher frequency would allow a smaller Lr and smaller capacitors, but the switches lose power at every edge. A lower one would need larger parts.
- **Noise filter:** Cfilt, Lfilt, Chf keep the switching noise off the supply cable. Calculated result: 29 dB below the limit for homes (CISPR 32 class B). The wires of your real layout change this, so it is only a first idea.
- **Heat:** The hottest part for its limit is Load: about 57 °C, allowed are 155 °C, without a heat sink. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the ripple current of C12in: 456 mA of 500 mA, 91 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 20 ms, in steps of at most 1 µs: at least 149 points in every switching period, and the edges are calculated finer. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Supply | - | The input supply of the whole circuit: 24 V. Everything else, also the controller, gets its power from here. | - |
| Cfilt | 10 µF | Part of the noise filter at the input: it keeps the noise of the switching away from the supply cable. With Lfilt (10 µH) it blocks everything well above 16 kHz. | Rating: 50 V voltage, 48 % used (24 V) in the tested run. |
| Lfilt | 10 µH | Coil of the noise filter at the input. It holds the switching noise back and lets the supply current through. With Cfilt (10 µF) it works above about 16 kHz, the circuit switches at 6.7 kHz. | Rating: 10 A peak current, 16 % used (1.61 A) in the tested run. |
| Cin | 100 µF | Delivers the current pulses of the switches, so that the supply sees an almost steady current. | Rating: 35 V voltage, 70 % used (24.5 V); 1.5 A ripple current, 10 % used (146 mA) in the tested run. |
| Chf | 10 µF | Takes the fast part of the switching current. A small ceramic capacitor does that much better than the large Cin, whose inner resistance is higher. | Rating: 50 V voltage, 49 % used (24.5 V); 3 A ripple current, 30 % used (912 mA) in the tested run. |
| U2 | LM7812 | Makes 12 V for the gate drivers from the input. MOSFETs of this kind are fully on at about 10 V, and their gates break above 16 V to 20 V, so 12 V is a good middle. | Heat: 273 mW, about 39 °C (allowed: 125 °C). |
| C12in | 330 nF | Sits at the input of the 12 V regulator. Its maker asks for about 330 nF there, so that the regulator does not swing. | Rating: 500 mA ripple current, 91 % used (456 mA); 50 V voltage, 49 % used (24.5 V) in the tested run. There is little reserve: a stronger part would last longer. |
| C12 | 1 µF | Smooths the output of the small supply and keeps its regulator stable. 1 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 48 % used (12 V); 500 mA ripple current, under 1 % used (4.51 mA) in the tested run. |
| U3 | TLV1117-33 | Makes the 3.3 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 70.6 mW, about 32 °C (allowed: 125 °C). |
| C33 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 10 V voltage, 33 % used (3.3 V) in the tested run. |
| Driver | - | Makes strong gate signals from the weak signal of the controller. A controller pin gives 3.3 V or 5 V and a few milliamperes. The gates need about 12 V and a short, strong current. | - |
| Rboot | 2.2 Ω | Limits the current that refills the bootstrap capacitor at each period, so that the supply of the driver does not dip. | Rating: 250 mW power, under 1 % used (43.9 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| BootD | STPS1H100 | Refills the bootstrap capacitor while the output wire is low, and blocks when the upper switch lifts that wire. It has to be fast and to hold the full voltage of the power stage. | Rating: 100 V reverse voltage, 25 % used (24.6 V) in the tested run. |
| BootC | 1 µF | Holds the voltage for the gate of the upper switch, whose source moves up and down. 1 µF is many times the charge one gate needs, so the voltage hardly falls until it is refilled in the next period. | Rating: 25 V voltage, 46 % used (11.6 V); 1 A ripple current, under 1 % used (9.92 mA) in the tested run. |
| Rg1, Rg2 | 4.7 Ω | Sets how fast Q1 switches on. A small value (4.7 Ω) keeps the switching loss low and still damps the ringing of the gate. | Rating: 250 mW power, under 1 % used (560 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Q1 | - | Upper switch: it connects the output wire to the plus side. Its on-resistance of 22 mΩ keeps the loss while it is on small. | Rating: 16 V gate voltage, 72 % used (11.6 V); 55 V voltage, 45 % used (24.8 V) in the tested run. |
| Q2 | - | The main switch of the circuit. Its on-resistance of 22 mΩ keeps the loss while it is on small. | Rating: 16 V gate voltage, 75 % used (12 V); 55 V voltage, 46 % used (25.1 V) in the tested run. |
| Rsn | 4.7 Ω | Damps the ringing of the wire at each switching edge, together with Csn. A smaller value would let it ring on, a larger one would cut Csn off. Together they react in 4.7 ns, much shorter than one switching period. | Rating: 1 W power, under 1 % used (470 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Csn | 1 nF | Takes the ringing of the wire at each switching edge into Rsn, where it ends as a little heat. It is charged and emptied at each edge, so a larger value would only make more heat. | Rating: 50 V voltage, 51 % used (25.7 V); 500 mA ripple current, 3 % used (14.3 mA) in the tested run. |
| Cm1, Cm2 | 47 µF | Half of the input voltage: the two capacitors make the middle point that the load returns to. | Rating: 50 V voltage, 25 % used (12.3 V); 2 A ripple current, 10 % used (208 mA) in the tested run. |
| Lr | 1 mH | Swings with Cr, which gives the current its rounded shape and lets the switches turn on with little loss. | Rating: 2 A peak current, 27 % used (548 mA) in the tested run. |
| Cr | 1 µF | Swings together with Lr (1 mH) at about 5 kHz. The circuit switches at 6.7 kHz, close to it. There the current is almost a sine, and the switches turn on with little loss. | Rating: 2 A ripple current, 20 % used (401 mA); 250 V voltage, 6 % used (14.4 V) in the tested run. |
| Load | 20 Ω | The load that uses the output: 20 Ω. | Rating: 10 W power, 32 % used (3.22 W) in the tested run. Heat: 3.22 W, about 57 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Rsh | 100 mΩ | Measures the current: every ampere gives 100 mV. Sense makes that large enough for the controller. The value is small so that little is lost: 16.1 mW in the tested run. | Rating: 1 W power, 2 % used (16.1 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Sense | INA240A1 current-sense amplifier | Makes the small voltage of the current shunt 20 times larger, so that the controller can read it. This type also ignores the fast jumps of a switched wire. | - |
| Cvs | 100 nF | Sits right at the supply pin of the amplifier and covers its short current needs. 100 nF is the usual value for a chip that takes little current. | Rating: 16 V voltage, 21 % used (3.3 V) in the tested run. |
| Rfi | 100 Ω | Smooths the measured signal together with Cfi: they let changes slower than about 1.6 MHz through and stop only short spikes, so the measurement is hardly delayed. | Rating: 250 mW power, under 1 % used (125 nW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Cfi | 1 nF | Smooths the measured signal together with Rfi: they let changes slower than about 1.6 MHz through and stop only short spikes, so the measurement is hardly delayed. | Rating: 16 V voltage, 17 % used (2.74 V) in the tested run. |
| U1 | NUCLEO-F401RE | Runs the control program and drives Driver. A ready board is used, because it can be bought and programmed as it is. | - |

## Parts
31 parts: IRLZ44N MOSFET × 2; DC supply; LM7812; TLV1117-33; LM5109B gate driver; STPS1H100; INA240A1 current-sense amplifier; 7 resistors, 13 capacitors, 2 inductors; NUCLEO-F401RE.

## The program
Written in C. From its first lines:

```
Series resonant load controlled by frequency, on a NUCLEO-F401RE (STM32F401RE, 16 MHz).
TIM1 CH1 on PA8 (D7) -> LM5109B HI, CH1N on PA7 (D11) -> LI: always 50 %, 250 ns dead time, 5 to 10 kHz.
TIM2 interrupts at 20 kHz and reads the load current from the INA240A1 on PA0 (A0): 1.65 V at zero, 2 V per A
(gain 20 on a 0.1 ohm shunt). Every 1 ms the RMS current is compared with the target; too much current moves the
frequency up, away from resonance (about 5 kHz), too little moves it down.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
