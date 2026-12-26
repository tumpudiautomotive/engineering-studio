# Universal motor AC (TRIAC)

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-26.

## What it is
Speed setting of a universal motor on 120 V, 60 Hz with a triac that switches on later or earlier in each half wave. The triac and the neutral wire sit on the +15 V rail, so the gate current flows out of the triac in both half waves. The electronics are connected to the mains: not safe to touch.

## How to use it
1. In the Studio choose **File > Examples > Motor control > Universal motor AC (TRIAC)**. An AI assistant uses `get_example` with the key `control_universal_ac`.
2. Press **Run** and confirm that you trust the program. It simulates 500 ms and can take up to about 130 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 413 rad/s (403 to 423)
- Voltage at Triac, pin T2: 10.2 V (-155 to 185)
- Voltage at Q1, pin B: 0.238 V (0 to 0.78)

## Parts
25 parts: AC power source; MEAN WELL IRM-10-15 supply module; LM7812; TLV1117-33; SX9525 universal motor (120 V, 1.5 kW); maxon RE 40 DC motor (148867); maxon DCT 22 DC tachometer (118909); 2N2222; BTA16-600B; 10 resistors, 5 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Speed control of a universal motor with a triac, on an STM32F4DISCOVERY (16 MHz HSI clock after reset).
Every half wave the triac is fired a little later or earlier: later means less voltage.
PA1: tachometer, 0.52 V per 1000 rpm.  PA4: the mains through 1 Mohm, 1.716 V when it crosses zero.
PB13: base of the 2N2222 that pulls gate current out of the BTA16-600B.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
