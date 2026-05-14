# Lecture 5 — makemore pt 4: becoming a backprop ninja

**Video:** [Building makemore Part 4: Becoming a Backprop Ninja](https://www.youtube.com/watch?v=q8SA3rM6ckI)
*(sanity-check the URL when you start.)*

## Pre-lecture prep

1. **Matrix calculus identities** — gradient of `y = x @ W + b` w.r.t. `x`, `W`, `b`. MML §5.5 covers the chain rule on vector-valued functions.
2. **Broadcasting semantics in NumPy / PyTorch** — particularly that `sum` in the forward pass implies `broadcast` in the backward pass and vice versa.
3. Re-read your Lecture-1 notes. This lecture is Lecture 1 again, but on tensors instead of scalars.

## Build goal

Re-derive, by hand, the backward pass through every operation in the Lecture-4 MLP — cross-entropy, batchnorm, linear layers, tanh, embedding — and verify each `dX` against PyTorch's `.grad` to within numerical precision. No `.backward()` allowed in our own code path.

## Comprehension goal

By the end, I can explain:
- The four "atom" derivative patterns (broadcast → sum, sum → broadcast, elementwise, matmul) and how to recognise which applies in a given line
- Why the gradient through softmax+NLL collapses to `probs - one_hot(y)` (and why that's a numerically beautiful identity)
- The backward pass through BatchNorm including the `(N-1)`/`N` Bessel-correction subtlety
- How to use `cmp(name, dt, t)` as a debugging discipline — and what tolerances are reasonable

## Interview-grade questions

- "Derive the gradient of cross-entropy w.r.t. logits, end-to-end, on a whiteboard. No looking it up."
- "I have `y = x.sum(dim=1, keepdim=True)`. What's `dx` given `dy`? Now without `keepdim=True`?"
- "BatchNorm's backward pass has three terms. Sketch them and tell me which one is the 'centring' term and which is the 'scaling' term."
- "When is it actually worth knowing the manual backward — given autograd exists? Give me a real engineering scenario."

## Clinical-AI connection

*(Stub — fill after the lecture. The manual-backprop discipline is the foundation for reasoning about gradient checkpointing, mixed-precision numerical traps, and 'why is my fine-tune diverging?' debugging. Where would this matter at Heidi scale?)*
