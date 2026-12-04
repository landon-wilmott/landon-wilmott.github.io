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

## The Problem
In **EC EN 340 Lab 3 (Milestone 1)**, our optical receiver had to detect weak laser-tag photodiode pulses across **nine player frequencies (1250 Hz to 3636 Hz)** using **at most two operational amplifiers (one MCP6002 dual IC)** while rejecting:
* **1 mA DC** ambient sunlight (`In1`),
* **400 nA optical interference at 100 Hz** (`In2`) and **20 kHz** (`In3`), and
* **30 mV power-supply ripple at 1481 Hz** (`V1`).

In an early portfolio draft, I presented the two op-amps' resistor ratios (R<sub>f</sub> / R<sub>in</sub> = 1 MΩ / 1 kΩ = 1000 V/V per stage) as 120 dB (10<sup>6</sup> V/V) of achieved passband gain and referenced `Is = 1 pA` from a screenshot without reconciling it with the assignment's true signal current. In reality, **unbuffered passive RC stages heavily load one another**, and **the MCP6002's 1 MHz Gain-Bandwidth Product (GBW) limits closed-loop gain and upper-band flatness**.

## My Contribution
I designed the Milestone 1 hybrid passive-active bandpass chain (`M1.cir`) and performed a complete **NGspice AC, 9-frequency flatness, and signal-minus-noise audit** accounting for passive loading and op-amp GBW:
1. **Photodiode Transducer (`R1 = 2.5 kΩ`):** Converts the **40 nA target AC player current (`Is`)** into an input voltage of v<sub>in</sub> = 40 nA × 2.5 kΩ = **0.10 mV peak (0.20 mV<sub>pp</sub>)** while holding V(in)<sub>DC</sub> = 2.50 V (0.80 V reverse bias across `D1`) under 1 mA DC sunlight.
2. **Hybrid Bandpass Topology (`M1.cir`):** Flanked two inverting active bandpass op-amps (`X1, X2`: R<sub>in</sub> = 1 kΩ, C<sub>in</sub> = 159 nF, R<sub>f</sub> = 1 MΩ, C<sub>f</sub> = 15.9 pF) with a 3-stage passive RC high-pass pre-filter (C = 15 nF, R = 10.6 kΩ, nominal f<sub>L</sub> ≈ 1.00 kHz) and a 3-stage passive RC low-pass post-filter (R = 1.6 kΩ, C = 10 nF, nominal f<sub>H</sub> ≈ 9.95 kHz).

---

## Accounting for Passive Stage Loading & Op-Amp GBW (Why Achieved Gain Is 74.4–84.4 dB, Not 120 dB)

Multiplying isolated ideal resistor ratios (60 dB + 60 dB = 120 dB) ignores two dominant physical mechanisms verified in NGspice at 2000 Hz:

| Signal Chain Stage (`in` → `out`) | Ideal Unloaded Assumption | Loaded + 1 MHz GBW NGspice Model | Official `M1.cir` MCP6002 Macromodel | Physical Mechanism |
| :--- | :--- | :--- | :--- | :--- |
| **Input Sense Node (`in`)** | R<sub>1</sub> = 2500 Ω (0.20 mV<sub>pp</sub> at 40 nA) | Z<sub>in</sub>(2 kHz) = 2220.3 Ω (66.9 dBΩ) | v<sub>in</sub> ≈ 0.178 mV<sub>pp</sub> loaded | 3-stage passive HPF input impedance shunts R<sub>1</sub> = 2.5 kΩ |
| **3-Stage Passive HPF (`in` → `n_hp3`)** | −0.7 dB (isolated poles) | **−20.11 dB (0.0987 V/V)** | Included in net chain | Unbuffered 15 nF / 10.6 kΩ stages load each other, and `X1`'s R<sub>25</sub> = 1 kΩ heavily loads `n_hp3` |
| **Dual Active Stages (`X1` × `X2`)** | +118.4 dB (1000 × 1000) | **+107.68 dB** (+53.84 dB / stage) | ≈ +97.7 dB net active gain | At A<sub>CL,DC</sub> = 1000 V/V, a 1 MHz GBW op-amp hits its closed-loop pole at f<sub>3dB</sub> = 1 MHz / 1000 = **1.0 kHz** |
| **3-Stage Passive LPF (`n_op2` → `out`)** | −0.5 dB (isolated poles) | **−3.16 dB (0.695 V/V)** | Included in net chain | Cascaded loading across three unbuffered 1.6 kΩ / 10 nF RC sections |
| **Achieved Voltage Gain \|V(out)/V(in)\|** | 118.4 dB (naive ideal) | **84.41 dB (16,614 V/V)**<br>*(Ideal op-amp w/ loading: 98.4 dB)* | **74.4 dB (5,270 V/V)**<br>(1.054 V<sub>pp</sub> / 0.20 mV<sub>pp</sub>) | **−34 dB to −44 dB lower than naive 120 dB** due to passive loading + MCP6002 GBW |
| **Achieved Transimpedance A<sub>Z</sub> = \|V(out)/I<sub>s</sub>\|** | 186.4 dBΩ (2.08 GΩ) | **151.34 dBΩ (36.89 MΩ)** | **142.4 dBΩ (13.18 MΩ)**<br>(1.054 V<sub>pp</sub> / 80 nA<sub>pp</sub>) | Exceeds the 134 dBΩ (5 MΩ) receiver guideline without saturating ±1.63 V rails |

---

## Reconciling `Is = 1 pA` vs. `Is = 40 nA` & Official Signal-Minus-Noise (`M1.cir`)

* **Why `Is = 1 pA` Appeared in the Earlier Screenshot (`NGspice_M1_screenshot.png`):** In the standardized EC EN 340 Milestone 1 testbench (`M1.cir`), **the actual assignment player signal condition is `Is = 40 nA`** (80 nA<sub>pp</sub> across 1250–3636 Hz, producing v<sub>in</sub> = 0.10 mV peak / 0.20 mV<sub>pp</sub> across R<sub>1</sub> = 2.5 kΩ). For **Test 1's Noise Measurement (`Vn`)**, the testbench reduces `Is` down to **`1 pA`** (effectively zeroing the player signal without removing the current-source node from SPICE) while activating all four interference sources simultaneously (`1 mA` DC, `400 nA @ 100 Hz`, `400 nA @ 20 kHz`, and `30 mV @ 1481 Hz`). My earlier screenshot was captured while `Is` was still set to `1p` from that noise test. At a literal 1 pA, the signal output is &lt; 40 µV—buried far beneath both the 0.296 V<sub>pp</sub> circuit noise floor and the thermal noise of R<sub>1</sub>.
* **Verified Signal-Minus-Noise (`M1.cir` Official Autograder Evaluation — 7.0 / 8.0 Points, All Specs Passed):**
  * **Photodiode Reverse Bias:** **0.80 V** across `D1` (V(in)<sub>DC</sub> = 2.50 V &lt; 2.8 V) — **PASS**
  * **Test 1 Signal Output (`Vs` at 2000 Hz with `Is = 40 nA`):** **1.054 V<sub>pp</sub>** (±0.527 V peak, cleanly unclipped inside the ±1.63 V rails)
  * **Test 1 Noise Output (`Vn` with `Is = 1 pA` and all noise sources active):** **0.296 V<sub>pp</sub>** (reflecting **−68.8 dB** rejection at 100 Hz and **−49.6 dB** rejection at 20 kHz)
  * **Actual Signal-Minus-Noise (`Vs − Vn`):** 1.054 V<sub>pp</sub> − 0.296 V<sub>pp</sub> = **0.758 V<sub>pp</sub>** (3.8× above the &gt; 0.20 V<sub>pp</sub> requirement; SNR = +11.0 dB) — **PASS**

---

## Verified Player-Band Flatness Across All 9 Frequencies (1250 Hz – 3636 Hz)

In **Test 2 (`M1.cir`)**, `Is = 40 nA` was swept across all nine laser-tag player frequencies:

| Player Freq (Hz) | 1250 | 1481 | 1739 (Max) | 2000 | 2353 | 2667 | 3077 | 3333 | 3636 (Min) | Flatness Metric (Max − Min) / Min |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Output V<sub>s</sub> (V<sub>pp</sub>)** | **0.984** | **1.092** | **1.099** | **1.054** | **0.970** | **0.890** | **0.790** | **0.731** | **0.664** | **0.655 &lt; 0.707 (PASS)** |

* **Upper-Band Droop Diagnosis:** Output peaked at **1739 Hz (1.099 V<sub>pp</sub>)** and rolled off by **39.6% (−4.38 dB)** to **0.664 V<sub>pp</sub> at 3636 Hz**. While the resulting variation metric of **0.655** passed the &lt; 0.707 specification, this upper-band droop—caused directly by the MCP6002's 1 MHz GBW pole (f<sub>3dB</sub> ≈ 1 kHz at 60 dB gain) stacked with three passive LPF poles—is precisely what motivated us to **eliminate the passive RC filters during breadboard &amp; PCB prototyping ([see Artifact 3](/posts/artifact-4-netlist-verification/))**, which cut flatness variation down to **0.121** on the breadboard and **0.332** on the final PCB!

## Verified NGspice Bode (Loading + GBW) & 9-Frequency Player-Band Sweep Plots
![Artifact 2 NGspice Bode and Official M1.cir Sweep](/images/plot_artifact2_bode_transient.png)

## What This Artifact Demonstrates
* **Non-Ideal Active Filter Analysis:** Accounting for passive inter-stage loading (−20.1 dB HPF loss, −3.2 dB LPF loss) and op-amp Gain-Bandwidth limits (f<sub>3dB</sub> = GBW / A<sub>CL</sub>) rather than multiplying ideal stage resistor ratios.
* **End-to-End Receiver Verification:** Establishing quantitative signal-minus-noise (0.758 V<sub>pp</sub>), passband flatness (0.655), photodiode reverse bias (0.80 V), and unclipped rail headroom (±0.527 V inside ±1.63 V).

---

## Evidence of Revision (Based on Feedback)
* **TA Portfolio Review Revision:** Replaced the unsupported "120 dB achieved passband gain" claim with the exact loaded + 1 MHz GBW Bode analysis and official `M1.cir` results (74.4 dB / 1.054 V<sub>pp</sub> at 2000 Hz), reconciled `Is = 1 pA` (Test 1 noise-measurement setting) with the true `Is = 40 nA` player signal condition, added the 9-frequency flatness sweep (0.655 &lt; 0.707) and actual signal-minus-noise (0.758 V<sub>pp</sub>), and updated the schematic below to reflect `Is = 40 nA`.

## Design Journey Note
* **Start of Semester vs. Now:** At the beginning of EC EN 340, I assumed cascading filter stages meant simply adding their ideal dB gains. I can now quantify inter-stage impedance loading, predict how a 1 MHz GBW op-amp rolls off high-gain stages above 1 kHz, and use upper-band droop data to guide hardware redesigns.

## Milestone 1 Receiver Schematic (`Is = 40 nA` Signal Condition)
![Milestone 1 Full System Schematic with Is = 40 nA](/images/lab3_m1_schematic_40na.png)
