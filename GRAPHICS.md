# GRAPHICS.md — changing how Relay Ridge looks

There are no image files to replace. The whole look — terrain, cover objects,
units, lighting, sky, tracers, explosions, heal effects, and HUD — is
generated in code inside `index.html` (Three.js scene + CSS HUD).

## Easiest changes (no scene code)

- **Colours:** unit, enemy, terrain, and objective colours are in the
  `GAME_CONFIG` block near the top of the game script. Change them there
  first.
- **HUD:** fonts, card sizes, and button colours are in the `<style>` block
  at the top of `index.html`.

## Bigger changes

Ask an AI tool (or edit the scene-building code) with a clear direction, for
example:

- "Make it dusk: warm low sun, long shadows, purple-orange sky."
- "Snowy battlefield: white ground, darker cover, breath-fog particles."
- "Cleaner storybook colours and chunkier, cuter units."
- "Night mission with searchlights and glowing tracers."

When changing the look, keep these readability rules:

- Healer, gunner, and grenadier must stay visually distinct (colour +
  silhouette + icon), and enemies must read as a different faction at a
  glance.
- Health bars, selection rings, the capture ring, and grenade blast
  telegraphs must stay visible against the new ground colours.
- Keep shadows and particle counts modest for phone performance.
- Do not introduce external image/font/CDN assets — everything stays inlined
  in `index.html` so GitHub Pages and offline play keep working.

After a graphics change, play a full mission on a phone-sized viewport and
confirm units, cover, and the objective are still easy to tell apart.
