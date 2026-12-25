# Linear-Time Projection onto the $\ell_{1,\infty}$ Norm Ball

- Paper: [2612.41356](https://arxiv.org/abs/2612.41356v1)
- Authors: Laurent Condat
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We consider the Euclidean projection of a matrix of size $n\times m$ onto the $\ell_{1,\infty}$ norm ball, that is, onto the set of matrices for which the sum, over the rows, of the largest absolute value in each row is at most a prescribed radius. This operation is a basic building block for structured sparsity in machine learning and signal processing. For exact algorithms, that is, algorithms that return the projection after a finite number of steps, the best worst-case complexity bound known so far is $O(nm\log(nm))$. We propose an exact algorithm whose worst-case complexity is $O(nm)$, which is optimal. The algorithm is a two-level breakpoint search: at every round, a weighted median of row-wise pivots is tested, which allows us to discard a constant fraction of the elements still under consideration, while the rows that are completely resolved are aggregated into a single affine function.

## Summary (pipeline, original wording)

_No summary generated._
