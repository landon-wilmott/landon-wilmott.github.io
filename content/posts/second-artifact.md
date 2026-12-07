---
title: "Artifact 5: Single-Supply Light-Following Robot Filter — Amplitude, Offset & Supply Limit Audit"
date: 2026-10-08
draft: false
author: "Landon Wilmott"
image: "/images/plot_artifact3_robot_transient.png"
description: "Verifying transient output amplitude (±0.50V), virtual-ground DC offset (+4.50V pre-C2 / 0.00V post-C2), and device supply limits (9V battery vs. MCP6002 6.0V max rating and unipolar ADC input clamps) for an autonomous light-following robot."
tags:
  - "EC EN 340"
  - "Single-Supply Op-Amp"
  - "Light-Following Robot"
  - "Hardware Limits Audit"
toc: true
mathjax: true
weight: 5
---

## What I Was Trying to Do (The Problem)
The objective of this **EC EN 340** design exercise was to condition an optical beacon sensor for an autonomous light-following robot powered by a single battery rail (`V1 = 9 V`) and 0 V ground, with no negative supply available. Steady-state room lighting produces a large DC photodiode offset, while the robot must amplify a modulated **1 kHz optical beacon (`I1 = 0.1 mA` peak)** across sense resistor R<sub>1</sub> = 1 kΩ (V<sub>in</sub> = 100.0 mV peak, 200.0 mV<sub>pp</sub>) without clipping negative half-cycles against 0 V ground.

Beyond ideal SPICE simulation, complete circuit verification requires proving **exact transient amplitudes and DC offsets before and after output coupling capacitor `C2`**, and auditing **physical IC supply and ADC input limits**—comparing the schematic's 9.0 V battery against the **MCP6002 op-amp's 6.0 V absolute maximum supply rating** and unipolar microcontroller ADC clamps.

## My Contribution
I designed and simulated the single-supply AC-coupled inverting amplifier in NGspice and performed a complete transient waveform and datasheet hardware-limit audit:
1. **Sensor Transducer &amp; Input AC Coupling:** Converted the 0.1 mA peak (1 kHz) photodiode current (`I1`) into a **100.0 mV peak (200.0 mV<sub>pp</sub>)** voltage across R<sub>1</sub> = 1 kΩ, followed by series blocking capacitor C<sub>1</sub> = 1 µF (f<sub>L</sub> = 1 / [2π(10 MΩ)(1 µF)] = 0.016 Hz) to reject ambient DC room lighting.
2. **Mid-Rail Virtual Ground Biasing (+4.50 V):** Biased the op-amp's non-inverting input (`+`) at ½V<sub>CC</sub> = **+4.500 V** via a matched 100 kΩ voltage divider (`R7 = 100 kΩ`, `R8 = 100 kΩ`).
3. **Inverting Gain (\|A<sub>v</sub>\| = 5.00 V/V), DC Restoration &amp; Datasheet Audit:** Set R<sub>5</sub> = 50 MΩ and R<sub>4</sub> = 10 MΩ for \|A<sub>v</sub>\| = **5.00 V/V (13.98 dB)**, added output AC restoration (`C2 = 1 µF`, `R9 = 1 MΩ`, f<sub>L</sub> = 0.159 Hz) to center `out` at 0.00 V, and audited supply, ADC, and parasitic constraints for physical hardware implementation.

---

## The Result (Verified Transient Amplitude, DC Offset & Device Supply Limits)

### 1. Node-by-Node Transient Amplitude & Offset Verification (NGspice)

| Circuit Node | Verified DC Offset | Verified 1 kHz AC Amplitude | Total Instantaneous Voltage Swing | Headroom to Rails (0 V / 9.0 V) |
| :--- | :--- | :--- | :--- | :--- |
| **Sensor Input (`n_in` across `R1 = 1 kΩ`)** | 0.000 V (AC source) | **100.0 mV peak** (200.0 mV<sub>pp</sub>) | −0.100 V to +0.100 V | Coupled via C<sub>1</sub> to +4.50 V virtual ground |
| **Virtual Ground (`n_vg` at `R7`/`R8` midpoint)** | **+4.500 V DC** | 0.00 mV | +4.500 V steady | Exact mid-supply reference (½V<sub>CC</sub>) |
| **Op-Amp Output (Pre-`C2`: `n_opout`)** | **+4.500 V DC** | **500.0 mV peak** (1.000 V<sub>pp</sub>)<br>*(Inverting: 180° phase shift)* | **+4.000 V to +5.000 V** | **4.00 V margin** to both 0 V and 9 V rails (Zero clipping) |
| **Final Output (Post-`C2`: `out` across `R9`)** | **0.000 V DC** | **500.0 mV peak** (1.000 V<sub>pp</sub>) | **−0.500 V to +0.500 V** | Centered at 0.00 V for bipolar zero-crossing detection |

### 2. Critical Device Supply & Downstream Interface Limit Audit
1. **Op-Amp Maximum Supply Rating (9.0 V Schematic vs. MCP6002 6.0 V Limit):**
   * High-voltage single-supply op-amps like an **LM358** (32 V max) or **TL072** (36 V max) tolerate a 9.0 V battery (`V1 = 9V`) directly.
   * However, the **Microchip MCP6002** in our EC EN 340 lab kit has an **absolute maximum supply rating of V<sub>DD,max</sub> = 6.0 V** (1.8 V – 5.5 V operating range) and would be permanently damaged by 9.0 V. On physical MCP6002 hardware, the 9 V battery must feed a **5.0 V or 3.3 V regulator**—at 5.0 V, the `R7`/`R8` midpoint sits at **+2.50 V** and the ±0.50 V output swings cleanly from **+2.00 V to +3.00 V** (2.0 V rail margin); at 3.3 V, it swings from **+1.15 V to +2.15 V**.
2. **Downstream Microcontroller ADC Clamp Limits (−0.50 V Negative Swing):**
   * Because `R9 = 1 MΩ` returns to 0 V ground, the post-`C2` output swings down to **−0.500 V**, exceeding the **−0.3 V lower ESD protection-diode limit** of a unipolar (0–3.3 V or 0–5 V) microcontroller ADC. Driving a unipolar ADC safely requires either sampling the pre-`C2` mid-rail node or returning `R9` to a +1.65 V virtual reference instead of 0 V.
3. **Practical Breadboard Impedance Scaling (50 MΩ / 10 MΩ → 50 kΩ / 10 kΩ):**
   * Just 2 pF of stray breadboard capacitance across `R5 = 50 MΩ` creates an unintended low-pass pole at f<sub>c</sub> ≈ 1.59 kHz. Scaling `R5 / R4` to **50 kΩ / 10 kΩ** preserves the exact 5.00 V/V gain while pushing parasitic poles above 1.5 MHz.

### Verified NGspice Transient Waveforms & Supply Limit Audit Plot
![Single-Supply Robot Filter Transient Waveforms and Supply Limit Verification](/images/plot_artifact3_robot_transient.png)

---

## What I Learned & Revised
* **Adding Output DC Restoration &amp; Auditing Real IC Limits (TA Feedback Revision):** In my initial circuit draft, omitting `C2` and `R9` left the output riding on +4.50 V DC; adding the output high-pass network restored a clean 0.00 V center. More importantly, responding to TA portfolio feedback taught me never to treat a SPICE op-amp symbol as voltage-agnostic: checking transient waveforms alongside the MCP6002 datasheet immediately exposed both the 6.0 V supply limit and the −0.50 V unipolar ADC clamp constraint.

## What This Artifact Demonstrates About My Engineering Ability
* **Single-Supply Analog Conditioning:** Designing ½V<sub>CC</sub> virtual-ground biasing and dual AC-coupling networks with verified transient swing and headroom.
* **Hardware Protection &amp; Datasheet Auditing:** Identifying overvoltage (9.0 V vs. 6.0 V max), negative ADC input clamping, and megohm parasitic capacitance hazards before powering physical hardware.

---

## Circuit Schematic
![Single-Supply Light Following Robot Filter Schematic](/images/NGspice_project_2.png)
