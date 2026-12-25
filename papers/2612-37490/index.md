# Conditional Gradient Methods with Weighted Averaged Gradients for Multiobjective Optimization

- Paper: [2612.37490](https://arxiv.org/abs/2612.37490v1)
- Authors: Wang Chen, Yuelei Zhu, Yong Zhao, Weitian Wu
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #30 · Score: 0.3245
- Topics: Guidance, Navigation & Control, Structures & Composites

## Abstract

We propose a multiobjective conditional gradient method with weighted averages of gradients (MCondG-WAG), which replaces the current gradients in the min-max linear subproblem by weighted averages of historical gradients. The method preserves the projection-free structure of the multiobjective conditional gradient method and uses three averaging schemes for the historical gradients: short-term averaging, exponential averaging, and long-term averaging. We establish an exact weighted-linearization representation of the averaged-gradient subproblem and clarify the role of objective-dependent additive constants, which distinguish the multiobjective setting from the single-objective one. Under Lipschitz continuity of the gradients, we derive an averaged-gradient error bound and prove, for the short-term scheme and for admissible exponential averaging parameters, that the standard gap function and the averaged-gradient subproblem gap converge to zero. Under an additional convexity assumption, we establish one-sided bounds on the minimum componentwise objective difference relative to any feasible reference point for the short-term and exponential schemes. For the long-term scheme, we obtain a conditional rate result under the same convexity assumption and an additional averaged-gradient error assumption. Numerical experiments on biobjective logistic regression, MultiMNIST and CelebA are reported.

## Summary (pipeline, original wording)

- **Problem:** We propose a multiobjective conditional gradient method with weighted averages of gradients (MCondG-WAG), which replaces the current gradients in the min-max linear subproblem by weighted averages of historical gradients.
- **Method:** We propose a multiobjective conditional gradient method with weighted averages of gradients (MCondG-WAG), which replaces the current gradients in the min-max linear subproblem by weighted averages of historical gradients.
- **Key result:** Numerical experiments on biobjective logistic regression, MultiMNIST and CelebA are reported.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** We establish an exact weighted-linearization representation of the averaged-gradient subproblem and clarify the role of objective-dependent additive constants, which distinguish the multiobjective setting from the single-objective one.; Under an additional convexity assumption, we establish one-sided bounds on the minimum componentwise objective difference relative to any feasible reference point for the short-term and exponential schemes.; For the long-term scheme, we obtain a conditional rate result under the same convexity assumption and an additional averaged-gradient error assumption.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MNIST
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.37490v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We propose a multiobjective conditional gradient method with weighted averages of gradients (MCondG-WAG), which replaces the current gradients in the min-max linear subproblem by weighted averages of historical gradients; We establish an exact weighted-linearization representation of the averaged-gradient subproblem and clarify the role of objective-dependent additive constants, which distinguish the multiobjective setting from the single; Under Lipschitz continuity of the gradients, we derive an averaged-gradient error bound and prove, for the short-term scheme and for admissible exponential averaging parameters, that the standard gap function and the ave; Under an additional convexity assumption, we establish one-sided bounds on the minimum componentwise objective difference relative to any feasible reference point for the short-term and exponential schemes.; For the long-term scheme, we obtain a conditional rate result under the same convexity assumption and an additional averaged-gradient error assumption.
- Inputs: paper abstract and metadata; dataset: MNIST
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
