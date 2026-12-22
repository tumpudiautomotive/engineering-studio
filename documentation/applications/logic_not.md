# Logic not

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: historical registration only; simulation not run.

Connect Constant blocks to I_u. Observe O_out. Run each input combination separately. Expected ideal results: 0→1; 1→0. Check scalar output against expected 0 or 1. If incorrect, inspect input values and port direction. Thresholds, propagation delay and physical voltage levels are not established by this model.

## Historical definition

{
  "key": "logic_not",
  "label": "Logic not",
  "category": "Mathematical / dynamic model",
  "model": {
    "type": "logic_not",
    "label": "Logic not",
    "params": {}
  },
  "ports": {
    "I_u": "input",
    "O_out": "output"
  },
  "units": {},
  "fidelity": "Scalar signal-flow"
}
