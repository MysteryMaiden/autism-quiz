# Spectrum Self-Reflection Quiz

A single-file, dependency-free web quiz: 100 statements rated on a 5-point scale
(Strongly Agree → Strongly Disagree), scored across 10 trait domains, with a
results screen that places you on a visual spectrum band and breaks down your
score per domain.

> **Not a diagnostic tool.** This is a self-reflection questionnaire inspired by
> the style of autism screening instruments. It cannot diagnose autism — only a
> qualified clinician can. If your results resonate with you, consider it a
> starting point for a conversation with a professional.

## Usage

Open `index.html` in any browser. No build step, no dependencies, no data leaves
your machine — everything runs locally in the page.

To host it, enable GitHub Pages on this repo (Settings → Pages → deploy from
branch) and it will serve as-is.

## How scoring works

- Forward items: Strongly Agree = 4 … Strongly Disagree = 0
- Reverse-worded items (16 of them) are flipped so agreement doesn't always
  point the same direction
- Total range: 0–400, shown as a marker on a spectrum bar plus interpretation
  band and a per-domain breakdown (10 domains × 10 questions)
