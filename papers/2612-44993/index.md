# PACT: Learning Perceptive Humanoid Traversal through Contact and Path Composition

- Paper: [2612.44993](https://arxiv.org/abs/2612.44993v1)
- Authors: Yoontae Cho, Junhyek Han, Beomjoon Kim
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #53 · Score: 0.2980
- Topics: UAV & Autonomy, Aerodynamics & CFD, ML for Flight Dynamics

## Abstract

To work in human environments, humanoid robots must traverse scenes that constrain the whole body, such as ladders, hurdle courses, and windows. Since such traversal is hard to learn from a sparse task reward, tracking demonstrations with reinforcement learning has emerged as a promising alternative. However, demonstrations are scene-specific and costly, and policies trained on a few generalize poorly to unseen geometries. To address this, we propose Path and Contact for Traversal (PACT), which generates new reference motions for many training scenes from a few demonstrations. It builds on the intuition that motions in such scenes share which types of scene parts the hands and feet touch, in what order, and how the body moves near them. Given a scene with labeled parts, PACT first composes short demonstrated contact sequences and optimizes the contact locations. It then predicts the hand, foot, and root paths between contacts with a scene-conditioned direction field learned from the demonstrations. Lastly, whole-body inverse kinematics turns the contacts and paths into reference motions. Policies trained on these new references generalize to unseen scenes, including those requiring longer contact sequences than demonstrated. We validate our system by transferring the perceptive policies to a real Unitree G1.

## Summary (pipeline, original wording)

- **Problem:** However, demonstrations are scene-specific and costly, and policies trained on a few generalize poorly to unseen geometries.
- **Method:** To address this, we propose Path and Contact for Traversal (PACT), which generates new reference motions for many training scenes from a few demonstrations.
- **Key result:** We validate our system by transferring the perceptive policies to a real Unitree G1.
- **Claimed novelty:** To address this, we propose Path and Contact for Traversal (PACT), which generates new reference motions for many training scenes from a few demonstrations.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, demonstrations are scene-specific and costly, and policies trained on a few generalize poorly to unseen geometries.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.44993v1

## Buildability

- Method family: kalman_navigation
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (kalman_navigation); +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (kalman_navigation)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: To address this, we propose Path and Contact for Traversal (PACT), which generates new reference motions for many training scenes from a few demonstrations.; Given a scene with labeled parts, PACT first composes short demonstrated contact sequences and optimizes the contact locations.; It then predicts the hand, foot, and root paths between contacts with a scene-conditioned direction field learned from the demonstrations.; We validate our system by transferring the perceptive policies to a real Unitree G1.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template kalman_navigation
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
