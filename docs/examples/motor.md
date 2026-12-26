# DC motor with a switched load

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-26.

## What it is
A maxon RE 40 motor turns a second one that works as a generator. An STM32 board watches the tachometer and switches a second load resistor on once the motor is up to speed, so you see how a load step lowers the speed.

## How to use it
1. In the Studio choose **File > Examples > Motors and drives > DC motor with a switched load**. An AI assistant uses `get_example` with the key `motor`.
2. Press **Run** and confirm that you trust the program. It simulates 80 ms and can take up to about 15 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 356 rad/s
- Torque sensor signal (Torque, pin OUT): 1.24 V (0.708 to 1.78)
- Voltage at Q1, pin G: 3.3 V

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Heat:** The hottest part for its limit is Rstep: about 84 °C, allowed are 155 °C, without a heat sink. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the power of Rstep: 29.3 W of 50 W, 59 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 80 ms, in steps of at most 10 µs. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Supply | - | The input supply of the whole circuit: 12 V. Everything else, also the controller, gets its power from here. | - |
| Cin | 470 µF | Delivers the current pulses of the switches, so that the supply sees an almost steady current. | Rating: 35 V voltage, 34 % used (12 V) in the tested run. |
| U3 | TLV1117-33 | Makes the 3.3 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 70.6 mW, about 32 °C (allowed: 125 °C). |
| C33 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 10 V voltage, 33 % used (3.3 V) in the tested run. |
| Rs | 1 mΩ | Measures the current: every ampere gives 1 mV. Amp makes that large enough for the controller. The value is small so that little is lost: 16.2 mW in the tested run. | Rating: 2 W power, under 1 % used (16.2 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Camp | 100 nF | Sits right at the supply pin of the amplifier and covers its short current needs. 100 nF is the usual value for a chip that takes little current. | Rating: 16 V voltage, 21 % used (3.3 V) in the tested run. |
| Amp | INA240A1 current-sense amplifier | Makes the small voltage of the current shunt 20 times larger, so that the controller can read it. This type also ignores the fast jumps of a switched wire. | - |
| Ria, Rtacho | 10 kΩ | A light load for the output of the sensor or meter, so that its voltage is well defined. 10 kΩ takes almost no current, so the reading stays right. | Rating: 250 mW power, under 1 % used (299 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Motor | maxon RE 40 DC motor (148867) | The motor that is driven. Brushed DC motor, 24 V, 150 W. | - |
| Torque | burster 8661-5001 torque sensor (1 N m) | Sits in the shaft and measures the torque, so that you can see what the motor really delivers. | - |
| Rtorque | 1 MΩ | A light load for the output of the sensor or meter, so that its voltage is well defined. 1 MΩ takes almost no current, so the reading stays right. | Rating: 250 mW power, under 1 % used (1.68 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Tacho | maxon DCT 22 DC tachometer (118909) | Measures the speed: 0.52 V for every 1000 rpm. | - |
| U1 | STM32F4DISCOVERY | Runs the control program. A ready board is used, because it can be bought and programmed as it is. | - |
| Rf | 1 kΩ | Smooths the measured signal together with Cf: they let changes slower than about 1.6 kHz through and stop faster noise. | Rating: 250 mW power, under 1 % used (279 nW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Cf | 100 nF | Smooths the measured signal together with Rf: they let changes slower than about 1.6 kHz through and stop faster noise. | Rating: 16 V voltage, 12 % used (1.89 V) in the tested run. |
| Generator | maxon RE 40 DC motor (148867) | A second machine on the same shaft. It works as a generator and loads the motor, like the brake on a test bench. Brushed DC motor, 24 V, 150 W. | - |
| Rload | 10 Ω | Loads the generator on the shaft. The electrical power it takes is the torque the motor has to deliver. A smaller value would load the motor more. | Rating: 25 W power, 37 % used (9.16 W) in the tested run. Heat: 9.16 W, about 62 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Rstep | 3 Ω | A second load that is switched on during the run, to see how the speed reacts. | Rating: 50 W power, 59 % used (29.3 W) in the tested run. Heat: 29.3 W, about 84 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |
| Q1 | - | The main switch of the circuit. Its on-resistance of 22 mΩ keeps the loss while it is on small. | Rating: 16 V gate voltage, 21 % used (3.32 V); 55 V voltage, 20 % used (11 V) in the tested run. Heat: 623 mW, about 64 °C (allowed: 175 °C). Some values behind this are assumed, so it is only a first idea. |
| RgQ1 | 100 Ω | Limits the current of the controller pin while the gate fills. The pin drives this MOSFET directly, because it switches slowly or seldom. | Rating: 250 mW power, under 1 % used (109 nW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| RpdQ1 | 100 kΩ | Keeps the switch off while nothing drives its gate, for example during the start. 100 kΩ is small enough to hold the gate and large enough not to load the driver. | Rating: 250 mW power, under 1 % used (109 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |

## Parts
22 parts: maxon RE 40 DC motor (148867) × 2; DC supply; TLV1117-33; INA240A1 current-sense amplifier; burster 8661-5001 torque sensor (1 N m); maxon DCT 22 DC tachometer (118909); IRLZ44N MOSFET; 9 resistors, 4 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Load step on a running DC motor, on an STM32F4DISCOVERY.
PA1: tachometer, 0.52 V per 1000 rpm.  PB13: gate of the IRLZ44N that connects the second load resistor.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
