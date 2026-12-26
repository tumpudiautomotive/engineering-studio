# DFIG power

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-26.

## What it is
Doubly-fed generator: a loop measures the power of the stator and moves the rotor current until 120 W flow to the mains.

## How to use it
1. In the Studio choose **File > Examples > Motor control > DFIG power**. An AI assistant uses `get_example` with the key `control_dfig_power`.
2. Press **Run** and confirm that you trust the program. It simulates 40 ms and can take up to about 295 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 108 rad/s
- Current sensor signal (AmpU, pin OUT): 1.57 V (1.52 to 1.59)
- Current sensor signal (AmpV, pin OUT): 1.44 V
- Current sensor signal (SenseU, pin VIOUT): 2.5 V (2.16 to 2.83)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Switching frequency:** 4 kHz, so one period takes 250 µs. The winding of the motor smooths the current within that time. It is low on purpose, because the switches lose power at every edge. The motor can be heard at this frequency.
- **Heat:** The hottest part for its limit is U4: about 44 °C, allowed are 125 °C, without a heat sink.
- **Ratings:** The most heavily used rating is the gate voltage of Q2W: 12 V of 16 V, 75 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 40 ms, in steps of at most 40 µs: at least 6 points in every switching period, and the edges are calculated finer. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Mains | - | The input: 230 V, 50 Hz, three phases. This is mains voltage: dangerous to touch in a real build. | - |
| U4 | TLV1117-50 | Makes the 5 V for the parts that need 5 V. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 200 mW, about 44 °C (allowed: 125 °C). |
| C5, C12, C33 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 48 % used (12 V) in the tested run. |
| U1 | STM32F4DISCOVERY | Runs the control program and drives DriverU, DriverV, DriverW. A ready board is used, because it can be bought and programmed as it is. | - |
| DriverU, DriverV, DriverW | - | Makes strong gate signals from the weak signal of the controller. A controller pin gives 3.3 V or 5 V and a few milliamperes. The gates need about 12 V and a short, strong current. | - |
| RbootU, RbootV, RbootW | 2.2 Ω | Limits the current that refills the bootstrap capacitor at each period, so that the supply of the driver does not dip. | Rating: 250 mW power, under 1 % used (238 nW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| BootDU, BootDV, BootDW | STPS1H100 | Refills the bootstrap capacitor while the output wire is low, and blocks when the upper switch lifts that wire. It has to be fast and to hold the full voltage of the power stage. | Rating: 100 V reverse voltage, 15 % used (15.2 V) in the tested run. |
| BootCU, BootCV, BootCW | 1 µF | Holds the voltage for the gate of the upper switch, whose source moves up and down. 1 µF is many times the charge one gate needs, so the voltage hardly falls until it is refilled in the next period. | Rating: 25 V voltage, 47 % used (11.6 V) in the tested run. |
| Rg1U, Rg2U, Rg1V, Rg2V, Rg1W, Rg2W | 100 Ω | Sets how fast Q1U switches on. 100 Ω slows the edge, which lowers the noise. The price is a little more heat in Q1U. | Rating: 250 mW power, under 1 % used (600 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Q1U, Q1V, Q1W | - | Upper switch: it connects the output wire to the plus side. Its on-resistance of 22 mΩ keeps the loss while it is on small. | Rating: 16 V gate voltage, 74 % used (11.8 V); 55 V voltage, 29 % used (15.7 V) in the tested run. Heat: 139 mW, about 34 °C (allowed: 175 °C). Some values behind this are assumed, so it is only a first idea. |
| Q2U, Q2V, Q2W | - | Lower switch: it connects the output wire to the minus side. Its on-resistance of 22 mΩ keeps the loss while it is on small. | Rating: 16 V gate voltage, 75 % used (12 V); 55 V voltage, 29 % used (15.7 V) in the tested run. |
| RsnU, RsnV, RsnW | 10 Ω | Damps the ringing of the wire at each switching edge, together with CsnU. A smaller value would let it ring on, a larger one would cut CsnU off. Together they react in 10 ns, much shorter than one switching period. | Rating: 1 W power, under 1 % used (394 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| CsnU, CsnV, CsnW | 1 nF | Takes the ringing of the wire at each switching edge into RsnU, where it ends as a little heat. It is charged and emptied at each edge, so a larger value would only make more heat. | Rating: 50 V voltage, 32 % used (15.8 V); 500 mA ripple current, 1 % used (6.58 mA) in the tested run. |
| Dg1U, Dg2U, Dg1V, Dg2V, Dg1W, Dg2W | 1N5819 | Opens the quick way out for the gate, so that the MOSFET switches off faster than on. | Rating: 40 V reverse voltage, 31 % used (12.4 V) in the tested run. |
| Rgo1U, Rgo2U, Rgo1V, Rgo2V, Rgo1W, Rgo2W | 4.7 Ω | Switches the MOSFET off faster than on: the gate empties through this 4.7 Ω and its diode. That helps to keep both MOSFETs of a pair from being on together. | Rating: 250 mW power, under 1 % used (106 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| CdU, CdV, CdW | 1 µF | Sits right at the supply pin of the gate driver. The driver takes its gate current in short bursts, and those come from this capacitor, not from the regulator. | Rating: 25 V voltage, 48 % used (12 V) in the tested run. |
| RsU, RsV | 5 mΩ | Measures the current: every ampere gives 5 mV. AmpU makes that large enough for the controller. The value is small so that little is lost: 3.75 mW in the tested run. | Rating: 2 W power, under 1 % used (3.75 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| CampU, CampV | 100 nF | Sits right at the supply pin of the amplifier and covers its short current needs. 100 nF is the usual value for a chip that takes little current. | Rating: 16 V voltage, 21 % used (3.3 V) in the tested run. |
| AmpU, AmpV | INA240A1 current-sense amplifier | Makes the small voltage of the current shunt 20 times larger, so that the controller can read it. This type also ignores the fast jumps of a switched wire. | - |
| Motor | SZUDe36a slip-ring motor (1.5 kW) | The motor that is driven. Three-phase motor with a wound rotor on three slip rings: 230 V per phase, 50 Hz, 4.1 A, 1.5 kW, 920 rpm. | - |
| Tacho | maxon DCT 22 DC tachometer (118909) | Measures the speed: 0.52 V for every 1000 rpm. | - |
| Rtacho | 10 kΩ | A light load for the output of the sensor or meter, so that its voltage is well defined. 10 kΩ takes almost no current, so the reading stays right. | Rating: 250 mW power, under 1 % used (28.4 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Angle | TLE5501 angle sensor | Measures the angle of the shaft. The controller needs it to put the current in the right place of the turn. | - |
| Csin, Ccos | 1 nF | Keeps switching spikes out of the angle signal. 1 nF is small, so the angle is not delayed. | Rating: 16 V voltage, 14 % used (2.18 V) in the tested run. |
| Aux | MEAN WELL IRM-10-15 supply module | Makes 15 V for the control side directly from the high bus voltage. It is a ready, isolated module, which is safer than building this small supply again. | - |
| C15 | 470 µF | Smooths the output of the small supply and keeps its regulator stable. 470 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 60 % used (15.1 V); 500 mA ripple current, 54 % used (271 mA) in the tested run. |
| U2 | LM7812 | Makes 12 V for the gate drivers from the input. MOSFETs of this kind are fully on at about 10 V, and their gates break above 16 V to 20 V, so 12 V is a good middle. | Heat: 225 mW, about 36 °C (allowed: 125 °C). |
| U3 | TLV1117-33 | Makes the 3.3 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 99 mW, about 34 °C (allowed: 125 °C). |
| Rmu, Rmv | 1 MΩ | Upper half of a voltage divider with Rgu. It divides the voltage by 607, so that the part that measures it gets only a few volts. The large value wastes little: 998 nA per volt. | Rating: 250 mW power, 21 % used (52.7 mW) in the tested run. Heat: 52.7 mW, about 46 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Rhu, Rhv | 3.3 kΩ | Lifts the measured mains voltage to the middle of the input range, so that the controller can read both half waves. | Rating: 250 mW power, under 1 % used (871 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rgu, Rgv | 3.3 kΩ | Lower half of the voltage divider with Rmu. The two values together set the ratio: the voltage is divided by 607. | Rating: 250 mW power, under 1 % used (866 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| SenseU, SenseV | ACS724-20AB isolated current sensor | Measures the current with full isolation between the power wire and the controller. That is needed here because the wire is at bus voltage. | - |
| Cflu, Cflv | 1 nF | Sets the bandwidth of the current sensor, so that switching spikes do not reach the controller. | Rating: 16 V voltage, 18 % used (2.84 V) in the tested run. |

## Parts
77 parts: IRLZ44N MOSFET × 6; 1N5819 × 6; LM5109B gate driver × 3; STPS1H100 × 3; INA240A1 current-sense amplifier × 2; ACS724-20AB isolated current sensor × 2; Three-phase AC power source; TLV1117-50; SZUDe36a slip-ring motor (1.5 kW); maxon DCT 22 DC tachometer (118909); TLE5501 angle sensor; MEAN WELL IRM-10-15 supply module; LM7812; TLV1117-33; 27 resistors, 19 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Stator power control: doubly fed machine, stator on the mains, rotor on this inverter, on an STM32F4DISCOVERY (16 MHz HSI clock after reset).
TIM1: PA8/PA7 leg U, PA9/PB0 leg V, PA10/PB1 leg W, 4 kHz, 250 ns dead time: the three slip rings.
PA1, PA4: currents of slip ring U and V (INA240A1 on 5 mohm: 0.1 V per ampere around 1.65 V).
PA2, PA3: sine and cosine of the shaft angle (TLE5501).
PA5, PA6: mains phases U and V, through 1 Mohm and 3.3 kohm around 1.65 V.  PC1, PC2: stator currents (ACS724, 0.1 V per ampere around 2.5 V).
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
