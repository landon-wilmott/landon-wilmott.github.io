---
title: "Artifact 4: Experimental LED Characterization, PMOS Current Sweep & SPICE Parameter Extraction (Lab 4)"
date: 2026-11-19
draft: false
author: "Landon Wilmott"
image: "/images/plot_lab4_led_characterization.png"
description: "Characterizing a physical LED from 0 to 150 mA using a VP2106 PMOS saturation current source, resolving oscilloscope shared-ground probe shorts, extracting Shockley+Rs SPICE parameters (Is = 8.48e-11 A, n = 3.71, Rs = 0.76 Ω) across 1,999 samples, and verifying 10 mA and 100 mA operating points within ±2.0%."
tags:
  - "EC EN 340"
  - "Semiconductor Modeling"
  - "PMOS Current Source"
  - "Oscilloscope & Python Fit"
  - "Hardware Verification"
toc: true
mathjax: true
weight: 4
---

## What I Was Trying to Do (The Problem)
In **EC EN 340 Lab 4 (Transmitter Board LED Characterization)**, I needed to experimentally measure a physical transmitter LED across its full forward operating range (**0 mA to 150 mA**), extract a custom **NGspice / QUCS diode macromodel (`Is`, `N`, `Rs`)**, and use that model to select current-limiting resistors (`R2`) producing **10 mA and 100 mA within 5% error** from a 5.0 V supply.

Two hardware instrumentation obstacles stood in the way on the bench:
1. **Insufficient Function Generator Current:** A bench waveform generator's 50 Ω output impedance cannot sweep 150 mA directly through an LED, and testing fixed resistors one by one failed to capture a dense continuous I–V curve.
2. **Oscilloscope Shared-Ground Probe Short:** Measuring both V<sub>LED</sub> and I<sub>LED</sub> (via a 10 Ω series resistor) simultaneously with two oscilloscope probes caused a ground-loop short when a probe reference clip was placed above ground.

## My Contribution
Working with my lab team (Libbie Allen and Devin), I contributed directly to the MOSFET current-sweep setup, oscilloscope ground-loop debugging, Python curve fitting, and 5.0 V bench verification:
1. **Constructed High-Side VP2106 PMOS Saturation Sweep:** Wired a p-channel MOSFET (**VP2106**) on the high side of a **10.0 V DC rail** driving the LED (`D1`) and a grounded **10 Ω current-sense resistor (`R1`)**, sweeping the PMOS gate with a **5.0 V to 7.5 V triangle ramp** so the MOSFET acted as a controlled current source in saturation:
   \[ I_D = \frac{1}{2} k_p (V_{GS} - V_{to})^2 \]
   from 0 mA up to **149.8 mA**.
2. **Diagnosed &amp; Fixed Shared BNC Chassis-Ground Short:** Identified why clipping Probe 2's ground lead above the 10 Ω sense resistor clamped Channel 2 near 0 V (both BNC shields share earth ground through the oscilloscope chassis), re-referenced all instrument grounds to the bottom of the 10 Ω resistor (`0V`), and extracted V<sub>LED</sub>(t) = V<sub>CH2</sub>(t) − V<sub>CH1</sub>(t) and I<sub>LED</sub>(t) = V<sub>CH1</sub>(t) / 10 Ω.
3. **Python Non-Linear Least-Squares Fit &amp; NGspice Parameter Sweep:** Filtered out negative noise-floor samples (I<sub>d</sub> ≤ 0) from our **1,999-point oscilloscope CSV (`scope_19.csv`)**, fit the Shockley + series-resistance equation:
   \[ V_d = n V_T \ln\!\left(\frac{I_d}{I_S}\right) + R_S I_d \quad (V_T = 0.026\text{ V}) \]
   using Python non-linear least squares, ran a 200-point DC parameter sweep of `R2` (1 Ω to 1 kΩ) at 5.0 V in simulation, and verified the target currents with series bench resistors and a DMM.

---

## The Result (Extracted SPICE Model & ±2.0% Hardware Verification)

### 1. Extracted Non-Ideal LED SPICE Parameters (`scope_19.csv`, 1,999 Samples)
* **Saturation Current (I<sub>S</sub>):** **`8.48 × 10⁻¹¹ A`** (84.8 pA)
* **Ideality Factor (n):** **`3.71`**
* **Parasitic Series Resistance (R<sub>S</sub>):** **`0.76 Ω`** *(essential at high drive currents, contributing 0.76 Ω × 0.15 A = 114 mV of linear Ohmic drop at 150 mA)*

### 2. Simulated vs. Measured 5.0 V Hardware Verification (Requirement: &lt; 5% Error)

| Target Operating Point (V<sub>supply</sub> = 5.0 V) | SPICE Parameter Sweep (`R2` &amp; Simulated I<sub>LED</sub>) | Physical Breadboard Resistor Combination (DMM Measured `R2`) | Measured Physical LED Current (I<sub>LED</sub>) | Current Prediction Error (%) | Verification Status (Spec &lt; ±5%) |
| :--- | :--- | :--- | :--- | :---: | :---: |
| **Low-Current Mode (10 mA)** | **10.0 mA** at R<sub>2</sub> = **320 Ω** | 270 Ω + 47 Ω in series (**317.0 Ω** measured; −0.94% ΔR) | **9.80 mA** | **−2.0%** | **PASS** (2.5× tighter than 5% spec) |
| **High-Current Mode (100 mA)** | **100.0 mA** at R<sub>2</sub> = **30 Ω** | 24 Ω + 1 Ω + lead/sense resistance (**27.48 Ω** measured; −8.4% ΔR) | **102.0 mA** | **+2.0%** | **PASS** (2.5× tighter than 5% spec) |

---

## Measured Oscilloscope Ramp, I–V Curve Fit & SPICE Sweep Visuals

### Time-Varying LED Voltage/Current (`scope_19.csv`) & Non-Linear SPICE Fit
![Lab 4 Experimental Time-Varying Sweep and Non-Linear I-V Fit](/images/plot_lab4_led_characterization.png)

### Bench Characterization Setup, High-Side VP2106 PMOS Circuit & DC Parameter Sweep
![Lab 4 Bench Setup with Power Supply, Function Generator and Oscilloscope](/images/lab4_bench_setup.png)

![High-Side VP2106 PMOS Saturation Current Source Schematic](/images/lab4_pmos_schematic.png)

![SPICE Parameter Sweep Schematic and Table for 5V LED Drive](/images/lab4_parameter_sweep_sch.png)

---

## What I Learned & Revised
* **Revising Testbench Topology &amp; Probe Grounding:** Attempting to measure the LED with fixed resistors alone could not sweep continuous current, and misplacing Probe 2's ground clip shorted our sense node to earth ground. Moving the PMOS (`VP2106`) to the high side and placing the 10 Ω sense resistor on the low side let us keep every instrument ground tied safely to `0V` while capturing 1,999 clean I–V points via differential channel subtraction.
* **Why Parasitic Series Resistance (`Rs = 0.76 Ω`) Matters at High Current:** At 10 mA, the exponential Shockley term dominates (`0.76 Ω × 10 mA = 7.6 mV`), whereas at 100–150 mA `Rs` dominates the slope (`76–114 mV` extra drop). Accounting for `Rs` alongside DMM-measured resistor tolerances (tuning from `200 + 120 = 333 Ω` to `270 + 47 = 317 Ω`, and from `3 × 10 = 33 Ω` to `24 + 1 Ω` = `27.48 Ω`) brought our SPICE-to-hardware match within ±2.0%.

## What This Artifact Demonstrates About My Engineering Ability
* **Closed-Loop Semiconductor Characterization (Hardware → Python → SPICE → Hardware):** Extracting empirical SPICE macromodels from raw oscilloscope waveforms and predicting physical circuit operating points within ±2.0%.
* **Bench Instrumentation &amp; MOSFET Fixture Engineering:** Designing high-current PMOS test fixtures and diagnosing common-ground instrumentation faults on physical lab equipment.
