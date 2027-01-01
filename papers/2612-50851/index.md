# Optimal Oracle Complexity of Saddle-Point Problems with Nonlinear Coupling

- Paper: [2612.50851](https://arxiv.org/abs/2612.50851v1)
- Authors: Irina Podlipnova, Nhat Trung Nguyen, Ivan Dorofeev, Ivan Fomin, Yuriy Dorn, Alexander Gasnikov
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #14 · Score: 0.3813
- Topics: Guidance, Navigation & Control, Aerodynamics & CFD, Structures & Composites

## Abstract

We study $\min_x\max_y\{f(x)+G(x,y)-g(y)\}$ with separate gradient oracles for the smooth strongly convex functions $f,g$ and the smooth convex-concave coupling $G$. We extend the complexity separation of Borodich, Gasnikov and Kovalev (ICML 2025) from bilinear to nonlinear coupling. Let $μ_x,μ_y$ be the strong convexity parameters of $f,g$, $L_f,L_g$ their smoothness constants and $L_{xx},L_{yy},L_{xy}$ the block smoothness constants of $G$. For $0<\varepsilon\le 1/2$, one deterministic method reduces the weighted distance to the saddle point to an $\varepsilon$-fraction of its initial value using simultaneously $O(\sqrt{L_f/μ_x}\log(1/\varepsilon))$ gradients of $f$, $O(\sqrt{L_g/μ_y}\log(1/\varepsilon))$ gradients of $g$ and $O((1+\sqrt{\max\{L_{xx}/μ_x,L_{yy}/μ_y\}}+L_{xy}/\sqrt{μ_xμ_y}+\sqrt{L_{xy}\sqrt{L_{xx}L_{yy}}/(μ_xμ_y)})\log(1/\varepsilon))$ gradients of $G$. For halving the distance, each bound is optimal up to an absolute factor, even for randomized methods. For each oracle, the logarithmic factor is also necessary if the corresponding quantity $L_f/μ_x$, $L_g/μ_y$ or $\max\{1+L_{xx}/μ_x,1+L_{yy}/μ_y,L_{xy}/\sqrt{μ_xμ_y}\}$ is at least four. The previous separated bound for $G$ was linear in $\max\{L_{xx}/μ_x,L_{yy}/μ_y\}$. For $μ_x=μ_y=1$, $L_{xx}=L_{yy}=D$ and $L_{xy}=\sqrt D$, halving the distance requires $Θ(D^{3/4})$ coupling gradients in the worst case, compared with $Θ(\sqrt D)$ for bilinear coupling. With a single gradient oracle for the whole objective, our lower bound matches the rescaled bound of Wang and Li (2020) up to logarithmic factors under their original Euclidean accuracy criterion. We also treat composite terms with stochastic or Hölder-continuous gradients and report numerical experiments. The main upper and lower bounds are formalized in Lean 4.

## Summary (pipeline, original wording)

- **Problem:** We study $\min_x\max_y\{f(x)+G(x,y)-g(y)\}$ with separate gradient oracles for the smooth strongly convex functions $f,g$ and the smooth convex-concave coupling $G$.
- **Method:** We extend the complexity separation of Borodich, Gasnikov and Kovalev (ICML 2025) from bilinear to nonlinear coupling.
- **Key result:** We extend the complexity separation of Borodich, Gasnikov and Kovalev (ICML 2025) from bilinear to nonlinear coupling.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $\min_x\max_y\{f(x)+G(x,y)-g(y)\}$; $f,g$; $μ_x,μ_y$
- **Source:** https://arxiv.org/abs/2612.50851v1
- **Key numbers:**
  - 2025 reported value — We extend the complexity separation of Borodich, Gasnikov and Kovalev (ICML 2025) from bilinear to nonlinear coupling. (source: https://arxiv.org/abs/2612.50851v1)
  - 2020 reported value — With a single gradient oracle for the whole objective, our lower bound matches the rescaled bound of Wang and Li (2020) up to logarithmic factors under their original Euclidean accuracy criterion. (source: https://arxiv.org/abs/2612.50851v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We study $\min_x\max_y\{f(x)+G(x,y)-g(y)\}$ with separate gradient oracles for the smooth strongly convex functions $f,g$ and the smooth convex-concave coupling $G$.; We extend the complexity separation of Borodich, Gasnikov and Kovalev (ICML 2025) from bilinear to nonlinear coupling.; We also treat composite terms with stochastic or Hölder-continuous gradients and report numerical experiments.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
