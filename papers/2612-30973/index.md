# A Kyle-Back mean-field model with a large population of insiders

- Paper: [2612.30973](https://arxiv.org/abs/2612.30973v1)
- Authors: Pierpaolo Armilio, Luciano Campi, Umut Çetin
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #41 · Score: 0.2738
- Topics: Aeroacoustics, Aerodynamics & CFD, Guidance, Navigation & Control

## Abstract

In this paper, we study a continuous-time Kyle-Back model with a large number $N$ of insiders, who receive correlated private Gaussian signals and face quadratic trading costs. The demand from noise traders includes a common component related to the asset's fundamental value. By using Kalman-Bucy filtering techniques, we construct a mean-field equilibrium by reducing the problem to a two-dimensional system of ordinary differential equations. At equilibrium, the optimal trading strategy is linear in both the private signal and the price, whereas the pricing rule takes the form of a linear Volterra functional of the aggregate order flow. Furthermore, at maturity, the mean-field price converges, revealing the limiting fundamental value. Moving to the finite-player game, we show that, for sufficiently large $N$, the induced strategy profile constitutes an $\varepsilon_N$-Nash equilibrium with respect to the identified pricing rule, and that the price induced by the limiting pricing rule is $δ_N$-rational with $\varepsilon_N + δ_N \to 0$ as $N \to \infty$. Convergence rates for the pair $(\varepsilon_N,δ_N)$ have also been derived. When the signals are perfectly correlated, the rate for $\varepsilon_N$ can be improved. Finally, we provide some numerics, focusing especially on market depth, residual uncertainty, trading intensity and insider's profit, and we compare our findings to the Back-Cao-Willard model (2000).

## Summary (pipeline, original wording)

- **Problem:** In this paper, we study a continuous-time Kyle-Back model with a large number $N$ of insiders, who receive correlated private Gaussian signals and face quadratic trading costs.
- **Method:** In this paper, we study a continuous-time Kyle-Back model with a large number $N$ of insiders, who receive correlated private Gaussian signals and face quadratic trading costs.
- **Key result:** Moving to the finite-player game, we show that, for sufficiently large $N$, the induced strategy profile constitutes an $\varepsilon_N$-Nash equilibrium with respect to the identified pricing rule, and that the price induced by the limiting pricing rule is $δ_N$-rational with $\varepsilon_N + δ_N \to 0$ as $N \to \infty$.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $, the induced strategy profile constitutes an$; $δ_N$; $\varepsilon_N + δ_N \to 0$
- **Source:** https://arxiv.org/abs/2612.30973v1
- **Key numbers:**
  - 2000 reported value — Finally, we provide some numerics, focusing especially on market depth, residual uncertainty, trading intensity and insider's profit, and we compare our findings to the Back-Cao-Willard model (2000). (source: https://arxiv.org/abs/2612.30973v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 2/5 — baseline: potential for adaptation is plausible but unverified
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: In this paper, we study a continuous-time Kyle-Back model with a large number $N$ of insiders, who receive correlated private Gaussian signals and face quadratic trading costs.; By using Kalman-Bucy filtering techniques, we construct a mean-field equilibrium by reducing the problem to a two-dimensional system of ordinary differential equations.; Moving to the finite-player game, we show that, for sufficiently large $N$, the induced strategy profile constitutes an $\varepsilon_N$-Nash equilibrium with respect to the identified pricing rule, and that the price ind; Finally, we provide some numerics, focusing especially on market depth, residual uncertainty, trading intensity and insider's profit, and we compare our findings to the Back-Cao-Willard model (2000).
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
