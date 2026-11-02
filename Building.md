> **TL;DR:** Areas are built in game with the OLC editors, on the buildplot (a separate copy of the world for builders) or on a local server. Edits live in memory first and are written to area XML files by `asave` or by a 60 second autosave. The XML is read back only at boot.
> **Use when:** you want to build or change rooms, mobs, objects, resets or quests, and need to know where to start, which rights you need and how a change reaches the saved file.
> **Source of truth:** `plug-ins/olc/` (editors, `olc_save.cpp`, `security.cpp`), `plug-ins/areas/` (XML load and save), `plug-ins/admin/cprofile.cpp` (`profile buildplot`), `mudjs/src/websock.js` (builder mode of the web client).
> **Verified:** 2026-11-02 against dreamland_code 88da8302, dreamland_world 43880467, mudjs 990bf6d

## Where to build

| Place | How to get there | Notes |
|---|---|---|
| Buildplot | Open the web client with `#build` at the end of the address: `https://dreamland.rocks/play/#build`. The client then connects to the buildplot socket instead of the main one. | A separate world with its own characters. Ask the maintainers for a character and a vnum range. |
| Local server | Build the server and install `dreamland_world` as described in [Local-Setup](Local-Setup). | You are the admin, so no rights to arrange. The world repository ships a small set of demo areas in `areas.local`. |

Builders reach the buildplot only through the web client builder mode above. There is no separate telnet port for it.

The buildplot is not the main world. What you build there stays there until a maintainer brings the area into the main world.

## Rights

Three separate gates apply.

1. **Level.** Every OLC command except `abc` is registered at immortal level 103 (`ANGEL`). A mortal cannot type them.
2. **Security.** A character has a security number. 0 means no area editing. 1 to 9 means "only inside my granted vnum ranges". Above 9 means "any area". Only a character with security 100 or more can grant security (`security <player> <number>`) or vnum ranges (`olcvnum`).
3. **Vnum ranges.** `olcvnum <player> set <min> <max> <security>` grants a range. `olcvnum <player> show` lists them. `olcvnum <player> del <min> <max>` removes one. `olcvnum <player> create` makes a 100-vnum sandbox area named after the player, in a free range at or above vnum 100000.

On the buildplot an administrator can run `profile buildplot <player>` after `profile backup <player>` on the main world. It copies the character over, sets security 99, sets Fenia security 110 (it may run Fenia scripts), grants vnum range 1 to 50000 (unless the character already has one) and creates the sandbox area. The command refuses to run on the main world.

Details of each command: [OLC](OLC#security-and-olcvnum).

## The edit and save cycle

```text
alist
aedit <area number from alist>
redit create next
medit create next
oedit create next
resets
asave changed
```

1. `alist` shows every area with its number, vnum range and file name. `aedit <number>` opens one area. A new area needs security 10 or more: `aedit create`.
2. Stand in a room of the area. `redit` edits that room, `redit create next` makes a new room at the first free vnum of the area. `medit` and `oedit` do the same for mobs and objects.
3. Place mobs and items with `resets` while standing in the room: [OLC-Resets](OLC-Resets).
4. Leave each editor with `done`. `cancel` throws the edit away in the editors that work on a copy (`aedit`, `medit`, `oedit`). `redit` and `qedit` change the live data at once and have no `cancel`. The full table is in [OLC](OLC#how-an-editor-works).
5. Save. Every successful edit marks the area as changed. A background task writes all changed areas to disk once a minute. `asave changed` does it now, `asave <area number>` saves one area.

Do not edit an area XML file on disk while the server is running and the same area is open in OLC. The next autosave writes the whole area from memory and overwrites your file edit. The reverse also holds: the server never re-reads a file after boot, so a hand edit appears in game only after a reboot.

## Vnums

Every area owns a vnum range (the `vnumLow` and `vnumHigh` of its header). A vnum is a number inside that range.

- Rooms, mobs and objects have separate number spaces. Room 3001, mob 3001 and object 3001 can all exist at once. Help articles keep their own numbering by id.
- `create next` in `redit`, `medit` and `oedit` picks the first free number of the area, counted separately for rooms, mobs and objects. Only numbers you may edit are considered.
- A builder can only create or edit a vnum inside a range granted by `olcvnum` (or anywhere with security above 9).

## Where the data lives

| What | Where |
|---|---|
| Area files | One XML file per area, named `<name>.are.xml`. The folder is the `areaDir` setting of the server config. `area.lst.xml` in that folder lists the files to load. |
| Demo areas | The `areas.local` folder of the `dreamland_world` repository. |
| Game configuration | The rest of `dreamland_world`. See [Data-Configs](Data-Configs). |
| Trigger scripts of a mob, object or room | Fenia methods stored on the prototype. In `medit`, `oedit` and `redit` the `fenia` subcommand opens the trigger editor. See [Fenia-Triggers](Fenia-Triggers). |
| Area quests | The `<quests>` section of the area file, plus Fenia handlers on the quest targets: [Area-Quests](Area-Quests). |

All area files are loaded once, at boot (`load_xml_areas`, scheduler tick 0). The structure of the files is in [Area-Format](Area-Format).

## Rules for the text you write

Every name and description exists in English, Ukrainian and Russian. The editors have one command per language (`name`, `uaname`, `runame`). Style, punctuation and gender markers are described in [Writing-Player-Text](Writing-Player-Text). About a third of the players use screen readers, so avoid ASCII art in descriptions: [Accessibility](Accessibility).

## Pages for builders

| Task | Page |
|---|---|
| Editor model, area editor, saving, flag tables, rights | [OLC](OLC) |
| Rooms, exits, extra exits, sectors | [OLC-Rooms](OLC-Rooms) |
| Mobs, tiers, shops | [OLC-Mobiles](OLC-Mobiles) and [Mob-Forms-and-Parts](Mob-Forms-and-Parts) |
| Objects, values per item type, affects | [OLC-Objects](OLC-Objects) |
| Resets | [OLC-Resets](OLC-Resets) |
| Long text, `ed` and the web editor | [OLC-Line-Editor](OLC-Line-Editor) |
| Skills, helps, commands, races and other editors | [OLC-Other-Editors](OLC-Other-Editors) |
| File structure | [Area-Format](Area-Format) |
| Quests | [Area-Quests](Area-Quests) |

The old hand-marked map editor is dead and not documented. Maps are drawn by the graph mapper of the web client from a precomputed graph of each area (`/maps/graph`), laid out from the room exits. Builders mark nothing. A new or changed area shows up on the map after the maintainers regenerate the graphs (unverified). If the map of your area looks wrong, fix the exits first.
