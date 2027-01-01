# The Sample Cost of Long Gradient Steps

- Paper: [2612.50733](https://arxiv.org/abs/2612.50733v1)
- Authors: Biswa Sengupta
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #48 · Score: 0.3200
- Topics: Aeroacoustics, Aerodynamics & CFD

## Abstract

How many gradient samples preserve the gain from long steps? On convex quadratics with fixed per-sample covariance, any allocation of $B$ samples incurs worst-case terminal noise of order at least $σ^2 S/B$, where $S\ge1$ is the step sum. Under a residual bound, sorting the steps, appending a unit step and batching by length attain this order in exact arithmetic for $B\ge2(T+1)$. Redesigning $T$ steps at fixed sum gives a sharp constant. For $S\ge1.257$, $S=o(T^2)$ and $B/T\to\infty$, the optimal normalized noise $B\mathcal{V}/S$ tends to $0.203632\ldots$. When $B/T\toκ\in(1,\infty)$ and $S/T\to\infty$ with $S=o(T^2)$, the limit increases by a factor $κ/(κ-1)$. On a rotated quadratic, sorting can corrupt even double-precision updates while preserving the exact terminal product.

## Summary (pipeline, original wording)

- **Problem:** How many gradient samples preserve the gain from long steps?
- **Method:** On convex quadratics with fixed per-sample covariance, any allocation of $B$ samples incurs worst-case terminal noise of order at least $σ^2 S/B$, where $S\ge1$ is the step sum.
- **Key result:** On convex quadratics with fixed per-sample covariance, any allocation of $B$ samples incurs worst-case terminal noise of order at least $σ^2 S/B$, where $S\ge1$ is the step sum.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.905
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $samples incurs worst-case terminal noise of order at least$; $, where$; $B\ge2(T+1)$
- **Source:** https://arxiv.org/abs/2612.50733v1
- **Key numbers:**
  - 0.203632 reported value — For $S\ge1.257$, $S=o(T^2)$ and $B/T\to\infty$, the optimal normalized noise $B\mathcal{V}/S$ tends to $0.203632\ldots$. (source: https://arxiv.org/abs/2612.50733v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: design
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: How many gradient samples preserve the gain from long steps?; On convex quadratics with fixed per-sample covariance, any allocation of $B$ samples incurs worst-case terminal noise of order at least $σ^2 S/B$, where $S\ge1$ is the step sum.; Under a residual bound, sorting the steps, appending a unit step and batching by length attain this order in exact arithmetic for $B\ge2(T+1)$.; Redesigning $T$ steps at fixed sum gives a sharp constant.; When $B/T\toκ\in(1,\infty)$ and $S/T\to\infty$ with $S=o(T^2)$, the limit increases by a factor $κ/(κ-1)$.
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
