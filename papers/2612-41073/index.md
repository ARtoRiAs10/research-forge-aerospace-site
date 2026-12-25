# AdaFF-SLAM: Dense Monocular SLAM with Adaptive Feed-forward Mapping

- Paper: [2612.41073](https://arxiv.org/abs/2612.41073v1)
- Authors: Lipu Zhou, Yaoyun Kang, Shengkai Sun, Junxiang Pang
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Dense monocular simultaneous localization and mapping (SLAM) is a fundamental problem in robotics. Recent advances in feed-forward models (FFMs) have demonstrated remarkable capabilities in dense geometric reconstruction, opening up new possibilities for dense monocular SLAM. Typically, existing methods sequentially apply pre-trained FFMs to arriving images. The domain gap between training data and target scenes may degrade geometric prediction accuracy, while discrepancies across successive predictions may undermine the global consistency of the reconstructed map. To address these challenges, we propose AdaFF-SLAM, a dense monocular SLAM framework that performs online adaptation of an FFM to improve the accuracy and global consistency of dense reconstruction. Specifically, we leverage known camera intrinsics, together with camera poses and sparse 3D landmarks estimated by a sparse visual SLAM system, to provide geometric supervision for FFM adaptation. We further employ low-rank adaptation (LoRA) to enable parameter-efficient online fine-tuning. Our framework consists of three modules: (1) a sparse SLAM module, which provides real-time camera pose estimation and sparse 3D reconstruction; (2) a local dense mapping module, which employs the adapted FFM to efficiently generate dense local maps for downstream robotic tasks; and (3) an FFM adaptation module, which progressively refines the FFM to improve the global consistency and geometric accuracy of the reconstructed map. To the best of our knowledge, AdaFF-SLAM is the first framework to exploit sparse visual SLAM estimates for online adaptation of FFMs in dense monocular SLAM. Extensive experiments demonstrate that AdaFF-SLAM outperforms state-of-the-art methods in terms of geometric reconstruction quality. Our code will be available.

## Summary (pipeline, original wording)

_No summary generated._
