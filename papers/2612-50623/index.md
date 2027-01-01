# Designing Bursting Types on the Nyquist Plot

- Paper: [2612.50623](https://arxiv.org/abs/2612.50623v1)
- Authors: Arthur Fyon, Julien Brandoit, Pierre Sacré, Guillaume Drion, Christian Fernandez Lorden, Gustave Bainier
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #17 · Score: 0.3787
- Topics: Aerodynamics & CFD

## Abstract

A static nonlinearity in positive feedback around a linear frequency selector forms a spiking primitive, and one slow negative loop makes it a bursting primitive. We ask which types of bursting it produces, for any rational selector. Bursting requires that rest and spiking coexist in the spiking primitive, and we show that this coexistence is read where the Nyquist plot of the selector crosses the positive real axis. A zero DC gain, as in the high-pass primitive, excludes folds of equilibria, hence square-wave bursting. The largest crossing and its frequency decide how rest is lost. At a finite frequency, a criticality index computed from the selector decides whether the Hopf bifurcation is subcritical. When this crossing is only reached as the frequency goes to infinity, the spiking primitive behaves as a relay with hysteresis, and coexistence requires an impulse response that changes sign. These results give design rules, illustrated by three bursting primitives of minimal order two.

## Summary (pipeline, original wording)

- **Problem:** A static nonlinearity in positive feedback around a linear frequency selector forms a spiking primitive, and one slow negative loop makes it a bursting primitive.
- **Method:** Bursting requires that rest and spiking coexist in the spiking primitive, and we show that this coexistence is read where the Nyquist plot of the selector crosses the positive real axis.
- **Key result:** These results give design rules, illustrated by three bursting primitives of minimal order two.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.50623v1

## Buildability

- Method family: None
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: design
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We ask which types of bursting it produces, for any rational selector.; Bursting requires that rest and spiking coexist in the spiking primitive, and we show that this coexistence is read where the Nyquist plot of the selector crosses the positive real axis.; These results give design rules, illustrated by three bursting primitives of minimal order two.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
