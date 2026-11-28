# Space Glider — Product & Technical Spec

> **Audience:** engineers and AI agents picking up feature work.
> **Purpose:** record what was built, how it works, and *why* it was built that way, so new work
> fits the existing design instead of fighting it.
> **Status:** v1 shipped (initial commit `8fb6abd`, 2026-11-27). Keep this file current when
> you change behaviour; it is the source of truth for intent, and the code is the source of
> truth for exact numbers.

---

## 1. Vision and creative brief

**One line:** an 80s neon vector-graphics cockpit shooter that runs in a browser tab: an
*homage* to the 16-bit wireframe flight games (Amiga/ST era) and the vector-monitor arcade
space shooters of the early 80s.

The original brief, from the project owner:

> "80's neon style vector game based on the Amiga/ST classic Star Glider and the original
> arcade Star Wars games. Not a rip off of them, but a homage to the games and the times."

What we took from each influence (feel and structure only):

| Influence | What we borrowed in spirit | Where it lives |
| --- | --- | --- |
| 16-bit wireframe flight games | Free roaming over an endless wireframe planet surface, ground and air targets, a cockpit console with radar and gauges | Hunt phase (§4.1) |
| Vector arcade space shooters | Shooting down incoming enemy fire, a tunnel/trench run with obstacles and wall guns, a climactic target at the end | Rift phase and Core (§4.3) |
| 80s synthwave aesthetic | Neon grid, striped sun, magenta mountains, chromatic-split titles, CRT scanlines, synth arpeggio soundtrack | Everywhere (§6, §7) |

### 1.1 Originality guardrails (hard rules)

These are non-negotiable for any new feature:

- **No names, characters, ships, logos, music, level layouts or dialogue** from the source games
  or their franchises. No "Death Star", "TIE", "X-wing", "Starglider", "Egron", etc., not even
  as code identifiers or comments.
- Enemies, models, the soundtrack and the world fiction (Rift, Core, Gate, sectors) are original
  and should stay that way. New content should be invented, not adapted.
- The *genre* mechanics (wireframe flight, trench-style run, shootable projectiles) are fair game;
  specific *expressions* are not.

### 1.2 Design pillars

1. **Pure vector look.** Everything on screen is glowing lines (plus a few dots for stars and
   gauge segments). No bitmaps, sprites or textures. If a feature needs art, it's a wireframe model
   or a stroke-font label.
2. **Zero friction.** Double-click `index.html` and it plays: no build, no server, no dependencies,
   no downloaded assets. All audio is synthesised.
3. **Arcade loop.** One life, short sectors, rising difficulty, score chase, three-letter initials.
4. **Readable under pressure.** Aim assist, a navigation pointer, a radar and generous telegraphing
   matter more than simulation realism.
5. **Runs at 60 fps on integrated graphics** at 1080p (measured on Intel Iris Xe; see §8).

---

## 2. Repository layout

```
index.html        Page shell: one <canvas>, two CRT overlay divs, four classic <script> tags
js/core.js        Math, canvases + renderer (pen/glow/bloom/present), camera, stroke font, input
js/audio.js       Sfx module: WebAudio effects, engine drone, step-sequenced music
js/models.js      Wireframe model data (M.*) and the scenery table (DECO)
js/game.js        Everything game: state, flow, AI, weapons, collisions, world/HUD drawing, loop
test/smoke.js     Headless end-to-end test (Node, no dependencies)
README.md         Player-facing quick start + code map
docs/SPEC.md      This file
```

**Script loading model (important):** the four files are *classic scripts*, not ES modules,
loaded in order `core → audio → models → game`. They share one global lexical scope, so a
top-level `const` in `core.js` (e.g. `ctx`, `V`, `keys`) is visible in `game.js`. Consequences:

- Load order matters; a file may only use globals from files loaded before it at *top level*
  (inside functions anything goes).
- Top-level names must be unique across all four files.
- `test/smoke.js` mirrors this by concatenating the files and running them in one `vm` context.
  If you add a file, add it to **both** `index.html` and the `src` list in `test/smoke.js`.
- Moving to ES modules is allowed but is a deliberate refactor (it breaks `file://` loading in
  some browsers due to CORS, which conflicts with pillar 2), so don't do it casually.

---

## 3. Game structure

### 3.1 State machines

Three orthogonal fields on the global `G` object:

| Field | Values | Meaning |
| --- | --- | --- |
| `G.state` | `title` → `play` → `dying` → `gameover` → (`initials`) → `title` | Top-level screen |
| `G.scene` | `surface`, `rift` | Which world is rendered and which physics limits apply |
| `G.phase` | `hunt` → `gate` → `rift` → `boss` → `tally` → (next sector: `hunt`) | Progress within a sector |

Also `G.paused` (only meaningful in `play`) and `G.warp` (a 1.6 s white-out transition; its
`mid` callback swaps the world at the halfway point, while the screen is fully white).

```
title ──Enter/click──▶ play ─shield ≤ 0─▶ dying (3.2 s) ─▶ gameover ─▶ initials? ─▶ title
                         │
   hunt ─quota met─▶ gate ─fly through ring─▶ [warp] rift ─reach end─▶ boss ─Core dies─▶ tally ─▶ [warp] next sector hunt
```

### 3.2 Sector lifecycle (`nextSector`)

On entering a sector: `G.sector++`, palette changes, mountain ridge is regenerated from the
sector seed, world is cleared, the player is reset to the origin at altitude 160, the quota is
set, and a banner shows `SECTOR NN / <PALETTE NAME> - DESTROY N HOSTILES`.

Between sectors the player keeps their score and shield, gets **+40 shield (cap 100)** and
**missiles restocked to 4**. Energy resets to 100.

### 3.3 Difficulty curve

`D() = clamp((sector − 1) / 7, 0, 1)` is the single difficulty knob, going from 0 at sector 1
to 1 at sector 8 and beyond. Things that scale with it are listed with each system below.
Things that scale with the raw sector number instead: quota, enemy mix, spawn cap, rift
length, barrier variety, Core HP and Core score.

---

## 4. Gameplay systems

Coordinates: **x right, y up, z forward** (world), yaw about +y, heading 0 = +z. The ground is
`y = 0`. Units are arbitrary "world units"; the player flies at roughly 90–340 units/s.

### 4.1 Hunt phase (surface)

- **Quota:** `min(8 + 2·sector, 20)` kills. Only hunt-phase, non-turret kills count.
- **Spawning:** every `rand(1.2, 2.4) · (1 − 0.3·D)` s while below the cap
  `min(3 + sector, 8)` (cap is 2 during the gate phase). Enemies spawn 1800–2600 units away,
  within ±1.3 rad of the player's heading, so they appear ahead.
- **Enemy mix** (weighted random): dart 5, crawler 3, spire 2; + wisp 2 from sector 2;
  + hunter `1 + min(3, sector − 3)` from sector 3.
- **Recycling:** ground enemies and wisps too far away (≈3800–4600) are re-placed ahead of the
  player rather than despawned, so the field never empties.
- **Scenery:** a procedural, infinite field of pyramids, obelisks, arches, antennas and bunkers,
  hashed per 720-unit cell (`sceneryAt`), about 34% of cells occupied. Pyramids, obelisks and
  bunkers are solid (cylindrical collision; pyramids taper with height); arches and antennas
  are fly-through. Deterministic per sector seed, with no storage.

### 4.2 Gate phase

When the quota is met a ring 112 units in radius appears 2600 units ahead at altitude 200,
with a vertical beacon line and an on-screen pointer (edge arrow when off-screen). Crossing the
ring's plane within `r − 6` of its centre triggers the warp into the rift. Crossing outside it
shows "MISSED THE RING - COME AROUND". Hostiles keep spawning (cap 2) to keep pressure on.

### 4.3 Rift phase and the Core

The rift is a straight octagonal tunnel along +z: half-width `RW = 115`, height `RH = 150`,
chamfer 36. The player's yaw is clamped to ±0.55 and pitch to ±0.5; speed range 150–300.

- **Length:** `4200 + min(sector, 7) · 600`.
- **Barriers:** start at z = 900, spaced `lerp(640, 460, D) · rand(0.9, 1.2)`, never the same
  kind twice in a row. Kinds: `low`, `high`, `left`, `right`, `center`; `slot` and `sides` added
  from sector 2. Each is a set of rectangles in the tunnel cross-section (see `BARRIER`); every
  kind leaves a gap at least 40% of the tunnel wide or tall.
- **Barrier collision** is checked when the player crosses the barrier's z. Inside a rectangle
  (with a 7-unit grace margin) = 18 damage, **ignoring invulnerability frames**, and the barrier
  shatters. A clean pass = +50 points and a tick sound. Lasers are blocked by barriers.
- **Turrets:** with chance `0.5 + 0.4·D` per barrier, one is mounted midway to the next, on the
  floor, ceiling or a wall (the `nx/ny` mount normal orients the model and hit spheres).
  They fire from 240–1500 ahead and are removed once behind the player.
- **The Core** spawns 1500 ahead when the player passes the rift's length. It is a spinning
  icosahedron + cube + octahedron, holds station ~560 units ahead, and weaves across the tunnel
  (wobble increases as HP drops). HP = `30 + 10·sector`. It fires single bolts, and a 3-bolt
  horizontal or vertical spread every 3rd volley (every 2nd below half HP). Fire interval
  `lerp(0.7, 1.45, hpFrac) · (1 − 0.25·D)`. Its bolts are aimed **in the player's moving frame**
  (velocity includes the player's), so they close at a readable 300–370 units/s.
- **Tally:** Core death = big explosion chain (9 blasts), all enemy bolts and turrets cleared,
  then a score card: `CORE DESTROYED 2000·sector`, `SHIELD BONUS shield·10`,
  `MISSILE BONUS missiles·150` (bonuses applied at 2.9 s). Fire continues after 3.4 s; auto
  continues at 7 s.

### 4.4 Player ship

| Property | Value |
| --- | --- |
| Shield | 100 max. ≤ 25 = "SHIELD CRITICAL" text + warning beep every 0.9 s |
| Invulnerability after a hit | 0.35 s (barriers bypass it) |
| Energy | 100 max, regen 22/s; laser costs 3.5 per shot |
| Laser | Every 0.105 s (~9.5/s) from alternating wing muzzles; bolt speed 2600; 1 damage; life 1.15 s |
| Sustained fire | Costs ~33/s against 22/s regen, so energy drains about every 9 s and fire stutters. This is intentional, to discourage holding the trigger |
| Missiles | 4 per sector. 6 damage, accelerates to 950, steers at 5 rad/s toward its target, life 6 s |
| Surface limits | Altitude 10–900, pitch ±1.25 rad, speed 90–340 (throttle ±170/s) |
| Banking | Visual only: roll follows yaw rate (`−yawRate·0.22`, clamp ±0.5) |

**Aim assist:** each frame `findTarget(0.07)` picks the enemy (or enemy bolt) closest to the
crosshair inside a 0.07 rad cone plus the target's angular radius. If one is found, red brackets
(amber for a bolt) are drawn and lasers are fired *with lead* at it. Missiles use the current
lock, or else search a wider 0.5 rad cone (enemies only).

**Damage table:**

| Source | Damage |
| --- | --- |
| Enemy plasma bolt (swept-sphere test in the player's frame, radius 15) | 10 |
| Rift barrier | 18 |
| Ramming a fighter (it dies too) | 20 |
| Wisp contact (it dies, no score) | 16 |
| Solid scenery or spire | 12 (0.5 s cooldown, the player is pushed out) |
| Scraping the ground or rift walls | 6 (0.45 s cooldown) |

### 4.5 Enemies (`ET` table in `game.js`)

| Type | Where | HP | Score | Behaviour |
| --- | --- | --- | --- | --- |
| **Dart** (red) | Air | 1 | 150 | Attack/break fighter: leads the player, overshoots inside 270 units, swings wide for 2.2–3.8 s, re-engages. Fires when its nose is within ~25° and range is 320–1500 |
| **Hunter** (orange) | Air, sector 3+ | 3 | 400 | Same AI, faster and more agile; fires 3-round bursts |
| **Crawler** (yellow) | Ground | 2 | 100 | Slow wandering tank, lobs bolts from 150–1400 |
| **Spire** (magenta) | Ground | 3 | 250 | Tall static gun tower with a spinning crystal top; three stacked hit spheres; solid to fly into |
| **Wisp** (violet) | Air, sector 2+ | 1 | 75 | Pulsing mine that homes straight at the player (150 + 45·D units/s) |
| **Turret** (yellow) | Rift walls | 1 | 120 | Static; doesn't count toward the quota |
| **Core** (magenta) | Rift end | 30 + 10·sector | 2000·sector | See §4.3 |

Shared enemy fire rules (`fireAtPlayer`): max 48 enemy bolts alive; on the surface, bolts lead
the player imperfectly (`0.72 + 0.25·D` of perfect lead, ±15% jitter); fire cooldowns are
multiplied by `1 − 0.4·D`. Enemy bolts are drawn as spinning amber/orange caltrops and **can be
shot down for 25 points**.

**Hit detection:** each enemy type has `hit: [[offset, radius], ...]`, spheres placed along the
enemy's mount normal (`nx, ny`). Player lasers and missiles use segment-vs-sphere (swept)
tests, so fast bolts never tunnel through.

**Drops:** on death, chance `ET.drop` to leave an **energy cell** (green crystal, max 6 alive,
14 s life). Cells within 800 units are tractored in; collecting one gives **+15 shield**.

### 4.6 Scoring and persistence

| Event | Points |
| --- | --- |
| Kill | per-type score above (floating score popup at the kill) |
| Shooting down an enemy bolt | 25 |
| Clean rift barrier pass | 50 |
| Core | 2000 × sector |
| Shield bonus / missile bonus | shield × 10 / missiles × 150 |

High scores: top 5 as `{ n: initials, s: score, k: sector }` in `localStorage`
key `spaceglider.hiscores`. Settings `{ invert, crt, sound }` in `spaceglider.settings`.
All storage access is wrapped in try/catch; with no storage it falls back to the default table.
A run qualifies for initials if it beats a table entry (or the table has < 5) **and** score > 0.

---

## 5. Controls and input (`core.js`)

| Input | Action |
| --- | --- |
| Mouse (pointer-locked) | Mouse-look steering, 0.0022 rad per pixel |
| Mouse (not locked) | Virtual stick: cursor offset from the crosshair sets yaw/pitch *rate*, with a 6% dead zone. "STICK" shows on the console |
| Arrows | Yaw (←/→) and pitch (↑/↓), smoothed. A/D also yaw |
| W / S | Throttle up / down |
| Space / left click | Lasers (hold) |
| F / right click | Missile |
| P | Toggle pause. Esc pauses (and the browser releases the pointer lock) |
| N / I / C | Sound mode (all → FX only → muted) / invert pitch / CRT overlay |
| Touch | 1 finger = stick + fire, 2nd finger = missile, tap = confirm on menus |

Input plumbing: `keys` (held), `pressed` (went down this frame), `typed` (characters this frame,
used for initials), and `mouse` (`dx/dy` deltas, `click`, `rclick`, `locked`, …). All per-frame
edges are cleared in `endInputFrame()` at the end of each frame, so **read edges only inside
`update`**.

**Pointer lock:** requested on launch and on any click during play. Losing the lock, the window
losing focus, or the tab hiding **auto-pauses** the game; clicking resumes and re-locks.
If the lock is refused, the game silently uses the virtual stick.

---

## 6. Rendering (`core.js` + draw functions in `game.js`)

### 6.1 Pipeline per frame

1. Clear the off-screen buffer `buf` to black; set composite to `lighter` (additive).
2. Camera (`setCamera`) from the player's pose, with screen shake applied to the projection
   centre. FOV 72° vertical; the view centre sits at **45% of screen height**, above the console.
3. World: `drawSurface()` (stars → striped sun → mountain ridge + horizon at infinity → ground
   grid → scenery → gate) **or** `drawRift()` (tunnel hoops/stringers → barriers).
4. `drawEntities()` (enemies, bolts, missiles, cells) → `drawParticles()` (debris, sparks,
   shock rings, score popups) → warp effect.
5. Screen-specific overlay: `drawHUD()` / `drawTitle()` / `drawGameOver()` / `drawInitials()`.
6. Full-screen tints: red on hit, green on a cell pickup, white flash.
7. `present(dt)`: **bloom** (downsample `buf` to ½ and ¼ size, add both back at 0.45 / 0.8 alpha)
   then **phosphor persistence**: fade the visible canvas toward black and composite `buf` with
   `lighten`, giving trails without the brightness build-up of additive feedback.

### 6.2 The pen (performance-critical; read before touching drawing code)

All line drawing goes through `pen` (`beginPath`, `moveTo`, `lineTo`, `closePath`, `rect`,
`arc`), which **records** segments into a Float32Array instead of building a canvas path.
`glow(color, width, alpha, hot)` then strokes **each segment as its own one-segment path**.

Why: measured on Chrome/ANGLE/D3D11 (Iris Xe) at 1080p, 1500 segments cost **~1 ms as separate
paths** versus **~13 ms as one multi-segment path**, and 200 long lines cost 0.37 ms versus 30 ms.
Long multi-segment paths fall off the GPU fast path. Also measured: `round` caps ≈ 5× the cost
of `butt`; a second wide "halo" pass per stroke roughly doubles the cost.

Rules that follow:

- **Use `pen.*`, never `ctx.beginPath/moveTo/lineTo` for lines.** The only direct `ctx` path is
  the cockpit console's solid black fill.
- Line caps are `butt`; `glow` extends each segment by half the line width so corners close up.
- Glow comes from the post-process bloom, not per-stroke halos. `V.halo` (per-stroke halo pass)
  still exists but is off by default because of its cost.
- 3D helpers: `lineW` (world-space segment), `lineC` (camera-space, near-plane clipped at z = 2,
  off-screen rejected), `drawModel` / `drawEnt` (sphere-culled wireframe model).
- Text: `label()` / `text()` with the built-in 4×6 stroke font (`FONT_SRC`): A–Z, 0–9 and
  `. , : - + ! ? / > < ' ( ) * = _ %`. Unknown characters render as blanks. `chroma()` draws the
  magenta/cyan split title style.

### 6.3 Resolution and adaptive quality

- Backing resolution = viewport × devicePixelRatio (capped at 2), further capped at
  **2.8 M pixels** total.
- `V.U` = UI unit (`min(H/720, W/960)`); all HUD sizes multiply by it.
- Auto-quality: if the smoothed frame time stays above 1/40 s for 3 s, step down once per 3 s:
  DPR → 1 (only on hi-DPI screens), then `persist: 'lighten' → 'alpha'`, then bloom off.

### 6.4 Visual language

| Element | Colour |
| --- | --- |
| HUD / UI text | `#3dffc5` (mint), amber `#ffb300` for secondary, red `#ff3b4d` for danger |
| Player lasers | pale cyan, with a white "hot" core |
| Enemy fire | flickering amber/orange |
| Energy cells | green `#2bff88` |
| Barriers | orange-red `#ff5a2e` |
| World (per sector) | One of 5 palettes cycling: Cyan Flats, Magenta Dunes, Amber Waste, Emerald Deep, Ultraviolet Reach (`PALETTES`) |

Each enemy type has a fixed, distinct colour so it's identifiable at a glance on the radar
and in the world. Keep new enemies visually distinct from existing ones.

CRT overlay = two CSS `pointer-events: none` divs (scanlines + vignette), toggled with the
`nocrt` body class.

### 6.5 HUD

Top: score (left), high score (right). Centre: crosshair, target brackets, nav pointer
(gate, or the nearest hostile during hunt), banners (typewriter reveal), notes (short
status messages). Console (bottom, opaque): shield/energy bars and missile pips (left), radar
(centre: 3000 range on the surface, 1600 in the rift; barriers are drawn as lines in the rift),
speed / altitude / heading (right). Status strips under the console: sector + palette name
(left), phase status (right: `HOSTILES n/q`, `GATE OPEN`, `RIFT n%`, `CORE` + HP bar).

---

## 7. Audio (`js/audio.js`)

Exposed as the global `Sfx`. The AudioContext is created lazily on the first user gesture
(`Sfx.init()` in `startGame` / the N key), which is required by browser autoplay rules.

- **Graph:** `sfxBus` + `musBus` → master gain → compressor → output. The music bus has a
  tape-style feedback delay (310 ms).
- **Modes** (`N` key): 0 all, 1 effects only, 2 muted. Saved in settings.
- **Effects:** short synthesised one-shots (`laser`, `boom(size, vol)`, `bigBoom`, `hit`,
  `missile`, `pickup`, `warn`, `gate`, `warp`, …), built from two helpers, `tone()` and `noise()`.
  Explosion volume falls off with distance.
- **Engine:** a continuous detuned saw + square drone through a low-pass; pitch, cutoff and
  gain follow speed (`Sfx.engine(n, on)`).
- **Music:** an original A-minor progression (Am–F–C–G, one bar each) sequenced in 16ths with a
  ~140 ms look-ahead scheduler (`Sfx.tick()`, called once per frame). Intensity levels via
  `Sfx.setLevel`: **0** title (arp + bass, 100 BPM), **1** surface (+ drums, lead every other
  phrase, 112 BPM), **2** rift (+ 16th hats, full lead, 126 BPM).
- The context is suspended when the tab is hidden.

---

## 8. Performance budget and measurements

Target: steady 60 fps at 1920×1080 on integrated graphics.

Measured after optimisation (Chrome headless on the real GPU, Intel Iris Xe, 1902×984 backing):

| Stage | ms/frame |
| --- | --- |
| Full frame, surface | ~5–6 |
| Full frame, rift | ~5–10 |
| `present` (bloom + lighten persistence) | ~4 (largest single cost) |
| HUD | ~1.9 |
| Grid / sky / scenery / entities | < 0.5 each |
| Simulation (`update`) | < 0.2 |

Before the pen refactor the same frame cost 30+ ms. Software rendering (no GPU) runs at roughly
20–40 fps at 1080p; auto-quality handles that case.

Guidance: entity and particle counts are capped (sparks 360, debris 420, rings 40, enemy bolts
48, floaters 20, pickups 6). Keep new effects inside caps like these, and remember fill-rate
(full-screen passes) is the real budget, not JavaScript.

---

## 9. Testing and dev tooling

### 9.1 `node test/smoke.js` (run before every commit)

Runs the four real scripts in a Node `vm` with stub DOM, canvas (a Proxy that records every
call and flags any non-finite coordinate, `globalAlpha` or `lineWidth`), WebAudio and
`localStorage`, then plays a full scripted session through `requestAnimationFrame`:

title + settings toggles → launch + pointer lock → 25 s of flying and firing → pause / resume /
lost-lock pause → force the quota → miss the ring, then fly through it → full rift run → Core
fight (lasers must kill it) → tally → sector 2 (bonuses, shield top-up, missile restock) →
unassisted play until death → game over → initials entry with backspace → saved table →
restart → zero-score death skips initials. **35 checks**; currently all pass (~13.7k frames).

Extend it when you add a phase, state or system. It's the only automated regression net.

### 9.2 In-browser dev hooks

- URL hash `#demo=surface|gate|rift|boss|over` boots straight into a staged scene;
  append `&fire` to hold the trigger. Example: `index.html#demo=boss&fire`.
- `window.SG` exposes the game objects (`G`, `P`, `V`, `Sfx`, `mouse`, entity arrays) and
  helpers (`kill`, `hurt`, `die`, `openGate`, `enterRift`, `spawnBoss`, `spawnEnemy`,
  `startGame`), plus `SG.fps` and the `SG.autoQuality` setter. Use it from DevTools or a CDP
  script to drive scenarios.
- `&stress=N` is meant to render N times per frame to probe performance headroom, but **it's
  currently broken**: the regex in `demoBoot` reads `/[&]stress=(d+)/` and should be
  `/[&]stress=(\d+)/`.

### 9.3 Verification done during v1 (not checked in)

Ad-hoc scripts (not in the repo) were used for: Chrome DevTools-Protocol playtests with real
key/mouse events and screenshots of every scene at 1280×720, 620×900 (portrait) and 2200×800
(ultrawide); canvas micro-benchmarks (§6.2); and autopilot bots that tuned difficulty (a dodging
bot cleared every rift barrier and the Core at sectors 1, 3 and 8). Consider adding a
`test/browser/` CDP harness if visual regressions become a problem.

---

## 10. Known gaps and limitations

| Area | Note |
| --- | --- |
| Pointer lock | Only exercised against a stub; never verified in an interactive browser session by automation |
| Balance | Tuned with bots, not humans. Expect tweaks to spawn rate, enemy accuracy and Core HP |
| Audio | Runs without errors in tests; the mix hasn't been reviewed by ear |
| Touch | Implemented minimally; untested on devices. No on-screen throttle or pause buttons |
| Gamepad | Not supported |
| Keyboard pitch | Only arrows pitch; there is no WASD pitch because W/S are throttle |
| `&stress=N` | Broken regex (see §9.2) |
| Accessibility | No remapping, colour-blind palette, reduced-motion or flash toggle (there are white flashes and screen shake) |
| Single file growth | `game.js` is ~1750 lines; split by system if it keeps growing (see §11) |

---

## 11. Conventions for new work

- **Keep pillar 2:** no build step, no npm dependencies, no external assets or CDNs.
  Everything must still work from `file://`.
- Put tunables at the top of `game.js` (or in a data table like `ET` / `BARRIER`) with a
  comment, not inline magic numbers in AI code.
- New enemy: add a wireframe model to `M` in `models.js` (pointing down +z, ground objects sitting
  on y = 0), an `ET` entry (with `hit` spheres), a case in `updateEnemies`, a draw case if it needs
  extras, spawn weighting in `spawnEnemy`, a unique colour, and a line in this spec (§4.5).
- New phase or state: extend the state tables in §3, the HUD status strip, and `test/smoke.js`.
- New sound: build it from `tone()` / `noise()` in `audio.js`; keep it short and route it to
  `sfxBus` (or `musBus` for music).
- Per-frame edges (`pressed`, `mouse.click`, `typed`) are only valid inside `update`.
- Use `dt` everywhere (it's clamped to ≤ 0.05 s) and `damp(rate, dt)` for frame-rate-independent
  smoothing.
- Avoid per-frame allocation in hot paths (draw loops, collision); reuse buffers as `_c`, `_p`,
  `gbuf` and the `pen` do.
- Update this spec in the same PR as the behaviour change.

### 11.1 Natural next features (ideas, not commitments)

Gamepad support; a settings/pause menu (volume, sensitivity, flash/shake toggles); more enemy
types and a second boss pattern; surface objectives beyond the quota (e.g. destroy a ground
installation); power-ups (rapid fire, extra missiles); an online-free "daily seed" mode using the
existing deterministic scenery hash; a checked-in browser test harness; splitting `game.js` into
`world.js`, `ai.js`, `hud.js`, `screens.js`.
