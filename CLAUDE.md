# Project: autism-quiz

## Purpose

A single-file (`index.html`) self-reflection quiz with 100 Likert-scale
statements across 10 autism-associated trait domains. Intended for GitHub /
GitHub Pages hosting. Explicitly **not** a diagnostic tool — the disclaimer must
stay prominent on both the intro and results screens.

## Status

- 2026-07-17: Built. 100 questions authored (10 domains × 10, 16 reverse-worded
  items), one-question-at-a-time UI, progress bar, spectrum result bar with
  4 interpretation bands, per-domain breakdown. User waived the full pipeline
  (quick build, no reviews).

## Conventions

- Everything stays in one `index.html` — inline CSS, vanilla JS, no
  dependencies, no external requests, no analytics.
- Scoring: forward items SA=4…SD=0; reverse items flipped. Total 0–400.
- Tone: plain language, non-clinical, non-alarmist. Results framed as
  "traits" and "reflection", never diagnosis.
