# Adaptability-Aware Task and Motion Planning for Reliable Execution under Uncertainty

- Paper: [2612.35510](https://arxiv.org/abs/2612.35510v1)
- Authors: Anxing Xiao, David Hsu
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #49 · Score: 0.2880
- Topics: Guidance, Navigation & Control

## Abstract

We consider task and motion planning (TAMP) under uncertain state estimates and action outcomes. Nominal feasibility alone does not predict closed-loop performance when execution involves sensing and repair. We propose adaptability-aware TAMP as a new formulation to find nominally feasible plans with low expected execution costs under a fixed sensing-and-repair strategy. We hypothesize that adaptability depends jointly on tolerating unresolved uncertainty and correcting observed deviations, and can be efficiently estimated without explicitly solving execution-time replanning. To achieve this, we perform parallel Monte Carlo rollouts with local approximations of observation-conditioned parameter repairs. This estimate guides plan ranking and refinement toward more adaptable plans, achieving reliable execution under uncertainty. Preliminary simulation experiments on packing and mobile manipulation provide initial evidence of the effectiveness of adaptability estimation and suggest that incorporating it into TAMP improves closed-loop execution performance over several baselines.

## Summary (pipeline, original wording)

- **Problem:** We consider task and motion planning (TAMP) under uncertain state estimates and action outcomes.
- **Method:** We propose adaptability-aware TAMP as a new formulation to find nominally feasible plans with low expected execution costs under a fixed sensing-and-repair strategy.
- **Key result:** To achieve this, we perform parallel Monte Carlo rollouts with local approximations of observation-conditioned parameter repairs.
- **Claimed novelty:** We propose adaptability-aware TAMP as a new formulation to find nominally feasible plans with low expected execution costs under a fixed sensing-and-repair strategy.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** We consider task and motion planning (TAMP) under uncertain state estimates and action outcomes.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35510v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We consider task and motion planning (TAMP) under uncertain state estimates and action outcomes.; We propose adaptability-aware TAMP as a new formulation to find nominally feasible plans with low expected execution costs under a fixed sensing-and-repair strategy.; We hypothesize that adaptability depends jointly on tolerating unresolved uncertainty and correcting observed deviations, and can be efficiently estimated without explicitly solving execution-time replanning.; To achieve this, we perform parallel Monte Carlo rollouts with local approximations of observation-conditioned parameter repairs.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
