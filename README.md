# The Aetherworks

A small 3D steampunk escape game for phone and desktop web. You wake locked
inside a luminous brass-and-teal factory in an imaginary sky-city and must
read your way out: find journal pages, posters, diagrams and etchings, work
the factory's mechanisms, solve riddles of several different kinds, and open
the sky-door onto the dawn terrace.

Inspired by the quiet, observation-led exploration of *Myst* (1993) and by
the soft, luminous painterly style of the artist wlop. This is an original
fan-made tribute; it is not affiliated with Cyan, *Myst*, or wlop.

## Play

- **Phone:** left thumb on the floating analog joystick to move (tilt further
  to move faster), drag on the right side of the screen to look around.
  Tap the interact prompt when it appears near a clue or mechanism.
- **Desktop:** `WASD` / arrow keys to move, drag with the mouse to look,
  `E` to interact, `R` to reset the camera.
- **✎ Clue journal** records every clue you find so you can re-read it.
- **? Hints** gives two levels of help per stage: a gentle nudge first, then
  plainer directions.
- There is no timer and there are no enemies. Wrong attempts give feedback
  and reset safely, so you cannot lock yourself out of finishing.

## Run it locally

No build step, no server, no dependencies to install. Either:

- open `index.html` directly in a browser, or
- serve the folder, e.g. `python3 -m http.server 8000`, then visit
  `http://localhost:8000`.

Everything the game needs (including the Three.js library) is inlined in the
single `index.html` file, so it also works offline after download.

## Publish on GitHub Pages

1. Create a new repository on GitHub (for example `aetherworks`).
2. Upload the contents of this package to the repository root:
   `index.html`, `README.md`, `AGENTS.md`, `GRAPHICS.md`, and `.nojekyll`.
   Keep `index.html` at the root — do not rename it.
3. In the repository, go to **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select
   the `main` branch and the `/ (root)` folder, then save.
5. After a minute or two, GitHub shows your public URL, typically
   `https://<your-username>.github.io/aetherworks/`.
   It runs on phones and desktop browsers from that link.

To update the published game later, edit `index.html`, commit, and push —
GitHub Pages redeploys automatically.

## Edit it (including with other AI tools)

The whole game lives in `index.html`, deliberately structured so a human or
an AI coding tool (Claude Code, Codex, Cursor, Copilot, etc.) can work on it:

- Search for **`GAME_CONFIG`** near the top of the game script. Puzzle
  solutions, clue text, hint text and objectives live there, documented with
  comments. Most riddle, wording and difficulty changes belong in that
  section only. (Spoiler warning: the config contains the solutions.)
- The rest of the script is divided into clearly commented sections
  (scene/factory building, movement and controls, interactions, puzzle
  stages, UI/journal/hints, audio). Descriptive names are used throughout.
- The minified Three.js library is inlined in the file. **Do not edit that
  block**; ask your AI tool to leave it untouched and to make changes only
  in the game code after it. `AGENTS.md` in this package gives AI tools the
  same instructions plus a testing checklist — keep it in the repo.
- Keep it a plain static site: relative paths only, no build step, no
  server calls, no storage APIs. That is what lets it run from GitHub Pages,
  from a local file, and on phones.
- After any edit, test the full escape chain on both a narrow (phone-size)
  viewport and desktop: movement joystick + drag-look together, every clue
  readable and logged in the journal, wrong answers rejected with feedback,
  hints escalating, door opening, terrace ending, and play-again reset.

To change how the game looks — colours, lighting, time of day, painterly
effects, machine detail — see `GRAPHICS.md`, which explains the three ways
to do it (ask an AI tool, tweak values by hand, or make bigger changes) and
what to search for in the code.

Example prompts for an AI tool:

- "Read AGENTS.md, then add a new riddle stage between the pressure puzzle
  and the mirror puzzle. Put its text and solution in GAME_CONFIG, add its
  clues to the journal, and give it two hint levels."
- "Make the factory moodier at the start and brighter as each stage is
  solved, without changing any puzzle logic."
- "Add a second room beyond the terrace with its own clue chain, reusing the
  existing movement, journal and hint systems."

## Notes

- Best experienced with sound on; audio is synthesised in the browser, so
  there are no audio files to host.
- If a phone struggles, the game lowers rendering quality automatically on
  weaker/software renderers.
- Choose your own licence before publishing if you want others to reuse the
  code; without one, default copyright applies. The inlined Three.js library
  is MIT-licensed by its authors.
