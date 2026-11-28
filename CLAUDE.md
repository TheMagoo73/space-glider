# Space Glider — agent notes

Read `docs/SPEC.md` before making changes. It covers the creative brief, game systems, the
rendering pipeline, the measured performance rules, and the conventions for new work.

Essentials:

- **Homage, not a copy.** Never use names, characters, ships, music or layouts from the games
  that inspired this (see SPEC §1.1).
- **No build step, no dependencies, no external assets.** It must keep running from `file://`.
- The four `js/` files are classic scripts sharing one global scope, loaded in order
  `core → audio → models → game`. If you add a file, add it to `index.html` and `test/smoke.js`.
- Draw lines with `pen.*` + `glow()`, never `ctx.beginPath/moveTo/lineTo` (SPEC §6.2: it's
  10–80× faster on the GPU).
- Run `node test/smoke.js` before committing, and extend it when you add a phase, state or system.
- Update `docs/SPEC.md` in the same change as any behaviour change.
