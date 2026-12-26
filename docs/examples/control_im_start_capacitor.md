# Induction motor switched start capacitor

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-26.

## What it is
Single-phase motor with a start capacitor that a triac switches off once the motor runs. The triac and the neutral wire sit on the +15 V rail, so the gate current flows out of the triac and 50 mA are enough. The electronics are connected to the mains: not safe to touch.

## How to use it
1. In the Studio choose **File > Examples > Motor control > Induction motor switched start capacitor**. An AI assistant uses `get_example` with the key `control_im_start_capacitor`.
2. Press **Run** and confirm that you trust the program. It simulates 250 ms and can take up to about 25 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 187 rad/s
- Voltage at Cstart, pin P: 13.6 V (-212 to 243)
- Voltage at Q1, pin B: 0 V

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Heat:** The hottest part for its limit is Rbleed: about 93 °C, allowed are 155 °C, without a heat sink. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the power of Rbleed: 2.03 W of 3 W, 68 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 250 ms, in steps of at most 50 µs. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Mains | - | The input: 115 V, 60 Hz. This is mains voltage: dangerous to touch in a real build. | - |
| Aux | MEAN WELL IRM-10-15 supply module | Makes 15 V for the control side directly from the high bus voltage. It is a ready, isolated module, which is safer than building this small supply again. | - |
| C15 | 470 µF | Smooths the output of the small supply and keeps its regulator stable. 470 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 60 % used (15 V) in the tested run. |
| U2 | LM7812 | Makes 12 V for the control side from the input. | Heat: 135 mW, about 32 °C (allowed: 125 °C). |
| C12, C33 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 48 % used (12 V) in the tested run. |
| U3 | TLV1117-33 | Makes the 3.3 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 60 mW, about 31 °C (allowed: 125 °C). |
| U1 | STM32F4DISCOVERY | Runs the control program. A ready board is used, because it can be bought and programmed as it is. | - |
| Rb | 470 Ω | Limits the base current of the transistor to what the controller pin can give. | Rating: 250 mW power, under 1 % used (1.06e-19 W) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Q1 | 2N2222 | A small transistor that makes the weak controller signal stronger for the next part. | - |
| Rg | 120 Ω | Limits the gate current to what the part and the controller pin can take (120 Ω). | Rating: 2 W power, under 1 % used (1.08e-19 W) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rgt | 1 kΩ | Holds the gate at rest, so that noise on the wire cannot switch the part on by accident. | Rating: 250 mW power, under 1 % used (9.01e-19 W) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Cstart | 180 µF | Shifts the current of the second winding during the start, which gives the motor its starting torque. It is switched off afterwards. | Rating: 350 V voltage, 60 % used (209 V) in the tested run. |
| Rbleed | 15 kΩ | Empties the start capacitor after the start, so that it is ready for the next one and safe to touch. | Rating: 3 W power, 68 % used (2.03 W) in the tested run. Heat: 2.03 W, about 93 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Triac | BTA16-600B | Switches alternating current in both directions. The moment of the gate pulse in each half wave sets how much power gets through. | - |
| Rsn | 100 Ω | Damps the voltage peak when the current is cut off, together with Csn (100 nF). | Rating: 2 W power, under 1 % used (3.67 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Csn | 100 nF | Takes the ringing of the wire at each switching edge into Rsn, where it ends as a little heat. | Rating: 630 V voltage, 66 % used (414 V); 500 mA ripple current, 1 % used (6.05 mA) in the tested run. |
| Rf | 1 kΩ | Smooths the measured signal together with Cf: they let changes slower than about 1.6 kHz through and stop faster noise. | Rating: 250 mW power, under 1 % used (25 nW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Cf | 100 nF | Smooths the measured signal together with Rf: they let changes slower than about 1.6 kHz through and stop faster noise. | Rating: 16 V voltage, 6 % used (1.01 V) in the tested run. |
| Motor | Century C236 single-phase motor | The motor that is driven. Single-phase capacitor-start induction motor, 115 V, 60 Hz, 1/3 hp (250 W), 1725 rpm, 5.2 A. | - |
| Tacho | maxon DCT 22 DC tachometer (118909) | Measures the speed: 0.52 V for every 1000 rpm. | - |
| Rtacho | 10 kΩ | A light load for the output of the sensor or meter, so that its voltage is well defined. 10 kΩ takes almost no current, so the reading stays right. | Rating: 250 mW power, under 1 % used (85.8 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Generator | maxon RE 40 DC motor (148867) | A second machine on the same shaft. It works as a generator and loads the motor, like the brake on a test bench. Brushed DC motor, 24 V, 150 W. | - |
| Rload | 1 Ω | Loads the generator on the shaft. The electrical power it takes is the torque the motor has to deliver. A smaller value would load the motor more. | Rating: 50 W power, 38 % used (18.9 W) in the tested run. Heat: 18.9 W, about 63 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |

## Parts
24 parts: AC power source; MEAN WELL IRM-10-15 supply module; LM7812; TLV1117-33; 2N2222; BTA16-600B; Century C236 single-phase motor; maxon DCT 22 DC tachometer (118909); maxon RE 40 DC motor (148867); 8 resistors, 6 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Start capacitor of a single-phase motor, switched by a triac, on an STM32F4DISCOVERY.
The triac connects the capacitor until the shaft reaches 1500 rpm, then the main winding runs the motor alone.
PA1: tachometer, 0.52 V per 1000 rpm.  PB13: base of the 2N2222 that pulls gate current out of the BTA16-600B.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
