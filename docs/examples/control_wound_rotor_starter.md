# Wound rotor starter

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-26.

## What it is
Starts a slip-ring motor with resistors in the rotor circuit. The program measures the speed and takes out the two sets of resistors one after the other with relays.

## How to use it
1. In the Studio choose **File > Examples > Motor control > Wound rotor starter**. An AI assistant uses `get_example` with the key `control_wound_rotor_starter`.
2. Press **Run** and confirm that you trust the program. It simulates 500 ms and can take up to about 30 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 88.2 rad/s (74.9 to 97.2)
- Voltage at Motor, pin RU: -0.0475 V (-3.7 to 0.703)
- Voltage at K1, pin COILN: 0.0097 V
- Voltage at K2, pin COILN: 0.00949 V (0.00747 to 0.0097)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Heat:** The hottest part for its limit is U2: about 68 °C, allowed are 125 °C, without a heat sink.
- **Ratings:** The most heavily used rating is the voltage of C15: 15 V of 25 V, 60 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 500 ms, in steps of at most 50 µs. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Mains | - | The input: 230 V, 50 Hz, three phases. This is mains voltage: dangerous to touch in a real build. | - |
| Aux | MEAN WELL IRM-10-15 supply module | Makes 15 V for the control side directly from the high bus voltage. It is a ready, isolated module, which is safer than building this small supply again. | - |
| C15 | 470 µF | Smooths the output of the small supply and keeps its regulator stable. 470 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 60 % used (15 V) in the tested run. |
| U2 | LM7812 | Makes 12 V for the control side from the input. | Heat: 857 mW, about 68 °C (allowed: 125 °C). |
| C12, C33 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 48 % used (12 V) in the tested run. |
| U3 | TLV1117-33 | Makes the 3.3 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 60 mW, about 31 °C (allowed: 125 °C). |
| Motor | SZUDe36a slip-ring motor (1.5 kW) | The motor that is driven. Three-phase motor with a wound rotor on three slip rings: 230 V per phase, 50 Hz, 4.1 A, 1.5 kW, 920 rpm. | - |
| Tacho | maxon DCT 22 DC tachometer (118909) | Measures the speed: 0.52 V for every 1000 rpm. | - |
| Rtacho | 10 kΩ | A light load for the output of the sensor or meter, so that its voltage is well defined. 10 kΩ takes almost no current, so the reading stays right. | Rating: 250 mW power, under 1 % used (14.5 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rf | 1 kΩ | Smooths the measured signal together with Cf: they let changes slower than about 1.6 kHz through and stop faster noise. | Rating: 250 mW power, under 1 % used (860 pW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Cf | 100 nF | Smooths the measured signal together with Rf: they let changes slower than about 1.6 kHz through and stop faster noise. | Rating: 16 V voltage, 3 % used (494 mV) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| U1 | STM32F4DISCOVERY | Runs the control program. A ready board is used, because it can be bought and programmed as it is. | - |
| RaU, RaV, RaW | 700 mΩ | Rotor resistor: it gives the motor more torque and less current at low speed. | Rating: 300 W power, 10 % used (29.7 W) in the tested run. Heat: 29.7 W, about 35 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| RbU, RbV, RbW | 1.5 Ω | Rotor resistor: it gives the motor more torque and less current at low speed. | Rating: 300 W power, under 1 % used (48.9 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| K1, K2 | Omron G7L-2A-TUB relay (12 V DC) | Bridges the rotor resistors during the start, one step after the other. | - |
| D1, D2 | 1N4007 | Part of the mains rectifier: it lets the current through in one direction only. A slow, robust type is right here, because the mains changes slowly. | - |
| Q1, Q2 | - | The main switch of the circuit. Its on-resistance of 22 mΩ keeps the loss while it is on small. | Rating: 55 V voltage, 23 % used (12.5 V); 16 V gate voltage, 21 % used (3.32 V) in the tested run. |
| RgQ1, RgQ2 | 100 Ω | Limits the current of the controller pin while the gate fills. The pin drives this MOSFET directly, because it switches slowly or seldom. | Rating: 250 mW power, under 1 % used (109 nW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RpdQ1, RpdQ2 | 100 kΩ | Keeps the switch off while nothing drives its gate, for example during the start. 100 kΩ is small enough to hold the gate and large enough not to load the driver. | Rating: 250 mW power, under 1 % used (109 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |

## Parts
29 parts: Omron G7L-2A-TUB relay (12 V DC) × 2; 1N4007 × 2; IRLZ44N MOSFET × 2; Three-phase AC power source; MEAN WELL IRM-10-15 supply module; LM7812; TLV1117-33; SZUDe36a slip-ring motor (1.5 kW); maxon DCT 22 DC tachometer (118909); 12 resistors, 4 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Rotor resistance starter for a slip-ring motor, on an STM32F4DISCOVERY.
PA1: tachometer, 0.52 V per 1000 rpm.  PB13, PB14: relays that take out the first and then the second set of resistors.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
