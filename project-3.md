[← Back to All Projects](README.md)

# Wide-Supply (2V–5.5V) Voltage-Mode Bandgap Reference
**Timeline:** September 2026 – October 2026 | **Node:** 180nm CMOS | **Status:** Design + Layout *(Conference Submitted)*

## Overview
Designed and verified a wide-supply ($2.0\text{ V} – 5.5\text{ V}$) voltage-mode bandgap reference (BGR) generating a stable ~$1.22\text{ V}$ output across $-40^\circ\text{C}$ to $125^\circ\text{C}$. The architecture combines a PTAT ($\Delta V_{BE}$) and CTAT ($V_{BE}$) core regulated by a two-stage OTA, supported by a self-biased startup circuit and constant-$g_m$ biasing network.

## Pre-Layout vs. Post-Layout Performance ($0.01086\text{ mm}^2$ Area)

| Parameter | Target | Pre-Layout ($2\text{ V}$ / $5.5\text{ V}$ TT) | Post-Layout ($2\text{ V}$ / $5.5\text{ V}$ TT) |
| :--- | :--- | :--- | :--- |
| **Reference Voltage ($V_{REF}$)** | $1.20\text{ V}$ | $1.211\text{ V}$ / $1.211\text{ V}$ | $1.219\text{ V}$ / $1.219\text{ V}$ |
| **PSRR @ $1\text{ kHz}$** | $\ge 50\text{ dB}$ | $63.99\text{ dB}$ / $68.00\text{ dB}$ | $59.72\text{ dB}$ / $61.67\text{ dB}$ |
| **PSRR @ $10\text{ kHz}$** | $\ge 30\text{ dB}$ | $46.81\text{ dB}$ / $48.49\text{ dB}$ | $40.69\text{ dB}$ / $42.11\text{ dB}$ |
| **Temp. Coefficient (TC)** | $\le 20\text{ ppm}/^\circ\text{C}$ | $10.41$ / $9.41\text{ ppm}/^\circ\text{C}$ | $9.11$ / $10.56\text{ ppm}/^\circ\text{C}$ |
| **Startup Time** | $\le 10\text{ }\mu\text{s}$ | $1.60\text{ }\mu\text{s}$ / $0.77\text{ }\mu\text{s}$ | $1.64\text{ }\mu\text{s}$ / $0.80\text{ }\mu\text{s}$ |
| **Quiescent Power** | $\le 250 / 600\text{ }\mu\text{W}$ | $148.7\text{ }\mu\text{W}$ / $500.7\text{ }\mu\text{W}$ | $146.1\text{ }\mu\text{W}$ / $489.7\text{ }\mu\text{W}$ |
