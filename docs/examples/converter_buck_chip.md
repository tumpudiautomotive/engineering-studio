# Asynchronous buck converter with the STM32 chip

> Real parts, controlled by a program on an STM32F401RE. Tested on 2026-12-26.

## What it is
The asynchronous buck converter (24 V to 12 V, 1 A) with the bare STM32F401RET6 chip on the board instead of a NUCLEO board: same power stage, same program, same result. The chip needs what the NUCLEO board had on it: a capacitor at every supply pin, a 4.7 µF capacitor at VCAP1 for its core supply, a capacitor at the reset pin NRST, a resistor that holds BOOT0 low so that the program starts from flash, and a header to load the program. The reset capacitor charges through the resistor inside the chip, so the program starts about 5 ms after the supply. Why asynchronous here: at 1 A the diode costs only about 0.2 W, under 2 % of the 12 W output, and there is no second MOSFET that could short the supply when the timing is wrong. The example "Synchronous buck converter" does the same job with a second MOSFET.

## How to use it
1. In the Studio choose **File > Examples > DC converters > Asynchronous buck converter with the STM32 chip**. An AI assistant uses `get_example` with the key `converter_buck_chip`.
2. Press **Run** and confirm that you trust the program. It simulates 17 ms and can take up to about 105 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Output voltage (Cout, pin P): 12 V
- Voltage at Q1, pin S: 12.5 V (-0.425 to 24)

## Parts
36 parts: DC supply; LM7812; TLV1117-33; M20-9990546; LM5109B gate driver; STPS1H100; IRLZ44N MOSFET; 1N5822; 8 resistors, 18 capacitors, 1 inductor; STM32F401RE.

## The program
Written in C. From its first lines:

```
Buck 24 V -> 12 V, 1 A, on the bare STM32F401RET6 chip (16 MHz HSI clock after reset).
TIM1 CH1 on PA8 (pin 41) -> LM5109B HI, 50 kHz. The low-side input LI is tied to ground: a Schottky diode freewheels.
TIM2 interrupts every 100 us: read the output through its divider on PA0 (pin 14), integral control with
feed-forward, active damping of the output filter (KD), and a 5 ms soft start.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
