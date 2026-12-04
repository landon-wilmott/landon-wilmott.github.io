---
title: "Artifact 1: Power Supply Rail Splitter & Numerical 1481 Hz Ripple Decoupling (SPICE to PCB)"
date: 2026-12-03
draft: false
author: "Landon Wilmott"
image: "/images/plot_artifact1_ripple.png"
description: "Numerically verifying -86.4 dB power-rail ripple attenuation at 1481 Hz (30.0 mV to 1.44 µV) in NGspice and lowering virtual-ground divider impedance from 100 kΩ to 100 Ω on our fabricated 3.3V Laser Tag PCB."
tags:
  - "EC EN 340"
  - "Power Integrity"
  - "Virtual Ground"
  - "NGspice & PCB"
toc: true
mathjax: true
weight: 1
---

## The Problem
In our **EC EN 340 Laser Tag Analog Interface Board (Lab 3)**, the optical receiver had to operate from a single **3.3 V digital supply rail (`V1`) contaminated with a 30.0 mV peak (60.0 mV<sub>pp</sub>) AC ripple at 1481 Hz**—which sits directly inside the nine-player **1250 Hz – 3636 Hz** target passband.

Because the negative rail (`vn`) also serves as the return reference for the 2.5 kΩ photodiode sense resistor (`R1`), any unattenuated 1481 Hz ripple on `vn` couples straight into the receiver input and is amplified alongside player hits, triggering false-positive detections or saturating the MCP6002 op-amp output rails. Simultaneously, the power network had to maintain **V(in)<sub>DC</sub> &lt; 2.8 V** (&gt; 0.5 V reverse bias across photodiode `D1` under 1 mA DC ambient sunlight) and provide low-impedance, drift-free split rails for the dual op-amp IC.

## My Contribution
I designed, numerically verified in NGspice, and refined for physical PCB fabrication a two-part power-filtering and virtual-ground architecture:
1. **3-Stage Cascaded RC Low-Pass Supply Filter (Milestone 1 SPICE):** Placed three 10 Ω series resistors (`R24`, `R11`, `R4`) with two 159 µF shunt capacitors (`C22`, `C9`; stage corner f<sub>c</sub> = 1 / [2π(10 Ω)(159 µF)] ≈ 100.1 Hz) feeding into parallel 1 mF electrolytic (`C1`, `C2`) and 1 µF ceramic (`C3`, `C4`) rail bypass capacitors (500.5 µF effective across `vp`–`vn`, f<sub>c</sub> ≈ 31.8 Hz).
2. **Low-Impedance Virtual Ground Upgrade for Final KiCad PCB (Milestone 3/4):** While `R2 = R3 = 100 kΩ` worked with unloaded SPICE macromodels, its 50 kΩ Thevenin output impedance allows virtual-ground drift under real op-amp output currents. On our final two-sided KiCad PCB, we refined the input filter to two 10 Ω series stages (`R4`, `R9`) with a 140 µF shunt capacitor (`C5`, f<sub>c</sub> ≈ 114 Hz) plus the 1 mF ‖ 1 µF split-rail bypass banks, and **lowered `R2` and `R3` from 100 kΩ to 100 Ω each**—reducing the virtual-ground Thevenin impedance by 1,000× (down to **50 Ω**) and dedicating an entire PCB copper pour to `Vgnd`.

---

## The Result (Verified Numerical Rail Ripple, Photodiode Bias & PCB Rails)

### 1. Stage-by-Stage Numerical 1481 Hz Ripple Attenuation (NGspice Verification)

| Node / Stage in Power Network | DC Operating Voltage | 1481 Hz Ripple Amplitude (Peak) | Cumulative Attenuation vs. `V1` |
| :--- | :--- | :--- | :--- |
| **Noisy Supply Input (`V1`: `n_v1p` to `n_v1n`)** | 3.300 V differential | **30.00 mV** (60.0 mV<sub>pp</sub>) | 0.0 dB (Reference) |
| **After RC Stage 1 (`R24 = 10 Ω`, `C22 = 159 µF`)** | 3.29 V differential | **2.00 mV** (4.00 mV<sub>pp</sub>) | **−23.5 dB** (15.0× reduction) |
| **After RC Stage 2 (`R11 = 10 Ω`, `C9 = 159 µF`)** | 3.28 V differential | **133.8 µV** (267.6 µV<sub>pp</sub>) | **−47.0 dB** (224× reduction) |
| **Filtered Split Rails (`vp` / `vn` after `R4 = 10 Ω`, `C1`–`C4`)** | **±1.6498 V** (ideal op-amp)<br>**±1.63 V** (`M1.cir` MCP6002 load) | **1.44 µV peak** (2.88 µV<sub>pp</sub>) | **−86.4 dB** (20,833× reduction) |
| **Final KiCad PCB Split Rails (`R2 = R3 = 100 Ω`)** | **V<sub>p</sub> = +1.50 V, V<sub>n</sub> = −1.50 V**<br>(3.00 V filtered span across 50 Ω Z<sub>th</sub>) | **Zero measurable 1481 Hz spike** in 40-ft 100 kHz FFT (`rd4.csv`) | Prevented false-positive hits in M4A passoff (`8.0 / 8.0`) |

* **Photodiode Reverse-Bias Verification:** Under the worst-case 1 mA DC ambient sunlight current (`In1`), `R1 = 2.5 kΩ` (`2 kΩ + 500 Ω` in series on the PCB) holds V(in)<sub>DC</sub> = 2.50 V relative to `vn`, maintaining **0.80 V of reverse bias across photodiode `D1`**—comfortably passing the &gt; 0.5 V (V(in)<sub>DC</sub> &lt; 2.8 V) requirement.
* **Output Ripple Feedthrough Check:** Attenuating 1481 Hz rail ripple down to **1.44 µV peak (−86.4 dB)** limits amplified 1481 Hz feedthrough at the final bandpass output `out` to **23.3 mV peak** (46.7 mV<sub>pp</sub>), keeping total combined noise in `M1.cir` down to 0.296 V<sub>pp</sub> instead of saturating the rails.

## Verified NGspice AC & Transient Ripple Response Plots
![Artifact 1 NGspice AC and Transient Ripple Verification](/images/plot_artifact1_ripple.png)

## What This Artifact Demonstrates
* **Quantitative Power Integrity Analysis:** Computing and verifying stage-by-stage RC ripple attenuation (30.0 mV → 2.00 mV → 133.8 µV → 1.44 µV, −86.4 dB) at an in-band interference frequency (1481 Hz).
* **Thevenin Impedance & Hardware Load Engineering:** Recognizing why a 100 kΩ virtual-ground divider works in unloaded SPICE but drifts on physical hardware, and lowering `R2` and `R3` to 100 Ω (Z<sub>th</sub> = 50 Ω, ±1.50 V rails) on the final PCB.

---

## Evidence of Revision (Based on Feedback)
* **TA Portfolio Review Revision (Numerical Ripple & Plots):** Earlier portfolio drafts stated qualitatively that the 30 mV, 1481 Hz ripple was "eliminated." Following TA feedback to show rail ripple numerically with response and transient plots, I extracted exact node amplitudes across every RC stage in NGspice (30.00 mV → 2.00 mV → 133.8 µV → 1.44 µV peak) and added the 2-panel Bode and transient plot above.
* **SPICE-to-PCB Hardware Revision (100 kΩ → 100 Ω Divider):** Lowered `R2` and `R3` from 100 kΩ to 100 Ω on the final KiCad PCB—trading a predictable 0.30 V series drop across `R4 + R9 = 20 Ω` at 15 mA divider current for a 1,000× stiffer virtual ground reference at ±1.50 V.

## Design Journey Note
* **Start of Semester vs. Now:** At the start of the semester, I treated voltage dividers and power rails as ideal static voltage sources. I can now design multi-pole low-pass power decoupling filters against in-band digital switching noise, quantify microvolt ripple feedthrough in SPICE, and size virtual-ground Thevenin impedance for real PCB op-amp loads.

## Circuit Schematics (Milestone 1 SPICE vs. Final KiCad PCB)
### Milestone 1 Power Filter & Virtual Ground Schematic
![Power Supply Rail Splitter and 3-Stage RC Decoupling Network](/images/artifact1_rail_splitter.png)

### Final KiCad PCB Schematic (Showing `R2 = R3 = 100 Ω` Stiff Virtual Ground)
![Final KiCad PCB Schematic](/images/lab3_kicad_schematic.png)
