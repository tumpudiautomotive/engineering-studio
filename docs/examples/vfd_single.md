# V/f drive on single-phase mains

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-26.

## What it is
Induction motor on an inverter fed from single-phase mains through a rectifier. Voltage and frequency rise together (constant V/f); the bus voltage shows the ripple of single-phase mains. The mains comes in through a noise filter: class X2 capacitors Cx1 and Cx2, a common mode choke Lcm (B82724J2222N021, 2.2 A) and class Y2 capacitors Cy3 and Cy4 to earth (net pe).

## How to use it
1. In the Studio choose **File > Examples > Motors and drives > V/f drive on single-phase mains**. An AI assistant uses `get_example` with the key `vfd_single`.
2. Press **Run** and confirm that you trust the program. It simulates 50 ms and can take up to about 205 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 30.7 rad/s (20.4 to 38.2)
- Voltage at Motor, pin U: 189 V (-2.76 to 300)
- Voltage at Rs, pin P: 0.0835 V (-0.293 to 0.347)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Switching frequency:** 2 kHz, so one period takes 500 µs. The winding of the motor smooths the current within that time. It is low on purpose, because the switches lose power at every edge. The motor can be heard at this frequency.
- **Noise filter:** Cx1, Lcm, Cx2, Cy3, Cy4, Cy1, Cy2 keep the switching noise off the supply cable. Calculated result: 17 dB below the limit for homes (CISPR 32 class B). The wires of your real layout change this, so it is only a first idea. The field around the cables is still 29 dB above its limit at 30 MHz. A real device needs a shielded motor cable or a slower edge.
- **Heat:** The hottest part for its limit is Rin: about 68 °C, allowed are 155 °C, without a heat sink. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the voltage of Cy1: 310 V of 400 V, 78 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 50 ms, in steps of at most 20 µs: at least 25 points in every switching period, and the edges are calculated finer. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Mains | - | The input: 230 V, 50 Hz. This is mains voltage: dangerous to touch in a real build. | - |
| Cx1, Cx2 | 470 nF | Part of the noise filter at the mains input: it short-circuits the noise between the wires. It must be a class X2 part, because it is always connected to the mains. | Rating: 630 V voltage, 52 % used (325 V); 3 A ripple current, 1 % used (33.4 mA) in the tested run. |
| Lcm | Common mode choke B82724J2222N021 | Holds back the noise that leaves on all supply wires together over earth. The normal current flows forth and back, so its fields cancel and the choke lets it pass. | - |
| Cy3, Cy4 | 2.2 nF | Gives the noise that reaches the metal case over the winding and the heat sinks a short way back, so it does not travel along the cables. It is a class Y2 part and small (2.2 nF), because only a tiny current may flow to earth. | Rating: 400 V voltage, 63 % used (252 V) in the tested run. |
| Rpe | 1 MΩ | Keeps the metal case (net pe) from charging up. 1 MΩ is far too large to carry any useful current, so it changes nothing else. | Rating: 250 mW power, 3 % used (7.59 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rin | 10 Ω | Limits the first rush of current into the empty bus capacitor to a value the rectifier can take. | Rating: 100 W power, 43 % used (42.7 W) in the tested run. Heat: 42.7 W, about 68 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| D1, D4, D2, D5 | MUR460 | Part of the mains rectifier: it lets the current through in one direction only. | Heat: 728 mW, about 69 °C (allowed: 175 °C). Some values behind this are assumed, so it is only a first idea. |
| Cy1, Cy2 | 4.7 nF | Connects the two isolated sides for noise only, so that it does not have to travel along the cables. | Rating: 400 V voltage, 78 % used (310 V) in the tested run. |
| Ry1, Ry2 | 1 MΩ | Gives a part that is switched off a defined voltage. Its value is so large that it takes almost no current. | Rating: 250 mW power, 12 % used (30.1 mW) in the tested run. |
| Cbus | 100 µF | Steadies the DC bus of the inverter: it covers the current pulses of the switches and bridges the time between two mains peaks. | Rating: 3 A ripple current, 74 % used (2.23 A); 450 V voltage, 69 % used (309 V) in the tested run. |
| Aux | MEAN WELL IRM-10-15 supply module | Makes 15 V for the control side directly from the high bus voltage. It is a ready, isolated module, which is safer than building this small supply again. | - |
| C15 | 47 µF | Smooths the output of the small supply and keeps its regulator stable. 47 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 60 % used (15 V) in the tested run. |
| U2 | LM7812 | Makes 12 V for the control side from the input. | Heat: 135 mW, about 32 °C (allowed: 125 °C). |
| C12, C33 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 48 % used (12 V) in the tested run. |
| U3 | TLV1117-33 | Makes the 3.3 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 60 mW, about 31 °C (allowed: 125 °C). |
| U1 | STM32F4DISCOVERY | Runs the control program and drives Inverter. A ready board is used, because it can be bought and programmed as it is. | - |
| Rb1 | 1.5 MΩ | Upper half of a voltage divider with Rb2. It divides the voltage by 151, so that the part that measures it gets only a few volts. The large value wastes little: 662 nA per volt. | Rating: 250 mW power, 19 % used (46.9 mW) in the tested run. |
| Rb2 | 10 kΩ | Lower half of the voltage divider with Rb1. The two values together set the ratio: the voltage is divided by 151. | Rating: 250 mW power, under 1 % used (313 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Cb | 1 nF | Smooths the measured signal together with Rb1: they let changes slower than about 16 kHz through and stop only short spikes, so the measurement is hardly delayed. | Rating: 16 V voltage, 13 % used (2.04 V) in the tested run. |
| Rsd | 10 kΩ | Holds the enable wire of the inverter high. The module can then pull it down to report a fault, and the controller sees it. | Rating: 250 mW power, under 1 % used (43.3 pW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Csd | 1 nF | Keeps short spikes from being seen as a fault. | Rating: 16 V voltage, 21 % used (3.3 V) in the tested run. |
| Inverter | STGIPN3H60-E inverter module | All six switches of the inverter with their drivers and protection in one part, made for bus voltages of a few hundred volts. That is safer and smaller than 20 single parts. | - |
| CbootU, CbootV, CbootW | 1 µF | Holds the voltage for the gate of the upper switch, whose source moves up and down. 1 µF is many times the charge one gate needs, so the voltage hardly falls until it is refilled in the next period. | Rating: 25 V voltage, 72 % used (18 V) in the tested run. |
| Rs | 100 mΩ | Measures the current: every ampere gives 100 mV. The controller or the protection reads it. The value is small so that little is lost: 357 mW in the tested run. | Rating: 2 W power, 18 % used (357 mW) in the tested run. Heat: 357 mW, about 43 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Rtrip | 1 kΩ | Brings the voltage of the current shunt to the protection input of the inverter module, which switches everything off by itself when the current is too high. | Rating: 250 mW power, under 1 % used (331 nW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Ctrip | 1 nF | Lets the protection ignore the short current spike at each switching edge: with Rtrip it waits about 1 µs, still short enough to save the switches. | Rating: 16 V voltage, 3 % used (527 mV) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Motor | Marathon 056H17T2011 induction motor | The motor that is driven. Three-phase induction motor for inverters, 230 V, 60 Hz, 1/4 hp (190 W), 1725 rpm, 1.0 A. | - |
| Tacho | maxon DCT 22 DC tachometer (118909) | Measures the speed: 0.52 V for every 1000 rpm. | - |
| Rtacho | 10 kΩ | A light load for the output of the sensor or meter, so that its voltage is well defined. 10 kΩ takes almost no current, so the reading stays right. | Rating: 250 mW power, under 1 % used (1.33 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Generator | maxon RE 40 DC motor (148867) | A second machine on the same shaft. It works as a generator and loads the motor, like the brake on a test bench. Brushed DC motor, 24 V, 150 W. | - |
| Rload | 1 Ω | Loads the generator on the shaft. The electrical power it takes is the torque the motor has to deliver. A smaller value would load the motor more. | Rating: 10 W power, 3 % used (290 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. Heat: 290 mW, about 28 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |

## Parts
41 parts: MUR460 × 4; AC power source; Common mode choke B82724J2222N021; MEAN WELL IRM-10-15 supply module; LM7812; TLV1117-33; STGIPN3H60-E inverter module; Marathon 056H17T2011 induction motor; maxon DCT 22 DC tachometer (118909); maxon RE 40 DC motor (148867); 11 resistors, 16 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Induction motor with constant V/f on single-phase mains on an STM32F4DISCOVERY (16 MHz HSI clock after reset).
TIM1: PA8/PA7 phase U, PA9/PB0 phase V, PA10/PB1 phase W, 2 kHz, 2 us dead time. The lower inputs of the module are active low.
PB12: shutdown input of the module.  PA1: bus voltage through a divider of 1:151.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
