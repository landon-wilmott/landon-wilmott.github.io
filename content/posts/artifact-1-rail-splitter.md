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

## What I Was Trying to Do (The Problem)
In our **EC EN 340 Laser Tag Analog Interface Board (Lab 3)**, I needed to design a single-supply power-conditioning and virtual-ground network operating from a **3.3 V digital supply rail (`V1`) contaminated with a 30.0 mV peak (60.0 mV<sub>pp</sub>) AC switching ripple at 1481 Hz**—sitting directly inside our nine-player **1250 Hz – 3636 Hz** optical receiver passband.

Because the negative rail (`vn`) also serves as the return reference for the 2.5 kΩ photodiode sense resistor (`R1`), any unattenuated 1481 Hz ripple on `vn` couples straight into the receiver input and is amplified alongside player hits, causing false-positive detections or saturating the MCP6002 op-amp output rails. Simultaneously, the network had to maintain **V(in)<sub>DC</sub> &lt; 2.8 V** (&gt; 0.5 V reverse bias across photodiode `D1` under 1 mA DC ambient sunlight) and provide low-impedance, drift-free split rails for physical op-amp hardware.

## My Contribution
I designed, numerically verified in NGspice, and revised for physical PCB fabrication a two-part power-filtering and virtual-ground architecture:
1. **3-Stage Cascaded RC Low-Pass Supply Filter (Milestone 1 SPICE):** Placed three 10 Ω series resistors (`R24`, `R11`, `R4`) with two 159 µF shunt capacitors (`C22`, `C9`; stage corner f<sub>c</sub> = 1 / [2π(10 Ω)(159 µF)] ≈ 100.1 Hz) feeding into parallel 1 mF electrolytic (`C1`, `C2`) and 1 µF ceramic (`C3`, `C4`) rail bypass capacitors (500.5 µF effective across `vp`–`vn`, f<sub>c</sub> ≈ 31.8 Hz), and wrote batch NGspice `.control` measurements to extract AC ripple amplitude at every internal node.
2. **Low-Impedance Virtual Ground Upgrade for Final KiCad PCB (Milestones 3 &amp; 4):** Recognized that while `R2 = R3 = 100 kΩ` worked with unloaded SPICE macromodels, its 50 kΩ Thevenin impedance allows virtual-ground drift under real op-amp output currents. For our final two-sided KiCad PCB (built with lab partner Libbie Allen), I helped refine the input filter to two 10 Ω series stages (`R4`, `R9`) with a 140 µF shunt capacitor (`C5`, f<sub>c</sub> ≈ 114 Hz) plus the 1 mF ‖ 1 µF split-rail bypass banks, **lowered `R2` and `R3` from 100 kΩ to 100 Ω each**—reducing virtual-ground Thevenin impedance by 1,000× (down to **50 Ω**)—and tied `Vgnd` to a dedicated PCB copper plane.

---

## The Result (Verified Numerical Rail Ripple, Photodiode Bias & PCB Rails)

| Node / Stage in Power Network | DC Operating Voltage | 1481 Hz Ripple Amplitude (Peak) | Cumulative Attenuation vs. `V1` |
| :--- | :--- | :--- | :--- |
| **Noisy Supply Input (`V1`: `n_v1p` to `n_v1n`)** | 3.300 V differential | **30.00 mV** (60.0 mV<sub>pp</sub>) | 0.0 dB (Reference) |
| **After RC Stage 1 (`R24 = 10 Ω`, `C22 = 159 µF`)** | 3.29 V differential | **2.00 mV** (4.00 mV<sub>pp</sub>) | **−23.5 dB** (15.0× reduction) |
| **After RC Stage 2 (`R11 = 10 Ω`, `C9 = 159 µF`)** | 3.28 V differential | **133.8 µV** (267.6 µV<sub>pp</sub>) | **−47.0 dB** (224× reduction) |
| **Filtered Split Rails (`vp` / `vn` after `R4 = 10 Ω`, `C1`–`C4`)** | **±1.6498 V** (ideal op-amp)<br>**±1.63 V** (`M1.cir` MCP6002 load) | **1.44 µV peak** (2.88 µV<sub>pp</sub>) | **−86.4 dB** (20,833× reduction) |
| **Final KiCad PCB Split Rails (`R2 = R3 = 100 Ω`)** | **V<sub>p</sub> = +1.50 V, V<sub>n</sub> = −1.50 V**<br>(3.00 V filtered span across 50 Ω Z<sub>th</sub>) | **Zero measurable 1481 Hz spike** in 40-ft 100 kHz FFT (`rd4.csv`) | Prevented false-positive hits in 40-ft optical verification |

* **Photodiode Reverse-Bias Verification:** Under worst-case 1 mA DC ambient sunlight (`In1`), `R1 = 2.5 kΩ` (`2 kΩ + 500 Ω` in series on the PCB) holds V(in)<sub>DC</sub> = 2.50 V relative to `vn`, maintaining **0.80 V of reverse bias across photodiode `D1`**—comfortably meeting the &gt; 0.5 V (V(in)<sub>DC</sub> &lt; 2.8 V) specification.
* **Output Ripple Feedthrough Check:** Attenuating 1481 Hz rail ripple down to **1.44 µV peak (−86.4 dB)** limits amplified 1481 Hz feedthrough at the bandpass output `out` to **23.3 mV peak** (46.7 mV<sub>pp</sub>), keeping total combined noise in `M1.cir` down to 0.296 V<sub>pp</sub> instead of saturating the rails.

### Verified NGspice AC & Transient Ripple Response Plots
![Artifact 1 NGspice AC and Transient Ripple Verification](/images/plot_artifact1_ripple.png)

---

## What I Learned & Revised
* **Quantifying Ripple Instead of Assuming "Clean" Rails (TA Feedback Revision):** Earlier portfolio drafts stated qualitatively that the 30 mV, 1481 Hz ripple was "eliminated." Following TA feedback, I extracted exact node voltages across every RC stage in NGspice (30.00 mV → 2.00 mV → 133.8 µV → 1.44 µV peak) and learned why a small series resistance (10 Ω) is essential to form an effective RC pole against a low-impedance digital supply.
* **Revising Virtual-Ground Impedance for Physical Loads (100 kΩ → 100 Ω):** Moving from SPICE to our fabricated PCB taught me that a high-value resistive divider (100 kΩ) has a high Thevenin output impedance (50 kΩ) that shifts under real op-amp return currents. Lowering `R2` and `R3` to 100 Ω traded a predictable 0.30 V series drop across `R4 + R9 = 20 Ω` (at 15 mA divider current) for a 1,000× stiffer ±1.50 V reference.

## What This Artifact Demonstrates About My Engineering Ability
* **Quantitative Power Integrity Design:** Designing and verifying multi-stage RC decoupling and multi-decade capacitor bypassing (1 mF electrolytic ‖ 1 µF ceramic) to suppress in-band switching noise by −86.4 dB.
* **Thevenin Load &amp; Reference Engineering:** Sizing single-supply virtual-ground networks for real IC load currents and PCB copper-plane integration rather than unloaded simulation models.

---

## Circuit Schematics (Milestone 1 SPICE vs. Final KiCad PCB)
### Milestone 1 Power Filter & Virtual Ground Schematic
![Power Supply Rail Splitter and 3-Stage RC Decoupling Network](/images/artifact1_rail_splitter.png)

### Final KiCad PCB Schematic (Showing `R2 = R3 = 100 Ω` Stiff Virtual Ground)
![Final KiCad PCB Schematic](/images/lab3_kicad_schematic.png)
