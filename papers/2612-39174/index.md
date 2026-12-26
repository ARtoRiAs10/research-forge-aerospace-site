# PTABlox: joint Bayesian inference of pulsar timing and noise parameters using a delayed acceptance architecture

- Paper: [2612.39174](https://arxiv.org/abs/2612.39174v1)
- Authors: Golam M. Shaifullah
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #33 · Score: 0.3178
- Topics: Aeroacoustics

## Abstract

Context. Slow variations in pulse arrival times can arise from spin evolution or time-correlated noise. Fitting both jointly propagates noise uncertainty into the timing estimates, but recalculating the residuals for a non-linear timing model is costly. Aims. PTABlox is designed to obtain robust joint estimates of pulsar timing and noise parameters using the full Tempo2 timing model. Methods. During warm-up, PTABlox learns how parameters vary together and uses that information to propose joint changes. For selected timing blocks, a preliminary test combines a quadratic approximation to the log-likelihood change with the prior to decide whether to recalculate the Tempo2 residuals. A second test uses the full likelihood to correct for the approximation and preserve the target posterior. Tests use EPTA DR2new and DR2full observations of PSR J0030+0451. Results. In the 22-parameter DR2new fit, the central 90% credible interval endpoints for all four timing parameters shifted by at most 0.054 posterior standard deviations across sampling windows. At 160 states from eight chains, PTABlox and an independent Enterprise evaluator returned identical log likelihoods and log priors at the recorded precision. In the 40-parameter benchmark on the DR2full dataset, two chains of 600,000 iterations reached $\widehat R < 1.01$ for every parameter. Each took approximately 2.85 h on one core. Together they used 0.2\% of the computing allocation of the reference TempoNest run, which also computed the Bayesian evidence. The medians of the ten timing parameters agreed within 0.11 combined posterior standard deviations. The central 68\% intervals from PTABlox were 36-45% wider than those from TempoNest. Within the PTABlox posterior, the central 68\% spin-down interval was 44\% wider in the highest than in the lowest quartile of red-noise power at a period comparable to the observing span.

## Summary (pipeline, original wording)

- **Problem:** Slow variations in pulse arrival times can arise from spin evolution or time-correlated noise.
- **Method:** Fitting both jointly propagates noise uncertainty into the timing estimates, but recalculating the residuals for a non-linear timing model is costly.
- **Key result:** PTABlox is designed to obtain robust joint estimates of pulsar timing and noise parameters using the full Tempo2 timing model.
- **Claimed novelty:** Tests use EPTA DR2new and DR2full observations of PSR J0030+0451.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** DR2full
- **Equations (LaTeX):** $\widehat R < 1.01$
- **Source:** https://arxiv.org/abs/2612.39174v1
- **Key numbers:**
  - 0451 reported value — Tests use EPTA DR2new and DR2full observations of PSR J0030+0451. (source: https://arxiv.org/abs/2612.39174v1)
  - 22 reported value — In the 22-parameter DR2new fit, the central 90% credible interval endpoints for all four timing parameters shifted by at most 0.054 posterior standard deviations across sampling windows. (source: https://arxiv.org/abs/2612.39174v1)
  - 90 reported value (%) — In the 22-parameter DR2new fit, the central 90% credible interval endpoints for all four timing parameters shifted by at most 0.054 posterior standard deviations across sampling windows. (source: https://arxiv.org/abs/2612.39174v1)
  - 0.054 reported value — In the 22-parameter DR2new fit, the central 90% credible interval endpoints for all four timing parameters shifted by at most 0.054 posterior standard deviations across sampling windows. (source: https://arxiv.org/abs/2612.39174v1)
  - 160 reported value — At 160 states from eight chains, PTABlox and an independent Enterprise evaluator returned identical log likelihoods and log priors at the recorded precision. (source: https://arxiv.org/abs/2612.39174v1)
  - 40 reported value — In the 40-parameter benchmark on the DR2full dataset, two chains of 600,000 iterations reached $\widehat R < 1.01$ for every parameter. (source: https://arxiv.org/abs/2612.39174v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: design, benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: In the 22-parameter DR2new fit, the central 90% credible interval endpoints for all four timing parameters shifted by at most 0.054 posterior standard deviations across sampling windows.
- Inputs: paper abstract and metadata; dataset: DR2full
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
