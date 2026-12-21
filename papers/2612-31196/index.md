# Oracle complexity lower bounds for approximating fixed points of weakly contractive $\ell_p$ maps

- Paper: [2612.31196](https://arxiv.org/abs/2612.31196v1)
- Authors: Jelena Diakonikolas, Cristóbal Guzmán, David Martínez-Rubio
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #11 · Score: 0.3030
- Topics: Guidance, Navigation & Control

## Abstract

We prove oracle lower bounds for approximating fixed-point residuals of maps $\mathbf{T}: [0,1]^d \to [0,1]^d$ that are nonexpansive in any fixed $\ell_p$ norm, namely, which satisfy $\|\mathbf{T}(\mathbf{x})-\mathbf{T}(\mathbf{y})\|_p \leq \|\mathbf{x}-\mathbf{y}\|_p$ for some $p \in [1,\infty]$. Our lower bounds establish that, given $ε> 0,$ any possibly randomized algorithm that with constant probability outputs $\widehat{\mathbf{x}}$ such that $\|\mathbf{T}(\widehat{\mathbf{x}})-\widehat{\mathbf{x}}\|_p \leq ε$ must make $Ω\big(\frac{d\log(1/ε)}{\log(d)}\big)$ queries to $\mathbf{T}$ in the worst case, provided $d \ll \mathrm{poly}(1/ε)$. The bounds extend to $(1-γ)$-contractions for $γ<εd^{-1/p}$ and are within a factor $O(\log d)$ of known upper bounds for $p\in\{2,\infty\}$. This answers Chen, Li, and Yannakakis' question on improving $Ω(\log(1/ε))$ lower bounds beyond $\ell_2$.

## Summary (pipeline, original wording)

- **Problem:** We prove oracle lower bounds for approximating fixed-point residuals of maps $\mathbf{T}: [0,1]^d \to [0,1]^d$ that are nonexpansive in any fixed $\ell_p$ norm, namely, which satisfy $\|\mathbf{T}(\mathbf{x})-\mathbf{T}(\mathbf{y})\|_p \leq \|\mathbf{x}-\mathbf{y}\|_p$ for some $p \in [1,\infty]$.
- **Method:** Our lower bounds establish that, given $ε> 0,$ any possibly randomized algorithm that with constant probability outputs $\widehat{\mathbf{x}}$ such that $\|\mathbf{T}(\widehat{\mathbf{x}})-\widehat{\mathbf{x}}\|_p \leq ε$ must make $Ω\big(\frac{d\log(1/ε)}{\log(d)}\big)$ queries to $\mathbf{T}$ in the worst case, provided $d \ll \mathrm{poly}(1/ε)$.
- **Key result:** We prove oracle lower bounds for approximating fixed-point residuals of maps $\mathbf{T}: [0,1]^d \to [0,1]^d$ that are nonexpansive in any fixed $\ell_p$ norm, namely, which satisfy $\|\mathbf{T}(\mathbf{x})-\mathbf{T}(\mathbf{y})\|_p \leq \|\mathbf{x}-\mathbf{y}\|_p$ for some $p \in [1,\infty]$.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $\mathbf{T}: [0,1]^d \to [0,1]^d$; $\ell_p$; $\|\mathbf{T}(\mathbf{x})-\mathbf{T}(\mathbf{y})\|_p \leq \|\mathbf{x}-\mathbf{y}\|_p$
- **Source:** https://arxiv.org/abs/2612.31196v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: We prove oracle lower bounds for approximating fixed-point residuals of maps $\mathbf{T}: [0,1]^d \to [0,1]^d$ that are nonexpansive in any fixed $\ell_p$ norm, namely, which satisfy $\|\mathbf{T}(\mathbf{x})-\mathbf{T}(
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
