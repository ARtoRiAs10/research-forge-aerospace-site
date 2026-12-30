# SPECTRA: Stochastic Proximal-Gradient with Explicit Certification for Stationarity, Restarts, and Adaptivity

- Paper: [2612.46784](https://arxiv.org/abs/2612.46784v1)
- Authors: Mert Gürbüzbalaban, Mustafa A. Kutbay, N. Serhat Aybat
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Complexity guarantees for stochastic nonconvex optimization typically bound the expected stationarity residual of a randomly selected iterate; they do not certify the point actually returned. To minimize the sum of a smooth, possibly nonconvex expectation and a proper closed convex function, we develop SPECTRA, a restart-and-certify framework that separates candidate generation from certification. A generator produces candidates by stochastic proximal-gradient steps, using estimates of the unknown smoothness and variance constants. A validator tests each candidate on fresh samples, with a preassigned share of the failure budget $\bar p$; after repeated rejections, both estimates increase geometrically. Under abstract conditions on both components, SPECTRA stops almost surely, and its output has proximal-gradient residual at most $\varepsilon$ with probability at least $1-\bar p$. With SPECTRA, the expected number of stochastic gradient evaluations, including validation, is $O(\varepsilon^{-4}+\varepsilon^{-2}\log(1/\bar p))$ with fixed batches and, under mean-square smoothness, $O(\varepsilon^{-3}+\varepsilon^{-2}\log(1/\bar p))$ with variance reduction. For bounded noise, these bounds hold for two sequential validators: a Bennett-type sample-variance test and a new empirical Bernstein test that, given a range bound, adapts its sample size to the local variance. Both extend to unbounded noise under a sub-Gaussian tail condition. With exact gradients, we recover the $O(\varepsilon^{-2})$ rate. We illustrate certified stopping on a synthetic problem, with and without $\ell_1$ regularization, and in training comment-moderation classifiers on real data; in both settings, variance reduction lowered the median total cost per certified run.

## Summary (pipeline, original wording)

_No summary generated._
