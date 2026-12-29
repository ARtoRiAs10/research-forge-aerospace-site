# Benchmarking Methods for Linearizing BESS Degradation for Microgrids Optimal Operation

- Paper: [2612.45163](https://arxiv.org/abs/2612.45163v1)
- Authors: Masoud Hajian Foroushani, Mostafa Farrokhabadi
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #51 · Score: 0.3002
- Topics: ML for Flight Dynamics, Aerodynamics & CFD, Space Systems, Structures & Composites

## Abstract

Battery Energy Storage Systems (BESS) are crucial assets for mitigating uncertainty and enhancing reliability and efficiency in power systems. Microgrids, given their high share of distributed energy resources and tight capital and operational budgets, are among the most reliant systems on BESS. In this context, high-fidelity modeling of BESS degradation and its mutual impacts on microgrid operation is of critical importance. Thus, this paper benchmarks three linearization methods to model a high-fidelity non-linear BESS degradation function and integrate it into the microgrid operation optimization problem. Using data for a real-world campus microgrid, three methods are investigated: post-optimization updating method (POUM), piecewise linearization (PWL), and linearized neural network (LNN). These are integrated into a Mixed-Integer Linear Programming (MILP) operation optimization formulated in two different execution formats: daily and batch. Various operational optimization scenarios are proposed and used to evaluate the trade-off between effectiveness, design complexity, and computational costs of the proposed methods. Results reveal that the BESS degradation modeling approaches achieve near-identical operational performance, supporting the use of computationally cheaper and structurally less-complex POUM.

## Summary (pipeline, original wording)

- **Problem:** Thus, this paper benchmarks three linearization methods to model a high-fidelity non-linear BESS degradation function and integrate it into the microgrid operation optimization problem.
- **Method:** Thus, this paper benchmarks three linearization methods to model a high-fidelity non-linear BESS degradation function and integrate it into the microgrid operation optimization problem.
- **Key result:** Results reveal that the BESS degradation modeling approaches achieve near-identical operational performance, supporting the use of computationally cheaper and structurally less-complex POUM.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.45163v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: design, optimization, benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Battery Energy Storage Systems (BESS) are crucial assets for mitigating uncertainty and enhancing reliability and efficiency in power systems.; Microgrids, given their high share of distributed energy resources and tight capital and operational budgets, are among the most reliant systems on BESS.; In this context, high-fidelity modeling of BESS degradation and its mutual impacts on microgrid operation is of critical importance.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
