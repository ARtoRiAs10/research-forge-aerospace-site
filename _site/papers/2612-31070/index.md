# POUNCE: a pure-Rust solver for nonlinear, linear, quadratic and complementarity-constrained optimization

- Paper: [2612.31070](https://arxiv.org/abs/2612.31070v1)
- Authors: John R. Kitchin, Johannes P. Dürholt, Richard Pattison, David E. Bernal Neira, Germán Heim, Frederik Geth, Devin Griffith
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #13 · Score: 0.2912
- Topics: Structures & Composites

## Abstract

POUNCE is an open-source solver for continuous optimization, written entirely in Rust. Its nonlinear core is a port of the interior-point solver Ipopt that keeps Ipopt's algorithm, option names and console output. Around that core it adds engines for linear, convex quadratic and conic programs, polynomial optimization, active-set QP and SQP, and problems with complementarity constraints, and it routes each model to the most specialized engine available. Parametric sensitivity analysis and multistart search are built in. With its own sparse symmetric-indefinite linear solver and no Fortran or BLAS dependency, POUNCE installs with pip and runs in a web browser through WebAssembly. It can be used from Python, C, AMPL, Pyomo, CasADi, JuMP and GAMS. POUNCE is also designed to be operated by AI agents: it provides structured solve reports, an interactive debugger with a JSON protocol, and an independent checker of claimed solutions. On a release benchmark of 1,345 problems, POUNCE solves 1,309 to strict optimality, compared with 1,260 for Ipopt 3.14 with MA57 under the same 300 s time limit. Most of the code was written by an AI coding agent under the authors' direction, and we describe how it was validated.

## Summary (pipeline, original wording)

- **Problem:** Around that core it adds engines for linear, convex quadratic and conic programs, polynomial optimization, active-set QP and SQP, and problems with complementarity constraints, and it routes each model to the most specialized engine available.
- **Method:** Its nonlinear core is a port of the interior-point solver Ipopt that keeps Ipopt's algorithm, option names and console output.
- **Key result:** On a release benchmark of 1,345 problems, POUNCE solves 1,309 to strict optimality, compared with 1,260 for Ipopt 3.14 with MA57 under the same 300 s time limit.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31070v1
- **Key numbers:**
  - 345 reported value — On a release benchmark of 1,345 problems, POUNCE solves 1,309 to strict optimality, compared with 1,260 for Ipopt 3.14 with MA57 under the same 300 s time limit. (source: https://arxiv.org/abs/2612.31070v1)
  - 309 reported value — On a release benchmark of 1,345 problems, POUNCE solves 1,309 to strict optimality, compared with 1,260 for Ipopt 3.14 with MA57 under the same 300 s time limit. (source: https://arxiv.org/abs/2612.31070v1)
  - 260 reported value — On a release benchmark of 1,345 problems, POUNCE solves 1,309 to strict optimality, compared with 1,260 for Ipopt 3.14 with MA57 under the same 300 s time limit. (source: https://arxiv.org/abs/2612.31070v1)
  - 3.14 reported value — On a release benchmark of 1,345 problems, POUNCE solves 1,309 to strict optimality, compared with 1,260 for Ipopt 3.14 with MA57 under the same 300 s time limit. (source: https://arxiv.org/abs/2612.31070v1)
  - 300 reported value (s) — On a release benchmark of 1,345 problems, POUNCE solves 1,309 to strict optimality, compared with 1,260 for Ipopt 3.14 with MA57 under the same 300 s time limit. (source: https://arxiv.org/abs/2612.31070v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: design, optimization, benchmark
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: POUNCE is also designed to be operated by AI agents: it provides structured solve reports, an interactive debugger with a JSON protocol, and an independent checker of claimed solutions.; Most of the code was written by an AI coding agent under the authors' direction, and we describe how it was validated.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
