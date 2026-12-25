# Battery charger, 24 V to 2 cells (buck)

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-24.

## What it is
CC-CV charger for a 2S lithium-ion pack (two Molicel INR-18650-P28A, 8.4 V) from 24 V: buck with an IRLZ44N high-side switch through the LM5109B, a second IRLZ44N as the low-side switch (synchronous, 250 ns dead time), 50 mohm shunt + INA240A1 for the charge current. The pack starts half full, so the charger runs in its constant-current phase at 1.5 A. The output capacitor starts at the pack voltage (pack connected). Why synchronous here: the pack is only about 7.4 V and the charge current is 1.5 A, so a diode would carry the current for more than half of each cycle and waste about 0.4 W. The lower MOSFET drops far less voltage. The current loop measures the charge current all the time, so the program can keep it from flowing back out of the pack.

## How to use it
1. In the Studio choose **File > Examples > DC converters > Battery charger, 24 V to 2 cells (buck)**. An AI assistant uses `get_example` with the key `converter_cccv_buck`.
2. Press **Run** and confirm that you trust the program. It simulates 15 ms and can take up to about 150 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at Rsh, pin N: 7.42 V
- Voltage at Q2, pin D: 7.71 V (-0.723 to 24.4)

## Parts
30 parts: IRLZ44N MOSFET × 2; INR-18650-P28A × 2; DC supply; LM7812; TLV1117-33; LM5109B gate driver; STPS1H100; INA240A1 current-sense amplifier; 9 resistors, 9 capacitors, 1 inductor; NUCLEO-F401RE.

## The program
Written in C. From its first lines:

```
CC-CV charger, buck 24 V -> 2S Li-ion (8.4 V, 1.5 A), on a NUCLEO-F401RE (STM32F401RE, 16 MHz).
TIM1 CH1 on PA8 (D7) -> LM5109B HI and CH1N on PA7 (D11) -> LI, 50 kHz, 250 ns dead time.
Every 100 us: pack voltage from the divider on PA0 (A0), charge current from the INA240A1 on PA1 (A1: 1.65 V at zero,
1 V per A with the 50 mohm shunt). CC: the current loop holds ICC. CV: when the pack reaches VCV the voltage loop lowers
the current reference, so the pack stays at VCV and the current falls as the cells fill. Soft start of the current in 2 ms.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
