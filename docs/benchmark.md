# How accurate is the Studio?

We took 23 circuits whose exact answer can be calculated with a textbook formula, ran them in the Studio, and compared. This page shows every result, including the poor ones.

**This page is about the calculation only:** does the Studio solve a circuit correctly? Whether a circuit is a good design (quiet, cool, no overloaded part) is a different question. It depends on the parts and values somebody chose, and the [Design check](user-guide.md) answers it after each run. A part that is too hot or a drive that is too noisy is not an error of the calculation: the calculation found it.

**In short:** with the settings you get when you just press Run, 22 of the 23 circuits are within 0.30 % of the exact answer. The remaining one is a coil and capacitor swinging almost without loss for 30 swings. The conserving solver, which the Studio chooses for this circuit, is 0.37 % off. ngspice, the other engine, is 24.2 % off with its default method.

## Summary

| Largest error in the circuit | Circuits, automatic time step | Circuits, time step 20 times smaller |
|---|---|---|
| under 0.01 % | 10 | 16 |
| 0.01 to 0.1 % | 8 | 4 |
| 0.1 to 1 % | 4 | 1 |
| over 1 % | 1 | 0 |

Each circuit counts once. When both engines calculated it, the worse result counts. The one circuit over 1 % is the coil and capacitor swinging almost without loss, calculated by ngspice. With the engine the Studio chooses for it, it is 0.37 % off.

Two circuits have no result with the smaller step: the frequency response needs no time step, and the generator stopped at the Studio's limit for the amount of calculation in one run.

## Circuits that swing: what changed

The first benchmark, on 24 December 2026, showed a weakness. The conserving solver took a little energy out of everything that swings, so ringing died out too fast and sine waves came late. It now uses a more exact method. The test circuits are the same as before.

| Circuit, conserving solver | First benchmark, automatic step | Now, automatic step | First benchmark, smaller step | Now, smaller step |
|---|---|---|---|---|
| Coil and capacitor swinging almost without loss, 30 swings | 100 % | 0.37 % | 57.6 % | under 0.01 % |
| RC filter driven by a sine wave | 12.0 % | 0.04 % | 0.60 % | under 0.01 % |
| Mass on a spring | 8.1 % | 0.04 % | 0.46 % | under 0.01 % |
| Ringing after a voltage step | 3.5 % | under 0.01 % | 0.19 % | under 0.01 % |

**How it works now:** the calculation goes forward in small time steps. The old method (backward Euler) was first order: half the step gave half the error. The new one (a two-stage implicit Runge-Kutta method, SDIRK2) is second order: half the step gives about a quarter of the error. It does twice the calculation in each step.

## Where it is still weak, and what to do

- **ngspice with its default method also takes energy out of a swing.** In the coil and capacitor circuit it was 24.2 % off after 30 swings. With the **trapezoidal** method in **Simulation > Settings…** it was 0.17 % off with the same step.
- **Circuits with motors, power switches or nonlinear magnetic cores** on the conserving solver still use the old method, because they need its stability. Ringing in such a circuit still dies out too fast. This benchmark has no such ringing circuit.
- **A signal that is measured in the circuit and fed back** still acts one time step later, as in a digital controller.

When such a circuit rings, resonates or carries a sine wave:

1. Open **Simulation > Settings…** and enter a **Largest time step** of at most 1/1000 of one swing. For 50 Hz that is 20 µs.
2. Run again with half that step. If the result hardly changes, the step is small enough.

Which one calculates my circuit? The Studio chooses. Circuits of only supplies, resistors, coils and capacitors, and anything with motors, mechanics or heat, go to the conserving solver. Circuits with diodes, transistors or program code normally go to ngspice.

## All results

Errors are in percent of the exact value. For a whole curve they are in percent of its full size. Errors over 1 % are in bold.

### Basic circuits

| Circuit and quantity | Exact | Engine | Error, automatic step | Error, smaller step |
|---|---|---|---|---|
| **Voltage divider: 12 V, 10 kΩ and 4.7 kΩ**: Output voltage | 3.8367 V | conserving solver | under 0.001 % | under 0.001 % |
| Output voltage | 3.8367 V | ngspice | under 0.001 % | under 0.001 % |
| **Capacitor charging through a resistor: 5 V, 1 kΩ, 1 µF**: Voltage after 1 ms | 3.1606 V | conserving solver | −0.003 % | −0.003 % |
| Voltage after 1 ms | 3.1606 V | ngspice | +0.007 % | −0.002 % |
| Largest difference anywhere on the curve | the formula | conserving solver | 0.006 % | 0.007 % |
| Largest difference anywhere on the curve | the formula | ngspice | 0.016 % | 0.003 % |
| **Current rising in a coil: 12 V, 10 Ω, 10 mH**: Current after 1 ms | 0.75854 A | conserving solver | under 0.001 % | under 0.001 % |
| Current after 1 ms | 0.75854 A | ngspice | under 0.001 % | under 0.001 % |
| Largest difference anywhere on the curve | the formula | conserving solver | under 0.001 % | under 0.001 % |
| Largest difference anywhere on the curve | the formula | ngspice | under 0.001 % | under 0.001 % |
| **Ringing after a voltage step: 10 V, 10 Ω, 1 mH, 1 µF**: Highest voltage | 16.047 V | conserving solver | −0.001 % | under 0.001 % |
| Highest voltage | 16.047 V | ngspice | +0.010 % | under 0.001 % |
| Largest difference anywhere on the curve | the formula | conserving solver | 0.009 % | under 0.001 % |
| Largest difference anywhere on the curve | the formula | ngspice | 0.076 % | under 0.001 % |
| **Coil and capacitor swinging with almost no loss: 1 mH, 1 µF, 0.1 Ω, 30 swings**: Peak in the last swing | 7.4968 V | conserving solver | −0.37 % | under 0.001 % |
| Peak in the last swing | 7.4968 V | ngspice | **−24 %** | −0.007 % |
| Peak in the last swing | 7.4968 V | ngspice, trapezoidal method | +0.17 % | +0.012 % |
| **RC low-pass filter driven at its corner frequency: 10 V sine, 1 kΩ, 1 µF**: Amplitude | 7.0711 V | conserving solver | +0.012 % | −0.002 % |
| Amplitude | 7.0711 V | ngspice | −0.29 % | −0.003 % |
| Phase | −45 ° | conserving solver | −0.038 % | +0.003 % |
| Phase | −45 ° | ngspice | −0.30 % | +0.002 % |
| **Frequency response of a resonant filter: 10 Ω, 1 mH, 1 µF, 100 Hz to 100 kHz**: Highest gain | 3.201 | frequency analysis | under 0.001 % | – |
| Largest difference anywhere on the curve | the formula | frequency analysis | under 0.001 % | – |
| **Two coupled coils with a load: 10 V, 1 kHz, L1 = 10 mH, L2 = 40 mH, coupling 0.98, load 100 Ω**: Output amplitude | 19.411 V | conserving solver | +0.042 % | under 0.001 % |
| Output amplitude | 19.411 V | ngspice | −0.011 % | under 0.001 % |
| **Three-phase supply with a star load: 230 V, 50 Hz, 10 Ω per phase**: Line voltage | 398.37 V rms | conserving solver | under 0.001 % | under 0.001 % |
| Line voltage | 398.37 V rms | ngspice | under 0.001 % | under 0.001 % |
| Total power | 15870 W | conserving solver | under 0.001 % | under 0.001 % |
| Total power | 15870 W | ngspice | under 0.001 % | under 0.001 % |

### Diodes, transistors and amplifiers

| Circuit and quantity | Exact | Engine | Error, automatic step | Error, smaller step |
|---|---|---|---|---|
| **Diode with a resistor: 5 V, 1 kΩ, Is = 10 fA, 27 °C**: Diode voltage | 0.69289 V | ngspice | under 0.001 % | under 0.001 % |
| Current | 4.3071 mA | ngspice | under 0.001 % | under 0.001 % |
| **MOSFET as a current source: Vgs = 4 V, Vth = 2 V, K = 0.5 A/V², 10 Ω, 24 V**: Drain current | 1 A | ngspice | under 0.001 % | under 0.001 % |
| **Transistor amplifier stage: 12 V, base 1 MΩ, collector 5 kΩ, β = 100**: Collector voltage | 6.3292 V | ngspice | under 0.001 % | under 0.001 % |
| **The Studio's amplifier part with feedback: open-loop gain 1000, 1 kHz, gain set to 10**: Final output | 4.9505 V | ngspice | under 0.001 % | under 0.001 % |
| Output after 1.576 µs (one time constant) | 3.1293 V | ngspice | +0.003 % | under 0.001 % |

### Rectifiers and power converters

| Circuit and quantity | Exact | Engine | Error, automatic step | Error, smaller step |
|---|---|---|---|---|
| **One-diode rectifier: 325 V peak, 50 Hz, 100 Ω**: Average output | 103.45 V | ngspice | −0.028 % | −0.004 % |
| **Four-diode bridge rectifier: 325 V peak, 50 Hz, 100 Ω**: Average output | 206.9 V | ngspice | −0.016 % | −0.009 % |
| **Three-phase six-diode rectifier: 230 V per phase, 50 Hz, 50 Ω**: Average output | 537.99 V | ngspice | −0.014 % | −0.007 % |
| **Step-down converter: 24 V, 100 kHz, duty 50 %, 100 µH, 22 µF, 6 Ω**: Average output | 12 V | ngspice | −0.061 % | −0.062 % |
| Coil current, peak to peak | 0.6 A | ngspice | +0.21 % | −0.008 % |
| **The same converter at light load (coil current reaches zero): 24 V, duty 30 %, 20 µH, 50 Ω**: Average output | 15.314 V | ngspice | +0.13 % | +0.10 % |
| **Step-up converter: 12 V, 100 kHz, duty 50 %, 100 µH, 47 µF, 24 Ω**: Average output | 24 V | ngspice | −0.035 % | −0.055 % |

### Motors, mechanics and heat

| Circuit and quantity | Exact | Engine | Error, automatic step | Error, smaller step |
|---|---|---|---|---|
| **DC motor starting on 24 V: 0.5 Ω, 5 mH, 0.1 V·s/rad, 0.01 kg·m², friction 0.001**: Final speed | 228.57 rad/s | conserving solver | under 0.001 % | under 0.001 % |
| Largest speed difference anywhere on the curve | the formula | conserving solver | 0.20 % | 0.010 % |
| **Permanent-magnet motor turned as a generator, no load: 100 rad/s, 4 pole pairs, 35 mWb**: Line voltage | 24.249 V peak | conserving solver | under 0.001 % | stopped at the work limit |
| **Mass on a spring with a damper: 1 kg, 100 N/m, 2 N·s/m, pushed with 10 N**: Highest speed | 0.8626 m/s | conserving solver | −0.021 % | under 0.001 % |
| Largest difference anywhere on the curve | the formula | conserving solver | 0.037 % | under 0.001 % |
| **A part warming up: 10 W, 2 K/W, 100 J/K, air at 25 °C**: Temperature rise after 200 s | 12.642 K | conserving solver | under 0.001 % | under 0.001 % |
| Largest difference anywhere on the curve | the formula | conserving solver | under 0.001 % | under 0.001 % |

## The formulas

| Circuit | Exact answer | Where it comes from |
|---|---|---|
| Voltage divider | V = 12 · 4.7 / (10 + 4.7) | Ohm's and Kirchhoff's laws |
| Capacitor charging through a resistor | v(t) = 5 · (1 − e^(−t/RC)) | Ohm's and Kirchhoff's laws |
| Current rising in a coil | i(t) = 12/10 · (1 − e^(−t·R/L)) | Ohm's and Kirchhoff's laws |
| Ringing after a voltage step | v(t) = 10 · (1 − e^(−αt)(cos ωt + (α/ω) sin ωt)), α = R/2L, ω = √(1/LC − α²) | Linear second-order circuit theory (Nilsson and Riedel, Electric Circuits) |
| Coil and capacitor swinging with almost no loss | Peak after n swings = 10 · e^(−αnT), α = R/2L | Linear second-order circuit theory (Nilsson and Riedel, Electric Circuits) |
| RC low-pass filter driven at its corner frequency | Amplitude = 10/√2, phase = −45°, at f = 1/(2πRC) | Ohm's and Kirchhoff's laws |
| Frequency response of a resonant filter | H = 1 / (1 − ω²LC + jωRC) | Linear second-order circuit theory (Nilsson and Riedel, Electric Circuits) |
| Two coupled coils with a load | Complex coil equations with M = k√(L1·L2) | Linear second-order circuit theory (Nilsson and Riedel, Electric Circuits) |
| Three-phase supply with a star load | Line voltage = √3 · 230, power = 3 · 230² / 10 | Ohm's and Kirchhoff's laws |
| Diode with a resistor | Shockley: I = Is · (e^(V/Vt) − 1), solved together with 5 V = I·R + V | Sedra and Smith, Microelectronic Circuits |
| MOSFET as a current source | I = ½ · K · (Vgs − Vth)² | Sedra and Smith, Microelectronic Circuits |
| Transistor amplifier stage | Ic = β · Ib, Ib from the base loop with Vbe = Vt · ln(Ic/Is) | Sedra and Smith, Microelectronic Circuits |
| The Studio's amplifier part with feedback | Gain = A / (1 + A·β), time constant = 1 / (2π · f · (1 + A·β)) | Sedra and Smith, Microelectronic Circuits |
| One-diode rectifier | Average = Vpeak / π | Mohan, Undeland and Robbins, Power Electronics |
| Four-diode bridge rectifier | Average = 2 · Vpeak / π | Mohan, Undeland and Robbins, Power Electronics |
| Three-phase six-diode rectifier | Average = 3√2 / π · V(line) | Mohan, Undeland and Robbins, Power Electronics |
| Step-down converter | Vout = D · Vin, current ripple = (Vin − Vout) · D / (L · f) | Erickson and Maksimović, Fundamentals of Power Electronics |
| The same converter at light load (coil current reaches zero) | Vout = 2·Vin / (1 + √(1 + 4K/D²)), K = 2L·f/R | Erickson and Maksimović, Fundamentals of Power Electronics |
| Step-up converter | Vout = Vin / (1 − D) | Erickson and Maksimović, Fundamentals of Power Electronics |
| DC motor starting on 24 V | L·di/dt = V − R·i − k·ω and J·dω/dt = k·i − B·ω, solved exactly | Two linear equations of the motor (Fitzgerald, Kingsley and Umans, Electric Machinery) |
| Permanent-magnet motor turned as a generator, no load | Line voltage peak = √3 · p · ω · Ψ | Synchronous machine equations (Fitzgerald, Kingsley and Umans, Electric Machinery) |
| Mass on a spring with a damper | v(t) = F/(m·ω) · e^(−αt) · sin ωt, α = c/2m, ω = √(k/m − α²) | Linear second-order system theory |
| A part warming up | ΔT(t) = P · Rth · (1 − e^(−t/(Rth·Cth))) | Heat balance of one thermal mass |

## How it was done

- **63 runs on 2026-12-26**, version 1.1.0-rc4, on a Windows computer, through the same program call as the **Run** button.
- **The rules were set before the first run:** every circuit runs with the automatic time step (run time divided by 1000) and with a step 20 times smaller. Everything else stays at its default. The one extra is the trapezoidal method for the swinging coil and capacitor, added after its poor result and shown beside it.
- **After the first benchmark we improved the solver, not the test.** The circuits, formulas and steps stayed the same.
- **The exact values are calculated from the formulas**, never taken from a simulation.
- **Nearly perfect parts, on purpose.** A formula for a perfect diode can only be checked with a nearly perfect diode. These are test circuits; real designs in the Studio use real parts.
- **Three corrections to the test itself** after the first trial runs. Averages are now taken over exactly whole periods; before, the window could start one sample off. The amplifier test ended before the output had settled, so it now runs longer. The nearly perfect diode first had no capacitance at all, which stopped the step-up converter at the work limit; it now has 100 pF and 1 mΩ in all circuits.
- **Part of the converter errors is the formula.** The textbook formulas ignore the ripple of the output voltage and the small losses in our nearly perfect switch and diode. For the converter at light load, a capacitor ten times larger brought the error down to 0.03 %.
- All numbers as data, with the simulated values: [benchmark.json](benchmark.json).

## What it does not show

- It checks the **calculation**, not whether a part model behaves like the real part. That depends on its datasheet values.
- Nothing here was measured on real hardware, and no other simulator was compared.
- It does not cover the board checks (temperature with copper, electrical noise), field calculations or program code.

Treat a simulation as a good estimate. Build a prototype and measure it.
