# Asynchronous buck converter with the STM32 chip

> Real parts, controlled by a program on an STM32F401RE. Tested on 2026-12-26.

## What it is
The asynchronous buck converter (24 V to 12 V, 1 A) with the bare STM32F401RET6 chip on the board instead of a NUCLEO board: same power stage, same program, same result. The chip needs what the NUCLEO board had on it: a capacitor at every supply pin, a 4.7 µF capacitor at VCAP1 for its core supply, a capacitor at the reset pin NRST, a resistor that holds BOOT0 low so that the program starts from flash, and a header to load the program. The reset capacitor charges through the resistor inside the chip, so the program starts about 5 ms after the supply. Why asynchronous here: at 1 A the diode costs only about 0.2 W, under 2 % of the 12 W output, and there is no second MOSFET that could short the supply when the timing is wrong. The example "Synchronous buck converter" does the same job with a second MOSFET. Input filter: Lfilt and Cfilt keep the pulsed input current out of the supply wires, so the conducted noise stays inside the limits of CISPR 32 class B. The ceramic capacitor Chf takes the fast part of the input current.

## How to use it
1. In the Studio choose **File > Examples > DC converters > Asynchronous buck converter with the STM32 chip**. An AI assistant uses `get_example` with the key `converter_buck_chip`.
2. Press **Run** and confirm that you trust the program. It simulates 17 ms and can take up to about 85 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Output voltage (Cout, pin P): 12 V
- Voltage at Q1, pin S: 12.7 V (-0.428 to 24)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Switching frequency:** 50 kHz, so one period takes 20 µs. A higher frequency would allow a smaller L1 and smaller capacitors, but the switches lose power at every edge. A lower one would need larger parts.
- **Noise filter:** Cfilt, Lfilt, Chf keep the switching noise off the supply cable. Calculated result: 12 dB below the limit for homes (CISPR 32 class B). The wires of your real layout change this, so it is only a first idea.
- **Heat:** The hottest part for its limit is Load: about 72 °C, allowed are 155 °C, without a heat sink. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the gate voltage of Q1: 12.3 V of 16 V, 77 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 17 ms, in steps of at most 1 µs: at least 20 points in every switching period, and the edges are calculated finer. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Supply | - | The input supply of the whole circuit: 24 V. Everything else, also the controller, gets its power from here. | - |
| Cfilt | 10 µF | Part of the noise filter at the input: it keeps the noise of the switching away from the supply cable. With Lfilt (10 µH) it blocks everything well above 16 kHz. | Rating: 50 V voltage, 48 % used (24 V) in the tested run. |
| Lfilt | 10 µH | Coil of the noise filter at the input. It holds the switching noise back and lets the supply current through. With Cfilt (10 µF) it works above about 16 kHz, the circuit switches at 50 kHz. | Rating: 10 A peak current, 9 % used (892 mA) in the tested run. |
| Cin | 100 µF | Delivers the current pulses of the switches, so that the supply sees an almost steady current. | Rating: 35 V voltage, 69 % used (24.1 V); 1.5 A ripple current, 34 % used (513 mA) in the tested run. |
| Chf | 10 µF | Takes the fast part of the switching current. A small ceramic capacitor does that much better than the large Cin, whose inner resistance is higher. | Rating: 50 V voltage, 48 % used (24.1 V); 3 A ripple current, 6 % used (183 mA) in the tested run. |
| U2 | LM7812 | Makes 12 V for the gate drivers from the input. MOSFETs of this kind are fully on at about 10 V, and their gates break above 16 V to 20 V, so 12 V is a good middle. | Heat: 268 mW, about 38 °C (allowed: 125 °C). |
| C12in | 330 nF | Sits at the input of the 12 V regulator. Its maker asks for about 330 nF there, so that the regulator does not swing. | Rating: 50 V voltage, 48 % used (24.1 V); 500 mA ripple current, 2 % used (11.7 mA) in the tested run. |
| C12, C108 | 1 µF | Smooths the output of the small supply and keeps its regulator stable. 1 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 48 % used (12 V) in the tested run. |
| U3 | TLV1117-33 | Makes the 3.3 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 60 mW, about 31 °C (allowed: 125 °C). |
| C33 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 10 V voltage, 33 % used (3.3 V) in the tested run. |
| U1 | STM32F401RET6 | Runs the control program and drives Driver. Here it is the bare chip, for a board of your own. That is why it needs the extra parts around it. | - |
| C101, C102, C103, C104, C106, C107 | 100 nF | Smooths the output of the small supply and keeps its regulator stable. 100 nF covers short current needs until the regulator reacts. | Rating: 16 V voltage, 21 % used (3.3 V) in the tested run. |
| C105 | 4.7 µF | Smooths the output of the small supply and keeps its regulator stable. 4.7 µF covers short current needs until the regulator reacts. | Rating: 10 V voltage, 33 % used (3.3 V) in the tested run. |
| C109 | 4.7 µF | Smooths this supply wire: 4.7 µF covers the short current needs of the parts on it. | Rating: 10 V voltage, 13 % used (1.26 V) in the tested run. |
| C110 | 100 nF | Smooths this supply wire: 100 nF covers the short current needs of the parts on it. | Rating: 16 V voltage, 20 % used (3.25 V) in the tested run. |
| R101 | 10 kΩ | Holds the boot pin low, so that the chip starts its own program after power-on. | - |
| J101 | M20-9990546 | To plug in the programmer. | - |
| Driver | - | Makes strong gate signals from the weak signal of the controller. A controller pin gives 3.3 V or 5 V and a few milliamperes. The gates need about 12 V and a short, strong current. | - |
| Rboot | 2.2 Ω | Limits the current that refills the bootstrap capacitor at each period, so that the supply of the driver does not dip. | Rating: 250 mW power, under 1 % used (24.5 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| BootD | STPS1H100 | Refills the bootstrap capacitor while the output wire is low, and blocks when the upper switch lifts that wire. It has to be fast and to hold the full voltage of the power stage. | Rating: 100 V reverse voltage, 24 % used (24.2 V) in the tested run. |
| BootC | 1 µF | Holds the voltage for the gate of the upper switch, whose source moves up and down. 1 µF is many times the charge one gate needs, so the voltage hardly falls until it is refilled in the next period. | Rating: 25 V voltage, 48 % used (11.9 V); 1 A ripple current, 3 % used (27.5 mA) in the tested run. |
| Rg1 | 4.7 Ω | Sets how fast Q1 switches on. A small value (4.7 Ω) keeps the switching loss low and still damps the ringing of the gate. | Rating: 250 mW power, 2 % used (5.03 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Q1 | - | Upper switch: it connects the output wire to the plus side. Its on-resistance of 22 mΩ keeps the loss while it is on small. | Rating: 16 V gate voltage, 77 % used (12.3 V); 55 V voltage, 44 % used (24.5 V) in the tested run. Heat: 57.2 mW, about 29 °C (allowed: 175 °C). Some values behind this are assumed, so it is only a first idea. |
| D1 | 1N5822 | Carries the coil current while the MOSFET is off. A Schottky type is used, because it loses little voltage and has no charge to clear away when the MOSFET turns on again. | Rating: 40 V reverse voltage, 61 % used (24.5 V) in the tested run. Heat: 198 mW, about 37 °C (allowed: 150 °C). Some values behind this are assumed, so it is only a first idea. |
| Rsn | 4.7 Ω | Damps the ringing of the wire at each switching edge, together with Csn. A smaller value would let it ring on, a larger one would cut Csn off. Together they react in 4.7 ns, much shorter than one switching period. | Rating: 1 W power, under 1 % used (6.01 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Csn | 1 nF | Takes the ringing of the wire at each switching edge into Rsn, where it ends as a little heat. It is charged and emptied at each edge, so a larger value would only make more heat. | Rating: 50 V voltage, 53 % used (26.3 V); 500 mA ripple current, 8 % used (41.4 mA) in the tested run. |
| L1 | 100 µH | Stores energy while the switch is on and gives it out while it is off. That is how the voltage is changed. 100 µH at 50 kHz keeps the current ripple moderate: half the value would double the ripple, twice the value would need a larger coil. | Rating: 3 A peak current, 74 % used (2.22 A) in the tested run. |
| Cout | 220 µF | Steadies the output voltage between two switching periods and when the load changes. | Rating: 25 V voltage, 51 % used (12.7 V); 1.5 A ripple current, 27 % used (412 mA) in the tested run. |
| Load | 12 Ω | The load that uses the output: 12 Ω. | Rating: 25 W power, 47 % used (11.8 W) in the tested run. Heat: 11.8 W, about 72 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Rtop | 39 kΩ | Upper half of a voltage divider with Rbot. It divides the voltage by 4.9, so that the part that measures it gets only a few volts. The large value wastes little: 20.4 µA per volt. | Rating: 250 mW power, under 1 % used (2.29 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rbot | 10 kΩ | The output of this circuit is negative, and the controller can read only positive voltages. This resistor holds the other end of the divider at 3.3 V, which lifts the measured voltage into the range of the controller. | Rating: 250 mW power, under 1 % used (585 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rf | 1 kΩ | Smooths the measured signal together with Cf: they let changes slower than about 1.8 kHz through and weaken the 50 kHz of the switching to about 4 %. | Rating: 250 mW power, under 1 % used (4.91 nW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Cf | 10 nF | Smooths the measured signal together with Rf: they let changes slower than about 1.8 kHz through and weaken the 50 kHz of the switching to about 4 %. | Rating: 16 V voltage, 16 % used (2.58 V) in the tested run. |

## Parts
39 parts: DC supply; LM7812; TLV1117-33; M20-9990546; LM5109B gate driver; STPS1H100; IRLZ44N MOSFET; 1N5822; 8 resistors, 20 capacitors, 2 inductors; STM32F401RE.

## The program
Written in C. From its first lines:

```
Buck 24 V -> 12 V, 1 A, on the bare STM32F401RET6 chip (16 MHz HSI clock after reset).
TIM1 CH1 on PA8 (pin 41) -> LM5109B HI, 50 kHz. The low-side input LI is tied to ground: a Schottky diode freewheels.
TIM2 interrupts every 100 us: read the output through its divider on PA0 (pin 14), integral control with
feed-forward, active damping of the output filter (KD), and a 5 ms soft start.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
