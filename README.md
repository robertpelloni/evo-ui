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

## Status

Staged Dec 18, 2026 under the no-build-cycles rule: this repo currently
holds the scope, the builder prompt, and the pinned reference set. No
build has been run.
