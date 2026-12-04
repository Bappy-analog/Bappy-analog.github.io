[← Back to All Projects](README.md)

# Wide-Input-Range 150 mA Capacitor-Free Low-Dropout (LDO) Linear Regulator
**Timeline:** September 2026 – October 2026 | **Node:** 180nm CMOS | **Status:** Design + Layout *(Conference Submitted)*

## Overview
A 150 mA capacitor-free (capless) Low-Dropout (LDO) linear regulator in 180nm CMOS delivering a regulated ~1.5 V output across -40 °C to 125 °C. The system integrates an on-chip wide-supply bandgap reference (BGR) core and supply-independent beta-multiplier biasing with a dual-pass-transistor LDO output stage and adaptive light-load bleeder network to maintain stability and overshoot-free transient response from 1 mA to 150 mA without external output decoupling capacitors.

## My Contributions
* **On-Chip Bandgap Reference (BGR) & Beta-Multiplier Biasing:** Designed and verified the wide-supply (2.0 V – 5.5 V) bandgap reference core and supply-independent beta-multiplier biasing network delivering a ~1.21 V reference with 68.7 dB PSRR at 1 kHz, 65.3° phase margin, and < 3 mV/°C drift across PVT corners.
* **Collaborative Scope:** Co-authors designed the dual-pass-transistor LDO core and completed the physical layout and conference manuscript.

## Electrical Performance Summary

| Parameter | Test Condition | Achieved Performance |
| :--- | :--- | :--- |
| **Input Voltage Range (V_IN)** | Operating Range | 2.8 V – 5.5 V *(optimized down to 2.5 V)* |
| **Continuous Output Current (I_OUT)** | Full Load Range | 0 mA – 150 mA |
| **Regulated Output Voltage (V_OUT)** | T_J = 25 °C, 1 mA < I_OUT < 150 mA | 1.487 V (±1% drift over -40 °C to 125 °C) |
| **PSRR (Capless / 20 pF)** | f = 100 Hz, I_OUT = 150 mA | 74.17 dB |
| **PSRR (1 µF Load)** | f = 1 kHz / 10 kHz, 1 mA – 150 mA | 91.07 dB / 59.40 dB |
| **Line Regulation** | V_OUT + 1 V < V_IN ≤ 5.5 V | 0.035 %/V (0.04 %/V across full temp) |
| **Load Regulation** | 0 < I_OUT < 150 mA, T_J = 25 °C | 0.009 mV |
| **Quiescent Current (I_Q)** | I_OUT = 1 mA / 150 mA (T_J = 25 °C) | 135 µA / 723 µA |
| **Current Limit** | Short-Circuit Protection | 525 mA |
| **BGR Reference & Stability** | V_DD = 2.0 V – 5.5 V (TT, 25 °C) | V_REF = 1.21 V, PM = 65.3°, GM = 15.5 dB |
