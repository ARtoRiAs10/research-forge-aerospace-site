# WFR-FM Revisited: Incorporating Pure Birth and Death Trajectories of Single Cells

- Paper: [2612.31067](https://arxiv.org/abs/2612.31067v1)
- Authors: Sui Wang, Peijie Zhou, Tiejun Li
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #31 · Score: 0.3132
- Topics: Aerodynamics & CFD, Guidance, Navigation & Control

## Abstract

Wasserstein-Fisher-Rao flow matching (WFR-FM) combines dynamic unbalanced optimal transport with simulation-free regression. It is well suited to developmental processes, where cells change state while proliferation and apoptosis alter population mass. We refine the theoretical formulation of WFR-FM in two aspects. First, the semi-coupling used in the original formulation omits the singular residual components of the endpoint measures, which correspond to the pure cell birth and death processes. We construct a complete optimal semi-coupling by adding the missing one-sided components, thereby representing the full endpoint marginals. Second, building on this completion, we give a general construction of the conditional endpoint measures used in WFR flow matching. These revisions preserve the overall WFR flow-matching framework, and put the WFR-FM workflow on a solid mathematical footing.

## Summary (pipeline, original wording)

- **Problem:** Wasserstein-Fisher-Rao flow matching (WFR-FM) combines dynamic unbalanced optimal transport with simulation-free regression.
- **Method:** It is well suited to developmental processes, where cells change state while proliferation and apoptosis alter population mass.
- **Key result:** These revisions preserve the overall WFR flow-matching framework, and put the WFR-FM workflow on a solid mathematical footing.
- **Claimed novelty:** First, the semi-coupling used in the original formulation omits the singular residual components of the endpoint measures, which correspond to the pure cell birth and death processes.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31067v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We refine the theoretical formulation of WFR-FM in two aspects.; First, the semi-coupling used in the original formulation omits the singular residual components of the endpoint measures, which correspond to the pure cell birth and death processes.; We construct a complete optimal semi-coupling by adding the missing one-sided components, thereby representing the full endpoint marginals.; Second, building on this completion, we give a general construction of the conditional endpoint measures used in WFR flow matching.
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
