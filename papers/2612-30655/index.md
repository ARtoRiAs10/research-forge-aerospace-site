# AeroDive: Skydive as a Zero-Shot Pilot for Aerial Vision-Language Navigation

- Paper: [2612.30655](https://arxiv.org/abs/2612.30655v1)
- Authors: Jiabin Lou, Chenxi Sang, Haobo Zhou, Yifan Chen, Yirong Yang, Haopeng Wang, Xinyu Liu, Wenjun Wu
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #16 · Score: 0.3668
- Topics: UAV & Autonomy, Guidance, Navigation & Control, Aerodynamics & CFD

## Abstract

In aerial vision-language navigation, a landmark that distinguishes a target may leave the camera's field of view before the target's finer details become visible. We present AeroDive, a zero-shot framework that enables Skydive to pilot a simulated drone as a robot-use agent. Given a language instruction, Skydive combines five synchronized views with motion feedback to plan short paths, select a site for depth-guided descent and decide whether to stop after a closer look. For continuous flight, we derive a speed bound from the earliest position at which the pilot can combine the required views and the distance needed for inference and braking. We relate the choice of descent site to the final hover position and analyze 1,750 decisions to distinguish tracking errors from missed approaches and incorrect stops. On the evaluated tasks in TravelUAV's unseen-object (UO) split, AeroDive achieves 57.89% success and 50.21% success weighted by path length (SPL). Code is available at https://github.com/Admire-ljb/AeroDive.

## Summary (pipeline, original wording)

- **Problem:** In aerial vision-language navigation, a landmark that distinguishes a target may leave the camera's field of view before the target's finer details become visible.
- **Method:** We present AeroDive, a zero-shot framework that enables Skydive to pilot a simulated drone as a robot-use agent.
- **Key result:** We relate the choice of descent site to the final hover position and analyze 1,750 decisions to distinguish tracking errors from missed approaches and incorrect stops.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.30655v1
- **Key numbers:**
  - 750 reported value — We relate the choice of descent site to the final hover position and analyze 1,750 decisions to distinguish tracking errors from missed approaches and incorrect stops. (source: https://arxiv.org/abs/2612.30655v1)
  - 57.89 reported value (%) — On the evaluated tasks in TravelUAV's unseen-object (UO) split, AeroDive achieves 57.89% success and 50.21% success weighted by path length (SPL). (source: https://arxiv.org/abs/2612.30655v1)
  - 50.21 reported value (%) — On the evaluated tasks in TravelUAV's unseen-object (UO) split, AeroDive achieves 57.89% success and 50.21% success weighted by path length (SPL). (source: https://arxiv.org/abs/2612.30655v1)

## Buildability

- Method family: kalman_navigation
- Reproducibility difficulty: 1/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; -1: matches a domain prototype template (kalman_navigation)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: aligned with a practical prototype template (kalman_navigation)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We present AeroDive, a zero-shot framework that enables Skydive to pilot a simulated drone as a robot-use agent.; For continuous flight, we derive a speed bound from the earliest position at which the pilot can combine the required views and the distance needed for inference and braking.; We relate the choice of descent site to the final hover position and analyze 1,750 decisions to distinguish tracking errors from missed approaches and incorrect stops.; On the evaluated tasks in TravelUAV's unseen-object (UO) split, AeroDive achieves 57.89% success and 50.21% success weighted by path length (SPL).
- Inputs: paper abstract and metadata; toy/synthetic inputs per template kalman_navigation
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `kalman_navigation`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-aerospace-site/prototypes/2612-30655/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-aerospace-site/prototypes/2612-30655/index.md#reproduction-report)

```python

```
