# TVS clamp

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0206.html)


Historical registration: `unified:switch_tvs`; latest Alpha V2 unverified.

## Setup
Connect across protected node with source impedance and transient source.

Use the recorded port and parameter metadata below; confirm exact units and compatible domains in the current application before wiring. Add probes for electrical and mechanical quantities, initialize at rest where appropriate, and run until the measured output settles.

## Engineering principle
Pulse energy=integral of clamp voltage times current.

## Proposed acceptance test
At 40 V and 5 A for 10 µs expect 2 mJ.

## Troubleshooting
Check dynamic clamp voltage and pulse rating.

## Historical definition
See the current public component entry for pins and exposed settings.

No native execution, GUI screenshot or actual result verified. Numerical values are proposed ideal benchmarks, not recorded simulation results.
