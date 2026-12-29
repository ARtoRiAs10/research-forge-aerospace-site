# The True Complexity of Gradient Descent

- Paper: [2612.45146](https://arxiv.org/abs/2612.45146v1)
- Authors: Andreas Kontogiannis, Ioannis Panageas, Christos H. Papadimitriou, Vasilis Pollatos, Jingming Yan
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #36 · Score: 0.3140
- Topics: Orbital Mechanics

## Abstract

A gradient descent step requires only the gradient. Does access to the objective help in finding a fixed point? We prove that, given a linear arithmetic circuit for $\nabla f$ without a circuit for $f$, computing an approximate fixed point of projected gradient descent is PPAD-complete on the unit square. Our reduction gives a conservative embedding of End-of-Line. After rescaling, the update is pure gradient descent and every orbit converges, yet finding a fixed point remains PPAD-complete. In sharp contrast, with circuits for both $f$ and $\nabla f$, approximate KKT is known to be CLS-complete. We also prove a discrete counterpart. End-of-Line remains PPAD-complete even if its graph is acyclic and admits a polynomial-size potential circuit whose description is withheld. In both settings the distinction between CLS and PPAD concerns the ability to compute a potential.

## Summary (pipeline, original wording)

- **Problem:** A gradient descent step requires only the gradient.
- **Method:** Does access to the objective help in finding a fixed point?
- **Key result:** In both settings the distinction between CLS and PPAD concerns the ability to compute a potential.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** In both settings the distinction between CLS and PPAD concerns the ability to compute a potential.
- **Limitations:** After rescaling, the update is pure gradient descent and every orbit converges, yet finding a fixed point remains PPAD-complete.; End-of-Line remains PPAD-complete even if its graph is acyclic and admits a polynomial-size potential circuit whose description is withheld.
- **Datasets:** none
- **Equations (LaTeX):** $\nabla f$; $and$
- **Source:** https://arxiv.org/abs/2612.45146v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 2/5 — baseline: potential for adaptation is plausible but unverified
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: A gradient descent step requires only the gradient.; We prove that, given a linear arithmetic circuit for $\nabla f$ without a circuit for $f$, computing an approximate fixed point of projected gradient descent is PPAD-complete on the unit square.; We also prove a discrete counterpart.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
