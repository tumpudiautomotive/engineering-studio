# DC motor straight on a supply

> Real parts. Nothing in this circuit needs a controller. Tested on 2026-12-24.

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

## Parts
15 parts: maxon RE 40 DC motor (148867) × 2; DC supply; TLV1117-33; INA240A1 current-sense amplifier; burster 8661-5001 torque sensor (1 N m); maxon DCT 22 DC tachometer (118909); 5 resistors, 3 capacitors.

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
