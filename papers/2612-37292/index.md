# Error analysis of PINNs for HJB equations via forward-backward splitting

- Paper: [2612.37292](https://arxiv.org/abs/2612.37292v1)
- Authors: Samuele Cipriani, Philipp Schmocker
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #40 · Score: 0.2906
- Topics: ML for Flight Dynamics, Guidance, Navigation & Control

## Abstract

We combine physics-informed neural networks (PINNs) with forward-backward (FB) splitting to solve Hamilton--Jacobi--Bellman (HJB) equations in stochastic optimal control. We establish consistency using universal approximation in weighted Sobolev spaces and derive quantitative rates assuming spectral Barron regularity. Under suitable ellipticity and regularity conditions, we obtain $L^2$-stability estimates bounding the approximation error by the PDE residual, terminal mismatch, and Hamiltonian minimization error. We extend consistency and stability to viscosity solutions via suitable recovery sequences. By analyzing stochastic gradient descent with inexact Hamiltonian minimization, we derive a total error bound accounting for network approximation, optimization, gradient bias, and generalization. Numerical experiments illustrate the accuracy of the method on three stochastic control problems.

## Summary (pipeline, original wording)

- **Problem:** Numerical experiments illustrate the accuracy of the method on three stochastic control problems.
- **Method:** We establish consistency using universal approximation in weighted Sobolev spaces and derive quantitative rates assuming spectral Barron regularity.
- **Key result:** Under suitable ellipticity and regularity conditions, we obtain $L^2$-stability estimates bounding the approximation error by the PDE residual, terminal mismatch, and Hamiltonian minimization error.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $L^2$
- **Source:** https://arxiv.org/abs/2612.37292v1

## Buildability

- Method family: trajectory_optimizer
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (trajectory_optimizer); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (trajectory_optimizer); +1: practical cues: control, optimization
- Compute: CPU sufficient for the prototype; original may use larger numerical studies.
- Algorithm steps: We combine physics-informed neural networks (PINNs) with forward-backward (FB) splitting to solve Hamilton--Jacobi--Bellman (HJB) equations in stochastic optimal control.; We establish consistency using universal approximation in weighted Sobolev spaces and derive quantitative rates assuming spectral Barron regularity.; Under suitable ellipticity and regularity conditions, we obtain $L^2$-stability estimates bounding the approximation error by the PDE residual, terminal mismatch, and Hamiltonian minimization error.; We extend consistency and stability to viscosity solutions via suitable recovery sequences.; By analyzing stochastic gradient descent with inexact Hamiltonian minimization, we derive a total error bound accounting for network approximation, optimization, gradient bias, and generalization.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template trajectory_optimizer
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
