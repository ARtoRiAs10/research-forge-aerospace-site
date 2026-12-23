# Optimal Oracle Complexity across All Dimensions with Quadratic Work per Iteration

- Paper: [2612.37288](https://arxiv.org/abs/2612.37288v1)
- Authors: Mark Obozov, Alexander Gasnikov
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #57 · Score: 0.2858
- Topics: Guidance, Navigation & Control

## Abstract

How many queries does convex minimization require when dimension and accuracy vary together? For an $L$-smooth convex function with a minimizer within distance $D$ of the start, let $K=D\sqrt{L/δ}$ for target error $δ$. We obtain matching bounds of order $1+n\log(1+K/n)$ for one plus the minimax query count. Under $μ$-strong convexity with $L/μ\ge2$, the dimension becomes $\min\{n,\sqrt{L/μ}\}$. A distribution on nested cubes gives the lower bounds for randomized algorithms receiving exact values and gradients. A deterministic cutting-plane method attains these rates with $O(n^2)$ arithmetic operations per internal iteration. We give corresponding results for separation and Lipschitz minimization, and analyze certificates, noisy cuts and exact value queries. For feasibility in $[-R,R]^n$ with target inradius $\varepsilon$, let $\ell=\log(R/\varepsilon)$. For $\ell\ge C_0\log n$, we propose a deterministic lower bound of $Ω(n^2\ell\min\{n,\ell\})$ on scalar work plus $n$ times the query count against a fixed separation oracle. With free preprocessing this online bound is tight. For $\ell\ge n$, the lower bound gives a partial resolution of the Jiang-Lee-Song-Wong conjecture in our scalar model.

## Summary (pipeline, original wording)

- **Problem:** How many queries does convex minimization require when dimension and accuracy vary together?
- **Method:** For $\ell\ge C_0\log n$, we propose a deterministic lower bound of $Ω(n^2\ell\min\{n,\ell\})$ on scalar work plus $n$ times the query count against a fixed separation oracle.
- **Key result:** We obtain matching bounds of order $1+n\log(1+K/n)$ for one plus the minimax query count.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $-smooth convex function with a minimizer within distance$; $of the start, let$; $for target error$
- **Source:** https://arxiv.org/abs/2612.37288v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 2/5 — baseline: potential for adaptation is plausible but unverified
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We obtain matching bounds of order $1+n\log(1+K/n)$ for one plus the minimax query count.; We give corresponding results for separation and Lipschitz minimization, and analyze certificates, noisy cuts and exact value queries.; For $\ell\ge C_0\log n$, we propose a deterministic lower bound of $Ω(n^2\ell\min\{n,\ell\})$ on scalar work plus $n$ times the query count against a fixed separation oracle.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
