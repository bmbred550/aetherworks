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

