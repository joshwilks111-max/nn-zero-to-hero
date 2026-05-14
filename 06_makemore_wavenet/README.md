# Lecture 6 — makemore pt 5: WaveNet-style architecture

**Video:** [Building makemore Part 5: Building a WaveNet](https://www.youtube.com/watch?v=t3YJ5hKiMQ0)
*(sanity-check the URL when you start.)*

## Pre-lecture prep

1. **WaveNet** ([van den Oord et al. 2016](https://arxiv.org/abs/1609.03499)) — skim §2 (the architecture). We're not implementing dilated causal convolutions exactly, but the tree-structured fusion idea is the point.
2. **Module-style PyTorch** — `nn.Module`, parameter registration, `.parameters()`, why a list of modules wants `nn.ModuleList`.
3. Optional: scan the diff between Lecture-3's flat-concat MLP and a tree-style fusion — what changes about which characters can talk to which.

## Build goal

Refactor the Lecture-3 MLP into a clean module-style codebase (`Linear`, `BatchNorm1d`, `Tanh`, `Embedding`, `FlattenConsecutive`, `Sequential` — all written from scratch), then evolve the architecture from a flat-concatenation MLP into a hierarchical tree where pairs of characters fuse into bigrams, pairs of bigrams fuse into quadgrams, etc. Push the context window from 3 to 8 and watch the loss drop.

## Comprehension goal

By the end, I can explain:
- Why the flat-MLP architecture wastes the structure in its inputs (the first linear layer collapses positional information immediately)
- What "fusing pairs" is doing in tensor-shape terms, and why it's equivalent to a 1D causal conv with kernel 2 stride 2
- Why deeper context + the same parameter budget can still improve loss (where the parameters are spent matters)
- Why batchnorm's running-mean handling needs care when the batch dimension is no longer rank-2
- The pytorch-internals lesson: every `nn.Module` is just a parameter container with a `__call__`

## Interview-grade questions

- "WaveNet uses dilated causal convolutions. What's 'dilated' buying you that strided convolutions don't?"
- "Why is `FlattenConsecutive(2)` mathematically equivalent to a particular Conv1d? Be precise."
- "You scale context from 3 to 16 and loss barely improves. What's the most likely bottleneck — capacity, optimisation, or data?"
- "Sketch the receptive field of a 4-layer fuse-pairs network on a sequence of 16 tokens."

## Clinical-AI connection

*(Stub — fill after the lecture. Hierarchical fusion = the conceptual ancestor of how transformers route information up the stack. Where does receptive-field reasoning matter in clinical text — long consultation transcripts, multi-document RAG, long-form report generation?)*
