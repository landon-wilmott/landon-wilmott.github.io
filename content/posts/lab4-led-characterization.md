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

## The Problem
In **EC EN 340 Lab 4 (Transmitter Board LED Characterization)**, we needed to build an accurate **NGspice / QUCS diode macromodel (`Is`, `N`, `Rs`)** for a physical transmitter LED across its full high-current operating range (**0 mA to 150 mA**) and use that model to select current-limiting resistors (`R2`) that deliver **10 mA and 100 mA within 5% error** from a 5.0 V supply.

Two immediate hardware challenges arose on the bench:
1. **Insufficient Function Generator Drive Current:** A standard bench waveform generator cannot source 150 mA directly without internal 50 Ω output droop, and testing with fixed series resistors alone prevented sweeping a dense continuous I–V curve.
2. **Oscilloscope Shared-Ground Probe Short:** Because an oscilloscope measures voltage rather than current, we needed two simultaneous voltage measurements to obtain both V<sub>LED</sub> and I<sub>LED</sub> across a 10 Ω sense resistor—where misplacing a probe ground clip immediately shorts the circuit through the chassis ground.

## My Contribution
Collaborating with my lab team (Libbie Allen and Devin), I helped construct the high-current MOSFET sweep testbench, debug our oscilloscope grounding topology, fit the non-linear diode model in Python, and validate the predicted resistor values on physical hardware:
1. **High-Side VP2106 PMOS Saturation Current Source:** Placed a p-channel MOSFET (**VP2106**) on the high side powered by a **10.0 V DC supply**, with the LED (`D1`) in series with a **10 Ω current-sense resistor (`R1`)** tied directly to system ground (`0V`). Driving the PMOS gate with a **5.0 V to 7.5 V triangle ramp** swept the PMOS smoothly through saturation:
   \[ I_D = \frac{1}{2} k_p (V_{GS} - V_{to})^2 \]
   from 0 mA up to **149.8 mA** using only two ground-referenced oscilloscope channels.
2. **Oscilloscope Common-Ground Debugging:** In our initial hookup, attaching Probe 2's ground clip between the LED and sense resistor shorted that node to Probe 1's chassis ground, clamping Channel 2 near 0 V. Recognizing that **all oscilloscope BNC shields share earth ground**, we tied all instrument grounds together at the bottom of the 10 Ω resistor and computed V<sub>LED</sub>(t) = V<sub>CH2</sub>(t) − V<sub>CH1</sub>(t) and I<sub>LED</sub>(t) = V<sub>CH1</sub>(t) / 10 Ω.
3. **Python Non-Linear Least-Squares Fit &amp; NGspice Parameter Sweep:** Cleaned negative noise-floor samples (I<sub>d</sub> ≤ 0) from our **1,999-point oscilloscope capture (`scope_19.csv`)**, fit the non-ideal Shockley + series-resistance diode equation:
   \[ V_d = n V_T \ln\!\left(\frac{I_d}{I_S}\right) + R_S I_d \quad (V_T = 0.026\text{ V}) \]
   via Python non-linear least squares, and ran a 200-point DC parameter sweep of `R2` (1 Ω to 1 kΩ) at V<sub>2</sub> = 5.0 V in simulation before measuring the physical circuit.

---

## The Result (Extracted SPICE Model & ±2.0% Hardware Verification)

### 1. Extracted Non-Ideal LED SPICE Parameters (`scope_19.csv`, 1,999 Samples)
* **Saturation Current (I<sub>S</sub>):** **`8.48 × 10⁻¹¹ A`** (84.8 pA)
* **Ideality Factor (n):** **`3.71`**
* **Parasitic Series Resistance (R<sub>S</sub>):** **`0.76 Ω`** *(critical above 30 mA, contributing 0.76 Ω × 0.15 A = 114 mV of Ohmic voltage drop at 150 mA!)*

### 2. Simulated vs. Measured 5.0 V Hardware Verification (Requirement: &lt; 5% Error)

| Target Operating Point (V<sub>supply</sub> = 5.0 V) | SPICE Parameter Sweep (`R2` &amp; Simulated I<sub>LED</sub>) | Physical Breadboard Resistor Combination (DMM Measured `R2`) | Measured Physical LED Current (I<sub>LED</sub>) | Current Prediction Error (%) | Status (Spec &lt; ±5%) |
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

## What This Artifact Demonstrates
* **Empirical Device Modeling (Hardware → Python → SPICE → Hardware):** Closing the loop between physical oscilloscope data acquisition, non-linear curve fitting (I<sub>S</sub>, n, R<sub>S</sub>), SPICE parameter sweeps, and bench validation within ±2.0%.
* **High-Current Analog Testbench Design:** Using a high-side PMOS (`VP2106`) in saturation so a low-current waveform generator can sweep 150 mA through a grounded sense resistor with only two single-ended scope probes.
* **Instrumentation Ground-Loop Diagnostics:** Diagnosing and resolving shared chassis-ground probe shorts on bench oscilloscopes.

## Evidence of Revision & Design Journey Note
* **Evidence of Revision:** On the bench, we first attempted to characterize the LED using discrete resistors alone (which could not sweep continuous current) and encountered a shared-ground probe short that zeroed Channel 2; revising to the high-side VP2106 PMOS ramp with common-ground differential math (V<sub>CH2</sub> − V<sub>CH1</sub>) produced a clean 1,999-point 0–150 mA curve. Similarly, during the 5 V verification, our initial resistor combinations (200 Ω + 120 Ω = 333 Ω and 3 × 10 Ω = 33 Ω) under-drove the target currents, so we iteratively tuned to 270 Ω + 47 Ω (317 Ω → 9.8 mA) and 24 Ω + 1 Ω (27.48 Ω → 102 mA).
* **Start of Semester vs. Now:** At the start of the semester, I used default textbook diode drops (0.7 V) and had never considered oscilloscope probe ground loops or diode series resistance (R<sub>S</sub>). I can now design MOSFET current-sweep fixtures, extract custom SPICE semiconductor models in Python, and predict real hardware currents within 2%.
