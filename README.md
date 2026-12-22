# Bappy Chandra Devnath

**Analog IC Design Engineer** · Dhaka, Bangladesh

Senior Analog Circuit Design Engineer at ULKASEMI PVT LTD (since May 2025). Previously Analog Circuit Design Engineer at Quest Global and Analog Mixed-Signal (AMS) IC Design Engineer at Neural Semiconductor Limited (4.5+ years of industry experience).

[LinkedIn](https://www.linkedin.com/in/bappy-chandra-devnath-602427162/) · [Google Scholar](https://scholar.google.com/citations?user=AId8LjAAAAAJ&hl=en) · [ResearchGate](https://www.researchgate.net/profile/Bappy-Devnath) · [ORCID](https://orcid.org/0000-0003-2549-9082) · [b.devnath20@gmail.com](mailto:b.devnath20@gmail.com)

---

## Research Interests

Analog, mixed-signal, and RF/mm-Wave integrated circuit design, including low-dropout regulators (LDOs), sub-1V bandgap voltage references, continuous-time Gm-C filters, high-speed transceivers, and power-amplifier biasing/supply blocks across advanced and mature CMOS/BiCMOS nodes.

<!-- EDIT: add 1-2 sentences on the specific question you want to pursue in a PhD, for example:
"I am particularly interested in [specific problem, e.g. wide-supply, low-power references and regulators / linearity of Gm-C filters in open PDKs], and how [technique] can improve [metric] under PVT variation." -->

---

## Selected Research & Open-PDK Projects

| Project | Technology | Status |
| :--- | :--- | :--- |
| **[Wide-Supply (2V–5.5V) Voltage-Mode Bandgap Reference](https://bappy-analog.github.io/project-3.html)**<br>*PTAT/CTAT core, two-stage OTA, beta-multiplier bias; 10.4 ppm/°C TC, 64 dB PSRR @ 1 kHz* | 180nm CMOS | Conference Submitted |
| **[Wide-Input-Range 150 mA Capless LDO](https://bappy-analog.github.io/project-4.html)**<br>*Dual-pass-device + bleeder topology with integrated BGR; 74.2 dB PSRR, 0.009 mV load reg.* | 180nm CMOS | Conference Submitted |
| **[5.5 GHz Inductively Degenerated Cascode LNA](https://bappy-analog.github.io/project-1.html)**<br>*Exact finite-Q chip-boundary synthesis, EMX spirals & mirror bias; 17.41 dB S21, 1.434 dB NF, 5-corner PVT verified* | GPDK045 (45 nm CMOS) | Paper Submitted *(Under Review)* |
| **[5 MHz 2nd-Order Tow-Thomas Gm-C Biquad Filter](https://bappy-analog.github.io/project-2.html)**<br>*3.3 V core schematic completed & 7-corner verified; programmable cap bank & layout planned* | SKY130 (3.3 V) | Schematic Done *(Cap Bank & Layout Next)* |

---

## Industry IC Design & Verification Experience

* **[Voltage & Current-Mode Bandgap References](https://bappy-analog.github.io/project-5.html)** *(Commercial 55nm CMOS)*: solo schematic design of a 1.8 V voltage-mode BGR (1.256 V, 2.49 mV drift) and a 1.2 V sub-1V Banba current-mode BGR (0.703 V, 34 nA drift).
* **[Low-Quiescent-Current LDO Regulators](https://bappy-analog.github.io/project-6.html)** *(Commercial 55nm CMOS)*: solo schematic design of 1.3 V (1.8 V domain, 65.6 µA I_Q) and 0.8 V (1.2 V domain, MOS-cap compensated) 1 mA LDOs across PVT corners.
* **[PMIC Protection Blocks: TSD, UVLO & OVLO](https://bappy-analog.github.io/project-7.html)** *(Commercial 180nm CMOS)*: schematic design and corner verification of Thermal Shutdown (TSD) and Under/Over-Voltage Lockout circuits.
* **[Delay Cell & Ring Oscillator](https://bappy-analog.github.io/project-8.html)** *(Advanced-Node 28nm CMOS)*: schematic design, pre-layout simulation, and PAD-aware DUT testbench development.
* **[LVDS Driver Post-Layout Optimization](https://bappy-analog.github.io/project-9.html)** *(Commercial 55nm CMOS)*: post-layout parasitic optimization, differential skew tuning, and corner verification of a high-speed LVDS driver.
* **[Pipelined ADC AMS Verification](https://bappy-analog.github.io/project-10.html)** *(Commercial 55nm CMOS)*: pre/post-layout corner and device-stress simulations plus mixed-signal (AMS) verification with SDF timing back-annotation.
* **[Non-Isolated Buck LED Driver & Subblocks](https://bappy-analog.github.io/project-11.html)** *(180nm BCD / HV BiCMOS)*: top-level integration, 5 V HV LDO, BGR + V2I bias distribution, and high-voltage power FET characterization within a team design.
* **[Doherty PA Adaptive Bias & Programmable LNA LDO](https://bappy-analog.github.io/project-12.html)** *(Commercial 55nm RFCMOS)*: adaptive bias design for a Doherty PA (PAE, P1dB, IM3, K-factor, and LTE/802.11b EVM/ACPR system verification) and a high-PSRR programmable LDO for an LNA.
* **[High-Speed VCSEL Driver Verification](https://bappy-analog.github.io/project-13.html)** *(130nm / 90nm BiCMOS)*: full-chain post-layout verification across operating modes and PVT corners, covering multi-GHz return loss, PRBS eye-diagram jitter, and bias/modulation current accuracy.
* **[0.4 V LDO Regulator for SLVS Driver](https://bappy-analog.github.io/project-14.html)** *(45nm Generic PDK)*: solo schematic design, NMOS/PMOS two-stage OTA stability analysis, and full physical layout (including multi-layer M1/M2/M3 power-grid pass-transistor array).

---

## Technical Skills

* **EDA & Simulation:** Cadence Virtuoso, Spectre, Spectre RF, ADE Explorer / XL, AMS Designer, EMX, HSPICE, LTspice, xschem, ngspice, MATLAB
* **PDKs & Nodes:** SKY130 (130nm), GF180MCU (180nm), Generic 45nm (`gpdk45`), plus commercial CMOS, RFCMOS, BiCMOS, and HV BCD processes (28nm – 180nm; foundry and PDK names withheld under NDA)
* **Verification & Layout:** Full-custom analog layout, DRC, LVS, ERC, RC/CC PEX extraction, PVT corner analysis, Monte Carlo mismatch, and device stress verification

---

## Education

* **M.Sc. in Electrical and Electronic Engineering (EEE)**, Ahsanullah University of Science and Technology (AUST), Dhaka, Bangladesh *(2021 · CGPA: 4.00 / 4.00)*
* **B.Sc. in Electrical and Electronic Engineering (EEE)**, Ahsanullah University of Science and Technology (AUST), Dhaka, Bangladesh *(2017)*

---

## Certifications & Training

* **Electromagnetic Simulations Using the EMX Solver vEMX2023.2 (Online)** — Cadence Training Services *(Course Completed Jan. 20, 2026)* · [Credly-Verified Exam Badge](https://www.credly.com/badges/621fe47d-bd30-4da6-9649-b954d1c5e630)

## Publications

### Submitted / Under Review

<!-- EDIT: fill in exact titles, venue, and year. Remove this section if you prefer not to list unpublished work. -->
1. **B. C. Devnath** et al., *"[Title: wide-supply voltage-mode bandgap reference in 180nm CMOS]"*, [Conference name], submitted [year]. Under review.
2. **B. C. Devnath** et al., *"[Title: wide-input-range 150 mA capless LDO in 180nm CMOS]"*, [Conference name], submitted [year]. Under review.
3. **B. C. Devnath** et al., *"[Title: Analytical Modeling of Finite-Q Chip-Boundary Input Matching, Solvability Limits, and EM-Simulated Cascode LNA Design at 5.5 GHz in 45-nm CMOS Technology]"*, [Conference name], submitted [year]. Under review.

### Published

1. **B. C. Devnath** and S. N. Biswas, *"4-bit Wallace and Dadda multiplier design using novel hybrid 3-2 Counter,"* 2nd International Conference on Advanced Information and Communication Technology (ICAICT), pp. 189–194, Nov. 2020. [DOI](https://doi.org/10.1109/ICAICT51780.2020.9333511)
2. **B. C. Devnath** and S. N. Biswas, *"An Energy-Efficient Full-Adder Design Using Pass Transistor Logic,"* International Conference on Innovation in Engineering and Technology (ICIET), pp. 23–24, 2019. [DOI](https://doi.org/10.1109/ICIET48527.2019.9290550)
3. **B. C. Devnath** and S. N. Biswas, *"MOSFET-like Carbon Nanotube Field Effect Transistor based Full Adder Design,"* 1st International Conference on Advances in Science, Engineering and Robotics Technology (ICASERT), 2019. [DOI](https://doi.org/10.1109/ICASERT.2019.8934521)
4. **B. C. Devnath** and S. N. Biswas, *"Low Power Full Adder Design Using PTM Transistor Model,"* Carpathian Journal of Electronic and Computer Engineering, vol. 12, no. 2, pp. 15–20, 2019. [PDF](https://ieec.utcluj.ro/cjece/vol/12-2019/2/03-cjece-2019-0002.pdf)

---

## Contact

**Email:** [b.devnath20@gmail.com](mailto:b.devnath20@gmail.com) · **LinkedIn:** [bappy-chandra-devnath-602427162](https://www.linkedin.com/in/bappy-chandra-devnath-602427162/)
