# Nonsymmetric Orthogonal Trace Optimization: Strong NP-Hardness and a Sharp Two-Thirds Range Guarantee

- Paper: [2612.46844](https://arxiv.org/abs/2612.46844v1)
- Authors: Zhaoyang Yuan, Yong Xia
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We study the maximization of $\operatorname{tr}(AXBX^\top)$ over the real orthogonal group, where $A$ and $B$ are real square matrices of the same order. Decomposing $A$ and $B$ into their symmetric and skew-symmetric parts yields a sum of two trace terms that can be maximized separately by spectral methods. If either matrix is symmetric, the skew-symmetric term vanishes and eigenvalue rearrangement gives the exact maximum. When both matrices are nonsymmetric, we prove strong NP-hardness by a reduction from unweighted Max-Cut. We then develop a deterministic spectral algorithm that uses the method of conditional expectations to select a maximizer of each term. The algorithm returns the candidate with the larger value of the original objective. We prove that the algorithm achieves at least $2/3$ of the maximum possible improvement over the minimum feasible value. The same guarantee holds when the minimum and maximum objective values are taken over the standard semidefinite relaxation with both row and column orthogonality constraints. The algorithm does not require solving this relaxation. Finally, we construct a family of pairs of nonsymmetric $4\times4$ matrices for which both approximation ratios approach $2/3$ simultaneously. This remains true even if we maximize the original objective over the union of the two sets of maximizers. Thus $2/3$ is sharp under both measures for the class of algorithms that return a maximizer of either term.

## Summary (pipeline, original wording)

_No summary generated._
