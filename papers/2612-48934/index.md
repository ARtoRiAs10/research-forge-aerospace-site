# Polarized Black Hole Movies with Tunable Temporal Accuracy

- Paper: [2612.48934](https://arxiv.org/abs/2612.48934v1)
- Authors: Pedro Naethe Motta, Barbora Bezděková, Daniel Rojas-Paternina, Shahar Hadar, Alejandro Cárdenas-Avendaño
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Strong lensing makes black hole images time-dependent: photons reaching the image together can leave the plasma at different times. Fast-light ray tracing assigns a single emission time to the image, discarding these delays, whereas slow light retains them but requires closely spaced snapshots. Brisk light, loads, for each lensing band, only snapshots spanning a time window containing a fraction $p$ of its crossing times. Each integration step retains its own emission time, so $p=1$ recovers slow light. We implement brisk light for GRMHD snapshots in the differentiable ray-tracing code \texttt{Jipole} and compare the three prescriptions using a magnetically arrested simulation scaled to Sgr~A* at 230~GHz, viewed at $30^\circ$ and $80^\circ$. Image error relative to slow light decreases monotonically with $p$. At $p=0.6$, the mean normalized mean square error (NMSE) is $0.048$ at $30^\circ$ and $8.6\times10^{-5}$ at $80^\circ$, compared with $0.17$ for fast light. Even at $p=0$, brisk light reproduces image morphology better than fast light but overestimates mean flux by up to $\simeq 3\%$. Linear polarization also benefits from increasing $p$, with a monotonic decrease in NMSE at $30^\circ$. At $80^\circ$, the NMSE remains near $2$ up to $p=0.6$, where it drops to $\simeq 0.1$. We attribute this delayed improvement to larger Faraday depth at higher inclination. At $30^\circ$, brisk-light movies largely retain lensing-echo lags in their two-point correlations for all $p$, whereas fast light recovers only echo positions. Brisk-light frames cost about as much to compute as fast-light frames, independent of $p$, and roughly half as much as slow-light frames. Memory requirements increase with $p$ and the spread of delays. Brisk light thus offers tunable temporal accuracy while retaining the per-frame computational cost of fast light, on which current model libraries rely.

## Summary (pipeline, original wording)

_No summary generated._
