# AgenDexGrasp: Universal Dexterous Grasping with Agent-Learned Skills

- Paper: [2612.37328](https://arxiv.org/abs/2612.37328v1)
- Authors: Xin Fei, Yuhong Chen, Jiawei Li, Yijie Liao, Jiajin Wu, Zhuowei Liang, Rui Yang, Yijie Gu, Zhaoyu Mu, Zixuan Liu, Lin Shao
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #36 · Score: 0.2941
- Topics: Guidance, Navigation & Control, UAV & Autonomy, Aerodynamics & CFD, Structures & Composites

## Abstract

Despite substantial progress in dexterous grasping, existing approaches remain largely task-specific, requiring extensive engineering across tasks, environments, and robot embodiments. We present AgenDexGrasp, a unified framework for general-purpose dexterous grasping that enables autonomous skill acquisition, reuse, and transfer. Built on a shared infrastructure for perception, control, simulation, and verification, AgenDexGrasp employs a coding agent to develop and refine a library of closed-loop code policies through iterative code generation and simulation feedback. The resulting library covers general, conditional, functional, dynamic, tiny and flat object, multi-object, and bimanual grasping, as well as grasping in dense clutter and confined spaces. Through geometry-conditioned code policies, AgenDexGrasp enables a single policy per task to generalize zero-shot to unseen hands, arms, and mounting configurations, with optional lightweight few-shot adaptation.

## Summary (pipeline, original wording)

- **Problem:** Despite substantial progress in dexterous grasping, existing approaches remain largely task-specific, requiring extensive engineering across tasks, environments, and robot embodiments.
- **Method:** We present AgenDexGrasp, a unified framework for general-purpose dexterous grasping that enables autonomous skill acquisition, reuse, and transfer.
- **Key result:** Through geometry-conditioned code policies, AgenDexGrasp enables a single policy per task to generalize zero-shot to unseen hands, arms, and mounting configurations, with optional lightweight few-shot adaptation.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Despite substantial progress in dexterous grasping, existing approaches remain largely task-specific, requiring extensive engineering across tasks, environments, and robot embodiments.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.37328v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We present AgenDexGrasp, a unified framework for general-purpose dexterous grasping that enables autonomous skill acquisition, reuse, and transfer.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
