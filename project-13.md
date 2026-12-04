[← Back to All Projects](README.md)

# High-Speed VCSEL Driver Full-Chain Post-Layout Verification
**Timeline:** September 2022 – December 2022 | **Node:** 130nm / 90nm BiCMOS | **Status:** Post-Layout Analog & RF/High-Speed Verification

## Overview
Executed full-chain post-layout verification of a high-speed Vertical-Cavity Surface-Emitting Laser (VCSEL) driver using RC and coupled-capacitance (RC+CC) parasitic-extracted views, across multiple operating modes and process/temperature corners. Verified high-frequency input return loss, eye-diagram jitter, modulation/bias current accuracy, and AC passband ripple across the receiver front-end, variable-gain amplifier (VGA), and output driver chain.

## Key Verification Responsibilities
* **High-Frequency Return Loss & PEX Extraction (multi-GHz):** Characterized differential and common-mode input return loss across process corners, comparing capacitive (C+CC) and full resistive-capacitive (R+C+CC) parasitic extractions, including coupled transmission-line interconnect effects on the input termination and VGA stages.
* **PRBS Eye-Diagram Jitter Analysis:** Ran full-chain post-layout transient eye-diagram simulations with PRBS-15 excitation across all mode/corner configurations, with measured jitter in the low-picosecond range.
* **Modulation & Bias Current Verification:** Characterized programmable laser bias currents and push-pull modulation currents against their targets across all operating modes and PVT corners, and flagged corners where post-layout values fell below the target range.
* **AC Gain & Passband Ripple Sweeps:** Evaluated frequency response and passband ripple sensitivity across digital bias/DC control codes from the input stage through the full driver chain.

## Post-Layout Verification Summary

| Metric / Parameter | Test Conditions | Outcome |
| :--- | :--- | :--- |
| **Operating Modes & Corners** | All operating modes across process/temperature corners | Full-chain post-layout coverage of every mode/corner combination |
| **PRBS-15 Eye Jitter** | Full-chain extracted views, all modes/corners | Low-picosecond range |
| **Laser Bias & Modulation Currents** | Programmable across all modes | Measured post-layout; some corners below target, reported for design feedback |
| **High-Speed Return Loss** | Differential and common-mode, multi-GHz, C+CC vs. R+C+CC | Compared with and without coupled interconnect lines |

*Specific values, mode definitions, and corner naming are omitted for confidentiality.*
