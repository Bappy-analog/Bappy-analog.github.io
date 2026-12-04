[← Back to All Projects](README.md)

# 0.4 V Low-Dropout (LDO) Regulator for SLVS Driver
**Timeline:** April 2022 – August 2022 | **Node:** 45nm Generic CMOS (gpdk45) | **Status:** Solo Schematic & Full Physical Layout

## Overview
Independently designed, verified, and completed the full physical layout of a low-voltage 0.4 V Low-Dropout (LDO) linear regulator in a 45nm generic CMOS PDK (`gpdk45`) to supply a Scalable Low-Voltage Signaling (SLVS) driver. Evaluated both NMOS-input and PMOS-input two-stage error amplifier topologies for closed-loop stability before completing the full-block layout (error amplifier, feedback network, and multi-finger PMOS pass transistor).

## Key Design & Layout Contributions
* **Two-Stage Error Amplifier Topology Comparison:** Designed and compared NMOS-pair and PMOS-pair two-stage operational transconductance amplifiers (OTAs) in Cadence Virtuoso, evaluating open-loop gain, phase margin, and common-mode input headroom for low-voltage (0.4 V) output regulation.
* **Closed-Loop Stability Verification:** Built dedicated AC stability testbenches (`stb` / loop-gain analysis) across both NMOS-input and PMOS-input LDO configurations to verify phase and gain margins under SLVS driver load conditions.
* **Full-Block LDO Physical Layout:** Implemented the complete custom layout of the LDO regulator—including matched differential-pair error amplifier devices, resistive feedback divider, and the multi-finger PMOS pass-transistor array with multi-layer power routing (Metal 1 `0.08 µm` local finger straps, Metal 2 `0.3 µm` horizontal `VDD` rails and `0.1 µm` `VOUT` rails, and Metal 3 `0.3 µm` main `VDD` bus) to minimize IR drop and electromigration risk.

## Design & Implementation Summary

| Aspect | Implementation Details |
| :--- | :--- |
| **Target Application** | 0.4 V regulated supply rail for SLVS high-speed interface driver |
| **Process Technology** | 45nm Generic CMOS PDK (`gpdk45`) |
| **Error Amplifier Topologies** | Two-stage OTA (evaluated both NMOS-differential-pair and PMOS-differential-pair architectures) |
| **Verification Scope** | DC operating point, transient line/load regulation, and closed-loop AC stability (`stb`) |
| **Physical Layout Scope** | Full LDO block layout (error amplifier, feedback network, and multi-finger PMOS pass array with M1/M2/M3 power routing) |
