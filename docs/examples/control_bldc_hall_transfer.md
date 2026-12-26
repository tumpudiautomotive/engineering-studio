# BLDC hall to BEMF

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-26.

## What it is
Six-step brushless motor drive that starts on the Hall sensors and then takes over from the voltage of the open phase (back-EMF). Shows the moment of the change: speed and current should carry on without a jump. The supply comes in through a noise filter (Cfilt, Lfilt, Chf). The capacitor Cpe from ground to the metal case (net pe) gives the noise from the motor winding a short way back; Rpe keeps the case from charging up. The gate resistors of 220 Ω make the switch-on slower, which lowers the noise.

## How to use it
1. In the Studio choose **File > Examples > Motor control > BLDC hall to BEMF**. An AI assistant uses `get_example` with the key `control_bldc_hall_transfer`.
2. Press **Run** and confirm that you trust the program. It simulates 12 ms and can take up to about 200 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 176 rad/s (160 to 182)
- Current sensor signal (Amp, pin OUT): 1.71 V (1.57 to 1.95)
- Voltage at Motor, pin U: 8.06 V (-0.686 to 24.5)
- Voltage at Motor, pin H1: 0.722 V (0 to 4.84)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Switching frequency:** 20 kHz, so one period takes 50 µs. The winding of the motor smooths the current within that time. It is above what people hear, so the motor does not whistle.
- **Noise filter:** Cfilt, Lfilt, Chf, Cpe keep the switching noise off the supply cable. Calculated result: 7 dB below the limit for homes (CISPR 32 class B). The wires of your real layout change this, so it is only a first idea.
- **Heat:** The hottest part for its limit is U2: about 42 °C, allowed are 125 °C, without a heat sink.
- **Ratings:** The most heavily used rating is the gate voltage of Q1V: 12.2 V of 16 V, 76 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 12 ms, in steps of at most 1 µs: at least 50 points in every switching period, and the edges are calculated finer. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Supply | - | The input supply of the whole circuit: 24 V. Everything else, also the controller, gets its power from here. | - |
| Cfilt | 10 µF | Part of the noise filter at the input: it keeps the noise of the switching away from the supply cable. With Lfilt (10 µH) it blocks everything well above 16 kHz. | Rating: 50 V voltage, 48 % used (24 V) in the tested run. |
| Lfilt | 10 µH | Coil of the noise filter at the input. It holds the switching noise back and lets the supply current through. With Cfilt (10 µF) it works above about 16 kHz, the circuit switches at 20 kHz. | Rating: 20 A peak current, 24 % used (4.79 A) in the tested run. |
| Chf | 10 µF | Takes the fast part of the switching current. A small ceramic capacitor does that much better than the large Cin, whose inner resistance is higher. | Rating: 50 V voltage, 49 % used (24.5 V); 3 A ripple current, 5 % used (143 mA) in the tested run. |
| Cpe | 1 µF | Gives the noise that reaches the metal case over the winding and the heat sinks a short way back, so it does not travel along the cables. 1 µF is allowed here because the circuit runs on a safe low voltage. On the mains such a capacitor must stay very small. | - |
| Rpe | 1 MΩ | Keeps the metal case (net pe) from charging up. 1 MΩ is far too large to carry any useful current, so it changes nothing else. | - |
| Cin | 470 µF | Delivers the current pulses of the switches, so that the supply sees an almost steady current. | Rating: 35 V voltage, 70 % used (24.5 V); 3 A ripple current, 25 % used (759 mA) in the tested run. |
| U2 | LM7812 | Makes 12 V for the gate drivers from the input. MOSFETs of this kind are fully on at about 10 V, and their gates break above 16 V to 20 V, so 12 V is a good middle. | Heat: 338 mW, about 42 °C (allowed: 125 °C). |
| C12in | 330 nF | Sits at the input of the 12 V regulator. Its maker asks for about 330 nF there, so that the regulator does not swing. | Rating: 50 V voltage, 49 % used (24.5 V); 500 mA ripple current, 2 % used (9.42 mA) in the tested run. |
| C12, C33, C5 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 48 % used (12 V) in the tested run. |
| U3 | TLV1117-33 | Makes the 3.3 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 70.6 mW, about 32 °C (allowed: 125 °C). |
| U4 | TLV1117-50 | Makes the 5 V for the parts that need 5 V. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 60 mW, about 31 °C (allowed: 125 °C). |
| U1 | STM32F4DISCOVERY | Runs the control program and drives DriverU, DriverV, DriverW. A ready board is used, because it can be bought and programmed as it is. | - |
| DriverU, DriverV, DriverW | - | Makes strong gate signals from the weak signal of the controller. A controller pin gives 3.3 V or 5 V and a few milliamperes. The gates need about 12 V and a short, strong current. | - |
| RbootU, RbootV, RbootW | 2.2 Ω | Limits the current that refills the bootstrap capacitor at each period, so that the supply of the driver does not dip. | Rating: 250 mW power, under 1 % used (3.59 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| BootDU, BootDV, BootDW | STPS1H100 | Refills the bootstrap capacitor while the output wire is low, and blocks when the upper switch lifts that wire. It has to be fast and to hold the full voltage of the power stage. | Rating: 100 V reverse voltage, 25 % used (24.8 V) in the tested run. |
| BootCU, BootCV, BootCW | 1 µF | Holds the voltage for the gate of the upper switch, whose source moves up and down. 1 µF is many times the charge one gate needs, so the voltage hardly falls until it is refilled in the next period. | Rating: 25 V voltage, 49 % used (12.2 V) in the tested run. |
| Rg1U, Rg2U, Rg1V, Rg2V, Rg1W, Rg2W | 220 Ω | Sets how fast Q1U switches on. 220 Ω is slower than usual, on purpose: a quicker edge puts more noise on the cables. The price is a little more heat in Q1U. | Rating: 250 mW power, under 1 % used (1.69 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Q1U, Q1V, Q1W | - | Upper switch: it connects the output wire to the plus side. Its on-resistance of 22 mΩ keeps the loss while it is on small. | Rating: 16 V gate voltage, 76 % used (12.1 V); 55 V voltage, 45 % used (24.9 V) in the tested run. |
| Q2U, Q2V, Q2W | - | Lower switch: it connects the output wire to the minus side. Its on-resistance of 22 mΩ keeps the loss while it is on small. | Rating: 16 V gate voltage, 75 % used (12 V); 55 V voltage, 45 % used (24.7 V) in the tested run. Heat: 206 mW, about 38 °C (allowed: 175 °C). Some values behind this are assumed, so it is only a first idea. |
| RsnU, RsnV, RsnW | 10 Ω | Damps the ringing of the wire at each switching edge, together with CsnU. A smaller value would let it ring on, a larger one would cut CsnU off. Together they react in 10 ns, much shorter than one switching period. | Rating: 1 W power, under 1 % used (1.1 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| CsnU, CsnV, CsnW | 1 nF | Takes the ringing of the wire at each switching edge into RsnU, where it ends as a little heat. It is charged and emptied at each edge, so a larger value would only make more heat. | Rating: 50 V voltage, 51 % used (25.3 V); 500 mA ripple current, 3 % used (13.6 mA) in the tested run. |
| Dg1U, Dg2U, Dg1V, Dg2V, Dg1W, Dg2W | 1N5819 | Opens the quick way out for the gate, so that the MOSFET switches off faster than on. | Rating: 40 V reverse voltage, 30 % used (11.8 V) in the tested run. |
| Rgo1U, Rgo2U, Rgo1V, Rgo2V, Rgo1W, Rgo2W | 4.7 Ω | Switches the MOSFET off faster than on: the gate empties through this 4.7 Ω and its diode. That helps to keep both MOSFETs of a pair from being on together. | Rating: 250 mW power, under 1 % used (302 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rs | 5 mΩ | Measures the current: every ampere gives 5 mV. Amp makes that large enough for the controller. The value is small so that little is lost: 4.5 mW in the tested run. | Rating: 2 W power, under 1 % used (4.5 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Camp | 100 nF | Sits right at the supply pin of the amplifier and covers its short current needs. 100 nF is the usual value for a chip that takes little current. | Rating: 16 V voltage, 21 % used (3.3 V) in the tested run. |
| Amp | INA240A1 current-sense amplifier | Makes the small voltage of the current shunt 20 times larger, so that the controller can read it. This type also ignores the fast jumps of a switched wire. | - |
| Motor | Nanotec DB42S03 brushless motor | The motor that is driven. Three-phase brushless motor with Hall sensors, 24 V, 26 W, 8 poles. | - |
| Rh1, Rh2, Rh3 | 10 kΩ | Brings the signal of a Hall sensor to the controller pin and limits its current. | Rating: 250 mW power, under 1 % used (148 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rhg1, Rhg2, Rhg3 | 20 kΩ | Lower half of the divider that brings the 5 V Hall signal down to what the controller pin can take. | Rating: 250 mW power, under 1 % used (296 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Generator | Nanotec DB42S03 brushless motor | A second machine on the same shaft. It works as a generator and loads the motor, like the brake on a test bench. Three-phase brushless motor with Hall sensors, 24 V, 26 W, 8 poles. | - |
| Tacho | maxon DCT 22 DC tachometer (118909) | Measures the speed: 0.52 V for every 1000 rpm. | - |
| Rtacho | 10 kΩ | A light load for the output of the sensor or meter, so that its voltage is well defined. 10 kΩ takes almost no current, so the reading stays right. | Rating: 250 mW power, under 1 % used (67 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rluv, Rlvw, Rlwu | 30 Ω | Loads the generator, one for each phase. The machine under test then has to work against a real torque. | Rating: 25 W power, 2 % used (526 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. Heat: 526 mW, about 27 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| RvU, RvV, RvW | 68 kΩ | Upper half of a voltage divider with RvgU. It divides the voltage by 7.8, so that the part that measures it gets only a few volts. The large value wastes little: 12.8 µA per volt. | Rating: 250 mW power, under 1 % used (1.56 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RvgU, RvgV, RvgW | 10 kΩ | Lower half of the voltage divider with RvU. The two values together set the ratio: the voltage is divided by 7.8. | Rating: 250 mW power, under 1 % used (78.8 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| CvU, CvV, CvW | 10 nF | Smooths the measured signal together with RvU: they let changes slower than about 1.8 kHz through and weaken the 20 kHz of the switching to about 9 %. | Rating: 16 V voltage, 19 % used (3.09 V) in the tested run. |

## Parts
82 parts: IRLZ44N MOSFET × 6; 1N5819 × 6; LM5109B gate driver × 3; STPS1H100 × 3; Nanotec DB42S03 brushless motor × 2; DC supply; LM7812; TLV1117-33; TLV1117-50; INA240A1 current-sense amplifier; maxon DCT 22 DC tachometer (118909); 36 resistors, 18 capacitors, 1 inductor; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Brushless motor, six-step: starts on the Hall sensors, then commutates from the back-EMF, on an STM32F4DISCOVERY (16 MHz HSI clock after reset).
TIM1 PA8, PA9, PA10: PWM of the upper transistors U, V, W, 20 kHz.  PB13, PB14, PB15: lower transistors U, V, W.
PC6, PC7, PC8: Hall H1, H2, H3, for the start only.  PA2, PA3, PA4: phase voltages U, V, W through 68k/10k and 10 nF.
PA1: current in the common ground wire (INA240A1 on 5 mohm: 0.1 V per ampere around 1.65 V).
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
