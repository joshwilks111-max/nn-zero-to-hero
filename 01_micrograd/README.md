# Lecture 1 — micrograd: building an autograd engine from scratch

**Video:** [The spelled-out intro to neural networks and backpropagation: building micrograd](https://www.youtube.com/watch?v=VMj-3S1tku0)
*(sanity-check the URL when you start — Karpathy occasionally re-pins.)*

## Pre-lecture prep

Skim before watching:

1. **Chain rule** (single-variable and multivariate) — MML §5.2.2 / §5.5. The whole lecture is the chain rule applied recursively to a DAG of operations.
2. **Partial derivatives & gradients** — MML §5.1–§5.4. Be comfortable with "gradient of a scalar loss w.r.t. a vector of parameters."
3. *(Optional)* 3Blue1Brown — *Backpropagation calculus* (~10 min). Visual intuition for what `.backward()` is actually doing.

## Build goal

A scalar-valued autograd engine (`Value` class) that:
- Tracks the operations that produced each value (the computational graph)
- Implements `__add__`, `__mul__`, `tanh`, `exp`, `pow`, etc. with their local derivatives
- Walks the graph in reverse topological order to accumulate gradients via the chain rule
- Wraps the engine in a tiny `Neuron` / `Layer` / `MLP` API that we train on a 4-point toy classification task

## Comprehension goal

By the end, I can explain:
- Why each op needs both a forward value *and* a `_backward` closure
- Why we accumulate (`+=`) into `.grad` rather than assign
- Why we topologically sort before `.backward()` runs
- What "leaf node" means and why only leaves get their gradients consumed by the optimiser
- Why `.zero_grad()` exists and what goes wrong without it

## Interview-grade questions (the Heidi MK bar)

- "Walk me through what happens, op by op, when I call `.backward()` on a 3-deep expression."
- "Why does PyTorch's autograd default to accumulating gradients rather than overwriting? When would you actually want that behaviour?"
- "If I implemented `__mul__` but forgot to set `other = Value(other)` for the Python-int case, where exactly would it blow up?"
- "Sketch the memory cost of autograd. What's stored, and when can it be released?"

## Clinical-AI connection

*(Stub — fill in after the lecture. Prompt: where does the idea of 'gradient through a graph of operations' show up in clinical AI systems you actually work with? RAG re-ranker training? Fine-tuning a Heidi report-generation model? Eval-driven prompt tuning treated as a discrete-optimisation cousin of backprop?)*
