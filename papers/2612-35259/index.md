# RoboNemesis: Active Testing of Agentic Robotics

- Paper: [2612.35259](https://arxiv.org/abs/2612.35259v1)
- Authors: Cunjun Yu, Yuyao Liu, Anxing Xiao, Yiqing Xu, David Hsu
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Robotic benchmarks evaluate policies by their success rate on fixed test instances, yet coding agents writing robot programs are rapidly saturating these benchmarks. Once saturated, a benchmark can neither rank programs nor provide useful feedback for improvement. Reaching a 100% success rate, however, does not mean a task is solved, because no fixed test set can cover every valid instance of the task. Instead, different coding agents may overfit to the sampled instances by exploiting different hidden physical assumptions. We therefore hypothesize that harder passive benchmarks of the same task quickly re-saturate, whereas an active benchmark adapting to each program more effectively overcomes saturation. To test this, we present RoboNemesis, an active testing system with two components. First, to expose hidden assumptions, a coding agent inspects a fixed program and its rollouts, builds valid instances where the program fails, and explains each failure (the nemesis). Second, to ensure every failing instance is solvable, an independent solver checks that a solution exists (the validator). A validated failure breaks the program, allowing RoboNemesis to compare programs by how often and how quickly they break and to test whether failures transfer across programs. In preliminary experiments on LIBERO-Plus and KinDER, RoboNemesis breaks most programs with a 100% success rate, showing that failures rarely transfer across programs and stem from recurring physical assumptions of the coding agent. For more details, see our project page at https://research.nvidia.com/labs/agentic-robot-intelligence-lab/projects/robneme/

## Summary (pipeline, original wording)

_No summary generated._
