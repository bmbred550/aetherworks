# AGENTS.md — guidance for AI coding tools editing The Aetherworks

You are editing a single-file 3D steampunk escape game (`index.html`) that
runs on phones and desktop browsers and is published as a static site
(GitHub Pages). Read this before making changes.

## Hard constraints

- **One static file.** Everything stays in `index.html`. No build step, no
  bundler, no server, no network calls, no localStorage/cookies, no absolute
  paths. It must work opened as a local file and served from GitHub Pages.
- **Do not edit the inlined minified Three.js library block.** Make changes
  only in the commented game code. If you need a Three.js feature, use the
  version already inlined.
- **Phone-first controls must keep working:** floating analog joystick
  (left thumb, tilt = speed) with simultaneous right-side drag-to-look,
  large touch targets, no page scroll/zoom while playing. Desktop keeps
  WASD/arrows, mouse-drag look, `E` interact, `R` camera reset.
- **No timer, no enemies, no fail state.** Wrong puzzle attempts give
  feedback and reset safely. The player can never become permanently stuck.

## Where things live

- Search for `GAME_CONFIG` near the top of the game script: puzzle
  solutions, clue text, two-level hints and objectives. Prefer editing data
  there over logic. It contains spoilers — never surface solutions in the UI
  except through the second-level hints.
- Remaining code is in commented sections: scene/factory, movement/controls,
  interactions, puzzle stages, UI (journal/hints/prompts), synthesised audio.
- `window.AETHERWORKS` exposes puzzle actions for automated playthrough
  checks; keep it working when you change stage logic.

## Puzzle design rules

- Each stage should exercise a different kind of thinking (word riddle,
  logic deduction, arithmetic/pressure relations, spatial alignment,
  observation/counting, inventory item use, environmental reveal). Do not
  add another pure "read a sequence, repeat the sequence" stage.
- Every solution must be fairly deducible from clues present in the game.
  New clues must be readable on a phone (approach/tap inspect panel), be
  recorded in the clue journal, and have two hint levels (nudge, then plain
  direction).
- Verify uniqueness: logic/arithmetic/alignment puzzles must have exactly
  one solution; check this by reasoning or a quick script, not by eye.
- Posters, diagrams and signs: offset them from walls/frames to avoid
  z-fighting, keep proportions undistorted, and check legibility at phone
  size, at an angle, and from across the room.

## Testing checklist (run after every change)

1. Load at phone size (~390×844) and desktop size; no console errors, no
   horizontal overflow, HUD and joystick fully inside the safe viewport.
2. Move with the joystick (including diagonals and release) while dragging
   to look; confirm the player slides around props instead of sticking.
3. Play the full escape chain end-to-end: every clue found and journalled,
   each stage solved, wrong attempts rejected with feedback, hints
   escalating, sky-door opening, terrace ending, linger, play-again reset.
4. Confirm `index.html` still works opened directly from disk (file://)
   and contains no absolute paths or external requests.

## Style

- Luminous painterly steampunk in the spirit of wlop: teal window-light
  against warm brass/copper, glowing dust, steam, hazy sky-city with
  airships. Keep text panels large and legible; beauty must not cost
  readability.
- Keep code commented and descriptively named so the next human or AI can
  find things. Update `README.md` if controls or publishing steps change.
