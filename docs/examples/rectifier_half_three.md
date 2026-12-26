# Half-wave rectifier, three-phase

> Real parts. Nothing in this circuit needs a controller. Tested on 2026-12-26.

## What it is
Three-phase half-wave (star point return): three 1N5408 from the phases to the DC plus, load back to neutral.

## How to use it
1. In the Studio choose **File > Examples > Mains, rectifiers and inverters > Half-wave rectifier, three-phase**. An AI assistant uses `get_example` with the key `rectifier_half_three`.
2. Press **Run**. It simulates 100 ms and can take up to about 10 seconds of computing.
3. Read **Waveforms** and compare with the results below.
4. Select a part, change a value in **Properties**, and run again.

## What you should see
Average over the last quarter of the run, with the lowest and highest value in brackets:

- Voltage at Cfilter, pin P: 22.5 V (20 to 24.6)

## Parts
9 parts: 1N5408 × 3; Three-phase AC power source; 4 resistors, 1 capacitor.

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
