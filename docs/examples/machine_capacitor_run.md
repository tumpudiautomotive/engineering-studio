# Single-phase motor with run capacitor

> Real parts. Nothing in this circuit needs a controller. Tested on 2026-12-26.

## What it is
Single-phase induction motor on 115 V, 60 Hz. The capacitor stays in the circuit: it makes the current of the auxiliary winding lead, so the field turns and the motor starts by itself.

## How to use it
1. In the Studio choose **File > Examples > Motors and drives > Single-phase motor with run capacitor**. An AI assistant uses `get_example` with the key `machine_capacitor_run`.
2. Press **Run**. It simulates 700 ms and can take up to about 5 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Select a part, change a value in **Properties**, and run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 188 rad/s
- Voltage at Crun, pin P: -5.62 V (-259 to 259)
- Voltage at Tacho, pin P: 0.929 V (0.896 to 0.964)

## Parts
7 parts: AC power source; Century C236 single-phase motor; maxon DCT 22 DC tachometer (118909); maxon RE 40 DC motor (148867); 2 resistors, 1 capacitor.

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
