# Boosting Your Confidence with Gradient Clipping under Heavy-Tailed Noise

- Paper: [2612.51181](https://arxiv.org/abs/2612.51181v1)
- Authors: Junchi Yang
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

A small average gradient norm along an optimization trajectory gives little guidance on which iterate to return. For smooth nonconvex objectives, we give high-probability guarantees for clipped stochastic gradient descent when the noise has a bounded conditional $p$th central moment, $1<p\le2$. With known $p$, clipping one gradient per update bounds the average squared gradient norm by $O(T^{-2(p-1)/(3p-2)})$ at fixed confidence. The stepsize and threshold depend only on $p$ and the query budget $T$. Verification with fresh samples identifies an iterate at the corresponding gradient-norm rate. Two further methods select an iterate during training. The first clips a robust estimate formed from a sliding window of batch means and stores one vector per batch in the window. The second decreases the batch size and checks an iterate with a fresh large batch whenever the preliminary gradient norm halves. Without knowing $p$, it returns an iterate with gradient norm $\widetilde O(T^{-(p-1)/(3p-2)})$ at fixed confidence.

## Summary (pipeline, original wording)

_No summary generated._
