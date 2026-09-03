# Map Shine Advanced — Wiki

This wiki holds two things, deliberately kept small and separate from each other. Everything that isn't one of these two — every bug, feature, task, and open question — lives as an issue on [mythica-machina-press](https://github.com/Garsondee/mythica-machina-press/issues), not here. If you're about to add a page and you're not sure it belongs in either category below: it probably doesn't.

## 📖 The Manual — for players and GMs

Plain, non-technical language explaining how to *use* the module — what a feature does, how to turn it on, what the controls mean. No engineering detail, no "why it's built this way."

**A manual page gets written or updated at exactly one moment: when the author confirms a feature is actually working**, live, in Foundry — not when code is written, not when an issue is closed on a guess. This is the same rule as everything else in this project: only the author can confirm something has gone from coded to actually working, and the manual should only ever describe what's real.

- [Roof & Foliage Hover-Fade](Roof-and-Foliage-Hover-Fade) — mouse over a roof or a tree/bush to fade it out of the way.
- [Copy Effect Settings](Copy-Effect-Settings) — one click copies an effect's whole tuned setup to your clipboard as text.
- [Precise Slider Adjustment](Precise-Slider-Adjustment) — drag a slider's handle (or hold Shift) to nudge a value in fine steps instead of typing it by hand.

## 🏗️ Architecture Reference — for maintainers

Genuinely enduring rationale — "why is this built this way" — worth consulting repeatedly rather than completing once. Ask "does this have a finish line?" before adding anything here: if yes, it's an issue, not a wiki page.

## Status

This wiki replaces `docs/holy/` and (eventually) most of `docs/planning/` in this repo. Those directories are being retired — their still-open content is being migrated into GitHub issues first, and only what survives that pass as genuine long-term reference lands in the Architecture Reference section. That migration is in progress as of 2026-09-01.
