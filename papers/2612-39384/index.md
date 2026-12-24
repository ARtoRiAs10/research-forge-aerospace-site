# SAIL-JEPA: Bounded Latent Cost Augmentation for Nonlinear Predictive Control of Autonomous Sailboats under Plant Mismatch

- Paper: [2612.39384](https://arxiv.org/abs/2612.39384v1)
- Authors: Cosimo Distante
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

When can a learned forecast change a sailing decision, and does that change improve navigation? SAIL-JEPA uses a joint-embedding predictive architecture to forecast vessel motion over 20\,s for candidate rudder and wingsail flap commands. A physical model screens the commands. A convex quadratic fitted to their forecast scores augments the nonlinear predictive control objective. Bounding its coefficients limits which physical preferences can be reversed before flap trim. In six-degree-of-freedom simulations across 17 routes and ten operating conditions, the complete system completed 168 of 170 missions, compared with 166 for calibrated control. Solver policy and trim also differed. A factorial experiment attributed one coastal recovery to the learned correction. In a separate comparison on 16 routes with a shared solver policy, the physical objective achieved the highest completion rate (86.11\%), followed by joint-embedding (84.72\%) and supervised models (83.80\%). Across 117 jointly completed cases, joint-embedding models reduced pooled passage time by 0.43\% relative to physics. Omitting the offshore training route reversed this difference. The bounded interface makes individual interventions auditable, while the evidence for a navigation benefit remains route dependent.

## Summary (pipeline, original wording)

_No summary generated._
