[← Back to All Projects](README.md)

# High-Voltage Non-Isolated Buck LED Driver & Top-Level Integration
**Timeline:** August 2023 – July 2024 | **Node:** 180nm BCD / HV CMOS | **Status:** Top-Level Integration, 5V Regulator, BGR+V2I & Verification *(Team Project)*

## Overview
Part of an analog IC design team developing a high-voltage (90 V–265 V AC / 127 V–375 V DC rectified), 16 W non-synchronous, non-isolated buck converter LED driver operating in Boundary Conduction Mode (BCM) with valley switching.

## My Contributions
* **5 V Internal Supply Generation (HV LDO):** Designed and verified the high-voltage linear regulator converting the 127 V–375 V rectified HVDC rail down to a regulated 5.0 V internal supply (`VDD5P0`) for low-voltage control, reference, and protection blocks.
* **Bandgap Reference & V2I Bias Distribution:** Designed the on-chip Bandgap Reference (BGR) paired with a Voltage-to-Current (V2I) converter to supply stable, PVT-compensated reference currents (`5 µA` and `10 µA` branches) across the comparators, buffers, and protection blocks.
* **Power MOSFET & HV Passive Characterization:** Performed on-resistance (R_DS(on)) and gate-capacitance profiling of the high-voltage switching FETs alongside high-voltage coupling capacitor selection to guide pre-driver sizing.
* **Top-Level Integration & Corner Verification:** Integrated all analog and mixed-signal subblocks (rectifier, HV LDO, BGR/V2I, UVLO/POR, OTP, valley-switching logic, and gate driver) and executed full-chip Maestro PVT simulations across TT, SS, and FF corners (-40 °C to 120 °C), resolving regulator-rectifier closed-loop convergence bottlenecks.
* **Team Scope:** Teammates designed the remaining individual subblocks (UVLO, OTP, and valley-switching digital/comparator logic).

## System & Electrical Specifications

| Parameter | SS (Min) | TT (Nominal) | FF (Max) |
| :--- | :--- | :--- | :--- |
| **AC Line Input (RMS)** | 90 V | 230 V | 265 V |
| **Rectified HV DC Supply (HVDD)** | 127 V | 325 V | 375 V |
| **Internal Low-Voltage Rail (VDD5P0)** | 4.5 V | 5.0 V | 5.5 V |
| **Peak Inductor Current (I_L,peak)** | 280 mA | 320 mA | 340 mA |
| **Average LED Load Current** | 144 mA | 160 mA | 176 mA |
| **Output Power** | 14.4 W | 16.0 W | 17.6 W |
| **BCM Switching Frequency** | 258 kHz | 202.1 kHz | 159.4 kHz |
| **UVLO Thresholds / Hysteresis** | 127 V Cut-off / 155 V Turn-on (28 V Hysteresis) | — | — |
| **Over-Temperature Protection (OTP)** | 120 °C Shutdown / 115 °C Recovery (5 °C Hysteresis) | — | — |
