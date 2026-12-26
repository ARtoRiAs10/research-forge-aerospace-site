# AgriVFMBench: Are Vision Foundation Models Ready for Agricultural Robots in the Field?

- Paper: [2612.35027](https://arxiv.org/abs/2612.35027v1)
- Authors: Vasileios Tzouras, Paraskevas Pegios, Lazaros Nalpantidis
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #20 · Score: 0.3529
- Topics: UAV & Autonomy, Aerodynamics & CFD

## Abstract

Agricultural robots need perception that works in the field, runs onboard with limited compute and energy, and learns from few labels. General-purpose vision foundation models (VFMs) transfer well, and agricultural VFMs have recently emerged, but each is evaluated under its own protocol and rarely on embedded hardware. We introduce AgriVFMBench, an open benchmark of five in-field tasks on nine datasets from ground robots, unmanned aerial vehicles (UAVs), and handheld and fixed cameras. We evaluate 17 backbones spanning general-purpose VFMs, agricultural VFMs, and ImageNet-pretrained models under a common protocol that addresses the perception and deployment requirements of agricultural robots. Our results show that general-purpose VFMs remain strong candidates for agricultural perception, although their suitability depends on the task and deployment constraints. Compact models such as ConvNeXt-T offer a favourable accuracy-efficiency trade-off for onboard deployment. Based on our findings, we provide practical guidelines for backbone selection and identify directions for future agricultural VFMs development. We release the benchmark for future research on agricultural VFMs at https://dtu-pas.github.io/agrivfmbench.

## Summary (pipeline, original wording)

- **Problem:** Agricultural robots need perception that works in the field, runs onboard with limited compute and energy, and learns from few labels.
- **Method:** We introduce AgriVFMBench, an open benchmark of five in-field tasks on nine datasets from ground robots, unmanned aerial vehicles (UAVs), and handheld and fixed cameras.
- **Key result:** We evaluate 17 backbones spanning general-purpose VFMs, agricultural VFMs, and ImageNet-pretrained models under a common protocol that addresses the perception and deployment requirements of agricultural robots.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Our results show that general-purpose VFMs remain strong candidates for agricultural perception, although their suitability depends on the task and deployment constraints.
- **Datasets:** ImageNet
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35027v1
- **Key numbers:**
  - 17 reported value — We evaluate 17 backbones spanning general-purpose VFMs, agricultural VFMs, and ImageNet-pretrained models under a common protocol that addresses the perception and deployment requirements of agricultu (source: https://arxiv.org/abs/2612.35027v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: benchmark, deploy, practical
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We introduce AgriVFMBench, an open benchmark of five in-field tasks on nine datasets from ground robots, unmanned aerial vehicles (UAVs), and handheld and fixed cameras.; We evaluate 17 backbones spanning general-purpose VFMs, agricultural VFMs, and ImageNet-pretrained models under a common protocol that addresses the perception and deployment requirements of agricultural robots.; Compact models such as ConvNeXt-T offer a favourable accuracy-efficiency trade-off for onboard deployment.; Based on our findings, we provide practical guidelines for backbone selection and identify directions for future agricultural VFMs development.; We release the benchmark for future research on agricultural VFMs at https://dtu-pas.github.io/agrivfmbench.
- Inputs: paper abstract and metadata; dataset: ImageNet
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
