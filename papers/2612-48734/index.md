# Lightning-GS: Geometry-Guided LiDAR-Camera 3D Gaussian Splatting for Novel View Synthesis

- Paper: [2612.48734](https://arxiv.org/abs/2612.48734v1)
- Authors: Yang Liu, Ran Yang, Liuzhao Li, Xiang Gao
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

3D Gaussian splatting (3DGS) enables photorealistic scene reconstruction and real-time rendering of novel views. Conventional 3DGS pipelines typically rely on computationally expensive structure from motion to estimate camera poses and initialize scene geometry. LiDAR-camera systems, however, can directly leverage existing trajectories and point clouds for initialization. Even with accurate initialization, photometric optimization can move Gaussians away from measured surfaces to compensate for errors in supervision or sensor alignment. To address this problem, we introduce Lightning-GS, an offline 3DGS framework that uses LiDAR geometry throughout reconstruction. First, we adapt Gaussian sampling to local surface geometry and impose direction-dependent bounds on center displacement. Second, the framework projects the map into training views to correct semantic masks and exclude occluded points from depth supervision. Third, spatiotemporal self-calibration accounts for shared extrinsic and timing errors as well as frame-specific trajectory errors. Extensive experiments on public datasets and real-world data collected across diverse platforms demonstrate that Lightning-GS achieves higher-quality novel-view synthesis with improved surface coverage and geometric consistency.

## Summary (pipeline, original wording)

_No summary generated._
