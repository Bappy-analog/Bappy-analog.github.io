[← Back to All Projects](README.md)

# 5 MHz 2nd-Order Tow-Thomas Gm-C Biquad Low-Pass Filter (3.3 V Supply)
**Timeline:** October 2026 – Ongoing | **Node:** SKY130 (130nm CMOS, 5 V Thick-Oxide Devices @ 3.3 V) | **Status:** Core Schematic Completed — Switched-Capacitor Bank & Physical Layout Planned

## Overview
Designed and verified the core schematic of a continuous-time 2nd-order Tow-Thomas Gm-C biquad low-pass filter targeting a 5 MHz nominal cutoff frequency on a 3.3 V analog supply in SKY130 (using 5 V thick-oxide devices across a 2.97 V – 3.66 V supply range and -40 °C to 125 °C). The architecture employs linearized transconductance (`Gm`) cells, replica-bias PVT linearization compensation, and a beta-multiplier bias network.

## Current Status & Next Milestones
* **Completed (3.3 V Core Schematic & 7-Corner Verification):** Completed and verified the 3.3 V Tow-Thomas biquad core (`Gm1`, `Gm2`, `Gm3`, and quality-factor `Gmq` degeneration cells) with PVT replica-bias compensation across 7 PVT corners (`TT`, `SS`, `FF`, `SF`, `SF_A`, `FS`, `FS_A`).
* **Next Milestone 1 (Programmable Capacitor Bank):** Adding a digitally controlled switched-capacitor bank to enable programmable cutoff frequency tuning and trim process-induced `f_c` spread.
* **Next Milestone 2 (Physical Layout):** Proceeding to full-custom layout, DRC/LVS, and post-layout parasitic (`PEX`) verification once capacitor-bank integration is complete.

## Latest 3.3 V Pre-Layout Performance Summary (7-Corner ADE Assembler)

| Parameter | TT (3.3 V, 27 °C) | Min Across Corners | Max Across Corners |
| :--- | :--- | :--- | :--- |
| **Cutoff Frequency (f_c)** | 5.626 MHz | 4.151 MHz (FF, -40 °C) | 5.626 MHz (TT, 27 °C) |
| **Passband DC Gain** | -6.502 mdB | -83.31 mdB (FF, -40 °C) | -6.502 mdB (TT, 27 °C) |
| **Passband Peaking** | 1.586 dB | 0.592 dB (FF, -40 °C) | 2.253 dB (SF, 125 °C) |
| **Total Harmonic Distortion (THD)** | 1.038 % | 0.535 % (SS, 125 °C) | 1.750 % (SF_A, -40 °C) |
| **Integrated Output Noise** | 1.095 mV_rms | 1.029 mV_rms (FS, -40 °C) | 1.280 mV_rms (FS_A, 125 °C) |
| **Output DC Offset** | -172.2 µV | -2.214 mV (FS, -40 °C) | +565.3 µV (FS_A, 125 °C) |
| **Total Supply Current** | 326.3 µA | 301.9 µA (SF, 125 °C) | 382.6 µA (FS, -40 °C) |
| **Static Power Dissipation** | 1.077 mW | 0.897 mW (SF, 125 °C) | 1.400 mW (FS, -40 °C) |
