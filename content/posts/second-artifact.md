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

## The Problem
The objective of this **EC EN 340** circuit was to condition the optical sensor signal for an autonomous light-following robot operating from a single battery supply (`V1 = 9 V`) and 0 V ground, with no negative voltage rail available. Static ambient room lighting creates a DC photodiode offset, while the robot tracks a modulated **1 kHz target light beacon (`I1 = 0.1 mA` peak)** across sense resistor R<sub>1</sub> = 1 kΩ (V<sub>in</sub> = 100.0 mV peak, 200.0 mV<sub>pp</sub>).

To thoroughly verify this circuit beyond idealized schematic inspection, we must establish **exact transient amplitudes and DC offsets before and after output coupling capacitor `C2`**, and audit **physical device supply and interface limits**—specifically comparing the schematic's 9.0 V battery against the **MCP6002 op-amp's 6.0 V absolute maximum supply rating** and downstream microcontroller ADC voltage clamps.

## My Contribution
I designed and simulated the single-supply AC-coupled inverting amplifier in NGspice and performed a full transient waveform and datasheet supply-limit audit:
1. **Sensor Transducer &amp; Input AC Coupling:** Converted the 0.1 mA peak (1 kHz) photodiode current (`I1`) into a **100.0 mV peak (200.0 mV<sub>pp</sub>)** voltage across R<sub>1</sub> = 1 kΩ, followed by series coupling capacitor C<sub>1</sub> = 1 µF (f<sub>L</sub> = 1 / [2π(10 MΩ)(1 µF)] = 0.016 Hz) to block steady-state ambient light.
2. **Mid-Rail Virtual Ground Biasing (+4.50 V):** Biased the op-amp's non-inverting input (`+`) at ½V<sub>CC</sub> = **+4.500 V** using a matched 100 kΩ divider (`R7 = 100 kΩ`, `R8 = 100 kΩ`).
3. **Inverting Gain (\|A<sub>v</sub>\| = 5.00 V/V) &amp; Output DC Restoration (`C2`, `R9`):** Configured R<sub>5</sub> = 50 MΩ and R<sub>4</sub> = 10 MΩ for an inverting passband gain of \|A<sub>v</sub>\| = 50 MΩ / 10 MΩ = **5.00 V/V (13.98 dB)**, and added an output high-pass network (`C2 = 1 µF`, `R9 = 1 MΩ`, f<sub>L</sub> = 0.159 Hz) to strip the +4.50 V DC offset at `out`.

---

## Verified Transient Output Amplitude, DC Offset & Device Supply Limits

### 1. Node-by-Node Transient Amplitude & Offset Verification (NGspice)

| Circuit Node | Verified DC Offset | Verified 1 kHz AC Amplitude | Total Instantaneous Voltage Swing | Headroom to Rails (0 V / 9.0 V) |
| :--- | :--- | :--- | :--- | :--- |
| **Sensor Input (`n_in` across `R1 = 1 kΩ`)** | 0.000 V (AC source) | **100.0 mV peak** (200.0 mV<sub>pp</sub>) | −0.100 V to +0.100 V | Coupled via C<sub>1</sub> to +4.50 V virtual ground |
| **Virtual Ground (`n_vg` at `R7`/`R8` midpoint)** | **+4.500 V DC** | 0.00 mV | +4.500 V steady | Exact mid-supply reference (½V<sub>CC</sub>) |
| **Op-Amp Output (Pre-`C2`: `n_opout`)** | **+4.500 V DC** | **500.0 mV peak** (1.000 V<sub>pp</sub>)<br>*(Inverting: 180° phase shift)* | **+4.000 V to +5.000 V** | **4.00 V margin** to both 0 V and 9 V rails (Zero clipping) |
| **Final Output (Post-`C2`: `out` across `R9`)** | **0.000 V DC** | **500.0 mV peak** (1.000 V<sub>pp</sub>) | **−0.500 V to +0.500 V** | Centered at 0.00 V for bipolar zero-crossing detection |

### 2. Critical Device Supply & Downstream Interface Limit Audit
While an ideal SPICE op-amp macromodel operates cleanly at V<sub>1</sub> = 9.0 V, deploying this circuit onto physical **EC EN 340** hardware requires reconciling three real-world device limits:
1. **Op-Amp Maximum Supply Rating (9.0 V Schematic vs. MCP6002 6.0 V Limit):**
   * High-voltage single-supply op-amps such as an **LM358** (32 V max) or **TL072** (36 V max) operate safely on a 9.0 V battery (`V1 = 9V`) with a +4.50 V virtual ground.
   * However, the **Microchip MCP6002** used in our EC EN 340 lab kit has an **absolute maximum supply rating of V<sub>DD,max</sub> = 6.0 V** (1.8 V – 5.5 V recommended). Powering an MCP6002 directly from 9.0 V will destroy the IC. For physical MCP6002 hardware, the battery must feed a **5.0 V or 3.3 V regulator** (at 5.0 V, the `R7`/`R8` virtual ground shifts to **+2.50 V** and the ±0.50 V output spans **+2.00 V to +3.00 V**, retaining 2.0 V of unclipped margin to each rail; at 3.3 V, it spans **+1.15 V to +2.15 V**).
2. **Downstream Microcontroller ADC Input Clamp Limits (−0.50 V Negative Swing):**
   * Because `R9 = 1 MΩ` returns to 0 V ground, the post-`C2` node `out` swings down to **−0.500 V**, which violates the **−0.3 V lower ESD diode limit** of a unipolar (0–3.3 V or 0–5 V) microcontroller ADC. To drive a unipolar ADC safely without clipping negative half-cycles, either sample the pre-`C2` mid-rail signal directly or tie the bottom of `R9` to a +1.65 V virtual reference instead of 0 V.
3. **Practical Breadboard Impedance Scaling (50 MΩ / 10 MΩ → 50 kΩ / 10 kΩ):**
   * On a physical breadboard, 2 pF of stray strip capacitance in parallel with `R5 = 50 MΩ` creates an unintended low-pass pole at f<sub>c</sub> = 1 / [2π(50 MΩ)(2 pF)] ≈ 1.59 kHz that attenuates the 1 kHz beacon. Scaling `R5 / R4` to **50 kΩ / 10 kΩ** preserves the exact \|A<sub>v</sub>\| = 5.00 V/V gain while pushing parasitic poles above 1.5 MHz.

## Verified NGspice Transient Waveforms & Supply Limit Audit Plot
![Single-Supply Robot Filter Transient Waveforms and Supply Limit Verification](/images/plot_artifact3_robot_transient.png)

## What This Artifact Demonstrates
* **Quantitative Single-Supply Waveform Verification:** Establishing exact pre- and post-coupling transient offsets and amplitudes (+4.50 V ± 0.50 V → 0.00 V ± 0.50 V).
* **Datasheet &amp; System Interface Auditing:** Catching supply-voltage overstress (9.0 V vs. MCP6002 6.0 V max), negative ADC input clamping (−0.50 V vs. −0.3 V), and megohm breadboard parasitics before hardware assembly.

---

## Evidence of Revision & Design Journey Note
* **Evidence of Revision:** Added the output coupling restoration stage (`C2`, `R9`) during initial lab iteration, and—in direct response to TA portfolio feedback—added the 2-panel NGspice transient waveform verification, node-by-node amplitude/offset table, and datasheet supply-limit reconciliation (9.0 V schematic source vs. MCP6002 6.0 V max rating and unipolar ADC input bounds).
* **Start of Semester vs. Now:** At the beginning of the semester, if a SPICE op-amp symbol worked at 9 V, I assumed the physical chip would too. After building real MCP6002 and CAT4104 hardware in Labs 3 and 4, I now instinctively cross-check simulation rails, virtual-ground offsets, and ADC input swings against IC datasheets.

## Circuit Schematic
![Single-Supply Light Following Robot Filter Schematic](/images/NGspice_project_2.png)
