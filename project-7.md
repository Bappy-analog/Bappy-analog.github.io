[← Back to All Projects](README.md)

# PMIC Protection & Supervisory Blocks: TSD, UVLO & OVLO
**Timeline:** July 2026 – August 2026 | **Node:** 180nm Commercial CMOS | **Status:** Schematic Design & Corner Verification *(NDA-Sanitized Summary)*

## Overview
Designed and verified essential Power Management IC (PMIC) protection and supervisory circuits—comprising a Thermal Shutdown (TSD) local temperature sensor, Under-Voltage Lockout (UVLO), and Over-Voltage Lockout (OVLO)—to safeguard analog and power domains against thermal runaway and supply transients.

## Key Technical Contributions
* **Local Temperature Sense & Thermal Shutdown (TSD):** Architected a PTAT-based thermal sensing comparator with built-in hysteresis to trigger clean over-temperature shutdown and prevent thermal oscillation near the trip threshold.
* **UVLO & OVLO Supervisory Comparators:** Designed supply-monitoring voltage dividers and hysteresis comparators to gate downstream analog/power blocks during power-up, brown-out, and over-voltage fault conditions.
* **PVT & Mismatch Verification:** Verified trip-point accuracy, hysteresis margins, and propagation delay across process corners, supply ramps, and industrial temperature ranges (-40 °C to 125 °C).

*Note: Quantitative threshold targets, schematics, and foundry details are withheld under client NDA.*
