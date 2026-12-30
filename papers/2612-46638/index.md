# Minimax-Optimal Root Finding for Monotone Concave Functions

- Paper: [2612.46638](https://arxiv.org/abs/2612.46638v1)
- Authors: Jiulin Wang, Hanzhi Chen, Yong Xia
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We study scalar root finding for concave decreasing functions with slope magnitudes bounded away from zero and infinity. Each exact query returns the function value and one supergradient. Given a bound on the initial error, we determine the minimax error rates after $n$ queries among deterministic methods with unrestricted memory and arbitrary scalar outputs. Without assuming differentiability, the minimax error is $\exp(-n\log n+O(n))$. Under uniform local Hölder smoothness of order $s\in(1,4]$, it is $\exp(-Θ(p_s^n))$, where $p_s=s$ for $s\le2$ and $p_s=1+\sqrt{s-1}$ for $s>2$. Classical Newton iteration attains these rates precisely for $s\le2$. A single safeguarded method based on two-point inverse Hermite interpolation attains all these rates without knowing $s$. Its queries may cross the root while it retains a certified upper bound. Given the slope and initial error bounds, the method certifies the requested accuracy of this upper bound. For each fixed $1<s\le4$, this costs at most a constant number of queries beyond the minimax budget. In fractional programming, the upper bound is the best observed feasible ratio. We prove matching lower bounds on its objective gap for problems with a convex numerator and a positive linear denominator when each query returns a parametric minimizer.

## Summary (pipeline, original wording)

_No summary generated._
