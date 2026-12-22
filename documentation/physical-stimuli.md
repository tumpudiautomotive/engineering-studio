# Physical stimulus modelling — conceptual guides

These are illustrative engineering models, not registered component claims. Exact device parameters must come from datasheets. Do not infer native support or GUI controls.

## NTC thermistor
Stimulus: Temperature (K).

Model and setup: 10 kΩ at 298.15 K, beta 3950 K; R=R25 exp[B(1/T−1/298.15)]. 10 kΩ pull-up to 5 V, NTC to ground.

Expected: 2.5 V at 25 °C; about 1.32 V at 50 °C.

Verification: native component, stimulus controls and electrical interface not audited.

## LDR
Stimulus: Illuminance (lux).

Model and setup: Use illustrative R=10 kΩ × (lux/100)^−0.7; 10 kΩ pull-up to 5 V.

Expected: 2.5 V at 100 lux; about 0.83 V at 1000 lux.

Verification: native component, stimulus controls and electrical interface not audited.

## Linear Hall sensor
Stimulus: Magnetic flux density (mT).

Model and setup: Illustrative 2.5 V zero-field offset and 20 mV/mT sensitivity.

Expected: 2.7 V at +10 mT.

Verification: native component, stimulus controls and electrical interface not audited.

## Pressure sensor
Stimulus: Pressure (kPa).

Model and setup: Illustrative 0–100 kPa mapped to 0.5–4.5 V.

Expected: 2.5 V at 50 kPa.

Verification: native component, stimulus controls and electrical interface not audited.

## Strain gauge
Stimulus: Strain (dimensionless).

Model and setup: Quarter bridge, gauge factor 2, 5 V excitation, 500 microstrain.

Expected: Approximately 1.25 mV differential magnitude.

Verification: native component, stimulus controls and electrical interface not audited.

## Piezoelectric sensor
Stimulus: Force (N).

Model and setup: Illustrative charge coefficient 100 pC/N and 1 nF feedback capacitor in ideal charge amplifier.

Expected: 0.1 V magnitude per N for a transient; DC response depends on leakage.

Verification: native component, stimulus controls and electrical interface not audited.

## Ultrasonic sensor
Stimulus: Distance (m).

Model and setup: Round-trip time 2d/343 at approximately 20 °C.

Expected: At 0.5 m, echo duration about 2.92 ms.

Verification: native component, stimulus controls and electrical interface not audited.

## Photodiode
Stimulus: Optical power (W).

Model and setup: Illustrative responsivity 0.5 A/W and 10 kΩ transimpedance.

Expected: At 100 µW, 50 µA photocurrent and 0.5 V output magnitude.

Verification: native component, stimulus controls and electrical interface not audited.
