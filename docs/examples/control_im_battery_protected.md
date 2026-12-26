# Induction protected battery regeneration

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-26.

## What it is
Induction motor that brakes into a battery until the cells reach 60 degrees. Then a brake resistor takes the energy instead: the motor keeps braking, but the battery is no longer charged.

## How to use it
1. In the Studio choose **File > Examples > Motor control > Induction protected battery regeneration**. An AI assistant uses `get_example` with the key `control_im_battery_protected`.
2. Press **Run** and confirm that you trust the program. It simulates 40 ms and can take up to about 365 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 135 rad/s (127 to 143)
- Current sensor signal (SensePack, pin VIOUT): 2.52 V (2.47 to 2.56)
- Voltage at Cbus, pin P: 309 V
- Voltage at Rgb, pin P: 12 V

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Switching frequency:** 4 kHz, so one period takes 250 µs. The winding of the motor smooths the current within that time. It is low on purpose, because the switches lose power at every edge. The motor can be heard at this frequency.
- **Heat:** The hottest part for its limit is Rbrake: about 67 °C, allowed are 155 °C, without a heat sink. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the ripple current of Cbus: 735 mA of 1 A, 74 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 40 ms, in steps of at most 20 µs: at least 12 points in every switching period, and the edges are calculated finer. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Pack | Battery pack of Molicel INR-18650-P28A cells | The battery that is charged or that feeds the circuit. | - |
| Cbus | 100 µF | Steadies the DC bus of the inverter: it covers the current pulses of the switches. | Rating: 1 A ripple current, 74 % used (735 mA); 450 V voltage, 69 % used (311 V) in the tested run. |
| Aux | MEAN WELL IRM-10-15 supply module | Makes 15 V for the control side directly from the high bus voltage. It is a ready, isolated module, which is safer than building this small supply again. | - |
| C15 | 47 µF | Smooths the output of the small supply and keeps its regulator stable. 47 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 60 % used (15 V) in the tested run. |
| U2 | LM7812 | Makes 12 V for the gate drivers from the input. MOSFETs of this kind are fully on at about 10 V, and their gates break above 16 V to 20 V, so 12 V is a good middle. | Heat: 243 mW, about 37 °C (allowed: 125 °C). |
| C12, C33, C5 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 48 % used (12 V) in the tested run. |
| U3 | TLV1117-33 | Makes the 3.3 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 69.5 mW, about 32 °C (allowed: 125 °C). |
| U1 | STM32F4DISCOVERY | Runs the control program and drives Dual, Inverter. A ready board is used, because it can be bought and programmed as it is. | - |
| Rb1 | 1.5 MΩ | Upper half of a voltage divider with Rb2. It divides the voltage by 151, so that the part that measures it gets only a few volts. The large value wastes little: 662 nA per volt. | Rating: 250 mW power, 25 % used (62.7 mW) in the tested run. Heat: 62.7 mW, about 50 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Rb2 | 10 kΩ | Lower half of the voltage divider with Rb1. The two values together set the ratio: the voltage is divided by 151. | Rating: 250 mW power, under 1 % used (418 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Cb | 1 nF | Smooths the measured signal together with Rb1: they let changes slower than about 16 kHz through and stop only short spikes, so the measurement is hardly delayed. | Rating: 16 V voltage, 13 % used (2.06 V) in the tested run. |
| Rsd | 10 kΩ | Holds the enable wire of the inverter high. The module can then pull it down to report a fault, and the controller sees it. | Rating: 250 mW power, under 1 % used (43.3 pW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Csd | 1 nF | Keeps short spikes from being seen as a fault. | Rating: 16 V voltage, 21 % used (3.3 V) in the tested run. |
| Inverter | STGIPN3H60-E inverter module | All six switches of the inverter with their drivers and protection in one part, made for bus voltages of a few hundred volts. That is safer and smaller than 20 single parts. | - |
| CbootU, CbootV, CbootW | 1 µF | Holds the voltage for the gate of the upper switch, whose source moves up and down. 1 µF is many times the charge one gate needs, so the voltage hardly falls until it is refilled in the next period. | Rating: 25 V voltage, 71 % used (17.7 V) in the tested run. |
| Rs | 100 mΩ | Measures the current: every ampere gives 100 mV. The controller or the protection reads it. The value is small so that little is lost: 116 mW in the tested run. | Rating: 2 W power, 6 % used (116 mW) in the tested run. Heat: 116 mW, about 31 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Rtrip | 1 kΩ | Brings the voltage of the current shunt to the protection input of the inverter module, which switches everything off by itself when the current is too high. | Rating: 250 mW power, under 1 % used (319 nW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Ctrip | 1 nF | Lets the protection ignore the short current spike at each switching edge: with Rtrip it waits about 1 µs, still short enough to save the switches. | Rating: 16 V voltage, 3 % used (528 mV) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Motor | Marathon 056H17T2011 induction motor | The motor that is driven. Three-phase induction motor for inverters, 230 V, 60 Hz, 1/4 hp (190 W), 1725 rpm, 1.0 A. | - |
| U4 | TLV1117-50 | Makes the 5 V for the parts that need 5 V. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 271 mW, about 51 °C (allowed: 125 °C). |
| SenseU, SenseV, SensePack | ACS724-20AB isolated current sensor | Measures the current with full isolation between the power wire and the controller. That is needed here because the wire is at bus voltage. | - |
| CfU, CfV, Cflpack | 1 nF | Sets the bandwidth of the current sensor, so that switching spikes do not reach the controller. | Rating: 16 V voltage, 18 % used (2.9 V) in the tested run. |
| Angle | TLE5501 angle sensor | Measures the angle of the shaft. The controller needs it to put the current in the right place of the turn. | - |
| Csin, Ccos | 1 nF | Keeps switching spikes out of the angle signal. 1 nF is small, so the angle is not delayed. | Rating: 16 V voltage, 14 % used (2.18 V) in the tested run. |
| Dual | - | Makes strong gate signals from the weak signal of the controller. A controller pin gives 3.3 V or 5 V and a few milliamperes. The gates need about 12 V and a short, strong current. | - |
| Cdual | 1 µF | Sits right at the supply pin of the gate driver. The driver takes its gate current in short bursts, and those come from this capacitor, not from the regulator. | Rating: 25 V voltage, 48 % used (12 V) in the tested run. |
| Rbrake | 330 Ω | Turns the energy of a braking motor into heat when the battery cannot take it. | Rating: 400 W power, 42 % used (169 W) in the tested run. Heat: 169 W, about 67 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Rgb | 47 Ω | Sets how fast Qbrake switches on. 47 Ω slows the edge, which lowers the noise. The price is a little more heat in Qbrake. | Rating: 250 mW power, under 1 % used (17.3 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Qbrake | IRF840 | Switches the brake resistor on when the energy of the motor has nowhere else to go. | Rating: 500 V voltage, 62 % used (311 V) in the tested run. Heat: 409 mW, about 50 °C (allowed: 150 °C). Some values behind this are assumed, so it is only a first idea. |
| Warm | Piecewise-linear voltage ramp | A test signal that stands for a slowly changing temperature. | - |
| Cells | LM35DZ temperature sensor | Measures the temperature: 10 mV for every degree. | - |

## Parts
40 parts: ACS724-20AB isolated current sensor × 3; Battery pack of Molicel INR-18650-P28A cells; MEAN WELL IRM-10-15 supply module; LM7812; TLV1117-33; STGIPN3H60-E inverter module; Marathon 056H17T2011 induction motor; TLV1117-50; TLE5501 angle sensor; LM5109B gate driver; IRF840; Piecewise-linear voltage ramp; LM35DZ temperature sensor; 7 resistors, 17 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Braking with a guarded battery: induction motor, field-oriented control, on an STM32F4DISCOVERY (16 MHz HSI clock after reset).
TIM1: PA8/PA7 phase U, PA9/PB0 phase V, PA10/PB1 phase W, 4 kHz, 2 us dead time. The lower inputs of the module are active low.
PB12: shutdown input of the module.  PA1: bus voltage through a divider of 1:151.
PA2, PA3: sine and cosine of the shaft angle (TLE5501).  PA4, PA5: currents of phase U and V (ACS724, 0.1 V per ampere around 2.5 V).
PC0: state of charge from the battery monitor, 1 V = full.  PC1: battery current (ACS724).
PC2: temperature of the cells (LM35).  PB13: brake resistor.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
