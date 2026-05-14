# nn-zero-to-hero

An AI-assisted reproduction of Andrej Karpathy's [Neural Networks: Zero to Hero](https://www.youtube.com/playlist?list=PLAqhIrjkxbuWI23v9cThsA9GvCAUhRvKZ) series, with deep conceptual annotation. Built by a clinical-AI practitioner (working through *Mathematics for Machine Learning* in parallel) using Claude Code as a collaborative implementer and Socratic tutor. The goal isn't to type code unassisted — it's to understand each lecture deeply enough to defend every design choice, predict the effect of changes, read papers and roughly know how to instantiate them, and hold a technical conversation about attention, training dynamics, tokenization, and scaling.

## Status

| # | Lecture                             | Status      | Started | Finished | Notes |
|---|-------------------------------------|-------------|---------|----------|-------|
| 1 | micrograd (autograd from scratch)   | Not started |         |          |       |
| 2 | makemore pt 1 — bigrams             | Not started |         |          |       |
| 3 | makemore pt 2 — MLP (Bengio 2003)   | Not started |         |          |       |
| 4 | makemore pt 3 — activations / BN    | Not started |         |          |       |
| 5 | makemore pt 4 — manual backprop     | Not started |         |          |       |
| 6 | makemore pt 5 — WaveNet             | Not started |         |          |       |
| 7 | Let's build GPT from scratch        | Not started |         |          |       |
| 8 | Let's build the GPT tokenizer       | Not started |         |          |       |
| 9 | Let's reproduce GPT-2 (124M)        | Not started |         |          |       |

## How this repo works

Claude Code is configured (via [CLAUDE.md](CLAUDE.md)) as a Socratic tutor *and* collaborative implementer. I drive reasoning, predictions, and architecture decisions; Claude frames trade-offs, asks one Socratic question per block before writing, and produces a line-by-line `walkthrough.md` alongside the code. Three slash-skills in `.claude/skills/` pace the work: `/lecture-start`, `/build-with-me`, `/anti-bluff`. The deliverable per lecture is working code (built together), an annotated walkthrough (my follow-ups captured inline), and a `notes.md` filled with my predictions, the gap between prediction and reality, what clicked, and one connection to clinical AI / Heidi.

## Setup

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

## Layout

Each lecture folder has the same shape: `README.md` (prep + build goal + comprehension goal + interview questions + clinical stub), `src/` (the implementation we build together, faithful to Karpathy's lecture), `walkthrough.md` (section-by-section annotation with my inline questions and answers), `notes.md` (predictions log, what clicked, what's still fuzzy, clinical-AI connection). The `reference/` directory holds external notes, linked papers, and Karpathy's original code for diffing.
