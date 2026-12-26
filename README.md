# Simple Ice Slide

**Ice puzzles for Unity that are generated, solved exactly and rated.**

Simple Ice Slide builds a sliding ice puzzle from your settings, then proves it can be solved and works out its **par**, the
fewest slides it takes. The piece slides the way the player picks and keeps going until something stops it, so the
puzzle is finding the walls, edges and patches of ground you can stop against on the way to the goal. It can add Hazards,
Arrows, pickups, cracked tiles and portals, on square boards or shaped ones. Every puzzle is rated 1 to 5 stars and can be
saved as a ScriptableObject, exported as a PNG or SVG picture, or played in the included 3D demo.

*Documentation:* `Window > Living Failure > Simple Ice Slide > Documentation` (offline HTML, in `Documentation/`).

---

## The rules

The piece slides north, east, south or west until the next cell is the board's edge or an **Obstacle**, and rests in front
of it. A **Normal** cell (a patch of ground) stops it on the cell itself. It wins by coming to rest on the goal: by
default the goal catches the piece as it slides over, or you can make players stop on it against something. A slide that
ends in a **Hazard** loses the attempt, and what that means is up to your game.

The data names cells by what they do, never by what they are, so the same puzzle can be ice, a sliding block in a dungeon
or a hockey puck. Boards go from 3 to 32 cells each way, as a full rectangle, a cross, ring, diamond, circle, heart, L, T
or U, or any outline you type in. Every gimmick has a shape as well as its colour, in the pictures and in the demo, so
colour-blind players can tell them apart.

| Gimmick | What it does |
|---|---|
| **Ground spots** | single cells of plain ground the piece stops on (up to 16). |
| **Hazards** | slide into one and the attempt is lost (up to 8). |
| **Arrows** | carry the piece one cell their way when it enters them, turning or pushing the slide (up to 8). |
| **Pickups** | must all be taken, by sliding over or stopping on them, before the goal counts (up to 8). |
| **Cracked tiles** | hold once and break as the piece leaves them, into a wall or a hole (up to 4). |
| **Portals** | a slide into one end comes out of the other, still sliding the same way (up to 2 pairs). |

---

## What makes it "verified"

- **The par is real.** The solver searches every position a puzzle can reach, so a 30-slide puzzle really takes 30
  slides. A search cut short is marked as not proven, and the generator never accepts one.
- **Getting stuck is measured.** On ice a slide can't always be taken back. Every puzzle reports whether the piece can
  reach a place it can never win from, and by default you only get puzzles where it can't.
- **Every gimmick matters.** Each one is placed where it changes the puzzle most. A pickup, cracked tile or portal pair
  that the best solution could do without isn't left on the board.
- **Stars from measurement.** The 1 to 5 star rating is the square root of the par times the places the piece can come to
  rest, measured against 1,500 puzzles played by a simulated player. Ask for a star count and the generator keeps trying
  until it gets it.
- **Misses are reported.** When a star count, a par window or a gimmick that doesn't fit can't be met, the puzzle's notes
  say what happened and what you got instead.

---

## Quick start

1. Open **Window > Living Failure > Simple Ice Slide > Ice Slide Generator**.
2. Press **Presets**, pick one (for example *Gimmicks/Pickups*) and press **Generate**. Puzzles are built and solved on a
   background thread, with a progress bar, Cancel and a time limit.
3. Read the analysis pane: the par, the stars, a picture of the puzzle, a plain-words list of what is on it, and a slider
   that steps through the best solution.
4. **Save** the selected puzzle as an asset, or the whole set as a pack, and **Export** PNG or SVG pictures.
5. Open `Scenes/SimpleIceSlideDemo.unity` and press Play.

### From code

```csharp
using SimpleIceSlide;

var settings = new SlideSettings
{
    Width = 6, Height = 6,
    Pickups = 2,                 // two pickups to take before the goal counts
    TargetDifficulty = 3,        // keep trying seeds until it rates 3 stars
};
SlideData puzzle = SlideGenerator.GenerateVerified(settings);
Debug.Log($"Par {puzzle.Par} slides, {puzzle.Difficulty} stars, solvable: {puzzle.Solvable}");
```

Run your own game on it with the same rules the solver used, so your game always agrees with the par:

```csharp
SlidePlay play = SlideRules.NewGame(puzzle);
if (SlideRules.TryMove(puzzle, play, 1, out string reason))   // 0 north, 1 east, 2 south, 3 west
{
    if (play.Lost) Debug.Log("Into a Hazard!");
    else if (SlideRules.IsSolved(puzzle, play)) Debug.Log("Solved!");
}
else Debug.Log(reason);                                        // why not: the edge or an Obstacle right next to the piece

if (SlideRules.Hint(puzzle, play, out int dir))
    Debug.Log($"A best slide from here: {dir}. {SlideRules.PickupsLeft(puzzle, play)} pickups left.");
```

`SlideGenerator` also has `Generate`, `GenerateBatch` and an `Async` version of each, which run on a background thread
and can be cancelled. Another overload of `TryMove` lists every cell a slide passes through, for animating it.

---

## The demo

One scene and one component, `SlideDemo`, which builds everything in code: no prefabs, models, textures or audio files.
It opens on a welcome screen, then four modes:

| Mode | What you play |
|---|---|
| **Classic** | Plain ice and trees, sometimes with ground spots or a goal you must stop on. |
| **Gems** | Take every gem, then reach the goal. |
| **Holes** | Holes that swallow the penguin, and cracked tiles that turn into holes behind it. |
| **Tricky Ice** | Arrows, cracked tiles that turn into ice blocks, and portals. |

Each mode has **Endless** puzzles made to your choice of a square or shaped board and difficulty, and a **Level Pack**
that climbs from 1 star to 5. The demo ships with 44 levels. Play has undo that slides the penguin back, restart, hints, a
dead-end warning, a solver that can play the rest for you, a camera you can turn, tilt and zoom, slides against par, and
sounds and effects made in code.

Controls: arrow keys, WASD, a swipe or a tap beside the penguin to slide. U undo, R restart, H hint, F solve, [ ] turn,
Home / End tilt, wheel zoom, V reset the view, M mute, Esc for the menu.

---

## Layout

```
SimpleIceSlide/
├─ Runtime/
│  ├─ Api/               SlideGenerator, SlidePresets (and Auto), SlideAudit
│  ├─ Data/              SlideSettings, SlideData
│  ├─ Generation/        the builder, board shapes, Rng
│  ├─ Solving/           solver and star rating
│  ├─ Rules/             SlideRules and SlidePlay: the play rules
│  ├─ Presentation/      SlideExport (PNG and SVG), SlideSketch
│  ├─ ScriptableObjects/ puzzle asset, pack, IPuzzleProvider
│  └─ Demo/              3D board, game, HUD, hub, sounds, effects, HDRP look
├─ Editor/               Ice Slide Generator window, analysis pane, inspectors, documentation menu, build look keeper
├─ Documentation/        offline HTML docs
├─ Generated/            the demo's four level packs
└─ Scenes/               the demo scene
```

Three assemblies: `SimpleIceSlide` (the core, with no package dependencies), `SimpleIceSlide.Demo` (Input System and
Unity UI, plus HDRP when it is installed) and `SimpleIceSlide.Editor`.

---

## Requirements

- Unity **6000.6** or newer.
- **URP** (recommended), **HDRP** and the **Built-in** pipeline. The demo uses the active pipeline's default lit shader
  and keeps it in builds, and on HDRP it adds a small volume so it looks the same.
- Demo only: the Input System package (set Active Input Handling to *Input System Package* or *Both*) and Unity UI.

## Limits, honestly

- Stars follow the board's size: 5 x 5 gives 1 to 2 stars, 8 x 8 about 3, 10 x 10 about 4, and 14 x 14 and up 5. A star
  target far from the size comes back as the closest puzzle, with a note.
- Each pickup and cracked tile can double the positions the solver searches. Measured on a desktop PC, every preset
  builds in under a second (most in 3 to 100 ms), but many pickups with cracked tiles on a big board can take 10 to 40
  seconds a board, so the window has a time limit (60 s by default) and keeps the closest board.
- A cracked tile that breaks into a hole barely lengthens a puzzle and only fits where a player can get stuck, so it
  needs dead ends allowed, and only one fits reliably. **Auto** sets both and says so.

## Support

**livingfailuregames@gmail.com**. Please include your Unity version and, for anything about a particular puzzle, its seed
and settings, since a seed rebuilds the puzzle exactly.

Licensed under the Unity Asset Store EULA. © Living Failure.
