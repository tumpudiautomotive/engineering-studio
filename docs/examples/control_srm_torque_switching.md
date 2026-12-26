# SRM torque sharing (hard chop)

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-26.

## What it is
Torque control of a switched reluctance motor in which both switches chop. The current falls quickly because energy goes back to the supply, at the price of more ripple. The supply comes in through a noise filter: film capacitors Cx1 and Cx2, a common mode choke Lcm (B82724J2222N021, 2.2 A) and the class Y2 capacitors Cy1 and Cy2 to earth (net pe), which hold back the noise from the motor winding to its frame. Two equal bus capacitors (Cbus, Cbus2) share the ripple current.

## How to use it
1. In the Studio choose **File > Examples > Motor control > SRM torque sharing (hard chop)**. An AI assistant uses `get_example` with the key `control_srm_torque_switching`.
2. Press **Run** and confirm that you trust the program. It simulates 50 ms and can take up to about 240 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 11.2 rad/s (9.48 to 13)
- Voltage at RsA, pin P: 0 V
- Voltage at RsB, pin P: 0.0653 V (0 to 0.229)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Switching frequency:** 3.9 kHz, so one period takes 256 µs. The winding of the motor smooths the current within that time. It is low on purpose, because the switches lose power at every edge. The motor can be heard at this frequency.
- **Noise filter:** Cx1, Lcm, Cx2, Cy1, Cy2 keep the switching noise off the supply cable. Calculated result: 30 dB below the limit for homes (CISPR 32 class B). The wires of your real layout change this, so it is only a first idea. The field around the cables is still 28 dB above its limit at 30 MHz. A real device needs a shielded motor cable or a slower edge.
- **Heat:** The hottest part for its limit is U2: about 32 °C, allowed are 125 °C, without a heat sink.
- **Ratings:** The most heavily used rating is the voltage of Cbus2: 171 V of 250 V, 68 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 50 ms, in steps of at most 20 µs: at least 13 points in every switching period, and the edges are calculated finer. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Supply | - | The input supply of the whole circuit: 170 V. Everything else, also the controller, gets its power from here. | - |
| Cbus2, Cbus | 470 µF | Steadies the DC bus of the inverter: it covers the current pulses of the switches. Two in parallel share the pulsing current. | Rating: 250 V voltage, 68 % used (171 V); 3 A ripple current, 35 % used (1.04 A) in the tested run. |
| Cx1, Cx2 | 1 µF | Part of the noise filter at the input: it keeps the noise of the switching away from the supply cable. | Rating: 630 V voltage, 27 % used (170 V) in the tested run. |
| Lcm | Common mode choke B82724J2222N021 | Holds back the noise that leaves on all supply wires together over earth. The normal current flows forth and back, so its fields cancel and the choke lets it pass. | - |
| Cy1, Cy2 | 4.7 nF | Gives the noise that reaches the metal case over the winding and the heat sinks a short way back, so it does not travel along the cables. It is a class Y2 part and small (4.7 nF), because only a tiny current may flow to earth. | Rating: 400 V voltage, 42 % used (170 V) in the tested run. |
| Rpe | 1 MΩ | Keeps the metal case (net pe) from charging up. 1 MΩ is far too large to carry any useful current, so it changes nothing else. | Rating: 250 mW power, under 1 % used (6.6 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Aux | MEAN WELL IRM-10-15 supply module | Makes 15 V for the control side directly from the high bus voltage. It is a ready, isolated module, which is safer than building this small supply again. | - |
| C15 | 47 µF | Smooths the output of the small supply and keeps its regulator stable. 47 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 60 % used (15 V) in the tested run. |
| U2 | LM7812 | Makes 12 V for the control side from the input. | Heat: 138 mW, about 32 °C (allowed: 125 °C). |
| C12, C33 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 48 % used (12 V) in the tested run. |
| U3 | TLV1117-33 | Makes the 3.3 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 70 mW, about 32 °C (allowed: 125 °C). |
| U1 | STM32F4DISCOVERY | Runs the control program and drives Lower, Upper. A ready board is used, because it can be bought and programmed as it is. | - |
| Rsd | 10 kΩ | Holds the enable wire of the inverter high. The module can then pull it down to report a fault, and the controller sees it. | Rating: 250 mW power, under 1 % used (20.7 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Csd | 1 nF | Keeps short spikes from being seen as a fault. | Rating: 16 V voltage, 18 % used (2.84 V) in the tested run. |
| Upper | STGIPN3H60-E inverter module | The upper switches for the windings, with their drivers and protection in one part. The winding sits between an upper and a lower switch, because this motor needs current in one direction only. | - |
| Lower | STGIPN3H60-E inverter module | The lower switches for the windings, with their drivers and protection in one part. The winding sits between an upper and a lower switch, because this motor needs current in one direction only. | - |
| RbootA, RbootB, RbootC | 10 Ω | Limits the current that refills the bootstrap capacitor at each period, so that the supply of the driver does not dip. | Rating: 250 mW power, under 1 % used (402 nW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| DbootA, DbootB, DbootC | MUR460 | Refills the bootstrap capacitor while the output wire is low, and blocks when the upper switch lifts that wire. It has to be fast and to hold the full voltage of the power stage. | - |
| CbootA, CbootB, CbootC | 2.2 µF | Holds the voltage for the gate of the upper switch, whose source moves up and down. 2.2 µF is many times the charge one gate needs, so the voltage hardly falls until it is refilled in the next period. | Rating: 25 V voltage, 66 % used (16.5 V) in the tested run. |
| RsA, RsB, RsC | 100 mΩ | Measures the current: every ampere gives 100 mV. The controller or the protection reads it. The value is small so that little is lost: 551 nW in the tested run. | Rating: 2 W power, 8 % used (169 mW) in the tested run. Heat: 169 mW, about 33 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| RfA, RfB, RfC | 1 kΩ | Upper half of a voltage divider with RsA. It divides the voltage by 10000, so that the part that measures it gets only a few volts. The large value wastes little: 1 mA per volt. | Rating: 250 mW power, under 1 % used (1.38e-15 W) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| CfA, CfB, CfC | 4.7 nF | Smooths the measured signal together with RfA: they let changes slower than about 34 kHz through and stop only short spikes, so the measurement is hardly delayed. | Rating: 16 V voltage, under 1 % used (487 µV) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RtA, RtB, RtC | 1 kΩ | Brings the voltage of the current shunt to the protection input of the inverter module, which switches everything off by itself when the current is too high. | Rating: 250 mW power, under 1 % used (3.26 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Ctrip | 1 nF | Lets the protection ignore the short current spike at each switching edge. | Rating: 16 V voltage, under 1 % used (133 mV) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Motor | 12/8 switched reluctance motor (TI SPRA420) | The motor that is driven. Three-phase switched reluctance motor, 12 stator and 8 rotor teeth, 170 V DC bus, 4 A per phase. | - |
| Angle | TLE5501 angle sensor | Measures the angle of the shaft. The controller needs it to put the current in the right place of the turn. | - |
| Csin, Ccos | 1 nF | Keeps switching spikes out of the angle signal. 1 nF is small, so the angle is not delayed. | Rating: 16 V voltage, 14 % used (2.18 V) in the tested run. |
| Generator | maxon RE 40 DC motor (148867) | A second machine on the same shaft. It works as a generator and loads the motor, like the brake on a test bench. Brushed DC motor, 24 V, 150 W. | - |
| Rload | 1 Ω | Loads the generator on the shaft. The electrical power it takes is the torque the motor has to deliver. A smaller value would load the motor more. | Rating: 25 W power, under 1 % used (50.9 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. Heat: 50.9 mW, about 25 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |

## Parts
48 parts: MUR460 × 3; STGIPN3H60-E inverter module × 2; DC supply; Common mode choke B82724J2222N021; MEAN WELL IRM-10-15 supply module; LM7812; TLV1117-33; 12/8 switched reluctance motor (TI SPRA420); TLE5501 angle sensor; maxon RE 40 DC motor (148867); 15 resistors, 19 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Torque control, both switches chop: 12/8 switched reluctance motor on an STM32F4DISCOVERY (16 MHz HSI clock after reset).
Every phase has an upper switch (PB3, PB4, PB5) and a lower one (PC6, PC7, PC8, active low) and two diodes.
Both on: +170 V, the current rises.  Lower only: 0 V, it falls slowly.  Both off: -170 V, it falls fast.
PA1, PA4, PA5: phase currents, 0.1 ohm to ground.  PA2, PA3: sine and cosine of the shaft angle (TLE5501).
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
