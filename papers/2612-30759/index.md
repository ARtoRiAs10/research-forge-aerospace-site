# A Stochastic Approximation Method with Gradient Reuse and Optimal Convergence Rates

- Paper: [2612.30759](https://arxiv.org/abs/2612.30759v1)
- Authors: Caroline Geiersbach, Lukas Pflug, Andrian Uihlein
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #18 · Score: 0.2867
- Topics: ML for Flight Dynamics, Guidance, Navigation & Control

## Abstract

We introduce a stochastic gradient method that attains a minimax-optimal rate in terms of stochastic gradient evaluations, using only a single new evaluation per iteration. CARGO (Corrected Aggregation of Reused Gradient Observations) exploits regularity of stochastic gradients by reusing previously computed sample information through a nearest-neighbor surrogate model with a correction at one fresh sample, yielding a conditionally unbiased estimator. For strongly convex optimization problems in Hilbert spaces with jointly Lipschitz continuous stochastic gradients and a sampling measure satisfying a lower mass condition with exponent $d$, we establish the last-iterate root mean square error rate $n^{-1/2-1/d}$ for suitable harmonic step sizes. We also prove a matching minimax lower bound that remains valid for algorithms with adaptively chosen gradient queries. Further results establish convergence rates for constant and nonharmonic step sizes and almost sure strong convergence under suitable conditions. Numerical experiments, including noninteger effective stochastic dimensions and a PDE-constrained optimal control problem under uncertainty, support the predicted rates.

## Summary (pipeline, original wording)

- **Problem:** For strongly convex optimization problems in Hilbert spaces with jointly Lipschitz continuous stochastic gradients and a sampling measure satisfying a lower mass condition with exponent $d$, we establish the last-iterate root mean square error rate $n^{-1/2-1/d}$ for suitable harmonic step sizes.
- **Method:** We introduce a stochastic gradient method that attains a minimax-optimal rate in terms of stochastic gradient evaluations, using only a single new evaluation per iteration.
- **Key result:** For strongly convex optimization problems in Hilbert spaces with jointly Lipschitz continuous stochastic gradients and a sampling measure satisfying a lower mass condition with exponent $d$, we establish the last-iterate root mean square error rate $n^{-1/2-1/d}$ for suitable harmonic step sizes.
- **Claimed novelty:** We introduce a stochastic gradient method that attains a minimax-optimal rate in terms of stochastic gradient evaluations, using only a single new evaluation per iteration.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** We also prove a matching minimax lower bound that remains valid for algorithms with adaptively chosen gradient queries.
- **Datasets:** none
- **Equations (LaTeX):** $, we establish the last-iterate root mean square error rate$
- **Source:** https://arxiv.org/abs/2612.30759v1

## Buildability

- Method family: trajectory_optimizer
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (trajectory_optimizer); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (trajectory_optimizer); +1: practical cues: control, optimization, surrogate
- Compute: CPU sufficient for the prototype; original may use larger numerical studies.
- Algorithm steps: We introduce a stochastic gradient method that attains a minimax-optimal rate in terms of stochastic gradient evaluations, using only a single new evaluation per iteration.; CARGO (Corrected Aggregation of Reused Gradient Observations) exploits regularity of stochastic gradients by reusing previously computed sample information through a nearest-neighbor surrogate model with a correction at ; For strongly convex optimization problems in Hilbert spaces with jointly Lipschitz continuous stochastic gradients and a sampling measure satisfying a lower mass condition with exponent $d$, we establish the last-iterate; We also prove a matching minimax lower bound that remains valid for algorithms with adaptively chosen gradient queries.; Further results establish convergence rates for constant and nonharmonic step sizes and almost sure strong convergence under suitable conditions.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template trajectory_optimizer
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
