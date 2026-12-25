# MARO: Bounding Heading Drift in Single-Chip Radar Odometry with Indoor Walls

- Paper: [2612.39231](https://arxiv.org/abs/2612.39231v1)
- Authors: Tingwei Chen, Yunxiao Shi, Pengshuo Li, Yingqi Wang, Min Xu
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #29 · Score: 0.3262
- Topics: Guidance, Navigation & Control, Aerodynamics & CFD

## Abstract

Single-chip millimeter-wave radars keep working in smoke, dust and darkness, but their odometry drifts, mostly in heading. Doppler measures translation but not rotation, so heading is integrated from frame-to-frame rotations and its error grows without bound. Existing systems add an inertial measurement unit (IMU) or remove the accumulated error afterwards through loop closure. We observe that indoor walls provide a heading reference that does not drift. Most indoor buildings are laid out along two orthogonal wall directions, so a scan that sees such walls measures the heading up to a $90^\circ$ ambiguity. In three test buildings of the IQ1M dataset, 91% of the lidar frames show such walls. We present MARO (Manhattan-Anchored Radar-only Odometry). MARO estimates the wall direction from a learned bird's-eye-view occupancy scan, selects one of the four candidate headings with yaw-only registration of the same scan, and corrects the registered heading with a gain that tapers to zero at the ambiguity boundary, so no inertial sensor is needed. On 18 held-out traces of the IQ1M dataset, MARO reaches 1.56 m averaged over 20 runs, compared with 6.40 m without the wall reading, and its median heading error stays below $4^\circ$ over 250 m. The same anchor lowers the error of the released Radarize pipeline from 0.86 to 0.52 m and that of radar-inertial odometry from 1.30 to 0.93 m. On twelve loops recorded on our own platform and processed zero-shot, MARO has a median drift of 3.4% of the path, compared with 8.0% for Radarize.

## Summary (pipeline, original wording)

- **Problem:** Single-chip millimeter-wave radars keep working in smoke, dust and darkness, but their odometry drifts, mostly in heading.
- **Method:** We present MARO (Manhattan-Anchored Radar-only Odometry).
- **Key result:** Most indoor buildings are laid out along two orthogonal wall directions, so a scan that sees such walls measures the heading up to a $90^\circ$ ambiguity.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** IQ1M
- **Equations (LaTeX):** $90^\circ$; $4^\circ$
- **Source:** https://arxiv.org/abs/2612.39231v1
- **Key numbers:**
  - 90 reported value — Most indoor buildings are laid out along two orthogonal wall directions, so a scan that sees such walls measures the heading up to a $90^\circ$ ambiguity. (source: https://arxiv.org/abs/2612.39231v1)
  - 91 reported value (%) — In three test buildings of the IQ1M dataset, 91% of the lidar frames show such walls. (source: https://arxiv.org/abs/2612.39231v1)
  - 18 reported value — On 18 held-out traces of the IQ1M dataset, MARO reaches 1.56 m averaged over 20 runs, compared with 6.40 m without the wall reading, and its median heading error stays below $4^\circ$ over 250 m. (source: https://arxiv.org/abs/2612.39231v1)
  - 1.56 reported value — On 18 held-out traces of the IQ1M dataset, MARO reaches 1.56 m averaged over 20 runs, compared with 6.40 m without the wall reading, and its median heading error stays below $4^\circ$ over 250 m. (source: https://arxiv.org/abs/2612.39231v1)
  - 20 reported value — On 18 held-out traces of the IQ1M dataset, MARO reaches 1.56 m averaged over 20 runs, compared with 6.40 m without the wall reading, and its median heading error stays below $4^\circ$ over 250 m. (source: https://arxiv.org/abs/2612.39231v1)
  - 6.4 reported value — On 18 held-out traces of the IQ1M dataset, MARO reaches 1.56 m averaged over 20 runs, compared with 6.40 m without the wall reading, and its median heading error stays below $4^\circ$ over 250 m. (source: https://arxiv.org/abs/2612.39231v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We observe that indoor walls provide a heading reference that does not drift.; We present MARO (Manhattan-Anchored Radar-only Odometry).
- Inputs: paper abstract and metadata; dataset: IQ1M
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
