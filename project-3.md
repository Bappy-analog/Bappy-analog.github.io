[← Back to All Projects](README.md)

# Wide-Supply (2V–5.5V) Voltage-Mode Bandgap Reference
**Timeline:** September 2026 – October 2026 | **Node:** 180nm CMOS | **Status:** Design + Layout *(Conference Submitted)*

## Overview
Designed and verified a wide-supply (2.0 V – 5.5 V) voltage-mode bandgap reference (BGR) generating a stable ~1.22 V output across -40 °C to 125 °C. The architecture combines a PTAT (ΔV_BE) and CTAT (V_BE) core regulated by a high-gain two-stage OTA and stabilized by a supply-independent beta-multiplier constant-g_m biasing network.

## My Contributions
* **Main BGR Core & Error Amplifier:** Architected and sized the PTAT/CTAT diode-resistor core and two-stage OTA to achieve a low temperature coefficient (< 11 ppm/°C typical) and high PSRR (> 59 dB at 1 kHz) across the full 2.0 V – 5.5 V supply range.
* **Beta-Multiplier Constant-g_m Biasing:** Designed the supply-independent constant-transconductance biasing circuit to stabilize OTA loop gain and operating points across PVT corners.
* **Collaborative Scope:** Co-authors implemented the startup circuit, completed the physical layout (0.01086 mm²), and prepared the conference manuscript.

## Pre-Layout vs. Post-Layout Performance (0.01086 mm² Area)

| Parameter | Target | Pre-Layout (2 V / 5.5 V TT) | Post-Layout (2 V / 5.5 V TT) |
| :--- | :--- | :--- | :--- |
| **Reference Voltage (V_REF)** | 1.20 V | 1.211 V / 1.211 V | 1.219 V / 1.219 V |
| **PSRR @ 1 kHz** | ≥ 50 dB | 63.99 dB / 68.00 dB | 59.72 dB / 61.67 dB |
| **PSRR @ 10 kHz** | ≥ 30 dB | 46.81 dB / 48.49 dB | 40.69 dB / 42.11 dB |
| **Temp. Coefficient (TC)** | ≤ 20 ppm/°C | 10.41 / 9.41 ppm/°C | 9.11 / 10.56 ppm/°C |
| **Startup Time** | ≤ 10 µs | 1.60 µs / 0.77 µs | 1.64 µs / 0.80 µs |
| **Quiescent Power** | ≤ 250 / 600 µW | 148.7 µW / 500.7 µW | 146.1 µW / 489.7 µW |
