[← Back to All Projects](README.md)

# Voltage-Mode (1.8V) & Sub-1V Current-Mode (1.2V) Bandgap References
**Timeline:** May 2026 – June 2026 | **Node:** 55nm CMOS | **Status:** Schematic Design & PVT Verification *(Solo Project — Schematic Only)*

## Overview
Independently architected, sized, and verified two complete Bandgap Reference (BGR) topologies from scratch in 55nm CMOS across industrial temperature (-40 °C to 125 °C) and process corners (TT, SS, FF). All blocks—including the PTAT/CTAT cores, error amplifiers, startup circuits, and beta-multiplier constant-g_m biasing networks—were designed and verified at the schematic level.

## Architectures Implemented
1. **1.8 V Voltage-Mode BGR (~1.25 V Output):** Voltage-summing PTAT + CTAT core regulated by a two-stage error amplifier with dedicated startup circuitry and beta-multiplier constant-g_m biasing.
2. **1.2 V Sub-1V Current-Mode (Banba) BGR (~0.70 V Output):** Low-voltage current-summing architecture combining PTAT and CTAT currents into a zero-temperature-coefficient (ZTAT) output resistor, utilizing low-Vt (LVT) input devices in the op-amp to preserve headroom down to 1.08 V (SS corner).

---

## 1. Voltage-Mode BGR (1.8 V Supply) Performance

| Parameter | Target | Achieved (Pre-Layout) |
| :--- | :--- | :--- |
| **Supply Voltage (V_DD)** | 1.8 V (1.62 V – 1.98 V) | 1.8 V TT / 1.62 V SS / 1.98 V FF |
| **Reference Voltage (V_REF)** | ~1.20 V Nominal | 1.256 V (TT) / 1.260 V (SS) |
| **Temp. Variation (ΔV_REF, -40 °C to 125 °C)** | < 3.0 mV | 2.49 mV (TT) / 4.45 mV (SS) |
| **Phase Margin (PM)** | ≥ 45° (SS), ~60° (TT) | 69.81° (SS) / 52.97° (FF) |
| **Gain Margin (GM)** | ≤ -5 dB across corners | -18.55 dB (SS) / -13.26 dB (FF) |
| **PSRR** | ≤ -50 dB (SS) / -60 dB (TT) | -55.8 dB (SS) / -58.1 dB (FF) |
| **Bias Current (I_BIAS)** | 5.0 µA (TT) | 4.92 µA (SS) / 5.90 µA (FF) |
| **Quiescent Current (I_Q)** | < 100 µA | 87.63 µA (SS) / 116.84 µA (FF) |
| **Settling Time (60 ns V_DD Ramp)** | < 500 ns | 394.05 ns (SS) |
| **Steady-State Startup Leakage** | < 10 nA | 74.77 pA (FF) |

---

## 2. Sub-1V Current-Mode (Banba) BGR (1.2 V Supply) Performance

| Parameter | Target | Achieved (Pre-Layout) |
| :--- | :--- | :--- |
| **Supply Voltage (V_DD)** | 1.2 V (1.08 V – 1.31 V) | 1.2 V TT / 1.08 V SS / 1.31 V FF |
| **Reference Voltage (V_REF)** | 0.70 V Nominal | 0.703 V (TT) / 0.689 V (FF) |
| **Current Drift (ΔI_REF, -40 °C to 125 °C)** | < 50 nA | 34 nA (TT) / 58 nA (FF) |
| **Phase Margin (PM)** | ≥ 45° across corners | 52.27° (FF) |
| **Gain Margin (GM)** | ≤ -5 dB across corners | -31.51 dB (FF) |
| **PSRR** | ≤ -50 dB | -47.47 dB (FF) |
| **Bias Current (I_BIAS)** | 5.0 µA (TT) | 4.99 µA (TT) / 7.57 µA (FF) |
| **Settling Time (60 ns V_DD Ramp)** | — | 2.03 µs (FF) / 3.16 µs (SS) |
| **Steady-State Startup Leakage** | < 10 nA | 1.48 nA (FF) |

### Key Architectural Trade-Offs Analyzed
* **Low-Voltage Headroom (1.08 V SS):** Evaluated cascode current mirrors vs. single-transistor mirrors in the Banba copy branch, identifying saturation headroom limits at 0.7 V V_REF under worst-case slow-cold conditions.
* **Resistor Temperature Compensation:** Cancelled the inherent PTAT coefficient of the output poly/n-well resistor network against the ZTAT current branch to flatten V_REF across a 165 °C span.
