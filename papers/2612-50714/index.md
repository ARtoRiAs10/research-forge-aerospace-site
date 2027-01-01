# Component complexity of proximal descent-ascent for stochastic compositional minimax optimization

- Paper: [2612.50714](https://arxiv.org/abs/2612.50714v1)
- Authors: Mengyao Zhang, Jia Wu, Shiqi Zheng
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We study stochastic compositional minimax problems with convex regularizers. The outer function may be nonconvex in its first argument and is concave in the dual variable. We analyze the corrected stochastic compositional proximal gradient (CSCPG) method, which uses the same estimate of the inner expectation for both primal and dual updates. By separating the initial tracking error from accumulated sampling noise, we show that unit batches suffice from initialization onward if each tracking sample can be evaluated at two successive iterates. We measure stationarity using the Moreau envelope of the regularized primal value function. At a uniformly sampled primal iterate, we bound the expected squared norm of the envelope gradient by the square of the tolerance $ε$. Given a uniform variance bound $σ_y^2$ for the stochastic dual gradient at the tracked input, CSCPG achieves this guarantee in $\mathcal O(ε^{-6}+σ_y^2ε^{-8})$ component evaluations. The bound reduces to $\mathcal O(ε^{-6})$ when the dual noise standard deviation is at most proportional to the tolerance. Experiments show the correction reduces median tracking error in random function learning and predictive performance varies across four datasets in deep AUC maximization.

## Summary (pipeline, original wording)

_No summary generated._
