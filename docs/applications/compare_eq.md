# Compare eq

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.


Status: simulation not run.

Connect Constant blocks to I_a, I_b. Observe O_out. Run each input combination separately. Expected ideal results: (2,2)→1; (2,3)→0. Check scalar output against expected 0 or 1. If incorrect, inspect input values and port direction. Thresholds, propagation delay and physical voltage levels are not established by this model.

## Definition

{
  "key": "compare_eq",
  "label": "Compare eq",
  "category": "Mathematical / dynamic model",
  "model": {
    "type": "compare_eq",
    "label": "Compare eq",
    "params": {}
  },
  "ports": {
    "I_a": "input",
    "I_b": "input",
    "O_out": "output"
  },
  "units": {},
  "fidelity": "Scalar signal-flow"
}
