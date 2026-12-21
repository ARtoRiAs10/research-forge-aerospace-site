# ExecWorld: Sim-Ready World Modeling from Embodied Videos via Task-Execution Feedback

- Paper: [2612.31059](https://arxiv.org/abs/2612.31059v1)
- Authors: Zikai Wang, Zhilu Zhang, Zhixiong Ma, Hongzhi Zhang, Hui Li, Wangmeng Zuo
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #29 · Score: 0.2790
- Topics: Guidance, Navigation & Control, Structures & Composites

## Abstract

Multimodal LLM agents offer a promising paradigm for building simulation-ready worlds from embodied manipulation videos via code synthesis. However, existing agents rely primarily on visual checks, ungrounded self-assessments, or coarse execution signals, making it difficult to validate coupled modeling assumptions and pinpoint error sources. We present ExecWorld, an agentic framework that closes the refinement loop through an iterative execute-feedback-refine cycle. By running both demonstrated and probing manipulation tasks in simulation, ExecWorld extracts structured and quantified feedback across visual consistency, physical validity, and task constraints. This multi-level evidence identifies failure causes and guides targeted revisions to both the world representation and its associated policies. Extensive experiments on the Video2World benchmark demonstrate that ExecWorld achieves a state-of-the-art V2WScore of 68.14 and outperforms existing automated agentic baselines, with substantial gains in physical validity and complex manipulation success.

## Summary (pipeline, original wording)

- **Problem:** However, existing agents rely primarily on visual checks, ungrounded self-assessments, or coarse execution signals, making it difficult to validate coupled modeling assumptions and pinpoint error sources.
- **Method:** We present ExecWorld, an agentic framework that closes the refinement loop through an iterative execute-feedback-refine cycle.
- **Key result:** Extensive experiments on the Video2World benchmark demonstrate that ExecWorld achieves a state-of-the-art V2WScore of 68.14 and outperforms existing automated agentic baselines, with substantial gains in physical validity and complex manipulation success.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** However, existing agents rely primarily on visual checks, ungrounded self-assessments, or coarse execution signals, making it difficult to validate coupled modeling assumptions and pinpoint error sources.
- **Limitations:** However, existing agents rely primarily on visual checks, ungrounded self-assessments, or coarse execution signals, making it difficult to validate coupled modeling assumptions and pinpoint error sources.; This multi-level evidence identifies failure causes and guides targeted revisions to both the world representation and its associated policies.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31059v1
- **Key numbers:**
  - 68.14 reported value — Extensive experiments on the Video2World benchmark demonstrate that ExecWorld achieves a state-of-the-art V2WScore of 68.14 and outperforms existing automated agentic baselines, with substantial gains (source: https://arxiv.org/abs/2612.31059v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We present ExecWorld, an agentic framework that closes the refinement loop through an iterative execute-feedback-refine cycle.; By running both demonstrated and probing manipulation tasks in simulation, ExecWorld extracts structured and quantified feedback across visual consistency, physical validity, and task constraints.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
