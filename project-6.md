[← Back to All Projects](README.md)

# Dual-Domain Low-Quiescent-Current CMOS LDO Regulators (1.3V & 0.8V)
**Timeline:** June 2026 – July 2026 | **Node:** 55nm CMOS | **Status:** Schematic Design & PVT Verification *(Solo Project — Schematic Only)*

## Overview
Independently architected, sized, and verified two low-dropout (LDO) linear regulators in 55nm CMOS supporting 1 mA load current across industrial temperature (-40 °C to 125 °C) and process corners (TT, SS, FF) with a 10 pF output load capacitor:
1. **1.3 V LDO (1.8 V Supply Domain):** High-PSRR regulator driven by a dedicated beta-multiplier constant-g_m bias network and two-stage error amplifier with Miller compensation.
2. **0.8 V Low-Voltage LDO (1.2 V Supply Domain):** Low-headroom regulator biased from a sub-1V Banba current-mode reference, utilizing MOS-capacitor compensation (NMOSCAP/PMOSCAP) to maintain closed-loop stability down to 1.08 V (SS corner).

---

## 1. 1.3 V LDO (1.8 V Supply Domain) Performance

| Parameter | Target | Achieved (Pre-Layout) |
| :--- | :--- | :--- |
| **Supply Voltage (V_DD)** | 1.8 V (1.62 V – 1.98 V) | 1.8 V TT / 1.62 V SS / 1.98 V FF |
| **Regulated Output (V_OUT)** | 1.30 V Nominal | 1.302 V (SS) |
| **Load Current / Load Cap** | 1 mA / 10 pF | 1 mA / 10 pF |
| **Phase Margin (PM)** | ≥ 45° (SS), ~60° (TT) | 64.03° (SS, No Load) |
| **Gain Margin (GM)** | ≤ -5 dB across corners | -27.91 dB (FF, With Load) |
| **PSRR** | ≤ -50 dB (SS) / -60 dB (TT) | -60.85 dB (SS, With Load) |
| **Bias Current (I_BIAS)** | 5.0 µA (TT) | 5.07 µA (TT) |
| **Quiescent Current (I_Q)** | < 100 µA | 65.64 µA (FF, With Load) |
| **Line Regulation (DC)** | 0.5 – 2.0 mV/V | 2.45 mV/V (SS) |
| **Load Regulation (DC)** | 1 – 10 mV/A | 0.134 mV/mA (SS) |

---

## 2. 0.8 V LDO (1.2 V Supply Domain) Performance

| Parameter | Target | Achieved (Pre-Layout) |
| :--- | :--- | :--- |
| **Supply Voltage (V_DD)** | 1.2 V (1.08 V – 1.31 V) | 1.2 V TT / 1.08 V SS / 1.31 V FF |
| **Regulated Output (V_OUT)** | 0.80 V Nominal | 0.800 V (TT) / 0.776 V (SS) |
| **Load Current / Load Cap** | 1 mA / 10 pF | 1 mA / 10 pF |
| **Phase Margin (PM)** | ≥ 45° (SS), ~60° (TT) | 74.51° (FF, No Load) |
| **Gain Margin (GM)** | ≤ -5 dB across corners | -13.50 dB (FF, With Load) |
| **PSRR** | ≤ -50 dB (SS) | -53.00 dB (SS, With Load) |
| **Bias Current (I_BIAS)** | 5.0 µA (TT) | 4.38 µA (SS) |
| **Line Regulation (DC)** | 0.5 – 2.0 mV/V | 0.846 mV/V (TT) / 0.626 mV/V (FF) / 1.573 mV/V (SS) |
| **Load Regulation (DC)** | 1 – 10 mV/A | 0.189 mV/A (TT) / 0.122 mV/A (FF) / 0.566 mV/A (SS) |
