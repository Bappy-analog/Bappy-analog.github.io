[← Back to All Projects](README.md)

# Doherty Power Amplifier Adaptive Bias & Programmable LNA LDO
**Timeline:** January 2023 – July 2023 | **Node:** 55nm Commercial RFCMOS | **Status:** RF/Analog Subblock Design & System-Level Verification *(NDA-Sanitized Summary)*

## Overview
Designed and verified critical power-management and RF biasing subblocks for a wireless transceiver front-end in 55nm RFCMOS—comprising an adaptive biasing circuit for a Doherty Power Amplifier (PA) and a low-quiescent-current, high-PSRR programmable LDO dedicated to supplying a Low-Noise Amplifier (LNA).

## Key Technical Contributions
* **Doherty PA Adaptive Biasing:** Architected and sized an adaptive bias network to dynamically adjust carrier/peaking amplifier operating points across input power back-off, enhancing Power-Added Efficiency (PAE) while preserving RF linearity.
* **RF & Wireless Standard Verification:** Characterized large-signal and small-signal RF metrics in Cadence ADE Explorer/XL—including 1 dB Compression Point (`P1dB`), power gain, PAE, Third-Order Intermodulation (`IM3`), and Rollett stability factor (`K`)—followed by modulated system-level Error Vector Magnitude (`EVM`) and Adjacent Channel Power Ratio (`ACPR`) verification under LTE, Bluetooth, and IEEE 802.11b waveforms.
* **Programmable Low-Noise LDO for LNA:** Designed a low-quiescent-current, high-PSRR programmable LDO regulator tailored to isolate the sensitive LNA supply rail from switching and supply ripple across operating bands.

*Note: Operating frequencies, schematics, and client details are withheld under NDA.*
