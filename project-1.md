[← Back to All Projects](README.md)

# 5.5 GHz Inductively Degenerated Cascode Low-Noise Amplifier (LNA)
**Timeline:** November 2026 – December 2026 | **Node:** GPDK045 (45 nm Generic CMOS PDK) | **Status:** Independent Research — Conference Paper Under Review

## Brief Summary
Self-directed pre-layout RF IC study exploring a narrowband 5.5 GHz cascode LNA with lossy inductors, bondpad parasitics, EM-modeled spirals, and an integrated current-mirror bias network. Full analytical derivations, corner tables, and design slides are withheld until peer review finishes.

## Headline Performance (Nominal Corner, Rounded)
* **Forward Gain (`S21`):** ~17.4 dB
* **Noise Figure (`NF`):** ~1.43 dB
* **Port Matching (`S11`, `S22`):** Both below -21 dB
* **Input Third-Order Intercept (`IIP3`):** ~-11.1 dBm
* **DC Power (`PDC`):** ~2.53 mW at 1.0 V supply *(including bias mirror)*

## Verification & Access
* **Tool Attribution:** A custom PCell used in this project was created with Claude (AI assistance); all circuit sizing, EM modeling, simulations, and handwritten derivations were completed by the author.
* **Supporting Documents:** Handwritten proofs, typed notes, and presentation slides are shared privately with prospective academic advisors upon request via [b.devnath20@gmail.com](mailto:b.devnath20@gmail.com).