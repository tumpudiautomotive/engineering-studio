# Linear induction motor on the mains

> Real parts. Nothing in this circuit needs a controller. Tested on 2026-12-26.

## What it is
Linear induction motor straight on the mains with 2 kg on its slide. The slide runs up to 4.3 m/s, 14 % slower than the field, because friction and the rail need slip. In the circuit the mass is a capacitor: 1 F stands for 1 kg.

## How to use it
1. In the Studio choose **File > Examples > Motors and drives > Linear induction motor on the mains**. An AI assistant uses `get_example` with the key `machine_linear_induction_example`.
2. Press **Run**. It simulates 1.5 s and can take up to about 10 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Select a part, change a value in **Properties**, and run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Speed of Motor: 4.09 m/s (3.96 to 4.19)

## Parts
3 parts: Three-phase AC power source; Linear induction motor (Shiri and Shoulaie, 220 V); 1 capacitor.

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
