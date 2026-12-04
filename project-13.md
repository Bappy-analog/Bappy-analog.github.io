[← Back to All Projects](README.md)

# High-Speed VCSEL Driver Full-Chain Post-Layout Verification
**Timeline:** September 2022 – December 2022 | **Node:** 130nm / 90nm BiCMOS | **Status:** Post-Layout Analog & RF/High-Speed Verification

## Overview
Executed full-chain post-layout verification (`av_extracted` RC and `av_extracted_cc` coupled-capacitance PEX views) for a high-speed Vertical-Cavity Surface-Emitting Laser (VCSEL) driver across multiple operating modes (Modes A–D) and process/temperature corners (SRT, SHT, TRT, THT). Verified high-frequency input return loss, eye-diagram jitter, modulation/bias current accuracy, and AC passband ripple across the receiver front-end, variable-gain amplifier (VGA), and output driver chain.

## Key Verification Responsibilities
* **High-Frequency Return Loss & PEX Extraction (3 GHz – 10 GHz):** Characterized differential (`SDD11`) and common-mode (`SCC11`) input return loss across process corners comparing capacitive (`C+CC`) and full resistive-capacitive (`R+C+CC`) parasitic extractions, including coupled transmission-line interconnect effects on the input termination and VGA stages.
* **PRBS-15 Eye-Diagram Jitter Analysis:** Ran full-chain post-layout transient eye-diagram simulations with PRBS-15 excitation across 16 mode/corner configurations, verifying deterministic/random jitter between **1.27 ps and 1.98 ps**.
* **Modulation & Bias Current Verification (I_BIAS, I_PUSH, I_PULL):** Validated programmable laser bias currents (`6 mA – 8 mA`) and push-pull modulation currents (`I_PUSH`: `13 mA – 18.5 mA` target; `I_PULL`: `7 mA – 12.5 mA` target) across all 4 operating modes and PVT corners.
* **AC Gain & Passband Ripple Sweeps:** Evaluated frequency response and passband ripple sensitivity across digital bias/DC control codes (`VSL_BIAS`, `VSL_REF`, `VSL_DC`) from the input stage through the full VCSEL driver chain.

## Post-Layout Verification Summary

| Metric / Parameter | Test Conditions | Verified Range / Results |
| :--- | :--- | :--- |
| **Operating Modes & Corners** | Modes A, B, C, D across SRT, SHT, TRT, THT | 16 full-chain post-layout configurations |
| **PRBS-15 Eye Jitter** | Full-chain `av_extracted` (all modes/corners) | **1.27 ps – 1.98 ps** (1.27 ps typ in Mode-A TRT) |
| **Laser Bias Current (I_BIAS)** | Programmable across Modes A–D (Target: 6 / 7 / 8 mA) | **5.53 mA – 7.50 mA** post-layout |
| **Modulation Current (I_PUSH)** | Programmable across Modes A–D (Target: 13 – 18.5 mA) | **12.53 mA – 17.38 mA** post-layout |
| **Modulation Current (I_PULL)** | Programmable across Modes A–D (Target: 7 – 12.5 mA) | **6.80 mA – 11.84 mA** post-layout |
| **High-Speed Return Loss** | `SDD11` & `SCC11` (3 GHz – 10 GHz, `C+CC` vs. `R+C+CC`) | Verified with & without coupled interconnect lines |
