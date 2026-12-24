# Learning to Dynamically Ground Human Demonstrations for In-Context Robot Learning

- Paper: [2612.39232](https://arxiv.org/abs/2612.39232v1)
- Authors: Qi Shao, Guangyan Chen, Pengyu Shen, Zichen Zhou, Xiaofan Li, Mingyu Zhang, Yi Yang, Yufeng Yue
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Enabling robots to acquire new skills without extensive task-specific data collection and retraining is a central goal of general-purpose robotic manipulation. In-context robot learning from a single human video offers a promising approach, but inadequate human-robot correspondences and redundant demonstration context limit its effectiveness. To address these challenges, we propose Dynamic In-Context Grounding (DIG), a framework that grounds human demonstrations in robot execution. Our data generation pipeline integrates motion retargeting, reference-based progress alignment, and 4D Gaussian scene rendering to generate visually diverse human-robot demonstrations with task and progress correspondences. From self-collected 6,388 human videos, the pipeline generates 191,621 paired demonstrations that provide consistent supervision across visual variations to support robust in-context robot learning. Building on this dataset, DIG learns to predict reference positions corresponding to subsequent robot states. These predictions dynamically update a local demonstration window, providing stage-relevant context for action generation as execution progresses. We further introduce the Human-to-Robot In-Context Transfer Benchmark (HIT-Bench), unifying simulation and real-world evaluation with shared tasks, corresponding objects, and source human demonstrations. Seen and unseen task evaluations jointly assess task generalization and skill transfer across visual and embodiment differences. Experiments show absolute success-rate gains over the strongest baseline of 21.3% in simulation and 30.6% in the real world on tasks unseen during training.

## Summary (pipeline, original wording)

_No summary generated._
