# OmniRUA: A Unified Model for Real-Time and Full-Duplex Robot-Use Agents

- Paper: [2612.45239](https://arxiv.org/abs/2612.45239v1)
- Authors: Yixiang Zhu, Chenxi Xu, Jiangtao Xu, Yonghan Jiang, Ruilong Wu, Yusong Hu, Xinyu Chen
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #10 · Score: 0.3855
- Topics: Aerodynamics & CFD

## Abstract

Multimodal foundation models still operate in a stop-and-wait, half-duplex cycle, staying blind and deaf between requests. Chaining separate speech, vision, and planning models fragments shared context and compounds noisy transcription errors, whereas running every layer on every frame is too slow and grows key-value (KV) caches linearly. Unifying continuous monitoring, native speech interruption, and bounded memory inside one model causes three failures: unstable speech training from mismatched modality scales, incomplete KV caches when early exit skips upper layers, and falsely claiming unspoken words were said. We introduce OmniRUA, a unified hybrid vision-language model combining a vocabulary-anchored speech bridge with token-gated adapters that preserve non-audio outputs, mid-depth early exit with asynchronous KV backfill, and O(1) tiered memory with interruption rollback. Across 12 unseen bilingual audio tests, OmniRUA-27B beats external ASR pipelines by +13.7 to +27.5 points on noisy 10 dB English commands with 100% Xiangqi recall and zero false stops. Asynchronous backfill speeds up 8K-token foreground prefill by 3.8-5.8x on B200, while single-GPU OmniRUA-9B monitors at 27-35 Hz on one RTX 5090, issues an arm-halt command in 57-85 ms, and reaches 86.7%-100.0% success (167/180 trials) across six live 1.0x tabletop tasks.

## Summary (pipeline, original wording)

- **Problem:** Multimodal foundation models still operate in a stop-and-wait, half-duplex cycle, staying blind and deaf between requests.
- **Method:** We introduce OmniRUA, a unified hybrid vision-language model combining a vocabulary-anchored speech bridge with token-gated adapters that preserve non-audio outputs, mid-depth early exit with asynchronous KV backfill, and O(1) tiered memory with interruption rollback.
- **Key result:** We introduce OmniRUA, a unified hybrid vision-language model combining a vocabulary-anchored speech bridge with token-gated adapters that preserve non-audio outputs, mid-depth early exit with asynchronous KV backfill, and O(1) tiered memory with interruption rollback.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Unifying continuous monitoring, native speech interruption, and bounded memory inside one model causes three failures: unstable speech training from mismatched modality scales, incomplete KV caches when early exit skips upper layers, and falsely claiming unspoken words were said.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.45239v1
- **Key numbers:**
  - 12 reported value — Across 12 unseen bilingual audio tests, OmniRUA-27B beats external ASR pipelines by +13.7 to +27.5 points on noisy 10 dB English commands with 100% Xiangqi recall and zero false stops. (source: https://arxiv.org/abs/2612.45239v1)
  - 27 reported value (B) — Across 12 unseen bilingual audio tests, OmniRUA-27B beats external ASR pipelines by +13.7 to +27.5 points on noisy 10 dB English commands with 100% Xiangqi recall and zero false stops. (source: https://arxiv.org/abs/2612.45239v1)
  - 13.7 reported value — Across 12 unseen bilingual audio tests, OmniRUA-27B beats external ASR pipelines by +13.7 to +27.5 points on noisy 10 dB English commands with 100% Xiangqi recall and zero false stops. (source: https://arxiv.org/abs/2612.45239v1)
  - 27.5 reported value — Across 12 unseen bilingual audio tests, OmniRUA-27B beats external ASR pipelines by +13.7 to +27.5 points on noisy 10 dB English commands with 100% Xiangqi recall and zero false stops. (source: https://arxiv.org/abs/2612.45239v1)
  - 10 reported value — Across 12 unseen bilingual audio tests, OmniRUA-27B beats external ASR pipelines by +13.7 to +27.5 points on noisy 10 dB English commands with 100% Xiangqi recall and zero false stops. (source: https://arxiv.org/abs/2612.45239v1)
  - 100 reported value (%) — Across 12 unseen bilingual audio tests, OmniRUA-27B beats external ASR pipelines by +13.7 to +27.5 points on noisy 10 dB English commands with 100% Xiangqi recall and zero false stops. (source: https://arxiv.org/abs/2612.45239v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: real-time
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: We introduce OmniRUA, a unified hybrid vision-language model combining a vocabulary-anchored speech bridge with token-gated adapters that preserve non-audio outputs, mid-depth early exit with asynchronous KV backfill, an; Across 12 unseen bilingual audio tests, OmniRUA-27B beats external ASR pipelines by +13.7 to +27.5 points on noisy 10 dB English commands with 100% Xiangqi recall and zero false stops.; Asynchronous backfill speeds up 8K-token foreground prefill by 3.8-5.8x on B200, while single-GPU OmniRUA-9B monitors at 27-35 Hz on one RTX 5090, issues an arm-halt command in 57-85 ms, and reaches 86.7%-100.0% success 
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
