# Subgradient Methods for a Class of Simple Bilevel Fractional Programs

- Paper: [2612.39451](https://arxiv.org/abs/2612.39451v1)
- Authors: Tipsuda Arunrat, Nimit Nimana
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #36 · Score: 0.3097
- Topics: Orbital Mechanics

## Abstract

In this paper, we consider a class of simple bilevel fractional optimization problems in which the outer-level objective is a fractional function with a convex numerator and a concave denominator, and the inner-level objective is convex. We introduce an iterative method that performs separate subgradient steps on the numerator and the denominator of the outer-level objective and on the inner-level objective, without solving any subproblem at each iteration. Under suitable assumptions, we show that a subsequence of the generated sequence converges to an optimal solution. Under additional assumptions, such as weak sharp minima of the inner-level problem or strong convexity of the outer-level problem, we further prove that the entire sequence converges, and we obtain an improved convergence rate for the inner-level function values. In the case where the numerator of the outer-level objective is strongly convex, we also obtain a tighter upper bound on the outer-level function values and show that, with a modified stepsize, the generated sequence converges to the unique solution without requiring the constraint set to be bounded. Moreover, we extend the proposed method to the finite-sum-of-ratios setting within a federated framework togeter with an incremental tecnique and derive upper bounds on the objective gaps at both levels. Finally, we present a numerical example to demonstrate the efficiency of the proposed method.

## Summary (pipeline, original wording)

- **Problem:** In this paper, we consider a class of simple bilevel fractional optimization problems in which the outer-level objective is a fractional function with a convex numerator and a concave denominator, and the inner-level objective is convex.
- **Method:** In this paper, we consider a class of simple bilevel fractional optimization problems in which the outer-level objective is a fractional function with a convex numerator and a concave denominator, and the inner-level objective is convex.
- **Key result:** Under additional assumptions, such as weak sharp minima of the inner-level problem or strong convexity of the outer-level problem, we further prove that the entire sequence converges, and we obtain an improved convergence rate for the inner-level function values.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** In this paper, we consider a class of simple bilevel fractional optimization problems in which the outer-level objective is a fractional function with a convex numerator and a concave denominator, and the inner-level objective is convex.; Under suitable assumptions, we show that a subsequence of the generated sequence converges to an optimal solution.; Under additional assumptions, such as weak sharp minima of the inner-level problem or strong convexity of the outer-level problem, we further prove that the entire sequence converges, and we obtain an improved convergence rate for the inner-level function values.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.39451v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: In this paper, we consider a class of simple bilevel fractional optimization problems in which the outer-level objective is a fractional function with a convex numerator and a concave denominator, and the inner-level obj; We introduce an iterative method that performs separate subgradient steps on the numerator and the denominator of the outer-level objective and on the inner-level objective, without solving any subproblem at each iterati; Under suitable assumptions, we show that a subsequence of the generated sequence converges to an optimal solution.; Under additional assumptions, such as weak sharp minima of the inner-level problem or strong convexity of the outer-level problem, we further prove that the entire sequence converges, and we obtain an improved convergenc; In the case where the numerator of the outer-level objective is strongly convex, we also obtain a tighter upper bound on the outer-level function values and show that, with a modified stepsize, the generated sequence con; Moreover, we extend the proposed method to the finite-sum-of-ratios setting within a federated framework togeter with an incremental tecnique and derive upper bounds on the objective gaps at both levels.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
