# FastWhirl: Accelerating and Stabilizing Policy Learning for In-Hand Manipulation

- Paper: [2612.39492](https://arxiv.org/abs/2612.39492v1)
- Authors: Jiaju Yin, Ke Zhang, Jie Tan, Lixin Xu, Renjing Xu
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Dexterous in-hand manipulation policies enable robots to reorient objects without setting them down, a skill needed in everyday tasks such as flipping a pencil to use its eraser. Many existing methods rely on model-free reinforcement learning, but training a policy this way can take hours even for a single object. We present FastWhirl, a pipeline for fast and stable policy learning that uses a differentiable hand-object world model to trace how finger commands affect object motion over several steps. Rapid changes in contact can cause gradients to explode, so we recompute finger positions and velocities relative to the object's surface and clip gradients at each predicted step. To improve generalization to unseen objects, we train the policy with two world models and give more weight to the lower predicted return. On a single NVIDIA RTX 5090, FastWhirl reaches a 90% goal success rate in simulation after 28.7 minutes of single-object training and 3.09 hours of multi-object training. Our universal policy transfers zero-shot from simulation to a physical robotic hand and reliably reorients objects of different shapes.

## Summary (pipeline, original wording)

_No summary generated._
