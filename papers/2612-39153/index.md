# Exploiting Continuous and Morphological Symmetries for Learning Quadrotor Dynamics

- Paper: [2612.39153](https://arxiv.org/abs/2612.39153v1)
- Authors: Antony Silvetti-Schmitt, Yiran Luo, Frank Dellaert
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #2 · Score: 0.4182
- Topics: UAV & Autonomy, Guidance, Navigation & Control, Aeroacoustics

## Abstract

Data-driven methods have seen an explosion in popularity for learning the dynamics of real robots, but require an abundance of carefully balanced training data which is often unavailable in practice. Symmetries, both continuous and morphological, offer a powerful prior. We apply continuous spatial and discrete morphological symmetries together to learned quadrotor forward dynamics. Using established quotient reduction and finite-group averaging on a public real-flight benchmark, we reduce attitude error by up to 37% relative to the unconstrained learned baseline, and validate the approach on a real ground robot. We release our code and ground-robot dataset.

## Summary (pipeline, original wording)

- **Problem:** Data-driven methods have seen an explosion in popularity for learning the dynamics of real robots, but require an abundance of carefully balanced training data which is often unavailable in practice.
- **Method:** Symmetries, both continuous and morphological, offer a powerful prior.
- **Key result:** Using established quotient reduction and finite-group averaging on a public real-flight benchmark, we reduce attitude error by up to 37% relative to the unconstrained learned baseline, and validate the approach on a real ground robot.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.875
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.39153v1
- **Key numbers:**
  - 37 reported value (%) — Using established quotient reduction and finite-group averaging on a public real-flight benchmark, we reduce attitude error by up to 37% relative to the unconstrained learned baseline, and validate th (source: https://arxiv.org/abs/2612.39153v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We apply continuous spatial and discrete morphological symmetries together to learned quadrotor forward dynamics.; Using established quotient reduction and finite-group averaging on a public real-flight benchmark, we reduce attitude error by up to 37% relative to the unconstrained learned baseline, and validate the approach on a real; We release our code and ground-robot dataset.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
