# Time-optimal control of a rubber curing model

- Paper: [2612.47108](https://arxiv.org/abs/2612.47108v1)
- Authors: Alemayehu Adugna Arara, Jamey Breuer, Dietmar Hömberg, Anne Kværnø, Luisa Plato
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #56 · Score: 0.3033
- Topics: Guidance, Navigation & Control, Aerodynamics & CFD, Structures & Composites

## Abstract

We investigate a time-optimal control problem for rubber vulcanization, modeled by a strongly coupled system consisting of a parabolic heat equation and a nonlinear kinetic equation for the degree of cure. The cure-dependent thermal conductivity and the exothermic reaction couple the two state variables, while the heat-transfer coefficient in a Robin condition on the bladder boundary serves as a time-dependent control, representing changes in effective thermal exchange associated with bladder pressure. The final curing time is optimized simultaneously with this boundary control. After transforming the free-time problem to a fixed time interval, we analyze existence, uniqueness, regularity, and stability of the coupled state system. We then study existence of optimal controls, differentiability of the control-to-state map, and adjoint-based first-order necessary optimality conditions. The numerical framework combines finite element discretization with automatically generated adjoint gradients and Python-based optimization.

## Summary (pipeline, original wording)

- **Problem:** We investigate a time-optimal control problem for rubber vulcanization, modeled by a strongly coupled system consisting of a parabolic heat equation and a nonlinear kinetic equation for the degree of cure.
- **Method:** The cure-dependent thermal conductivity and the exothermic reaction couple the two state variables, while the heat-transfer coefficient in a Robin condition on the bladder boundary serves as a time-dependent control, representing changes in effective thermal exchange associated with bladder pressure.
- **Key result:** The numerical framework combines finite element discretization with automatically generated adjoint gradients and Python-based optimization.
- **Claimed novelty:** We then study existence of optimal controls, differentiability of the control-to-state map, and adjoint-based first-order necessary optimality conditions.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.47108v1

## Buildability

- Method family: trajectory_optimizer
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (trajectory_optimizer); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (trajectory_optimizer); +1: practical cues: efficient, control, optimization
- Compute: CPU sufficient for the prototype; original may use larger numerical studies.
- Algorithm steps: We investigate a time-optimal control problem for rubber vulcanization, modeled by a strongly coupled system consisting of a parabolic heat equation and a nonlinear kinetic equation for the degree of cure.; After transforming the free-time problem to a fixed time interval, we analyze existence, uniqueness, regularity, and stability of the coupled state system.; We then study existence of optimal controls, differentiability of the control-to-state map, and adjoint-based first-order necessary optimality conditions.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template trajectory_optimizer
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
