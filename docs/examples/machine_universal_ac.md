# Universal motor on AC

> Real parts. Nothing in this circuit needs a controller. Tested on 2026-12-26.

## What it is
Universal (series) motor on 60 V AC, a low voltage so that the small generator and the tachometer stay below their speed limits. Field and armature current reverse together, so the torque always points the same way.

## How to use it
1. In the Studio choose **File > Examples > Motors and drives > Universal motor on AC**. An AI assistant uses `get_example` with the key `machine_universal_ac`.
2. Press **Run**. It simulates 600 ms and can take up to about 5 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Select a part, change a value in **Properties**, and run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 259 rad/s (249 to 270)
- Voltage at Motor, pin A1: 0.0119 V (-65.9 to 65.9)

## Parts
6 parts: AC power source; SX9525 universal motor (120 V, 1.5 kW); maxon RE 40 DC motor (148867); maxon DCT 22 DC tachometer (118909); 2 resistors.

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
