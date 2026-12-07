---
title: "EC EN 340 Electronic Circuit Design & Engineering Portfolio Overview"
date: 2026-12-07
draft: false
author: "Landon Wilmott"
description: "Complete employer-facing electronic circuit design and Computer Engineering portfolio overview for Landon Wilmott (BYU 3.88 GPA, Tau Beta Pi), including five verified circuit/PCB artifacts, Final Design Journey reflection, three evidence-linked BYU Aims connections, and AI verification disclosure."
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

**Target Role:** **Security Infrastructure Engineer / Hardware-Aware Systems & Embedded Infrastructure Engineer**

I am **Landon Wilmott**, a Computer Engineering student at **Brigham Young University (GPA: 3.88)** with a minor in **Cybersecurity**, an inducted member of **Tau Beta Pi** (*The Engineering Honor Society*, Utah Beta Chapter), and an A.S. graduate from Weber State University. Alongside my engineering coursework, I serve as **Endpoint Engineering and Security Manager** at **BYU Life Sciences IT**, where I directly mentor **8 student technicians** and remediate vulnerabilities across **1,200+ endpoints**.

My Computer Engineering training unites **physical-layer electronic circuit and custom two-sided KiCad PCB design** (analog active filtering, power-rail decoupling, NGspice/Python device characterization, and 100 kHz FFT bench verification) with **enterprise Linux & Kubernetes security infrastructure** (**CompTIA Security+, Network+, A+**, **[Proxmox/K3s/Ansible/CrowdSec Homelab](/posts/homelab-infrastructure-iac/)**, and C++ telemetry).

---

## 2. Organized Portfolio Table of Contents

1. [Professional Introduction & Target Role](#1-professional-introduction--target-role)
2. [Organized Portfolio Table of Contents](#2-organized-portfolio-table-of-contents)
3. [Curated Electronic Circuit & PCB Design Artifacts (5 Verified Artifacts)](#3-curated-electronic-circuit--pcb-design-artifacts)
   - [Artifact 1: Power Supply Rail Splitter & Numerical 1481 Hz Ripple Decoupling (SPICE to PCB)](#artifact-1-power-supply-rail-splitter--numerical-1481-hz-ripple-decoupling-spice-to-pcb)
   - [Artifact 2: Dual Op-Amp Optical Receiver — Loading, 1 MHz GBW, 40 nA/1 pA SNR & Flatness](#artifact-2-dual-op-amp-optical-receiver--loading-1-mhz-gbw-40-na1-pa-snr--flatness)
   - [Artifact 3: Before/After Filter Revision, Two-Sided KiCad PCB & 40-ft Laser Tag Passoff (Lab 3)](#artifact-3-beforeafter-filter-revision-two-sided-kicad-pcb--40-ft-laser-tag-passoff-lab-3)
   - [Artifact 4: Experimental LED Characterization, PMOS Current Sweep & SPICE Parameter Extraction (Lab 4)](#artifact-4-experimental-led-characterization-pmos-current-sweep--spice-parameter-extraction-lab-4)
   - [Artifact 5: Single-Supply Light-Following Robot Filter — Amplitude, Offset & Supply Limit Audit](#artifact-5-single-supply-light-following-robot-filter--amplitude-offset--supply-limit-audit)
4. [Final Design Journey Reflection: Semester Growth as a Circuit Designer](#4-final-design-journey-reflection-semester-growth-as-a-circuit-designer)
5. [Key Revisions & Engineering Iteration Summary](#5-key-revisions--engineering-iteration-summary)
6. [Connection to BYU Aims (Three Evidence-Linked Aims)](#6-connection-to-byu-aims)
7. [AI Tool Disclosure & Engineering Verification Statement](#7-ai-tool-disclosure--engineering-verification-statement)
8. [Security & K3s Homelab Architecture (Proxmox, Ansible & CrowdSec)](/posts/homelab-infrastructure-iac/)

---

## 3. Curated Electronic Circuit & PCB Design Artifacts

### Artifact 1: Power Supply Rail Splitter & Numerical 1481 Hz Ripple Decoupling (SPICE to PCB)
* **Full Technical Write-Up:** [Open Artifact 1 →](/posts/artifact-1-rail-splitter/)
* **What I Was Trying to Do:** Condition a single 3.3 V digital supply (`V1`) carrying 30.0 mV peak (1481 Hz) in-band switching ripple to deliver stable split op-amp rails and &gt; 0.5 V photodiode reverse bias (V(in)<sub>DC</sub> &lt; 2.8 V).
* **My Contribution:** Designed and numerically verified a 3-stage 10 Ω / 159 µF RC power filter + 1 mF ‖ 1 µF rail bypasses in NGspice, and lowered `R2, R3` from 100 kΩ to 100 Ω (Z<sub>th</sub> = 50 Ω) over a dedicated `Vgnd` plane on our final KiCad PCB.
* **The Result:** Attenuated 1481 Hz ripple from **30.00 mV → 2.00 mV → 133.8 µV → 1.44 µV peak (−86.4 dB)**, held **0.80 V photodiode reverse bias** (V(in)<sub>DC</sub> = 2.50 V), and delivered stable ±1.63 V (`M1.cir`) and ±1.50 V (PCB) rails.
* **What I Learned & Revised:** Replaced qualitative ripple claims with stage-by-stage NGspice node measurements, and learned why 100 kΩ dividers drift under real op-amp load currents—driving our 100 Ω PCB revision.
* **What This Demonstrates:** Quantitative power-integrity modeling, multi-decade capacitor decoupling, and low-impedance virtual-ground synthesis.

![Artifact 1 NGspice AC and Transient Ripple Verification](/images/plot_artifact1_ripple.png)

---

### Artifact 2: Dual Op-Amp Optical Receiver — Loading, 1 MHz GBW, 40 nA/1 pA SNR & Flatness
* **Full Technical Write-Up:** [Open Artifact 2 →](/posts/spice-simulation-lab/)
* **What I Was Trying to Do:** Isolate a 40 nA player signal (v<sub>in</sub> = 0.20 mV<sub>pp</sub>) across nine frequencies (1250–3636 Hz) using ≤ 2 op-amps while rejecting 1 mA DC sunlight, 400 nA (100 Hz / 20 kHz) optical interference, and 1481 Hz ripple—accounting for passive RC loading and op-amp GBW.
* **My Contribution:** Modeled the `M1.cir` chain in NGspice to isolate 3-stage input HPF loading (**−20.1 dB**), output LPF loading (**−3.2 dB**), and MCP6002 1 MHz GBW roll-off (84.4 dB small-signal / 74.4 dB in `M1.cir` rather than naive 120 dB ratios).
* **The Result:** Verified **V<sub>s</sub> = 1.054 V<sub>pp</sub>** (2000 Hz, `Is = 40 nA`), **V<sub>n</sub> = 0.296 V<sub>pp</sub>** (`Is = 1 pA`), **Signal-Minus-Noise = 0.758 V<sub>pp</sub>** (3.8× spec, unclipped inside ±1.63 V), and 9-frequency flatness **0.655 &lt; 0.707**.
* **What I Learned & Revised:** Reconciled `Is = 1 pA` (Test 1 noise-test mode) vs. `Is = 40 nA`, replaced idealized 120 dB claims with loaded + GBW Bode curves, and diagnosed the 39.6% upper-band GBW droop that motivated our PCB active redesign.
* **What This Demonstrates:** Non-ideal active filter modeling (inter-stage loading + GBW poles), SNR verification, and passband flatness auditing.

![Artifact 2 NGspice Bode and Official M1.cir Sweep](/images/plot_artifact2_bode_transient.png)

---

### Artifact 3: Before/After Filter Revision, Two-Sided KiCad PCB & 40-ft Laser Tag Passoff (Lab 3)
* **Full Technical Write-Up:** [Open Artifact 3 →](/posts/artifact-4-netlist-verification/)
* **What I Was Trying to Do:** Eliminate SPICE stopband rail clipping, resolve breadboard passive-RC EMI pickup and upper-band droop (0.655), and fabricate a custom two-sided receiver + 70 mA CAT4104 IR transmitter PCB passing 40-foot optical verification.
* **My Contribution:** Verified the Before/After SPICE upgrade (−40.8 dB @ 100 Hz), co-designed the pure 2-stage active MCP6002 redesign (`1.01–10.6 kHz` 60 dB + `1.12–5.31 kHz` 46 dB), routed/soldered the two-sided KiCad PCB over a `Vgnd` plane, and analyzed 100 kHz passoff FFTs.
* **The Result:** Improved flatness to **0.121 on breadboard (400.5 mV net)** and achieved **308.0 mV net receiver signal at 40 ft** (**9.3× spec**, **0.332 flatness**) plus **81.0 mV (193.0 mV<sub>pp</sub> TD) transmitter peak** (`+6.8%` over breadboard) on the final PCB.
* **What I Learned & Revised:** Discovered that fewer buffered active stages outperform unshielded passive RC antennas on hardware, proved the 6250 Hz peak was the 5th harmonic of 1250 Hz, and documented caliper/C0G DFM improvements after adapting soldering to drill/SMD pad mismatches.
* **What This Demonstrates:** Full-lifecycle PCB execution (SPICE → Breadboard → KiCad → 40-ft FFT verification) and spectral troubleshooting.

![Final PCB Receiver 40-ft FFT Spectrum](/images/lab3_pcb_receiver_fft_40ft.png)

---

### Artifact 4: Experimental LED Characterization, PMOS Current Sweep & SPICE Parameter Extraction (Lab 4)
* **Full Technical Write-Up:** [Open Artifact 4 →](/posts/lab4-led-characterization/)
* **What I Was Trying to Do:** Sweep a physical transmitter LED from 0 mA to 150 mA, extract non-ideal SPICE diode parameters (`Is, N, Rs`), and verify 10 mA and 100 mA operating points within &lt; 5% error at 5.0 V.
* **My Contribution:** Built a high-side VP2106 PMOS saturation sweep (10 V supply, 5.0–7.5 V gate ramp, grounded 10 Ω sense resistor), resolved a BNC ground-clip short via differential channel math (V<sub>CH2</sub> − V<sub>CH1</sub>), fit 1,999 samples (`scope_19.csv`) in Python, and ran NGspice DC sweeps.
* **The Result:** Extracted **I<sub>S</sub> = 8.48 × 10⁻¹¹ A**, **n = 3.71**, **R<sub>S</sub> = 0.76 Ω**, and verified physical 5.0 V LED currents of **9.80 mA (−2.0% error)** and **102.0 mA (+2.0% error)**.
* **What I Learned & Revised:** Replaced discrete-resistor spot checks with a continuous PMOS current source, resolved shared BNC chassis-ground shorting, and learned how `Rs = 0.76 Ω` dominates forward voltage drop above 30 mA.
* **What This Demonstrates:** Bench instrumentation debugging, MOSFET testbench design, and closed-loop Python-to-SPICE semiconductor modeling.

![Lab 4 Experimental Time-Varying Sweep and Non-Linear I-V Fit](/images/plot_lab4_led_characterization.png)

---

### Artifact 5: Single-Supply Light-Following Robot Filter — Amplitude, Offset & Supply Limit Audit
* **Full Technical Write-Up:** [Open Artifact 5 →](/posts/second-artifact/)
* **What I Was Trying to Do:** Condition a 1 kHz (0.1 mA → 100 mV peak) optical beacon on a single-supply robot without 0 V clipping while verifying transient amplitudes, DC offsets, and IC supply/ADC voltage limits.
* **My Contribution:** Simulated the +4.50 V virtual-ground inverting stage (\|A<sub>v</sub>\| = 5.00 V/V) and post-`C2` restoration network in NGspice and audited the 9.0 V battery against MCP6002 and ADC datasheet limits.
* **The Result:** Verified pre-`C2` swing of **+4.50 V ± 0.50 V** and post-`C2` swing of **0.00 V ± 0.50 V**, and documented required 5.0 V / 3.3 V regulation for the **MCP6002 (6.0 V max)** plus virtual-ground ADC biasing.
* **What I Learned & Revised:** Added `C2`/`R9` DC restoration and learned to cross-check idealized SPICE op-amp rails against physical IC overvoltage (6.0 V max), ADC protection-diode (−0.3 V), and 50 MΩ → 50 kΩ breadboard parasitic limits.
* **What This Demonstrates:** Single-supply virtual-ground design, transient verification, and hardware protection datasheet auditing.

![Single-Supply Robot Filter Transient Waveforms and Supply Limit Verification](/images/plot_artifact3_robot_transient.png)

---

## 4. Final Design Journey Reflection: Semester Growth as a Circuit Designer

Over the course of **EC EN 340**, my understanding evolved across three distinct phases:
1. **From Idealized Formulas to Non-Ideal Signal-Chain Modeling:** Early in the semester, I multiplied ideal op-amp resistor ratios (1 MΩ / 1 kΩ → 120 dB) and treated voltage sources and diodes as ideal textbook elements. Through Milestone 1 and TA feedback, I learned to model inter-stage passive loading (−20.1 dB), finite 1 MHz op-amp Gain-Bandwidth roll-off (f<sub>3dB</sub> = 1 kHz at 60 dB gain), and microvolt in-band supply-rail ripple coupling (−86.4 dB decoupling).
2. **From Paper Schematics to Bench Instrumentation & Empirical Modeling:** In Lab 4, diagnosing a shared BNC oscilloscope chassis-ground short and building a high-side VP2106 PMOS current-source ramp taught me how physical test equipment interacts with circuits—enabling me to fit 1,999 scope samples in Python and predict physical LED currents within ±2.0%.
3. **From Breadboard EMI Troubleshooting to Custom Two-Sided KiCad PCB Fabrication:** In Lab 3, recognizing on a 100 kHz FFT that six unshielded passive RC stages hurt SNR, redesigning into an asymmetric 2-stage active MCP6002 filter (improving flatness from 0.655 to 0.121), laying out a two-sided KiCad PCB with a 50 Ω stiff `Vgnd` copper plane, soldering through drill/SMD pad mismatches, and verifying 308.0 mV net margin at 40 feet gave me end-to-end confidence as an electronic circuit designer.

---

## 5. Key Revisions & Engineering Iteration Summary

* **Quantitative Loading, GBW & Signal Reconciliation ([Artifact 2](/posts/spice-simulation-lab/)):** Replaced idealized 120 dB gain claims with loaded + 1 MHz GBW transfer functions (74.4 dB / 1.054 V<sub>pp</sub> in `M1.cir`), reconciled `Is = 1 pA` (Test 1 noise setting, V<sub>n</sub> = 0.296 V<sub>pp</sub>) with `Is = 40 nA`, and added 9-frequency flatness tables (0.655).
* **Power Decoupling & Stiff Virtual Ground ([Artifact 1](/posts/artifact-1-rail-splitter/)):** Added numerical 1481 Hz ripple verification (30.0 mV → 1.44 µV) and lowered PCB virtual-ground dividers from 100 kΩ to 100 Ω.
* **Active Hardware Redesign & DFM Audit ([Artifact 3](/posts/artifact-4-netlist-verification/)):** Eliminated 6 passive RC stages on hardware (308.0 mV 40-ft PCB net signal, 0.332 flatness, 81.0 mV CAT4104 Tx) and documented caliper/C0G DFM lessons.
* **Bench Grounding & Datasheet Limit Audits ([Artifact 4](/posts/lab4-led-characterization/), [Artifact 5](/posts/second-artifact/)):** Resolved oscilloscope probe-ground shorting and reconciled 9.0 V simulation rails against the MCP6002's 6.0 V max rating.

---

## 6. Connection to BYU Aims

My engineering work connects specific evidence to three pillars of the **[Aims of a BYU Education (https://aims.byu.edu/)](https://aims.byu.edu/)**:

1. **[Intellectually Enlarging](https://aims.byu.edu/):** Demonstrated in [Artifact 2](/posts/spice-simulation-lab/), [Artifact 3](/posts/artifact-4-netlist-verification/), and [Artifact 4](/posts/lab4-led-characterization/) by uniting theoretical impedance, Gain-Bandwidth, harmonic Fourier analysis (identifying 6250 Hz as the 5th harmonic of 1250 Hz), and Shockley + `Rs` diode equations with physical PCB and oscilloscope measurements within ±2.0%.
2. **[Character Building](https://aims.byu.edu/):** Reflected in **Tau Beta Pi's** standard (*"Integrity and Excellence in Engineering"*), demonstrated by revising unsupported 120 dB gain claims to match measured `M1.cir` data ([Artifact 2](/posts/spice-simulation-lab/)), candidly documenting PCB drill/SMD footprint errors ([Artifact 3](/posts/artifact-4-netlist-verification/)), and auditing 6.0 V IC datasheet limits ([Artifact 5](/posts/second-artifact/)).
3. **[Lifelong Learning and Service](https://aims.byu.edu/):** Demonstrated through collaborative lab debugging with teammates, mentoring 8 student technicians and protecting 1,200+ endpoints at BYU Life Sciences IT, and self-directed engineering in [KiCad PCB design](/posts/artifact-4-netlist-verification/) and [Infrastructure-as-Code security](/posts/homelab-infrastructure-iac/).

---

## 7. AI Tool Disclosure & Engineering Verification Statement

* **Tool Used:** **Google Gemini (via the Antigravity IDE assistant)**.
* **How It Helped:** Assisted with Hugo static-site theme/layout customization, responsive navigation and CI verification scripting (`scripts/verify_site.py`), formatting Python/NGspice verification plots from my raw netlists and oscilloscope CSV files, and organizing technical prose.
* **What I Checked, Corrected & Verified:** All circuit designs, KiCad PCB layouts, physical prototypes, and experimental measurements originate from my own EC EN 340 lab work. I personally verified every component value and performance number against my primary lab records (`M1.cir`, `scope_17.csv`, `scope_09.csv`, `rd4.csv`, `scope_39.csv`, and `scope_19.csv`); replaced early idealized 120 dB gain wording and an uncontextualized `Is = 1 pA` noise-test screenshot value with loaded + 1 MHz GBW results at `Is = 40 nA`; verified MCP6002 6.0 V supply limits; and inspected the rendered site to fix Markdown/LaTeX formatting errors and confirm all resume credentials.
