# AC heater controller

> Real parts, controlled by a program on an Arduino Uno. Tested on 2026-12-26.

## What it is
24 V AC heater controller: two IRLZ44N back to back (sources on the common ground) through the LM5109B low side, burst firing from an Arduino Uno (one cycle on, one off), 10 ohm 50 W heater.

## How to use it
1. In the Studio choose **File > Examples > Mains, rectifiers and inverters > AC heater controller**. An AI assistant uses `get_example` with the key `ac_voltage_controller`.
2. Press **Run** and confirm that you trust the program. It simulates 100 ms and can take up to about 25 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at Heater, pin P: -0.116 V (-33.2 to 33.2)
- Voltage at Heater, pin N: 0.00879 V (-0.586 to 2.45)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Heat:** The hottest part for its limit is Heater: about 91 °C, allowed are 155 °C, without a heat sink. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the gate voltage of Q1: 12 V of 16 V, 75 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 100 ms, in steps of at most 20 µs. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Mains | - | The input: 24 V, 50 Hz. This low voltage comes from a safety transformer, so the circuit can be tried without touching mains voltage. | - |
| Rline | 200 mΩ | Stands for the resistance of the wires and the source (200 mΩ). Without it the simulation would show currents that are too good to be true. | Rating: 5 W power, 13 % used (660 mW) in the tested run. Heat: 660 mW, about 38 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Heater | 10 Ω | The load that uses the output: 10 Ω. | Rating: 50 W power, 66 % used (33 W) in the tested run. Heat: 33 W, about 91 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Q1, Q2 | - | The main switch of the circuit. Its on-resistance of 22 mΩ keeps the loss while it is on small. | Rating: 16 V gate voltage, 75 % used (12 V); 55 V voltage, 53 % used (29.3 V) in the tested run. Heat: 96.5 mW, about 31 °C (allowed: 175 °C). Some values behind this are assumed, so it is only a first idea. |
| Driver | - | Makes strong gate signals from the weak signal of the controller. A controller pin gives 3.3 V or 5 V and a few milliamperes. The gates need about 12 V and a short, strong current. | - |
| Rg | 10 Ω | Sets how fast Q1 switches on. A small value (10 Ω) keeps the switching loss low and still damps the ringing of the gate. | Rating: 250 mW power, under 1 % used (14.9 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Rgs | 10 kΩ | Keeps the switch off while nothing drives its gate, for example during the start. 10 kΩ is small enough to hold the gate and large enough not to load the driver. | Rating: 250 mW power, 3 % used (8.63 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Drail1, Drail2 | 1N4007 | Rectifies a little mains power for the control electronics. | - |
| Craw | 470 µF | Smooths the rectified mains between two peaks, so that the small regulator always has enough input voltage. | Rating: 50 V voltage, 59 % used (29.6 V); 500 mA ripple current, 21 % used (107 mA) in the tested run. |
| U2 | LM7812 | Makes 12 V for the gate drivers from the input. MOSFETs of this kind are fully on at about 10 V, and their gates break above 16 V to 20 V, so 12 V is a good middle. | Heat: 318 mW, about 41 °C (allowed: 125 °C). |
| C12 | 1 µF | Smooths the output of the small supply and keeps its regulator stable. 1 µF covers short current needs until the regulator reacts. | Rating: 25 V voltage, 48 % used (12 V) in the tested run. |
| U3 | TLV1117-50 | Makes the 5 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 60 mW, about 31 °C (allowed: 125 °C). |
| C5 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 10 V voltage, 50 % used (5 V) in the tested run. |
| RzA | 68 kΩ | Upper half of a voltage divider with RzbA. It divides the voltage by 7.8, so that the part that measures it gets only a few volts. The large value wastes little: 12.8 µA per volt. | Rating: 500 mW power, 1 % used (5.51 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RzbA | 10 kΩ | Lower half of the voltage divider with RzA. The two values together set the ratio: the voltage is divided by 7.8. | Rating: 250 mW power, under 1 % used (387 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RzfA | 1 kΩ | Limits the current into the controller pin, so that the small diode can hold the voltage within its limits. | Rating: 250 mW power, under 1 % used (26.9 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| DzA | 1N4148 | Keeps the voltage at the controller pin within its limits during the negative half wave. | - |
| U1 | Arduino Uno / ATmega328P | Runs the control program and drives Driver. A ready board is used, because it can be bought and programmed as it is. | - |

## Parts
20 parts: IRLZ44N MOSFET × 2; 1N4007 × 2; AC power source; LM5109B gate driver; LM7812; TLV1117-50; 1N4148; 7 resistors, 3 capacitors; Arduino Uno.

## The program
Written in C++ (Arduino). From its first lines:

```
AC voltage controller by whole cycles (burst firing): ON for one mains cycle, OFF for the next, so the 10 ohm heater
gets half the power. The two MOSFETs are back to back with their sources on the common ground, driven together by the
LM5109B low side (LI from D9). The line divider on A0 finds each positive-going zero crossing; switching there keeps the
current free of steps.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
