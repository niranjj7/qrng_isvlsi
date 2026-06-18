# Design and Hamiltonian Modeling of a 4-Qubit Flip-Chip Transmon-Based Quantum Random Number Generator

> A **white-box** architecture for a custom 4-qubit superconducting flip-chip Quantum Random Number Generator (QRNG), with a complete hardware-to-entropy design flow: full-wave electromagnetic simulation, Energy Participation Ratio (EPR) Hamiltonian extraction, coherent control-pulse design, dispersive readout, and NIST SP 800-22 statistical validation.

This repository documents the design and simulation study of the QRNG chip carried out in **Keysight ADS** and analyzed using the **QuantumPro** electromagnetic / EPR workflow. It accompanies the ISVLSI paper and presents the simulation artifacts and extracted device parameters.

---

## Table of Contents

- [Overview](#overview)
- [Why a White-Box QRNG?](#why-a-white-box-qrng)
- [Physical Chip Design](#physical-chip-design)
- [Electromagnetic Simulation & EPR Analysis](#electromagnetic-simulation--epr-analysis)
- [Extracted Device Parameters](#extracted-device-parameters)
- [Time-Domain Characterization](#time-domain-characterization)
- [Entropy Extraction & Post-Processing](#entropy-extraction--post-processing)
- [Statistical Validation (NIST SP 800-22)](#statistical-validation-nist-sp-800-22)
- [Repository Structure](#repository-structure)
- [Tools Used](#tools-used)
- [Contributors](#contributors)
- [Citation](#citation)

---

## Overview

Quantum Random Number Generators (QRNGs) exploit the intrinsic probabilistic nature of quantum mechanics to produce genuine, non-deterministic randomness for cryptography and high-performance computing. Unlike cloud-based **black-box** QRNGs that hide the physical entropy source, this work proposes a fully transparent design in which the physical layer of the quantum processor is explicitly modeled, giving a direct and verifiable relationship between device geometry and randomness production.

**Key contributions:**

- A physical model of a custom 4-qubit Transmon array with explicit analysis of dielectric loss, charge noise, coherence optimization, and crosstalk — rather than relying on a hidden backend.
- A scalable 4-qubit Transmon array with inductive coupling, integrated using indium bump bonding with a precise **8 µm** vacuum gap.
- An end-to-end, hardware-to-entropy validation flow: full-wave EM simulation → EPR Hamiltonian characterization → coherent control-pulse design → dispersive readout → statistical verification.
- NIST SP 800-22 validation with all primary tests passed and a randomness **health score of 99.87 %**.

---

## Why a White-Box QRNG?

| Aspect | Black-box (cloud) QRNG | White-box QRNG (this work) |
|---|---|---|
| Entropy source | Hidden in cloud backend | Explicitly modeled physical layer |
| Auditability | Low — opaque noise channels | High — geometry-to-entropy traceable |
| Calibration | Frequent, device-specific | Designed-in via EM/EPR modeling |
| Scalability | Constrained by routing/crosstalk | Flip-chip 3D integration mitigates crosstalk |

By modeling the physical layer directly, the design links the device geometry to its entropy generation, providing a scalable and physically transparent QRNG architecture.

---

## Physical Chip Design

The architecture uses **flip-chip technology** to split the device across two layers, bonded face-to-face with indium bumps:

- **Top layer (quantum plane):** four cross-shaped (Xmon) Transmon qubits and their Josephson Junctions.
- **Bottom layer (control plane):** the common feedline and four λ/4 CPW meander readout resonators.
- **Substrate:** two high-resistivity silicon dies (εr = 11.5, thickness 280 µm).
- **Vacuum gap:** 8 µm (6 µm air gap + 1 µm airbridge height) to lower the dielectric participation ratio and improve the relaxation time (T₁).
- **Coupling:** vertical capacitive overlap (coupling pad radius 30 µm) giving a coupling capacitance Cg ≈ 7.8 fF — operating in the dispersive readout regime.
- **Grounding:** arrays of 50 µm indium bumps around the active areas connect the two ground planes for high-coherence 3D integration.

| 3D multi-layer view | Cross-shaped Transmon schematic |
|---|---|
| ![3D layout of the multi-layer quantum chip](images/chip_3d-view.png) | ![Schematic of a cross-shaped (Xmon) Transmon qubit](images/chip_schematic.png) |

*Left: 3D layout of the flip-chip stack showing the top quantum plane (Xmon crosses, green) suspended over the bottom control plane with meander resonators and indium bump arrays (red).*
*Right: ADS schematic of a single cross-shaped Transmon, with the Josephson Junction modeled as an abstract inductor (Lⱼ = 7.2 nH shown).*

**Xmon geometry:** cross-arm length 165 µm, trace width *W* = 12 µm, gap *g* = 12 µm, Josephson inductance Lⱼ in the range 7.2–9.1 nH.

The full 4-qubit ADS schematic, with four Xmon Transmons (abstract inductances) over four λ/4 CPW resonators on a common feedline:

![4-qubit QRNG ADS schematic](images/chip_layout.png)

---

## Electromagnetic Simulation & EPR Analysis

The complete multi-layer module — top qubit plane, bottom resonator plane, and the inter-chip indium bump array — was simulated with the **QuantumPro Finite Element Method (FEM)** solver in Keysight ADS. A full-wave 3D simulation of the flip-chip stackup was run with adaptive mesh refinement (high density on the bumps and the Xmon cross of width 24 µm), solving for the first **8 eigenmodes** (4 qubit modes + 4 resonator modes).

The **Energy Participation Ratio (EPR)** method then converts the classical electromagnetic fields into a quantum Hamiltonian by measuring the fraction of energy stored in the Josephson Junctions relative to the total inductive energy of each mode. Josephson Junctions are modeled as linear inductors (Lⱼ) during the eigenmode solve and treated as non-linear elements to recover the anharmonicity.

| Full-EM extracted parameters | S-parameters (full EM) |
|---|---|
| ![Full EM analysis parameter table](images/full_em.png) | ![Magnitude of S-parameters vs frequency](images/s_parameter.png) |

*Left: Full-EM analysis output showing per-mode inductance, frequency, qubit anharmonicity (green diagonal), resonator anharmonicity (blue), and cross-Kerr couplings (yellow off-diagonal).*
*Right: |S-parameters| vs frequency for the feedline ports. The resonance dip near ~6.8 GHz confirms the designed readout resonance, with low insertion loss across the 1–10 GHz band.*

EPR-extracted parameter matrix from the QuantumPro Energy Participation Analysis:

![EPR extracted parameters](images/epr.png)

*Diagonal terms are the qubit/resonator self-anharmonicities; off-diagonal terms are the cross-Kerr interaction strengths. Q-factors (~1.2–1.3 ×10⁵) and estimated T₁ values per mode are listed in the bottom rows.*

---

## Extracted Device Parameters

Hamiltonian parameters extracted via EPR analysis (Table I of the paper):

| Parameter | Symbol | Q1 | Q2 | Q3 | Q4 |
|---|---|---|---|---|---|
| Inductance (nH) | Lⱼ | 9.1 | 8.4 | 7.8 | 7.2 |
| Frequency (GHz) | ω₀₁/2π | 5.39 | 5.62 | 5.84 | 6.08 |
| Anharmonicity (MHz) | α/2π | 157 | 151 | 152 | 151 |
| Readout Freq. (GHz) | ωᵣ₀/2π | 6.10 | 6.32 | 6.54 | 6.79 |
| Energy Ratio | Eⱼ/E_C | 82.0 | 88.9 | 95.7 | 103.7 |
| Relaxation Time (µs) | T₁ (est.) | 35.0 | 35.0 | 35.0 | 35.0 |

The qubit frequencies fall within the expected **4–8 GHz** range, and Eⱼ/E_C ≫ 50 confirms operation deep in the noise-resistant **Transmon regime**, which suppresses charge noise and maximizes the dephasing time (T_φ).

---

## Time-Domain Characterization

A custom Hamiltonian model, parameterized by the ADS-extracted values, was used to run time-domain simulations including the theoretical decoherence channels (T₁ ≈ 31–35 µs) to produce realistic control signatures.

### Energy Relaxation (T₁)

![Gaussian pulse and simulated T₁ energy relaxation](images/energy_relaxation.png)

The qubit is initialized in |1⟩ and its excited-state population is tracked. The decay follows the expected exponential profile *P₁(t) = e^(−t/T₁)*, confirming the coherence budget of the design.

### Rabi Flopping

![Simulated Rabi-flopping experiment](images/rabi_flopping.png)

Driving the qubit with a variable-length Gaussian pulse produces distinct oscillations in the state population. The clarity of these oscillations confirms the drive coupling is sufficient for high-fidelity X-gate and Hadamard operations required by the entropy-generation protocol.

### Ramsey (T₂)

![Simulated Ramsey (T₂) experiment](images/ramsey.png)

A two-pulse (π/2 — delay — π/2) Ramsey sequence shows the characteristic decaying fringe pattern used to characterize the dephasing time T₂.

### Gaussian Control Pulse

![Gaussian control pulse I/Q visualization](images/gaussian_pulse.png)

Control pulses use a Gaussian (DRAG-style) envelope *A(t) = A₀ e^(−(t−µ)²/2σ²) cos(ω₀₁t + φ)* to prevent leakage into higher levels (|2⟩, |3⟩). The I/Q components are generated by an AWG at 2.4 GSa/s and up-converted by an IQ mixer to the qubit frequency.

---

## Entropy Extraction & Post-Processing

The randomness pipeline turns the analog microwave readout into a secure bitstream:

1. **State preparation:** a π/2 Gaussian pulse drives the qubit from |0⟩ to the equal superposition (1/√2)(|0⟩ + |1⟩). Measuring this state yields intrinsic, non-deterministic randomness.
2. **Dispersive readout:** a probe tone at the resonator frequency ωᵣ is injected into the feedline; the reflected signal acquires a state-dependent phase shift.
3. **IQ demodulation:** the digitizer recovers in-phase (I) and quadrature (Q) components, *I = ∫S(t)cos(ω_IF t)dt*, *Q = ∫S(t)sin(ω_IF t)dt*.
4. **Thresholding:** the demodulated I component is compared to a threshold voltage → binary `1` (above) or `0` (below).
5. **Parallel extraction:** the four qubits are read out simultaneously via **Frequency Division Multiplexing (FDM)** on probe tones at {6.07, 6.30, 6.52, 6.80} GHz. Spectral separation Δω ≈ 230 MHz keeps inter-channel crosstalk below −20 dB.
6. **von Neumann debiasing:** raw bits are processed in pairs (`01`→`0`, `10`→`1`, `00`/`11` discarded) to remove first-order hardware bias independent of the physical noise source.

---

## Statistical Validation (NIST SP 800-22)

The generated entropy was validated with the **NIST SP 800-22** statistical test suite over a dataset of **100,000 bits**, under nominal conditions (T₁ = 35.0 µs, readout fidelity F_readout = 99.0 %). A test passes when its P-value ≥ α = 0.01.

| Statistical Test | P-Value | Threshold (α) | Result |
|---|---|---|---|
| Frequency (Monobit) | 0.14753 | > 0.01 | **PASS** |
| Block Frequency | 0.96763 | > 0.01 | **PASS** |
| Runs Test | 0.60823 | > 0.01 | **PASS** |
| DFT (Spectral) | 0.05375 | > 0.01 | **PASS** |

All primary tests passed, confirming there is no statistical bias or periodic correlation. The bitstream achieved a statistical pass rate / health score of **99.87 %** using a benchmark ACRC error-correction circuit.

---

## Repository Structure

```
qrng_isvlsi/
├── README.md          # This report
└── images/            # Simulation & analysis figures
    ├── chip_3d-view.png       # 3D flip-chip stack layout
    ├── chip_schematic.png     # Cross-shaped Transmon schematic (ADS)
    ├── chip_layout.png        # Full 4-qubit ADS schematic
    ├── full_em.png            # Full-EM extracted parameter table
    ├── s_parameter.png        # S-parameter magnitude vs frequency
    ├── epr.png                # EPR extracted parameter matrix
    ├── energy_relaxation.png  # T1 energy relaxation experiment
    ├── rabi_flopping.png      # Rabi flopping experiment
    ├── ramsey.png             # Ramsey (T2) experiment
    └── gaussian_pulse.png     # Gaussian control pulse (I/Q)
```

---

## Tools Used

- **Keysight ADS (Advanced Design System)** — chip schematic capture and full-wave electromagnetic simulation.
- **QuantumPro** — FEM eigenmode solver and Energy Participation Ratio (EPR) Hamiltonian extraction.
- **Custom Hamiltonian / time-domain simulator** — T₁, T₂ (Ramsey), and Rabi characterization.
- **NIST SP 800-22 test suite** — statistical validation of the generated bitstream.

---

## Contributors

- [**niranjj7**](https://github.com/niranjj7)

---

## Citation

If you use or reference this work, please cite the accompanying paper:

> *Design and Hamiltonian Modeling of a 4-Qubit Flip-Chip Transmon-Based Quantum Random Number Generator*, ISVLSI.

---

*This repository contains design figures and a technical report only. The associated manuscript PDF is intentionally not included.*
