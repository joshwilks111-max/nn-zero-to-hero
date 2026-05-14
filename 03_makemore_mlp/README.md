# Lecture 3 — makemore pt 2: MLP (Bengio 2003)

**Video:** [Building makemore Part 2: MLP](https://www.youtube.com/watch?v=TCH_1BHY58I)
*(sanity-check the URL when you start.)*

## Pre-lecture prep

1. **Bengio et al. 2003 — "A Neural Probabilistic Language Model"** ([paper](https://www.jmlr.org/papers/volume3/bengio03a/bengio03a.pdf)). The lecture is a direct re-implementation. Skim §3 (the architecture).
2. **Continuous optimisation: SGD, learning rate, mini-batches** — MML §7.1.
3. **Embedding lookups as differentiable** — why `C[ix]` has a gradient flowing back into `C`.

## Build goal

A character-level MLP language model on `names.txt`:
- Context window of 3 characters
- Embedding table `C` (27 × n_embd)
- One hidden layer with `tanh`
- Output layer to 27 logits + cross-entropy
- Mini-batch SGD with manual learning-rate decay
- Train / dev / test split, learning-rate finder, loss curves

## Comprehension goal

By the end, I can explain:
- Why an embedding table is just a learnable lookup of a one-hot @ matrix
- The shape transformations end-to-end (and why `view`/`-1` is used at the embedding-to-hidden seam)
- Why we split into train/dev/test and what each split is *for*
- The learning-rate-finder trick (sweep LR exponentially, plot loss, pick the elbow)
- Why mini-batching trades gradient noise for wall-clock throughput

## Interview-grade questions

- "Bengio uses a context window of 3. What's the practical reason you can't just crank it to 100 here?"
- "Sketch the forward pass with explicit shapes for a batch of 32, context 3, embedding dim 10, hidden 200, vocab 27."
- "Why does the training loss drop fast then plateau? What does the plateau usually mean about the model vs. the data?"
- "If I doubled the embedding dim and halved the hidden layer, would you expect loss to go up, down, or stay roughly equal? Defend your answer."

## Clinical-AI connection

*(Stub — fill after the lecture. Embedding tables are the conceptual root of every clinical NLP system that turns ICD codes / SNOMED concepts / drug names into vectors. Where in Heidi-shaped systems does this idea show up?)*
