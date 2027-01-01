# RoboMME-Tempo: Benchmarking and Mitigating Temporal Shortcuts in Robotic Memory

- Paper: [2612.50651](https://arxiv.org/abs/2612.50651v1)
- Authors: Xuji Zhang
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Memory-augmented robotic policies perform well on standard manipulation benchmarks, yet their ability to maintain task memory under varying execution tempos remains limited. To quantify this behavior, we introduce RoboMME-Tempo, a simulated benchmark spanning 16 RoboMME tasks across 17 controlled timing conditions that varies execution cadence while preserving task event order and scripted progression, enabling direct tests of event memory against temporal shortcuts. Evaluating eight manipulation systems reveals severe degradation in leading time-indexed policies under tempo shifts, whereas filtering or retiming perturbed memory inputs recovers most of the lost accuracy and an oracle reference stays stable, pointing to the memory interface as a primary failure source. Diagnostic probes further show that (i) time-indexed memory relies heavily on clock-reading shortcuts, and (ii) elongated execution horizons evict early task evidence from fixed-capacity history buffers. To address both mechanisms, we propose Time-Decoupled State Graph (TDSG), which represents memory as a discrete node on a task state graph rather than a time-indexed buffer and advances state transitions with a two-frame visual judge receiving no timestamps or video clips. On RoboMME-Tempo, TDSG lifts the time-indexed $π_{0.5}$ baseline (FrameSamp+Modul) from 31.86% to 64.39% (retaining 97.7% of its standard-tempo success), while also raising standard 800-episode RoboMME success from 46.38% to 67.13%.

## Summary (pipeline, original wording)

_No summary generated._
