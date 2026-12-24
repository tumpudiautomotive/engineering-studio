# Induction motor switched start capacitor

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-24.

## What it is
Single-phase motor with a start capacitor that a triac switches off once the motor runs. The triac and the neutral wire sit on the +15 V rail, so the gate current flows out of the triac and 50 mA are enough. The electronics are connected to the mains: not safe to touch.

## How to use it
1. In the Studio choose **File > Examples > Motor control > Induction motor switched start capacitor**. An AI assistant uses `get_example` with the key `control_im_start_capacitor`.
2. Press **Run** and confirm that you trust the program. It simulates 250 ms and can take up to about 20 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 187 rad/s
- Voltage at Cstart, pin P: 13.6 V (-212 to 243)
- Voltage at Q1, pin B: 0 V

## Parts
24 parts: AC power source; MEAN WELL IRM-10-15 supply module; LM7812; TLV1117-33; 2N2222; BTA16-600B; Century C236 single-phase motor; maxon DCT 22 DC tachometer (118909); maxon RE 40 DC motor (148867); 8 resistors, 6 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Start capacitor of a single-phase motor, switched by a triac, on an STM32F4DISCOVERY.
The triac connects the capacitor until the shaft reaches 1500 rpm, then the main winding runs the motor alone.
PA1: tachometer, 0.52 V per 1000 rpm.  PB13: base of the 2N2222 that pulls gate current out of the BTA16-600B.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
