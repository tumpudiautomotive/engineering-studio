# Linear motor with magnets

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-26.

## What it is
A linear motor with magnets and a constant current, so a constant force pushes a free slide. The speed rises in a straight line, and so does the voltage the motor makes. The supply comes in through a noise filter (Cfilt, Lfilt, Chf). The capacitor Cpe from ground to the metal case (net pe) gives the noise from the motor winding a short way back; Rpe keeps the case from charging up.

## How to use it
1. In the Studio choose **File > Examples > Motors and drives > Linear motor with magnets**. An AI assistant uses `get_example` with the key `machine_linear_pm_example`.
2. Press **Run** and confirm that you trust the program. It simulates 8 ms and can take up to about 100 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 0.567 m/s (0.473 to 0.66)
- Current sensor signal (AmpU, pin OUT): 1.58 V (1.55 to 1.61)
- Current sensor signal (AmpV, pin OUT): 1.85 V (1.83 to 1.87)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Switching frequency:** 20 kHz, so one period takes 50 µs. The winding of the motor smooths the current within that time. It is above what people hear, so the motor does not whistle.
- **Noise filter:** Cfilt, Lfilt, Chf, Cpe keep the switching noise off the supply cable. Calculated result: 4 dB below the limit for homes (CISPR 32 class B). The wires of your real layout change this, so it is only a first idea. The field around the cables is still 4 dB above its limit at 30 MHz. A real device needs a shielded motor cable or a slower edge.
- **Heat:** The hottest part for its limit is U2: about 44 °C, allowed are 125 °C, without a heat sink.
- **Ratings:** The most heavily used rating is the ripple current of C12in: 605 mA of 500 mA, 121 %. That is too much for a real device: choose a stronger part before you build it.
- **Run time and time step:** It simulates 8 ms, in steps of at most 5 µs: at least 10 points in every switching period, and the edges are calculated finer. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Supply | - | The input supply of the whole circuit: 24 V. Everything else, also the controller, gets its power from here. | - |
| Cfilt | 10 µF | Part of the noise filter at the input: it keeps the noise of the switching away from the supply cable. With Lfilt (10 µH) it blocks everything well above 16 kHz. | Rating: 50 V voltage, 48 % used (24 V) in the tested run. |
| Lfilt | 10 µH | Coil of the noise filter at the input. It holds the switching noise back and lets the supply current through. With Cfilt (10 µF) it works above about 16 kHz, the circuit switches at 20 kHz. | Rating: 20 A peak current, 7 % used (1.36 A) in the tested run. |
| Chf | 10 µF | Takes the fast part of the switching current. A small ceramic capacitor does that much better than the large Cin, whose inner resistance is higher. | Rating: 50 V voltage, 48 % used (24.1 V); 3 A ripple current, 41 % used (1.22 A) in the tested run. |
| Cpe | 1 µF | Gives the noise that reaches the metal case over the winding and the heat sinks a short way back, so it does not travel along the cables. 1 µF is allowed here because the circuit runs on a safe low voltage. On the mains such a capacitor must stay very small. | - |
| Rpe | 1 MΩ | Keeps the metal case (net pe) from charging up. 1 MΩ is far too large to carry any useful current, so it changes nothing else. | - |
| Cin | 470 µF | Delivers the current pulses of the switches, so that the supply sees an almost steady current. | Rating: 35 V voltage, 69 % used (24.1 V); 3 A ripple current, 31 % used (933 mA) in the tested run. |
| U2 | LM7812 | Makes 12 V for the gate drivers from the input. MOSFETs of this kind are fully on at about 10 V, and their gates break above 16 V to 20 V, so 12 V is a good middle. | Heat: 382 mW, about 44 °C (allowed: 125 °C). |
| C12in | 330 nF | Sits at the input of the 12 V regulator. Its maker asks for about 330 nF there, so that the regulator does not swing. | Rating: 500 mA ripple current, 121 % used (605 mA); 50 V voltage, 48 % used (24.1 V) in the tested run. This is more than the part is made for: choose a stronger one before you build it. |
| C12, C33, C5 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 48 % used (12 V); 500 mA ripple current, under 1 % used (3.13 mA) in the tested run. |
| U3 | TLV1117-33 | Makes the 3.3 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 90.1 mW, about 34 °C (allowed: 125 °C). |
| U4 | TLV1117-50 | Makes the 5 V for the parts that need 5 V. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 60 mW, about 31 °C (allowed: 125 °C). |
| U1 | STM32F4DISCOVERY | Runs the control program and drives DriverU, DriverV, DriverW. A ready board is used, because it can be bought and programmed as it is. | - |
| DriverU, DriverV, DriverW | - | Makes strong gate signals from the weak signal of the controller. A controller pin gives 3.3 V or 5 V and a few milliamperes. The gates need about 12 V and a short, strong current. | - |
| RbootU, RbootV, RbootW | 2.2 Ω | Limits the current that refills the bootstrap capacitor at each period, so that the supply of the driver does not dip. | Rating: 250 mW power, under 1 % used (5.79 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| BootDU, BootDV, BootDW | STPS1H100 | Refills the bootstrap capacitor while the output wire is low, and blocks when the upper switch lifts that wire. It has to be fast and to hold the full voltage of the power stage. | Rating: 100 V reverse voltage, 25 % used (24.5 V) in the tested run. |
| BootCU, BootCV, BootCW | 1 µF | Holds the voltage for the gate of the upper switch, whose source moves up and down. 1 µF is many times the charge one gate needs, so the voltage hardly falls until it is refilled in the next period. | Rating: 25 V voltage, 48 % used (11.9 V); 1 A ripple current, under 1 % used (9.52 mA) in the tested run. |
| Rg1U, Rg2U, Rg1V, Rg2V, Rg1W, Rg2W | 100 Ω | Sets how fast Q1U switches on. 100 Ω slows the edge, which lowers the noise. The price is a little more heat in Q1U. | Rating: 250 mW power, 2 % used (4.02 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Q1U, Q1V, Q1W | - | Upper switch: it connects the output wire to the plus side. Its on-resistance of 22 mΩ keeps the loss while it is on small. | Rating: 16 V gate voltage, 74 % used (11.9 V); 55 V voltage, 45 % used (25 V) in the tested run. Heat: 170 mW, about 36 °C (allowed: 175 °C). Some values behind this are assumed, so it is only a first idea. |
| Q2U, Q2V, Q2W | - | Lower switch: it connects the output wire to the minus side. Its on-resistance of 22 mΩ keeps the loss while it is on small. | Rating: 16 V gate voltage, 75 % used (12 V); 55 V voltage, 45 % used (24.8 V) in the tested run. |
| RsnU, RsnV, RsnW | 10 Ω | Damps the ringing of the wire at each switching edge, together with CsnU. A smaller value would let it ring on, a larger one would cut CsnU off. Together they react in 10 ns, much shorter than one switching period. | Rating: 1 W power, under 1 % used (2.81 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| CsnU, CsnV, CsnW | 1 nF | Takes the ringing of the wire at each switching edge into RsnU, where it ends as a little heat. It is charged and emptied at each edge, so a larger value would only make more heat. | Rating: 50 V voltage, 50 % used (25 V); 500 mA ripple current, 4 % used (17.8 mA) in the tested run. |
| Dg1U, Dg2U, Dg1V, Dg2V, Dg1W, Dg2W | 1N5819 | Opens the quick way out for the gate, so that the MOSFET switches off faster than on. | Rating: 40 V reverse voltage, 32 % used (12.7 V) in the tested run. |
| Rgo1U, Rgo2U, Rgo1V, Rgo2V, Rgo1W, Rgo2W | 4.7 Ω | Switches the MOSFET off faster than on: the gate empties through this 4.7 Ω and its diode. That helps to keep both MOSFETs of a pair from being on together. | Rating: 250 mW power, under 1 % used (570 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| CdU, CdV, CdW | 1 µF | Sits right at the supply pin of the gate driver. The driver takes its gate current in short bursts, and those come from this capacitor, not from the regulator. | Rating: 25 V voltage, 48 % used (12 V) in the tested run. |
| RsU, RsV | 5 mΩ | Measures the current: every ampere gives 5 mV. AmpU makes that large enough for the controller. The value is small so that little is lost: 1.55 mW in the tested run. | Rating: 2 W power, under 1 % used (1.55 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| CampU, CampV | 100 nF | Sits right at the supply pin of the amplifier and covers its short current needs. 100 nF is the usual value for a chip that takes little current. | Rating: 16 V voltage, 21 % used (3.3 V) in the tested run. |
| AmpU, AmpV | INA240A1 current-sense amplifier | Makes the small voltage of the current shunt 20 times larger, so that the controller can read it. This type also ignores the fast jumps of a switched wire. | - |
| Csin, Ccos | 1 nF | Keeps switching spikes out of the angle signal. 1 nF is small, so the angle is not delayed. | Rating: 16 V voltage, 14 % used (2.18 V) in the tested run. |
| Motor | Schaeffler UPLplus-3P-30-60 linear motor | The motor that is driven. Ironless linear motor: a flat coil unit moves between two rows of magnets. | - |
| Track | TLE5501 angle sensor | Measures the angle of the shaft. The controller needs it to put the current in the right place of the turn. | - |

## Parts
70 parts: IRLZ44N MOSFET × 6; 1N5819 × 6; LM5109B gate driver × 3; STPS1H100 × 3; INA240A1 current-sense amplifier × 2; DC supply; LM7812; TLV1117-33; TLV1117-50; Schaeffler UPLplus-3P-30-60 linear motor; TLE5501 angle sensor; 21 resistors, 21 capacitors, 1 inductor; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Constant force: linear motor with sine-wave currents (field-oriented control), on an STM32F4DISCOVERY (16 MHz HSI clock after reset).
TIM1: PA8/PA7 leg U, PA9/PB0 leg V, PA10/PB1 leg W, 20 kHz, 250 ns dead time.
PA1, PA4: currents of phase U and V (INA240A1 on 5 mohm: 0.1 V per ampere around 1.65 V).
PA2, PA3: sine and cosine of the field of the magnet track (TLE5501), one turn per 30 mm.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
