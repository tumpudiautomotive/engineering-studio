# Cooling controller

> Real parts, controlled by a program on an Arduino Uno. Tested on 2026-12-24.

## What it is
Cooling controller: an Arduino Uno reads an LM35DZ temperature sensor and sets the speed of a 5 V fan with a 25 kHz signal. The fan reports its speed back. The sensor warms from 25 to 55 degrees in 0.08 s; the fan follows in 0.02 s here instead of about 0.5 s, so the run stays short.

## How to use it
1. In the Studio choose **File > Examples > Start here > Cooling controller**. An AI assistant uses `get_example` with the key `cooling_fan`.
2. Press **Run** and confirm that you trust the program. It simulates 150 ms and can take up to about 50 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Double-click the board to read or change its program, then run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Fan: 4910 rpm (4801 to 4969)
- Temperature sensor signal (Sensor, pin VOUT): 0.55 V
- Voltage at U1, pin D9: 5 V

## Parts
6 parts: DC supply; Piecewise-linear voltage ramp; LM35DZ temperature sensor; Noctua NF-A4x20 5V PWM fan; 1 capacitor; Arduino Uno.

## The program
Written in C++ (Arduino). From its first lines:

```
Cooling controller: the warmer the LM35 sensor, the faster the fan.
30 C and below: fan off.  50 C and above: full speed.
```

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
