# Higher-Order Expansions and Bias Correction for Entropic Self-Transport

- Paper: [2612.51171](https://arxiv.org/abs/2612.51171v1)
- Authors: Alex Kokot, Marina Meila, Alex Luedtke
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #39 · Score: 0.3364
- Topics: Aerodynamics & CFD

## Abstract

Entropic optimal transport from a distribution to itself (self-EOT) has recently been used to estimate densities, scores and diffusion operators. We compare these estimators with their classical Gaussian kernel counterparts by expanding the self-EOT potential $f_\varepsilon$ as the regularization parameter $\varepsilon$ tends to zero. For squared Euclidean cost and a sufficiently regular density $ρ$ on $\mathbb R^d$, we prove \[ f_\varepsilon=-\frac{\varepsilon d}{4}\log(π\varepsilon) -\frac{\varepsilon}{2}\logρ -\frac{\varepsilon^2}{8}\frac{Δ\sqrtρ}{\sqrtρ} +o_{L^2(ρ)}(\varepsilon^2). \] The quadratic term gives the leading bias of the density estimator proportional to $e^{-2f_\varepsilon/\varepsilon}$. For a standard Gaussian, self-EOT halves the leading density and score biases relative to Gaussian kernel estimation at matched bandwidths. For other densities, the kernel estimates can be more accurate locally. Under stronger regularity assumptions on $ρ$, we extend the expansion to any fixed order. Since the cubic term vanishes, Richardson extrapolation of the self-EOT log density at just two bandwidths gives $O(\varepsilon^3)$ errors in density and score. For diffusion operators, extrapolation yields approximations of any prescribed order. For any fixed $m\ge1$, we approximate $f_\varepsilon$ to within $O(\varepsilon^{m+1})$ in $L^2(ρ)$ using $m$ symmetric Sinkhorn updates, each requiring one Gaussian convolution. For empirical inputs, the discrepancy between computed and prescribed marginals bounds the potential error and gives a stopping rule.

## Summary (pipeline, original wording)

- **Problem:** Entropic optimal transport from a distribution to itself (self-EOT) has recently been used to estimate densities, scores and diffusion operators.
- **Method:** We compare these estimators with their classical Gaussian kernel counterparts by expanding the self-EOT potential $f_\varepsilon$ as the regularization parameter $\varepsilon$ tends to zero.
- **Key result:** For squared Euclidean cost and a sufficiently regular density $ρ$ on $\mathbb R^d$, we prove \[ f_\varepsilon=-\frac{\varepsilon d}{4}\log(π\varepsilon) -\frac{\varepsilon}{2}\logρ -\frac{\varepsilon^2}{8}\frac{Δ\sqrtρ}{\sqrtρ} +o_{L^2(ρ)}(\varepsilon^2).
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Under stronger regularity assumptions on $ρ$, we extend the expansion to any fixed order.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $f_\varepsilon$; $\varepsilon$; $on$; $f_\varepsilon=-\frac{\varepsilon d}{4}\log(π\varepsilon) -\frac{\varepsilon}{2}\logρ -\frac{\varepsilon^2}{8}\frac{Δ\sqrtρ}{\sqrtρ} +o_{L^2(ρ)}(\varepsilon^2).$
- **Source:** https://arxiv.org/abs/2612.51171v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We compare these estimators with their classical Gaussian kernel counterparts by expanding the self-EOT potential $f_\varepsilon$ as the regularization parameter $\varepsilon$ tends to zero.; For squared Euclidean cost and a sufficiently regular density $ρ$ on $\mathbb R^d$, we prove \[ f_\varepsilon=-\frac{\varepsilon d}{4}\log(π\varepsilon) -\frac{\varepsilon}{2}\logρ -\frac{\varepsilon^2}{8}\frac{Δ\sqrtρ}{; Under stronger regularity assumptions on $ρ$, we extend the expansion to any fixed order.; For any fixed $m\ge1$, we approximate $f_\varepsilon$ to within $O(\varepsilon^{m+1})$ in $L^2(ρ)$ using $m$ symmetric Sinkhorn updates, each requiring one Gaussian convolution.
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
