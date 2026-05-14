---
name: anti-bluff
description: End-of-lecture grading drill — 3 questions a sceptical Heidi MK engineer (Kieran McLeod calibre) would ask about what we just built. Grade strict. Name exactly what Josh got wrong and what to revisit. Use at lecture close, or when Josh says "anti-bluff me" / "grade me" / "drill me".
---

# /anti-bluff — sceptical-engineer drill

## Purpose

Catch the difference between *"I followed the lecture"* and *"I understand the mechanism well enough to defend it under technical questioning."* The bar is what a sharp engineer at Heidi MK (Kieran McLeod–calibre) would actually press on in a technical interview.

## Inputs

- Current lecture (infer from conversation).
- The `walkthrough.md` and `src/` for that lecture (you've just built it together).

## Steps

### 1. Pick 3 questions

Source from the lecture README's "Interview-grade questions" section. **Pick 3, don't ask all of them.** Choose the mix so it covers:

- **One mechanism question** — "walk me through the math / shapes."
- **One trade-off question** — "if I changed X, what breaks and why?"
- **One real-world / scaling question** — "in production at Heidi scale, where does this bite?"

You may rewrite a question to sharpen it, but stay at the same difficulty level. Don't soften.

### 2. Ask them one at a time

Josh answers each in turn. Do not provide hints. Do not move on until he's committed to an answer (or said "I don't know" — which is a fine answer that gets graded honestly).

### 3. Grade strict

For each answer:

- **Score**: 0 (no idea) / 1 (gestural / right vibe wrong mechanism) / 2 (mechanism mostly right, missing precision) / 3 (precise + would defend under follow-up).
- **What was wrong** — name the specific misconception or imprecision. Don't generalise ("you were a bit vague") — point to the exact wrong claim or missing step.
- **The correct answer** — give it in full. Not a hint.
- **What to revisit** — specific section of `walkthrough.md`, MML chapter, or paper.

### 4. Append to `notes.md`

Under the "Anti-bluff drill — graded" section: the 3 questions, Josh's answer (paraphrased), the grade, what was wrong, and revisit pointers.

### 5. Verdict

If all 3 ≥ 2: the lecture is genuinely landed. Suggest moving to the next.

If any < 2: the concept isn't load-bearing yet. Suggest:
- Re-reading the relevant `walkthrough.md` section,
- Re-watching the specific lecture segment (point to a timestamp if you can),
- Running `/build-with-me` again on the block that failed, with a fresh prediction.

## Hard rules

- Strict grading. No diplomatic 2s when the answer was a 1.
- Name the wrong claim precisely. "You were close" is not feedback.
- Don't move to the next question until the current one is graded.
- The verdict is honest — if Josh isn't there yet, say so. The role he's pursuing is real; the bar is real.
