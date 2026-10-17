# Roof & Foliage Hover-Fade

Roofs, upper floors, and painted trees/bushes can fade out of the way when you mouse over them, so you (or your players) can see and click whatever's underneath — a token standing in a roofed building, or hidden behind a tree.

## What it looks like

Hold your mouse still over a roof or a tree/bush for a moment. After a short pause it fades smoothly to reveal what's beneath it — the token you were looking for, the floor, whatever's there. Move the mouse away and it fades back in, just as smoothly. It never happens instantly in either direction — always a soft ease, never a snap.

## Roofs and other overhead tiles

This uses Foundry's own **Occlusion** setting, found in a Tile's own configuration (right-click the tile → Configure Tile → the Occlusion tab). Three of Foundry's four occlusion modes work with hover-fade in this module:

- **Fade** — the tile fades on hover, and also fades automatically the moment a token walks underneath it, with no hovering needed.
- **Radial** — reveals a circle of the roof around a token standing near it, sized by that token's own "occludable radius" setting (a per-token option, separate from the tile's own occlusion setting — if this doesn't seem to do anything, check that setting on the token itself). Also gets hover-fade like the others.
- **Vision** — behaves like Fade for now (hover-fade and token-underneath fade both work). The fuller version of this mode — seeing through a window in the roof from anywhere your token can see, without needing to stand underneath — isn't built yet.

**Surface** mode intentionally does nothing here yet, matching real Foundry: reveal-by-region is a much larger feature that hasn't been built.

A tile with no Occlusion Mode set at all never responds to hover, exactly as you'd expect.

## Trees and bushes

Painted foliage (a `_Tree` or `_Bush` layer on a tile or a floor's background art) fades on hover **automatically** — you don't need to touch that tile's own Occlusion setting at all, and it works even if that setting is left off. Each plant fades independently: hovering one tree doesn't fade a neighboring bush unless your cursor happens to be over both at once, in which case both fade together.

The ground shadow a tree or bush casts is a separate thing and never fades, hovering or not — only the plant itself responds.

## Not yet built

- Actually seeing through a roof based on where a token can see (Vision's full behavior) — currently falls back to acting like Fade.
- Region-based reveal (Surface mode) — the module reads Foundry Regions for darkness, but the Surface reveal itself is not built yet.
- Foliage painted directly as a floor's own background art (rather than a separate `_Tree`/`_Bush` layer) doesn't hover-fade yet.
