# Synchronous MOSFET buck converter

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: conceptual; native support not confirmed; simulation not run.

24 V input, 12 V/5 A target, 50 kHz, 120 µH, 220 µF, 2.4 ohm load. Two 60 V class NMOS, half-bridge driver, 12 V driver supply, 470 nF bootstrap, fast diode, 10 ohm gate resistors, 10 kohm gate-source pull-downs, 470 µF input capacitor and driver decoupling. Connect Q1 drain to input, Q1 source and Q2 drain to SW, Q2 source to ground. SW to L to output; C and load from output to ground. Driver HO to Q1 gate, LO to Q2 gate, VS to SW, VB to bootstrap positive; bootstrap capacitor VB–VS and diode anode VCC cathode VB. Configure complementary PWM with 200 ns dead time, verify VGS relative to each source and no overlap. Initial transient 20 ms, max step 20 ns; refine for convergence. Ideal duty 0.5, ripple 1 A, peak 5.5 A, ripple estimate 31.4 mV with 20 milliohm ESR. Check startup current, bootstrap refresh, voltage overshoot, losses. 22 µH gives 5.45 A ripple; recommend 120 µH for 1 A target. Actual driver pin mapping, device models and project format pending source audit.
