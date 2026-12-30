# evo-ui

*Working name — Robert renames on his word.*

An ML-evolution UI design system: user interfaces that evolve. A genetic /
evolutionary engine breeds UI designs — mutating and recombining them,
measuring each generation against real task performance, and selecting
the designs that first-time users actually understand and complete.

## Two genomes, one evolution engine

### Genome 1 — the widget UI set
The component library itself is the evolvable genome: controls, cards,
toggles, forms, navigation elements. Their shapes, labels, affordances,
and defaults are genes — they mutate and recombine, and the fittest
variants become the standard set.

### Genome 2 — program UI layout
Whole application layouts are the second genome: hierarchy, placement,
grouping, what surfaces where — for web apps and program UIs alike. A
layout is an individual; a generation of layouts competes on the same
fitness as the widgets they are built from.

## Fitness — the heart of the design

Fitness is **task completion by a first-time user**, measured in headless,
signed-out walks: can a cold visitor *see* the form, *understand* it, and
*finish the task* — sign up, find the price, reach checkout — and how
long does it take? Walks run across the multi-engine check stack, timed,
with comprehension as part of the measurement, not just clicks.

This comes straight from a hard lesson (Dec 18, 2026): a store whose
signup surface technically worked sat unsold because a motivated,
technical owner could not tell the signup was a form or find the button.
A surface is fit only when a first-time human can parse it.

- **Vanity metrics are explicitly NOT fitness.** Raw clicks, time-on-page,
  and engagement-for-its-own-sake select for noise and manipulation;
  they are excluded from the fitness function.
- **Robert's per-surface rulings are the top-tier selection pressure**,
  above the automated fitness: a design he rules against does not breed,
  whatever its walk times say.
- **Dark-pattern drift is a named failure mode.** Evolution optimizes
  whatever is measured; if manipulation ever scored, the system would
  drift toward it. The fitness function therefore rewards comprehension
  and completion only, never manipulation — and dark patterns are
  selected against by design, not by after-the-fact cleanup.

## Reference set

Pinned git submodules of legitimately open technology only.

- `refs/evolution/` — DEAP (evolutionary algorithms), NEAT-Python
  (neuroevolution / topology evolution)
- `refs/ml/` — PyTorch, scikit-learn (the learning and measurement stack)
- `refs/ui/` — Lit, Preact, Svelte (component models the genomes are
  expressed in)
- `refs/fitness/` — Playwright, Puppeteer (the headless walk harnesses
  fitness is measured with)

### Full census — all included works (Dec 19, 2026 convention; pins read back live Dec 29, 2026)

| Path | Source | Pin |
|---|---|---|
| refs/evolution/deap | https://github.com/DEAP/deap.git | 8a96fd3a75026f7b30e835f595a5199c75634ddf |
| refs/evolution/neat-python | https://github.com/CodeReclaimers/neat-python.git | 7d9acae0a1e5d7ed6199ffbd525dd15c5c87a86f |
| refs/fitness/playwright | https://github.com/microsoft/playwright.git | e9e9edc4517c0c26113861c59b1a0708f7998671 |
| refs/fitness/puppeteer | https://github.com/puppeteer/puppeteer.git | 8b83d9f841d21cbc4ac8ade56b6d83022d63b650 |
| refs/ml/pytorch | https://github.com/pytorch/pytorch.git | 9d0fc4608fe29356e1d64707c6340fb4282ff9f5 |
| refs/ml/scikit-learn | https://github.com/scikit-learn/scikit-learn.git | d9d9277014b11591f1786549be0dbfac04874af5 |
| refs/ui/lit | https://github.com/lit/lit.git | 42d7d267dfecb5aeb5c72207a162b42027f9961a |
| refs/ui/preact | https://github.com/preactjs/preact.git | de320a8d1ddda6a1b67713479366f9d66c236ff9 |
| refs/ui/svelte | https://github.com/sveltejs/svelte.git | 11bdefa22e3a8025c0a5b6a7b5bfe8e9aaa81d50 |

**Not yet staged:** the evolution engine's own code — no in-house code exists yet; staging held references only, per the no-build-cycles rule. **Platform components:** the fitness harness targets headless browsers via the pinned Playwright/Puppeteer references; no other platform component is staged.

## Status

Staged Dec 18, 2026 under the no-build-cycles rule: this repo currently
holds the scope, the builder prompt, and the pinned reference set. No
build has been run.
