# The Value of Information and the Distributionally Robust Solution

- Paper: [2612.39687](https://arxiv.org/abs/2612.39687v1)
- Authors: Kevin-Martin Aigner, Martin Betz, Florian Rösel, Lars Weidner
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Distributionally robust optimization (DRO) minimizes the worst-case expected cost over an ambiguity set. Solving it can be expensive, and whether its decision improves on the nominal decision, which is optimal for an estimated distribution, is unclear beforehand. We ask how much replacing the nominal decision lowers its worst-case expected cost, and how much knowing the true distribution is worth. We formulate DRO versions of classical quantities of stochastic programming and arrange them in a taxonomy by the information available. The amount by which the worst-case expected cost of the nominal decision exceeds its nominal cost decomposes into three nonnegative parts: the gain from switching to the DRO decision, the gain from knowing the true distribution, and a part caused by the ambiguity set alone. Without solving the DRO problem, we bound the first part using stochastic problems. The second part limits how tight these bounds can be. Using minimax theorems and stochastic orders, we give conditions under which it vanishes, so that a single stochastic problem has the same optimal value as the DRO problem. At a tolerance of 1 percent of nominal cost, our tests avoid a DRO solve in 314 of 320 synthetic capacity planning runs and are faster in 288. On published models, they avoid it in 158 of 162 unit commitment runs but are faster in only 24. In facility location, they are faster in 13 of 26 runs, including all six in which the DRO solve misses the tolerance within the time limit.

## Summary (pipeline, original wording)

_No summary generated._
