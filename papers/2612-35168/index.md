# When Visual Signals Fade: Detecting Failures in Vision-Language-Action Models

- Paper: [2612.35168](https://arxiv.org/abs/2612.35168v1)
- Authors: Xutao Wen, Qianyu Ye, Jingxi Lin, Kai Zhang, Weihao Zhao, Kunyang Lin, Ping Luo
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Vision-language-action (VLA) models demonstrate promising capabilities in robotic manipulation, but their actions can still lead to failures that are difficult to recover from. Timely failure detection in VLAs is therefore crucial for supporting prompt intervention and recovery. In this paper, we observe that failed executions tend to exhibit weaker visual signals and reduced directional alignment between visual-token updates and the architecture-specific overall attention update. Motivated by these observations, we propose a training-free diagnostic framework that detects failures by quantifying reductions in action-aligned visual signals. Specifically, we propose Visual Projection (VP), which jointly captures visual signal strength and the directional alignment of visual-token updates with the overall update at action-query positions. We then introduce Visual Signal Deficit (VSD), which measures standardized shortfalls in VP relative to successful references pooled across tasks for each policy-benchmark pair and aggregates them across execution steps into an episode-level failure score. Extensive experiments across multiple robotic benchmarks and VLA architectures demonstrate the effectiveness of our framework.

## Summary (pipeline, original wording)

_No summary generated._
