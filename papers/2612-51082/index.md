# The Weight of Intelligence: How Many Experts Does a Robot Need?

- Paper: [2612.51082](https://arxiv.org/abs/2612.51082v1)
- Authors: Zaijia Yang, Chuanrui Zhang, Dikai Liu, Lu Shi, Ruihua Zhang, Duomin Wang, Ziwei Wang
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #15 · Score: 0.3807
- Topics: Guidance, Navigation & Control

## Abstract

Large language models (LLMs) are a promising path to general robots: as robot-use agents (RUAs), they take on new tasks without any robot-specific training. The capable ones, however, are very large. DeepSeek V4.1 Flash 1214 has 763 billion parameters, and even its 1-bit version needs 140 GB of GPU memory, too much for a workstation GPU. We argue that this size is needed for training, not for deployment: once a large model is trained well, a single task such as operating a robot uses only a part of it, and the rest can be deleted. We test this on Mixture-of-Experts (MoE) models. We record which experts a model selects while it controls a robot, and delete the rarely selected ones without any retraining. We call the pruned model WoI-RUA: the Weight of Intelligence (WoI) model for robot-use agents. Without two thirds of its experts, DeepSeek operates the robot almost as well as before: its success rate over 500 simulated episodes goes from 57.6% to 56.0%. It now needs only 51 GB of GPU memory. Across six open models and more than 10,000 simulated episodes, at least half of the experts can be deleted. The pruned DeepSeek also works in another simulator and on a real robot. Finally, the pruned 1-bit DeepSeek runs on a single 32 GB RTX 5090 at 60 tokens per second, which brings large models within reach as local robot-use agents.

## Summary (pipeline, original wording)

- **Problem:** The capable ones, however, are very large.
- **Method:** The capable ones, however, are very large.
- **Key result:** DeepSeek V4.1 Flash 1214 has 763 billion parameters, and even its 1-bit version needs 140 GB of GPU memory, too much for a workstation GPU.
- **Claimed novelty:** Large language models (LLMs) are a promising path to general robots: as robot-use agents (RUAs), they take on new tasks without any robot-specific training.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** The capable ones, however, are very large.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.51082v1
- **Key numbers:**
  - 1214 reported value — DeepSeek V4.1 Flash 1214 has 763 billion parameters, and even its 1-bit version needs 140 GB of GPU memory, too much for a workstation GPU. (source: https://arxiv.org/abs/2612.51082v1)
  - 763 reported value — DeepSeek V4.1 Flash 1214 has 763 billion parameters, and even its 1-bit version needs 140 GB of GPU memory, too much for a workstation GPU. (source: https://arxiv.org/abs/2612.51082v1)
  - 140 reported value (GB) — DeepSeek V4.1 Flash 1214 has 763 billion parameters, and even its 1-bit version needs 140 GB of GPU memory, too much for a workstation GPU. (source: https://arxiv.org/abs/2612.51082v1)
  - 500 reported value — Without two thirds of its experts, DeepSeek operates the robot almost as well as before: its success rate over 500 simulated episodes goes from 57.6% to 56.0%. (source: https://arxiv.org/abs/2612.51082v1)
  - 57.6 reported value (%) — Without two thirds of its experts, DeepSeek operates the robot almost as well as before: its success rate over 500 simulated episodes goes from 57.6% to 56.0%. (source: https://arxiv.org/abs/2612.51082v1)
  - 56.0 reported value (%) — Without two thirds of its experts, DeepSeek operates the robot almost as well as before: its success rate over 500 simulated episodes goes from 57.6% to 56.0%. (source: https://arxiv.org/abs/2612.51082v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: control, deploy
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: We argue that this size is needed for training, not for deployment: once a large model is trained well, a single task such as operating a robot uses only a part of it, and the rest can be deleted.; We test this on Mixture-of-Experts (MoE) models.; We record which experts a model selects while it controls a robot, and delete the rarely selected ones without any retraining.; We call the pruned model WoI-RUA: the Weight of Intelligence (WoI) model for robot-use agents.; Finally, the pruned 1-bit DeepSeek runs on a single 32 GB RTX 5090 at 60 tokens per second, which brings large models within reach as local robot-use agents.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
