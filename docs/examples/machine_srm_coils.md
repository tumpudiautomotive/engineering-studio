# Reluctance motor, one phase

> Real parts. Nothing in this circuit needs a controller. Tested on 2026-12-26.

## What it is
One phase of a switched reluctance motor on 24 V: it pulls the nearest rotor teeth in line. The rotor swings past and comes to rest there.

## How to use it
1. In the Studio choose **File > Examples > Motors and drives > Reluctance motor, one phase**. An AI assistant uses `get_example` with the key `machine_srm_coils`.
2. Press **Run**. It simulates 600 ms and can take up to about 5 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Select a part, change a value in **Properties**, and run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: -0.0346 rad/s (-2.08 to 2.3)
- Voltage at Motor, pin AP: 23.4 V

## Parts
5 parts: DC supply; 12/8 switched reluctance motor (TI SPRA420); maxon DCT 22 DC tachometer (118909); 2 resistors.

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
