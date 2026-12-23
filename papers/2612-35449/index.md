# DexWLA: Scaling Embodied Foundation Models for Agentic Dexterous Manipulation

- Paper: [2612.35449](https://arxiv.org/abs/2612.35449v1)
- Authors: Sharpa, :, Shuai Chen, Yiming Chen, Yiyang Chen, Zhongxi Chen, Zhijie Deng, Xiaoyang Du, Haotian He, Xiao Huang, Jiachun Jin, Jiacheng Li, Yaping Li, Zhanhui Lin, Xiangcheng Liu, Zhihong Liu, Haonan Wang, Yiqing Wang, Xiaoqian Wu, Ziheng Xi, Xiao Xia, Wei Xiao, Congsheng Xu, Yi Yang, Mingzhe Ye, Wenchao Yue, Qi Zhang, Zhisheng Zheng, Jianbo Zhou, Zetong Zhou
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #54 · Score: 0.2863
- Topics: Guidance, Navigation & Control, Aerodynamics & CFD

## Abstract

Agentic robotics extends the capabilities of vision-language models (VLMs) from the digital realm to the physical world. However, directly relying on VLMs for physical execution often incurs high computational overhead and leads to open-loop control, which is particularly problematic in dexterous manipulation. We advocate for a two-level architecture for agentic dexterous manipulation, with a general-purpose VLM for semantic reasoning and an embodied foundation model for reactive physical control, and instantiate the latter as a Dexterous World-Language-Action (DexWLA) model. We design DexWLA around three core capabilities: (i) multi-granularity instruction following with diverse linguistic and visual prompts, (ii) heterogeneous data integration, from egocentric videos to teleoperated tactile recordings, and (iii) omni-world modeling with privileged information about physical dynamics across modalities. We also develop an agentic harness to connect DexWLA with the VLM through multimodal prompts and a critic, for real-time human-robot interaction and closed-loop recovery. As we scale egocentric video pre-training to 32k hours, DexWLA shows a more favorable scaling law on dexterous hand tasks than on parallel-jaw gripper tasks, with success rate gains 2.4x as large under matched downstream supervision. In simulation, DexWLA achieves state-of-the-art results on MoMaInf Kitchen10 with the 22-DoF Sharpa W01 hand, as well as Bench2Dex, DexJoCo, and RoboCasa-GR1. On the real-world Sharpa North platform, DexWLA runs at 25 Hz, achieves 65% zero-shot success rate on 10 diverse tasks, and outperforms the strongest baselines by up to 35% on 6 contact-rich tasks after fine-tuning. Our agentic system reacts to user interruptions in 146.6 ms on average. In a puzzle game with external disturbances, it completes 92.1% of puzzles, whereas a Code as Policy baseline completes only 55.6%.

## Summary (pipeline, original wording)

- **Problem:** However, directly relying on VLMs for physical execution often incurs high computational overhead and leads to open-loop control, which is particularly problematic in dexterous manipulation.
- **Method:** We design DexWLA around three core capabilities: (i) multi-granularity instruction following with diverse linguistic and visual prompts, (ii) heterogeneous data integration, from egocentric videos to teleoperated tactile recordings, and (iii) omni-world modeling with privileged information about physical dynamics across modalities.
- **Key result:** As we scale egocentric video pre-training to 32k hours, DexWLA shows a more favorable scaling law on dexterous hand tasks than on parallel-jaw gripper tasks, with success rate gains 2.4x as large under matched downstream supervision.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, directly relying on VLMs for physical execution often incurs high computational overhead and leads to open-loop control, which is particularly problematic in dexterous manipulation.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35449v1
- **Key numbers:**
  - 32 reported value — As we scale egocentric video pre-training to 32k hours, DexWLA shows a more favorable scaling law on dexterous hand tasks than on parallel-jaw gripper tasks, with success rate gains 2.4x as large unde (source: https://arxiv.org/abs/2612.35449v1)
  - 2.4 reported value (x) — As we scale egocentric video pre-training to 32k hours, DexWLA shows a more favorable scaling law on dexterous hand tasks than on parallel-jaw gripper tasks, with success rate gains 2.4x as large unde (source: https://arxiv.org/abs/2612.35449v1)
  - 22 reported value — In simulation, DexWLA achieves state-of-the-art results on MoMaInf Kitchen10 with the 22-DoF Sharpa W01 hand, as well as Bench2Dex, DexJoCo, and RoboCasa-GR1. (source: https://arxiv.org/abs/2612.35449v1)
  - 25 reported value — On the real-world Sharpa North platform, DexWLA runs at 25 Hz, achieves 65% zero-shot success rate on 10 diverse tasks, and outperforms the strongest baselines by up to 35% on 6 contact-rich tasks aft (source: https://arxiv.org/abs/2612.35449v1)
  - 65 reported value (%) — On the real-world Sharpa North platform, DexWLA runs at 25 Hz, achieves 65% zero-shot success rate on 10 diverse tasks, and outperforms the strongest baselines by up to 35% on 6 contact-rich tasks aft (source: https://arxiv.org/abs/2612.35449v1)
  - 10 reported value — On the real-world Sharpa North platform, DexWLA runs at 25 Hz, achieves 65% zero-shot success rate on 10 diverse tasks, and outperforms the strongest baselines by up to 35% on 6 contact-rich tasks aft (source: https://arxiv.org/abs/2612.35449v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: real-time, design, control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We advocate for a two-level architecture for agentic dexterous manipulation, with a general-purpose VLM for semantic reasoning and an embodied foundation model for reactive physical control, and instantiate the latter as; We design DexWLA around three core capabilities: (i) multi-granularity instruction following with diverse linguistic and visual prompts, (ii) heterogeneous data integration, from egocentric videos to teleoperated tactile; We also develop an agentic harness to connect DexWLA with the VLM through multimodal prompts and a critic, for real-time human-robot interaction and closed-loop recovery.; As we scale egocentric video pre-training to 32k hours, DexWLA shows a more favorable scaling law on dexterous hand tasks than on parallel-jaw gripper tasks, with success rate gains 2.4x as large under matched downstream; On the real-world Sharpa North platform, DexWLA runs at 25 Hz, achieves 65% zero-shot success rate on 10 diverse tasks, and outperforms the strongest baselines by up to 35% on 6 contact-rich tasks after fine-tuning.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
