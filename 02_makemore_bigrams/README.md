# Lecture 2 — makemore pt 1: bigram language model

**Video:** [The spelled-out intro to language modeling: building makemore](https://www.youtube.com/watch?v=PaCmpygFfXo)
*(sanity-check the URL when you start.)*

## Pre-lecture prep

1. **Discrete probability & categorical distributions** — MML §6.2 / §6.4. Joint, conditional, marginal — and the difference between counting and modelling.
2. **Maximum likelihood & negative log-likelihood** — MML §8.2. NLL is the loss; understand why minimising it = maximising the data's probability under the model.
3. **One-hot encoding & matrix multiplication as lookup** — embedding tables in disguise.

## Build goal

Two passes at the same problem, on `names.txt`:

1. **Counting model** — build a 27×27 bigram count matrix, normalise rows to a probability distribution, sample new names by walking the chain, and compute average NLL on the training set.
2. **Neural-net model** — re-frame the *exact same* bigram model as a single linear layer (27 → 27) trained by gradient descent on NLL, and confirm we recover the same probabilities (and the same loss) as counting.

## Comprehension goal

By the end, I can explain:
- Why the neural-net version and the counting version converge to the same answer (and what regularisation corresponds to "add-1 smoothing" in counts)
- Why `F.cross_entropy` is preferred over a hand-rolled `-logits.log_softmax(...).gather(...)` (numerical stability)
- What `F.one_hot @ W` is doing that `W[idx]` would do faster, and why both are valid
- Why we sample from `torch.multinomial` rather than always taking `argmax`
- The shape of the loss surface for a single linear layer on a categorical target

## Interview-grade questions

- "Bigrams capture context of length 1. Quantify what they *can't* model — give me a name that the bigram model would assign reasonable probability to but a human would reject."
- "You trained on NLL and got 2.45. What does that number actually mean in bits per character, and why do we care?"
- "Show me the gradient of cross-entropy loss w.r.t. the logits. Why is it `softmax(logits) - one_hot(y)`?"
- "If I added a small constant to every count before normalising, what's the equivalent in the neural-net formulation?"

## Clinical-AI connection

*(Stub — fill after the lecture. Where does NLL / cross-entropy show up in Heidi-shaped systems? Eval of generated reports against gold? Calibration of a clinical classifier? When is a 'bigram-strength' model embarrassingly enough for some clinical sub-task?)*
