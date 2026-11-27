# Monolithic CFET: TCAD Calibration Against Published imec Data, and BSIM-CMG Extraction

**A 3D Sentaurus model of imec's 48 nm-pitch monolithic CFET matches both measured saturation transfer curves within 0.13 decade log-RMS. BSIM-CMG cards extracted from it reproduce the TCAD I-V and C-V within 3% RMS, and in circuit simulation the choice of which tier supplies the leakage sets a 2,099× span in neuron firing threshold at 0.4 V.**

> **Publication status: under review.** A manuscript reporting this work by **Tushar Dudeja and Nawaz Shafi** (Department of Micro and Nanoelectronics, Vellore Institute of Technology) has been submitted to the **IEEE Electron Devices Technology and Manufacturing Conference (EDTM) 2027** and is under review. This repository summarizes the device calibration and compact-model extraction. Simulation decks, model cards, raw data and the paper's figures are **not released** until review is complete (see [What is not released](#what-is-not-released-and-why)).

---

## 1. Motivation

A complementary FET (CFET) stacks the nFET directly on top of the pFET, so a single footprint holds two transistors that differ in tier, carrier type, contact path and threshold voltage. To design circuits that use this asymmetry, the device model must be anchored to real silicon, and the circuit simulator needs a compact model that preserves the asymmetry, especially in off-state leakage, where small V<sub>T</sub> differences become orders of magnitude in current.

This project builds that chain: **published measurements → calibrated 3D TCAD → BSIM-CMG compact model → circuit simulation.**

## 2. Reference device

The TCAD model reproduces the monolithic CFET reported by imec (Mertens *et al.*, *Symposium on VLSI Technology*, 2023).

| Parameter | Value |
|---|---|
| Contacted poly pitch | 48 nm |
| Stack | Top nFET over bottom pFET, one nanosheet per tier |
| Nanosheet | Width 23 nm, thickness 6.5 nm |
| Gate length | 25 nm |
| EOT | 1.03 nm |
| Isolation | Middle dielectric isolation between tiers; 8 nm SiO<sub>2</sub> bottom dielectric isolation |
| Source/drain doping | 3 × 10<sup>20</sup> cm<sup>−3</sup> (n), 8 × 10<sup>19</sup> cm<sup>−3</sup> (p) |
| Channel doping | 1 × 10<sup>16</sup> cm<sup>−3</sup> |
| Temperature | 300 K |

## 3. Method

### 3.1 TCAD calibration

The 3D structure was built and simulated in **Synopsys Sentaurus**. Following standard practice, the calibration fits as few parameters as possible and predicts the rest:

| Calibrated (fitted to imec data) | Predicted (not fitted) |
|---|---|
| Gate work function of each tier, which sets V<sub>T</sub> | Subthreshold swing |
| Specific contact resistivity per carrier type (7.62 × 10<sup>−9</sup> Ω·cm<sup>2</sup> n, 3.52 × 10<sup>−8</sup> Ω·cm<sup>2</sup> p), fitted to imec's linear on-resistance | DIBL |
| | Subthreshold shape and saturation current |

The targets were imec's measured transfer curves in the linear (V<sub>DS</sub> = 0.05 V) and saturation (V<sub>DS</sub> = 0.7 V) regimes. Threshold voltage is read at a constant current of 10<sup>−7</sup> A/µm, and the subthreshold swing is taken over 10<sup>−9</sup> to 10<sup>−7</sup> A/µm.

### 3.2 Compact-model extraction

BSIM-CMG (level 72, GEOMOD 5) cards were extracted from the simulated TCAD I-V and C-V curves using a TCAD-to-SPICE flow, with contact resistances fixed from the TCAD solution. Additional multi-V<sub>T</sub> cards were extracted from work-function-shifted TCAD devices. The cards were then used in HSPICE.

## 4. Results

### 4.1 TCAD vs imec measurement

| Curve | V<sub>T</sub>, TCAD / imec | ΔV<sub>T</sub> | SS, TCAD / imec (mV/dec) | log-RMS error |
|---|---|---|---|---|
| **Top nFET, saturation** | +0.258 / +0.256 V | +2.6 mV | 65.6 / 69.6 | **0.11 dec** |
| **Bottom pFET, saturation** | −0.044 / −0.033 V | −11.1 mV | 65.9 / 70.7 | **0.13 dec** |
| Top nFET, linear | +0.275 / +0.280 V | −4.6 mV | 65.4 / — | 0.19 dec |
| Bottom pFET, linear | −0.059 / −0.085 V | +25.8 mV | 66.4 / — | 0.36 dec |

Additional device figures:

| Quantity | Top nFET | Bottom pFET |
|---|---|---|
| Linear on-resistance | 0.849 kΩ·µm | 3.893 kΩ·µm |
| p/n on-resistance ratio | **4.58×** (imec: 4.6×) | |
| DIBL | 25.8 mV/V | 22.9 mV/V |
| Off-current at 0.7 V | 0.63 pA | 1.24 nA |

Both tiers meet imec's off-current criterion of 2 nA per device.

### 4.2 Compact model vs TCAD

| RMS error vs TCAD | I<sub>D</sub>-V<sub>G</sub>, 0.05 V | I<sub>D</sub>-V<sub>G</sub>, 0.7 V | I<sub>D</sub>-V<sub>D</sub> | C<sub>gg</sub> | Leakage at V<sub>GS</sub> = 0 |
|---|---|---|---|---|---|
| nFET | 2.74% | 1.43% | 2.41% | 0.23% | 1.83% |
| pFET | 1.45% | 1.09% | 0.95% | 1.63% | 2.28% |

- The p/n leakage ratio at V<sub>DS</sub> = 0.1 V is **2,263× in the compact model and 2,267× in TCAD**, so the property the circuit relies on survives the extraction.
- The multi-V<sub>T</sub> cards match their work-function-shifted TCAD devices to within 0.2-0.4 mV in V<sub>T</sub>, at ≤ 2.9% RMS.

### 4.3 Circuit consequence: the tier sets the timescale

In a bias-free spiking-neuron cell built from these CFET models, a single transistor both leaks the membrane node and resets it, so at rest its off-current *is* the leak. Choosing which tier supplies that transistor changes the current needed to make the neuron fire (the rheobase):

| At V<sub>DD</sub> = 0.4 V | Bottom pFET as leak | Top nFET as leak | Span |
|---|---|---|---|
| Rheobase | 0.858 nA | 0.409 pA | **2,099×** |

The span follows **10<sup>(ΔV<sub>T</sub>/SS)</sup>**, where ΔV<sub>T</sub> is the threshold difference between the two leak devices. Shifting one device's V<sub>T</sub> moves log(span) at 65 mV/decade, equal to the TCAD subthreshold swing. The span changes by less than ±0.6% over a ±12.5% supply variation.

## 5. Limitations

- The TCAD subthreshold swing is 4-5 mV/dec steeper than measured, because interface traps are not modeled. Leakage ratios are therefore optimistic: imec's measured pair gives 980× at 0.7 V versus 1,979× in TCAD, though both are of order 10<sup>3</sup>.
- DIBL is lower than measured, band-to-band tunneling is not modeled, and the on-current at maximum gate voltage is 21-38% below measurement.
- The calibration uses published data digitized from the reference paper, not raw measurement files.
- The compact-model cards are for 300 K only.
- Circuit results are simulated and are not measured silicon.

## What is not released, and why

The Sentaurus decks, meshes, BSIM-CMG model cards, circuit netlists, raw data and the paper's figures are not published while the manuscript is under review. The input files also depend on licensed Synopsys TCAD tools and material libraries. The methods, parameters and results above are enough to understand and assess the work. Further detail is available on request.

## Reference

Mertens *et al.* (imec), monolithic CFET at 48 nm contacted poly pitch, *Symposium on VLSI Technology and Circuits*, 2023.

## Authors

**Tushar Dudeja** (corresponding) and **Nawaz Shafi**, Department of Micro and Nanoelectronics, Vellore Institute of Technology, Vellore, India
[LinkedIn](https://linkedin.com/in/tushardudeja) · [GitHub](https://github.com/thetushardudeja1)

© 2026 Tushar Dudeja and Nawaz Shafi. All rights reserved. The manuscript is under review; reuse requires the authors' permission.
