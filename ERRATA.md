# Erratum: Technical Discrepancies and Refinements for AION-CORE v19.2

**Release Date:** January 24, 2026

**Persistent DOI:** [10.5281/zenodo.18344359](https://doi.org/10.5281/zenodo.18344359)

**Author:** Guilherme Brasil de Souza

## Overview

This note serves to formally identify and document specific inconsistencies between the current software implementation (v19.2) and the accompanying technical paper. These discrepancies were identified during post-release validation and internal sensitivity analysis.

## 1. Identified Technical Errors

### 1.1 Critical Syntax Artifact

A typographical error exists in the `VirtualDiagnostics` class within the `aion_core_controller.py` script (Line 180). The initialization `signals = {}p` contains a non-functional character ('p') that prevents execution in standard Python environments. Users are advised to manually correct this to `signals = {}` for immediate local testing.

### 1.2 State Estimation Architecture

While the technical paper details an **Adaptive Kalman Filter (AKF)** for state estimation, the v19.2 source code utilizes an **Adaptive Alpha-Beta Filter**. Although the Alpha-Beta filter serves as a computationally efficient proxy for initial validation, it does not fully implement the Riccati covariance equations described in the mathematical framework of the paper.

## 2. Methodological Inconsistencies

### 2.1 Physical Model Fidelity

The mathematical model in Section 2 of the paper describes a plant with effective plasma mass (), instability forces (), and wall damping. However, the current code release uses a simplified phenomenological exponential growth model. Consequently, the coupling between plasma inertia and control effort is not explicitly represented in the v19.2 simulation engine.

### 2.2 Actuator Dynamics

The **RL Actuator Dynamics** () described in Section 3.2 of the paper are absent from the v19.2 code. The controller currently assumes direct current control without the inductive lag inherent in magnetic coils, which may result in overly optimistic stabilization results in high-growth rate scenarios.

## 3. Metric and Performance Discrepancies

The performance benchmarks cited in Table 2 (Maximum Displacement) were affected by a misalignment in the data logging arrays, leading to inconsistent values in some simulation scenarios. The reported Signal-to-Noise Ratio (SNR) in v19.2 does not reflect the realistic noise-floor of NSTX-U Mirnov coils, which has been identified as a target for correction.

## 4. Resolution and Future Updates

The author acknowledges these discrepancies as part of the ongoing refinement of the AION-CORE architecture. All technical errors, nomenclature inconsistencies (specifically regarding "Realistic Physics"), and the transition to a formal AKF implementation are currently under development.

**These issues will be fully addressed and corrected in the next scheduled software version and repository upload.**
