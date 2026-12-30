# ECoRetarget: Edge-based Coordinated Retargeting via Receding Horizon Optimization

- Paper: [2612.46631](https://arxiv.org/abs/2612.46631v1)
- Authors: Xiaozihua Li, Haoze Li, Mingming Zhang, Jun Zhang
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Humanoid retargeting must preserve object and environment interactions while satisfying geometric constraints and coordinating motion. Laplacian averaging may obscure individual edge errors, while frame-wise methods limit temporal coordination. We therefore present Edge-based Coordinated Retargeting (ECoRetarget), which directly penalizes relative displacement errors along interaction edges and jointly optimizes robot configurations over overlapping receding horizons. Elastic feasibility restoration handles infeasible initializations; multiplier-guided adaptive horizon expansion revisits earlier frames as needed. On subsets successfully processed by OmniRetarget, ECoRetarget reduces interaction mesh loss by 32.4% on LaFAN1 and 14.3% on OMOMO. Across 4,421 OMOMO sequences, edge-based matching reduces mean wrist position and orientation errors by 8.7% and 17.7% versus Laplacian matching under matched fixed-window settings. With feasible initialization, all 77 LaFAN1 sequences and 92.24% of OMOMO sequences satisfy evaluated constraints throughout. Unitree G1 experiments demonstrate reference motions for reinforcement-learning-based elevated-box jumping and basketball manipulation.

## Summary (pipeline, original wording)

_No summary generated._
