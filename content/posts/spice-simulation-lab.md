---
title: "Artifact 2: Dual Op-Amp Optical Receiver — Passive Loading, 1 MHz GBW, 40 nA/1 pA SNR & Flatness"
date: 2026-12-03
draft: false
author: "Landon Wilmott"
image: "/images/plot_artifact2_bode_transient.png"
description: "Accounting for passive RC inter-stage loading and MCP6002 1 MHz GBW in NGspice, reconciling the 1 pA noise-test setting with the 40 nA player signal, and verifying 0.758 Vpp signal-minus-noise and 0.655 flatness across all 9 player frequencies."
tags:
  - "EC EN 340"
  - "Active Filters"
  - "Gain-Bandwidth Product"
  - "SNR & Passband Flatness"
toc: true
mathjax: true
weight: 2
---

## What I Was Trying to Do (The Problem)
In **EC EN 340 Lab 3 (Milestone 1)**, I needed to design and simulate a dual-op-amp optical receiver capable of detecting weak laser-tag photodiode signals across **nine player frequencies (1250 Hz to 3636 Hz)** using **at most two operational amplifiers (one MCP6002 dual IC)** while rejecting:
* **1 mA DC** ambient sunlight (`In1`),
* **400 nA optical interference at 100 Hz** (`In2`) and **20 kHz** (`In3`), and
* **30 mV power-supply ripple at 1481 Hz** (`V1`).

Equally important, I needed to accurately model **why real active/passive cascades deviate from idealized textbook resistor ratios**—accounting for **inter-stage loading between unbuffered passive RC sections** and the **MCP6002's 1 MHz Gain-Bandwidth Product (GBW)** rather than naively multiplying 1 MΩ / 1 kΩ = 1000 V/V (60 dB) per stage into a 120 dB claim.

## My Contribution
I architected the Milestone 1 hybrid passive-active bandpass chain (`M1.cir`) and personally executed the **NGspice complex transfer-function, 9-frequency flatness, and signal-minus-noise verification audit**:
1. **Photodiode Transducer (`R1 = 2.5 kΩ`):** Selected R<sub>1</sub> = 2.5 kΩ to convert the **40 nA target AC player current (`Is`)** into v<sub>in</sub> = 40 nA × 2.5 kΩ = **0.10 mV peak (0.20 mV<sub>pp</sub>)** while holding V(in)<sub>DC</sub> = 2.50 V (0.80 V reverse bias across `D1`) under 1 mA DC sunlight.
2. **Hybrid Bandpass Topology (`M1.cir`):** Flanked two inverting active bandpass op-amps (`X1, X2`: R<sub>in</sub> = 1 kΩ, C<sub>in</sub> = 159 nF, R<sub>f</sub> = 1 MΩ, C<sub>f</sub> = 15.9 pF) with a 3-stage passive RC high-pass pre-filter (C = 15 nF, R = 10.6 kΩ, nominal f<sub>L</sub> ≈ 1.00 kHz) and a 3-stage passive RC low-pass post-filter (R = 1.6 kΩ, C = 10 nF, nominal f<sub>H</sub> ≈ 9.95 kHz).
3. **Stage-by-Stage Loading &amp; GBW Isolation in NGspice:** Simulated three parallel circuits in NGspice—(a) unloaded ideal op-amps, (b) passive-loaded ideal op-amps, and (c) passive-loaded 1 MHz GBW op-amps—alongside the official `M1.cir` MCP6002 macromodel to isolate every decibel of insertion loss and bandwidth roll-off.

---

## The Result (Verified Gain, Loading/GBW Breakdown, SNR & Player-Band Flatness)

### 1. Why Achieved Gain Is 74.4–84.4 dB (Not 120 dB): Loading & 1 MHz GBW Audit at 2000 Hz

| Signal Chain Stage (`in` → `out`) | Ideal Unloaded Assumption | Loaded + 1 MHz GBW NGspice Model | Official `M1.cir` MCP6002 Macromodel | Physical Mechanism |
| :--- | :--- | :--- | :--- | :--- |
| **Input Sense Node (`in`)** | R<sub>1</sub> = 2500 Ω (0.20 mV<sub>pp</sub> at 40 nA) | Z<sub>in</sub>(2 kHz) = 2220.3 Ω (66.9 dBΩ) | v<sub>in</sub> ≈ 0.178 mV<sub>pp</sub> loaded | 3-stage passive HPF input impedance shunts R<sub>1</sub> = 2.5 kΩ |
| **3-Stage Passive HPF (`in` → `n_hp3`)** | −0.7 dB (isolated poles) | **−20.11 dB (0.0987 V/V)** | Included in net chain | Unbuffered 15 nF / 10.6 kΩ stages load each other, and `X1`'s R<sub>25</sub> = 1 kΩ heavily loads `n_hp3` |
| **Dual Active Stages (`X1` × `X2`)** | +118.4 dB (1000 × 1000) | **+107.68 dB** (+53.84 dB / stage) | ≈ +97.7 dB net active gain | At A<sub>CL,DC</sub> = 1000 V/V, a 1 MHz GBW op-amp hits its closed-loop pole at f<sub>3dB</sub> = 1 MHz / 1000 = **1.0 kHz** |
| **3-Stage Passive LPF (`n_op2` → `out`)** | −0.5 dB (isolated poles) | **−3.16 dB (0.695 V/V)** | Included in net chain | Cascaded loading across three unbuffered 1.6 kΩ / 10 nF RC sections |
| **Achieved Voltage Gain \|V(out)/V(in)\|** | 118.4 dB (naive ideal) | **84.41 dB (16,614 V/V)**<br>*(Ideal op-amp w/ loading: 98.4 dB)* | **74.4 dB (5,270 V/V)**<br>(1.054 V<sub>pp</sub> / 0.20 mV<sub>pp</sub>) | **−34 dB to −44 dB lower than naive 120 dB** due to passive loading + MCP6002 GBW |
| **Achieved Transimpedance A<sub>Z</sub> = \|V(out)/I<sub>s</sub>\|** | 186.4 dBΩ (2.08 GΩ) | **151.34 dBΩ (36.89 MΩ)** | **142.4 dBΩ (13.18 MΩ)**<br>(1.054 V<sub>pp</sub> / 80 nA<sub>pp</sub>) | Exceeds the 134 dBΩ (5 MΩ) receiver guideline without saturating ±1.63 V rails |

### 2. Reconciling `Is = 1 pA` vs. `Is = 40 nA` & Actual Signal-Minus-Noise (`M1.cir`)
* **Reconciling `Is = 1 pA` with Assignment Conditions:** In `M1.cir`, **the assignment's actual player signal condition is `Is = 40 nA`** (80 nA<sub>pp</sub> across 1250–3636 Hz, producing v<sub>in</sub> = 0.20 mV<sub>pp</sub> across R<sub>1</sub> = 2.5 kΩ). For **Test 1's Noise Measurement (`Vn`)**, the testbench sets `Is = 1 pA` to effectively turn off the player signal while running all four interference sources simultaneously (`1 mA` DC, `400 nA @ 100 Hz`, `400 nA @ 20 kHz`, and `30 mV @ 1481 Hz`). My earlier schematic screenshot had been captured while `Is` was left at `1p` from that noise test; at a literal 1 pA, output signal is &lt; 40 µV (below thermal Johnson noise and the 0.296 V<sub>pp</sub> noise floor).
* **Verified `M1.cir` Signal-Minus-Noise (All 7/7 Required Spec Checks Passed):**
  * **Photodiode Reverse Bias:** **0.80 V** across `D1` (V(in)<sub>DC</sub> = 2.50 V &lt; 2.8 V) — **PASS**
  * **Test 1 Signal (`Vs` at 2000 Hz, `Is = 40 nA`):** **1.054 V<sub>pp</sub>** (±0.527 V peak, unclipped inside ±1.63 V rails)
  * **Test 1 Noise (`Vn` at `Is = 1 pA`, all noise active):** **0.296 V<sub>pp</sub>** (−68.8 dB @ 100 Hz, −49.6 dB @ 20 kHz)
  * **Net Signal-Minus-Noise (`Vs − Vn`):** 1.054 V<sub>pp</sub> − 0.296 V<sub>pp</sub> = **0.758 V<sub>pp</sub>** (3.8× above the &gt; 0.20 V<sub>pp</sub> requirement; SNR = +11.0 dB) — **PASS**

### 3. Verified Player-Band Flatness Across All 9 Frequencies (1250 Hz – 3636 Hz)

| Player Freq (Hz) | 1250 | 1481 | 1739 (Max) | 2000 | 2353 | 2667 | 3077 | 3333 | 3636 (Min) | Flatness Metric (Max − Min) / Min |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Output V<sub>s</sub> (V<sub>pp</sub>)** | **0.984** | **1.092** | **1.099** | **1.054** | **0.970** | **0.890** | **0.790** | **0.731** | **0.664** | **0.655 &lt; 0.707 (PASS)** |

* **Upper-Band Droop Diagnosis:** Output peaked at **1739 Hz (1.099 V<sub>pp</sub>)** and rolled off by **39.6% (−4.38 dB)** to **0.664 V<sub>pp</sub> at 3636 Hz** (flatness metric **0.655 &lt; 0.707**). Recognizing that this upper-band droop came from operating both 1 MHz GBW op-amps at 60 dB gain (f<sub>3dB</sub> ≈ 1 kHz) alongside three passive LPF poles directly guided our breadboard &amp; PCB redesign in [Artifact 3](/posts/artifact-4-netlist-verification/).

### Verified NGspice Bode (Loading + GBW) & 9-Frequency Player-Band Sweep Plots
![Artifact 2 NGspice Bode and Official M1.cir Sweep](/images/plot_artifact2_bode_transient.png)

---

## What I Learned & Revised
* **Replacing Idealized Resistor-Ratio Claims with Empirical Transfer Functions:** Based on TA feedback, I revised my analysis from an idealized 120 dB gain claim to a verified non-ideal breakdown showing −20.1 dB passive HPF loading, −3.2 dB LPF loading, and 1 MHz GBW roll-off (74.4 dB in `M1.cir`), reconciled `Is = 1 pA` vs. `Is = 40 nA`, and updated the schematic below to show `Is = 40 nA`.
* **Understanding the Gain-Bandwidth vs. Flatness Trade-Off:** I learned that asking a 1 MHz GBW op-amp for 60 dB (1000 V/V) gain pulls its closed-loop bandwidth down to 1 kHz—explaining why lowering Stage 2's gain to 46 dB (200 V/V, f<sub>3dB</sub> ≈ 5 kHz) on our physical hardware flattened the 1250–3636 Hz passband dramatically (from 0.655 to 0.121).

## What This Artifact Demonstrates About My Engineering Ability
* **Non-Ideal Analog Signal-Chain Modeling:** Quantifying inter-stage impedance loading and finite op-amp Gain-Bandwidth effects in multi-pole active/passive filters.
* **Rigorous Verification &amp; Interpretation:** Establishing signal-minus-noise margin (0.758 V<sub>pp</sub>), 9-frequency passband flatness (0.655), DC sensor reverse bias (0.80 V), and unclipped dynamic range with consistent numerical evidence.

---

## Milestone 1 Receiver Schematic (`Is = 40 nA` Signal Condition)
![Milestone 1 Full System Schematic with Is = 40 nA](/images/lab3_m1_schematic_40na.png)
