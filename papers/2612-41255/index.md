# On Finite Identification in PDHG for Linear Programming

- Paper: [2612.41255](https://arxiv.org/abs/2612.41255v1)
- Authors: Tianhao Liu, Haihao Lu, Dongdong Ge
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We resolve an open question about finite identification in the primal-dual hybrid gradient method (PDHG) for linear programming. With fixed step sizes, every primal variable that converges to zero reaches it in finitely many iterations and stays there. The difficulty arises at degenerate indices, where the dual slack also tends to zero. Using a new proof framework based on generating functions, we show that once PDHG identifies all strictly complementary indices, both quantities remain exactly zero at every degenerate index. This gives an example of finite identification without the nondegeneracy assumption typically used in proofs based on partial smoothness. After identification, PDHG reduces to solving a fixed linear system. The resulting bound on the local linear convergence rate is independent of the global sharpness constant and helps explain the rapid convergence observed in practice. For infeasible or unbounded problems, the PDHG basis still stabilizes in finite time.

## Summary (pipeline, original wording)

_No summary generated._
