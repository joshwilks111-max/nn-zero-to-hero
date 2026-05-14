# Lecture 7 — Let's build GPT from scratch

**Video:** [Let's build GPT: from scratch, in code, spelled out](https://www.youtube.com/watch?v=kCc8FmEb1nY)
*(sanity-check the URL when you start.)*

## Pre-lecture prep

1. **Attention is All You Need** ([Vaswani et al. 2017](https://arxiv.org/abs/1706.03762)) — §3 (architecture), §3.2.1–§3.2.2 (scaled dot-product + multi-head). Re-skim *after* the lecture too; it reads differently both times.
2. **Softmax, dot products as similarity** — MML §3 on inner products. Attention is "weighted average over the past, where weights are softmax(query · key)."
3. **Residual connections & LayerNorm** — why deep stacks need them. *Pre-norm vs. post-norm* is a real architectural decision worth knowing.

## Build goal

A decoder-only transformer trained on the Tiny Shakespeare corpus:
- Character-level tokeniser
- Token + positional embeddings
- A `Block` = multi-head self-attention + feed-forward + residuals + LayerNorm (pre-norm)
- Causal masking via the lower-triangular `tril`
- Stack `N` blocks, final LayerNorm, linear head to vocab
- Train, sample, watch it learn Shakespearean rhythm from scratch

## Comprehension goal

By the end, I can explain:
- The query / key / value mental model — and *why* it's not just a fancy weighted average
- Why we divide by `sqrt(d_k)` (and what happens to softmax sharpness if we don't)
- Why causal masking via `masked_fill(tril == 0, -inf)` works (and why pre-softmax, not post-softmax)
- The role of the feed-forward MLP inside a block (per-token computation; attention is the only place tokens talk)
- Why we use multiple heads instead of one wide head
- Pre-norm vs. post-norm and why modern stacks default to pre-norm

## Interview-grade questions

- "Walk me through the shape of every tensor in one forward pass of a single attention head. B=4, T=8, C=32, head_size=16."
- "Why does attention have quadratic cost in sequence length, and what's the lower bound any approximate-attention method must beat?"
- "If I deleted the residual connections, what specifically breaks first — gradient flow at init, training dynamics late in training, or final loss? Defend your ordering."
- "Multi-head with `h` heads of dim `d/h` has the same parameter count as one head of dim `d`. So what does multi-head actually buy you?"

## Clinical-AI connection

*(Stub — fill after the lecture. This is the architecture that everything Heidi-shaped runs on. Where does attention-as-similarity-kernel reasoning show up in RAG retrievers, eval suites, prompt-design intuition? When does causal masking matter vs. bidirectional?)*
