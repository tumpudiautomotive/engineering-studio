# GaN FET

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0202.html)


Historical registration: `unified:switch_gan`; latest Alpha V2 unverified.

## Setup
Use compatible driver and short gate loop; compare reverse conduction.

Use the recorded port and parameter metadata below; confirm exact units and compatible domains in the current application before wiring. Add probes for electrical and mechanical quantities, initialize at rest where appropriate, and run until the measured output settles.

## Engineering principle
Switching loss≈(Eon+Eoff)fs.

## Proposed acceptance test
20 µJ total at 100 kHz gives 2 W.

## Troubleshooting
Do not assume silicon body-diode behavior.

## Historical definition
See the current public component entry for pins and exposed settings.

No native execution, GUI screenshot or actual result verified. Numerical values are proposed ideal benchmarks, not recorded simulation results.
