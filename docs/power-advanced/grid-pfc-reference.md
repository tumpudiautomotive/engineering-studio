# Active PFC reference

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0091.html)


Historical registration: `unified:grid_pfc_reference`; latest Alpha V2 unverified.

## Setup
Use rectified line voltage, boost stage, current loop and outer bus loop.

Use the recorded port and parameter metadata below; confirm exact units and compatible domains in the current application before wiring. Add probes for electrical and mechanical quantities, initialize at rest where appropriate, and run until the measured output settles.

## Engineering principle
For unity PF sinusoidal input, P=Vrms Irms.

## Proposed acceptance test
230 V RMS and 460 W ideal input require 2 A RMS.

## Troubleshooting
Check zero crossing, current distortion and bus headroom.

## Historical definition
See the current public component entry for pins and exposed settings.

No native execution, GUI screenshot or actual result verified. Numerical values are proposed ideal benchmarks, not recorded simulation results.
