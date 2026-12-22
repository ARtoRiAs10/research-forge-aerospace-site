# EgoWhale: High-Throughput Ego2Robot Data Synthesis

- Paper: [2612.35170](https://arxiv.org/abs/2612.35170v1)
- Authors: Qijun He, Youcheng Fang, Binghua Ren, Mingqi Yuan, Jiayu Chen
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #52 · Score: 0.2817
- Topics: Aeroacoustics

## Abstract

Egocentric human-manipulation data has been widely used for robot task training due to its easy collection and large scale. However, the graphical gap between human arms and robots has led to worse training performance. To bridge this gap, a pipeline has been built to convert egocentric human data to synthesized robot data, but this serial execution pipeline cannot efficiently and continuously process the large-scale data stream. To establish a sustainable data processing pipeline and accelerate it, we present EgoWhale, a high-throughput pipeline that combines asynchronous pipeline parallelism with GPU-accelerated execution. EgoWhale runs independent stages concurrently, reuses loaded models across episodes, and batches inverse kinematics queries from multiple episodes on the GPU, achieving much higher throughput while maintaining the quality of the synthesized results. We conduct evaluations on three datasets, and the results show that EgoWhale exceeds 100 FPS in end-to-end throughput on an 8-GPU configuration. Compared with the serial Ego2Robot baseline under matched GPU budgets, EgoWhale typically achieves over 6 times higher throughput with equivalent synthesis quality.

## Summary (pipeline, original wording)

- **Problem:** However, the graphical gap between human arms and robots has led to worse training performance.
- **Method:** To establish a sustainable data processing pipeline and accelerate it, we present EgoWhale, a high-throughput pipeline that combines asynchronous pipeline parallelism with GPU-accelerated execution.
- **Key result:** EgoWhale runs independent stages concurrently, reuses loaded models across episodes, and batches inverse kinematics queries from multiple episodes on the GPU, achieving much higher throughput while maintaining the quality of the synthesized results.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, the graphical gap between human arms and robots has led to worse training performance.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35170v1
- **Key numbers:**
  - 100 reported value — We conduct evaluations on three datasets, and the results show that EgoWhale exceeds 100 FPS in end-to-end throughput on an 8-GPU configuration. (source: https://arxiv.org/abs/2612.35170v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: To establish a sustainable data processing pipeline and accelerate it, we present EgoWhale, a high-throughput pipeline that combines asynchronous pipeline parallelism with GPU-accelerated execution.; We conduct evaluations on three datasets, and the results show that EgoWhale exceeds 100 FPS in end-to-end throughput on an 8-GPU configuration.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
