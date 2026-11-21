# Changelog: Simple Ice Slide

All notable changes to this package.

---

## [1.0.0]

First release.

### Puzzles

- **The rules:** the piece slides until the board's edge or an Obstacle stops it, or stops on a Normal cell, and wins by
  coming to rest on the goal. The goal can catch the piece as it slides over (the default) or need it to stop there.
- **Boards:** 3 to 32 cells each way, with Obstacles on up to 45% of the board to start with, as a full rectangle or cut
  to a cross, ring, diamond, circle, heart, L, T or U, or to any outline you type in.
- **Gimmicks:** up to 16 ground spots, 8 Hazards, 8 Arrows that carry the piece their way, 8 pickups to take before the
  goal counts, 4 cracked tiles that break into a rock or a hole behind the piece, and 2 portal pairs.
- **Dead ends** on your terms: none (the default), allowed, or at least one. **Long detours**: a start where one wrong turn
  costs a loop of 4 or more slides.
- **Every gimmick matters:** each one is placed where it changes the puzzle most, the walls are climbed again around
  pickups, cracked tiles and portals, and one that changes nothing isn't kept.
- The data names cells by what they do (Obstacle, Hazard, Normal), so the same puzzle can take any look.
- Every gimmick has its own shape as well as its colour, so colour-blind players can tell them apart.

### Solving and rating

- An exact solver over every reachable position, pickups taken and tiles broken included. It gives the **proven par**,
  one best solution, the number of best solutions with a completeness flag, and whether a player **can get stuck**, plus
  how the solution feels: choices, decoys, wrong turns, long detours and risky stops, and side places a game can use for
  optional rewards.
- A search the budget cuts short is marked as not proven, and the generator never accepts one.
- **Difficulty** (1 to 5 stars) from the square root of the par times the places the piece can come to rest, with bands
  measured against 1,500 puzzles played by a simulated player.

### Generation

- `SlideGenerator.Generate`, `GenerateVerified` (keeps trying seeds until a puzzle is proven solvable, inside the par
  window, keeps the dead-end rule, has every gimmick it asked for, and is on its star target) and `GenerateBatch`, each
  with a background-thread `Async` version that can be cancelled. `GenerateVerified` can also report what each board is
  doing and stop at a time limit.
- Deterministic: the same settings and seed always give the same puzzle, and every puzzle stores the seed that made it.
- Every miss is written to the puzzle's notes. Nothing is quietly downgraded.
- 22 presets, each built 5 times in testing with every build getting everything its preset asked for, and **Auto**,
  which fixes settings that fight each other and says what it changed. Every fix comes from a measurement.

### Playing

- `SlideRules`: the play rules your game uses, the same ones the solver counted with. It covers slides (with every cell
  passed, for animating), why a slide can't start, pickups, cracked tiles, portals, falls into Hazards, hints from any
  position (`Hint`), the win check and a data validator.

### Editor

- The **Ice Slide Generator** window: every setting with tooltips, a live warning of what Auto would change, presets, a
  seed you can keep, batches of up to 50 built on a background thread with progress, Cancel and a time limit, Only on
  target, and Save as a puzzle or a pack.
- The **analysis pane**, in the window and in both inspectors: the verdict, a picture of the puzzle with a plain-words
  legend, a slider that steps through the best solution, hover to read a cell, zoom, the slide list with Copy solution,
  Copy seed, the facts and the notes.
- **Export** as PNG or SVG: the colour view, a printable black on white sheet that draws every gimmick by its shape alone,
  or an answer key with the best solution drawn on. A pack exports every puzzle with its answer key in one go.
- **Inspectors** with Verify (solve again and restamp the verdict) and Re-roll (a new puzzle from the same settings),
  including re-rolling every puzzle in a pack that missed its request.

### Demo

- One scene and one component, `SlideDemo`, which builds everything in code with no prefabs, models, textures or audio
  files.
- A welcome screen, then four modes: Classic, Gems, Holes and Tricky Ice. Each has Endless puzzles made to your choice of
  a square or shaped board and difficulty, and a level pack that climbs from 1 star to 5. The demo ships with 44 levels.
- The puck glides along the path the rules give, turns at Arrows, jumps through portals, takes gems and breaks cracked
  tiles as it goes, and sinks into a hole on a fall. Play has undo that slides back, restart, hints, a dead-end warning, a
  solver that can play the rest, a camera you can turn, tilt and zoom, and slides against par with a rating.
- Keyboard, swipe and tap controls that follow the camera, so they stay right however it is turned.
- Sounds and effects made in code, the same in every render pipeline.
- Works in URP, HDRP and the Built-in pipeline. On HDRP a small volume gives it the same look, and a build step keeps the
  demo's shader in builds so it never draws pink.

### Documentation

- Offline HTML documentation (Home, Quick Start, Generating, API Reference, Demos, Troubleshooting and About, plus a
  single-page version), opened from **Window > Living Failure > Simple Ice Slide > Documentation**.
