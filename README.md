# Simple Glide

**A one-line, slide-to-fill puzzle generator for Unity.**

One rule: the piece glides until something stops it, and its own line is a wall. Cover every tile to win. You choose the size,
shape, difficulty and extras, and Simple Glide builds the puzzles, solves them, rates them and saves them as assets. A 3D demo
game with 160 levels is included.

*Documentation:* `Window > Living Failure > Simple Glide > Documentation` (it works offline).

## What it does

- **Every board can be won.** The generator plays the winning line first and builds the board around it. The answer is stored
  with the puzzle.
- **One way to win, proven.** With this on, the solver searches the whole puzzle to prove there is exactly one answer.
- **Stars you can trust.** 1 to 5 stars from the exact chance that a sensible player wins an attempt, on one scale for every
  size and every extra.
- **Extras:** numbers to cross in order, arrows that turn you, portals, a start the player has to find, and boards shaped like a
  heart, a ring or whatever you type.
- **Packs without repeats,** turned and mirrored copies included, that can climb from easy to hard.
- **Hints that are right.** Get the next move from any position, or find out that it can't be won any more.
- **Pictures** as PNG or SVG, in colour or to print, with or without the answer.
- Everything on the board has its own shape as well as its colour, so nobody has to tell things apart by colour.

## Quick start

1. Open **Window > Living Failure > Simple Glide > Glide Generator**.
2. Press **Presets**, pick one and press **Generate**.
3. Press **Play** to watch the answer, then **Save this puzzle** or save the whole set as a pack.
4. To play, open `Scenes/SimpleGlideDemo.unity` and press Play.

### From code

```csharp
using SimpleGlide;

var settings = new GlideSettings { Width = 8, Height = 8, Stars = 3, Arrows = 3 };
var made = GlidePacks.Make(settings, 1, "level-1");   // the same seed always makes the same puzzle
if (made.Full) Debug.Log(GlideAudit.Short(made.Puzzles[0]));
```

Play it with the same rules the solver uses:

```csharp
GlidePlay play = GlideRules.NewGame(puzzle);
if (GlideRules.TryMove(puzzle, play, Dirs.East, out string reason))
{
    if (GlideRules.IsSolved(puzzle, play)) Debug.Log("Won!");
}
else Debug.Log(reason);   // why the piece can't go that way

GlideHint hint = GlideRules.Hint(puzzle, play, out int next);   // the next move, or DeadEnd
```

## The demo

One scene and one component, `GlideDemo`, made entirely in code: no prefabs, models, textures or audio files. It has ten first
boards, eight packs of 20 levels and endless puzzles of eight kinds, with undo, hints, a dead-end warning, a goal flag, sound
and effects. Glide with the arrow keys, WASD, a swipe or a tap. Drop your own packs on the component and they are on the menu.

## Requirements

- Unity **6000.6** or newer.
- **URP**, **HDRP** or the **Built-in** pipeline.
- Demo only: the Input System package (Active Input Handling on *Input System Package* or *Both*) and Unity UI. The core needs
  no packages.

## Good to know

- Boards are 2 to 16 tiles a side. Not every size can have every star, and the window tells you which ones yours can.
- Small boards run out of different puzzles. A pack then stops early and says how many it found.
- The demo was tested in Windows builds in all three pipelines. Phones, Mac and WebGL haven't been tested yet.

## Support

**livingfailuregames@gmail.com**. Please add your Unity version and, for a particular puzzle, its seed and settings.

Licensed under the Unity Asset Store EULA. © Living Failure.
