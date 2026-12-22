# From Dive to Rise: Motion-Driven Humanoid Goalkeeping with Diving Saves and Whole-Body Recovery

- Paper: [2612.35238](https://arxiv.org/abs/2612.35238v1)
- Authors: Shihe Zhou, Yichao Zhong, Haoguang Mai, Zhiqiang Zhang, Hongyang Li, Zhenjie Yang
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #13 · Score: 0.3068
- Topics: Guidance, Navigation & Control

## Abstract

Humanoid goalkeeping needs fast ball prediction, dynamic whole-body saves that may end on the ground, and a way back up for the next shot. We present a goalkeeping system for the Booster K1 humanoid that dives for hand-thrown balls, gets up after the dive, and hands over to walking, without motion capture and without a camera in the loop. A LiDAR behind the goal tracks the ball and three markers on the robot. A ballistic $χ^2$ test finds the moment the ball leaves the thrower's hand, and only then does a Kalman filter predict where and when the ball will cross the save plane; this avoids the metre-level errors caused by the in-hand acceleration. The save policy is trained with PPO in simulation on shots over the whole goal, uses an adversarial motion prior built from human goalkeeper dives, and sees only the IMU, its joints and the predicted crossing point. Replaying real commands in simulation showed that the real arms reach their targets 40-100 ms later than in simulation; fine-tuning with randomized action delay, arm inertia, arm friction and PD gains reduces the goals conceded in a simulator calibrated to this lag from 21-25 to 0-1 per 200 shots. The get-up policy is a sensor-only DAgger student of a privileged world-model tracking teacher that follows six human get-up clips; motion matching selects the clip and the start frame from any post-dive pose. Through the deployed program in simulation, the robot concedes one goal in 400 shots with the calibrated lag and stands up in all 60 save-and-get-up trials; on the real robot, it saves over 70% of live shots.

## Summary (pipeline, original wording)

- **Problem:** Humanoid goalkeeping needs fast ball prediction, dynamic whole-body saves that may end on the ground, and a way back up for the next shot.
- **Method:** We present a goalkeeping system for the Booster K1 humanoid that dives for hand-thrown balls, gets up after the dive, and hands over to walking, without motion capture and without a camera in the loop.
- **Key result:** We present a goalkeeping system for the Booster K1 humanoid that dives for hand-thrown balls, gets up after the dive, and hands over to walking, without motion capture and without a camera in the loop.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $χ^2$
- **Source:** https://arxiv.org/abs/2612.35238v1
- **Key numbers:**
  - 40 reported value — Replaying real commands in simulation showed that the real arms reach their targets 40-100 ms later than in simulation; fine-tuning with randomized action delay, arm inertia, arm friction and PD gains (source: https://arxiv.org/abs/2612.35238v1)
  - 100 reported value (ms) — Replaying real commands in simulation showed that the real arms reach their targets 40-100 ms later than in simulation; fine-tuning with randomized action delay, arm inertia, arm friction and PD gains (source: https://arxiv.org/abs/2612.35238v1)
  - 21 reported value — Replaying real commands in simulation showed that the real arms reach their targets 40-100 ms later than in simulation; fine-tuning with randomized action delay, arm inertia, arm friction and PD gains (source: https://arxiv.org/abs/2612.35238v1)
  - 25 reported value — Replaying real commands in simulation showed that the real arms reach their targets 40-100 ms later than in simulation; fine-tuning with randomized action delay, arm inertia, arm friction and PD gains (source: https://arxiv.org/abs/2612.35238v1)
  - 200 reported value — Replaying real commands in simulation showed that the real arms reach their targets 40-100 ms later than in simulation; fine-tuning with randomized action delay, arm inertia, arm friction and PD gains (source: https://arxiv.org/abs/2612.35238v1)
  - 400 reported value — Through the deployed program in simulation, the robot concedes one goal in 400 shots with the calibrated lag and stands up in all 60 save-and-get-up trials; on the real robot, it saves over 70% of liv (source: https://arxiv.org/abs/2612.35238v1)

## Buildability

- Method family: kalman_navigation
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (kalman_navigation)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (kalman_navigation); +1: practical cues: deploy, fast, prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Humanoid goalkeeping needs fast ball prediction, dynamic whole-body saves that may end on the ground, and a way back up for the next shot.; We present a goalkeeping system for the Booster K1 humanoid that dives for hand-thrown balls, gets up after the dive, and hands over to walking, without motion capture and without a camera in the loop.; A ballistic $χ^2$ test finds the moment the ball leaves the thrower's hand, and only then does a Kalman filter predict where and when the ball will cross the save plane; this avoids the metre-level errors caused by the i
- Inputs: paper abstract and metadata; toy/synthetic inputs per template kalman_navigation
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
