# Extended Period Motion Concept and Single Nonlinear Mode Theory: An overview

- Paper: [2612.31025](https://arxiv.org/abs/2612.31025v1)
- Authors: Malte Krack, Tobias Weidemann, Johann Gross
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #24 · Score: 0.2910
- Topics: ML for Flight Dynamics, Aerodynamics & CFD

## Abstract

On its 10th anniversary, we review the Extended Periodic Motion Concept (EPMC), which defines amplitude-dependent modal frequency, damping ratio, and periodic modal oscillation while accounting for secondary harmonic and modal contributions. To maintain periodicity under dissipation, the EPMC introduces a negative damping term; this work analyzes the extent to which this artificial term distorts the invariant manifold. We rectify previous ambiguities in the EPMC's governing equations by generalizing the definition, specifically for non-smooth behavior and rate-independent hysteresis, enabling a formal discussion of uniqueness and continuity. Furthermore, we derive the governing equations for Single Nonlinear Mode Theory (SNMT) by truncating the system to a single EPMC-defined mode. Through various numerical examples, we demonstrate the opportunities and limitations of EPMC and SNMT in engineering. We show that EPMC handles non-smooth behavior and hysteresis more effectively than spectral submanifolds. SNMT allows for closed-form expressions of near-resonant forced responses (including isolated branches) and simplifies the determination of asymptotic stability and basins of attraction. These efficiencies make uncertainty propagation and design optimization computationally feasible. Additionally, EPMC aids in uncovering limit cycles in self-excited systems and supports the design of vibration mitigation devices, such as Nonlinear Energy Sinks and friction dampers. SNMT further facilitates the extraction of modal parameters from vibration tests-essential for system identification, model updating, and validation-and opens new avenues for analytical, experimental, and hybrid sub-structuring. Finally, we address the primary restriction-resonant modal interactions-by proposing a method to detect and characterize them, distinguishing them from mild mode warping.

## Summary (pipeline, original wording)

- **Problem:** Finally, we address the primary restriction-resonant modal interactions-by proposing a method to detect and characterize them, distinguishing them from mild mode warping.
- **Method:** We show that EPMC handles non-smooth behavior and hysteresis more effectively than spectral submanifolds.
- **Key result:** On its 10th anniversary, we review the Extended Periodic Motion Concept (EPMC), which defines amplitude-dependent modal frequency, damping ratio, and periodic modal oscillation while accounting for secondary harmonic and modal contributions.
- **Claimed novelty:** SNMT further facilitates the extraction of modal parameters from vibration tests-essential for system identification, model updating, and validation-and opens new avenues for analytical, experimental, and hybrid sub-structuring.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Through various numerical examples, we demonstrate the opportunities and limitations of EPMC and SNMT in engineering.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31025v1
- **Key numbers:**
  - 10 reported value — On its 10th anniversary, we review the Extended Periodic Motion Concept (EPMC), which defines amplitude-dependent modal frequency, damping ratio, and periodic modal oscillation while accounting for se (source: https://arxiv.org/abs/2612.31025v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: design, optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: On its 10th anniversary, we review the Extended Periodic Motion Concept (EPMC), which defines amplitude-dependent modal frequency, damping ratio, and periodic modal oscillation while accounting for secondary harmonic and; We rectify previous ambiguities in the EPMC's governing equations by generalizing the definition, specifically for non-smooth behavior and rate-independent hysteresis, enabling a formal discussion of uniqueness and conti; Furthermore, we derive the governing equations for Single Nonlinear Mode Theory (SNMT) by truncating the system to a single EPMC-defined mode.; Through various numerical examples, we demonstrate the opportunities and limitations of EPMC and SNMT in engineering.; We show that EPMC handles non-smooth behavior and hysteresis more effectively than spectral submanifolds.; Finally, we address the primary restriction-resonant modal interactions-by proposing a method to detect and characterize them, distinguishing them from mild mode warping.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
