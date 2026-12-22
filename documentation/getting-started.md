# Getting started with Engineering Studio

> Phase 1 candidate 05 is for private local engineering trials; not a production release. The limited static browser demo has a different feature set.

## Start a circuit
**First read [Real parts first](real-parts-first.html):** build with parts you can buy; ideal blocks only when no real part or datasheet part exists.

1. Open Studio using the installation prepared by your test operator. Start with the blank schematic.
2. Search the component library by name. Place the required source, component and load. Connect terminals with wires and add the correct reference/ground.
3. Double-click or use the component properties panel to check all settings, units and ratings. Select a suitable solver and set a finite simulation time.
4. Run, open Scope/Waveforms, select the required signals, and use Diagnostics to investigate reported issues. Stop before editing design-critical inputs; save your project as a new version and rerun.
5. For a first trial, follow the [RC circuit example](tested-examples.html) and compare with its independent expected output.

## Workspaces
- Circuit and system: create a schematic, choose electrical or signal/physical components, inspect plots and verify results.
- Embedded: select an exact supported board and firmware format; native CPU subsets need an operator-configured runtime. Do not assume a vendor SDK or peripheral is supported.
- Motors and converters: start from a bundled example; review the plant, control and protection assumptions.
- PCB: open the PCB workspace, assign footprints, review rules, route and check DRC. Native DRC requires KiCad configured locally. A completed DRC is not a passed board.
- Datasheet import: review the extracted draft and manually verify pins, units, values and applicable limits. Image-only or complex datasheets can require additional review.
- Analysis: thermal, EMI and system previews are engineering aids; full multiphysics qualification is not established.

Use the [component catalogue](index.html), [GUI learning guides](gui/index.html) and [tested examples](tested-examples.html). Where an earlier instructional page differs from your installed interface, use this candidate's current records and ask the test operator for guidance.

## Safe trial
Work on copies, save frequently, use trusted local examples only and keep the simulator local. Validation on actual hardware and engineering safety checks remain necessary. Do not connect unknown firmware or real hardware based only on a simulation.
