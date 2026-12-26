# Stepper phase current control

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-26.

## What it is
Stepper motor in microsteps: sine and cosine currents turn the field smoothly instead of in steps, and the rotor follows. The supply comes in through a noise filter (Cfilt, Lfilt, Chf). The capacitor Cpe from ground to the metal case (net pe) gives the noise from the motor winding a short way back; Rpe keeps the case from charging up. The gate resistors of 220 Ω make the switch-on slower, which lowers the noise.

## How to use it
1. In the Studio choose **File > Examples > Motor control > Stepper phase current control**. An AI assistant uses `get_example` with the key `control_stepper`.
2. Press **Run** and confirm that you trust the program. It simulates 14 ms and can take up to about 330 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 20.1 rad/s (16.8 to 23.2)
- Current sensor signal (AmpA, pin OUT): 1.56 V (1.46 to 1.77)
- Current sensor signal (AmpB, pin OUT): 1.7 V (1.46 to 1.85)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Switching frequency:** 21 kHz, so one period takes 47.6 µs. The winding of the motor smooths the current within that time. It is above what people hear, so the motor does not whistle.
- **Noise filter:** Cfilt, Lfilt, Chf, Cpe keep the switching noise off the supply cable. Calculated result: 8 dB below the limit for homes (CISPR 32 class B). The wires of your real layout change this, so it is only a first idea. The field around the cables is still 2 dB above its limit at 30 MHz. A real device needs a shielded motor cable or a slower edge.
- **Heat:** The hottest part for its limit is U2: about 41 °C, allowed are 125 °C, without a heat sink.
- **Ratings:** The most heavily used rating is the gate voltage of Q2A: 12 V of 16 V, 75 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 14 ms, in steps of at most 1 µs: at least 48 points in every switching period, and the edges are calculated finer. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Supply | - | The input supply of the whole circuit: 24 V. Everything else, also the controller, gets its power from here. | - |
| Cfilt | 10 µF | Part of the noise filter at the input: it keeps the noise of the switching away from the supply cable. With Lfilt (10 µH) it blocks everything well above 16 kHz. | Rating: 50 V voltage, 48 % used (24 V) in the tested run. |
| Lfilt | 10 µH | Coil of the noise filter at the input. It holds the switching noise back and lets the supply current through. With Cfilt (10 µF) it works above about 16 kHz, the circuit switches at 21 kHz. | Rating: 20 A peak current, 5 % used (971 mA) in the tested run. |
| Chf | 10 µF | Takes the fast part of the switching current. A small ceramic capacitor does that much better than the large Cin, whose inner resistance is higher. | Rating: 50 V voltage, 48 % used (24.1 V); 3 A ripple current, 6 % used (183 mA) in the tested run. |
| Cpe | 1 µF | Gives the noise that reaches the metal case over the winding and the heat sinks a short way back, so it does not travel along the cables. 1 µF is allowed here because the circuit runs on a safe low voltage. On the mains such a capacitor must stay very small. | - |
| Rpe | 1 MΩ | Keeps the metal case (net pe) from charging up. 1 MΩ is far too large to carry any useful current, so it changes nothing else. | - |
| Cin | 470 µF | Delivers the current pulses of the switches, so that the supply sees an almost steady current. | Rating: 35 V voltage, 69 % used (24.1 V); 3 A ripple current, 25 % used (745 mA) in the tested run. |
| U2 | LM7812 | Makes 12 V for the gate drivers from the input. MOSFETs of this kind are fully on at about 10 V, and their gates break above 16 V to 20 V, so 12 V is a good middle. | Heat: 312 mW, about 41 °C (allowed: 125 °C). |
| C12in | 330 nF | Sits at the input of the 12 V regulator. Its maker asks for about 330 nF there, so that the regulator does not swing. | Rating: 50 V voltage, 48 % used (24.1 V); 500 mA ripple current, 2 % used (12.3 mA) in the tested run. |
| C12, C33 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 48 % used (12 V) in the tested run. |
| U3 | TLV1117-33 | Makes the 3.3 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 80.6 mW, about 33 °C (allowed: 125 °C). |
| U1 | STM32F4DISCOVERY | Runs the control program and drives DriverA, DriverB, DriverC, DriverD. A ready board is used, because it can be bought and programmed as it is. | - |
| DriverA, DriverB, DriverC, DriverD | - | Makes strong gate signals from the weak signal of the controller. A controller pin gives 3.3 V or 5 V and a few milliamperes. The gates need about 12 V and a short, strong current. | - |
| RbootA, RbootB, RbootC, RbootD | 2.2 Ω | Limits the current that refills the bootstrap capacitor at each period, so that the supply of the driver does not dip. | Rating: 250 mW power, under 1 % used (62.3 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| BootDA, BootDB, BootDC, BootDD | STPS1H100 | Refills the bootstrap capacitor while the output wire is low, and blocks when the upper switch lifts that wire. It has to be fast and to hold the full voltage of the power stage. | Rating: 100 V reverse voltage, 24 % used (24.3 V) in the tested run. |
| BootCA, BootCB, BootCC, BootCD | 1 µF | Holds the voltage for the gate of the upper switch, whose source moves up and down. 1 µF is many times the charge one gate needs, so the voltage hardly falls until it is refilled in the next period. | Rating: 25 V voltage, 48 % used (11.9 V); 1 A ripple current, under 1 % used (6.85 mA) in the tested run. |
| Rg1A, Rg2A, Rg1B, Rg2B, Rg1C, Rg2C and more | 220 Ω | Sets how fast Q1A switches on. 220 Ω is slower than usual, on purpose: a quicker edge puts more noise on the cables. The price is a little more heat in Q1A. | Rating: 250 mW power, 2 % used (4.01 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Q1A, Q1B, Q1C, Q1D | - | Upper switch: it connects the output wire to the plus side. Its on-resistance of 22 mΩ keeps the loss while it is on small. | Rating: 16 V gate voltage, 74 % used (11.9 V); 55 V voltage, 45 % used (24.7 V) in the tested run. Heat: 71.1 mW, about 29 °C (allowed: 175 °C). Some values behind this are assumed, so it is only a first idea. |
| Q2A, Q2B, Q2C, Q2D | - | Lower switch: it connects the output wire to the minus side. Its on-resistance of 22 mΩ keeps the loss while it is on small. | Rating: 16 V gate voltage, 75 % used (12 V); 55 V voltage, 45 % used (24.7 V) in the tested run. Heat: 81.1 mW, about 30 °C (allowed: 175 °C). Some values behind this are assumed, so it is only a first idea. |
| RsnA, RsnB, RsnC, RsnD | 10 Ω | Damps the ringing of the wire at each switching edge, together with CsnA. A smaller value would let it ring on, a larger one would cut CsnA off. Together they react in 10 ns, much shorter than one switching period. | Rating: 1 W power, under 1 % used (2.78 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| CsnA, CsnB, CsnC, CsnD | 1 nF | Takes the ringing of the wire at each switching edge into RsnA, where it ends as a little heat. It is charged and emptied at each edge, so a larger value would only make more heat. | Rating: 50 V voltage, 50 % used (24.8 V); 500 mA ripple current, 3 % used (16.7 mA) in the tested run. |
| Dg1A, Dg2A, Dg1B, Dg2B, Dg1C, Dg2C and more | 1N5819 | Opens the quick way out for the gate, so that the MOSFET switches off faster than on. | Rating: 40 V reverse voltage, 37 % used (15 V) in the tested run. |
| Rgo1A, Rgo2A, Rgo1B, Rgo2B, Rgo1C, Rgo2C and more | 4.7 Ω | Switches the MOSFET off faster than on: the gate empties through this 4.7 Ω and its diode. That helps to keep both MOSFETs of a pair from being on together. | Rating: 250 mW power, under 1 % used (705 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| CdA, CdB, CdC, CdD | 1 µF | Sits right at the supply pin of the gate driver. The driver takes its gate current in short bursts, and those come from this capacitor, not from the regulator. | Rating: 25 V voltage, 48 % used (12 V) in the tested run. |
| RsA, RsB | 5 mΩ | Measures the current: every ampere gives 5 mV. AmpA makes that large enough for the controller. The value is small so that little is lost: 9.25 mW in the tested run. | Rating: 2 W power, under 1 % used (9.25 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| CampA, CampB | 100 nF | Sits right at the supply pin of the amplifier and covers its short current needs. 100 nF is the usual value for a chip that takes little current. | Rating: 16 V voltage, 21 % used (3.3 V) in the tested run. |
| AmpA, AmpB | INA240A1 current-sense amplifier | Makes the small voltage of the current shunt 20 times larger, so that the controller can read it. This type also ignores the fast jumps of a switched wire. | - |
| Motor | Nanotec ST4118L1804-A stepper motor | The motor that is driven. Two-phase hybrid stepper motor, NEMA 17, 1.8 A, 1.8° per step, 50 N cm holding torque. | - |
| Tacho | maxon DCT 22 DC tachometer (118909) | Measures the speed: 0.52 V for every 1000 rpm. | - |
| Rtacho | 10 kΩ | A light load for the output of the sensor or meter, so that its voltage is well defined. 10 kΩ takes almost no current, so the reading stays right. | Rating: 250 mW power, under 1 % used (1.01 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Generator | maxon RE 40 DC motor (148867) | A second machine on the same shaft. It works as a generator and loads the motor, like the brake on a test bench. Brushed DC motor, 24 V, 150 W. | - |
| Rload | 1 Ω | Loads the generator on the shaft. The electrical power it takes is the torque the motor has to deliver. A smaller value would load the motor more. | Rating: 10 W power, 2 % used (229 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. Heat: 229 mW, about 27 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |

## Parts
84 parts: IRLZ44N MOSFET × 8; 1N5819 × 8; LM5109B gate driver × 4; STPS1H100 × 4; INA240A1 current-sense amplifier × 2; DC supply; LM7812; TLV1117-33; Nanotec ST4118L1804-A stepper motor; maxon DCT 22 DC tachometer (118909); maxon RE 40 DC motor (148867); 29 resistors, 21 capacitors, 1 inductor; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Microstepping: stepper motor with controlled winding currents, on an STM32F4DISCOVERY (16 MHz HSI clock after reset).
One H-bridge per winding. One side switches at 20 kHz, the other side only gives the direction:
winding A: PA8/PA7 (TIM1 channel 1, 250 ns dead time) and PD2/PD3;  winding B: PA9/PB0 (channel 2) and PD4/PD5.
PA1, PA4: winding currents (INA240A1 on 5 mohm: 0.1 V per ampere around 1.65 V).
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
