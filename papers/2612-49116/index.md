# Towards Generalizable and Explainable End-to-End Sensor Self-Calibration for Safer Vehicle Perception

- Paper: [2612.49116](https://arxiv.org/abs/2612.49116v1)
- Authors: Arya Rachman, Jürgen Seiler, André Kaup
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Vehicle perception sensors require accurate calibration for multi-modal sensor fusion. In practice, such sensors undergo end-of-line calibration. However, mechanical displacement, vibration, and temperature variations can affect their calibration during vehicle operation. Therefore, we consider continuous self-calibration under natural driving conditions. State-of-the-art methods often rely on deep learning, but the training domain can limit their generalization capability. Modeling the risk of such black-box algorithms in terms of a vehicle's operational design domain remains an open question. We propose CaLiCaNet-T, an end-to-end camera-LiDAR self-calibration network using Siamese Vision Transformers and cross-modal attention to jointly estimate intrinsic and extrinsic corrections. We make explainability a design objective alongside calibration accuracy by explicitly supervising camera-LiDAR patch correspondences. Over 12,469 validation windows (KITTI, Waymo, nuScenes), we obtain mean absolute errors of $0.169^\circ$ and 1.15 cm per axis and a mean LiDAR reprojection error of 20.99 px. For the focal lengths and principal point, the average error is 0.64%. Compared to dataset-specific networks trained on the same number of samples per dataset, the combined network reduces mean rotation error by 7.6% to 35.0% and mean translation error by 12.8% to 31.1%. Coherence refinement reduces yaw error from $0.472^\circ$ to $0.228^\circ$ on six Waymo segments with unseen sensor rigs. On PandaSet, zero-shot calibration achieves sub-degree rotation accuracy ($0.886^\circ$). After ten epochs of fine-tuning, we obtain $0.088^\circ$ and 1.49 cm per axis. For extrinsic-only calibration, we obtain lower reprojection errors than BEVCalib on KITTI and nuScenes. Finally, post-hoc attribution shows which camera-LiDAR regions contribute to individual calibration predictions.

## Summary (pipeline, original wording)

_No summary generated._
