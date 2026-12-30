# Trained Spatiotemporal Regularization for Perfusion MRI Deconvolution

- Paper: [2612.47095](https://arxiv.org/abs/2612.47095v1)
- Authors: Debarghya Nandi, Trishit Mukherjee, Kunal N. Chaudhury
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

In dynamic susceptibility contrast MRI, cerebral perfusion is estimated by deconvolving tissue concentration curves using an arterial input function (AIF). This is an ill-conditioned inverse problem that is commonly addressed using regularization. Motivated by advances in denoiser-driven regularization, we propose using a trained denoiser to exploit spatiotemporal correlations in tissue impulse responses. The denoiser is trained independently of the AIF-based forward model, and its residual defines the gradient of a smooth, strongly convex regularizer. We incorporate this regularizer into a model-based reconstruction framework and enforce nonnegativity of tissue responses. The resulting variational problem has a unique minimizer, which can be recovered using projected gradient descent with guaranteed linear convergence. We evaluate the method on held-out synthetic perfusion data generated from bi-exponential and pharmacokinetic models. In the nominal-AIF comparison against the reconstruction baselines, our method achieves the lowest CBF, CBV, MTT, and tissue-response NRMSE errors for both response families. Unlike the end-to-end-trained baseline, it maintains reconstruction accuracy across varying AIFs without retraining or parameter retuning.

## Summary (pipeline, original wording)

_No summary generated._
