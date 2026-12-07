---
title: "Artifact 3: Before/After Filter Revision, Two-Sided KiCad PCB & 40-ft Laser Tag Passoff (Lab 3)"
date: 2026-12-03
draft: false
author: "Landon Wilmott"
image: "/images/lab3_pcb_front_back.png"
description: "End-to-end hardware evolution from NGspice netlist before/after checks to breadboard active-filter redesign (0.121 flatness), custom two-sided KiCad PCB fabrication, CAT4104 70 mA transmitter (81.0 mV), and 40-ft optical receiver verification (308.0 mV net signal)."
tags:
  - "EC EN 340"
  - "KiCad PCB Design"
  - "Breadboard Prototyping"
  - "Before & After Verification"
  - "FFT & Optical Passoff"
toc: true
mathjax: true
weight: 3
---

## What I Was Trying to Do (The Problem)
Delivering a production-ready **3.3 V Laser Tag Analog Interface PCB** for **EC EN 390** system integration required taking our design from initial SPICE netlists all the way to a custom soldered printed circuit board verified at **40 feet** across three successive engineering challenges:
1. **SPICE Netlist Revision (Milestone 1):** Early netlist drafts failed first from a mis-grounded series coupling capacitor (`C23` tied to `0V`) and second from a 1-stage passive RC topology whose weak stopband roll-off let 400 nA interferers (100 Hz and 20 kHz) clip the ±1.63 V op-amp rails.
2. **Breadboard EMI Pickup &amp; Passband Droop (Milestone 2A):** When we assembled the passing M1 circuit (with 6 passive RC stages flanking the two op-amps) on a solderless breadboard and drove it via a 100:1 divider (10 mV → 0.10 mV), **the high-impedance passive RC nodes acted as antennas for ambient bench noise** while causing 39.6% upper-band droop (0.655 flatness).
3. **Two-Sided KiCad PCB Layout, Soldering &amp; 40-ft Optical Passoff (Milestones 2B, 3 &amp; 4):** We needed to integrate both the dual-op-amp receiver and a **70 mA CAT4104 IR LED transmitter** onto a compact two-sided PCB, adapt to physical package/drill mismatches during assembly, and pass 100 kHz FFT optical verification at 40 feet.

## My Contribution
Collaborating with my lab partner (Libbie Allen) on Lab 3, my personal technical contributions spanned simulation verification, active filter re-architecture, KiCad layout/assembly, and 100 kHz spectral analysis:
1. **Executed Quantitative Before/After NGspice Regression Checks:** Modeled and compared the 1-stage vs. 3-stage passive RC netlists in NGspice to verify exact stopband dB gains and rail-clipping elimination prior to hardware build.
2. **Co-Designed &amp; Bench-Tested the Asymmetric 2-Stage Active Filter Redesign (M2A):** Built the 100:1 bench attenuation fixture, diagnosed passive-stage noise pickup on the oscilloscope, and removed all six standalone passive RC stages—consolidating all bandpass shaping into a single **MCP6002 dual op-amp (`U3A` &amp; `U3B`)**:
   * **Stage 1 (`U3A`):** R<sub>6</sub> = 1.5 kΩ, C<sub>6</sub> = 105 nF (f<sub>cL</sub> = 1.01 kHz) and R<sub>7</sub> + R<sub>12</sub> = 1.5 MΩ ‖ C<sub>8</sub> = 10 pF (f<sub>cH</sub> = 10.6 kHz), midband gain = **1,000× (60 dB)**.
   * **Stage 2 (`U3B`):** R<sub>5</sub> = 1 kΩ, C<sub>7</sub> = 142 nF (f<sub>cL</sub> = 1.12 kHz) and R<sub>8</sub> + R<sub>11</sub> = 200 kΩ ‖ C<sub>9</sub> = 150 pF (f<sub>cH</sub> = 5.31 kHz), midband gain = **200× (46 dB)**—pushing Stage 2's 1 MHz GBW pole out to 5 kHz.
3. **KiCad Two-Sided Routing, Soldering &amp; 100 kHz FFT Verification (M2B, M3, M4A/B):** Helped capture the KiCad schematic, place components to minimize high-gain trace lengths over a dedicated **virtual-ground (`Vgnd`) copper plane**, wire the parallel 4-channel **CAT4104** LED sink (`R13 = 2 kΩ` for **70 mA** nominal drive with inline current-test jumper `J3`), adapt lead forming/soldering around undersized capacitor holes and an SMD photodiode pad, and analyze the 50,000-sample (`100.0 kHz`) optical passoff CSVs (`scope_17.csv`, `scope_09.csv`, `rd4.csv`, `scope_39.csv`).

---

## The Result (Verified SPICE → Breadboard → 40-ft Fabricated PCB Performance)

### 1. Before vs. After SPICE Netlist Check (1-Stage Clipping vs. 3-Stage Unclipped)
Controlled NGspice AC and transient checks verified that upgrading from 1-stage ("Before") to 3-stage ("After") passive RC sections improved 100 Hz rejection by **−40.8 dB** (648.4 mV → 5.93 mV peak) and 20 kHz rejection by **−26.4 dB** (1.13 V → 54.2 mV peak), eliminating ±1.63 V rail clipping:

![NGspice Before vs After Netlist Revision Plot](/images/plot_artifact4_before_after.png)

### 2. End-to-End Hardware Comparison: SPICE (M1) vs. Breadboard (M2) vs. Final PCB (M4)
*(Note: M1 SPICE reports continuous single-tone V<sub>pp</sub>, whereas M2A/M4A hardware passoffs capture a 3-frequency cycling square wave at 40 feet over 0.5 s at 100.0 kHz, scaling the 100 mV continuous spec to 33 mV in the FFT and &gt; 200 mV for high-SNR bonus threshold).*

| Performance Metric | Specification | M1 SPICE (`M1.cir` w/ Passive Stages) | M2A/B Breadboard (2-Stage Active Redesign) | M4A/B Final Soldered PCB (40-ft Passoff) | Engineering Takeaway |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **V<sub>s1</sub> (1250 Hz)** | — | 984.3 mV<sub>pp</sub> | **582.4 mV** (FFT) | **600.3 mV** (`+3.1%`) | Dedicated `Vgnd` plane boosted low-band gain |
| **V<sub>s2</sub> (2000 Hz)** | — | 1054.1 mV<sub>pp</sub> | **519.6 mV** (FFT) | **588.5 mV** (`+13.3%`) | Lower trace impedance + stiff 100 Ω `Vgnd` |
| **V<sub>s3</sub> (3636 Hz)** | — | 664.0 mV<sub>pp</sub> | **588.1 mV** (FFT) | **422.1 mV** (`−28.2%`) | 5–10% C<sub>9</sub> tolerance + PCB pad capacitance shifted 5.31 kHz pole slightly down |
| **Max Unmasked Noise (V<sub>n</sub>)** | Minimize | 295.9 mV<sub>pp</sub> | **119.2 mV** (6250 Hz) | **114.0 mV** (6250 Hz, `−4.3%`) | 6250 Hz is the **5th harmonic of 1250 Hz** (5 × 1250 Hz); true ambient floor ≪ 114 mV |
| **Receiver Net Signal (V<sub>s,min</sub> − V<sub>n</sub>)** | &gt; 200 mV<sub>pp</sub> (M1)<br>**&gt; 33 mV** (M2/M4) | 758.2 mV<sub>pp</sub> | **400.5 mV** (12.1× spec) | **308.0 mV** (**9.3× spec**, &gt; 200 mV Bonus!) | Exceeded 200 mV high-range threshold at 40 ft (class max 330 mV) |
| **Passband Flatness** | **&lt; 0.707** (&lt; 3 dB) | 0.655 | **0.121** (5.4× flatter) | **0.332** (&lt; ½ max limit) | Removing passive stages eliminated loading droop |
| **Transmitter 2000 Hz Peak** | Pass Optical Station (70 mA drive) | N/A | **75.8 mV** (`scope_09.csv`) | **81.0 mV** (`scope_39.csv`, **`+6.8%`**, 193.0 mV<sub>pp</sub> TD) | Shorter high-current LED loop + rigid PCB optical alignment |
| **Verification Outcome** | Pass all specs | **7 / 7 Required Specs Met** | **100% Pass + Bonus (M2A &amp; M2B)** | **100% Pass + Bonus (M4A &amp; M4B)** | Ready for EC EN 390 Laser Tag integration |

---

## Measured Hardware FFT Spectra, Time-Domain Waveforms & Physical Builds

### Final PCB Receiver 40-ft Optical Passoff FFT (`rd4.csv`, f<sub>s</sub> = 100.0 kHz)
![Final PCB Receiver 40-ft FFT Spectrum](/images/lab3_pcb_receiver_fft_40ft.png)

### Breadboard (M2A) vs. Final PCB (M4A) Receiver Comparison
![Breadboard vs Final PCB Receiver Comparison](/images/lab3_breadboard_vs_pcb.png)

### Final PCB Transmitter FFT, 5 ms Time-Domain Capture (193.0 mV<sub>pp</sub>) & Harmonics (`scope_39.csv`)
![Final PCB Transmitter Optical Passoff FFT and Time-Domain Capture](/images/lab3_pcb_transmitter_fft_td.png)

### Completed Two-Sided Soldered PCB (Front & Back) & KiCad Layout
![Completed Soldered Laser Tag PCB Front and Back](/images/lab3_pcb_front_back.png)

![Final Routed Two-Sided KiCad PCB Layout](/images/lab3_kicad_layout.png)

### Milestone 2A Breadboard Receiver & Redesigned 2-Stage Active Schematic
![Breadboard Receiver Prototype and Redesigned 2-Stage Active Schematic](/images/lab3_breadboard_receiver.png)

---

## What I Learned & Revised
* **Architectural Simplification Beats Brute-Force Pole Count:** Our M1 simulation passed with 6 passive RC stages, but bench testing taught me that unshielded high-impedance passive nodes pick up radiated EMI while introducing severe loading loss. Consolidating filtering into two staggered active op-amp stages (60 dB @ 1–10.6 kHz + 46 dB @ 1.1–5.3 kHz) cut part count in half while improving flatness from 0.655 to 0.121.
* **Design-for-Manufacturability (DFM) &amp; Footprint Verification Lessons:** During PCB soldering, we discovered that our capacitor drill holes were slightly undersized, resistor footprints were uniform despite mixed physical wattages/sizes, and photodiode `D1` had been assigned a surface-mount footprint instead of through-hole. While we successfully adapted our soldering to achieve a 100% passing board, I learned never to export Gerbers without verifying every physical lead diameter and package with calipers—and to use 1–2% C0G/NP0 feedback capacitors (`C9`) to prevent the −28.2% upper-corner shift at 3636 Hz.

## What This Artifact Demonstrates About My Engineering Ability
* **Full-Lifecycle Hardware Execution (SPICE → Breadboard → KiCad PCB → 40-ft Range Test):** Delivering a complete, fabricated two-sided mixed-signal optical transceiver board that exceeds sensitivity specifications by more than 9×.
* **Spectral &amp; Harmonic Root-Cause Diagnostics:** Proving from 100 kHz FFT data that the dominant 114.0 mV peak at 6250.0 Hz was the unmasked 5th odd harmonic of the 1250 Hz square-wave transmitter (5 × 1250 Hz) rather than circuit or ambient noise.
