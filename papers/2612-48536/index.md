# A sieving technique for exploiting solution sparsity in HPR-LP

- Paper: [2612.48536](https://arxiv.org/abs/2612.48536v1)
- Authors: Kaihuang Chen, Defeng Sun, Yancheng Yuan, Guojun Zhang, Xiangyu Zhang, Xinyuan Zhao
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

In this paper, we propose a sieving technique to accelerate HPR-LP, an implementation of the Halpern Peaceman-Rachford (HPR) method for solving large-scale linear programs (LPs). The proposed technique exploits solution sparsity to reduce the computational cost per iteration. Specifically, we use intermediate HPR outputs to form reduced LPs for subsequent iterations by temporarily fixing selected variables at their bounds or removing selected constraints with zero multipliers. We prove that even when the reduced LPs are infeasible or unbounded, sieving preserves convergence and the nonergodic $O(1/k)$ bound on the Karush-Kuhn-Tucker (KKT) residual of the original LP, where $k$ counts both full and sieved steps. Numerical experiments on three benchmark collections show that incorporating sieving into HPR-LP-C yields overall speedups ranging from $2.26\times$ to $7.17\times$, measured by the shifted geometric mean of solve times, with a maximum speedup of $30.53\times$.

## Summary (pipeline, original wording)

_No summary generated._
