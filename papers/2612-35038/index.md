# Measuring progress in embodied AI for autonomous scientific experimentation

- Paper: [2612.35038](https://arxiv.org/abs/2612.35038v1)
- Authors: Yuming Fu, Yiming Luo, Lirong Zeng, Feifei Chen, Jiahao Tang, Yixuan Ye, Linjie Li, Yang Bai, Haochen Han, Wenci Xin, Xuehao Tian, Weijia Wu, Alex Jinpeng Wang
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #27 · Score: 0.2883
- Topics: Guidance, Navigation & Control, UAV & Autonomy

## Abstract

Artificial intelligence advances scientific discovery along two disconnected tracks: computational AI scientists reasoning over literature and code, and self-driving laboratories built on bespoke automation. Can embodied agents execute a prescribed experiment and produce the evidence needed to answer its scientific question? Here we introduce LabAtlas, a physics-grounded benchmark of 45 reproducible simulated experiments across eight disciplines, pairing functional instruments, physical-chemical process models and diverse robots with independent verification. Evaluating eight frontier coding agents reveals a clear execution-evidence gap. The leading system completes 57.8% of protocols (26 of 45). On protocols requiring observations, 29.6% of trials meeting all object-handling and apparatus-control criteria lack at least one required observation. The gap persists in 20.0% of trials that also meet all applicable sample-processing criteria. Even trials with identical partial scores can differ in whether they yield the measurements needed to answer the scientific question. Pooling successes across all eight agents increases coverage from 26 to 29 protocols. Evaluating autonomous experimentation therefore requires tracking both the steps agents complete and the evidence their actions produce.

## Summary (pipeline, original wording)

- **Problem:** Artificial intelligence advances scientific discovery along two disconnected tracks: computational AI scientists reasoning over literature and code, and self-driving laboratories built on bespoke automation.
- **Method:** Here we introduce LabAtlas, a physics-grounded benchmark of 45 reproducible simulated experiments across eight disciplines, pairing functional instruments, physical-chemical process models and diverse robots with independent verification.
- **Key result:** Here we introduce LabAtlas, a physics-grounded benchmark of 45 reproducible simulated experiments across eight disciplines, pairing functional instruments, physical-chemical process models and diverse robots with independent verification.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35038v1
- **Key numbers:**
  - 45 reported value — Here we introduce LabAtlas, a physics-grounded benchmark of 45 reproducible simulated experiments across eight disciplines, pairing functional instruments, physical-chemical process models and diverse (source: https://arxiv.org/abs/2612.35038v1)
  - 57.8 reported value (%) — The leading system completes 57.8% of protocols (26 of 45). (source: https://arxiv.org/abs/2612.35038v1)
  - 26 reported value — The leading system completes 57.8% of protocols (26 of 45). (source: https://arxiv.org/abs/2612.35038v1)
  - 45 reported value — The leading system completes 57.8% of protocols (26 of 45). (source: https://arxiv.org/abs/2612.35038v1)
  - 29.6 reported value (%) — On protocols requiring observations, 29.6% of trials meeting all object-handling and apparatus-control criteria lack at least one required observation. (source: https://arxiv.org/abs/2612.35038v1)
  - 20.0 reported value (%) — The gap persists in 20.0% of trials that also meet all applicable sample-processing criteria. (source: https://arxiv.org/abs/2612.35038v1)

## Buildability

- Method family: kalman_navigation
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (kalman_navigation)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (kalman_navigation); +1: practical cues: control, benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Here we introduce LabAtlas, a physics-grounded benchmark of 45 reproducible simulated experiments across eight disciplines, pairing functional instruments, physical-chemical process models and diverse robots with indepen; Evaluating autonomous experimentation therefore requires tracking both the steps agents complete and the evidence their actions produce.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template kalman_navigation
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
