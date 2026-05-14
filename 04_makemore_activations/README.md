# Lecture 4 — makemore pt 3: activations, gradients, BatchNorm

**Video:** [Building makemore Part 3: Activations & Gradients, BatchNorm](https://www.youtube.com/watch?v=P6sfmUTpUmc)
*(sanity-check the URL when you start.)*

## Pre-lecture prep

1. **Kaiming He initialisation** ([He et al. 2015](https://arxiv.org/abs/1502.01852)) — skim §2.2 for the `gain / sqrt(fan_in)` derivation.
2. **BatchNorm** ([Ioffe & Szegedy 2015](https://arxiv.org/abs/1502.03167)) — skim §3 (the algorithm) and §3.1 (training vs. inference behaviour).
3. **Saturation of `tanh` / sigmoid** — why activations stuck at ±1 kill the gradient.

## Build goal

Take the Lecture-3 MLP and instrument it: visualise the distribution of activations and gradients across every layer at init and during training. Then fix the pathologies in order:
- Tame the initial logits (avoid the absurd initial loss)
- Tame the first-hidden-layer `tanh` saturation (Kaiming-init the weights)
- Add BatchNorm to the hidden layer; reason about train vs. eval mode and the running-mean buffer
- Show that with BN the precise scaling of the previous weight matrix barely matters

## Comprehension goal

By the end, I can explain:
- Why an untrained net's loss should equal `log(vocab_size)` and what it means if it's much higher
- The Kaiming-init formula and *why* the gain depends on the activation
- What "internal covariate shift" was claimed to be, and the modern view (BN works, but the original mechanistic story was wrong)
- Why BN at inference uses running stats and what happens if you forget `model.eval()`
- The dead-neuron failure mode of ReLU and the saturation failure mode of `tanh`

## Interview-grade questions

- "BN couples examples in a batch. What problem does that create in production, and how does LayerNorm sidestep it?"
- "Show me, on a whiteboard, why Kaiming init for ReLU uses `sqrt(2 / fan_in)` and not `sqrt(1 / fan_in)`."
- "If you remove BN and instead just multiply the weights at init by the right scalar, can you recover BN's stability? What do you give up?"
- "You see training loss is fine but eval loss is terrible specifically after adding BN. Top three suspects, in order?"

## Clinical-AI connection

*(Stub — fill after the lecture. BatchNorm vs. LayerNorm matters in production transformer inference. Why does every modern LLM use LN, not BN? How does this connect to batched clinical-text inference at Heidi-scale?)*
