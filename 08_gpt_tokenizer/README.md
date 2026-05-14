# Lecture 8 — Let's build the GPT tokenizer

**Video:** [Let's build the GPT Tokenizer](https://www.youtube.com/watch?v=zduSFxRajkE)
*(sanity-check the URL when you start.)*

## Pre-lecture prep

1. **Byte-Pair Encoding (BPE)** — original idea: [Sennrich et al. 2015](https://arxiv.org/abs/1508.07909). Skim §3.
2. **Unicode, UTF-8 encoding, code points vs. bytes.** This trips up almost everyone. Be clear on "a character" vs. "a code point" vs. "a byte."
3. **GPT-2's regex pre-tokenisation** — why merging across whitespace is intentionally prevented, and why digits are split.

## Build goal

Build a complete BPE tokenizer from first principles:
- `BasicTokenizer` — vanilla byte-level BPE: train on text, learn merges, encode / decode round-trip
- `RegexTokenizer` — add GPT-2's pre-tokenisation regex so merges respect word boundaries
- Special tokens (`<|endoftext|>` etc.) and how they slot in
- Inspect `tiktoken` outputs and reproduce a handful of GPT-2 / GPT-4 token IDs by hand to confirm we match

## Comprehension goal

By the end, I can explain:
- Why we tokenize bytes, not characters, and what we gain from operating in 0–255 space
- The training loop: count adjacent pairs → merge most-common → record merge → repeat
- Why GPT-2 puts a leading space inside the token (` hello` vs. `hello` are different tokens)
- The classic tokenizer-induced bugs: trailing whitespace, capitalisation, numbers, non-English scripts, code, the SolidGoldMagikarp class of glitch tokens
- Why tokenisation is *not* a "preprocessing step" — it shapes everything downstream including loss, eval, and prompt sensitivity

## Interview-grade questions

- "Walk me through encoding `'hello world'` step by step with a tiny vocab. Where do merges fire?"
- "Why does the model often perform worse on numbers, and what would a fix at the tokenizer level look like?"
- "Tokenization sits outside the gradient path. Argue for or against treating it as a hyperparameter worth optimising."
- "A medical record contains `mg/kg/day`. Predict how GPT-4's tokenizer will split that, and explain why it matters for downstream clinical extraction."

## Clinical-AI connection

*(Stub — fill after the lecture. Tokenisation quirks in medical text — drug names, dosages, lab values, abbreviations — directly affect every Heidi-shaped product. Capture concrete examples once you've seen the BPE mechanism.)*
