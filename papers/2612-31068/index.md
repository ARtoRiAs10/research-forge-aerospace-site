# From Episodic to Continual Robot-Use Agents for Long-Horizon Mobile Manipulation

- Paper: [2612.31068](https://arxiv.org/abs/2612.31068v1)
- Authors: Chenxin Ma, Xin Liu, Hao Jing, Zhihao Zhang, Zeyu Zhang, Ziyuan Jiao
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #40 · Score: 0.2843
- Topics: Guidance, Navigation & Control, Aerodynamics & CFD, UAV & Autonomy

## Abstract

General-purpose robot-use agents (RUAs) offer a flexible way to perform mobile manipulation by composing perception and control skills through tool interfaces without task-specific pipelines. However, conventional RUAs remain episodic: turn-based, request-response interaction decouples agent reasoning from continuous perception, asynchronous execution, and persistent physical state. When sequential mobile manipulation tasks arrive online without prior knowledge of future goals, this mismatch causes excessive decision overhead, redundant physical travel, and cross-task failures. To move from episodic to continual RUAs without changing the model or robot executor, we identify complementary roles of interaction continuity and persistent experience reuse in reducing agent-side overhead and improving physical execution efficiency. We realize both through a persistent agent-robot runtime that couples shared spatial access, agent-directed proactive coordination, and evidence-backed memory over a common world state. Across three scenes with eight sequentially issued tasks each, our runtime raises completion from 91.7% to 99.2% while cutting responses by 62.3%, tokens by 77.9%, and travel by 27.5% over conventional tool use. Under fresh-session resets, our memory backend reaches 95.0% completion (vs. 85.0% and 87.5% with adapted 3D-Mem and DovSG backends) while cutting travel by 25.3%-25.8% and tokens by 27.2%-36.1%, and shows initial transfer to multi-target lifelong navigation on HabitatGS.

## Summary (pipeline, original wording)

- **Problem:** However, conventional RUAs remain episodic: turn-based, request-response interaction decouples agent reasoning from continuous perception, asynchronous execution, and persistent physical state.
- **Method:** However, conventional RUAs remain episodic: turn-based, request-response interaction decouples agent reasoning from continuous perception, asynchronous execution, and persistent physical state.
- **Key result:** Across three scenes with eight sequentially issued tasks each, our runtime raises completion from 91.7% to 99.2% while cutting responses by 62.3%, tokens by 77.9%, and travel by 27.5% over conventional tool use.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, conventional RUAs remain episodic: turn-based, request-response interaction decouples agent reasoning from continuous perception, asynchronous execution, and persistent physical state.; When sequential mobile manipulation tasks arrive online without prior knowledge of future goals, this mismatch causes excessive decision overhead, redundant physical travel, and cross-task failures.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31068v1
- **Key numbers:**
  - 91.7 reported value (%) — Across three scenes with eight sequentially issued tasks each, our runtime raises completion from 91.7% to 99.2% while cutting responses by 62.3%, tokens by 77.9%, and travel by 27.5% over conventiona (source: https://arxiv.org/abs/2612.31068v1)
  - 99.2 reported value (%) — Across three scenes with eight sequentially issued tasks each, our runtime raises completion from 91.7% to 99.2% while cutting responses by 62.3%, tokens by 77.9%, and travel by 27.5% over conventiona (source: https://arxiv.org/abs/2612.31068v1)
  - 62.3 reported value (%) — Across three scenes with eight sequentially issued tasks each, our runtime raises completion from 91.7% to 99.2% while cutting responses by 62.3%, tokens by 77.9%, and travel by 27.5% over conventiona (source: https://arxiv.org/abs/2612.31068v1)
  - 77.9 reported value (%) — Across three scenes with eight sequentially issued tasks each, our runtime raises completion from 91.7% to 99.2% while cutting responses by 62.3%, tokens by 77.9%, and travel by 27.5% over conventiona (source: https://arxiv.org/abs/2612.31068v1)
  - 27.5 reported value (%) — Across three scenes with eight sequentially issued tasks each, our runtime raises completion from 91.7% to 99.2% while cutting responses by 62.3%, tokens by 77.9%, and travel by 27.5% over conventiona (source: https://arxiv.org/abs/2612.31068v1)
  - 95.0 reported value (%) — Under fresh-session resets, our memory backend reaches 95.0% completion (vs. (source: https://arxiv.org/abs/2612.31068v1)

## Buildability

- Method family: kalman_navigation
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (kalman_navigation)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (kalman_navigation); +1: practical cues: control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: General-purpose robot-use agents (RUAs) offer a flexible way to perform mobile manipulation by composing perception and control skills through tool interfaces without task-specific pipelines.; To move from episodic to continual RUAs without changing the model or robot executor, we identify complementary roles of interaction continuity and persistent experience reuse in reducing agent-side overhead and improvin; We realize both through a persistent agent-robot runtime that couples shared spatial access, agent-directed proactive coordination, and evidence-backed memory over a common world state.; Across three scenes with eight sequentially issued tasks each, our runtime raises completion from 91.7% to 99.2% while cutting responses by 62.3%, tokens by 77.9%, and travel by 27.5% over conventional tool use.; 85.0% and 87.5% with adapted 3D-Mem and DovSG backends) while cutting travel by 25.3%-25.8% and tokens by 27.2%-36.1%, and shows initial transfer to multi-target lifelong navigation on HabitatGS.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template kalman_navigation
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
