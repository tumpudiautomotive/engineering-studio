# DC motor on an H-bridge

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-26.

## What it is
Torque control of a DC motor: an H-bridge drives the motor for 8 ms and then brakes it, both at 6 A. The supply comes in through a noise filter (Cfilt, Lfilt, Chf). The capacitor Cpe from ground to the metal case (net pe) gives the noise from the motor winding a short way back; Rpe keeps the case from charging up. Two equal input capacitors (Cin, Cin2) share the ripple current.

## How to use it
1. In the Studio choose **File > Examples > Motors and drives > DC motor on an H-bridge**. An AI assistant uses `get_example` with the key `machine_dc_hbridge`.
2. Press **Run** and confirm that you trust the program. It simulates 12 ms and can take up to about 190 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 31.4 rad/s (20.5 to 39.5)
- Current sensor signal (Amp, pin OUT): 1.06 V (0.978 to 1.23)
- Voltage at Motor, pin P: 11.6 V (0.15 to 24.9)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Switching frequency:** 20 kHz, so one period takes 50 µs. The winding of the motor smooths the current within that time. It is above what people hear, so the motor does not whistle.
- **Noise filter:** Cfilt, Lfilt, Chf, Cpe keep the switching noise off the supply cable. Calculated result: 1 dB above the limit for homes (CISPR 32 class B). The wires of your real layout change this, so it is only a first idea. The field around the cables is still 5 dB above its limit at 30 MHz. A real device needs a shielded motor cable or a slower edge.
- **Heat:** The hottest part for its limit is Q2A: about 74 °C, allowed are 175 °C, without a heat sink. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the gate voltage of Q1A: 12 V of 16 V, 75 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 12 ms, in steps of at most 1 µs: at least 50 points in every switching period, and the edges are calculated finer. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Supply | - | The input supply of the whole circuit: 24 V. Everything else, also the controller, gets its power from here. | - |
| Cin2, Cin | 470 µF | Delivers the current pulses of the switches, so that the supply sees an almost steady current. Two in parallel share that pulsing current. | Rating: 35 V voltage, 69 % used (24.1 V); 3 A ripple current, 28 % used (838 mA) in the tested run. |
| Cfilt | 10 µF | Part of the noise filter at the input: it keeps the noise of the switching away from the supply cable. With Lfilt (10 µH) it blocks everything well above 16 kHz. | Rating: 50 V voltage, 48 % used (24 V) in the tested run. |
| Lfilt | 10 µH | Coil of the noise filter at the input. It holds the switching noise back and lets the supply current through. With Cfilt (10 µF) it works above about 16 kHz, the circuit switches at 20 kHz. | Rating: 20 A peak current, 6 % used (1.21 A) in the tested run. |
| Chf | 10 µF | Takes the fast part of the switching current. A small ceramic capacitor does that much better than the large Cin, whose inner resistance is higher. | Rating: 50 V voltage, 48 % used (24.1 V); 3 A ripple current, 14 % used (429 mA) in the tested run. |
| Cpe | 1 µF | Gives the noise that reaches the metal case over the winding and the heat sinks a short way back, so it does not travel along the cables. 1 µF is allowed here because the circuit runs on a safe low voltage. On the mains such a capacitor must stay very small. | - |
| Rpe | 1 MΩ | Keeps the metal case (net pe) from charging up. 1 MΩ is far too large to carry any useful current, so it changes nothing else. | - |
| U2 | LM7812 | Makes 12 V for the gate drivers from the input. MOSFETs of this kind are fully on at about 10 V, and their gates break above 16 V to 20 V, so 12 V is a good middle. | Heat: 312 mW, about 41 °C (allowed: 125 °C). |
| C12in | 330 nF | Sits at the input of the 12 V regulator. Its maker asks for about 330 nF there, so that the regulator does not swing. | Rating: 50 V voltage, 48 % used (24.1 V); 500 mA ripple current, 5 % used (23.3 mA) in the tested run. |
| C12, C33 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 48 % used (12 V) in the tested run. |
| U3 | TLV1117-33 | Makes the 3.3 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 80 mW, about 33 °C (allowed: 125 °C). |
| U1 | STM32F4DISCOVERY | Runs the control program and drives DriverA, DriverB. A ready board is used, because it can be bought and programmed as it is. | - |
| DriverA, DriverB | - | Makes strong gate signals from the weak signal of the controller. A controller pin gives 3.3 V or 5 V and a few milliamperes. The gates need about 12 V and a short, strong current. | - |
| RbootA, RbootB | 2.2 Ω | Limits the current that refills the bootstrap capacitor at each period, so that the supply of the driver does not dip. | Rating: 250 mW power, under 1 % used (29.6 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| BootDA, BootDB | STPS1H100 | Refills the bootstrap capacitor while the output wire is low, and blocks when the upper switch lifts that wire. It has to be fast and to hold the full voltage of the power stage. | Rating: 100 V reverse voltage, 24 % used (24.5 V) in the tested run. |
| BootCA, BootCB | 1 µF | Holds the voltage for the gate of the upper switch, whose source moves up and down. 1 µF is many times the charge one gate needs, so the voltage hardly falls until it is refilled in the next period. | Rating: 25 V voltage, 48 % used (12 V); 1 A ripple current, under 1 % used (5.66 mA) in the tested run. |
| Rg1A, Rg2A, Rg1B, Rg2B | 100 Ω | Sets how fast Q1A switches on. 100 Ω slows the edge, which lowers the noise. The price is a little more heat in Q1A. | Rating: 250 mW power, 2 % used (4.07 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Q1A, Q1B | - | Upper switch: it connects the output wire to the plus side. Its on-resistance of 22 mΩ keeps the loss while it is on small. | Rating: 16 V gate voltage, 75 % used (12 V); 55 V voltage, 45 % used (24.9 V) in the tested run. Heat: 653 mW, about 65 °C (allowed: 175 °C). Some values behind this are assumed, so it is only a first idea. |
| Q2A, Q2B | - | Lower switch: it connects the output wire to the minus side. Its on-resistance of 22 mΩ keeps the loss while it is on small. | Rating: 16 V gate voltage, 75 % used (12 V); 55 V voltage, 45 % used (24.9 V) in the tested run. Heat: 788 mW, about 74 °C (allowed: 175 °C). Some values behind this are assumed, so it is only a first idea. |
| RsnA, RsnB | 10 Ω | Damps the ringing of the wire at each switching edge, together with CsnA. A smaller value would let it ring on, a larger one would cut CsnA off. Together they react in 10 ns, much shorter than one switching period. | Rating: 1 W power, under 1 % used (3.09 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| CsnA, CsnB | 1 nF | Takes the ringing of the wire at each switching edge into RsnA, where it ends as a little heat. It is charged and emptied at each edge, so a larger value would only make more heat. | Rating: 50 V voltage, 50 % used (24.9 V); 500 mA ripple current, 4 % used (17.6 mA) in the tested run. |
| Dg1A, Dg2A, Dg1B, Dg2B | 1N5819 | Opens the quick way out for the gate, so that the MOSFET switches off faster than on. | Rating: 40 V reverse voltage, 37 % used (14.6 V) in the tested run. |
| Rgo1A, Rgo2A, Rgo1B, Rgo2B | 4.7 Ω | Switches the MOSFET off faster than on: the gate empties through this 4.7 Ω and its diode. That helps to keep both MOSFETs of a pair from being on together. | Rating: 250 mW power, under 1 % used (705 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rs | 5 mΩ | Measures the current: every ampere gives 5 mV. Amp makes that large enough for the controller. The value is small so that little is lost: 159 mW in the tested run. | Rating: 2 W power, 8 % used (159 mW) in the tested run. Heat: 159 mW, about 33 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Camp | 100 nF | Sits right at the supply pin of the amplifier and covers its short current needs. 100 nF is the usual value for a chip that takes little current. | Rating: 16 V voltage, 21 % used (3.3 V) in the tested run. |
| Amp | INA240A1 current-sense amplifier | Makes the small voltage of the current shunt 20 times larger, so that the controller can read it. This type also ignores the fast jumps of a switched wire. | - |
| Motor | maxon RE 40 DC motor (148867) | The motor that is driven. Brushed DC motor, 24 V, 150 W. | - |
| Tacho | maxon DCT 22 DC tachometer (118909) | Measures the speed: 0.52 V for every 1000 rpm. | - |
| Rtacho | 10 kΩ | A light load for the output of the sensor or meter, so that its voltage is well defined. 10 kΩ takes almost no current, so the reading stays right. | Rating: 250 mW power, under 1 % used (2.9 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Angle | TLE5501 angle sensor | Measures the angle of the shaft. The controller needs it to put the current in the right place of the turn. | - |
| Csin, Ccos | 1 nF | Keeps switching spikes out of the angle signal. 1 nF is small, so the angle is not delayed. | Rating: 16 V voltage, 14 % used (2.18 V) in the tested run. |
| Torque | burster 8661-5001 torque sensor (1 N m) | Sits in the shaft and measures the torque, so that you can see what the motor really delivers. | - |
| Rtorque | 1 MΩ | A light load for the output of the sensor or meter, so that its voltage is well defined. 1 MΩ takes almost no current, so the reading stays right. | Rating: 250 mW power, under 1 % used (883 nW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Generator | maxon RE 40 DC motor (148867) | A second machine on the same shaft. It works as a generator and loads the motor, like the brake on a test bench. Brushed DC motor, 24 V, 150 W. | - |
| Rload | 1.5 Ω | Loads the generator on the shaft. The electrical power it takes is the torque the motor has to deliver. A smaller value would load the motor more. | Rating: 25 W power, 2 % used (529 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. Heat: 529 mW, about 27 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |

## Parts
55 parts: IRLZ44N MOSFET × 4; 1N5819 × 4; LM5109B gate driver × 2; STPS1H100 × 2; maxon RE 40 DC motor (148867) × 2; DC supply; LM7812; TLV1117-33; INA240A1 current-sense amplifier; maxon DCT 22 DC tachometer (118909); TLE5501 angle sensor; burster 8661-5001 torque sensor (1 N m); 17 resistors, 15 capacitors, 1 inductor; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
DC motor torque control, drive and then brake on an STM32F4DISCOVERY (16 MHz HSI clock after reset).
TIM1: PA8/PA7 drive bridge leg A, PA9/PB0 leg B, 20 kHz, 250 ns dead time.
PA1: motor current (INA240A1 on 5 mohm: 0.1 V per ampere around 1.65 V).
PA2, PA3: sine and cosine of the shaft angle (TLE5501).
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
