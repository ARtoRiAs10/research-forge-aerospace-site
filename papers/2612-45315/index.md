# Hybrid Reinforcement Learning and Planning for Whole-Body Contact-Rich Manipulation

- Paper: [2612.45315](https://arxiv.org/abs/2612.45315v1)
- Authors: Francesco Cufino, Marina Y. Aoyama, João Moura, Sethu Vijayakumar
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Whole-body contact-rich manipulation, in which a robot interacts with an object through multiple contacts along its links, involves intermittent contacts that are difficult to reason about explicitly, making reinforcement learning (RL) a promising approach. However, before and in-between contacts, the robot must often perform contact-free motions around the object. Under sparse rewards, those motions are typically hard to discover, making RL training longer and less reliable. In this work, instead of relying on dense rewards or demonstrations to guide exploration, we propose combining RL and motion planning. We train the policy from a nominal configuration close to contact, which only learns the contact-rich phase, and employ an online planner for the contact-free motions. We introduce a learned external critic to coordinate the two components. This critic evaluates task success for each state under the policy, deciding at runtime when to transition to the planner and defining the robot's target. We validate our framework in simulation on two whole-body planar pushing tasks, where, within the same training budget, it reaches a higher success rate than pure RL and a reset-based baseline, at a lower training cost and more reliably across training runs, and demonstrate it on a real robot.

## Summary (pipeline, original wording)

_No summary generated._
