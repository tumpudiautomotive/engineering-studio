# Ready examples

129 examples, all from real parts. 117 of them run a program on a real microcontroller board; the other 12 have nothing to control, such as plain rectifiers and motors on the mains. Open one with **File > Examples**, or let an AI assistant copy it with `get_example`. Change it, run it again, and see what happens.

Every example was run on 2026-12-26 with the limits every visitor has. The table shows the first measured value: the average over the last quarter of the run. Click a name for the steps, all results with their curves, the parts and the wiring.

## What these examples show, and what not
Two questions are easy to mix up:

| Question | It depends on | Where to look |
|---|---|---|
| Does the Studio calculate correctly? | the software | [Accuracy benchmark](benchmark.html): circuits with a known exact answer |
| Is this circuit a good design: quiet, cool, no overloaded part? | the parts and values that were chosen | the page of the example, and the Design check in **Results** after each run |

The examples are working starting points, not finished products. Some are still over a noise limit or load a part heavily. Their pages say so, so that you can tune them.

## The first circuit: RC
Place a 5 V DC source, a 1 kΩ resistor and a 1 µF capacitor. Source negative and capacitor negative go to ground, source positive to the resistor, and the other end of the resistor to the capacitor. Run 4 ms. The capacitor reaches about 3.16 V after 1 ms, 4.32 V after 2 ms and 4.91 V after 4 ms.

## Start here
Small circuits to learn the Studio with.

| Example | Result | Board | Parts |
|---|---|---|---|
| [Cooling controller](examples/cooling_fan.html) | Speed of Fan: 4910 rpm | Arduino Uno | 6 |
| [Blink an LED](examples/beginner_blink.html) | Voltage at U1, pin D8: 1.6 V | Arduino Uno | 4 |
| [Say Hi](examples/beginner_hello.html) | Voltage at U1, pin D13: 2.22 V | Arduino Uno | 2 |
| [Traffic light](examples/beginner_traffic.html) | Voltage at U1, pin D8: 0 V | Arduino Uno | 8 |
| [Button switches an LED](examples/beginner_button.html) | Voltage at U1, pin D2: 3.33 V | Arduino Uno | 5 |
| [Thermometer with alarm](examples/beginner_temperature.html) | Temperature at Sensor: 39.7 °C | Arduino Uno | 6 |
| [Night light](examples/beginner_night_light.html) | Light on Sensor: 2.85 lux | Arduino Uno | 7 |
| [Seven-segment counter](examples/beginner_counter.html) | Voltage at Display, pin A: 1.9 V | Arduino Uno | 10 |
| [Keypad and display](examples/beginner_keypad.html) | Voltage at Display, pin A: 1.9 V | Arduino Uno | 11 |
| [Doorbell](examples/beginner_doorbell.html) | Voltage at U1, pin D2: 5 V | Arduino Uno | 5 |
| [Switch by text command](examples/beginner_command.html) | Voltage at U1, pin D8: 4.78 V | Arduino Uno | 4 |

## DC converters
One input supply and a program on a microcontroller board that measures the output and controls the switches.

| Example | Result | Board | Parts |
|---|---|---|---|
| [Battery charger, 24 V to 2 cells (buck)](examples/converter_cccv_buck.html) | Voltage at Rsh, pin N: 7.42 V | NUCLEO-F401RE | 34 |
| [Battery charger, 12 V to 4 cells (boost)](examples/converter_cccv_boost.html) | Voltage at Rsh, pin N: 16.8 V | NUCLEO-F401RE | 27 |
| [LLC converter, 8 V output](examples/converter_llc_frequency.html) | Output voltage (Cout, pin P): 8.26 V | NUCLEO-F401RE | 50 |
| [Asynchronous buck converter](examples/converter_buck.html) | Output voltage (Cout, pin P): 12 V | NUCLEO-F401RE | 27 |
| [Asynchronous buck converter with the STM32 chip](examples/converter_buck_chip.html) | Output voltage (Cout, pin P): 12 V | STM32F401RE | 39 |
| [Boost converter](examples/converter_boost.html) | Output voltage (Cout, pin P): 24 V | NUCLEO-F401RE | 20 |
| [Inverting buck-boost converter](examples/converter_buck_boost.html) | Voltage at Cout, pin N: -12 V | NUCLEO-F401RE | 31 |
| [Synchronous buck converter](examples/converter_sync_buck.html) | Output voltage (Cout, pin P): 12 V | NUCLEO-F401RE | 28 |
| [Synchronous boost converter](examples/converter_sync_boost.html) | Output voltage (Cout, pin P): 24 V | NUCLEO-F401RE | 24 |
| [Four-switch buck-boost converter](examples/converter_four_switch.html) | Output voltage (Cout, pin P): 30 V | NUCLEO-F401RE | 39 |
| [SEPIC converter](examples/converter_sepic.html) | Output voltage (Cout, pin P): 11.8 V | NUCLEO-F401RE | 26 |
| [Ćuk converter](examples/converter_cuk.html) | Voltage at Cout, pin N: -12.1 V | NUCLEO-F401RE | 26 |
| [Zeta converter](examples/converter_zeta.html) | Output voltage (Cout, pin P): 11.9 V | NUCLEO-F401RE | 33 |
| [Interleaved buck converter](examples/converter_interleaved_buck.html) | Output voltage (Cout, pin P): 12 V | NUCLEO-F401RE | 37 |
| [Interleaved boost converter](examples/converter_interleaved_boost.html) | Output voltage (Cout, pin P): 24 V | NUCLEO-F401RE | 27 |
| [Flyback converter](examples/converter_flyback.html) | Output voltage (Cout, pin P): 12 V | NUCLEO-F401RE | 38 |
| [Forward converter](examples/converter_forward.html) | Output voltage (Cout, pin P): 12 V | NUCLEO-F401RE | 43 |
| [Push-pull converter](examples/converter_push_pull.html) | Output voltage (Cout, pin P): 12 V | NUCLEO-F401RE | 45 |
| [Half-bridge converter](examples/converter_half_bridge.html) | Output voltage (Cout, pin P): 12 V | NUCLEO-F401RE | 48 |
| [Full-bridge converter](examples/converter_full_bridge.html) | Output voltage (Cout, pin P): 12 V | NUCLEO-F401RE | 58 |
| [LLC converter](examples/converter_llc.html) | Output voltage (Cout, pin P): 12.1 V | NUCLEO-F401RE | 50 |
| [Series resonant converter](examples/converter_series_resonant.html) | Output voltage (Cout, pin P): 12.1 V | NUCLEO-F401RE | 59 |
| [Dual active bridge converter](examples/converter_dab.html) | Output voltage (Cout, pin P): 12 V | NUCLEO-F401RE | 59 |

## Mains, rectifiers and inverters
Circuits on an AC source. The plain diode rectifiers need no control; the others run a program on an Arduino Uno or an STM32 board.

| Example | Result | Board | Parts |
|---|---|---|---|
| [Bridge rectifier, single-phase](examples/rectifier_single_phase.html) | Voltage at Cfilter, pin P: 9.48 V | none needed | 11 |
| [SCR full-wave rectifier](examples/rectifier_scr_center.html) | Voltage at Load, pin N: -11.7 V | Arduino Uno | 32 |
| [TRIAC lamp dimmer](examples/ac_triac_phase.html) | Voltage at Load, pin P: -4.24 V | Arduino Uno | 20 |
| [Cycloconverter](examples/ac_cyclo_resistive.html) | Voltage at Load, pin P: -3.9 V | Arduino Uno | 84 |
| [Matrix switching, three-phase](examples/ac_matrix_resistive.html) | Voltage at LoadX, pin P: 9.19 V | Arduino Uno | 199 |
| [Boost PFC with current loop](examples/pfc_boost_feedback.html) | Output voltage (Cout, pin P): 37.4 V | NUCLEO-F401RE | 40 |
| [Series resonant load, frequency control](examples/resonant_series_frequency.html) | Voltage at Load, pin P: 11.9 V | NUCLEO-F401RE | 31 |
| [Half-wave rectifier, single-phase](examples/rectifier_half_single.html) | Voltage at Cfilter, pin P: 20.1 V | none needed | 8 |
| [Half-wave rectifier, three-phase](examples/rectifier_half_three.html) | Voltage at Cfilter, pin P: 22.5 V | none needed | 18 |
| [Boost PFC, voltage loop only](examples/pfc_boost.html) | Output voltage (Cout, pin P): 35.6 V | NUCLEO-F401RE | 37 |
| [Interleaved boost PFC](examples/pfc_interleaved.html) | Output voltage (Cout, pin P): 37.5 V | NUCLEO-F401RE | 42 |
| [Totem-pole PFC](examples/pfc_totem_pole.html) | Output voltage (Cout, pin P): 30.4 V | NUCLEO-F401RE | 54 |
| [Active rectifier, three-phase](examples/rectifier_active_three.html) | Output voltage (Cout, pin P): 34.1 V | STM32F4 Discovery | 87 |
| [Vienna rectifier, three-phase](examples/rectifier_vienna.html) | Voltage at Cup, pin P: 41.3 V | NUCLEO-F401RE | 116 |
| [AC heater controller](examples/ac_voltage_controller.html) | Voltage at Heater, pin P: -0.116 V | Arduino Uno | 20 |
| [Matrix converter, three-phase in, one out](examples/ac_matrix_three.html) | Voltage at LoadX, pin P: 14.4 V | NUCLEO-F401RE | 95 |
| [Bridge rectifier, three-phase](examples/rectifier_three_phase.html) | Voltage at Cfilter, pin P: 40.5 V | none needed | 21 |
| [Three-level (NPC) inverter leg](examples/npc_switching.html) | Voltage at LoadA, pin P: 5.15 V | NUCLEO-F401RE | 91 |
| [Three-phase inverter in overmodulation](examples/overmod_switching.html) | Voltage at LoadA, pin P: 1.95 V | STM32F4 Discovery | 46 |

## Motors and drives
Real motors and generators on a supply, a bridge or an inverter.

| Example | Result | Board | Parts |
|---|---|---|---|
| [DC motor with a switched load](examples/motor.html) | Speed of Motor: 356 rad/s | STM32F4 Discovery | 22 |
| [DC motor straight on a supply](examples/machine_dc.html) | Speed of Motor: 363 rad/s | none needed | 15 |
| [Induction motor, open-loop V/f](examples/machine_vf.html) | Speed of Motor: 41.6 rad/s | STM32F4 Discovery | 33 |
| [Induction motor, closed-loop V/f](examples/machine_vf_closed.html) | Speed of Motor: 48.6 rad/s | STM32F4 Discovery | 35 |
| [V/f drive on a DC supply](examples/vfd_dc.html) | Speed of Motor: 41.9 rad/s | STM32F4 Discovery | 33 |
| [V/f drive on single-phase mains](examples/vfd_single.html) | Speed of Motor: 30.7 rad/s | STM32F4 Discovery | 41 |
| [V/f drive on three-phase mains](examples/vfd_three.html) | Speed of Motor: 30.6 rad/s | STM32F4 Discovery | 55 |
| [V/f drive: bootstrap supply](examples/vfd_bootstrap.html) | Voltage at Inverter, pin VBOOTU: 217 V | STM32F4 Discovery | 33 |
| [V/f drive set by a potentiometer](examples/vfd_c.html) | Speed of Motor: 40.8 rad/s | STM32F4 Discovery | 35 |
| [Alternator with a resistive load](examples/machine_generator.html) | Voltage at Alternator, pin U: -0.0544 V | none needed | 27 |
| [Universal motor on AC](examples/machine_universal_ac.html) | Speed of Motor: 259 rad/s | none needed | 6 |
| [Single-phase motor with run capacitor](examples/machine_capacitor_run.html) | Speed of Motor: 188 rad/s | none needed | 7 |
| [Slip-ring motor with rotor resistors](examples/machine_wound_rotor.html) | Speed of Motor: 86.7 rad/s | none needed | 7 |
| [Slip-ring motor with a rotor supply](examples/machine_dfig.html) | Speed of Motor: 94.1 rad/s | STM32F4 Discovery | 73 |
| [Stepper motor, full steps](examples/machine_stepper.html) | Speed of Motor: 0.0364 rad/s | STM32F4 Discovery | 68 |
| [Reluctance motor, one phase](examples/machine_srm_coils.html) | Speed of Motor: -0.0346 rad/s | none needed | 5 |
| [Alternator with a field winding](examples/machine_sync_alternator.html) | Voltage at Alternator, pin U: 48.2 V | none needed | 7 |
| [Linear motor with magnets](examples/machine_linear_pm_example.html) | Speed of Motor: 0.567 m/s | STM32F4 Discovery | 70 |
| [Linear induction motor on the mains](examples/machine_linear_induction_example.html) | Speed of Motor: 4.09 m/s | none needed | 3 |
| [DC motor on an H-bridge](examples/machine_dc_hbridge.html) | Speed of Motor: 31.4 rad/s | STM32F4 Discovery | 55 |

## Motor control
Real motors with sensors, power stage and a control program on a microcontroller board.

| Example | Result | Board | Parts |
|---|---|---|---|
| [Stepper switching](examples/control_stepper_switching.html) | Speed of Motor: 5.56 rad/s | STM32F4 Discovery | 84 |
| [SRM switching](examples/control_srm_switching.html) | Speed of Motor: 40.6 rad/s | STM32F4 Discovery | 41 |
| [BLDC sinusoidal](examples/control_bldc_sinusoidal.html) | Speed of Motor: 70 rad/s | STM32F4 Discovery | 76 |
| [IPMSM FOC](examples/control_ipmsm_foc.html) | Speed of Motor: 9.91 rad/s | STM32F4 Discovery | 76 |
| [SynRM FOC](examples/control_synrm_foc.html) | Speed of Motor: 14.6 rad/s | STM32F4 Discovery | 35 |
| [Induction FOC](examples/control_induction_foc.html) | Speed of Motor: 27.1 rad/s | STM32F4 Discovery | 42 |
| [DC position servo](examples/control_dc_position_servo.html) | Speed of Motor: 3.46 rad/s | STM32F4 Discovery | 50 |
| [SRM torque sharing (hard chop)](examples/control_srm_torque_switching.html) | Speed of Motor: 11.2 rad/s | STM32F4 Discovery | 48 |
| [SRM torque sharing (soft chop)](examples/control_srm_torque_soft_switching.html) | Speed of Motor: 12.8 rad/s | STM32F4 Discovery | 41 |
| [SRM saturation and protection](examples/control_srm_saturated_protected.html) | Speed of Motor: 8.32 rad/s | STM32F4 Discovery | 41 |
| [Universal motor AC (TRIAC)](examples/control_universal_ac.html) | Speed of Motor: 413 rad/s | STM32F4 Discovery | 25 |
| [Universal motor DC (PWM)](examples/control_universal_dc.html) | Speed of Motor: 148 rad/s | STM32F4 Discovery | 27 |
| [BLDC sensorless start](examples/control_bldc_sensorless_start.html) | Speed of Motor: 175 rad/s | STM32F4 Discovery | 76 |
| [BLDC hall to BEMF](examples/control_bldc_hall_transfer.html) | Speed of Motor: 176 rad/s | STM32F4 Discovery | 82 |
| [BLDC sine current](examples/control_bldc_sine_switching.html) | Speed of Motor: 69.7 rad/s | STM32F4 Discovery | 76 |
| [Closed-loop PM stepper](examples/control_stepper_closed_pm.html) | Speed of Motor: 1.29 rad/s | STM32F4 Discovery | 86 |
| [Closed-loop hybrid stepper](examples/control_stepper_closed_hybrid.html) | Speed of Motor: 6.42 rad/s | STM32F4 Discovery | 87 |
| [Closed-loop VR stepper](examples/control_stepper_closed_vr.html) | Speed of Motor: 1.86 rad/s | STM32F4 Discovery | 41 |
| [DC cascaded PI H-bridge](examples/control_dc_pi.html) | Speed of Motor: 97.4 rad/s | STM32F4 Discovery | 55 |
| [Induction motor torque and flux control](examples/control_im_flux_torque.html) | Speed of Motor: 10 rad/s | STM32F4 Discovery | 42 |
| [Induction motor terminal voltage observer](examples/control_im_voltage_observer.html) | Speed of Motor: 27 rad/s | STM32F4 Discovery | 42 |
| [Induction motor field weakening](examples/control_im_field_weakening.html) | Speed of Motor: 54.3 rad/s | STM32F4 Discovery | 35 |
| [Induction motor switching / regeneration](examples/control_im_switching_regen.html) | Speed of Motor: 20.9 rad/s | STM32F4 Discovery | 42 |
| [Induction motor switched start capacitor](examples/control_im_start_capacitor.html) | Speed of Motor: 187 rad/s | STM32F4 Discovery | 24 |
| [Induction motor direct torque control](examples/control_im_dtc_switching.html) | Speed of Motor: 15.3 rad/s | STM32F4 Discovery | 42 |
| [Linear PM position](examples/control_linear_pm_position.html) | Speed of Motor: -0.0119 m/s | STM32F4 Discovery | 70 |
| [Linear PM force](examples/control_linear_pm_force.html) | Voltage at Rforce, pin N: 1.95 V | STM32F4 Discovery | 75 |
| [Linear PM measured force](examples/control_linear_pm_force_feedback.html) | Voltage at Rforce, pin N: 2 V | STM32F4 Discovery | 75 |
| [Linear induction measured force](examples/control_linear_induction_force_feedback.html) | Speed of Motor: 0 m/s | STM32F4 Discovery | 43 |
| [Linear induction position](examples/control_linear_induction_position.html) | Speed of Motor: 0.0471 m/s | STM32F4 Discovery | 38 |
| [Linear induction force](examples/control_linear_induction_force.html) | Speed of Motor: -0.000925 m/s | STM32F4 Discovery | 43 |
| [Induction motor battery regen](examples/control_im_battery_regen.html) | Speed of Motor: 148 rad/s | STM32F4 Discovery | 33 |
| [Induction protected battery regeneration](examples/control_im_battery_protected.html) | Speed of Motor: 135 rad/s | STM32F4 Discovery | 40 |
| [Induction full SOC brake chopper](examples/control_im_battery_full_soc.html) | Speed of Motor: 143 rad/s | STM32F4 Discovery | 40 |
| [Induction field weakening torque feedback](examples/control_im_field_weakening_feedback.html) | Speed of Motor: 54.2 rad/s | STM32F4 Discovery | 35 |
| [BLDC loaded sensorless startup](examples/control_bldc_sensorless_loaded.html) | Speed of Motor: 156 rad/s | STM32F4 Discovery | 76 |
| [PMSM I/f startup and flux handover](examples/control_pmsm_if_startup.html) | Speed of Motor: 55.3 rad/s | STM32F4 Discovery | 73 |
| [PMSM thermal feedback](examples/control_pmsm_thermal_feedback.html) | Speed of Motor: 40.2 rad/s | STM32F4 Discovery | 77 |
| [Linear PM](examples/control_linear_pm.html) | Speed of Motor: 0.503 m/s | STM32F4 Discovery | 70 |
| [Linear induction](examples/control_linear_induction.html) | Speed of Motor: 0.0753 m/s | STM32F4 Discovery | 38 |
| [DFIG power](examples/control_dfig_power.html) | Speed of Motor: 108 rad/s | STM32F4 Discovery | 77 |
| [Wound field weakening](examples/control_wound_field_weakening.html) | Speed of Motor: 129 rad/s | STM32F4 Discovery | 50 |
| [Wound rotor starter](examples/control_wound_rotor_starter.html) | Speed of Motor: 88.2 rad/s | STM32F4 Discovery | 29 |
| [Field discharge](examples/control_field_discharge.html) | Voltage at Alternator, pin U: 2.41 V | STM32F4 Discovery | 21 |
| [Wound-field AVR](examples/control_wound_alternator_avr.html) | Voltage at Alternator, pin U: 6.33 V | STM32F4 Discovery | 38 |
| [Wound-field synchronous motor dq](examples/control_wound_sync_motor.html) | Speed of Motor: 0.522 rad/s | STM32F4 Discovery | 49 |
| [DFIG rotor current control](examples/control_dfig_rotor_current.html) | Speed of Motor: 108 rad/s | STM32F4 Discovery | 73 |
| [IPMSM torque / field weakening](examples/control_pmsm_ip_torque.html) | Speed of Motor: 44.3 rad/s | STM32F4 Discovery | 76 |
| [SPMSM switching / regeneration](examples/control_pmsm_sp_regen.html) | Speed of Motor: 92.7 rad/s | STM32F4 Discovery | 76 |
| [IPMSM HFI rotor axis](examples/control_pmsm_hfi_axis.html) | Speed of Motor: -0.00747 rad/s | STM32F4 Discovery | 76 |
| [SPMSM active flux observer](examples/control_pmsm_flux_observer.html) | Speed of Motor: 91.8 rad/s | STM32F4 Discovery | 76 |
| [SPMSM sensorless FOC](examples/control_pmsm_sensorless_foc.html) | Speed of Motor: 104 rad/s | STM32F4 Discovery | 73 |
| [Sensored PMSM FOC switching](examples/control_pmsm_foc.html) | Speed of Motor: 97.2 rad/s | STM32F4 Discovery | 76 |
| [Hall six-step BLDC switching](examples/control_bldc_hall.html) | Speed of Motor: 188 rad/s | STM32F4 Discovery | 73 |
| [Stepper phase current control](examples/control_stepper.html) | Speed of Motor: 20.1 rad/s | STM32F4 Discovery | 84 |
| [SRM position current control](examples/control_srm.html) | Speed of Motor: 40.1 rad/s | STM32F4 Discovery | 41 |

## Before you build one
Simulation uses approximate models. Check each part against its datasheet and measure a prototype.
