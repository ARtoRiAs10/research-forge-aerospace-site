# Pivot-rule-agnostic finite Gomory methods for pure- and mixed-integer linear optimization

- Paper: [2612.37582](https://arxiv.org/abs/2612.37582v1)
- Authors: Jon Lee
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Gomory's finite cutting-plane methods order the solutions of a mixed- or pure-integer linear program lexicographically, and solve a sequence of linear programs with the lexicographic rule for choosing the leaving variable, which orders the basic solutions totally (thus preventing cycling), by the same order. Bland-type pivoting rules also prevent cycling, but they order the basic solutions only partially, and it is natural to seek a finite Gomory method that uses them. In Gomory's method, the lexicographic order amounts to perturbing the linear programs with a fixed sequence of vectors, one for each variable. We make the sequence adaptive, which decouples the lexicographic ordering of the integer solutions from the prevention of cycling. A new vector is added only when the current ones are all integral at the optimal solution, and the later vectors are removed when the optimal value of an earlier objective changes. Each perturbed linear program may then be solved by any LP algorithm that finds an optimal basis, for example, the primal simplex algorithm with Bland's rule. We prove finiteness for pure- and mixed-integer programs, in the mixed-integer case without assuming integral data, and give a family of examples in fixed dimension on which every fixed order of the coordinates needs exponentially many cuts, while the adaptive perturbation needs at most two. Our experiments, in exact arithmetic and with provably finite pivoting rules (not meant to compete with state-of-the-art mixed-integer solvers), measure what adaptive perturbations gain.

## Summary (pipeline, original wording)

_No summary generated._
