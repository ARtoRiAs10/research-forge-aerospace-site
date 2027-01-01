# It Takes Two: Learning from Replayed Robot Failures via Proactive and Reactive Takeovers

- Paper: [2612.51119](https://arxiv.org/abs/2612.51119v1)
- Authors: Zengyi Wo, Yukang Cao, Shiyu Zhang, Zeyu Lou, Chengjing Yuan, Wende Tan, ZY Cui, Jingkang Yang, Shiqi Yang, Liang Wang, Chenyang Si
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

A failed trial reveals where a vision-language-action (VLA) policy struggles but offers no example of a better action. We introduce RoboITT, a post-training method that replays a failed trial at two points. A proactive takeover teaches prevention before the first visible error. A reactive takeover teaches recovery at error onset. We reset and replay to the selected state. In simulation, the frozen policy or a program supplies new actions. On hardware, the policy or a human takes over. We mask replayed actions and local defects, train on the remaining segments alongside demonstrations and earlier corrections, and repeat with the updated policy. Across 50 RoboTwin 2.0 tasks, two rounds raise $π_{0.5}$ success from 70.68% to 83.28% on Clean and from 43.74% to 57.14% on Random. On five physical tasks, average success rises from 14% to 67% in Round 1 and 84% in Round 2.

## Summary (pipeline, original wording)

_No summary generated._
