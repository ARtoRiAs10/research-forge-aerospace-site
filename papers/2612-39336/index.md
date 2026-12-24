# Multi-Stage Data Center-Grid Co-Expansion with Interacting Decision-Dependent Uncertainties

- Paper: [2612.39336](https://arxiv.org/abs/2612.39336v1)
- Authors: Ruizhang Yang, Hao Zhu, Charalambos Konstantinou
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #52 · Score: 0.2929
- Topics: Aerodynamics & CFD, Structures & Composites

## Abstract

Expanding artificial intelligence (AI) data centers (DCs) changes both computing capacity and the disturbances the grid must accommodate. The planning value of anticipating one disturbance can therefore depend on which other risks influence investment. We develop a multi-stage robust DC--grid co-expansion framework incorporating four interacting channels of decision-dependent uncertainty (DDU). Computing expansion affects future workloads and synchronized power deviations, while renewable investment and progressive interconnection determine potential losses of renewable output and grid access. Investment-dependent affine mappings over a fixed uncertainty polytope enable separate vertex tests for feasibility and worst-case operating cost under the stated linear recourse and boundedness conditions. These results support a feasibility-aware column-and-constraint generation algorithm. We evaluate all 16 channel combinations under common physical mappings and quantify non-additivity through Shapley attribution and grouped interaction contrasts. Relative to planning with frozen exposures, full-DDU planning reduces discounted costs by 40.74% on IEEE RTS-24 and 6.44% on the IEEE 118-bus system. The dominant Shapley contribution shifts from renewable availability to synchronized power deviations. On the 118-bus system, jointly modeling renewable and grid-access risks raises evaluated cost by $1.043~billion when both computing channels are frozen but saves $279~million when both are active. These findings can help utilities and DC developers coordinate the timing and scale of infrastructure investments to accommodate growing AI workloads at lower system-wide costs.

## Summary (pipeline, original wording)

- **Problem:** Expanding artificial intelligence (AI) data centers (DCs) changes both computing capacity and the disturbances the grid must accommodate.
- **Method:** We develop a multi-stage robust DC--grid co-expansion framework incorporating four interacting channels of decision-dependent uncertainty (DDU).
- **Key result:** We evaluate all 16 channel combinations under common physical mappings and quantify non-additivity through Shapley attribution and grouped interaction contrasts.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Computing expansion affects future workloads and synchronized power deviations, while renewable investment and progressive interconnection determine potential losses of renewable output and grid access.
- **Datasets:** none
- **Equations (LaTeX):** $1.043~billion when both computing channels are frozen but saves$
- **Source:** https://arxiv.org/abs/2612.39336v1
- **Key numbers:**
  - 16 reported value — We evaluate all 16 channel combinations under common physical mappings and quantify non-additivity through Shapley attribution and grouped interaction contrasts. (source: https://arxiv.org/abs/2612.39336v1)
  - 40.74 reported value (%) — Relative to planning with frozen exposures, full-DDU planning reduces discounted costs by 40.74% on IEEE RTS-24 and 6.44% on the IEEE 118-bus system. (source: https://arxiv.org/abs/2612.39336v1)
  - 24 reported value — Relative to planning with frozen exposures, full-DDU planning reduces discounted costs by 40.74% on IEEE RTS-24 and 6.44% on the IEEE 118-bus system. (source: https://arxiv.org/abs/2612.39336v1)
  - 6.44 reported value (%) — Relative to planning with frozen exposures, full-DDU planning reduces discounted costs by 40.74% on IEEE RTS-24 and 6.44% on the IEEE 118-bus system. (source: https://arxiv.org/abs/2612.39336v1)
  - 118 reported value — Relative to planning with frozen exposures, full-DDU planning reduces discounted costs by 40.74% on IEEE RTS-24 and 6.44% on the IEEE 118-bus system. (source: https://arxiv.org/abs/2612.39336v1)
  - 118 reported value — On the 118-bus system, jointly modeling renewable and grid-access risks raises evaluated cost by $1.043~billion when both computing channels are frozen but saves $279~million when both are active. (source: https://arxiv.org/abs/2612.39336v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 2/5 — baseline: potential for adaptation is plausible but unverified
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: We develop a multi-stage robust DC--grid co-expansion framework incorporating four interacting channels of decision-dependent uncertainty (DDU).; We evaluate all 16 channel combinations under common physical mappings and quantify non-additivity through Shapley attribution and grouped interaction contrasts.; Relative to planning with frozen exposures, full-DDU planning reduces discounted costs by 40.74% on IEEE RTS-24 and 6.44% on the IEEE 118-bus system.; On the 118-bus system, jointly modeling renewable and grid-access risks raises evaluated cost by $1.043~billion when both computing channels are frozen but saves $279~million when both are active.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
