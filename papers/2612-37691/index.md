# Keep-In-Touch (KIT): Preserving Task-Critical Contact in Humanoid Loco-Manipulation Using Generated Human Video

- Paper: [2612.37691](https://arxiv.org/abs/2612.37691v1)
- Authors: Hojune Kim, Vishal Subbiah, Kota Kondo, Evonne Johnson, Timothy Chen, Mac Schwager
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Recording human demonstrations for every new humanoid loco-manipulation task is costly. A video model can instead generate one from an image and an instruction. Errors in 3D reconstruction and retargeting can shift the hands away from the demonstrated contacts, leaving the policy to rediscover how to grasp each object. We present Keep-In-Touch (KIT), which represents when and where the body contacts objects and the floor in a generated demonstration. The same contacts guide 3D human reconstruction, retargeting to a humanoid with dexterous hands, and policy learning through a differentiable world model of the robot and multiple objects. We evaluate KIT on three multi-object tasks, each learned from one generated video. The humanoid loads a box onto a wheeled carrier and moves the carrier by its handle. The retargeted hands meet the reference proximity and penetration criteria in over 99% of evaluated hand-frames. Successful delivery alone can conceal substantial differences in grasp fidelity. On the suitcase task, policies trained on KIT and OmniRetarget references both deliver the load in 98.1% of trials, yet only 92.5% and 17.2%, respectively, also reproduce the demonstrated grasps. Across all three tasks, KIT achieves 83.8-92.5% success. Removing contact supervision during training lowers success on all three tasks. KIT averages 2.7 GPU hours per policy. With the same number of simulator steps, PPO completes no deliveries in testing. In extended runs with modified settings, PPO first delivers both objects in validation after 10-18 times as many steps. We demonstrate all three tasks on a real Unitree G1 humanoid. Project website: https://hojjunekim.github.io/kit

## Summary (pipeline, original wording)

_No summary generated._
