---
name: start
description: First steps with the UT2003 AI Toolkit for a newcomer. Check Python, packages and the UT2003 folder, write config.json, draw a first floor plan of a stock map, then suggest prompts to try. Use when someone opens the toolkit for the first time, asks how to begin, or says it does not work yet.
---

# Getting started with the UT2003 AI Toolkit

The person may never have used a coding agent, a terminal or Python. Speak plainly, one step at a time, and say
what each command does before you run it. No jargon without a one-line explanation. Keep every reply short.

## 1. Say what this is

In two or three sentences: this toolkit lets an AI agent draw floor plans of any Unreal Tournament 2003 map (items,
spawns, flags, bomb goals, domination points, bot paths), build new maps from a description, and film bot matches on
them. It needs the person's own UT2003 install. The atlas only reads it; a generated map is written into its `Maps`
folder.

## 2. Check the computer

Run `python tools/start.py` and read its output to the person in plain words.

- `python` not found, or the Microsoft Store opens: Python is missing. Offer `winget install Python.Python.3.12`
  (ask first), then tell them to close and reopen the terminal or the agent so the new PATH applies.
- Missing packages: ask, then run `python -m pip install -r requirements.txt`.
- `[found]`: show the path and ask whether it is their UT2003, then run the `--game` line it printed.
- `[not found]`: ask where UT2003 is installed (the folder with `System`, `Maps` and `Textures`). Never download
  the game for them and never search their whole disk.

Run the check again until every line says `[ok]`.

## 3. First result in a minute

Run `python tools/atlas/map_atlas.py DM-Asbestos --paths` (about 15 seconds, reads only). Show
`output/atlas/DM-Asbestos/DM-Asbestos.png` and explain in one sentence what the colours and lines are (floors by
height, items, spawns, the bots' paths). Offer one map they name themselves next.

## 4. Before anything writes to the game

Map generation and bot films start UnrealEd or the game and write a new map into `Maps`. Before the first such
step, say in one line that a separate copy of UT2003 (or a backup of `Maps` and `System`) keeps their install clean,
and that UnrealEd must be closed during a build.

## 5. Hand over

Offer three or four prompts they can type next, adapted to what worked:

- "/map-atlas Draw BR-Anubis and tell me the shortest ball routes to each goal."
- "/map-gen Build a small two-level deathmatch map in a flooded factory with a shock rifle on a bridge."
- "/bot-film Let eight bots play my new map and cut the best 30 seconds."
- "/map-atlas Draw CTF-Face3 and CTF-Citadel and compare their routes to the flags."

Point them to START-HERE.md for the full list and the README for the details. Finish with one line on what is now
set up and what is still missing.
