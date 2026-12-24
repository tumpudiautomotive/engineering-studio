# BLDC Hall six-step

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: historical registration only; simulation not run.

Set period=0.00005 s, deadtime=0.0000002 s, logic_high=3.3. Apply Hall inputs 001, 101, 100, 110, 010, 011 in sequence; duty=0.5, enable=1. Observe six gate outputs, sector, valid and inhibit. Expected: one active high-side and one active low-side phase per sector during active conduction; no same-leg overlap. Test 000 and 111 for invalid-state inhibition. Exact phase mapping and PWM strategy require source verification. Do not connect outputs directly to power MOSFET gates.

## Historical definition

{
  "key": "bldc_six_step",
  "label": "BLDC Hall six-step gate commands",
  "category": "Motor control",
  "model": {
    "type": "bldc_six_step",
    "label": "BLDC Hall six-step gate commands",
    "params": {
      "period": 0.002,
      "deadtime": 0.0001,
      "logic_high": 3.3
    }
  },
  "ports": {
    "I_hall_a": "input",
    "I_hall_b": "input",
    "I_hall_c": "input",
    "I_duty": "input",
    "I_enable": "input",
    "O_out": "output",
    "O_ha": "output",
    "O_la": "output",
    "O_hb": "output",
    "O_lb": "output",
    "O_hc": "output",
    "O_lc": "output",
    "O_valid": "output",
    "O_sector": "output",
    "O_clipped": "output",
    "O_inhibit": "output"
  },
  "units": {
    "O_out": "V",
    "O_ha": "V",
    "O_la": "V",
    "O_hb": "V",
    "O_lb": "V",
    "O_hc": "V",
    "O_lc": "V"
  },
  "fidelity": "Scalar signal-flow"
}
