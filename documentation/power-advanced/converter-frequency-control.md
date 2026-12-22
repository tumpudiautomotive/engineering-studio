# Resonant converter control

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0089.html)


Historical registration: `unified:converter_frequency_control`; latest Alpha V2 unverified.

## Setup
Connect frequency command to resonant bridge and tank; sweep around resonance.

Use the recorded port and parameter metadata below; confirm exact units and compatible domains in the current application before wiring. Add probes for electrical and mechanical quantities, initialize at rest where appropriate, and run until the measured output settles.

## Engineering principle
Series resonance f=1/(2π√LC).

## Proposed acceptance test
10 µH and 100 nF give approximately 159.15 kHz.

## Troubleshooting
LLC gain also depends on magnetizing inductance and load.

## Historical definition
See the current public component entry for pins and exposed settings.

No native execution, GUI screenshot or actual result verified. Numerical values are proposed ideal benchmarks, not recorded simulation results.
