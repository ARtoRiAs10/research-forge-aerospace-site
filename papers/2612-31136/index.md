# Designing JEPAs for Control: Spectral Geometry and Controllable Affine Dynamics

- Paper: [2612.31136](https://arxiv.org/abs/2612.31136v1)
- Authors: Avirup Das, Jaeyoung Lee, Samuel Kaski
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #20 · Score: 0.2856
- Topics: Guidance, Navigation & Control, Structures & Composites

## Abstract

Joint-embedding predictive world models learn visual representations and latent dynamics without reconstructing observations, offering a compact space for planning and optimal control. However, their suitability for control depends on the geometry of the learned coordinates and the structure of the induced dynamics. We study these properties using a relation-Dirichlet objective to shape the geometry of the learned representation. For an analytical VICReg formulation with soft anti-collapse regularization, we derive an eigengap-dependent bound characterizing the stability of the relation-defined low-frequency spectral subspace under joint predictive training. We then establish how local coordinate conditioning and higher-order derivatives influence the curvature of the induced dynamics and the achievable affine approximation error. To address controllability in latent space, we characterize a class of affine dynamics with a Brunovský realization under an orthogonal change of basis, guaranteeing Kalman controllability while preserving latent distances and coordinate conditioning. Controlled geometric experiments and visual-control evaluations demonstrate how the choice of training relations and dynamics parametrization influences geometric fidelity, finite-horizon control authority, and closed-loop planning. These findings offer theoretical insights and empirical evidence toward developing geometry-aware world models for control from learned visual coordinates.

## Summary (pipeline, original wording)

- **Problem:** However, their suitability for control depends on the geometry of the learned coordinates and the structure of the induced dynamics.
- **Method:** However, their suitability for control depends on the geometry of the learned coordinates and the structure of the induced dynamics.
- **Key result:** We then establish how local coordinate conditioning and higher-order derivatives influence the curvature of the induced dynamics and the achievable affine approximation error.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, their suitability for control depends on the geometry of the learned coordinates and the structure of the induced dynamics.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31136v1

## Buildability

- Method family: trajectory_optimizer
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (trajectory_optimizer); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (trajectory_optimizer); +1: practical cues: design, control
- Compute: CPU sufficient for the prototype; original may use larger numerical studies.
- Algorithm steps: We study these properties using a relation-Dirichlet objective to shape the geometry of the learned representation.; For an analytical VICReg formulation with soft anti-collapse regularization, we derive an eigengap-dependent bound characterizing the stability of the relation-defined low-frequency spectral subspace under joint predicti; We then establish how local coordinate conditioning and higher-order derivatives influence the curvature of the induced dynamics and the achievable affine approximation error.; To address controllability in latent space, we characterize a class of affine dynamics with a Brunovský realization under an orthogonal change of basis, guaranteeing Kalman controllability while preserving latent distanc
- Inputs: paper abstract and metadata; toy/synthetic inputs per template trajectory_optimizer
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
