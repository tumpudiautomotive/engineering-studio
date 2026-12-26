# Three-phase inverter in overmodulation

> Real parts, controlled by a program on an STM32F4 Discovery. Tested on 2026-12-26.

## What it is
Three-phase two-level inverter, 24 V bus, three LM5109B half bridges with six IRLZ44N, 10 ohm star load, driven in overmodulation (1.2 x the linear limit) by an STM32F4 Discovery.

## How to use it
1. In the Studio choose **File > Examples > Mains, rectifiers and inverters > Three-phase inverter in overmodulation**. An AI assistant uses `get_example` with the key `overmod_switching`.
2. Press **Run** and confirm that you trust the program. It simulates 40 ms and can take up to about 140 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at LoadA, pin P: 1.93 V (0.0215 to 24)
- Voltage at LoadA, pin N: 11.3 V (8 to 16)

## Parts
41 parts: IRLZ44N MOSFET × 6; LM5109B gate driver × 3; STPS1H100 × 3; DC supply; LM7812; TLV1117-33; 15 resistors, 10 capacitors; STM32F4 Discovery.

## The program
Written in C. From its first lines:

```
Three-phase inverter in overmodulation, 24 V bus, 50 Hz, on a STM32F4DISCOVERY (16 MHz).
TIM1 10 kHz: CH1 PA8 / CH1N PA7 -> leg A HI / LI, CH2 PA9 / CH2N PB0 -> leg B, CH3 PA10 / CH3N PB1 -> leg C.
One timer makes all six signals and puts the dead time in by itself, so the two switches of a leg are never on together.
Dead time 250 ns. TIM2 interrupts every 100 us and sets the duties: space-vector modulation (min-max injection) at
1.2 x the largest linear amplitude, so the peaks are clipped: the output has more fundamental and some 5th and 7th harmonics.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
