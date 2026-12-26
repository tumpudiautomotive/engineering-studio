# DC motor straight on a supply

> Real parts. Nothing in this circuit needs a controller. Tested on 2026-12-26.

## What it is
A maxon RE 40 motor is switched straight onto 12 V. You see the starting current, the speed and the shaft torque. A second RE 40 on 3 ohm is the load.

## How to use it
1. In the Studio choose **File > Examples > Motors and drives > DC motor straight on a supply**. An AI assistant uses `get_example` with the key `machine_dc`.
2. Press **Run**. It simulates 80 ms and can take up to about 10 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Select a part, change a value in **Properties**, and run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 363 rad/s
- Current sensor signal (Amp, pin OUT): 1.72 V
- Torque sensor signal (Torque, pin OUT): 1.03 V (0.561 to 1.51)

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Heat:** The hottest part for its limit is Rload: about 91 °C, allowed are 155 °C, without a heat sink. Some values behind this are assumed. Type the datasheet values to make it reliable.
- **Ratings:** The most heavily used rating is the power of Rload: 33 W of 50 W, 66 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 80 ms, in steps of at most 10 µs. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Supply | - | The input supply of the whole circuit: 12 V. Everything else, also the controller, gets its power from here. | - |
| Cin | 470 µF | Delivers the current pulses of the switches, so that the supply sees an almost steady current. | Rating: 35 V voltage, 34 % used (12 V) in the tested run. |
| U3 | TLV1117-33 | Makes the 3.3 V for the controller and the sensors. A linear regulator is simple and quiet, and the current is small enough for it. | Heat: 70.6 mW, about 32 °C (allowed: 125 °C). |
| C33 | 10 µF | Smooths the output of the small supply and keeps its regulator stable. 10 µF covers short current needs until the regulator reacts. | Rating: 10 V voltage, 33 % used (3.3 V) in the tested run. |
| Rs | 1 mΩ | Measures the current: every ampere gives 1 mV. Amp makes that large enough for the controller. The value is small so that little is lost: 12.6 mW in the tested run. | Rating: 2 W power, under 1 % used (12.6 mW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Camp | 100 nF | Sits right at the supply pin of the amplifier and covers its short current needs. 100 nF is the usual value for a chip that takes little current. | Rating: 16 V voltage, 21 % used (3.3 V) in the tested run. |
| Amp | INA240A1 current-sense amplifier | Makes the small voltage of the current shunt 20 times larger, so that the controller can read it. This type also ignores the fast jumps of a switched wire. | - |
| Ria, Rtacho | 10 kΩ | A light load for the output of the sensor or meter, so that its voltage is well defined. 10 kΩ takes almost no current, so the reading stays right. | Rating: 250 mW power, under 1 % used (296 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Motor | maxon RE 40 DC motor (148867) | The motor that is driven. Brushed DC motor, 24 V, 150 W. | - |
| Torque | burster 8661-5001 torque sensor (1 N m) | Sits in the shaft and measures the torque, so that you can see what the motor really delivers. | - |
| Rtorque | 1 MΩ | A light load for the output of the sensor or meter, so that its voltage is well defined. 1 MΩ takes almost no current, so the reading stays right. | Rating: 250 mW power, under 1 % used (1.21 µW) in the tested run. It is hardly loaded, so the smallest usual size is enough. |
| Tacho | maxon DCT 22 DC tachometer (118909) | Measures the speed: 0.52 V for every 1000 rpm. | - |
| Generator | maxon RE 40 DC motor (148867) | A second machine on the same shaft. It works as a generator and loads the motor, like the brake on a test bench. Brushed DC motor, 24 V, 150 W. | - |
| Rload | 3 Ω | Loads the generator on the shaft. The electrical power it takes is the torque the motor has to deliver. A smaller value would load the motor more. | Rating: 50 W power, 66 % used (33 W) in the tested run. Heat: 33 W, about 91 °C (allowed: 155 °C). Some values behind this are assumed, so it is only a first idea. |

## Parts
15 parts: maxon RE 40 DC motor (148867) × 2; DC supply; TLV1117-33; INA240A1 current-sense amplifier; burster 8661-5001 torque sensor (1 N m); maxon DCT 22 DC tachometer (118909); 5 resistors, 3 capacitors.

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
