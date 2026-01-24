# ERRATUM: AION-CORE v19.2
**Release Date:** January 24, 2026  
**Associated DOI:** [10.5281/zenodo.18344359](https://doi.org/10.5281/zenodo.18344359)

Following the initial release of AION-CORE v19.2, the author identified technical inconsistencies that require clarification and correction. These findings have been addressed in the subsequent v20.0 release.

### 1. Technical Corrections
* **Syntax Error (L180):** A typographical error was identified in the `VirtualDiagnostics` class within `aion_core_controller.py`. The assignment `signals = {}p` was corrected to `signals = {}`.
* **State Estimation:** The outlier detection logic was migrated from a 3-Sigma (Mean-based) approach to a Median Absolute Deviation (MAD) framework to improve robustness against non-Gaussian sensor spikes.

### 2. Nomenclature and Scope
* **Simulation Fidelity:** The term "Realistic Physics Modeling" has been refined to **"Enhanced Physics-Based Simulation"**. This change accurately reflects the 1D filamentary nature of the model, acknowledging that complex 3D eddy currents and halo currents are simplified as linear damping coefficients in this iteration.

### 3. Data Interpretation (Table 2)
* The comparison between AION-CORE (14.8 mm error) and DIII-D/ITER benchmarks (10-15 mm) was clarified. While DIII-D values represent steady-state precision, AION-CORE's metrics refer to **survival containment** during high-growth instability events ($\gamma \approx 2800$ rad/s).

### 4. Impact on Findings
These corrections do not invalidate the core conclusion of the paper; rather, they reinforce the robustness of the SMC Guardian when faced with non-ideal plant constraints and realistic actuator lag.
