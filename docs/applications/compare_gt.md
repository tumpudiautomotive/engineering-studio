# Compare gt

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: historical registration only; simulation not run.

Connect Constant blocks to I_a, I_b. Observe O_out. Run each input combination separately. Expected ideal results: (3,2)→1; (2,3)→0; (2,2)→0. Check scalar output against expected 0 or 1. If incorrect, inspect input values and port direction. Thresholds, propagation delay and physical voltage levels are not established by this model.

## Historical definition

{
  "key": "compare_gt",
  "label": "Compare gt",
  "category": "Mathematical / dynamic model",
  "model": {
    "type": "compare_gt",
    "label": "Compare gt",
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
