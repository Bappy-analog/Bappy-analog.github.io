[← Back to All Projects](README.md)

# High-Voltage Non-Isolated Buck LED Driver & Top-Level Integration
**Timeline:** August 2023 – July 2024 | **Node:** 180nm BCD / HV CMOS | **Status:** Top-Level Integration, 5V Regulator, BGR+V2I & Verification *(Team Project)*

## Overview
Part of an analog IC design team developing a high-voltage, universal-mains (90 V–265 V AC, rectified) non-synchronous, non-isolated buck converter LED driver for LED lighting, operating in Boundary Conduction Mode (BCM) with valley switching.

## My Contributions
* **5 V Internal Supply Generation (HV LDO):** Designed and verified the high-voltage linear regulator converting the rectified HVDC rail down to a regulated 5 V internal supply for low-voltage control, reference, and protection blocks.
* **Bandgap Reference & V2I Bias Distribution:** Designed the on-chip Bandgap Reference (BGR) paired with a Voltage-to-Current (V2I) converter to supply stable, PVT-compensated reference currents across the comparators, buffers, and protection blocks.
* **Power MOSFET & HV Passive Characterization:** Performed on-resistance (R_DS(on)) and gate-capacitance profiling of the high-voltage switching FETs alongside high-voltage coupling capacitor selection to guide pre-driver sizing.
* **Top-Level Integration & Corner Verification:** Integrated the analog and mixed-signal subblocks (rectifier, HV LDO, BGR/V2I, UVLO/POR, OTP, valley-switching logic, and gate driver) and ran full-chip PVT simulations across process corners and temperature, resolving regulator-rectifier closed-loop convergence bottlenecks.
* **Team Scope:** Teammates designed the remaining individual subblocks (UVLO, OTP, and valley-switching digital/comparator logic).

## System Context

| Parameter | Value |
| :--- | :--- |
| **AC Line Input (RMS)** | Universal mains, 90 V – 265 V |
| **Topology** | Non-isolated, non-synchronous buck, BCM with valley switching |
| **Output Power Class** | ~16 W |

*Detailed electrical specifications and thresholds are omitted for confidentiality.*
