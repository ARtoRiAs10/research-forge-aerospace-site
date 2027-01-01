# Generalization Under Imperfect Geometry: An Empirical Study of LLM-Based Robot Coding Agents

- Paper: [2612.51095](https://arxiv.org/abs/2612.51095v1)
- Authors: Qingxiang Zhu, Junjie Lu, Chuheng Zhang, Yaowei Zheng, Chonghan Liu, Ge Zhang
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Code-based robot-use agents (RUAs) have achieved high success rates on manipulation benchmarks ranging from tabletop grasping to complex kitchen tasks. Humans continuously adjust their reach by observing their hands as they approach an object. In contrast, many RUAs rely on grasp points computed from depth measurements and camera calibration, making them vulnerable to sensor errors and degraded visual inputs in real-world settings. In this work, we investigate the robustness of GPT-based RUAs to unreliable spatial information in simulated manipulation tasks. We find that these agents can successfully complete tasks even when target coordinates are missing or systematically biased. Across all four levels of camera translation bias, models with higher clean success rates also achieved higher success rates under bias. Both Astra models outperformed SOL, especially at the largest offset. At reduced image resolutions, GPT 6.2 Astra retains much of its performance. Our analysis suggests that this robustness may stem from a strategy of approaching targets through shorter, incremental movements, allowing the agent to observe the gripper more frequently and correct its trajectory through visual feedback.

## Summary (pipeline, original wording)

_No summary generated._
