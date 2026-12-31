# MarisSim: A Physics-Based Simulator for Coherent Forward-Looking Sonar Imaging

- Paper: [2612.48631](https://arxiv.org/abs/2612.48631v1)
- Authors: Meng Xiao, Wenjie Lu, Yapeng Zhou, Mingkai Huang, Wenxiao Ke, Binyu Nie, Xiaohong Chen
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Accurate simulation of high-frequency forward-looking sonar (FLS) requires modeling acoustic phase, surface scattering, and receiver response. At 2.1 MHz, a reflector displacement of just 0.179 mm can reverse the round-trip phase, causing near-complete cancellation of the received signal. Conventional robotics simulators generally discard phase information before signal summation, making it difficult to reproduce such coherent effects. We present MarisSim, an OptiX/CUDA-based simulator that models coherent acoustic propagation through rough elastic and layered boundaries, including multipath interactions and near-field array reception. Its core methods combine reciprocal energy-conserving scattering, dual-weight broadband transport, and spherical-focus beamforming. MarisSim also models major sources of sonar image degradation, including surface speckle, multipath reverberation, volume scattering from suspended particles and bubbles, and receiver noise and distortions. It provides paired clean and noisy IQ data for downstream learning. We evaluate MarisSim against 2,273 real Oculus M1200d tank pings and four controlled 3D simulation baselines. On an RTX 3090, it achieves a single-band ping time of 6.45 ms while reproducing half-wavelength phase cancellation. Compared with the baselines, MarisSim substantially reduces texture and perceptual errors. A lightweight segmentation network trained exclusively on MarisSim data achieves 23.76% IoU on real sonar images, reaching 92.7% of the performance of a model trained on real data.

## Summary (pipeline, original wording)

_No summary generated._
