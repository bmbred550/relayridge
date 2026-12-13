# AGENTS.md — guidance for AI tools editing Relay Ridge

This repository is a single self-contained game. Read this before editing.

## Structure

- `index.html` — the entire game: HTML, CSS, HUD, and JavaScript, with
  Three.js inlined. There is no build step and there are no external assets.
  It must keep working when opened directly from disk and from GitHub Pages,
  on phone and desktop, offline.
- `README.md` — player-facing description and publishing steps.
- `GRAPHICS.md` — how the visuals are generated and how to change them.
- `.nojekyll` — tells GitHub Pages to serve files as-is. Keep it.

## Rules for safe edits

1. **Tune balance in `GAME_CONFIG` first.** Unit HP/damage/range/cost/
   cooldowns, manpower economy, enemy composition, capture thresholds, and
   colours are in one documented `GAME_CONFIG` block near the top of the game
   script. Most gameplay changes should be made there, not scattered through
   the code.
2. **Do not add external dependencies.** No CDN scripts, fonts, images, or
   audio files. Everything must stay inlined in `index.html` so the game runs
   offline and on GitHub Pages with no build.
3. **Keep exactly three deployable player unit types** — healer, gunner,
   grenadier — unless the owner explicitly asks for more. Each must keep a
   distinct role and a manual ability with a cooldown.
4. **Preserve Total War-style pause.** Pausing freezes units, projectiles,
   and timers, but camera movement, selection, and queued orders must keep
   working while paused, executing on resume.
5. **Touch and mouse both matter.** Test deployment (card → tap ground),
   selection, move/attack orders, ability buttons, pause, and camera
   pan/zoom at a phone portrait size as well as desktop. HUD elements must
   not block battlefield taps.
6. **Performance:** cap unit counts, reuse geometries/materials where
   practical, and keep shadows/particles modest so mid-range phones stay
   smooth.
7. **Original content only.** The game is inspired by Company of Heroes /
   Total War mechanics; do not copy their assets, names, maps, text, or UI.

## Verifying a change

Open `index.html` in a browser and check: briefing → deploy each unit type →
select/move/attack → each ability and its cooldown → pause, queue an order,
resume → capture progress and counter-attack waves → win and lose screens →
restart. Check the browser console for errors.
