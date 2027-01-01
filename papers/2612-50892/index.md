# Mamba4RIO: Learned 4D Radar-Inertial Odometry with Selective State Space Models

- Paper: [2612.50892](https://arxiv.org/abs/2612.50892v1)
- Authors: Luca Oriolo, Davide Possenti, Stefano Arrigoni, Francesco Braghin
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

4D imaging radar is robust to fog, rain, snow and darkness, but its point clouds are sparse and noisy, so that odometry must draw on a long temporal context; an inertial measurement unit (IMU) complements it at a high rate, but drifts. We present Mamba4RIO, a learned radar-inertial odometry in which selective state space models (Mamba) form the common temporal backbone of an inertial and a radar branch, each running at its own rate, at a cost linear in the sequence length and entirely causal. The two branches are fused per frame according to their learned uncertainty, while the rotation is obtained from the gyroscope and corrected by learned Kalman filters. The radar branch adapts its accumulation window to the point density and encodes the intensity by rank, which makes it independent of the sensor. On HeRCULES, Mamba4RIO lowers the mean absolute trajectory error by 86% with respect to the strongest baseline. On MSC-RAD4R, with a different vehicle and radar, it reaches the lowest mean error zero-shot, and fine-tuning the inertial branch alone lowers it by a third. It runs at 60 fps on a desktop GPU. Code and pre-trained models will be released upon acceptance.

## Summary (pipeline, original wording)

_No summary generated._
