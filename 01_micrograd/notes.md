# Notes

## Conceptual scaffolding (pre-code)

*Built collaboratively before writing any micrograd code. Capturing the corrections explicitly so misconceptions don't sneak back in.*

### Derivatives, operationally

- `dL/da = -3` reads as **"per unit nudge in `a`, L changes by −3"** — denominator is what you wiggle, numerator is what responds. (My first instinct flipped this; flip is fatal for backprop sign reasoning.)
- It's a **local linear approximation**. Only valid for small ε.
- Operational use → **gradient descent**: `a ← a − lr · (dL/da)`. The minus sign in the update is what turns "grad points uphill" into "we step downhill."
- "Derivative" (1D, scalar) vs "gradient" (vector of partials). Karpathy uses them loosely.

### Why Karpathy starts numerical, not symbolic

- The wiggle definition `(f(x+h) − f(x))/h` is the **generic** tool — works on *any* function we can evaluate, including a 175B-param transformer.
- `6x − 4` is the **special-case shortcut** — only exists for textbook functions.
- Pedagogically: forces "sensitivity" as the mental model, not "memorize a formula."
- Architecturally: micrograd never does symbolic calculus. Each op carries a hand-coded local derivative; the chain rule composes them.

### The two scales (do not conflate)

1. **Single forward+backward pass** — one snapshot. Forward writes the graph implicitly; backward fills in `.grad` on every node, walking reverse topological order.
2. **Training loop** — many passes. Each step: forward → backward → `θ ← θ − lr · θ.grad`. Loss curve drops over many steps; grads shrink near a minimum.

My early instinct ("grads shrink as we approach the minimum") was correct — but it lives on scale 2, not scale 1. I was applying it to the wrong axis.

### What a `Value` node stores

| About itself | About its history (= the graph) |
|---|---|
| `.data` (the scalar) | `_prev` (parents) |
| `.grad` (dL/d(this node), filled in during backward) | `_op` (which op produced me) |
|  | `_backward` (closure: local chain-rule rule for my op) |

The history bucket is the **edge into the graph**. The forward pass writes it as a side-effect of arithmetic; `.backward()` later traverses it in reverse topological order, calling each parked `_backward` to push grad into parents.

Local recipes (preview):
- `+` : grad copies through to each parent unchanged.
- `*` : each parent gets grad scaled by the **other** parent's `.data`.

### Forward vs backward — canonical version

> **Forward** runs left-to-right and produces *one number*: L.
> **Backward** runs right-to-left and produces *one `.grad` per node*: how L would respond if you nudged that node's `.data`.

The "chain rule in action" is just: each edge contributes one local derivative factor; walking the graph composes them.

### Data vs parameters (the misconception that took longest to kill)

- **Data** is given; we never update it. Data leaf `.grad` is computed as a side-effect and **thrown away**.
- **Parameters (weights)** are random at init; we update them. Weight leaf `.grad` is what we *act on*: `w.data -= lr · w.grad`.
- I was thinking the input values were "what we wiggle" — wrong. We choose the *form* of the model and the loss; we *learn* θ; data is sacred.

Asterisk: data grads aren't useless universally — adversarial examples, saliency maps, input optimization all use them. **Saliency on inputs is the Heidi-relevant case** (e.g. "which region of the X-ray did the model rely on?"). But for vanilla training, ignore.

### The loss, geometrically

- 2D linear regression picture: line `y = m·x + b`, data points scattered. Per-point loss = vertical gap. Total loss = **sum/mean** of gaps (usually **squared** → MSE).
- Loss almost never reaches zero on real data, and we don't want it to in the classical regime (overfit).
- **Caveat I had to walk back**: "low loss = bad" is regime-dependent. Modern LLM-scale results (double descent, grokking, single-epoch foundation pretraining) complicate the classical bias-variance story. But the classical intuition still applies in **small-data / fine-tuning** regimes — i.e. most Heidi-style clinical work. Know which regime you're in.

### The whole game in one paragraph

> We have data. We choose a model architecture (form) and a loss (yardstick). The model has parameters θ that start random. Forward produces a prediction and a loss. Backward gives `dL/dθ` for every parameter. We nudge θ to lower L. Repeat. Micrograd is the autograd engine for that loop, in 200 lines of Python.

### Misconceptions I tripped on (so I notice them again)

1. Flipped the derivative ratio (numerator vs denominator).
2. Confused "intermediate node needs its own grad" with "grads shrink as we approach the minimum" — different time scales.
3. Conflated three different ideas under "all AI is vectors lining up" — loss minimization vs embedding cosine similarity vs next-token argmax. **They are not the same thing.** RAG uses one; training uses another; inference uses another.
4. "Biological imperative" for ANN simplicity — no, it's *mathematical* (differentiability + GPU matmul). The neuron metaphor is mostly vestigial.
5. Thought we were searching for the **loss function**. No — loss is *defined*, we search for **parameters θ** inside a model whose form we also defined.
6. Thought data values get "wiggled" during training. No — only parameters are wiggled.

## Predictions log

*(Before running each block, capture: what I predicted, what actually happened, the gap. Filled in collaboratively during `/build-with-me`.)*

| Block | My prediction | Actual outcome | Gap / lesson |
|-------|---------------|----------------|--------------|
|       |               |                |              |

## What clicked (~100 words)

*(Fill in at end of lecture.)*

## Still fuzzy

*(One thing I haven't fully internalised yet.)*

## Clinical-AI / Heidi connection

*(One concrete connection — RAG, eval, attention-as-similarity-kernel, scaling laws, tokenization quirks in medical text, etc.)*

## Anti-bluff drill — graded

*(Filled by `/anti-bluff` at lecture close. Strict grading. Names what I got wrong and what to revisit.)*
