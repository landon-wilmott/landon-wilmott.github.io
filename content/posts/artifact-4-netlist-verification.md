---
title: "Artifact 3: Before/After Filter Revision, Two-Sided KiCad PCB & 40-ft Laser Tag Passoff (Lab 3)"
date: 2026-12-03
draft: false
author: "Landon Wilmott"
image: "/images/lab3_pcb_front_back.png"
description: "End-to-end hardware evolution from NGspice netlist before/after checks to breadboard active-filter redesign (0.121 flatness), custom two-sided KiCad PCB fabrication, CAT4104 70 mA transmitter (81.0 mV), and 40-ft optical receiver verification (308.0 mV net signal, 8.0/8.0)."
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

## The Problem
Simulating a circuit in SPICE is only the first step; delivering a physical **3.3 V Laser Tag Analog Interface PCB** for **EC EN 390** integration required solving three successive engineering challenges across **Milestones 1, 2, 3, and 4**:
1. **SPICE Netlist Revision (M1):** Early SPICE drafts suffered first from a mis-grounded series coupling capacitor (`C23` tied to `0V`) and second from a 1-stage passive RC topology whose weak out-of-band roll-off allowed 400 nA interferers (100 Hz and 20 kHz) to clip the ±1.63 V op-amp rails.
2. **Breadboard Noise-Antenna &amp; Droop Problem (M1 → M2A):** When we built our passing M1 topology (with 6 passive RC stages flanking the two op-amps) on a physical solderless breadboard and drove it through a 100:1 input divider (10 mV → 0.10 mV), **the high-impedance passive RC nodes acted as antennas for ambient bench noise** while causing 39.6% upper-band droop (0.655 flatness).
3. **Custom Two-Sided PCB Integration &amp; 40-ft Optical Passoff (M3 → M4A/M4B):** We had to integrate both the dual-op-amp optical receiver and a **70 mA CAT4104 IR LED transmitter** onto a compact two-sided KiCad PCB, adapt to physical footprint/drill mismatches during soldering, and pass live 40-foot optical range testing.

## My Contribution
Working with my lab partner (Libbie Allen), I helped drive the end-to-end verification, hardware redesign, KiCad PCB layout, assembly, and 100 kHz oscilloscope/FFT characterization:
1. **Verified Before/After SPICE Netlist Revision:** Ran controlled AC and transient checks proving how series capacitor routing and multi-pole roll-off eliminated ±1.63 V rail clipping in simulation.
2. **Eliminated Passive Noise-Antenna Stages via Asymmetric Active Bandpass Redesign (M2A):** Removed all six standalone passive RC stages and consolidated all bandpass shaping into a single **MCP6002 dual op-amp (`U3A` &amp; `U3B`)**:
   * **Stage 1 (`U3A`):** R<sub>6</sub> = 1.5 kΩ, C<sub>6</sub> = 105 nF (f<sub>cL</sub> = 1.01 kHz) and R<sub>7</sub> + R<sub>12</sub> = 1.5 MΩ ‖ C<sub>8</sub> = 10 pF (f<sub>cH</sub> = 10.6 kHz), midband gain = **1,000× (60 dB)**.
   * **Stage 2 (`U3B`):** R<sub>5</sub> = 1 kΩ, C<sub>7</sub> = 142 nF (f<sub>cL</sub> = 1.12 kHz) and R<sub>8</sub> + R<sub>11</sub> = 200 kΩ ‖ C<sub>9</sub> = 150 pF (f<sub>cH</sub> = 5.31 kHz), midband gain = **200× (46 dB)**—pushing Stage 2's 1 MHz GBW pole up to 5 kHz!
   * **Combined Nominal Gain:** 2.0 × 10<sup>5</sup> V/V (106 dB) and 5.0 × 10<sup>8</sup> V/A (174 dBΩ transimpedance) with zero passive pre-filter loading.
3. **Designed, Fabricated &amp; Verified Two-Sided KiCad PCB + CAT4104 Transmitter (M2B, M3, M4A/B):** Routed a two-sided PCB with a full **virtual-ground (`Vgnd`) copper plane**, mounted the photodiode (`D1`) and IR LED (`D2`) on the front optical side opposite the analog/driver electronics, wired all four **CAT4104** constant-current sink channels in parallel (`R13 = 2 kΩ` on `RSET` for **70 mA** nominal LED drive, verified inline via 2-pin jumper `J3`), and verified both boards at f<sub>s</sub> = 100.0 kHz (50,000 samples over 0.5 s).

---

## Verified Stage-by-Stage Results (SPICE → Breadboard → Final Fabricated PCB)

### 1. Before vs. After SPICE Netlist Check (1-Stage Clipping vs. 3-Stage Unclipped)
Before moving to hardware, controlled NGspice regression tests verified our M1 netlist revision: upgrading from 1-stage ("Before") to 3-stage ("After") passive RC sections improved 100 Hz rejection by **−40.8 dB** (648.4 mV → 5.93 mV peak) and 20 kHz rejection by **−26.4 dB** (1.13 V → 54.2 mV peak), preventing the 1.80 V combined noise peak from clipping the op-amp rails:

![NGspice Before vs After Netlist Revision Plot](/images/plot_artifact4_before_after.png)

### 2. End-to-End Quantitative Comparison: SPICE (M1) vs. Breadboard (M2) vs. Final PCB (M4)
*(Note: M1 SPICE reports continuous single-tone V<sub>pp</sub>, whereas M2A/M4A hardware passoffs capture a 3-frequency cycling square wave at 40 feet over 0.5 s at 100.0 kHz, scaling the 100 mV continuous spec to 33 mV in the FFT and &gt; 200 mV for leaderboard bonus).*

| Performance Metric | Specification | M1 SPICE (`M1.cir` w/ Passive Stages) | M2A/B Breadboard (2-Stage Active Redesign) | M4A/B Final Soldered PCB (40-ft Passoff) | Engineering Takeaway |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **V<sub>s1</sub> (1250 Hz)** | — | 984.3 mV<sub>pp</sub> | **582.4 mV** (FFT) | **600.3 mV** (`+3.1%`) | Dedicated `Vgnd` plane boosted low-band gain |
| **V<sub>s2</sub> (2000 Hz)** | — | 1054.1 mV<sub>pp</sub> | **519.6 mV** (FFT) | **588.5 mV** (`+13.3%`) | Lower trace impedance + stiff 100 Ω `Vgnd` |
| **V<sub>s3</sub> (3636 Hz)** | — | 664.0 mV<sub>pp</sub> | **588.1 mV** (FFT) | **422.1 mV** (`−28.2%`) | 5–10% C<sub>9</sub> tolerance + PCB pad capacitance shifted 5.31 kHz pole slightly down |
| **Max Unmasked Noise (V<sub>n</sub>)** | Minimize | 295.9 mV<sub>pp</sub> | **119.2 mV** (6250 Hz) | **114.0 mV** (6250 Hz, `−4.3%`) | 6250 Hz is the **5th harmonic of 1250 Hz** (5 × 1250 Hz); true ambient floor ≪ 114 mV! |
| **Receiver Net Signal (V<sub>s,min</sub> − V<sub>n</sub>)** | &gt; 200 mV<sub>pp</sub> (M1)<br>**&gt; 33 mV** (M2/M4) | 758.2 mV<sub>pp</sub> | **400.5 mV** (12.1× spec) | **308.0 mV** (**9.3× spec**, Leaderboard Bonus!) | Exceeded 200 mV leaderboard bonus threshold (class max 330 mV) |
| **Passband Flatness** | **&lt; 0.707** (&lt; 3 dB) | 0.655 | **0.121** (5.4× flatter!) | **0.332** (&lt; ½ max limit) | Removing passive stages eliminated loading droop |
| **Transmitter 2000 Hz Peak** | Pass Optical Station (70 mA drive) | N/A | **75.8 mV** (`scope_09.csv`) | **81.0 mV** (`scope_39.csv`, **`+6.8%`**, 193.0 mV<sub>pp</sub> TD) | Shorter high-current LED loop + rigid PCB optical alignment |
| **Official Milestone Score** | Pass all specs | **7.0 / 8.0** | **8.0 / 8.0 (M2A &amp; M2B)** | **8.0 / 8.0 (M4A &amp; M4B)** | **100% full marks + bonus on hardware** |

---

## Measured Hardware FFT Spectra, Time-Domain Waveforms & Physical Builds

### Final PCB Receiver 40-ft Optical Passoff FFT (`rd4.csv`, f<sub>s</sub> = 100.0 kHz, 8.0 / 8.0)
![Final PCB Receiver 40-ft FFT Spectrum](/images/lab3_pcb_receiver_fft_40ft.png)

### Breadboard (M2A) vs. Final PCB (M4A) Receiver Comparison
![Breadboard vs Final PCB Receiver Comparison](/images/lab3_breadboard_vs_pcb.png)

### Final PCB Transmitter FFT, 5 ms Time-Domain Capture (193.0 mV<sub>pp</sub>) & Harmonics (`scope_39.csv`, 8.0 / 8.0)
![Final PCB Transmitter Optical Passoff FFT and Time-Domain Capture](/images/lab3_pcb_transmitter_fft_td.png)

### Completed Two-Sided Soldered PCB (Front & Back) & KiCad Layout
![Completed Soldered Laser Tag PCB Front and Back](/images/lab3_pcb_front_back.png)

![Final Routed Two-Sided KiCad PCB Layout](/images/lab3_kicad_layout.png)

### Milestone 2A Breadboard Receiver & Redesigned 2-Stage Active Schematic
![Breadboard Receiver Prototype and Redesigned 2-Stage Active Schematic](/images/lab3_breadboard_receiver.png)

---

## What This Artifact Demonstrates
* **Full-Lifecycle Hardware Engineering (SPICE → Breadboard → KiCad PCB → 40-ft Range Test):** Taking a mixed-signal optical transceiver from initial netlist simulation all the way to a custom soldered PCB passing every specification with &gt; 9× margin.
* **Root-Cause Spectral Diagnostics:** Identifying that the dominant 114.0 mV "noise" peak at 6250.0 Hz was actually the unmasked 5th odd square-wave harmonic of the 1250 Hz transmitter (5 × 1250 Hz) rather than ambient interference.
* **DFM &amp; Physical Assembly Troubleshooting:** Adapting soldering techniques during assembly when capacitor drill holes were slightly undersized and photodiode `D1` had been assigned an SMD footprint instead of through-hole—and documenting concrete DFM checks (1–2% C0G/NP0 feedback capacitors and physical caliper package verification) for Rev 2.

## Evidence of Revision & Design Journey Note
* **Evidence of Revision:** Beyond adding the quantitative Before/After SPICE netlist check requested by our TA, this artifact documents our biggest real-world circuit revision of the semester: recognizing on the bench that our M1 passive RC cascades hurt SNR and flatness (0.655), re-architecting into an asymmetric 60 dB + 46 dB pure active MCP6002 filter (0.121 breadboard flatness, 0.332 PCB flatness), and stiffening `Vgnd` with 100 Ω dividers and a dedicated copper plane.
* **Start of Semester vs. Now:** At the start of the semester, I had never laid out a custom PCB in KiCad, debugged breadboard EMI pickup with an FFT, or soldered through footprint mismatches. I can now design, route, assemble, and spectrally verify a complete two-sided analog/optical interface board.
