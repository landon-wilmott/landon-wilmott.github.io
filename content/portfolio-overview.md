---
title: "EC EN 340 Engineering Portfolio & Resume Overview"
date: 2026-12-03
draft: false
author: "Landon Wilmott"
description: "Complete EC EN 340 engineering portfolio for Landon Wilmott (BYU Computer Engineering, 3.88 GPA, Tau Beta Pi), featuring a professional introduction and target role, organized Table of Contents, five verified EC EN 340 simulation, breadboard, KiCad PCB, and semiconductor modeling artifacts, evidence of revision, Design Journey note, and BYU Aims alignment."
tags:
  - "EC EN 340"
  - "Portfolio"
  - "Tau Beta Pi"
  - "KiCad PCB"
  - "BYU Aims"
toc: true
mathjax: true
---

## 1. Professional Introduction & Target Role

**Target Role:** **Security Infrastructure Engineer / DevSecOps & Data Center Systems Engineer**

I am **Landon Wilmott**, a Computer Engineering student at **Brigham Young University (GPA: 3.88)** with a minor in **Cybersecurity**, an inducted member of **Tau Beta Pi** (*The Engineering Honor Society*, Utah Beta Chapter), and an A.S. graduate from Weber State University. Alongside my engineering coursework, I serve as **Endpoint Engineering and Security Manager** at **BYU Life Sciences IT**, where I directly manage and mentor a team of **8 student technicians** and track/remediate security vulnerabilities across **1,200+ endpoints** (after previously reducing vulnerability exposure by 20% across 200+ endpoints as an IT Specialist).

I hold **CompTIA Security+, Network+, and A+** certifications and maintain an enterprise-grade **[Proxmox VE & 3-Node K3s Kubernetes Homelab](/posts/homelab-infrastructure-iac/)** automated with **Ansible**, **CrowdSec Distributed IPS**, **Longhorn + Cloudflare R2** disaster recovery, and a **custom C++ health monitoring daemon**.

---

## 2. Organized Table of Contents

1. [Professional Introduction & Target Role](#1-professional-introduction--target-role)
2. [Organized Table of Contents](#2-organized-table-of-contents)
3. [Selected EC EN 340 Artifacts (5 Verified Artifacts)](#3-selected-ec-en-340-artifacts)
   - [Artifact 1: Power Supply Rail Splitter & Numerical 1481 Hz Ripple Decoupling (SPICE to PCB)](#artifact-1-power-supply-rail-splitter--numerical-1481-hz-ripple-decoupling-spice-to-pcb)
   - [Artifact 2: Dual Op-Amp Optical Receiver — Loading, 1 MHz GBW, 40 nA/1 pA SNR & Flatness](#artifact-2-dual-op-amp-optical-receiver--loading-1-mhz-gbw-40-na1-pa-snr--flatness)
   - [Artifact 3: Before/After Filter Revision, Two-Sided KiCad PCB & 40-ft Laser Tag Passoff (Lab 3)](#artifact-3-beforeafter-filter-revision-two-sided-kicad-pcb--40-ft-laser-tag-passoff-lab-3)
   - [Artifact 4: Experimental LED Characterization, PMOS Current Sweep & SPICE Parameter Extraction (Lab 4)](#artifact-4-experimental-led-characterization-pmos-current-sweep--spice-parameter-extraction-lab-4)
   - [Artifact 5: Single-Supply Light-Following Robot Filter — Amplitude, Offset & Supply Limit Audit](#artifact-5-single-supply-light-following-robot-filter--amplitude-offset--supply-limit-audit)
4. [Evidence of Revision Based on Feedback](#4-evidence-of-revision-based-on-feedback)
5. [Design Journey Note: Start of Semester vs. Now](#5-design-journey-note-start-of-semester-vs-now)
6. [Connection to BYU Aims](#6-connection-to-byu-aims)
7. [Security & K3s Homelab Architecture (Proxmox, Ansible & CrowdSec)](/posts/homelab-infrastructure-iac/)

---

## 3. Selected EC EN 340 Artifacts

### Artifact 1: Power Supply Rail Splitter & Numerical 1481 Hz Ripple Decoupling (SPICE to PCB)
* **Full Write-Up:** [Open Artifact 1 →](/posts/artifact-1-rail-splitter/)
* **The Problem:** Suppress a 30.0 mV peak (1481 Hz) in-band digital ripple on a single 3.3 V rail while maintaining &gt; 0.5 V photodiode reverse bias and stable split rails.
* **My Contribution:** Verified a 3-stage 10 Ω / 159 µF RC power filter + 1 mF ‖ 1 µF rail bypasses in NGspice, and lowered `R2, R3` from 100 kΩ to 100 Ω (Z<sub>th</sub> = 50 Ω) on our final KiCad PCB.
* **The Result:** Attenuated 1481 Hz ripple from **30.00 mV → 2.00 mV → 133.8 µV → 1.44 µV peak (−86.4 dB)**, held **0.80 V photodiode reverse bias** (V(in)<sub>DC</sub> = 2.50 V), and delivered stable ±1.63 V (`M1.cir`) and ±1.50 V (PCB) rails.

![Artifact 1 NGspice AC and Transient Ripple Verification](/images/plot_artifact1_ripple.png)

---

### Artifact 2: Dual Op-Amp Optical Receiver — Loading, 1 MHz GBW, 40 nA/1 pA SNR & Flatness
* **Full Write-Up:** [Open Artifact 2 →](/posts/spice-simulation-lab/)
* **The Problem:** Amplify a 40 nA player signal (v<sub>in</sub> = 0.20 mV<sub>pp</sub>) across 1250–3636 Hz using ≤ 2 op-amps while rejecting 1 mA DC sunlight and 400 nA (100 Hz / 20 kHz) optical noise—accounting for passive RC loading and MCP6002 1 MHz GBW.
* **My Contribution:** Quantified input HPF loading (**−20.1 dB**), output LPF loading (**−3.2 dB**), and 1 MHz GBW roll-off (84.4 dB small-signal / 74.4 dB in `M1.cir` rather than naive 120 dB), and reconciled `Is = 1 pA` (Test 1 noise setting) with `Is = 40 nA`.
* **The Result:** Verified **V<sub>s</sub> = 1.054 V<sub>pp</sub>** (2000 Hz), **V<sub>n</sub> = 0.296 V<sub>pp</sub>** (`Is = 1 pA`), **V<sub>s</sub> − V<sub>n</sub> = 0.758 V<sub>pp</sub>** (3.8× spec, unclipped inside ±1.63 V), and 9-frequency flatness **0.655 &lt; 0.707**.

![Artifact 2 NGspice Bode and Official M1.cir Sweep](/images/plot_artifact2_bode_transient.png)

---

### Artifact 3: Before/After Filter Revision, Two-Sided KiCad PCB & 40-ft Laser Tag Passoff (Lab 3)
* **Full Write-Up:** [Open Artifact 3 →](/posts/artifact-4-netlist-verification/)
* **The Problem:** Eliminate ±1.63 V rail clipping in SPICE, resolve breadboard passive-RC noise pickup and upper-band droop (0.655), and integrate both the optical receiver and a 70 mA CAT4104 transmitter onto a custom two-sided PCB.
* **My Contribution:** Verified the Before/After SPICE upgrade (−40.8 dB @ 100 Hz), redesigned the hardware into an asymmetric 2-stage active MCP6002 filter (`1.01–10.6 kHz` 60 dB + `1.12–5.31 kHz` 46 dB), and laid out/soldered/verified the two-sided KiCad PCB.
* **The Result:** Improved flatness to **0.121 on breadboard (400.5 mV net, 8.0 / 8.0)** and achieved **8.0 / 8.0 + Leaderboard Bonus on our final PCB at 40 ft**: **308.0 mV net signal** (9.3× spec), **0.332 flatness**, and **81.0 mV (193.0 mV<sub>pp</sub> TD) transmitter peak** (`+6.8%` over breadboard).

![Final PCB Receiver 40-ft FFT Spectrum](/images/lab3_pcb_receiver_fft_40ft.png)

---

### Artifact 4: Experimental LED Characterization, PMOS Current Sweep & SPICE Parameter Extraction (Lab 4)
* **Full Write-Up:** [Open Artifact 4 →](/posts/lab4-led-characterization/)
* **The Problem:** Sweep a transmitter LED from 0 mA to 150 mA, resolve oscilloscope BNC ground-clip shorts, extract non-ideal SPICE parameters (`Is, N, Rs`), and verify 10 mA and 100 mA operating points within &lt; 5% error at 5.0 V.
* **My Contribution:** Built a high-side VP2106 PMOS saturation sweep (10 V supply, 5.0–7.5 V gate ramp, 10 Ω grounded sense resistor), applied differential scope math (V<sub>CH2</sub> − V<sub>CH1</sub>), fit 1,999 oscilloscope samples (`scope_19.csv`) in Python, and ran NGspice DC parameter sweeps.
* **The Result:** Extracted **I<sub>S</sub> = 8.48 × 10⁻¹¹ A**, **n = 3.71**, **R<sub>S</sub> = 0.76 Ω**, and verified physical 5.0 V LED currents of **9.80 mA (−2.0% error)** and **102.0 mA (+2.0% error)**.

![Lab 4 Experimental Time-Varying Sweep and Non-Linear I-V Fit](/images/plot_lab4_led_characterization.png)

---

### Artifact 5: Single-Supply Light-Following Robot Filter — Amplitude, Offset & Supply Limit Audit
* **Full Write-Up:** [Open Artifact 5 →](/posts/second-artifact/)
* **The Problem:** Condition a 1 kHz (0.1 mA → 100 mV peak) optical beacon on a single-supply robot while verifying transient amplitudes, DC offsets, and IC supply/ADC voltage limits.
* **My Contribution:** Simulated the +4.50 V virtual-ground inverting stage (\|A<sub>v</sub>\| = 5.00 V/V) and post-`C2` restoration network in NGspice and audited the 9.0 V battery against MCP6002 and ADC limits.
* **The Result:** Verified pre-`C2` swing of **+4.50 V ± 0.50 V** and post-`C2` swing of **0.00 V ± 0.50 V**, and documented required 5.0 V / 3.3 V regulation for the **MCP6002 (6.0 V max)** plus virtual-ground ADC biasing.

![Single-Supply Robot Filter Transient Waveforms and Supply Limit Verification](/images/plot_artifact3_robot_transient.png)

---

## 4. Evidence of Revision Based on Feedback

1. **Quantitative Loading, GBW, Ripple & 40 nA / 1 pA Reconciliation:** Replaced idealized 120 dB resistor-ratio claims with NGspice Bode/transient plots accounting for passive loading (−20.1 dB HPF, −3.2 dB LPF) and MCP6002 1 MHz GBW (84.4 dB small-signal / 74.4 dB `M1.cir`), tabulated stage-by-stage 1481 Hz rail ripple (30.0 mV → 1.44 µV, −86.4 dB), and reconciled `Is = 1 pA` (Test 1 noise setting, V<sub>n</sub> = 0.296 V<sub>pp</sub>) with `Is = 40 nA` (V<sub>s</sub> = 1.054 V<sub>pp</sub>, V<sub>s</sub> − V<sub>n</sub> = 0.758 V<sub>pp</sub>, flatness 0.655).
2. **Hardware Topology Revision (Breadboard & Final KiCad PCB):** Documented our M1 → M2A → M4A redesign eliminating the 6 noise-pickup passive RC stages in favor of a pure 2-stage active MCP6002 bandpass filter + 100 Ω `Vgnd` divider (308.0 mV 40-ft PCB net signal, 0.332 flatness, 81.0 mV CAT4104 Tx passoff).
3. **Experimental Lab 4 Modeling & Single-Supply Limit Audit:** Added Lab 4 PMOS LED characterization (±2.0% error) and verified the Light-Following Robot's transient offsets and MCP6002 6.0 V supply limits.

---

## 5. Design Journey Note: Start of Semester vs. Now

At the beginning of EC EN 340, I solved idealized KVL/KCL equations on paper and had never designed a PCB or extracted SPICE device models from bench data. **I can now:**
1. **Design, Route & Verify Custom Two-Sided PCBs in KiCad:** Take an optical receiver and LED driver from NGspice to breadboard to a soldered two-sided PCB verified at 40 feet using 100 kHz FFT analysis.
2. **Account for Loading, Op-Amp GBW, Diode R<sub>S</sub> & Datasheet Limits:** Model real non-idealities in SPICE and Python, achieving ±2.0% hardware prediction accuracy.

---

## 6. Connection to BYU Aims

* **[Intellectually Enlarging](https://aims.byu.edu/):** Uniting frequency-domain and semiconductor theory with physical non-idealities—passive loading, 1 MHz GBW, 1481 Hz supply ripple, probe ground loops, and custom PCB fabrication—taught me to ground every claim in measured evidence.
* **[Lifelong Learning and Service](https://aims.byu.edu/) & [Character Building](https://aims.byu.edu/):** Reflected in **Tau Beta Pi's** motto (*"Integrity and Excellence in Engineering"*), whether mentoring 8 student technicians at BYU Life Sciences IT, revising an analysis when data shows 74.4–84.4 dB rather than an idealized 120 dB, or hardening server infrastructure, intellectual honesty and rigorous verification define trustworthy engineering stewardship.
