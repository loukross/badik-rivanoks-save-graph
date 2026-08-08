# Being a DIK — u/rivanoks' playthroughs as a save graph

A [Ren'Py Save Graph](https://github.com/loukross/renpy-save-graph) **library**: a Git
repository holding a set of *Being a DIK* playthroughs as one branching tree of save
points, rather than a folder of files per playthrough.

Every branch is a playthrough, every commit a save point, and each one carries the
decoded game state, the in-game screenshot, and a label describing where it sits in
the story. The app renders that as an interactive flowchart you can jump around in.

The saves themselves are **u/rivanoks'** work, collected in their public spreadsheet of
*Being a DIK* routes. This repository only reorganises them; all credit for the
playthroughs belongs to them.

## ⚠️ Before you load any of this

Ren'Py [executes code contained in a save file when it loads one](https://www.renpy.org/doc/html/security.html).
That is true of every `.save` anywhere, not just these. Load them only if you accept
that risk, and prefer a game install you do not mind rebuilding.

## Using it

1. Install [Ren'Py Save Graph](https://github.com/loukross/renpy-save-graph).
2. Clone this repository: `git clone <this repo> badik-rivanoks`
3. In the app's **Game Spaces** screen, click **Import…** and point it at that folder.

The import asks for one folder per save location, because these playthroughs span two
installs:

| Save location | Install | Covers |
|---|---|---|
| 0 | Being a DIK **v0.8.3** | Episodes 1–8 (Seasons 1 and 2) |
| 1 | Being a DIK **v0.11.1** | Episodes 9–11 (Season 3) |

Give it each install's `game/saves/` folder in that order. The library records which
install every save point came from, so restoring one always writes it to the right
place.

It will warn you before overwriting a save file you already have in those folders.

## What's in here

- **A branch per playthrough**, all forked from a shared Episode 1 root, with roughly
  one save point per episode along each.
- **Notes** on each playthrough's final save point, describing what that route was
  going for ("Maximized RP and interactions with Sage", and so on).
- `refs/notes/commits` and `refs/notes/meta` hold those notes and the per-save-point
  metadata. `git clone` does **not** fetch notes by default — the app's import does it
  for you, but if you are poking around by hand you will want:
  `git fetch origin 'refs/notes/*:refs/notes/*'`

The `_root` and `_meta` branches are the app's bookkeeping, not playthroughs.
