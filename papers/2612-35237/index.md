# CPAR: Current-Anchored Future Prediction with Progressive Action Refinement for World Action Models

- Paper: [2612.35237](https://arxiv.org/abs/2612.35237v1)
- Authors: Qipeng Liu, Zeyu Yan, Qingbo Duan, Haojun Li, Wenzhao Lian
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #56 · Score: 0.2806
- Topics: Aeroacoustics, Aerodynamics & CFD

## Abstract

World Action Models (WAMs) have emerged as a promising alternative to Vision--Language--Action (VLA) models by leveraging future evolution information for action generation. However, existing WAMs typically couple the iterative video generation models with a deep action expert, incurring prohibitive denoising costs during inference despite improving action robustness. In this paper, we revisit this design paradigm and propose \textbf{CPAR} (\textbf{C}urrent-Anchored Future \textbf{P}rediction with Progressive \textbf{A}ction \textbf{R}efinement), a simple yet efficient WAM framework that preserves future dynamics while accelerating inference. Specifically, for future prediction, we use the current state with temporally increasing noise levels as the starting point, rather than pure Gaussian noise as in flow matching. This design exploits the spatio-temporal continuity of robotic manipulation, replacing expensive iterative denoising with single-step prediction of essential future dynamics. Furthermore, for action generation, we reduce both video-action feature interaction density and action expert depth. Sparse intrinsic evolution features from the video model are progressively injected into a lightweight action decoder, enabling efficient and robust action generation through a two-step coarse-to-fine refinement process. Experiments demonstrate that CPAR achieves competitive performance and efficiency compared to existing WAMs, reaching success rates of 98.1\% on LIBERO and 78.2\% on LIBERO-Plus, while yielding more than $5\times$ and $9\times$ speedups over FastWAM and FastWAM-IDM, respectively.

## Summary (pipeline, original wording)

- **Problem:** However, existing WAMs typically couple the iterative video generation models with a deep action expert, incurring prohibitive denoising costs during inference despite improving action robustness.
- **Method:** In this paper, we revisit this design paradigm and propose \textbf{CPAR} (\textbf{C}urrent-Anchored Future \textbf{P}rediction with Progressive \textbf{A}ction \textbf{R}efinement), a simple yet efficient WAM framework that preserves future dynamics while accelerating inference.
- **Key result:** Furthermore, for action generation, we reduce both video-action feature interaction density and action expert depth.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, existing WAMs typically couple the iterative video generation models with a deep action expert, incurring prohibitive denoising costs during inference despite improving action robustness.
- **Datasets:** none
- **Equations (LaTeX):** $5\times$; $9\times$
- **Source:** https://arxiv.org/abs/2612.35237v1
- **Key numbers:**
  - 98.1 reported value — Experiments demonstrate that CPAR achieves competitive performance and efficiency compared to existing WAMs, reaching success rates of 98.1\% on LIBERO and 78.2\% on LIBERO-Plus, while yielding more t (source: https://arxiv.org/abs/2612.35237v1)
  - 78.2 reported value — Experiments demonstrate that CPAR achieves competitive performance and efficiency compared to existing WAMs, reaching success rates of 98.1\% on LIBERO and 78.2\% on LIBERO-Plus, while yielding more t (source: https://arxiv.org/abs/2612.35237v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient, design, fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: World Action Models (WAMs) have emerged as a promising alternative to Vision--Language--Action (VLA) models by leveraging future evolution information for action generation.; In this paper, we revisit this design paradigm and propose \textbf{CPAR} (\textbf{C}urrent-Anchored Future \textbf{P}rediction with Progressive \textbf{A}ction \textbf{R}efinement), a simple yet efficient WAM framework t; Specifically, for future prediction, we use the current state with temporally increasing noise levels as the starting point, rather than pure Gaussian noise as in flow matching.; This design exploits the spatio-temporal continuity of robotic manipulation, replacing expensive iterative denoising with single-step prediction of essential future dynamics.; Furthermore, for action generation, we reduce both video-action feature interaction density and action expert depth.; Sparse intrinsic evolution features from the video model are progressively injected into a lightweight action decoder, enabling efficient and robust action generation through a two-step coarse-to-fine refinement process.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
