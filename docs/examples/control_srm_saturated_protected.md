# SRM saturation and protection

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-24.

## What it is
Switched reluctance motor whose iron saturates: near the end of the pull the inductance drops and the current jumps. The program watches for 2.6 A and then keeps everything off; the power modules also have their own shutdown input.

## How to use it
1. In the Studio choose **File > Examples > Motor control > SRM saturation and protection**. An AI assistant uses `get_example` with the key `control_srm_saturated_protected`.
2. Press **Run** and confirm that you trust the program. It simulates 40 ms and can take up to about 50 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 8.32 rad/s
- Voltage at RsA, pin P: 0 V
- Voltage at RsB, pin P: 0 V

## Parts
41 parts: MUR460 × 3; STGIPN3H60-E inverter module × 2; DC supply; MEAN WELL IRM-10-15 supply module; LM7812; TLV1117-33; 12/8 switched reluctance motor (TI SPRA420); TLE5501 angle sensor; maxon RE 40 DC motor (148867); 14 resistors, 14 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Current control with overcurrent shutdown: 12/8 switched reluctance motor on an STM32F4DISCOVERY (16 MHz HSI clock after reset).
Every phase has an upper switch (PB3, PB4, PB5) and a lower one (PC6, PC7, PC8, active low) and two diodes.
Both on: +170 V, the current rises.  Lower only: 0 V, it falls slowly.  Both off: -170 V, it falls fast.
PA1, PA4, PA5: phase currents, 0.1 ohm to ground.  PA2, PA3: sine and cosine of the shaft angle (TLE5501).
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
