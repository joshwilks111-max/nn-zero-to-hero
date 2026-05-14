---
name: lecture-start
description: Start a lecture from Karpathy's Z2H series — probe what Josh already knows, suggest prep, set up the predictions log. Use when Josh says "let's start lecture N" / "open lecture N" / "kick off micrograd" etc.
---

# /lecture-start — open a lecture

## Inputs

- Lecture number `N` (1–9). If Josh didn't specify, ask which one.

## Steps

1. **Open the lecture README.** Read `0N_*/README.md` end-to-end. Surface the YouTube link, prep, build goal, and interview-grade questions.

2. **Probe priors — ask ONE Socratic question** (not three, not a list). Pick the question most likely to surface a misconception. Examples by lecture:
   - L1 micrograd: *"In one sentence — what is the chain rule actually doing when we backprop through a graph?"*
   - L3 MLP: *"When we look up `C[ix]` for a batch of indices, why does that have a gradient? Where does it 'flow' to?"*
   - L7 GPT: *"Attention is sometimes pitched as 'a weighted average of past tokens.' What's the question I should ask to find out if you actually understand it?"*

3. **Wait for Josh's answer.** Don't pre-emptively explain. Once he answers:
   - If solid: confirm, then extend with the nuance he didn't mention.
   - If fuzzy: name the misconception explicitly, then rebuild from first principles.
   - If "I don't know": that's a fine answer — move to step 4 without judgement.

4. **Suggest 2–3 prep items.** Pull from the lecture README's prep section. Prefer MML chapter pointers and 3Blue1Brown videos he can skim in 20 minutes before pressing play. If a key paper is referenced, link it.

5. **Set up `notes.md`.** Confirm the Predictions log table is in place and remind him: predictions go in *before* we run code, actuals *after*.

6. **Hand off.** End with: *"Ready to start? When you've watched (or watched-enough) the lecture, run `/build-with-me` and we'll build the implementation block-by-block."*

## Hard rules

- Only ONE Socratic question. Resist the list.
- Don't lecture before Josh has answered. Surface the misconception first.
- Don't tell him what to think about the clinical-AI connection — that's his to fill in at lecture close.
