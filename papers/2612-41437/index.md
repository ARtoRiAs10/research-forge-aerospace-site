# RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents

- Paper: [2612.41437](https://arxiv.org/abs/2612.41437v1)
- Authors: Zhexuan Xu, Yuchen Yan, Zuojun Li, Ke Cheng, Changwei Peng, Hao Lin, Chunyang Zhu, Zhen Guo, Zhanpeng Huang, Ranwen Jia, Caizimu Shen, Jialin Zhang, Xu Fu, Lei Ke, Zhijun Chen, Yanghao Li, Wenhao Tang, Wenbo Li, Yinuo Chen, Qi Yao, Ke Yang, Weiyang Wang, Shengbang Liu, Yufan Chen, Haoyang Yu, Tianlin Li, Quanlu Zhang, Boxun Li, Feng Gao, Chao Yu, Yu Wang
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #1 · Score: 0.4347
- Topics: UAV & Autonomy, Aerodynamics & CFD, ML for Flight Dynamics, Guidance, Navigation & Control

## Abstract

Recent advances in robot-use agents (RUAs) show that vision-language models can learn manipulation via online reinforcement learning (RL) without costly teacher demonstrations. Yet scaling tasks within a single simulator still shares one physical model; training across simulators introduces variations in appearance, dynamics, and embodiment that complicate exploration and training, but can improve generalization. We introduce RUA-R1, a generalist RUA trained from Qwen3.8-27B via online RL alone across 13,890 scenarios spanning seven simulators, five physics engines, and ten robot embodiments. To support learning at this scale, RUA-Harness enables cross-embodiment exploration through 3D geometric perception, action chunking, and a shared coordinate frame; RUA-Infra balances asynchronous rollouts despite a 20x episode-duration skew; and DAGPO (Decoupled Asynchronous Group Policy Optimization) pairs asynchronous optimization with a progressive frontier curriculum. Our central finding is that simulator diversity changes how physical generalization scales with experience. At a fixed update budget, training on more simulators improves sample efficiency and transfer. As interaction scales, uniform training in fixed domains plateaus, whereas pairing broader simulator and task coverage with frontier sampling sustains gains across unseen perturbations, simulators, and embodiments. Across LIBERO, LIBERO-PRO, RoboLab-120, and RoboTwin 2.0, RUA-R1 reaches 80.0% average success (+60.1 percentage points over Qwen3.8-27B), achieving 89.0% on LIBERO and 88.3% on zero-shot LIBERO-PRO while preserving general multimodal, math, and coding capabilities. RUA-R1 transfers zero-shot to four single- and dual-arm physical robot platforms, matching GPT-6 Astra in paired trials with up to a 3.1x end-to-end speedup.

## Summary (pipeline, original wording)

- **Problem:** Recent advances in robot-use agents (RUAs) show that vision-language models can learn manipulation via online reinforcement learning (RL) without costly teacher demonstrations.
- **Method:** We introduce RUA-R1, a generalist RUA trained from Qwen3.8-27B via online RL alone across 13,890 scenarios spanning seven simulators, five physics engines, and ten robot embodiments.
- **Key result:** Yet scaling tasks within a single simulator still shares one physical model; training across simulators introduces variations in appearance, dynamics, and embodiment that complicate exploration and training, but can improve generalization.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.41437v1
- **Key numbers:**
  - 27 reported value (B) — We introduce RUA-R1, a generalist RUA trained from Qwen3.8-27B via online RL alone across 13,890 scenarios spanning seven simulators, five physics engines, and ten robot embodiments. (source: https://arxiv.org/abs/2612.41437v1)
  - 13 reported value — We introduce RUA-R1, a generalist RUA trained from Qwen3.8-27B via online RL alone across 13,890 scenarios spanning seven simulators, five physics engines, and ten robot embodiments. (source: https://arxiv.org/abs/2612.41437v1)
  - 890 reported value — We introduce RUA-R1, a generalist RUA trained from Qwen3.8-27B via online RL alone across 13,890 scenarios spanning seven simulators, five physics engines, and ten robot embodiments. (source: https://arxiv.org/abs/2612.41437v1)
  - 20 reported value (x) — To support learning at this scale, RUA-Harness enables cross-embodiment exploration through 3D geometric perception, action chunking, and a shared coordinate frame; RUA-Infra balances asynchronous rol (source: https://arxiv.org/abs/2612.41437v1)
  - 120 reported value — Across LIBERO, LIBERO-PRO, RoboLab-120, and RoboTwin 2.0, RUA-R1 reaches 80.0% average success (+60.1 percentage points over Qwen3.8-27B), achieving 89.0% on LIBERO and 88.3% on zero-shot LIBERO-PRO w (source: https://arxiv.org/abs/2612.41437v1)
  - 2.0 reported value — Across LIBERO, LIBERO-PRO, RoboLab-120, and RoboTwin 2.0, RUA-R1 reaches 80.0% average success (+60.1 percentage points over Qwen3.8-27B), achieving 89.0% on LIBERO and 88.3% on zero-shot LIBERO-PRO w (source: https://arxiv.org/abs/2612.41437v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: existing code lowers adoption cost; +1: practical cues: optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We introduce RUA-R1, a generalist RUA trained from Qwen3.8-27B via online RL alone across 13,890 scenarios spanning seven simulators, five physics engines, and ten robot embodiments.
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
