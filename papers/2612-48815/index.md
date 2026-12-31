# Dual-Sim: Interlocked Physical-Generative World Simulator for Robotic Manipulation

- Paper: [2612.48815](https://arxiv.org/abs/2612.48815v1)
- Authors: Chen Gao, Ke Jin, Yuhang Zheng, Xiangrun Meng, Tianye Zhou, Zekai Huang, Jiayi Luo, Jingxiang Guo, Weize Li, Yujie Zang, Wei Huang, Xiaobin Hu, Yue Liao, Shuicheng Yan
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Action-conditioned video world models, i.e., world simulators, predict future videos of a robot executing given actions, offering a photorealistic environment for robotic manipulation. However, three limitations remain in existing methods: (1) generated robot motion gradually drifts from the given actions over long horizons; (2) each new embodiment requires a separately fine-tuned model; and (3) the proprioceptive state needed for policy training and evaluation is missing or inaccurate. In contrast, a physics simulator explicitly computes robot kinematics and states for any specified embodiment, naturally compensating for these limitations. To this end, we present Dual-Sim, a world simulator that interlocks a physics simulator with a generative simulator, combining the former's kinematic fidelity with the latter's visual realism. Specifically, Dual-Sim casts world prediction as a conditional transport from simulated kinematics to the target video and proprioceptive state. This transport is learned by a video-state Mixture-of-Transformers, whose video and state experts exchange features along a shared flow to predict both modalities jointly. We further propose kinematic seeding, which replaces the Gaussian flow source with a noisy inversion of the simulated kinematics, so that the generative simulator refines the robot and completes the scene rather than imagining the future from scratch. Dual-Sim surpasses existing methods in long-horizon action following, zero-shot cross-embodiment generalization, and proprioceptive state accuracy. Closed-loop experiments further demonstrate its utility for real-world policy evaluation and training data generation.

## Summary (pipeline, original wording)

_No summary generated._
