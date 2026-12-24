# Learning-Guided ALNS for Guillotine Container Loading with Practical Constraints

- Paper: [2612.39109](https://arxiv.org/abs/2612.39109v1)
- Authors: Isabel Pretterhofer, Eranda Çela, Bettina Klinz, Stefan Lendl, David Pisinger, Paul Tabatabai
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #59 · Score: 0.2917
- Topics: ML for Flight Dynamics

## Abstract

The aim of the Single Container Loading Problem is to select and orthogonally arrange a subset of three-dimensional boxes within a container while maximizing volume utilization. We consider a guillotine-constrained variant and incorporate support, orientation, priority, positioning, stacking, weight, and load-balancing constraints. To address this problem, we propose a block-based Adaptive Large Neighborhood Search that operates on a guillotine-tree representation and uses specialized destroy and repair operators. The search temporarily permits infeasible solutions and progressively increases the penalties for constraint violations. The algorithm's heterogeneous parameter space, including variable-size pools of parameterized neighborhood operators, is calibrated using a data-driven learning procedure that combines random exploration with random-forest-based Bayesian optimization. Computational experiments on 1,000 benchmark instances demonstrate that the proposed approach outperforms state-of-the-art guillotine algorithms on medium and highly heterogeneous instances. Furthermore, experiments on benchmark instances incorporating practical loading constraints indicate that the method accommodates these constraints more effectively than previous algorithms.

## Summary (pipeline, original wording)

- **Problem:** The aim of the Single Container Loading Problem is to select and orthogonally arrange a subset of three-dimensional boxes within a container while maximizing volume utilization.
- **Method:** To address this problem, we propose a block-based Adaptive Large Neighborhood Search that operates on a guillotine-tree representation and uses specialized destroy and repair operators.
- **Key result:** The search temporarily permits infeasible solutions and progressively increases the penalties for constraint violations.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** We consider a guillotine-constrained variant and incorporate support, orientation, priority, positioning, stacking, weight, and load-balancing constraints.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.39109v1
- **Key numbers:**
  - 000 reported value — Computational experiments on 1,000 benchmark instances demonstrate that the proposed approach outperforms state-of-the-art guillotine algorithms on medium and highly heterogeneous instances. (source: https://arxiv.org/abs/2612.39109v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: optimization, benchmark, practical
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We consider a guillotine-constrained variant and incorporate support, orientation, priority, positioning, stacking, weight, and load-balancing constraints.; To address this problem, we propose a block-based Adaptive Large Neighborhood Search that operates on a guillotine-tree representation and uses specialized destroy and repair operators.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
