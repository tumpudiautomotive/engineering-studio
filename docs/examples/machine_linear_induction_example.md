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

## Why it is built this way
These figures describe this design: its parts, values and filter. A noise or load figure over a limit is something to tune in the circuit, not an error of the calculation. How exactly the Studio calculates is measured separately in the [accuracy benchmark](../benchmark.html).

- **Ratings:** The most heavily used rating is the ripple current of Load: 1.19 A of 2 A, 60 %. All other parts have more reserve, which they need for peaks, heat and age.
- **Run time and time step:** It simulates 1.5 s, in steps of at most 100 µs. A longer run shows slower changes and takes longer to calculate.

## Why these parts, values and ratings
"Used" is the highest load in the tested run. Parts with the same task share a row; the text then names the neighbours of the first one.

| Part | Value or type | Why it is there and why this value | How hard it works |
|---|---|---|---|
| Mains | - | The input: 220 V, 50 Hz, three phases. This is mains voltage: dangerous to touch in a real build. | - |
| Motor | Linear induction motor (Shiri and Shoulaie, 220 V) | The motor that is driven. Linear induction motor on an aluminium rail with a steel back, 220 V per phase, 50 Hz, 1.9 A, 4.95 m/s field speed. | - |
| Load | 2 F | Not a capacitor on the bench: it stands for the extra mass on the slide of the motor. | Rating: 2 A ripple current, 60 % used (1.19 A); 50 V voltage, 8 % used (4.19 V) in the tested run. |

## Parts
3 parts: Three-phase AC power source; Linear induction motor (Shiri and Shoulaie, 220 V); 1 capacitor.

## Limits
The result comes from part models, not from a built board. Check the design against the datasheets and measure a prototype before you use it.
