# Variable Bregman proximal gradient algorithms and applications

- Paper: [2612.40860](https://arxiv.org/abs/2612.40860v1)
- Authors: Mahesh Chandra Mukkamala, Peter Ochs
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We consider problems whose smooth part contains squared bilinear couplings $\langle r,b\rangle^2$, where $r$ and $b$ depend linearly on two different blocks of variables. Such couplings arise in the Ambrosio--Tortorelli (AT) approximation of the Mumford--Shah functional and in matrix factorization, and their gradients are not Lipschitz continuous. Bregman proximal gradient methods with a fixed kernel can handle them, but the kernel must dominate the curvature on the whole domain, which leads to large quartic terms, short steps and coupled subproblems. We construct anchor-dependent kernels that majorize such couplings globally, follow their curvature at the current iterate, and are separable in the two blocks. To use them, we study variable Bregman proximal gradient methods with a fixed kernel scale or a scale chosen by backtracking, which contain the method of \cite{ACCPS2026} for convex nonsmooth terms as a special case, and prove global convergence to a critical point also for nonconvex nonsmooth terms. On Poisson image reconstruction with AT edge regularization and on $\ell_0$-regularized nonnegative matrix factorization, both variable-kernel methods reach lower objective values than Bregman proximal gradient with a fixed kernel, and the backtracking variant also reaches lower values than alternating block methods.

## Summary (pipeline, original wording)

_No summary generated._
