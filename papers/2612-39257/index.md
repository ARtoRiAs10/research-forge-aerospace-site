# Binary Identification of FIR Systems under Nonstationary Noise with Unknown Distributions

- Paper: [2612.39257](https://arxiv.org/abs/2612.39257v1)
- Authors: Jian Guo, Ying Wang, Wenchao Xue, Yanlong Zhao, Ji-Feng Zhang
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

This paper studies the identification of stochastic finite impulse response (FIR) systems from binary observations under unknown and possibly nonstationary noise distributions. Unknown noise distributions prevent direct computation of the conditional probabilities of binary observations, while a fixed threshold generally obscures the sign of the prediction error. Under a conditional median assumption, the true parameter remains optimal for binary prediction even when the noise distributions vary over time. We therefore construct a maximum-score estimator that maximizes the proportion of correct binary predictions without specifying or estimating the noise distributions. Combining geometric arguments with martingale concentration inequalities, we establish strong consistency and an almost sure parameter error bound of $O((\log(n+1)/n)^{1/3})$, where $n$ is the sample size. The analysis requires no temporal independence, stationarity, mixing, or moment conditions on the noise. We prove that computing the maximum-score estimator is NP-hard when the FIR order is part of the input. Nevertheless, a single recursive update per observation achieves the same almost sure convergence rate up to logarithmic factors. The recursive algorithm combines CHKS smoothing with a proximal gradient step and uses only the latest observation and the previous estimate. We establish a mean-square error bound of $O(n^{-2/3})$ and an almost sure squared error bound of $o(n^{-2/3}(\log n)^{1+\varepsilon})$ for any $\varepsilon>0$. In an application to building thermal systems, the recursive algorithm achieves a test accuracy of $98.37\%$, outperforming all competing methods, including those that assume specific noise distributions or use continuous output measurements.

## Summary (pipeline, original wording)

_No summary generated._
