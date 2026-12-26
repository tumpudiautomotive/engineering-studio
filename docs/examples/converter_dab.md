# Dual active bridge converter

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-26.

## What it is
24 V to 12 V, 1 A dual active bridge: two LM5109B full bridges with eight IRLZ44N, and a custom 2 : 1 transformer whose 50 uH leakage inductance carries the energy across. Both bridges run at 20 kHz. A NUCLEO-F401RE measures the output and moves the timing of the second bridge to hold 12 V. Both sides share one ground, so this version is not isolated.

## How to use it
1. In the Studio choose **File > Examples > DC converters > Dual active bridge converter**. An AI assistant uses `get_example` with the key `converter_dab`.
2. Press **Run** and confirm that you trust the program. It simulates 10 ms and can take up to about 195 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Output voltage (Cout, pin P): 12 V (11.5 to 12.8)
- Voltage at T1, pin P1: 12 V (-0.638 to 24.6)

## Parts
56 parts: IRLZ44N MOSFET × 8; LM5109B gate driver × 4; STPS1H100 × 4; DC supply; LM7812; TLV1117-33; HF transformer, 2 windings (custom wound); 20 resistors, 15 capacitors; NUCLEO-F401RE.

## The program
Written in C. From its first lines:

```
Dual active bridge 24 V -> 12 V, 1 A, common ground, on a NUCLEO-F401RE (STM32F401RE, 16 MHz HSI clock after reset).
Primary: TIM1 CH2 on PA9 (D8) -> leg B HI and leg A LI; TIM1 CH3 on PA10 (D2) -> leg A HI and leg B LI. Secondary: TIM3 CH1 on PA6 (D12) -> leg C HI and leg D LI; TIM4 CH1 on PB6 (D10) -> leg D HI and leg C LI. PA0 (A0) <- output divider (x4.9).
Each bridge gets two pulses of 46 % of the period, half a period apart, with a 2 us pause after each, so the two
switches of a leg are never on together. The secondary timers run SHIFT ticks behind the primary: more shift -> more
power to the output.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
