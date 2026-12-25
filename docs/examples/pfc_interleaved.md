# Interleaved boost PFC

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-24.

## What it is
Two boost stages that switch half a period apart. Their current ripples partly cancel, so the input current is smoother than with one stage. It is asynchronous: a MUR460 diode leads to the output, not a second MOSFET. Why: the load takes only about 0.4 A, so the diode loss stays small, and one low-side gate signal per stage is enough. The synchronous way, without a diode bridge, is shown in the example "Totem-pole PFC".

## How to use it
1. In the Studio choose **File > Examples > Mains, rectifiers and inverters > Interleaved boost PFC**. An AI assistant uses `get_example` with the key `pfc_interleaved`.
2. Press **Run** and confirm that you trust the program. It simulates 50 ms and can take up to about 190 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Output voltage (Cout, pin P): 37.5 V (35.6 to 39.1)
- Voltage at Rshunt, pin N: -0.0505 V (-0.101 to 0)
- Voltage at D1, pin K: 13.6 V (-0.0225 to 23.9)

## Parts
42 parts: 1N5408 × 4; LM5109B gate driver × 2; IRLZ44N MOSFET × 2; MUR460 × 2; AC power source; 1N4007; LM7812; TLV1117-33; INA180A1 current-sense amplifier; 14 resistors, 10 capacitors, 2 inductors; NUCLEO-F401RE.

## The program
Written in C. From its first lines:

```
Interleaved boost PFC, two phases, on a NUCLEO-F401RE (STM32F401RE, 16 MHz).
TIM1 CH1 on PA8 (D7) -> LM5109B LI, 50 kHz; TIM3 CH1 on PB4 (D5) -> second LM5109B LI, half a period later.
TIM2 interrupts every 50 us: read the rectified input (PA0, A0), the output (PA1, A1) and the input current (PA4, A2).
The voltage loop sets how much current to draw (g, amps per input volt); the current loop makes the input current follow the input voltage.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
