# Frontier Models are Strong Closed-Loop Drivers

- Paper: [2612.37685](https://arxiv.org/abs/2612.37685v1)
- Authors: Liangyu Zhong, Joachim Sicking, Yi Wang, Fabian Hueger, Hanno Gottschalk
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Recent advances in frontier vision-language models (VLMs) have demonstrated their potential for embodied decision-making, yet their capabilities in closed-loop driving remain largely unexplored. In this work, we systematically evaluate frontier generalist VLMs such as GPT-6.2-Astra and Claude Fable 5.2 as standalone driving agents without driving-specific fine-tuning or architectural modifications. Using a natural-language interface that translates visual observations and navigation instructions into target speeds and geometric paths, we evaluate these models on Bench2Drive and Fail2Drive in the CARLA simulator. Our results show that frontier generalist VLMs achieve closed-loop driving performance comparable to the specialist model SimLingo, while demonstrating substantially stronger generalization to novel driving scenarios. We further demonstrate that a representative generalist VLM maintains strong driving performance across changes in scene representation, camera configuration, and image modality, under which SimLingo suffers substantial performance degradation. A detailed analysis of GPT-6.2-Sol reveals significantly stronger collision avoidance than SimLingo, with counterfactual rollouts attributing this advantage primarily to longitudinal decision-making. However, GPT-6.2-Sol frequently fails to complete routes due to prolonged waiting around obstacles and junctions. We show that explicit driving instructions and actor-aware reasoning can mitigate these failures, with improvements observed across GPT and Claude models without additional training. Together, our findings establish frontier generalist VLMs as competitive closed-loop driving agents and highlight their potential for robust, adaptable driving through natural-language interaction.

## Summary (pipeline, original wording)

_No summary generated._
