# Weighted Multi-Robot Patrolling: Constant-Factor Approximations on Trees

- Paper: [2612.48944](https://arxiv.org/abs/2612.48944v1)
- Authors: Soroush Sahraei, Li-Hsuan Chen, Shang-En Huang, Hao-Tsung Yang
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We consider the weighted min-max latency multi-robot patrolling problem. Given $n$ sites, each with a weight $w_v > 0$, and $k$ robots, a patrolling schedule specifies the trajectory of each robot over an infinite time horizon. The latency $L_v$ of a site $v$ is the supremum of the lengths of time intervals during which no robot visits $v$, and the objective is to minimize the maximum weighted latency $\max_v w_v L_v$. For tree metrics, we give a polynomial-time $(2k^2+5k+1)$-approximation and, for every $\varepsilon\in(0,1]$, a $(28k-12+\varepsilon)$-approximation with running time polynomial in the input length and $1/\varepsilon$. To our knowledge, these are the first approximation algorithms for weighted tree instances whose approximation factors depend only on $k$ and not on the aspect ratio $ρ= w_{\max}/w_{\min}$. Compared with the $O(k(1+\logρ))$ guarantees of Chen, Hung, and Klasing (AAIM 2024), the second bound removes the dependence on $ρ$ while keeping a linear dependence on $k$; in particular, both bounds yield a constant-factor approximation on trees for every fixed number of robots. We give two complementary results. First, we prove that weighted patrolling on trees is strongly NP-hard for every fixed $k \ge 1$, even when all weights and edge lengths are polynomially bounded. Second, on a path, for fixed $k$ and $\varepsilon \in (0,1]$, we obtain a $(4+\varepsilon)$-approximation with running time polynomial in the number of sites, the aspect ratio, $1/\varepsilon$, and the input bit length, improving the previous factor of $12$ for weighted one-dimensional instances from WAFR 2021.

## Summary (pipeline, original wording)

_No summary generated._
