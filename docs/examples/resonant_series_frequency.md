# Series resonant load, frequency control

> Real parts, controlled by a program on a NUCLEO-F401RE. Tested on 2026-12-26.

## What it is
Series resonant load (1 mH + 1 uF, about 5 kHz, 20 ohm) from a 24 V LM5109B half bridge with two IRLZ44N; the mid-point is two 47 uF capacitors. An INA240A1 on a 0.1 ohm shunt gives the load current to a NUCLEO-F401RE, which moves the frequency to hold 0.4 A RMS.

## How to use it
1. In the Studio choose **File > Examples > Mains, rectifiers and inverters > Series resonant load, frequency control**. An AI assistant uses `get_example` with the key `resonant_series_frequency`.
2. Press **Run** and confirm that you trust the program. It simulates 20 ms and can take up to about 55 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at Load, pin P: 11.9 V (1.08 to 22.9)
- Voltage at Load, pin N: 12 V (11.8 to 12.2)
- Voltage at Cr, pin P: 11.9 V (-8 to 31.8)

## Parts
28 parts: IRLZ44N MOSFET × 2; DC supply; LM7812; TLV1117-33; LM5109B gate driver; STPS1H100; INA240A1 current-sense amplifier; 7 resistors, 11 capacitors, 1 inductor; NUCLEO-F401RE.

## The program
Written in C. From its first lines:

```
Series resonant load controlled by frequency, on a NUCLEO-F401RE (STM32F401RE, 16 MHz).
TIM1 CH1 on PA8 (D7) -> LM5109B HI, CH1N on PA7 (D11) -> LI: always 50 %, 250 ns dead time, 5 to 10 kHz.
TIM2 interrupts at 20 kHz and reads the load current from the INA240A1 on PA0 (A0): 1.65 V at zero, 2 V per A
(gain 20 on a 0.1 ohm shunt). Every 1 ms the RMS current is compared with the target; too much current moves the
frequency up, away from resonance (about 5 kHz), too little moves it down.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
