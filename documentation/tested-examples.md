# Tested examples and current limitations

These are bounded software checks from the candidate 05 Linux verification and the separate MCP add-on 06. They do not establish universal model accuracy.

## First example — RC step response
Place a 5 V DC source, a 1 kΩ resistor and a 1 µF capacitor. Connect source negative and capacitor negative to ground; source positive to resistor input; resistor output to capacitor positive. Set capacitor initial voltage to 0 V and ESR to 1 mΩ if using the same fixture. Run 4 ms with 4 µs maximum step, then inspect output voltage. The ideal voltage at four time constants is approximately 4.9084 V; the automated conserving-solver check observed 4.9077 V. The separate ngspice RC fixture also executed.

## Bounded examples actually exercised

| Example | Evidence / scope |
| --- | --- |
| Charger, 3 ms and 30 ms | Finite cell voltage/current; bounded voltage, not full CC–CV qualification |
| Induction field weakening | 241 recorded samples; finite trace / intended time horizon |
| Sensorless PMSM FOC | 801 recorded samples; finite trace / intended time horizon |
| Hierarchical RC | RC voltage and current-balance comparison |
| DC motor system | Target tracking near 100 rad/s in the tested graph |
| Temperature stimulus, live demo and programmed demo | Ambient profile, sensor transfer and RTD response checks |
| STM32F103 native PWM/ADC fixture | Actual bounded native firmware feedback execution |
| RP2040 PWM/ADC fixture | Actual bounded native firmware feedback execution |
| Draft PCB | KiCad DRC completed; five violations and seven unconnected items remained |

Some examples require optional locally configured tools. Results and model limitations must be recorded for every new design. Other tutorial pages are teaching drafts unless expressly listed with evidence here.

## Readiness
Candidate 05 passed 164 selected Python tests, 84 JavaScript checks and nine bundled example checks; add-on 06 passed seven MCP test groups. The Windows server package has since passed browser checks of the RC example, live run, pause, resume and stop. Complete GUI acceptance, broader engineering validation and commercial distribution gates remain pending. No public hosted service has been started.
