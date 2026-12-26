# Linear induction measured force

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-26.

## What it is
Linear induction motor that presses on a load cell, with a larger air gap than the program believes: the magnetising inductance and the force are 12 % lower. The program reads the load cell and adds what is missing. The supply comes in through a noise filter: film capacitors Cx1 and Cx2, a common mode choke Lcm (B82724J2222N021, 2.2 A) and the class Y2 capacitors Cy1 and Cy2 to earth (net pe), which hold back the noise from the motor winding to its frame. Two equal bus capacitors (Cbus, Cbus2) share the ripple current.

## How to use it
1. In the Studio choose **File > Examples > Motor control > Linear induction measured force**. An AI assistant uses `get_example` with the key `control_linear_induction_force_feedback`.
2. Press **Run** and confirm that you trust the program. It simulates 42 ms and can take up to about 335 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 0 m/s (0 to 0.000813)
- Voltage at Rforce, pin N: 2.1 V
- Current sensor signal (SenseU, pin VIOUT): 2.41 V (2.26 to 2.62)
- Current sensor signal (SenseV, pin VIOUT): 2.38 V (2.25 to 2.57)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Switching frequency:** 4 kHz, so one period takes 250 µs. The winding of the motor smooths the current within that time. It is low on purpose, because the switches lose power at every edge. The motor can be heard at this frequency.
- **Noise filter:** Cx1, Lcm, Cx2, Cy1, Cy2, Cfilt keep the switching noise off the supply cable. Calculated result: 20 dB below the limit for homes (CISPR 32 class B). The wires of your real layout change this, so it is only a first idea. The field around the cables is still 30 dB above its limit at 30 MHz. A real device needs a shielded motor cable or a slower edge.
- **Heat:** The hottest part for its limit is U4: about 54 °C, allowed are 125 °C, without a heat sink.
- **Ratings:** The most heavily used rating is the voltage of Cy1: 323 V of 400 V, 81 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 42 ms, in steps of at most 20 µs: at least 12 points in every switching period, and the edges are calculated finer. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Supply | - | The input supply of the whole circuit: 325 V. Everything else, also the controller, gets its power from here. | - |
| Cbus2, Cbus | 100 µF | Steadies the DC bus of the inverter: it covers the current pulses of the switches. Two in parallel share the pulsing current. | Rating: 450 V voltage, 72 % used (325 V); 1 A ripple current, 45 % used (451 mA) in the tested run. |
| Cx1, Cx2 | 1 µF | Part of the noise filter at the input: it keeps the noise of the switching away from the supply cable. | Rating: 630 V voltage, 52 % used (325 V) in the tested run. |
| Lcm | Common mode choke B82724J2222N021 | Holds back the noise that leaves on all supply wires together over earth. The normal current flows forth and back, so its fields cancel and the choke lets it pass. | - |
| Cy1, Cy2 | 4.7 nF | Gives the noise that reaches the metal case over the winding and the heat sinks a short way back, so it does not travel along the cables. It is a class Y2 part and small (4.7 nF), because only a tiny current may flow to earth. | Rating: 400 V voltage, 81 % used (323 V) in the tested run. There is little reserve: a stronger part would last longer. |
| Rpe | 1 MΩ | Keeps the metal case (net pe) from charging up. 1 MΩ is far too large to carry any useful current, so it changes nothing else. | Rating: 250 mW power, under 1 % used (66.4 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Aux | MEAN WELL IRM-10-15 supply module | Makes 15 V for the control side directly from the high bus voltage. It is a ready, isolated module, which is safer than building this small supply again. | - |
| C15 | 47 µF | Smooths the output of the small supply and keeps its regulator stable. 47 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 60 % used (15 V) in the tested run. |
| U2 | LM7812 | Makes 12 V for the control side from the input. | Heat: 260 mW, about 38 °C (allowed: 125 °C). |
| C12, C33, C5 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 48 % used (12 V) in the tested run. |
| U3 | TLV1117-33 | Makes the 3.3 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 80 mW, about 33 °C (allowed: 125 °C). |
| U1 | STM32F4DISCOVERY | Runs the control program and drives Inverter. A ready board is used, because it can be bought and programmed as it is. | - |
| Rb1 | 1.5 MΩ | Upper half of a voltage divider with Rb2. It divides the voltage by 151, so that the part that measures it gets only a few volts. The large value wastes little: 662 nA per volt. | Rating: 250 mW power, 28 % used (69.2 mW) in the tested run. Heat: 69.2 mW, about 53 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Rb2 | 10 kΩ | Lower half of the voltage divider with Rb1. The two values together set the ratio: the voltage is divided by 151. | Rating: 250 mW power, under 1 % used (461 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Cb | 1 nF | Smooths the measured signal together with Rb1: they let changes slower than about 16 kHz through and stop only short spikes, so the measurement is hardly delayed. | Rating: 16 V voltage, 13 % used (2.15 V) in the tested run. |
| Rsd | 10 kΩ | Holds the enable wire of the inverter high. The module can then pull it down to report a fault, and the controller sees it. | Rating: 250 mW power, under 1 % used (43.3 pW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Csd | 1 nF | Keeps short spikes from being seen as a fault. | Rating: 16 V voltage, 21 % used (3.3 V) in the tested run. |
| Inverter | STGIPN3H60-E inverter module | All six switches of the inverter with their drivers and protection in one part, made for bus voltages of a few hundred volts. That is safer and smaller than 20 single parts. | - |
| CbootU, CbootV, CbootW | 1 µF | Holds the voltage for the gate of the upper switch, whose source moves up and down. 1 µF is many times the charge one gate needs, so the voltage hardly falls until it is refilled in the next period. | Rating: 25 V voltage, 69 % used (17.2 V) in the tested run. |
| Rs | 100 mΩ | Measures the current: every ampere gives 100 mV. The controller or the protection reads it. The value is small so that little is lost: 255 mW in the tested run. | Rating: 2 W power, 13 % used (255 mW) in the tested run. Heat: 255 mW, about 38 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Rtrip | 1 kΩ | Brings the voltage of the current shunt to the protection input of the inverter module, which switches everything off by itself when the current is too high. | Rating: 250 mW power, under 1 % used (351 nW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Ctrip | 1 nF | Lets the protection ignore the short current spike at each switching edge: with Rtrip it waits about 1 µs, still short enough to save the switches. | Rating: 16 V voltage, 3 % used (527 mV) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Motor | Linear induction motor (Shiri and Shoulaie, 220 V) | The motor that is driven. Linear induction motor on an aluminium rail with a steel back, 220 V per phase, 50 Hz, 1.9 A, 4.95 m/s field speed. | - |
| U4 | TLV1117-50 | Makes the 5 V for the parts that need 5 V. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 300 mW, about 54 °C (allowed: 125 °C). |
| SenseU, SenseV | ACS724-20AB isolated current sensor | Measures the current with full isolation between the power wire and the controller. That is needed here because the wire is at bus voltage. | - |
| CfU, CfV | 1 nF | Sets the bandwidth of the current sensor, so that switching spikes do not reach the controller. | Rating: 16 V voltage, 17 % used (2.78 V) in the tested run. |
| Angle | TLE5501 angle sensor | Measures the angle of the shaft. The controller needs it to put the current in the right place of the turn. | - |
| Csin, Ccos | 1 nF | Keeps switching spikes out of the angle signal. 1 nF is small, so the angle is not delayed. | Rating: 16 V voltage, 14 % used (2.18 V) in the tested run. |
| Cell | burster 8523-5100 load cell (100 N) | Measures the force. | - |
| Force | INA240A4 current-sense amplifier | Makes the few millivolts of the load cell large enough for the controller. | - |
| Cforce | 100 nF | Sits right at the supply pin of the amplifier and covers its short current needs. 100 nF is the usual value for a chip that takes little current. | Rating: 16 V voltage, 21 % used (3.3 V) in the tested run. |
| Rforce | 1 kΩ | Smooths the measured signal together with Cfilt: they let changes slower than about 1.6 kHz through and weaken the 4 kHz of the switching to about 37 %. | Rating: 250 mW power, under 1 % used (2.45 nW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Cfilt | 100 nF | Smooths the measured signal together with Rforce: they let changes slower than about 1.6 kHz through and weaken the 4 kHz of the switching to about 37 %. | Rating: 16 V voltage, 14 % used (2.17 V) in the tested run. |

## Parts
43 parts: ACS724-20AB isolated current sensor × 2; DC supply; Common mode choke B82724J2222N021; MEAN WELL IRM-10-15 supply module; LM7812; TLV1117-33; STGIPN3H60-E inverter module; Linear induction motor (Shiri and Shoulaie, 220 V); TLV1117-50; TLE5501 angle sensor; burster 8523-5100 load cell (100 N); INA240A4 current-sense amplifier; 7 resistors, 22 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Force control with feedback (PA6: load cell through an INA240A4, 15 mV per newton around 1.65 V): linear induction motor, field-oriented control, on an STM32F4DISCOVERY (16 MHz HSI clock after reset).
TIM1: PA8/PA7 phase U, PA9/PB0 phase V, PA10/PB1 phase W, 4 kHz, 2 us dead time. The lower inputs of the module are active low.
PB12: shutdown input of the module.  PA1: bus voltage through a divider of 1:151.
PA2, PA3: sine and cosine of the track (TLE5501), one turn per 99 mm, the length of one pole pair.  PA4, PA5: currents of phase U and V (ACS724, 0.1 V per ampere around 2.5 V).
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
