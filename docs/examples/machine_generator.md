# Alternator with a resistive load

> Real parts. Nothing in this circuit needs a controller. Tested on 2026-12-26.

## What it is
DB42S03 turned by a RE 40 and used as a three-phase alternator on three 10 ohm resistors, with a power meter on phase U.

## How to use it
1. In the Studio choose **File > Examples > Motors and drives > Alternator with a resistive load**. An AI assistant uses `get_example` with the key `machine_generator`.
2. Press **Run**. It simulates 100 ms and can take up to about 15 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Select a part, change a value in **Properties**, and run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at Alternator, pin U: -0.0544 V (-7.55 to 7.56)
- Speed of Motor: 388 rad/s

## Parts
27 parts: DC supply; TLV1117-33; INA240A1 current-sense amplifier; maxon RE 40 DC motor (148867); burster 8661-5001 torque sensor (1 N m); maxon DCT 22 DC tachometer (118909); Nanotec DB42S03 brushless motor; TLV1117-50; Hioki PW3335-02 power meter; 14 resistors, 4 capacitors.

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
