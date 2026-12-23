# Repository notes

- This is a browser-only vanilla JS game: open `src/index.html` to run it. There is no package manifest, build step, or configured test/lint runner.
- `src/index.html` loads classic scripts in dependency order: `maze.js` → `game.js` → `render.js` → `main.js`. They share globals (no modules); keep that order when adding dependencies. `main.js` owns keyboard input and the animation loop, `game.js` owns state/rules, and `render.js` draws the canvas.
- `maze.js` defines a 28×31 grid using `#` (wall), `.` (dot), space (walkable), and `-` (ghost-pen door). `createGame()` copies `MAZE` into `game.grid` so eating dots never mutates the original; ghosts can pass the door, Pac-Man cannot. The horizontal wrap is limited to `TUNNEL_ROW` (row 14).
- Canvas dimensions in `src/index.html` are 560×620, matching the 28×31 grid at `TILE = 20` in `render.js`; update both if changing grid or tile size.

## Spec Driven Development

- For new features, use `/spec` (`.agents/skills/spec/SKILL.md`) to define the work before coding. Specs live in `specs/` as drafts until the user reviews and approves them.
- Use `/spec-impl` (`.agents/skills/spec-impl/SKILL.md`) only for an approved spec; implement its plan one step at a time and pause for diff review after each step.
- `specs/.spec-config.yml` controls branch creation (`AutoCreateBranch`, default `true`) and per-step commits (`AutoCommitSteps`, default `false`). Follow the skills for the full workflow.
