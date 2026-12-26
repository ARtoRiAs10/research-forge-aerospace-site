# Trajectory-Adaptive Stopping Rules for Muon and its Variants

- Paper: [2612.39558](https://arxiv.org/abs/2612.39558v1)
- Authors: Liviu Aolaritei, Benjamin Dupuis, Maxime Haddouche, Patrick Rebeschini
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #28 · Score: 0.3229
- Topics: Aerodynamics & CFD, Aeroacoustics

## Abstract

We study how Muon can use the information revealed along its trajectory to monitor its progress and decide when to stop. For smooth nonconvex objectives, we measure progress by the average gradient norm, which Muon cannot observe directly. Viewing each run as a sequential experiment, we construct trajectory-adaptive confidence sequences for this average that allow Muon to stop as soon as a prescribed accuracy can be certified. We allow the update direction to be any fixed measurable function of the momentum matrix, so the results cover SGD with momentum, ideal Muon, and Muon with a fixed number of Newton-Schulz iterations. The guarantees permit predictable stepsizes and momentum weights under either conditionally sub-Gaussian noise or bounded conditional variance. Given valid bounds on smoothness, initial suboptimality, and gradient noise, the confidence sequences can be updated recursively with a fixed number of additional scalars, without additional stochastic gradients or objective evaluations. We further study their behavior for ideal Muon under schedules specified without a target horizon. The expected size of the bounds recovers the known $t^{-1/4}$ decay order up to a logarithmic factor, while their dependence on the observed trajectory permits faster certification. In particular, under the same schedules, the bounds are $\mathcal O(t^{-1/2})$ on trajectories with square-summable stochastic gradient norms. Numerical experiments illustrate the trajectory adaptivity of our confidence sequences, which track changes in the true average gradient norm along individual runs.

## Summary (pipeline, original wording)

- **Problem:** We study how Muon can use the information revealed along its trajectory to monitor its progress and decide when to stop.
- **Method:** For smooth nonconvex objectives, we measure progress by the average gradient norm, which Muon cannot observe directly.
- **Key result:** The expected size of the bounds recovers the known $t^{-1/4}$ decay order up to a logarithmic factor, while their dependence on the observed trajectory permits faster certification.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $t^{-1/4}$; $\mathcal O(t^{-1/2})$
- **Source:** https://arxiv.org/abs/2612.39558v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We study how Muon can use the information revealed along its trajectory to monitor its progress and decide when to stop.; For smooth nonconvex objectives, we measure progress by the average gradient norm, which Muon cannot observe directly.; Viewing each run as a sequential experiment, we construct trajectory-adaptive confidence sequences for this average that allow Muon to stop as soon as a prescribed accuracy can be certified.; We allow the update direction to be any fixed measurable function of the momentum matrix, so the results cover SGD with momentum, ideal Muon, and Muon with a fixed number of Newton-Schulz iterations.; The guarantees permit predictable stepsizes and momentum weights under either conditionally sub-Gaussian noise or bounded conditional variance.; We further study their behavior for ideal Muon under schedules specified without a target horizon.
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
