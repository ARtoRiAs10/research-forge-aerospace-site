# I-Init: IMU-Only Initialization for Learning Inertial Odometry

- Paper: [2612.51123](https://arxiv.org/abs/2612.51123v1)
- Authors: Weison Huang, Xiang Fei, Junyi Geng, Wenshan Wang, Sebastian Scherer, Yuheng Qiu
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

State initialization in simultaneous localization and mapping (SLAM) typically relies on exteroceptive sensors or ground-truth states. However, exteroceptive sensors might fail under challenging conditions, such as aggressive motion, geometry degradation, and poor illumination. Inertial Measurement Units (IMU) are robust to environmental changes. This motivates a fundamental question: Can the state be initialized using only IMU? We present I-Init, an IMU-only method that initializes the gravity direction, velocity, and gyroscope bias during motion. I-Init leverages a unified Transformer-based Motion Network that predicts body-frame velocity and roll and pitch from IMU measurements. The same predictions serve both initialization and odometry. I-Init achieves comparable accuracy with visual-inertial methods. On EuRoC, I-Init achieves a higher initialization success rate, 95% versus VINS-Mono's 51%. It also attains a lower average gravity-direction error than VINS-Mono (1.45 degree versus 1.61 degree). On EuRoC, Blackbird, and TLIO, odometry initialized by I-Init stays within 0.07~m absolute trajectory error of ground-truth-initialized odometry.

## Summary (pipeline, original wording)

_No summary generated._
