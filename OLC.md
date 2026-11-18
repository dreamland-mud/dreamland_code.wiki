> **TL;DR:** OLC is the in-game editor plugin. Each editor is a state that adds its own commands on top of the normal ones and has a `done` command. There are 23 entry commands. The area editor, `alist`, `asave`, `olchelp`, `security` and `olcvnum` are described here, every other editor has its own page.
> **Use when:** you need the editor model, an entry command, the list of flag tables (`olchelp`), the area editor commands, how to save, or how builder rights work.
> **Source of truth:** `plug-ins/olc/olcstate.h` and `olcstate.cpp` (editor model, journal hook), `plug-ins/olc/olcops.cpp` and `olcservlet.cpp` (headless batch API, journal), `plug-ins/olc/olc.cpp` (`edit`, `alist`, `abc`), `aedit.cpp`, `olc_save.cpp`, `olc_act.cpp` (`olchelp`), `security.cpp`. The list of entry commands is every `CMD(` line under `plug-ins/olc`.
> **Verified:** 2026-11-02 against dreamland_code a7c4fd10, dreamland_world a35c62ce

## How an editor works

Typing an entry command such as `redit`, `medit` or `aedit` opens an editor. The prompt changes (`Editing room>`, `Editing mob>`, `Area>`, `Quest>`, `Help>`, `Extra exit>`, `File>`, `SkillGroup>` and so on). While it is open:

- Editor commands are tried before normal commands. If the word you typed matches no editor command, it runs as a normal command.
- An empty line runs `show`. A leading `?` runs `olchelp`: `? sector_table` shows a flag table.
- `commands` lists the editor's own commands with a short description.
- `done` leaves the editor and keeps the edit. `cancel` leaves it and drops the edit (not every editor has it, see below).
- Editors stack. If you open `oedit` in the middle of `redit`, the object editor is on top, and after its `done` you are back in `redit`.

### What each editor edits

| Editor | Works on | The edit is live | Written to disk |
|---|---|---|---|
| `aedit` | a copy of the area header | at `done` | by `asave` or the autosave |
| `redit` | the room prototype itself | at once, and the builder is moved into the room | by `asave` or the autosave |
| `eexit` (inside `redit`) | a copy of one extra exit | at `done` | with the room |
| `medit` | a copy of the mob prototype | at `done` | by `asave` or the autosave |
| `oedit` | a copy of the object prototype | at `done` | by `asave` or the autosave |
| `qedit` | the quest itself | at once, `done` only marks the area changed | by `asave` or the autosave |
| `hedit` | a copy of the help article | at `done` | at `done` |
| `skedit`, `gredit`, `cmdedit`, `socedit`, `raceedit`, `reledit`, `bedit` | the live definition | at once | at `done`, if anything changed |
| `fedit` | a copy of the config text | at `done` | at `done` |

An area is marked as changed after every successful edit command. Changed areas are written once a minute, so an edit that you did not finish with `done` never reaches the file. In `redit` the builder stands in the edited room. `done` (or any exit from the editor) moves the builder back to the room where the session began.

### Typing commands

- A command is found by prefix: the word you typed must be the beginning of the command name. The first match wins, and the order is not alphabetical. The command written **last** in the source file is tried first. For example `ac` and `act` both exist in `medit`, and `ac` reaches `ac` because it is defined after `act`. In `redit` the direction commands are defined last on purpose, so a short `d` is `down`. Type full names in anything you want to keep reliable.
- Most commands also have a Russian name (the word shown in the `commands` list is the English one). The Russian name is matched by prefix too.
- Names, descriptions and other text exist per language. The English command has no prefix, the Ukrainian one starts with `ua` and the Russian one with `ru`: `name`, `uaname`, `runame`.
- **Flag commands toggle.** `flags indoors dark` flips both bits. Typing a flag that is already set removes it. The editor prints the new value.
- **Value commands set.** `sector forest`, `sex male`, `level 30`. A call with no argument prints the usage and the table to look in.
- **Text commands** (`desc`, `name`, `long`, `short` and so on) share one set of subcommands:

| You type | Result |
|---|---|
| `desc` | Opens the line editor, see [OLC-Line-Editor](OLC-Line-Editor). |
| `desc web` | Opens the web editor (web client only). |
| `desc copy` | Copies the current text into the edit buffer. |
| `desc paste` | Replaces the text with the edit buffer. |
| `desc ?` | Prints this list. |
| `desc some words` | Sets the text to the words you typed. |

Trap: the first word of an inline text is checked against `copy`, `paste`, `web` and `help` in three languages. `copy`, `paste` and `help` match by prefix, so `c`, `p`, `h`, `?`, the Cyrillic `с`, `к`, `п`, `в` (`вставить`, `вставити`) and `д` (Ukrainian `довідка`, `допомога`) and so on count. `web` (Russian `веб`) must be typed in full. A text that starts with one of them is run as that subcommand and the field can end up empty (`paste` with an empty buffer wipes it). Put `{x` in front of such a text: `rudesc {xВ центре площади...`.

## Entry commands

| Command | Opens | Page |
|---|---|---|
| `alist` | list of areas | here |
| `aedit` | area header editor | here |
| `asave` | saves areas | here |
| `edit` | shortcut: `edit area`, `edit room`, `edit object`, `edit mobile` run `aedit`, `redit`, `oedit`, `medit` | here |
| `redit` | room editor | [OLC-Rooms](OLC-Rooms) |
| `medit` | mob editor | [OLC-Mobiles](OLC-Mobiles) |
| `oedit` | object editor | [OLC-Objects](OLC-Objects) |
| `resets` | resets of the current room | [OLC-Resets](OLC-Resets) |
| `qedit` | area quest editor | [Area-Quests](Area-Quests) |
| `hedit` | help article editor | [OLC-Other-Editors](OLC-Other-Editors) |
| `skedit`, `gredit` | skill editor, skill group editor | [OLC-Other-Editors](OLC-Other-Editors) |
| `cmdedit`, `socedit` | command editor, social editor | [OLC-Other-Editors](OLC-Other-Editors) |
| `raceedit`, `reledit` | race editor, religion editor | [OLC-Other-Editors](OLC-Other-Editors) |
| `bedit` | behavior definition editor | [OLC-Other-Editors](OLC-Other-Editors) |
| `fedit` | config file editor | [OLC-Other-Editors](OLC-Other-Editors) |
| `olcdump` | prints the stored XML of a room, object or mob | [OLC-Other-Editors](OLC-Other-Editors) |
| `abc` | diagnostics (level 106) | [OLC-Other-Editors](OLC-Other-Editors) |
| `olchelp` | flag and value tables | here |
| `security`, `olcvnum` | builder rights | here |

All of them need immortal level 103, except `abc` (106). `edit help` opens `hedit`.

The line editor `ed` is not an entry command. It opens from inside the text commands. `webedit` opens the browser editor and works only in the web client.

## alist

```text
alist
alist vnum
alist name
alist file
alist flag <area flag name>
```

Lists every area: number, name, vnum range, file name and the help article id of the area. System areas are grey. A red asterisk next to the help id means the area help article is empty. The area number is what `aedit` takes.

## aedit

```text
aedit
aedit <area number>
aedit create
edit area ...
```

`aedit` with no argument opens the area you stand in. `aedit create` needs security 10 or more and makes a new empty area at the next free number with the file name `area<number>.are`.

You may open an area only if its vnum range overlaps one of your granted ranges, or your security is above 9.

| Command | Meaning |
|---|---|
| `show` | Shows all fields: names, authors, file, vnums, levels, flags, security, speedwalk, preposition, reset message, helps, quests. |
| `name`, `uaname`, `runame` | Area name per language. Use the Flexer form for Ukrainian and Russian, see [Area-Format](Area-Format). |
| `message`, `uamessage`, `rumessage` | Reset message, shown to players in the area when it resets. |
| `speedwalk`, `uaspeedwalk`, `ruspeedwalk` | Speedwalk from the central square of Midgaard to the area. |
| `preposition`, `uapreposition`, `rupreposition` | Preposition used before the area name ("in", "на"). |
| `flags` | Area flags, toggled. `? area_flags` for the table. |
| `file` | File name without extension (letters and digits only, security 10 or more). `.are` is added. |
| `security` | Area security number, 0 to your own security. It is stored in the file, and no editor check reads it. |
| `authors`, `translator` | Free text. `clear` empties the field, `none` would store the word itself. |
| `vnums <low> <high>`, `lvnum`, `uvnum` | Vnum range (security 10 or more). The range may not overlap another area. |
| `levels <low> <high>` | Recommended character levels. |
| `behavior` | Opens the line editor for the legacy area behavior XML. `behavior clear` removes it. |
| `quest` | `quest create [vnum]`, `quest delete <vnum>`, `quest <vnum>`. Opens `qedit`. See [Area-Quests](Area-Quests). |
| `reset` | Resets the whole area now. |
| `create` | Starts a new area. |
| `dump` | Prints the editor's internal state (debug). |
| `done`, `cancel` | Keep or drop the edit. |

On `done`, an area that has no help article gets an empty one.

## asave

```text
asave changed
asave <area number>
asave area
asave list
asave world
```

| Form | Saves |
|---|---|
| `changed` | Every changed area you may edit. |
| `<area number>` | One area. You must be allowed to edit it. |
| `area` | The area you stand in. |
| `list` | Only the list of area files (`area.lst.xml`). |
| `world` | Every area you may edit, changed or not. |

A background task also saves every changed area once a minute and posts a line to the secure wiznet channel. After a save the changed mark is cleared. A failed write prints the error.

## olchelp

`olchelp` with no argument lists the tables. `olchelp <table>` prints the names in a table with a short description. In an editor the shortcut is `? <table>`. A table name can be shortened.

| Group | Tables |
|---|---|
| Areas | `area_flags`, `areaquest_flags` |
| Rooms | `room_flags`, `sector_table`, `exit_flags`, `reset_flags`, `rand_table` |
| Objects | `item_table`, `wear_flags`, `extra_flags`, `weapon_class`, `weapon_flags`, `weapon_type2`, `container_flags`, `portal_flags`, `furniture_flags`, `drink_flags`, `recipe_flags`, `liquid`, `material` |
| Mobs and characters | `races`, `classes`, `clans`, `religion` (alias `gods`), `religion_flags`, `align_table`, `ethos_table`, `stat_table`, `sex_table`, `position_table`, `size_table`, `ac_type`, `act_flags`, `affect_flags`, `detect_flags`, `imm_flags`, `res_flags`, `vuln_flags`, `off_flags`, `form_flags`, `part_flags`, `spec` |
| Affects | `apply_flags`, `affwhere_flags`, `wearloc` |
| Skills and commands | `spells` (takes a filter: `ignore`, `room`, `char`, `self`, `object`, `all`), `practicer`, `target_table`, `spell_types`, `spell_flags`, `order_flags`, `damage_table`, `damage_flags`, `command_flags`, `command_category_flags`, `argtype_table`, `behaviors` |

## security and olcvnum

```text
security <player> <number>
olcvnum <player> show
olcvnum <player> set <min vnum> <max vnum> <security>
olcvnum <player> del <min vnum> <max vnum>
olcvnum <player> create
```

Both commands work only for a character whose own security is 100 or more.

The rule that decides whether you may touch a vnum or an area:

- security 0: nothing,
- security 1 to 9: only vnums inside a range granted with `olcvnum`,
- security above 9: everything.

`olcvnum ... set` refuses a range that overlaps one the player already has. The `<security>` value stored in the range is not read by the editors. `olcvnum ... create` makes a sandbox area of 100 vnums called `<player name>.are`, with security 9, in a free range starting at vnum 100000 or above, and grants the player that range.

## Edit journal

Every editor command that changes something is written to the edit journal, whether it was typed in game or sent through the headless API. One JSON line per command goes to `olc-journal.log` in the same directory as the immortal command log (`var/log/` by default), and one line goes to the `secure` wiznet channel.

```text
{"time":"2026-11-17T23:15:02Z","actor":"Builder","profile":"immortal","source":"editor","kind":"room","vnum":3001,"cmd":"runame","args":"Temple"}
```

| Field | Meaning |
|---|---|
| `time` | UTC, ISO 8601. |
| `actor` | Character name, or the name the API caller passed. |
| `profile` | `immortal` in game, `agent` or `immortal` through the API. |
| `source` | `editor` (typed in game), `api` (`/olc` batch), `servlet` (the older single-command endpoints). |
| `kind`, `vnum` | `room`, `mob` or `obj` and the vnum. Other editors write `olc` and 0. |
| `cmd`, `args` | The editor command and its argument line. A pasted body, lines typed in the line editor and `done` are not journaled. |

## Headless batch API

The `/olc` servlet runs a batch of editor commands without a character online. It takes the operator token. Each op opens a fresh editor state, runs one command, keeps the edit and closes the state, exactly as an immortal typing the command and `done`.

```text
{"ops":[
  {"kind":"room","action":"set","vnum":3001,"field":"desc","lang":"ru","value":"..."},
  {"kind":"obj","action":"cmd","vnum":3010,"cmd":"level 5"}],
 "dryRun":false,"verbose":false,"profile":"agent","actor":"Builder"}
```

| Action | Does |
|---|---|
| `get` | Room XML. Rooms only for now. |
| `cmd` | One editor command line in `cmd`. `text` fills the edit buffer for a `paste` form (`rudesc paste`, `north rudesc paste`, `ed paste <keyword>`). |
| `set` | `field` and `value`, `lang` `en`, `ru` or `ua` for text fields. `name`, `short`, `long`, `desc`, `sound` and `smell` (also written `rudesc`, `uaname` and so on) go in through `paste`, so a value that starts with `copy` or `web` is safe. An empty value is refused, `"clear": true` empties a text field. Other fields run as `<field> <value>`. A `set` the editor turns down is an error. |

The batch stops at the first failing op unless the op has `"continueOnError": true`. An internal error in one op is reported as that op's error, the ops before it stay in the changed list. The answer lists the changed vnums, the errors and, per op, whether it changed anything. The editor echo comes back only for ops that changed nothing, or for every op with `verbose`.

Refused through the API: `create`, `done`, `cancel`, `pastedone`, a bare direction (it would move the actor), a `paste` without `text`, and a command line of 1024 bytes or more (the editors copy it into fixed buffers; send long text with `set` or `text`). Arguments of `cmd` keep their trailing whitespace, so a description set inline keeps its final line break. Text arrives as UTF-8: typographic punctuation (ellipsis, dashes, curly quotes, guillemets, the modifier apostrophe, no-break space) becomes ASCII, any other character that KOI8-U lacks is refused, because the converter would cut the text at that point. `behaviors` adds instead of replacing: `behaviors shopper` adds, `behaviors -shopper` removes, a two-word name is removed as `-'random weapon'` or `'-random weapon'`, `behaviors = a b` sets the list as typed. Kept behaviors keep their props.

`dryRun` checks every op (vnum, command, refusals) and applies nothing. It is not a trial run: room commands edit the prototype directly, so there is nothing to try them on.

## Pitfalls

- Leaving an editor with the connection or the process instead of `done` loses the edit in `aedit`, `medit` and `oedit`.
- The hint "do not forget asave changed" in several editors is outdated, the autosave runs every minute.
- `edit help` does not work, use `hedit`.
- Changing an object type with `oedit type` clears `v0` to `v4`.
- Editor command lookup is prefix based and order dependent. If a short command does the wrong thing, type it in full.

See also: [Building](Building), [OLC-Rooms](OLC-Rooms), [OLC-Mobiles](OLC-Mobiles), [OLC-Objects](OLC-Objects), [Area-Format](Area-Format).
