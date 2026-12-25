# Closed-Loop Decision-Focused Learning for Model Predictive Control of Hybrid Energy Storage in AI Data Centers

- Paper: [2612.40849](https://arxiv.org/abs/2612.40849v1)
- Authors: Qichao Cao, Lidong Guo, Zongnan Jiang, Changqing Wang, Bo Zeng
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Artificial intelligence data centers are expanding rapidly, and their load fluctuations can stress grid infrastructure. A hybrid energy storage system (HESS) can help smooth grid import by using load predictions to schedule charging and discharging through model predictive control (MPC). However, load predictors are often trained independently of control, and lower prediction error does not necessarily reduce operating cost. To combine the two processes, we propose closed-loop decision-focused learning (DFL) for MPC of HESS. A predictor is trained to minimize realized operating costs, accounting for how predictions affect executed control actions and, through state evolution, subsequent dispatch decisions. We replace the mixed-integer dispatch problem with a convex quadratic program (CQP) obtained by relaxing charge--discharge constraints and adding an auxiliary energy upper bound. Under sufficient cost-weight conditions, the CQP has a unique optimal point which satisfies charge--discharge complementarity. We derive a conservative mapping of this dispatch policy for backward propagation through the closed loop and a computable bound on the CQP's optimal-value gap to the original formulation. Simulations using held-out GPU power traces from MIT Supercloud show that DFL achieves a significant reduction in the mean realized dispatch cost relative to a predictor trained with mean squared error.

## Summary (pipeline, original wording)

_No summary generated._
