# CFET Tier Engineering for Ultra-Wide Rheobase Separation in Spiking Neurons

**In a complementary FET (CFET), choosing which tier supplies a neuron's leakage current sets its firing threshold. IMEC-calibrated TCAD and BSIM-CMG simulations predict a 2,099× rheobase separation at 0.4 V between fast and slow six-stack neurons. The choice is made in layout, with no leak-bias generator.**

> **Publication status: under review.** A manuscript reporting this work by **Tushar Dudeja and Nawaz Shafi** (Department of Micro and Nanoelectronics, Vellore Institute of Technology) has been submitted to the **IEEE Electron Devices Technology and Manufacturing Conference (EDTM) 2027**.
>
> This work has been submitted to the IEEE for possible publication. Copyright may be transferred without notice, after which this version may no longer be accessible. The figures and summary results here are posted by the authors. Simulation decks, model cards and netlists are **not released** (see [What is not released](#what-is-not-released-and-why)).
>
> **Please note.** The text on this page is a summary written for this repository, not the manuscript text. The figures and results are the authors' own and are shown here for information. Do not copy, adapt or redistribute any part of this page without the authors' written permission.

<p align="center"><img src="figures/fig_structure.png" width="560" alt="IMEC-type monolithic CFET"></p>
<p align="center"><em>Figure 1. The simulated CFET, shaded by doping. The higher-threshold top nFET gives a slow leak and the lower-threshold bottom pFET a fast one.</em></p>

---

## 1. Motivation

Brain-inspired computing hardware relies on some neurons reacting in nanoseconds and others integrating over microseconds. Today that spread is usually created with extra bias circuits and per-neuron tuning, which costs area, power and design effort.

A CFET stacks an nFET directly over a pFET. In the imec device the two tiers differ in threshold voltage by 215 mV, and with a subthreshold swing near 66 mV/dec that becomes a roughly 10<sup>3</sup>× difference in off-state leakage. **This project asks whether that built-in asymmetry can set neuron timescales directly**, so that "fast" or "slow" becomes a layout choice rather than a bias signal.

## 2. Device-to-neuron flow

<p align="center"><img src="figures/fig_flow.png" width="680" alt="Device-to-neuron methodology"></p>
<p align="center"><em>Figure 2. How the study is built: measurements anchor TCAD, TCAD curves train the BSIM-CMG models, and HSPICE runs the neuron. The insets show the 2,267× tier leakage gap carrying through to a 2,099× gap in firing threshold.</em></p>

### 2.1 TCAD calibrated to imec measurements

The 3D Synopsys Sentaurus model reproduces the monolithic CFET reported by imec at 48 nm contacted poly pitch (Mertens *et al.*, VLSI 2023): one nanosheet per tier, width 23 nm, thickness 6.5 nm, gate length 25 nm, EOT 1.03 nm.

The geometry follows the reported device. Only **gate work function** (which sets V<sub>T</sub>) and **contact resistivity** (fitted to the linear on-resistance) are calibrated per tier. Subthreshold swing, DIBL and the saturation curves are predictions.

<p align="center"><img src="figures/fig_imec.png" width="400" alt="TCAD vs imec measurement"> <img src="figures/fig_temp.png" width="400" alt="Leakage ratio vs temperature"></p>
<p align="center"><em>Figure 3. Left: simulated (lines) and measured (markers) transfer curves for both tiers. Right: how the p/n leakage ratio changes between 233 K and 398 K.</em></p>

| Calibration result | Value |
|---|---|
| Saturation transfer curves vs imec (both tiers) | within **0.13 decade** log-RMS at \|V<sub>DS</sub>\| = 0.7 V |
| Threshold error, saturation | +2.6 mV (nFET), −11.1 mV (pFET) |
| p/n linear on-resistance ratio | **4.58×** (imec: 4.6×) |

### 2.2 BSIM-CMG compact model

BSIM-CMG models, with contact resistances fixed from TCAD, reproduce I<sub>D</sub>-V<sub>G</sub>, I<sub>D</sub>-V<sub>D</sub> and C<sub>gg</sub> of both tiers within **3% RMS** over the fitted range (Synopsys TCAD-to-SPICE flow). Most importantly, the model keeps the leakage asymmetry that the circuit relies on: **2,263× in BSIM-CMG versus 2,267× in TCAD** at neuron rest bias.

## 3. The tier-selected neuron

<p align="center"><img src="figures/fig_cell.png" width="560" alt="Six-stack LIF cell"></p>
<p align="center"><em>Figure 4. The neuron cell, built from six CFET stacks. A chain of inverters detects the threshold, and one transistor handles both leakage and reset; the tier it comes from decides whether the neuron is fast or slow.</em></p>

At rest the leak/reset transistor sits at V<sub>GS</sub> = 0, so **its off-current is the leak**. Using the bottom pFET (leaking to V<sub>DD</sub>) gives a fast neuron; using the top nFET (leaking to ground) gives a slow one. Both use the same cell, the same footprint and no bias generator.

Shifting the detector pFETs' work function by −0.15 eV (a multi-V<sub>T</sub> option) lowers standby power **185×** (0.81 nW to 4.36 pW) at 0.4 V. Without any refit, the shifted cards agree with freshly simulated TCAD devices to within 0.4 mV.

## 4. Results

### 4.1 Rheobase separation

<p align="center"><img src="figures/fig_fi.png" width="680" alt="Firing rate vs input current"></p>
<p align="center"><em>Figure 5. Firing rate vs input current at 0.4 V and 300 K. The slow (top-nFET leak) and fast (bottom-pFET leak) neurons need 0.409 pA and 0.858 nA to fire: a 2,099× rheobase span.</em></p>

| At 0.4 V, 300 K | Fast (bottom-pFET leak) | Slow (top-nFET leak) |
|---|---|---|
| Rheobase (minimum current to fire) | 0.858 nA | 0.409 pA |
| Characteristic time τ = CΔV/I | 17.5 ns | 51 µs |
| Firing-rate range | 8.3 MHz to 1.41 GHz | 4.4 kHz to 34 MHz |
| **Rheobase span** | **2,099×** | |

### 4.2 A device-level design law

<p align="center"><img src="figures/fig_law.png" width="420" alt="Rheobase span vs threshold shift"></p>
<p align="center"><em>Figure 6. How the span shrinks as the leak device's threshold is shifted; the dotted line is the threshold gap between the two tiers.</em></p>

The span falls one decade per 65 mV of threshold shift, matching the 65.6 mV/dec subthreshold swing, and reaches 1× at −213 mV, close to the 215 mV tier gap. In other words, a simple device-level rule predicts the circuit result:

<p align="center"><b>span ≈ 10<sup>ΔV<sub>T</sub> / SS</sup></b></p>

The span is supply-insensitive (±0.6% over V<sub>DD</sub> = 0.35-0.45 V). Added membrane capacitance slows both neurons alike and leaves the span unchanged. Between −40 °C and 125 °C, the TCAD leakage ratio drops from about 25,000× to 274× but stays above the 35× timescale ratio used by long short-term memory spiking networks.

### 4.3 Robustness to variability

<p align="center"><img src="figures/fig_mc.png" width="420" alt="Monte Carlo rheobase span"></p>
<p align="center"><em>Figure 7. Spread of the rheobase span over 200 neuron cells, with random threshold variation applied to every transistor.</em></p>

- Median span: **2,328×**.
- **197 of 200** cells keep more than 100× separation, and 90% exceed 400×.
- With shot noise, the inter-spike-interval variation falls from 4.8% (fast) and 7.5% (slow) at 1.5× rheobase to 1.2% and 1.8% at 10× rheobase.

### 4.4 Spike-frequency adaptation

<p align="center"><img src="figures/fig_adapt.png" width="420" alt="Adaptation across 200 cells"></p>
<p align="center"><em>Figure 8. Adaptation behavior of 200 cells under the two adaptation schemes.</em></p>

A capacitor-defined adaptation scheme stores the adaptation state as a voltage on an 800 aF node, with top-nFET leakage controlling recovery between spikes.

| Across 200 cells | Current-mode adaptation | Capacitor-defined adaptation |
|---|---|---|
| Cells that keep firing | 71-79% (21-29% silenced) | **100%** |
| Spread of adaptation strength | 0.64 decade | **0.058 decade** (11× tighter) |

## 5. Limitations

- All results are simulated. The device is calibrated to published measurements, but the neurons are not measured silicon.
- The TCAD subthreshold swing is 4-5 mV/dec steeper than measured (no interface traps), so leakage ratios are optimistic: imec's measured pair gives about 980× at 0.7 V versus 1,979× in TCAD, both of order 10<sup>3</sup>.
- The input is an ideal current source; a synapse transistor and its noise are not modeled.
- The adaptation capacitors are ideal, though their MOS-capacitor equivalents are counted in the area and energy estimates.
- Using a single transistor from a stack requires its partner to be left unbuilt, and the area figure is a ground-rule estimate, not a laid-out cell.
- The compact-model cards are for 300 K. Temperature results are TCAD device results.

## What is not released, and why

The Sentaurus decks, meshes, BSIM-CMG model cards, HSPICE netlists and raw data are not published while the manuscript is under review. The TCAD inputs also depend on licensed Synopsys tools and material libraries. Figures and results are posted by the authors; further detail is available on request.

## Reference

Mertens *et al.* (imec), monolithic CFET at 48 nm contacted poly pitch, *Symposium on VLSI Technology and Circuits*, 2023.

## Authors

**Tushar Dudeja** (corresponding) and **Nawaz Shafi**, Department of Micro and Nanoelectronics, Vellore Institute of Technology, Vellore, India
[LinkedIn](https://linkedin.com/in/tushardudeja) · [GitHub](https://github.com/thetushardudeja1)

© 2026 Tushar Dudeja and Nawaz Shafi. All rights reserved. The manuscript is under review; reuse requires the authors' permission.
