# Alternator with a field winding

> Real parts. Nothing in this circuit needs a controller. Tested on 2026-12-26.

## What it is
Three-phase alternator with a field winding fed from 24 V: 3.6 A through 6.7 ohm. The output voltage follows the field current and the speed.

## How to use it
1. In the Studio choose **File > Examples > Motors and drives > Alternator with a field winding**. An AI assistant uses `get_example` with the key `machine_sync_alternator`.
2. Press **Run**. It simulates 100 ms and can take up to about 5 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Select a part, change a value in **Properties**, and run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at Alternator, pin U: 48.2 V (-324 to 325)
- Speed of Alternator: 149 rad/s
- Voltage at Alternator, pin V: -21.9 V (-323 to 324)

## Parts
7 parts: EM Brno SVY 132M-4 wound-field synchronous machine; maxon DCT 22 DC tachometer (118909); DC supply; 4 resistors.

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
