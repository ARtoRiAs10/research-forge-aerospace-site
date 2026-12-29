# Fixed-order stabilization in the Belgian chocolate problem

- Paper: [2612.44893](https://arxiv.org/abs/2612.44893v1)
- Authors: Qichao Wang, Daoyu Dong
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #26 · Score: 0.3318
- Topics: Guidance, Navigation & Control, Aerodynamics & CFD

## Abstract

For the Belgian chocolate problem with arbitrary proper controllers, we determine the stabilization threshold at every order. At order $2m$ the limiting controllers are selected by comparing ordered binary trees with $m$ leaves. Every even-order maximizer has the factorization proposed by Charles and Boston, up to scaling and reversal. The odd bounds $n>1$ that improve on $n-1$ are $3,5,7$. A common system of real equations and linear inequalities handles both parities. We obtain a two-term expansion of the loss relative to unrestricted order, with an explicit positive coefficient of $n^{-1}$ and a negative coefficient of $n^{-4/3}$. For even $n$ we use $\exp(O(\log^3(n+1)))$ bit operations to construct a list containing every winning tree and an isolated algebraic encoding of the threshold, a controller and the number of winners. The encoding of the threshold and a limiting controller extends to every order. Printing a winning tree and deciding uniqueness take $O(\log^3(n+1))$ additional nonadaptive $\mathsf{PosSLP}$ queries. Our unconditional algorithm for this explicit output takes $2^{O(n)}$ bit operations and polynomial space. We certify a unique winning tree at every even order through $8192$ and at infinitely many larger orders. A positive proportion of sizes are skipped by every linear price on leaves for squared height.

## Summary (pipeline, original wording)

- **Problem:** For the Belgian chocolate problem with arbitrary proper controllers, we determine the stabilization threshold at every order.
- **Method:** At order $2m$ the limiting controllers are selected by comparing ordered binary trees with $m$ leaves.
- **Key result:** At order $2m$ the limiting controllers are selected by comparing ordered binary trees with $m$ leaves.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $2m$; $n>1$; $n-1$
- **Source:** https://arxiv.org/abs/2612.44893v1
- **Key numbers:**
  - 8192 reported value — We certify a unique winning tree at every even order through $8192$ and at infinitely many larger orders. (source: https://arxiv.org/abs/2612.44893v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: efficient, control
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: For the Belgian chocolate problem with arbitrary proper controllers, we determine the stabilization threshold at every order.; At order $2m$ the limiting controllers are selected by comparing ordered binary trees with $m$ leaves.; Every even-order maximizer has the factorization proposed by Charles and Boston, up to scaling and reversal.; We obtain a two-term expansion of the loss relative to unrestricted order, with an explicit positive coefficient of $n^{-1}$ and a negative coefficient of $n^{-4/3}$.; For even $n$ we use $\exp(O(\log^3(n+1)))$ bit operations to construct a list containing every winning tree and an isolated algebraic encoding of the threshold, a controller and the number of winners.; We certify a unique winning tree at every even order through $8192$ and at infinitely many larger orders.
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
