# Wound field weakening

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-26.

## What it is
Synchronous motor with a field winding at 130 rad/s on a 150 V bus: with 1 A of field its own voltage uses up the bus. A voltage loop takes the field current down until the current loops have room again, at the same torque. A resistor in the free-wheeling path makes the field current fall in 15 ms instead of 30 ms. The supply comes in through a noise filter: film capacitors Cx1 and Cx2, a common mode choke Lcm (B82724J2222N021, 2.2 A) and the class Y2 capacitors Cy1 and Cy2 to earth (net pe), which hold back the noise from the motor winding to its frame. Two equal bus capacitors (Cbus, Cbus2) share the ripple current.

## How to use it
1. In the Studio choose **File > Examples > Motor control > Wound field weakening**. An AI assistant uses `get_example` with the key `control_wound_field_weakening`.
2. Press **Run** and confirm that you trust the program. It simulates 25 ms and can take up to about 260 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 129 rad/s
- Current sensor signal (SenseU, pin VIOUT): 2.55 V (2.49 to 2.59)
- Current sensor signal (SenseV, pin VIOUT): 2.54 V (2.48 to 2.64)
- Current sensor signal (Amp, pin OUT): 1.73 V

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Switching frequency:** 4.1 kHz, so one period takes 244 µs. The winding of the motor smooths the current within that time. It is low on purpose, because the switches lose power at every edge. The motor can be heard at this frequency.
- **Noise filter:** Cx1, Lcm, Cx2, Cy1, Cy2 keep the switching noise off the supply cable. Calculated result: 30 dB below the limit for homes (CISPR 32 class B). The wires of your real layout change this, so it is only a first idea. The field around the cables is still 26 dB above its limit at 30 MHz. A real device needs a shielded motor cable or a slower edge.
- **Heat:** The hottest part for its limit is Rdis: about 103 °C, allowed are 155 °C, without a heat sink. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the power of Rdis: 7.76 W of 10 W, 78 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 25 ms, in steps of at most 20 µs: at least 12 points in every switching period, and the edges are calculated finer. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Supply | - | The input supply of the whole circuit: 150 V. Everything else, also the controller, gets its power from here. | - |
| Cbus2, Cbus | 100 µF | Steadies the DC bus of the inverter: it covers the current pulses of the switches. Two in parallel share the pulsing current. | Rating: 450 V voltage, 34 % used (154 V); 1 A ripple current, 13 % used (132 mA) in the tested run. |
| Cx1, Cx2 | 1 µF | Part of the noise filter at the input: it keeps the noise of the switching away from the supply cable. | Rating: 630 V voltage, 24 % used (150 V) in the tested run. |
| Lcm | Common mode choke B82724J2222N021 | Holds back the noise that leaves on all supply wires together over earth. The normal current flows forth and back, so its fields cancel and the choke lets it pass. | - |
| Cy1, Cy2 | 4.7 nF | Gives the noise that reaches the metal case over the winding and the heat sinks a short way back, so it does not travel along the cables. It is a class Y2 part and small (4.7 nF), because only a tiny current may flow to earth. | Rating: 400 V voltage, 36 % used (145 V) in the tested run. |
| Rpe | 1 MΩ | Keeps the metal case (net pe) from charging up. 1 MΩ is far too large to carry any useful current, so it changes nothing else. | Rating: 250 mW power, under 1 % used (133 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Aux | MEAN WELL IRM-10-15 supply module | Makes 15 V for the control side directly from the high bus voltage. It is a ready, isolated module, which is safer than building this small supply again. | - |
| C15 | 47 µF | Smooths the output of the small supply and keeps its regulator stable. 47 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 60 % used (15 V) in the tested run. |
| U2 | LM7812 | Makes 12 V for the control side from the input. | Heat: 217 mW, about 36 °C (allowed: 125 °C). |
| C12, C33, C5 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 48 % used (12 V) in the tested run. |
| U3 | TLV1117-33 | Makes the 3.3 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 80 mW, about 33 °C (allowed: 125 °C). |
| U1 | STM32F4DISCOVERY | Runs the control program and drives Inverter. A ready board is used, because it can be bought and programmed as it is. | - |
| Rb1 | 1.5 MΩ | Upper half of a voltage divider with Rb2. It divides the voltage by 151, so that the part that measures it gets only a few volts. The large value wastes little: 662 nA per volt. | Rating: 250 mW power, 6 % used (14.8 mW) in the tested run. |
| Rb2 | 10 kΩ | Lower half of the voltage divider with Rb1. The two values together set the ratio: the voltage is divided by 151. | Rating: 250 mW power, under 1 % used (98.5 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Cb | 1 nF | Smooths the measured signal together with Rb1: they let changes slower than about 16 kHz through and stop only short spikes, so the measurement is hardly delayed. | Rating: 16 V voltage, 6 % used (1.02 V) in the tested run. |
| Rsd | 10 kΩ | Holds the enable wire of the inverter high. The module can then pull it down to report a fault, and the controller sees it. | Rating: 250 mW power, under 1 % used (43.3 pW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Csd | 1 nF | Keeps short spikes from being seen as a fault. | Rating: 16 V voltage, 21 % used (3.34 V) in the tested run. |
| Inverter | STGIPN3H60-E inverter module | All six switches of the inverter with their drivers and protection in one part, made for bus voltages of a few hundred volts. That is safer and smaller than 20 single parts. | - |
| CbootU, CbootV, CbootW | 1 µF | Holds the voltage for the gate of the upper switch, whose source moves up and down. 1 µF is many times the charge one gate needs, so the voltage hardly falls until it is refilled in the next period. | Rating: 25 V voltage, 72 % used (18 V) in the tested run. |
| Rs | 100 mΩ | Measures the current: every ampere gives 100 mV. The controller or the protection reads it. The value is small so that little is lost: 56.1 mW in the tested run. | Rating: 2 W power, 3 % used (56.1 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. Heat: 56.1 mW, about 28 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Rtrip | 1 kΩ | Brings the voltage of the current shunt to the protection input of the inverter module, which switches everything off by itself when the current is too high. | Rating: 250 mW power, under 1 % used (49.2 nW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Ctrip | 1 nF | Lets the protection ignore the short current spike at each switching edge: with Rtrip it waits about 1 µs, still short enough to save the switches. | Rating: 16 V voltage, 3 % used (505 mV) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Motor | EM Brno SVY 132M-4 wound-field synchronous machine | The motor that is driven. Synchronous machine with a field winding on slip rings, 400 V, 20 A, 11 kW, 1500 rpm, field up to 5 A. | - |
| Tacho | maxon DCT 22 DC tachometer (118909) | Measures the speed: 0.52 V for every 1000 rpm. | - |
| Rtacho | 10 kΩ | A light load for the output of the sensor or meter, so that its voltage is well defined. 10 kΩ takes almost no current, so the reading stays right. | Rating: 250 mW power, under 1 % used (41.1 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Generator | maxon RE 40 DC motor (148867) | A second machine on the same shaft. It works as a generator and loads the motor, like the brake on a test bench. Brushed DC motor, 24 V, 150 W. | - |
| Rload | 1 Ω | Loads the generator on the shaft. The electrical power it takes is the torque the motor has to deliver. A smaller value would load the motor more. | Rating: 15 W power, 60 % used (9.04 W) in the tested run. Heat: 9.04 W, about 85 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| U4 | TLV1117-50 | Makes the 5 V for the parts that need 5 V. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 200 mW, about 44 °C (allowed: 125 °C). |
| SenseU, SenseV | ACS724-20AB isolated current sensor | Measures the current with full isolation between the power wire and the controller. That is needed here because the wire is at bus voltage. | - |
| CfU, CfV | 1 nF | Sets the bandwidth of the current sensor, so that switching spikes do not reach the controller. | Rating: 16 V voltage, 18 % used (2.84 V) in the tested run. |
| Angle | TLE5501 angle sensor | Measures the angle of the shaft. The controller needs it to put the current in the right place of the turn. | - |
| Csin, Ccos | 1 nF | Keeps switching spikes out of the angle signal. 1 nF is small, so the angle is not delayed. | Rating: 16 V voltage, 14 % used (2.18 V) in the tested run. |
| Rfield | 5 mΩ | Measures the current in the field winding: every ampere gives 5 mV. | Rating: 2 W power, under 1 % used (3.88 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Camp | 100 nF | Sits right at the supply pin of the amplifier and covers its short current needs. 100 nF is the usual value for a chip that takes little current. | Rating: 16 V voltage, 21 % used (3.3 V) in the tested run. |
| Amp | INA240A1 current-sense amplifier | Makes the small voltage of the current shunt 20 times larger, so that the controller can read it. This type also ignores the fast jumps of a switched wire. | - |
| Qf | - | Sets the current of the field winding by switching it quickly. | Rating: 55 V voltage, 55 % used (30.1 V); 16 V gate voltage, 1 % used (204 mV) in the tested run. |
| RgQf | 100 Ω | Limits the current of the controller pin while the gate fills. The pin drives this MOSFET directly, because it switches slowly or seldom. | Rating: 250 mW power, under 1 % used (7.72e-15 W) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RpdQf | 100 kΩ | Keeps the switch off while nothing drives its gate, for example during the start. 100 kΩ is small enough to hold the gate and large enough not to load the driver. | Rating: 250 mW power, under 1 % used (9.42 nW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Df | MUR460 | Gives the current of the winding a way to go on when the switch opens. Without it the voltage would rise until something breaks. | Heat: 1.07 W, about 89 °C (allowed: 175 °C). Some values behind this are assumed, so it is only a first idea. |
| Rdis | 10 Ω | Takes up the energy of the field winding when it is switched off. A larger value empties it faster but gives a higher voltage peak. | Rating: 10 W power, 78 % used (7.76 W) in the tested run. Heat: 7.76 W, about 103 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |

## Parts
50 parts: ACS724-20AB isolated current sensor × 2; DC supply; Common mode choke B82724J2222N021; MEAN WELL IRM-10-15 supply module; LM7812; TLV1117-33; STGIPN3H60-E inverter module; EM Brno SVY 132M-4 wound-field synchronous machine; maxon DCT 22 DC tachometer (118909); maxon RE 40 DC motor (148867); TLV1117-50; TLE5501 angle sensor; INA240A1 current-sense amplifier; IRLZ44N MOSFET; MUR460; 12 resistors, 21 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Torque control with field weakening: synchronous motor with field winding, field-oriented control, on an STM32F4DISCOVERY (16 MHz HSI clock after reset).
TIM1: PA8/PA7 phase U, PA9/PB0 phase V, PA10/PB1 phase W, 4 kHz, 2 us dead time. The lower inputs of the module are active low.
PB12: shutdown input of the module.  PA1: bus voltage through a divider of 1:151.
PA2, PA3: sine and cosine of the shaft angle (TLE5501).  PA4, PA5: currents of phase U and V (ACS724, 0.1 V per ampere around 2.5 V).
PB4: field transistor, 8 kHz.  PA6: field current (INA240A1 on 5 mohm, 0.1 V per ampere around 1.65 V).
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
