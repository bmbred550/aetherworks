# Changing the graphics in The Aetherworks

The game's look is produced entirely in code inside `index.html` (Three.js
scene, lights, materials, canvas-drawn textures, particles). There are no
image or model files to swap. That makes the graphics very editable — by
hand or by an AI coding tool — as long as phone performance and clue
readability are protected.

## Three ways to change the look

### 1. Ask an AI tool (easiest)

Give the tool this repo (or just `index.html` + `AGENTS.md` + this file) and
describe the mood, not the implementation. Examples:

- "Read AGENTS.md and GRAPHICS.md. Make the factory more painterly and
  wlop-like: softer teal window light, warmer brass, gentle bloom-like glow
  around lamps, more dust motes and light shafts. Do not change puzzle
  logic, controls, or clue readability. Keep it one static file and test at
  phone size."
- "Change the time of day to dusk: deep blue shadows, orange window light,
  lamps becoming the main light source as stages are solved."
- "Make it cleaner and brighter, like a storybook illustration: flatter
  colours, less fog, stronger silhouettes."
- "Add more detail to the machines: rivets, pipes, gauges with moving
  needles, hanging chains, crates and tools — without blocking paths or
  covering any clue, poster or interactable."

Always add: "Do not edit the inlined Three.js library block, keep it a
single static file, and verify movement, posters and the full puzzle chain
still work on a phone-size viewport."

### 2. Small tweaks by hand

Open `index.html` in a text editor and search for these terms in the game
code (after the minified Three.js block). Change one thing at a time and
reload the page:

| Want to change | Search for | Notes |
| --- | --- | --- |
| Overall mood / haze | `fog` | Fog colour and density; denser = dreamier, but clues must stay visible. |
| Sun/window light | `DirectionalLight` | Colour and intensity of the main light. |
| Ambient fill | `HemisphereLight`, `AmbientLight` | Lifts shadows; too much looks flat. |
| Lamp glow | `PointLight` | Warm local lights; each extra light costs phone performance. |
| Brass/copper/wood colours | `color:` in material definitions | Hex colours like `0xb08d57`. Keep teal-vs-brass contrast. |
| Metal shininess | `metalness`, `roughness` | Lower roughness = shinier. |
| Sky through windows | `sky`, gradient/canvas texture code | Dawn/dusk/night palettes live here. |
| Dust and steam | `particle`, `Points`, `steam` | Count, size, opacity; watch frame rate. |
| Poster/sign artwork | canvas texture drawing code | Keep text large; check legibility at phone size and at an angle. |
| Camera feel | `fov` | Higher = wider, more dramatic; too high distorts. |
| Sharpness vs battery | `pixelRatio`, `shadow` | Higher looks crisper, drains battery, may stutter on phones. |

Puzzle text, clues and solutions are separate: search `GAME_CONFIG`.
Changing graphics should never require touching it.

### 3. Bigger changes

- **Painterly effects:** gradient/toon materials, rim lighting, translucent
  light-shaft cones, a soft vignette/colour-grade overlay, and canvas
  textures with visible brush-stroke noise push the look toward wlop-style
  illustration without new assets.
- **More detailed models:** machines and the engineer are built from
  Three.js primitives in code. An AI tool can add detail (rivets, pipes,
  bevels, animated parts) in the scene-building section. Keep collision
  shapes and interactable positions unchanged so puzzles still work.
- **External models/textures (GLTF/PNG):** possible, but then the game is
  no longer one self-contained file. Put assets in an `assets/` folder in
  the repo, reference them with relative paths, and accept that the game
  needs to be served (GitHub Pages is fine) rather than opened from disk.
  Keep total asset size small for phones and compress textures.
- **Post-processing (bloom etc.):** possible with extra Three.js passes,
  but they are the first thing to hurt phone frame rates. Prefer fake glow
  (sprites, emissive materials, light shafts) unless you test on a real
  phone.

## Guardrails

- Clues, posters, diagrams and interact prompts must stay readable on a
  phone, at an angle, and from across the room. No z-fighting: offset
  posters/signs slightly from walls and frames.
- Do not cover paths, valves, lamps, dials or the sky-door with decoration.
- Test on a phone-size viewport after every visual change: joystick +
  drag-look together, frame rate, HUD inside the safe area, and the full
  escape chain still completable.
- Keep it a plain static site: relative paths only, no build step, no
  server or storage APIs.
