# ZeroSync: Learning Motion Matching from Paired Relative Timestamp Shifts

- Paper: [2612.39182](https://arxiv.org/abs/2612.39182v1)
- Authors: Yangfan Xu, Lilian Zhang, Wenqi Wu, Jun Mao
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Estimating unknown time offsets between heterogeneous sensors requires matching motion observed at different rates and with varying reliability. Sparse or repeated motion can produce ambiguous alignment peaks, making fixed correlation scores unreliable. We introduce ZeroSync, which learns temporal matching through controlled timestamp shifts in a common motion representation. Sensor-specific front ends convert observations into angular-velocity sequences for a shared scoring network. Shifting only one stream in time preserves the recorded motion and supplies supervision without absolute clock labels. Two applications of the shared estimator, termed branches, refine component- and block-specific correlations; the known shift supervises their relative offset distribution. A confidence head learns recovery success from examples with sufficient motion and quality, and from negative examples with artificially zeroed motion. At evaluation, the difference between refined branch offsets estimates the correction that reverses the injected shift. Experiments on camera-IMU and LiDAR-IMU robot recordings show that learned residual scoring improves paired recovery without confidence selection. The improvement persists when each sequence receives equal weight within its test dataset, transfers across scoring backbones and unseen datasets, and restores downstream visual-inertial and LiDAR-inertial odometry under large injected timing delays. These findings support learning a shared motion-matching rule across sensor pairs from known relative timing changes.

## Summary (pipeline, original wording)

_No summary generated._
