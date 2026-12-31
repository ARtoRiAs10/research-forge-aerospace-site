# Discrete-Time Energy-Tank Gating for Variable-Stiffness and Variable-Inertia Admittance Control

- Paper: [2612.44872](https://arxiv.org/abs/2612.44872v1)
- Authors: Zhiyi Cheng, Shun Cheng
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #41 · Score: 0.3225
- Topics: Guidance, Navigation & Control, Hypersonics, Aerodynamics & CFD

## Abstract

Variable admittance control adjusts collaborative-robot compliance across free motion, contact, and hand-guiding, yet concurrent modulation of virtual stiffness $K_d(t)$ and inertia $M_d(t)$ with fixed-step execution introduces both parameter-variation power and numerical discretization energy. Building on continuous-time variable-admittance energy tanks and semi-implicit Euler (SIE) implementations, we derive an exact finite-$Δt$ discrete energy ledger for explicit-damping SIE admittance control with diagonal parameters. Stage (i) gates joint $K+M$ updates using only the pre-flow tank budget, paired with a post-projection convex-rescaling guard ($γ_k$) that enforces the realized budget in exact arithmetic, with an explicit float64 tolerance ($10^{-15}$ J) and rejection backstop. Stage (ii) harvests a fraction $β$ of the derived effective-damping matrix $B_{\mathrm{eff},k+1}$, retaining an explicit nonnegative residual $R_k$ without asymptotic $\mathcal{O}(Δt^2)$ approximations. The condition $B_{\mathrm{eff},k+1}\succ 0$ defines a per-axis passivity-certificate boundary; safety clamps operate outside the guaranteed pre-clamp internal port ($\mathbf{F}_{\mathrm{eff},k}\mapsto\tilde{\mathbf{v}}_{k+1}$). In MuJoCo benchmarks evaluated at every tick, a stiffness-only tank ablation violates passivity by $0.0396$ J under joint $K+M$ modulation, whereas our controller reports $0.0000$ J at displayed precision and preserves $51.2$ mm RMS deflection versus $21.8$ mm for a high-damping comparison. Dedicated branch tests verify $γ_k$, pre-flow, clamp, and rejection paths. A sampling-period sweep brackets the $15.38$ ms certificate boundary, and 10-seed delay tests ($0\text{--}6$ ms) confirm bounded outer-loop behavior. Guarantees apply only to the virtual internal port, not full robot dynamics or human safety.

## Summary (pipeline, original wording)

- **Problem:** Variable admittance control adjusts collaborative-robot compliance across free motion, contact, and hand-guiding, yet concurrent modulation of virtual stiffness $K_d(t)$ and inertia $M_d(t)$ with fixed-step execution introduces both parameter-variation power and numerical discretization energy.
- **Method:** Building on continuous-time variable-admittance energy tanks and semi-implicit Euler (SIE) implementations, we derive an exact finite-$Δt$ discrete energy ledger for explicit-damping SIE admittance control with diagonal parameters.
- **Key result:** Stage (i) gates joint $K+M$ updates using only the pre-flow tank budget, paired with a post-projection convex-rescaling guard ($γ_k$) that enforces the realized budget in exact arithmetic, with an explicit float64 tolerance ($10^{-15}$ J) and rejection backstop.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $K_d(t)$; $M_d(t)$; $Δt$
- **Source:** https://arxiv.org/abs/2612.44872v1
- **Key numbers:**
  - 10 reported value — Stage (i) gates joint $K+M$ updates using only the pre-flow tank budget, paired with a post-projection convex-rescaling guard ($γ_k$) that enforces the realized budget in exact arithmetic, with an exp (source: https://arxiv.org/abs/2612.44872v1)
  - 15 reported value — Stage (i) gates joint $K+M$ updates using only the pre-flow tank budget, paired with a post-projection convex-rescaling guard ($γ_k$) that enforces the realized budget in exact arithmetic, with an exp (source: https://arxiv.org/abs/2612.44872v1)
  - 0.0396 reported value — In MuJoCo benchmarks evaluated at every tick, a stiffness-only tank ablation violates passivity by $0.0396$ J under joint $K+M$ modulation, whereas our controller reports $0.0000$ J at displayed preci (source: https://arxiv.org/abs/2612.44872v1)
  - 0.0 reported value — In MuJoCo benchmarks evaluated at every tick, a stiffness-only tank ablation violates passivity by $0.0396$ J under joint $K+M$ modulation, whereas our controller reports $0.0000$ J at displayed preci (source: https://arxiv.org/abs/2612.44872v1)
  - 51.2 reported value — In MuJoCo benchmarks evaluated at every tick, a stiffness-only tank ablation violates passivity by $0.0396$ J under joint $K+M$ modulation, whereas our controller reports $0.0000$ J at displayed preci (source: https://arxiv.org/abs/2612.44872v1)
  - 21.8 reported value — In MuJoCo benchmarks evaluated at every tick, a stiffness-only tank ablation violates passivity by $0.0396$ J under joint $K+M$ modulation, whereas our controller reports $0.0000$ J at displayed preci (source: https://arxiv.org/abs/2612.44872v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: control, benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Variable admittance control adjusts collaborative-robot compliance across free motion, contact, and hand-guiding, yet concurrent modulation of virtual stiffness $K_d(t)$ and inertia $M_d(t)$ with fixed-step execution int; Building on continuous-time variable-admittance energy tanks and semi-implicit Euler (SIE) implementations, we derive an exact finite-$Δt$ discrete energy ledger for explicit-damping SIE admittance control with diagonal ; In MuJoCo benchmarks evaluated at every tick, a stiffness-only tank ablation violates passivity by $0.0396$ J under joint $K+M$ modulation, whereas our controller reports $0.0000$ J at displayed precision and preserves $
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
