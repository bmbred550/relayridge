# Relay Ridge — 3D Tactics

A small 3D real-time tactics game inspired by Company of Heroes and Total War.
Deploy three unit types, control them in real time, and capture and hold the
relay ring. You can pause at any moment and still issue orders.

## The three units

- **Healer** — automatically heals nearby allies. Ability: **Healing Pulse**
  (area heal around the healer).
- **Gunner** — steady ranged rifle fire. Ability: **Suppression** (burst that
  slows and weakens enemies).
- **Grenadier** — lobbed area-of-effect grenades, strong against grouped
  enemies and enemies behind cover. Ability: **Cluster Grenade** (tap a
  target area).

Enemies include riflemen holding cover, rushers, and a tougher Heavy.
Counter-attack waves arrive at 35% and 70% capture. Cover halves rifle damage,
so positioning matters.

## How to play

- **Deploy:** tap/click a unit card, then tap/click the ground in the
  deployment zone. Manpower regenerates and kills pay a bounty.
- **Select:** tap/click a unit, drag a box on desktop, or use Select All.
- **Move / attack:** with units selected, tap/click ground to move, or an
  enemy to attack it. Idle units fire on enemies in range.
- **Ability:** select a unit and tap its ability button (or press Q).
- **Pause:** pause button, Space, or P. While paused the battle freezes, but
  you can still move the camera, select units, and queue orders — they execute
  when you resume. Speed controls: 0.5x / 1x / 2x.
- **Camera:** drag to pan, pinch or scroll to zoom, WASD/arrows on desktop.

## Run it

Open `index.html` in any modern browser, on phone or desktop. No build step,
no server, no internet needed — everything (including Three.js) is inlined in
the single file.

## Publish on GitHub Pages

1. Create a new **public** repository on github.com (for example
   `relay-ridge`).
2. Unzip the package and upload the **files inside it** to the repository
   root — `index.html`, `README.md`, `AGENTS.md`, `GRAPHICS.md`, `.nojekyll`.
   Do not upload the zip itself; GitHub will not unzip it.
3. In the repository, go to **Settings → Pages**.
4. Under "Build and deployment", choose **Deploy from a branch**, branch
   `main`, folder `/ (root)`, and save.
5. After a minute or two, GitHub shows your playable link, usually
   `https://<your-username>.github.io/relay-ridge/`.

## Editing

Balance and mission settings live in one documented `GAME_CONFIG` block near
the top of the game script in `index.html` — unit HP, damage, range, cost,
cooldowns, enemy counts, and colours. See `AGENTS.md` for guidance for AI
tools and `GRAPHICS.md` for changing the look.
