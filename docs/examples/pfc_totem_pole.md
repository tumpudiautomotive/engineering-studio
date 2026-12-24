# Totem-pole PFC

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-24.

## What it is
Bridgeless totem-pole PFC: fast leg and slow leg of IRLZ44N, each through an LM5109B with bootstrap; INA240A1 on a 10 mohm shunt in the line; 18 V RMS in, 32 V 13 W out.

## How to use it
1. In the Studio choose **File > Examples > Mains, rectifiers and inverters > Totem-pole PFC**. An AI assistant uses `get_example` with the key `pfc_totem_pole`.
2. Press **Run** and confirm that you trust the program. It simulates 40 ms and can take up to about 175 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Output voltage (Cout, pin P): 30.3 V (28.8 to 31.6)
- Voltage at L1, pin N: 14.7 V (-0.632 to 31.7)
- Voltage at Mains, pin N: 30.3 V (0.0101 to 31.6)

## Parts
49 parts: IRLZ44N MOSFET × 4; LM5109B gate driver × 2; STPS1H100 × 2; AC power source; INA240A1 current-sense amplifier; 1N4007; LM7812; TLV1117-33; 21 resistors, 13 capacitors, 1 inductor; NUCLEO-F401RE.

## The program
Written in C. From its first lines:

```
Totem-pole PFC, 18 V RMS -> 32 V, on a NUCLEO-F401RE (STM32F401RE, 16 MHz).
Fast leg: TIM1 CH1 on PA8 (D7) -> LM5109B HI (upper switch), CH1N on PA7 (D11) -> LI (lower switch), 20 kHz, 250 ns dead time.
Slow leg: PA10 (D2) -> second LM5109B HI, PB5 (D4) -> LI, switched at each zero crossing of the line.
TIM2 interrupts every 50 us: line wire L (PA0, A0), line wire N (PB0, A3), output (PA1, A1), inductor current from the
INA240A1 (PA4, A2: 1.65 V at zero, 0.2 V per A).
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
