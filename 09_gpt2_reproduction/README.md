# Lecture 9 — Let's reproduce GPT-2 (124M)

**Video:** [Let's reproduce GPT-2 (124M)](https://www.youtube.com/watch?v=l8pRSuU81PU)
*(sanity-check the URL when you start.)*

## Pre-lecture prep

1. **GPT-2 paper** ([Radford et al. 2019](https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf)) — architecture notes (§2). Then the GPT-3 paper ([Brown et al. 2020](https://arxiv.org/abs/2005.14165)) §2 / Appendix B for the optimiser and schedule details Karpathy follows.
2. **Mixed precision (bf16 / fp16) & TF32** — what each does to numerics and throughput. The lecture is heavy on this.
3. **Distributed Data Parallel (DDP)** — the gradient-averaging mental model.
4. **HellaSwag eval** — what it measures and why it's a sanity check, not an endpoint.

## Build goal

A faithful from-scratch reproduction of GPT-2 124M, trained on a tokenised slice of FineWeb-Edu:
- Architecture matching the GPT-2 paper exactly (incl. weight tying, init scaling for residual stream)
- AdamW with the published hyperparameters; cosine LR schedule with warmup; gradient clipping
- Mixed-precision training (`bf16` autocast), TF32 matmul, `torch.compile`
- Gradient accumulation to hit the paper's batch size on a single GPU
- DDP across multiple GPUs if available
- Periodic HellaSwag eval to confirm we're tracking GPT-2's reported numbers

## Comprehension goal

By the end, I can explain:
- Every architectural deviation from the Lecture-7 toy GPT (weight tying, residual init scaling, the GELU choice)
- Why the optimiser config (betas, eps, weight decay, decoupled weight decay on 2D params only) is what it is
- The full memory budget: parameters + gradients + optimiser state + activations + KV cache
- Why gradient accumulation is mathematically equivalent to a bigger batch (and where the equivalence breaks)
- DDP's all-reduce: when it fires, what it averages, and the bucket-overlap optimisation
- What HellaSwag is *actually* testing and why "matching GPT-2 on HellaSwag" doesn't mean you matched GPT-2

## Interview-grade questions

- "Walk me through the memory footprint of training a 124M model in bf16 with AdamW. Be precise about gradient + optimiser-state sizes."
- "Why does Karpathy use bf16 autocast but keep the optimiser state in fp32? What goes wrong if you don't?"
- "Gradient accumulation N steps with batch B is 'equivalent' to one step with batch N·B. Name two ways that equivalence is a lie."
- "You reproduce GPT-2 and match validation loss but underperform on HellaSwag. What's the most likely cause, and how would you confirm?"
- "Sketch the scaling-law intuition behind why GPT-2 124M is the size it is — what's the rough compute-optimal trade-off you'd expect Chinchilla to recommend instead?"

## Clinical-AI connection

*(Stub — fill after the lecture. Pre-training compute economics, the parameters-vs-data trade-off, and 'why we don't pretrain our own clinical LLM from scratch' — all live here. Capture the strategic implication for Heidi-shaped products: where pre-training matters vs. where fine-tuning / prompting / RAG dominates the cost curve.)*
