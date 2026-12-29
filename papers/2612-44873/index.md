# S2S-Tune: Bridging Numerical Closed-Loop Signals and Control Knowledge for Explainable Tuning of Model Reference Adaptive Control

- Paper: [2612.44873](https://arxiv.org/abs/2612.44873v1)
- Authors: Haoran Zhang, Jiaqi Yue, Chunhui Zhao
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Decades of research and engineering practice in model reference adaptive control (MRAC) have yielded substantial knowledge about interpreting system behavior and improving control performance. However, relating this knowledge, largely expressed in natural language, to numerical closed-loop signals still relies heavily on human expertise. This paper proposes a Signals-to-Semantics framework (S2S-Tune) that automatically generates natural language interpretations and tuning advice for improving MRAC performance. The central idea is to use natural language as a common representation of observed system behavior and existing control knowledge. Specifically, control-performance operators extract numerical facts from closed-loop signals, and these facts are subsequently organized into a hierarchical semantic representation. A pretrained large language model then generates a natural language description of system behavior and a corresponding query for retrieving relevant control knowledge. Performance improvement advice is generated from the retrieved knowledge after its applicability is assessed against numerical facts and design information. A nonlinear simulation validates the ability of S2S-Tune to interpret system behavior and provide appropriate tuning advice. Physical experiments on a DC motor further demonstrate that S2S-Tune can accurately describe the control phenomena reflected in the closed-loop signals and support a gain adjustment that reduces the root-mean-square (RMS) tracking error by 88.7%.

## Summary (pipeline, original wording)

_No summary generated._
