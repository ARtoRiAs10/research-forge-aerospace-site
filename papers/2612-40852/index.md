# Attention-Guided Multimodal Physiological Signal Fusion Network for Driver Cognitive Workload Recognition

- Paper: [2612.40852](https://arxiv.org/abs/2612.40852v1)
- Authors: Wenzhuo Liu, Yifan Duan, Qiannan Guo, Yunsheng Du, Zhaokun Chen, Zikun Zhou, Zirui Li, Chen Lv, Wenshuo Wang, Huaping Liu
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #12 · Score: 0.3771
- Topics: Aeroacoustics

## Abstract

Driver cognitive workload recognition is crucial for driving safety and intelligent driving assistance systems. Multimodal physiological signals provide a promising approach for cognitive workload assessment by directly reflecting human drivers' internal cognitive states. However, multi-scale spatio-temporal variations in physiological signals and temporal asynchrony across modalities limit the modeling of cognitive workload-related information (e.g., short-term fluctuations, long-term temporal dependencies). To address these issues, we propose an Attention-Guided Multimodal Physiological Signal Fusion Network (AMPF-Net), which utilizes EEG, ECG, EDA, and gaze for end-to-end driver cognitive workload recognition. The proposed network consists of two key components: Global-Local Spatio-Temporal Feature Extraction Backbone (GL-STFB) and Round-Robin Cross-Attention Fusion Module (RCFM). GL-STFB extracts workload-related features through multi-scale spatio-temporal modeling and cross-scale interaction. RCFM employs a round-robin cross-attention mechanism to select and align complementary cross-modal features at different time steps, improving the quality of fused features. We evaluate the proposed method on the public CL-Drive, CLARE, and ADABase datasets using both 10-fold and leave-one-subject-out cross-validation. Experimental results show that AMPF-Net achieves state-of-the-art performance under multiple modality combinations. The code is available at https://github.com/Wenzhuo-Liu/AMPF-Net.

## Summary (pipeline, original wording)

- **Problem:** However, multi-scale spatio-temporal variations in physiological signals and temporal asynchrony across modalities limit the modeling of cognitive workload-related information (e.g., short-term fluctuations, long-term temporal dependencies).
- **Method:** To address these issues, we propose an Attention-Guided Multimodal Physiological Signal Fusion Network (AMPF-Net), which utilizes EEG, ECG, EDA, and gaze for end-to-end driver cognitive workload recognition.
- **Key result:** We evaluate the proposed method on the public CL-Drive, CLARE, and ADABase datasets using both 10-fold and leave-one-subject-out cross-validation.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, multi-scale spatio-temporal variations in physiological signals and temporal asynchrony across modalities limit the modeling of cognitive workload-related information (e.g., short-term fluctuations, long-term temporal dependencies).
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.40852v1
- **Key numbers:**
  - 10 reported value — We evaluate the proposed method on the public CL-Drive, CLARE, and ADABase datasets using both 10-fold and leave-one-subject-out cross-validation. (source: https://arxiv.org/abs/2612.40852v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Multimodal physiological signals provide a promising approach for cognitive workload assessment by directly reflecting human drivers' internal cognitive states.; To address these issues, we propose an Attention-Guided Multimodal Physiological Signal Fusion Network (AMPF-Net), which utilizes EEG, ECG, EDA, and gaze for end-to-end driver cognitive workload recognition.; RCFM employs a round-robin cross-attention mechanism to select and align complementary cross-modal features at different time steps, improving the quality of fused features.; We evaluate the proposed method on the public CL-Drive, CLARE, and ADABase datasets using both 10-fold and leave-one-subject-out cross-validation.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
