# WAM Beats VLA on Most Tasks in a Controlled Comparison

- Paper: [2612.41454](https://arxiv.org/abs/2612.41454v1)
- Authors: Ying Wu, Boxuan Dong, Heshuai Li, Xuanchen Liu, Yuanhao Guo, Junyi Hu, Weijia Wu, Zhenxiong Tan, Weihao Yu
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #13 · Score: 0.3702
- Topics: Aerodynamics & CFD, Orbital Mechanics, Guidance, Navigation & Control

## Abstract

Comparisons between vision-language-action models (VLAs) and world action models (WAMs) usually conflate differences in pretrained backbones, action experts, and training data. We present a controlled comparison built on two pretrained backbones of comparable scale: Qwen3-VL-8B, and Wan2.2-TI2V-5B with its frozen 5.7B UMT5-XXL text encoder. We pair each backbone with an independently trained 638M-parameter flow-matching action expert of identical design, and train the resulting policies, Q-VLA and W-WAM, on the same robot demonstrations and training schedules. Following Fast-WAM, W-WAM predicts future frames only during training, so both policies generate actions directly from the current observation at inference. W-WAM beats Q-VLA on most tasks: it wins 62 of 114 tasks across LIBERO, RoboTwin, and RoboCasa, with 20 ties, and achieves higher overall success on all three benchmarks. Under perturbations, it wins 29 of 40 tasks on LIBERO-Plus and 32 of 40 on LIBERO-Pro, and its lead in overall success grows from 1.05 percentage points on LIBERO to 6.43 and 9.08, respectively. Across four real-world tasks, W-WAM completes 78% of standard trials versus 72% for Q-VLA, and 40% versus 26.67% with distractors. The gap also widens with more data: on RoboCasa, doubling the demonstrations while halving the epochs raises W-WAM success from 60.25% to 64.92%, while Q-VLA declines from 57.25% to 51.50%. The advantage comes from video supervision: it raises success by 10.65-16.00 points across six benchmark and data-scale settings, and without it W-WAM trails Q-VLA in all six. Letting W-WAM's action expert also attend to future video tokens during both training and inference adds a further 0.50-4.67 points over standard W-WAM. Code repository: https://github.com/iPPLab/WAM-vs-VLA

## Summary (pipeline, original wording)

- **Problem:** Comparisons between vision-language-action models (VLAs) and world action models (WAMs) usually conflate differences in pretrained backbones, action experts, and training data.
- **Method:** We present a controlled comparison built on two pretrained backbones of comparable scale: Qwen3-VL-8B, and Wan2.2-TI2V-5B with its frozen 5.7B UMT5-XXL text encoder.
- **Key result:** We present a controlled comparison built on two pretrained backbones of comparable scale: Qwen3-VL-8B, and Wan2.2-TI2V-5B with its frozen 5.7B UMT5-XXL text encoder.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** The advantage comes from video supervision: it raises success by 10.65-16.00 points across six benchmark and data-scale settings, and without it W-WAM trails Q-VLA in all six.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.41454v1
- **Key numbers:**
  - 8 reported value (B) — We present a controlled comparison built on two pretrained backbones of comparable scale: Qwen3-VL-8B, and Wan2.2-TI2V-5B with its frozen 5.7B UMT5-XXL text encoder. (source: https://arxiv.org/abs/2612.41454v1)
  - 5 reported value (B) — We present a controlled comparison built on two pretrained backbones of comparable scale: Qwen3-VL-8B, and Wan2.2-TI2V-5B with its frozen 5.7B UMT5-XXL text encoder. (source: https://arxiv.org/abs/2612.41454v1)
  - 5.7 reported value (B) — We present a controlled comparison built on two pretrained backbones of comparable scale: Qwen3-VL-8B, and Wan2.2-TI2V-5B with its frozen 5.7B UMT5-XXL text encoder. (source: https://arxiv.org/abs/2612.41454v1)
  - 638 reported value (M) — We pair each backbone with an independently trained 638M-parameter flow-matching action expert of identical design, and train the resulting policies, Q-VLA and W-WAM, on the same robot demonstrations  (source: https://arxiv.org/abs/2612.41454v1)
  - 62 reported value — W-WAM beats Q-VLA on most tasks: it wins 62 of 114 tasks across LIBERO, RoboTwin, and RoboCasa, with 20 ties, and achieves higher overall success on all three benchmarks. (source: https://arxiv.org/abs/2612.41454v1)
  - 114 reported value — W-WAM beats Q-VLA on most tasks: it wins 62 of 114 tasks across LIBERO, RoboTwin, and RoboCasa, with 20 ties, and achieves higher overall success on all three benchmarks. (source: https://arxiv.org/abs/2612.41454v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: design, control, benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We present a controlled comparison built on two pretrained backbones of comparable scale: Qwen3-VL-8B, and Wan2.2-TI2V-5B with its frozen 5.7B UMT5-XXL text encoder.; We pair each backbone with an independently trained 638M-parameter flow-matching action expert of identical design, and train the resulting policies, Q-VLA and W-WAM, on the same robot demonstrations and training schedul; The advantage comes from video supervision: it raises success by 10.65-16.00 points across six benchmark and data-scale settings, and without it W-WAM trails Q-VLA in all six.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
