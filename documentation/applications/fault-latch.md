# Converter protection latch

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: historical registration only; simulation not run.

Set imax=50 A, vmin=10 V, vmax=100 V, tmax=125 C, delay=1 ms. Apply current=20 A, bus=48 V, temperature=40 C, enable=1, reset=0. Raise current to 60 A for 5 ms; observe O_fault and O_overcurrent. Return to 20 A and check latch persistence, then pulse reset. Expected safety behavior: inhibit after qualified fault, remain inhibited until valid reset. Exact timing and reset priority require source verification.

## Historical definition

{
  "key": "converter_fault_latch",
  "label": "Converter fault latch",
  "category": "Motor control",
  "model": {
    "type": "converter_fault_latch",
    "label": "Converter fault latch",
    "params": {
      "imax": 50.0,
      "vmin": 10.0,
      "vmax": 100.0,
      "tmax": 125.0,
      "delay": 0.001
    }
  },
  "ports": {
    "I_current": "input",
    "I_bus": "input",
    "I_temperature": "input",
    "I_enable": "input",
    "I_reset": "input",
    "O_out": "output",
    "O_fault": "output",
    "O_overcurrent": "output",
    "O_overvoltage": "output",
    "O_undervoltage": "output",
    "O_overtemperature": "output"
  },
  "units": {
    "I_current": "A",
    "I_bus": "V",
    "I_temperature": "degC"
  },
  "fidelity": "Scalar signal-flow"
}
