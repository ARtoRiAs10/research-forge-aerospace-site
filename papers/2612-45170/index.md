# Regime-Adaptive Tensor Methods under Gradient-Dependent Higher-Order Smoothness

- Paper: [2612.45170](https://arxiv.org/abs/2612.45170v1)
- Authors: Ewsey Obzherin, Alexander Gasnikov, Dmitry Kamzolov
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #48 · Score: 0.3070
- Topics: Guidance, Navigation & Control

## Abstract

We consider regularized tensor methods for minimizing a smooth function bounded below. We assume that the variation of the derivative of order $p$ along a segment is controlled by a coefficient that depends on the gradient norm at its starting point. The Tensor-Adaptive Regime Method (TARA) uses this coefficient to regularize the Taylor model, recovering a gradient step at $p=1$ and cubic Newton at $p=2$. When the gradient-dependent term dominates, we obtain an $O(\varepsilon^{-(p+1-α)/p})$ stationarity bound, where $α$ is the exponent of the gradient norm. For affine dependence this gives $O(\varepsilon^{-1})$ at every order. When the constant term dominates, we recover the classical $O(\varepsilon^{-(p+1)/p})$ bound. We bound the number of returns to the first regime and the total number of iterates above any positive gradient tolerance. In particular, the gradient norms converge to zero. For convex objectives with bounded initial level sets we prove an $O(N^{-p})$ objective gap after $N$ steps. For strongly convex objectives, exact steps with $p\ge2$ eventually satisfy a model stability condition and attain local order at least $p$ in gradient norm. We extend the regime analysis to Hoelder continuous derivatives of order $p$. Explicit families of smooth functions attain the affine far and classical near exponents for exact steps. Numerical experiments illustrate both regimes and the effect of adaptive regularization.

## Summary (pipeline, original wording)

- **Problem:** We consider regularized tensor methods for minimizing a smooth function bounded below.
- **Method:** We assume that the variation of the derivative of order $p$ along a segment is controlled by a coefficient that depends on the gradient norm at its starting point.
- **Key result:** The Tensor-Adaptive Regime Method (TARA) uses this coefficient to regularize the Taylor model, recovering a gradient step at $p=1$ and cubic Newton at $p=2$.
- **Claimed novelty:** We bound the number of returns to the first regime and the total number of iterates above any positive gradient tolerance.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** We consider regularized tensor methods for minimizing a smooth function bounded below.; We assume that the variation of the derivative of order $p$ along a segment is controlled by a coefficient that depends on the gradient norm at its starting point.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $p=1$; $p=2$; $O(\varepsilon^{-(p+1-α)/p})$
- **Source:** https://arxiv.org/abs/2612.45170v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient, control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We consider regularized tensor methods for minimizing a smooth function bounded below.; We assume that the variation of the derivative of order $p$ along a segment is controlled by a coefficient that depends on the gradient norm at its starting point.; The Tensor-Adaptive Regime Method (TARA) uses this coefficient to regularize the Taylor model, recovering a gradient step at $p=1$ and cubic Newton at $p=2$.; When the gradient-dependent term dominates, we obtain an $O(\varepsilon^{-(p+1-α)/p})$ stationarity bound, where $α$ is the exponent of the gradient norm.; When the constant term dominates, we recover the classical $O(\varepsilon^{-(p+1)/p})$ bound.; We bound the number of returns to the first regime and the total number of iterates above any positive gradient tolerance.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
