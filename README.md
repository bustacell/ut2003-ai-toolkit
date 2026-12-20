# UT2003 AI Toolkit

> **New here? Read [START-HERE.md](START-HERE.md)**: from zero to your first UT2003 floor plan in about 15 minutes,
> no coding needed.
>
> **Download:** the [latest release](../../releases/latest) has the whole toolkit as one ZIP (a new one is published
> with every update), or clone the repository.
>
> **Status: early public preview.** The UT2003 sister of the UT99 and UT2004 AI Toolkits, built with an AI coding
> agent (Claude Code). Expect rough edges.
>
> **No game content is included.** You need your own copy of Unreal Tournament 2003. Maps, static meshes and
> textures are read from *your* install at run time and never redistributed. Unreal Tournament 2003 is © Epic Games,
> Inc. This is an unofficial fan project, not affiliated with or endorsed by Epic Games. See [NOTICE.md](NOTICE.md).
>
> **Your install stays untouched** by the map atlas (it only reads). The map generator writes new maps into your
> `Maps` folder: use a separate copy of UT2003 if you want to keep yours clean.

Tools for Unreal Tournament 2003, built the same way as the UT99 and UT2004 AI Toolkits but kept apart from them
(different engine generation, different file formats). Three modules:

- **Map atlas**: top-down floor plans (PNG + SVG) and website data for every `.ut2` map, read straight from the
  binary packages. All 53 playable stock and Bonus Pack maps draw.
- **Map generation**: maps written as Python programs, built into playable `.ut2` files through UnrealEd:
  a small example arena, deathmatch maps generated from a seed, or the scene of a photo.
- **Bot film**: a director mutator follows the bots and cuts to the fights; the recorder films the game window and
  a picker cuts the best moments into a reel.

Made for Claude Code: the skills `/start`, `/map-atlas`, `/map-gen` and `/bot-film` (`.claude/skills/`) walk an agent through them.
Also works with **Codex** ([AGENTS.md](AGENTS.md), skills in `.agents/skills/`): type `$start`.

**New to coding agents?** Follow [START-HERE.md](START-HERE.md): install Claude Code, open this folder
and type `/start`. The agent checks your setup and draws your first floor plan with you. `python tools/start.py`
runs the same check without an agent.

## Map atlas

```powershell
python -m pip install -r requirements.txt
python tools\start.py --game C:\Games\UT2003   # writes ut2003Root into config.json
python tools\atlas\atlas_read.py DM-Asbestos output\atlas\DM-Asbestos\DM-Asbestos.atlas.json
python tools\atlas\atlas_draw.py output\atlas\DM-Asbestos\DM-Asbestos.atlas.json output\atlas\DM-Asbestos --paths
python tools\atlas\map_atlas.py --all                 # every playable map of the install (about 10 minutes)
python tools\atlas\site_export.py output\atlas output\site\map-atlas-ut2003   # website data
```

The JSON has the same layout as the UT99 atlas (`map, bounds, levels, floors, walls, things, movers, nav`) plus
`game`, `info` (title, author, players from LevelInfo), `stats` and `notes`, so the UT99 drawing code and website
work on it.

## What is read

| Part | Source in the `.ut2` |
|---|---|
| Floors, walls | Level BSP (`Model`), every blocking `StaticMeshActor` (mesh from the map or `StaticMeshes\*.usx`), `TerrainInfo` heightmaps (G16 texture + quad visibility bitmap). Lava surfaces are not floors. |
| Items | `xWeaponBase` (weapon in `WeaponType`), health/shield chargers, mini health, ammo pickups, damage amp, adrenaline |
| Game modes | CTF flag bases; Bombing Run ball spawn and goals (`xBombSpawn`, `xBombDelivery`); Double Domination points (`xDomPointA/B`) |
| Spawns, teleporters, jump pads | `PlayerStart`, `Teleporter`, `UTJumpPad` (`JumpVelocity`) |
| Lifts | `Mover` with a static mesh: outline from the mesh at `BasePos`, travel from `KeyPos`. Sky rings that are movers are left out. |
| Bot paths | every `ReachSpec` object (`Start`, `End`, `Distance`, `reachFlags`, `bPruned`) |

The binary layouts (BSP nodes and surfaces, static mesh streams, texture mips) are documented in
`tools\atlas\ue2geo.py`. UT2003 packages (version 120/121) differ from UT2004's (128) only in the BSP node record.

## Floor filter

Static meshes include ceiling beams, lamps and pipes whose tops point up. A mesh or terrain face counts as floor only
when a navigation point or item lies near it, from just below it to a jump above it (`standable` in
`atlas_read.py`); then floor islands without anything on them are dropped (`levels.playable_floors`).

## Website data

`site_export.py` writes the same layout as the UT99 Map Atlas website: `data/catalog.json` (one entry per map with
stats, weapon list, thumbnail outline), `data/maps/<id>.json` (levels with outlines, merged floor polygons, things,
lifts, bot paths) and `svg/<id>/*.svg`.

## Map generation

```powershell
python tools\mapgen\arena.py output\mapgen\DM-AIFoundry.t3d
.\tools\mapgen\Build-Map.ps1 -T3D output\mapgen\DM-AIFoundry.t3d -Map DM-AIFoundry
python tools\atlas\map_atlas.py DM-AIFoundry --paths     # check the result as a floor plan
```

`t3d.py` writes convex CSG brushes with world-aligned textures, lights and actors. UT2003's `ucc` cannot build maps,
so `Build-Map.ps1` starts UnrealEd, sends `EXEC <command file>` to the command bar at the bottom of its window with
window messages (no mouse or keyboard), waits for the saved map and closes the editor. The command file imports
the `.t3d` and runs CSG, BSP, `PATHS DEFINE` and lighting. UnrealEd must be closed before a build.

Beyond the example arena:
- **Forge** makes a whole deathmatch map from a seed: rooms on several heights joined by corridors, stock static
  meshes, lights, items and bot paths. `.\tools\mapgen\Forge-Map.ps1 -Map DM-Forge-One -Seed 7` generates, builds, checks
  and photographs it.
- **Photo to map** (`photo_scene.py`) rebuilds the scene of one photo, so an in-game shot from the same spot matches it.
- Capture the flag: `flag_base()` and `start(team=...)` in `t3d.py` (tested in UT2004, not yet in UT2003).
  The `/map-gen` skill has the steps and traps of all of these.

## Bot film

```powershell
.\tools\mapgen\Build-ForgeCam.ps1                         # once: compiles the director mutator (game closed)
.\tools\mapgen\Film-Map.ps1 -Map DM-Asbestos -Seconds 180 -Bots 6 -Skill 6
python tools\mapgen\film_pick.py reel.mp4 take1.mp4 take2.mp4 --seconds 60
```

UT2003 holds a match until a human player is ready, which a spectator never is: the director starts the match and
adds the bots itself. See the `/bot-film` skill for camera types and traps.

## Windows Smart App Control

Windows 11 Smart App Control blocks the 2003 game files (the game, UnrealEd and `ucc` exit at once, with nothing in
any log). The map atlas only reads files and works either way; map generation and bot films need Smart App Control
switched off (Windows Security > App & browser control). That is your decision to make.

## Characters and maps to Blender (glTF)

`tools\unrealizer.py` exports characters (with skeleton and every animation) and whole maps of your own UT2003 install
to glTF, which Blender and most 3D programs open. It runs [Unrealizer](https://github.com/urpackage-org/Unrealizer), a
separate GPL-3.0 program by other authors that is not part of this toolkit: download its Windows `.zip` from its
releases page, unpack it anywhere and set `"unrealizer"` in `config.json` to the path of `unrealizer.exe`.

```
python tools\unrealizer.py check
python tools\unrealizer.py list characters
python tools\unrealizer.py character MercMaleA --preview
python tools\unrealizer.py map DM-Asbestos --preview
```

Files go to `output\unrealizer\`; `--preview` also renders a still with Blender (`"blender"` in `config.json`). The
exports are made from the game's own assets: keep them for your own projects, never commit or publish them.

## Tests

```powershell
python -m unittest discover -s tests      # made-up data, no game needed
```

## Not done yet

- Level split tuning for some maps (stacked rooms that are one level, terrain maps).
- Map generation: no terrain, and no helpers yet for Bombing Run or Double Domination maps.
- Forge has one theme so far (`foundry`). Themes and photo scenes written for UT2004 can name packages UT2003 lacks.
