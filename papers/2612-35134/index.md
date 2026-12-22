# Vision-Aided IMU Calibrator: Robust On-body IMU Calibration from a Single Video

- Paper: [2612.35134](https://arxiv.org/abs/2612.35134v1)
- Authors: Dominik Hollidt, Christian Holz
- Published: 2026-12-21 · Venue: SIGGRAPH Asia 2026 Conference Papers (SA Conference Papers '26), December 01-04, 2026, Kuala Lumpur, Malaysia, ACM
- Citations: 0 (0 influential)
- Rank: #55 · Score: 0.2814
- Topics: Guidance, Navigation & Control, Aerodynamics & CFD

## Abstract

Inertial motion capture depends on expressing each IMU's orientations and accelerations in a shared world frame and knowing how each sensor is rotated relative to the body segment it is attached to. However, in practice, this requires careful placement and manual calibration routines (T-Pose) that do not scale to arbitrary sensor sets or in-the-wild use. We present VAIC, a visual-inertial calibration method that uses a few seconds of monocular video of arbitrary user motion plus uncalibrated IMU streams to jointly recover (1) each sensor's body location (as a vertex on an SMPL mesh), (2) its sensor-to-body mounting rotation, and (3) the global reference alignment to the world frame. Our method operates without predefined poses, fixed sensor configurations, or pre-calibrated hardware. Instead, we treat calibration as an optimization problem: from video-based SMPL recovery, VAIC searches for the sensor-to-vertex alignment that best explains the measured IMU signals given these vertex kinematics. Evaluated on TotalCapture (13 IMUs), VAIC localizes sensors with 95.9% correct bone assignment and 5.8 cm positional RMSE (97.9% and 5.1 cm when excluding low-excitation motions), and achieves up to 15.5° end-to-end orientation error, which outperforms all classical calibration methods such as T-Pose or walking-based calibration. When sensor positions are known, VAIC improves over T-Pose calibration, reduces body mounting error by 5.3°, and lowers overall body-orientation error. These results suggest a practical path toward plug-and-play inertial motion capture, providing reliable cold-start calibration that can also initialize or complement downstream continuous tracking systems. The code is released at: https://siplab.org/projects/vaic

## Summary (pipeline, original wording)

- **Problem:** However, in practice, this requires careful placement and manual calibration routines (T-Pose) that do not scale to arbitrary sensor sets or in-the-wild use.
- **Method:** We present VAIC, a visual-inertial calibration method that uses a few seconds of monocular video of arbitrary user motion plus uncalibrated IMU streams to jointly recover (1) each sensor's body location (as a vertex on an SMPL mesh), (2) its sensor-to-body mounting rotation, and (3) the global reference alignment to the world frame.
- **Key result:** We present VAIC, a visual-inertial calibration method that uses a few seconds of monocular video of arbitrary user motion plus uncalibrated IMU streams to jointly recover (1) each sensor's body location (as a vertex on an SMPL mesh), (2) its sensor-to-body mounting rotation, and (3) the global reference alignment to the world frame.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, in practice, this requires careful placement and manual calibration routines (T-Pose) that do not scale to arbitrary sensor sets or in-the-wild use.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35134v1
- **Key numbers:**
  - 13 reported value — Evaluated on TotalCapture (13 IMUs), VAIC localizes sensors with 95.9% correct bone assignment and 5.8 cm positional RMSE (97.9% and 5.1 cm when excluding low-excitation motions), and achieves up to 1 (source: https://arxiv.org/abs/2612.35134v1)
  - 95.9 reported value (%) — Evaluated on TotalCapture (13 IMUs), VAIC localizes sensors with 95.9% correct bone assignment and 5.8 cm positional RMSE (97.9% and 5.1 cm when excluding low-excitation motions), and achieves up to 1 (source: https://arxiv.org/abs/2612.35134v1)
  - 5.8 reported value — Evaluated on TotalCapture (13 IMUs), VAIC localizes sensors with 95.9% correct bone assignment and 5.8 cm positional RMSE (97.9% and 5.1 cm when excluding low-excitation motions), and achieves up to 1 (source: https://arxiv.org/abs/2612.35134v1)
  - 97.9 reported value (%) — Evaluated on TotalCapture (13 IMUs), VAIC localizes sensors with 95.9% correct bone assignment and 5.8 cm positional RMSE (97.9% and 5.1 cm when excluding low-excitation motions), and achieves up to 1 (source: https://arxiv.org/abs/2612.35134v1)
  - 5.1 reported value — Evaluated on TotalCapture (13 IMUs), VAIC localizes sensors with 95.9% correct bone assignment and 5.8 cm positional RMSE (97.9% and 5.1 cm when excluding low-excitation motions), and achieves up to 1 (source: https://arxiv.org/abs/2612.35134v1)
  - 15.5 reported value — Evaluated on TotalCapture (13 IMUs), VAIC localizes sensors with 95.9% correct bone assignment and 5.8 cm positional RMSE (97.9% and 5.1 cm when excluding low-excitation motions), and achieves up to 1 (source: https://arxiv.org/abs/2612.35134v1)

## Buildability

- Method family: kalman_navigation
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (kalman_navigation)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (kalman_navigation); +1: practical cues: optimization, practical
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We present VAIC, a visual-inertial calibration method that uses a few seconds of monocular video of arbitrary user motion plus uncalibrated IMU streams to jointly recover (1) each sensor's body location (as a vertex on a; Instead, we treat calibration as an optimization problem: from video-based SMPL recovery, VAIC searches for the sensor-to-vertex alignment that best explains the measured IMU signals given these vertex kinematics.; When sensor positions are known, VAIC improves over T-Pose calibration, reduces body mounting error by 5.3°, and lowers overall body-orientation error.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template kalman_navigation
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
