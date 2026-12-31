# ICLDuo: Dual-System Robotic In-Context Learning via Human-to-Robot Video Translation

- Paper: [2612.48670](https://arxiv.org/abs/2612.48670v1)
- Authors: Ziyu Wei, Ziqin Wang, Liyao Wang, Yulu Gao, Bo Wang, Zhigang Li, Si Liu
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Recently, human demonstration videos have gained attention in robot learning for their ability to capture hand-object interactions at scale. A promising application is robotic in-context learning, where videos provide richer task specifications than language alone. However, end-to-end policies often require costly human-robot video pairs with action labels, while agent-based systems can lose motion detail when converting demonstrations into text or action plans. We introduce ICLDuo, a dual-system framework for robotic in-context learning that comprises two modules. Given the robot's initial observation, ICLDuo-Brain translates a human demonstration into a scene-aligned robot reference video, while ICLDuo-Act uses this reference and live observations to jointly predict future frames and action chunks. Separating video translation from action prediction allows Brain to learn from human-robot video pairs and Act from robot video-action trajectories. We also introduce SceneDuo, a dataset with multiple tasks sharing the same initial scene, to encourage demonstration following. On seven unseen RoboTwin tasks, ICLDuo achieves $60.05\%$ mean success, exceeding the strongest baseline by $13.10$ percentage points. On three real-world tasks evaluating grounding, trajectory understanding, and instruction following, it improves success over the strongest baseline by $40.0$, $10.0$, and $33.3$ percentage points, respectively. Ablations show complementary pretraining gains and benefits of robot-video conditioning over text and direct human-video inputs.

## Summary (pipeline, original wording)

_No summary generated._
