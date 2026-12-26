# Closed-loop VR stepper

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-26.

## What it is
A reluctance motor with 12 stator and 8 rotor teeth moves 15 degrees when the next phase is switched on: it is a variable-reluctance stepper. Here it moves two steps and stops without swinging. The program picks the phase that pulls the right way, so it can push and brake.

## How to use it
1. In the Studio choose **File > Examples > Motor control > Closed-loop VR stepper**. An AI assistant uses `get_example` with the key `control_stepper_closed_vr`.
2. Press **Run** and confirm that you trust the program. It simulates 70 ms and can take up to about 100 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 1.86 rad/s (1.05 to 3.29)
- Voltage at RsA, pin P: 0.000866 V (0 to 0.052)
- Voltage at RsB, pin P: 0.0485 V (0 to 0.0901)

## Parts
41 parts: MUR460 × 3; STGIPN3H60-E inverter module × 2; DC supply; MEAN WELL IRM-10-15 supply module; LM7812; TLV1117-33; 12/8 switched reluctance motor (TI SPRA420); TLE5501 angle sensor; maxon RE 40 DC motor (148867); 14 resistors, 14 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Closed-loop position of a variable-reluctance stepper: 12/8 switched reluctance motor on an STM32F4DISCOVERY (16 MHz HSI clock after reset).
Every phase has an upper switch (PB3, PB4, PB5) and a lower one (PC6, PC7, PC8, active low) and two diodes.
Both on: +170 V, the current rises.  Lower only: 0 V, it falls slowly.  Both off: -170 V, it falls fast.
PA1, PA4, PA5: phase currents, 0.1 ohm to ground.  PA2, PA3: sine and cosine of the shaft angle (TLE5501).
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
