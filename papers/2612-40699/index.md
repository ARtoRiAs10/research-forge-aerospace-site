# LitchiCore: A Task-Oriented Physics Engine for Real-to-Sim-to-Real Robot Learning

- Paper: [2612.40699](https://arxiv.org/abs/2612.40699v1)
- Authors: Jiankun Zhong, Kexu Li, Tianyu Xin, Wanqi Zhong, Jiakang Jin, Fanghao Li, Chuyang Ye, Zhuoran Li, Chenfeng Fu, Haoxi Ran, Haozhe Lou, Jun-Hai Yong, Bin Wang, Yiming Li
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Simulation is to physical AI what a coding environment is to software agents: the place where ideas are run, tested, and improved. Its value depends on whether what a robot learns in simulation still works on real hardware, and that depends on whether the simulator captures the physics and sensing each task relies on. We present LitchiCore, the engine and development harness behind the Litchi simulators, built on two ideas. First, physics is task-oriented: for each task, we identify the physical mechanisms it requires, reuse the solvers that already model them, and add only what is missing. Second, every model is grounded in a real-to-sim-to-real loop: human demonstrations and sensor recordings calibrate the scene, contact, and sensor models; policies trained in simulation are tested on hardware; and the gaps they expose guide the next round of modeling. LitchiHarness records each step, so every result can be traced and reproduced. As the solver library grew across 75 tasks, the share of tasks that needed a new solver fell from 68% to 24%, and policies trained in LitchiCore succeeded in 99 of 120 held-out hardware trials across six tasks. LitchiCore is an early foundation we are opening to the community, so the physics library can grow with every new task.

## Summary (pipeline, original wording)

_No summary generated._
