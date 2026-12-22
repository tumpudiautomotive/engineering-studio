# HF transformer parasitics and snubber

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0210.html)


Historical registration: `unified:hf_transformer_parasitic_2`; latest Alpha V2 unverified.

## Setup
Add leakage inductance and winding capacitance; observe switch ringing before and after damping.

Use the recorded port and parameter metadata below; confirm exact units and compatible domains in the current application before wiring. Add probes for electrical and mechanical quantities, initialize at rest where appropriate, and run until the measured output settles.

## Engineering principle
Leakage energy=0.5 L I².

## Proposed acceptance test
2 µH at 10 A stores 100 µJ.

## Troubleshooting
Size snubber from measured ringing and loss; verify model bandwidth.

## Historical definition
See the current public component entry for pins and exposed settings.

No native execution, GUI screenshot or actual result verified. Numerical values are proposed ideal benchmarks, not recorded simulation results.
