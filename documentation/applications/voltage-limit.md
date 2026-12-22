# PMSM voltage constraint

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: historical registration only; simulation not run.

Apply id_ref=0 A, iq_ref=10 A, speed=100 rad/s, vdc=48 V; repeat at 1000 rad/s. Observe O_id_ref, O_iq_ref, O_voltage, O_feasible, O_limited. Check current magnitude against 30 A limit. For two pole pairs, flux=0.04 Wb, Lq=0.002 H, Rs=0.1 ohm, ideal steady-state dq voltage at 100 rad/s is sqrt(4^2+9^2)=9.85 V. At 1000 rad/s it is sqrt(40^2+81^2)=90.34 V, beyond 48 V bus capability. Exact limiter convention and field weakening policy require verification.

## Historical definition

{
  "key": "pmsm_voltage_limit",
  "label": "Pmsm voltage limit",
  "category": "Motor control",
  "model": {
    "type": "pmsm_voltage_limit",
    "label": "Pmsm voltage limit",
    "params": {
      "poles": 4.0,
      "Ld": 0.001,
      "Lq": 0.002,
      "flux": 0.04,
      "Rs": 0.1,
      "current_limit": 30.0,
      "modulation": 0.95
    }
  },
  "ports": {
    "I_id_ref": "input",
    "I_iq_ref": "input",
    "I_speed": "input",
    "I_vdc": "input",
    "O_out": "output",
    "O_id_ref": "output",
    "O_iq_ref": "output",
    "O_voltage": "output",
    "O_feasible": "output",
    "O_limited": "output"
  },
  "units": {
    "I_id_ref": "A",
    "I_iq_ref": "A",
    "I_speed": "rad/s",
    "I_vdc": "V",
    "O_id_ref": "A",
    "O_iq_ref": "A",
    "O_voltage": "V",
    "O_out": "A"
  },
  "fidelity": "Scalar signal-flow"
}
