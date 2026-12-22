[← Back to All Projects](README.md)

# 5.5 GHz Inductively Degenerated Cascode Low-Noise Amplifier (LNA)
**Timeline:** November 2026 – December 2026 | **Node:** GPDK045 (45 nm Generic CMOS PDK) | **Status:** Independent Research — Analytical Modeling, EMX & Pre-Layout Signoff *(Solo Project — Conference Paper Submitted, Under Review)*

## Overview
Independently derived, modeled, and verified a narrowband 5.5 GHz inductively degenerated common-source cascode Low-Noise Amplifier (LNA) in GPDK045 (45 nm CMOS) operating at `VDD = 1.0 V` and `ILNA = 2.5 mA`. The work presents a non-iterative, exact finite-Q closed-form input matching synthesis partitioned across the physical IC chip boundary (off-chip gate inductor `Lg` with `Qg = 40`, grounded input bondpad capacitance `Cpad,in = 50.0 fF`, and on-chip degeneration inductor `Ls` with `Qs = 10`), validated against Cadence Spectre simulations with EMX-extracted on-chip spiral inductors, PDK MIM/poly passives, and a two-stage current-mirror bias network.

> **Publication Status:** A conference manuscript based on this finite-Q chip-boundary modeling and 5.5 GHz 45-nm CMOS cascode LNA design has been submitted and is currently **under review**.

---

## Documentation & Accuracy Disclaimers

> **Disclaimer 1 — AI-Assisted LaTeX Derivation Notes:** The three typed LaTeX analytical derivation PDFs were formatted and drafted with AI assistance and may contain minor typographical or transcription mistakes. The author's **three handwritten derivation PDFs** are the authoritative ground truth—please cross-check against the handwritten notes whenever necessary.

> **Disclaimer 2 — AI-Assisted Presentation Slides:** Portions of the two presentation slide decks (Part 1 and Part 2) were generated with AI assistance and may contain minor typos or calculation errors. For exact equations, intermediate steps, and numerical verification, please refer to the author's **handwritten derivation PDFs and the final finite-Q chip-boundary handwritten calculation PDF**.

> **Disclaimer 3 — AI-Assisted PCell Generation:** The custom parameterized cell (PCell) used in this project was designed with **Claude** (AI assistance), while the analytical derivations, EMX inductor extraction, schematic sizing, PVT corner signoff, and handwritten verification proofs were completed by the author.

---

## Supporting Documents & Verification Artifacts

**Full View-Only Archive:** [Google Drive Folder — Slides PDF, AI Created PDF, and Handwritten PDFs](https://drive.google.com/drive/folders/1ijxfgOua1mq9ZjQHQMZk0z6nGALUokUl) *(View-only access; downloads disabled. Double-blind manuscript excluded until peer review concludes.)*

### 1. [LNA Design](https://drive.google.com/drive/folders/1yAGcPnY2avTSb9TAzH8lsxeHsVv2Brsp) *(Authoritative Final Hand Calculations)*
* **[Finite-Q Chip-Boundary LNA Design Calculation (Handwritten)](https://drive.google.com/file/d/1h5lZzXt5uHpnI0NlQRidr2bRURl1M-9h/view?usp=drivesdk)** — Final worked numerical calculations for the chip-boundary cascode LNA design.

### 2. [Derivation Handwritten](https://drive.google.com/drive/folders/1Wvqw5FKsxt61NnXPjUv4Lnfc9lMT8pLN) *(Authoritative Ground Truth Proofs)*
* **[Stage 0 — Input Match with Chip Boundary, Ideal Case (Handwritten)](https://drive.google.com/file/d/1jOTwLVzUxHLIij6OCOLHlm0oj3hHKmW6/view?usp=drivesdk)** — Lossless (`Q → ∞`) chip-boundary input matching derivation.
* **[Stage 1 — Unloaded LNA with Finite-Q, Without Chip Boundary (Handwritten)](https://drive.google.com/file/d/1B1ZzzJVA046QEJcCEa3PvOAKoEwYLj3F/view?usp=drivesdk)** — Unloaded (`Cpad = 0`, `Cext = 50 fF`) finite-Q input-side derivation.
* **[Stage 2 — Input Match with Chip Boundary, Finite-Q Case (Handwritten)](https://drive.google.com/file/d/1q5QEkr0oriht1UeSFI5CywqUOcNXeLY1/view?usp=drivesdk)** — Exact loaded finite-Q chip-boundary input matching derivation.

### 3. [Derivation AI LaTeX Formatted PDF](https://drive.google.com/drive/folders/1xHSLlRhRlmmyJAgrc9lsBD-Rfa1BTJpj) *(AI + LaTeX — Cross-Check with Handwritten PDFs)*
* **[Part 1 / Stage 0 — Input Match with Chip Boundary, Ideal Case (Compact PDF)](https://drive.google.com/file/d/1u4O-2YIdnIxTclDBpcUzE7Klx9fgSed8/view?usp=drivesdk)** — Lossless (`Q = ∞`) chip-boundary quadratic synthesis and solvability ceiling.
* **[Part 2A / Stage 1 — Unloaded LNA with Finite-Q, Without Chip Boundary (Compact PDF)](https://drive.google.com/file/d/1hqzIxGNmOOa_xwKf0vflnAJ-iNZQiwcf/view?usp=drivesdk)** — Unloaded `Cext` finite-Q input matching, `Gm,eff`, and unloaded drain-tank sizing.
* **[Part 2B / Stage 2 — Input Match with Chip Boundary, Finite-Q Case (Compact PDF)](https://drive.google.com/file/d/1KiZJWamyaGj_8nRUaKTVz4bRX7PkjP58/view?usp=drivesdk)** — Exact loaded finite-Q quadratic synthesis (`Ls`, `Lg`, `Gm,eff`), bondpad limits, and output drain-tank sizing.

### 4. [Slides PDF](https://drive.google.com/drive/folders/1YCraIruPP92Wq3cAwfSuWLXeR2E9eM6a) *(Contains AI-Assisted Slides — Cross-Check with Handwritten PDFs)*
* **[5.5 GHz LNA (Part-1).pdf](https://drive.google.com/file/d/18yAJGkjK0Z5EIk4LGjzDJazCa93PssGU/view?usp=drivesdk)** — Ideal lossless passive synthesis (`Q = ∞`), MOS bias characterization, `dcOpInfo` vs. true capacitance extraction pitfalls, and baseline matching transition.
* **[5.5 GHz LNA (Part-2).pdf](https://drive.google.com/file/d/1pL5-h2-YwvLFwdCh1t8-V3CFdor0v9FV/view?usp=drivesdk)** — Non-ideal finite-Q passive modeling, EMX spiral inductor extraction (`388 pH`, `2 nH`), PDK passives, current-mirror bias integration, 5-corner PVT verification, and linearity (`P1dB`, `IIP3`/`OIP3`).

---

## Analytical Baseline & Closed-Form Synthesis (GPDK045)

**Core & Modeling Conditions:** `f0 = 5.5 GHz`, `VDD = 1.0 V`, `ID,opt = 2.5 mA`, `gm1 = 22.922 mS`, `C'tot (Cin,core) = 34.613 fF` (`fT,core = 105.40 GHz`), `rout = 5101.55 Ω`, `Cd,true = 16.0913 fF`, `Rin = RL = 50 Ω`, `Qg = 40`, `Qs = QLd = 10`, `Ld = 2.0 nH`, `Cpad,in = Cpad,out = 50.0 fF`.

### Input Matching Synthesis Across Stages

| Synthesis Stage | L_s (pH) | L_g (nH) | R_s / R_g (Ω) | G_m,eff (mS) | Solvability Ceiling (C_pad,max) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Stage 0 — Ideal (`Q → ∞`, `Cpad,in = 50 fF`)** | 462.17 | 10.135 | 0 / 0 | 77.45 | 86.8658 fF *(last 4-dec: 86.8657 fF)* |
| **Stage 1 — Unloaded Finite-Q (`Cpad,in = 0`, `Cext = 50 fF`)** | 151.18 | 9.864 | 0.522 / 8.522 | 78.39 | — *(valid for `Qg > 6.84`)* |
| **Stage 2 — Loaded Finite-Q (`Cpad,in = 50 fF`)** | 388.80 | 10.172 | 1.344 / 8.788 | 76.47 | 89.4563 fF *(last 4-dec: 89.4562 fF)* |

* **Auxiliary Coefficient Note:** In Stage 2, the removable-singularity crossing `K_aux = ω0·Cpad·Rin·Qg − 1 = 0` occurs at `Cpad = 14.4686 fF` (`Ls = 106.63 pH`). *(This auxiliary factor is distinct from the Rollett stability factor `Kf` reported below.)*
* **Bondpad Ceiling Effect:** Off-chip `Rg` absorbs part of the 50 Ω real-part target, raising the matchable bondpad ceiling by **+2.59 fF (+2.98%)** relative to the lossless case (`89.4563 fF` vs. `86.8658 fF`).

### Output Drain-Tank Analytical Synthesis (Stage 2, Target `|S21| = |Av| = 18.00 dB`)

| Parameter | Analytical Value (`Ld = 2.0 nH`) | Shifted Check (`Lp,Ld = 2.020 nH`) |
| :--- | :--- | :--- |
| **`R'drain` / `Rp,int` / `Rdamp,new`** | 215.798 Ω / 614.041 Ω / 332.734 Ω | — |
| **`Ctot,out` / `Ceq`** | 418.683 fF / 402.5913 fF | 414.537 fF / — |
| **`Qm` / `Rs,out` / `Qp`** | 3.0023 / 21.550 Ω / 1.1490 | — |
| **`C2` / `Cshunt` / `Cser`** | 664.974 fF / 614.974 fF / 724.538 fF | — / 604.109 fF / 715.866 fF |
| **Passive Gain Window / `|S21|`** | 11.65 dB < `|S21|` ≤ 22.54 dB | 18.000 dB → 17.999 dB |

---

## EMX Spiral Modeling & Pre-Layout Signoff Performance

### Integrated Physical Elements (Cadence Spectre + EMX)
* **On-Chip EMX-Extracted Inductors:** `Ls = 385.1 pH` (`Q = 10.16`), `Ld = 2.025 nH` (`Q = 11.94`, `SRF = 17.3 GHz`)
* **Tuned PDK MIM/Poly Passives (TT Nominal):** `Cser = 721.6 fF`, `Cshunt = 455.8 fF`, `Rdamp = 324 Ω`
* **Integrated Two-Stage Current-Mirror Bias:** `Ibias = 2.5 µA → 25 µA → ILNA = 2.5 mA` (`Itot = 2.5275 mA`, `PDC = 2.5275 mW` at `VDD = 1.0 V`)

### Ideal Baseline vs. Final Integrated Signoff (TT Corner, 5.5 GHz)

| Parameter | Lossless Ideal (`Q = ∞`, `2.50 mW`) | Final EMX + Mirror Bias (`2.53 mW`) |
| :--- | :--- | :--- |
| **`S11` (Input Return Loss)** | -18.60 dB | **-21.58 dB** |
| **`S21` (Forward Power Gain)** | 17.81 dB | **17.41 dB** |
| **`S22` (Output Return Loss)** | -30.36 dB | **-26.92 dB** |
| **`S12` (Reverse Isolation)** | — | **-46.28 dB** |
| **`NF` / `NFmin` (Noise Figure)** | 0.376 dB / — | **1.434 dB / 0.875 dB** *(+0.70 dB from off-chip `Rg`)* |
| **Stability (`Kf` / `B1f`)** | — | **13.77 / 1.0040** *(unconditionally stable)* |
| **`IIP3` / `OIP3`** | -13.37 dBm / — | **-11.13 dBm / +6.27 dBm** |
| **`P1dB,in` / `P1dB,out`** | -21.47 dBm / — | **-23.73 dBm / -7.33 dBm** |

### Five-Corner PVT Performance (EMX Spirals + PDK MIM/Poly + Mirror Bias)

| Parameter | TT (`1.0 V, 27 °C`) | SS (`0.9 V, 125 °C`) | FF (`1.1 V, -40 °C`) | FFH (`1.1 V, 125 °C`) | SSC (`0.9 V, -40 °C`) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`Ibias` / `ILNA`** | 2.5 µA / 2.5 mA | 2.25 µA / 2.25 mA | 2.75 µA / 2.75 mA | 2.75 µA / 2.75 mA | 2.25 µA / 2.25 mA |
| **`S11` (dB)** | -21.58 | -13.04 | -21.61 | -17.45 | -19.91 |
| **`S21` (dB)** | 17.41 | 15.06 | 17.86 | 16.56 | 16.85 |
| **`S22` (dB)** | -26.92 | -11.28 | -13.50 | -18.20 | -15.93 |
| **`S12` (dB)** | -46.28 | -46.25 | -46.79 | -42.65 | -49.86 |
| **`NF` / `NFmin` (dB)** | 1.434 / 0.875 | 1.809 / 1.411 | 1.316 / 0.729 | 1.770 / 1.171 | 1.215 / 0.741 |
| **`Kf` / `B1f`** | 13.77 / 1.0040 | 15.93 / 0.9726 | 13.27 / 0.9608 | 9.79 *(9.786)* / 0.9987 | 21.57 / 0.9846 |
| **`IIP3` / `OIP3` (dBm)** | -11.13 / +6.27 | -16.16 / -1.14 | -7.93 / +9.93 | -10.33 / +6.22 | -13.25 / +3.58 |
| **`P1dB,in` / `P1dB,out` (dBm)** | -23.73 / -7.33 | -26.24 / -12.20 | -22.78 / -5.92 | -21.81 / -6.26 | -26.10 / -10.26 |

---

## Scope Note & Future Work
* **Double-Blind Compliance:** The submitted conference manuscript PDF and venue details are omitted here until peer review concludes.
* **Future Continuation:** Power-Constrained Simultaneous Noise and Input Matching (PCSNIM) optimization and full-chip custom RF layout are planned as follow-up extensions.
* **Project Origin:** Conducted independently as self-directed RF IC research outside of employer engagements, using the generic GPDK045 PDK with no proprietary foundry or client IP.
