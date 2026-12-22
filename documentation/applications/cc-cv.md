# CC-CV battery charger

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: conceptual; native support not confirmed; simulation not run.

Use a current-limited converter and a cell model with documented chemistry. Illustrative 1S Li-ion: 4.2 V CV, 1 A CC, 0.1 A termination only if cell datasheet permits. Connect battery voltage/current feedback to independent voltage/current regulators; select lower duty demand, apply anti-windup and limits. Test transition from 3.5 V initial cell voltage to CV and taper. Verify current never exceeds limit beyond declared transient tolerance, voltage remains within cell limit, reverse current blocked, and sensor faults inhibit charging. Actual battery and controller ports require reconciliation.
