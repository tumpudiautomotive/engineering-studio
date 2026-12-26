# Stepper motor, full steps

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-26.

## What it is
Moves a stepper motor ten full steps of 1.8 degrees and then holds it. Two H-bridges switch both windings from an STM32 board.

## How to use it
1. In the Studio choose **File > Examples > Motors and drives > Stepper motor, full steps**. An AI assistant uses `get_example` with the key `machine_stepper`.
2. Press **Run** and confirm that you trust the program. It simulates 160 ms and can take up to about 30 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 0.0364 rad/s (-2.49 to 2.36)
- Voltage at Motor, pin AP: 8.9 V (8.62 to 9.09)
- Voltage at Motor, pin BP: 8.9 V (8.6 to 9.21)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Heat:** The hottest part for its limit is Ra: about 85 °C, allowed are 155 °C, without a heat sink. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the gate voltage of Q2A: 12 V of 16 V, 75 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 160 ms, in steps of at most 50 µs. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Supply | - | The input supply of the whole circuit: 12 V. Everything else, also the controller, gets its power from here. | - |
| Cin | 470 µF | Delivers the current pulses of the switches, so that the supply sees an almost steady current. | Rating: 35 V voltage, 34 % used (12 V) in the tested run. |
| U3 | TLV1117-33 | Makes the 3.3 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 60 mW, about 31 °C (allowed: 125 °C). |
| C33 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 10 V voltage, 33 % used (3.3 V) in the tested run. |
| U1 | STM32F4DISCOVERY | Runs the control program and drives DriverA, DriverB, DriverC, DriverD. A ready board is used, because it can be bought and programmed as it is. | - |
| DriverA, DriverB, DriverC, DriverD | - | Makes strong gate signals from the weak signal of the controller. A controller pin gives 3.3 V or 5 V and a few milliamperes. The gates need about 12 V and a short, strong current. | - |
| RbootA, RbootB, RbootC, RbootD | 2.2 Ω | Limits the current that refills the bootstrap capacitor at each period, so that the supply of the driver does not dip. | Rating: 250 mW power, under 1 % used (6.57 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| BootDA, BootDB, BootDC, BootDD | STPS1H100 | Refills the bootstrap capacitor while the output wire is low, and blocks when the upper switch lifts that wire. It has to be fast and to hold the full voltage of the power stage. | Rating: 100 V reverse voltage, 12 % used (12.2 V) in the tested run. |
| BootCA, BootCB, BootCC, BootCD | 1 µF | Holds the voltage for the gate of the upper switch, whose source moves up and down. 1 µF is many times the charge one gate needs, so the voltage hardly falls until it is refilled in the next period. | Rating: 25 V voltage, 46 % used (11.6 V) in the tested run. |
| Rg1A, Rg2A, Rg1B, Rg2B, Rg1C, Rg2C and more | 100 Ω | Sets how fast Q1A switches on. 100 Ω slows the edge, which lowers the noise. The price is a little more heat in Q1A. | Rating: 250 mW power, under 1 % used (5.63 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Q1A, Q1B, Q1C, Q1D | - | Upper switch: it connects the output wire to the plus side. Its on-resistance of 22 mΩ keeps the loss while it is on small. | Rating: 16 V gate voltage, 72 % used (11.5 V); 55 V voltage, 23 % used (12.6 V) in the tested run. |
| Q2A, Q2B, Q2C, Q2D | - | Lower switch: it connects the output wire to the minus side. Its on-resistance of 22 mΩ keeps the loss while it is on small. | Rating: 16 V gate voltage, 75 % used (12 V); 55 V voltage, 23 % used (12.7 V) in the tested run. Heat: 67.5 mW, about 29 °C (allowed: 175 °C). Some values behind this are assumed, so it is only a first idea. |
| RsnA, RsnB, RsnC, RsnD | 10 Ω | Damps the voltage peak when the current is cut off, together with CsnA (1 nF). | Rating: 1 W power, under 1 % used (3.18 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| CsnA, CsnB, CsnC, CsnD | 1 nF | Takes the ringing of the wire at each switching edge into RsnA, where it ends as a little heat. | Rating: 50 V voltage, 25 % used (12.7 V) in the tested run. |
| Dg1A, Dg2A, Dg1B, Dg2B, Dg1C, Dg2C and more | 1N5819 | Opens the quick way out for the gate, so that the MOSFET switches off faster than on. | Rating: 40 V reverse voltage, 28 % used (11.2 V) in the tested run. |
| Rgo1A, Rgo2A, Rgo1B, Rgo2B, Rgo1C, Rgo2C and more | 4.7 Ω | Switches the MOSFET off faster than on: the gate empties through this 4.7 Ω and its diode. That helps to keep both MOSFETs of a pair from being on together. | Rating: 250 mW power, under 1 % used (1.66 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Ra, Rb | 5.1 Ω | In series with the winding of the motor. 5.1 Ω limits its current to what the motor is made for. | Rating: 25 W power, 60 % used (15.1 W) in the tested run. Heat: 15.1 W, about 85 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Motor | Nanotec ST4118L1804-A stepper motor | The motor that is driven. Two-phase hybrid stepper motor, NEMA 17, 1.8 A, 1.8° per step, 50 N cm holding torque. | - |
| Tacho | maxon DCT 22 DC tachometer (118909) | Measures the speed: 0.52 V for every 1000 rpm. | - |
| Rtacho | 10 kΩ | A light load for the output of the sensor or meter, so that its voltage is well defined. 10 kΩ takes almost no current, so the reading stays right. | Rating: 250 mW power, under 1 % used (99 nW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Generator | maxon RE 40 DC motor (148867) | A second machine on the same shaft. It works as a generator and loads the motor, like the brake on a test bench. Brushed DC motor, 24 V, 150 W. | - |
| Rload | 1 Ω | Loads the generator on the shaft. The electrical power it takes is the torque the motor has to deliver. A smaller value would load the motor more. | Rating: 10 W power, under 1 % used (22.5 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |

## Parts
68 parts: IRLZ44N MOSFET × 8; 1N5819 × 8; LM5109B gate driver × 4; STPS1H100 × 4; DC supply; TLV1117-33; Nanotec ST4118L1804-A stepper motor; maxon DCT 22 DC tachometer (118909); maxon RE 40 DC motor (148867); 28 resistors, 10 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Stepper motor, full steps with both phases on, on an STM32F4DISCOVERY.
One H-bridge per phase.  PD0/PD1: upper and lower transistor of A+, PD2/PD3: A-, PD4/PD5: B+, PD6/PD7: B-.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
