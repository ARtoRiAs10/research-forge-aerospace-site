# CarryMPC: CBF-Based Nonlinear MPC for Cooperative Humanoid Loco-Manipulation

- Paper: [2612.51062](https://arxiv.org/abs/2612.51062v1)
- Authors: Ruturaj S. Sambhus, Dohyeon Kim, Kaveh Akbari Hamed
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

This paper presents CarryMPC, a nonlinear model predictive control (NMPC) framework based on control barrier functions (CBFs) for cooperative loco-manipulation by two humanoid robots carrying a shared payload with both hands. The robots and payload are modeled as a networked kinematic system with rigid grasp constraints, which the proposed discrete-time model preserves exactly. Using only a payload reference, a centralized NMPC coordinates the pelvis and hand motions of both robots, while CBFs promote obstacle avoidance for the payload, hands, and bases, as well as feasible arm postures. Local reinforcement learning-based whole-body controllers track the resulting commands. Experiments on two Unitree G1 humanoids demonstrate undisturbed payload tracking with mean horizontal errors below 2.5 cm, recovery from strong pushes, and transportation over, under, and around obstacles without a path planner. The NMPC achieves a success rate of 75% over 20 random obstacle layouts in simulation, compared with 10% for a one-step CBF-based quadratic program, with an 89% reduction in average RMS payload position error. Simulation ablation studies show the role of the main CBF types and demonstrate robustness to unmodeled payloads of up to 8 kg and command delays of up to 200 ms. The formulation also extends to three humanoids in simulation.

## Summary (pipeline, original wording)

_No summary generated._
