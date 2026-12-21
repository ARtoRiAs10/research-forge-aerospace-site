# Mirror-Prox for Episodic Mean-Field Games: Linear and Last-Iterate Convergence

- Paper: [2612.31259](https://arxiv.org/abs/2612.31259v1)
- Authors: Antoine Guillou, Etienne Boursier, Alain Durmus, Eric Moulines, Antonio Ocello
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #22 · Score: 0.2825
- Topics: Aerodynamics & CFD

## Abstract

Mean-field games provide a tractable framework for modeling strategic interactions in large populations, with applications to crowd dynamics and competitive resource allocation. In this context, mean-field Nash equilibria provide stable strategy profiles. However, their estimation still remains an important challenge. In this paper, we tackle this problem by proposing a model-based entropic Mirror-Prox algorithm for discrete-time, finite-horizon games with finite state and action spaces, assuming known transition kernels and cost functions. Building upon the one-to-one correspondence between policies and state-action measures, we show that the equilibrium problem can be recast as a variational inequality in the state-action measure space. Using conditional relative entropy regularization, we derive explicit proximal updates that bypass the costly projections required by some alternative methods. Under population-independent transitions and strong monotonicity with respect to the state-action measure, we characterize the equilibrium to which Mirror-Prox converges. We establish an $O(k^{-1})$ last-iterate convergence rate to this equilibrium in both relative entropy and norm, which also yields an $O(k^{-1})$ bound on exploitability. When the limiting equilibrium has full support, these rates improve to geometric convergence.

## Summary (pipeline, original wording)

- **Problem:** However, their estimation still remains an important challenge.
- **Method:** In this paper, we tackle this problem by proposing a model-based entropic Mirror-Prox algorithm for discrete-time, finite-horizon games with finite state and action spaces, assuming known transition kernels and cost functions.
- **Key result:** We establish an $O(k^{-1})$ last-iterate convergence rate to this equilibrium in both relative entropy and norm, which also yields an $O(k^{-1})$ bound on exploitability.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, their estimation still remains an important challenge.
- **Datasets:** none
- **Equations (LaTeX):** $O(k^{-1})$; $O(k^{-1})$
- **Source:** https://arxiv.org/abs/2612.31259v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: application
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: In this paper, we tackle this problem by proposing a model-based entropic Mirror-Prox algorithm for discrete-time, finite-horizon games with finite state and action spaces, assuming known transition kernels and cost func; Building upon the one-to-one correspondence between policies and state-action measures, we show that the equilibrium problem can be recast as a variational inequality in the state-action measure space.; Using conditional relative entropy regularization, we derive explicit proximal updates that bypass the costly projections required by some alternative methods.; Under population-independent transitions and strong monotonicity with respect to the state-action measure, we characterize the equilibrium to which Mirror-Prox converges.; We establish an $O(k^{-1})$ last-iterate convergence rate to this equilibrium in both relative entropy and norm, which also yields an $O(k^{-1})$ bound on exploitability.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
