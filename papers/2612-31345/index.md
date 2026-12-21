# AuroRUA: Training VLMs into Open-Source Robot-Use Agents with Reflective Fine-Tuning

- Paper: [2612.31345](https://arxiv.org/abs/2612.31345v1)
- Authors: Rui Li, Zexin He, Chengkai Jin, Zhi Hou, Xingang Pan
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #37 · Score: 0.2747
- Topics: UAV & Autonomy, Guidance, Navigation & Control, Aerodynamics & CFD

## Abstract

While proprietary vision-language models (VLMs) have demonstrated remarkable performance in robot manipulation, the recipe for training a corresponding open-source robot-use agent remains an open question. To this end, we present AuroRUA, a robot-use agent trained with a proper harness and an effective self-training scheme. We design a harness comprising a complementary toolset, offering alternative perception and execution solutions in challenging tasks while remaining simple to learn. We further propose reflective fine-tuning (ReF$^2$T), a reflection-guided self-training method that improves the agent by learning from its own mistake-recovery trajectories. Unlike unguided self-exploration from the beginning of a task, ReF$^2$T guides the agent on both where to explore, by resuming exploration from the turn at the root of the failure, and how to explore, by leveraging reflections from an audit agent to discover more promising solutions. This enables more effective and targeted learning from failures. Trained with LIBERO assets in pure simulation with a single Franka arm, AuroRUA generalizes effectively to real-world unseen objects and tasks, using previously unseen AgileX Piper single-arm and bimanual setups. Quantitatively, AuroRUA achieves an 80.9% success rate on all four suites of LIBERO-PRO, with better generalization on ManiSkill3 than prior methods. Additionally, AuroRUA executes 5-50$\times$ faster than prior methods with extensive reasoning.

## Summary (pipeline, original wording)

- **Problem:** While proprietary vision-language models (VLMs) have demonstrated remarkable performance in robot manipulation, the recipe for training a corresponding open-source robot-use agent remains an open question.
- **Method:** To this end, we present AuroRUA, a robot-use agent trained with a proper harness and an effective self-training scheme.
- **Key result:** We further propose reflective fine-tuning (ReF$^2$T), a reflection-guided self-training method that improves the agent by learning from its own mistake-recovery trajectories.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** While proprietary vision-language models (VLMs) have demonstrated remarkable performance in robot manipulation, the recipe for training a corresponding open-source robot-use agent remains an open question.; We design a harness comprising a complementary toolset, offering alternative perception and execution solutions in challenging tasks while remaining simple to learn.; Unlike unguided self-exploration from the beginning of a task, ReF$^2$T guides the agent on both where to explore, by resuming exploration from the turn at the root of the failure, and how to explore, by leveraging reflections from an audit agent to discover more promising solutions.
- **Datasets:** none
- **Equations (LaTeX):** $^2$; $^2$; $\times$
- **Source:** https://arxiv.org/abs/2612.31345v1
- **Key numbers:**
  - 80.9 reported value (%) — Quantitatively, AuroRUA achieves an 80.9% success rate on all four suites of LIBERO-PRO, with better generalization on ManiSkill3 than prior methods. (source: https://arxiv.org/abs/2612.31345v1)
  - 50 reported value — Additionally, AuroRUA executes 5-50$\times$ faster than prior methods with extensive reasoning. (source: https://arxiv.org/abs/2612.31345v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: design, fast, open-source
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: To this end, we present AuroRUA, a robot-use agent trained with a proper harness and an effective self-training scheme.; We design a harness comprising a complementary toolset, offering alternative perception and execution solutions in challenging tasks while remaining simple to learn.; We further propose reflective fine-tuning (ReF$^2$T), a reflection-guided self-training method that improves the agent by learning from its own mistake-recovery trajectories.; Unlike unguided self-exploration from the beginning of a task, ReF$^2$T guides the agent on both where to explore, by resuming exploration from the turn at the root of the failure, and how to explore, by leveraging refle
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
