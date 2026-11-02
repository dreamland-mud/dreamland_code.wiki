> **TL;DR:** Fenia is DreamLand's own scripting language. One of the game's contributors wrote it, and the team uses it by choice. It runs most of what players see: triggers on mobs, items and rooms, most skills and spells, quests, crafts and character creation.
> **Use when:** you are new to Fenia and want to know what it is, where scripts live, and which page to read next.
> **Source of truth:** `dreamland_code/src/fenia/` (language), `plug-ins/feniaroot/` (game bindings), `dreamland_world/fenia.examples`, `dreamland_fenia_public`
> **Verified:** 2026-11-02 against dreamland_code 88da8302, dreamland_world 43880467, dreamland_fenia_public c28874b

Fenia is event-oriented, untyped, interpreted and multithreaded. Its syntax is close to JavaScript. The language core is a small interpreter in `src/fenia`. The game API (characters, items, rooms, skills) is a set of C++ bindings in `plug-ins/feniaroot`. The engine is C++. Fenia holds the game rules on top of it.

## What runs in Fenia

- Triggers on mobs, items and rooms: greetings, shops' special cases, traps, item effects.
- Most skills, spells and affect handlers.
- Area quests, global quests, crafts and the player-facing parts of questing.
- Mob AI decisions.
- Character creation (the "nanny").
- Many commands. A Fenia command script replaces the C++ body of the command it overrides.

New game mechanics are written in Fenia first. C++ keeps the core.

## What to expect from the language

Plain facts, so you can plan around them:

- **A script is one expression**, usually `.apply(function() { ... })`. Statements live inside functions.
- **The game loop is one thread.** Scripts run on it. A long or endless loop stops the whole game. Pauses go into `post` triggers or threads, and they are counted in pulses (four a second).
- **Integers only,** 32 bits. No floats, no `while`, no ternary, no `++` or `+=`. Rational arithmetic is available through `.add`, `.mult`, `.div` on numeric strings.
- **Arity is strict.** A call with the wrong number of arguments throws.
- **Errors do not stop the game.** A handler that throws is logged and skipped. There are no stack traces, so read the log after you deploy.
- **State persists.** Scripts, `.tmp` and every field set on an entity are saved in the Fenia database and survive a reboot. Files on disk are the editing copy.

These rules are collected, with the traps they cause, on [Fenia-Language](Fenia-Language) and [Fenia-Gotchas](Fenia-Gotchas).

## Where scripts live

| Place | What it holds |
|---|---|
| `dreamland_fenia_public` | The public helper library (`utils/`), a few sample scripts for spells, skills and areas. A local server mounts it at `share/DL/fenia/public`. |
| the private scripts repository | The shipped game scripts. This wiki describes them by behaviour only. |
| `dreamland_world/fenia.examples` | Trigger templates. The editors open them when you type `fenia <trigger>`. |
| `dreamland_world/fenia.local` | Old stand-alone examples, listed below. Files end in `.f++` and are KOI8-R text, except `nanny.f++` and `translit.f++` (UTF-8) and `quest utils.f++` (ASCII). Open them raw and choose the encoding. |

Inside the running game, `cs list` shows every loaded script and `cs list utils` shows the helper files. See [Fenia-Scripts](Fenia-Scripts).

### The `fenia.local` examples

| File | Shows |
|---|---|
| `(Kind) casino cubes v1.0.f++` | `onDrop` on an item |
| `(Kind) devil-in-the-box v1.0.f++` | `onOpen` and `onClose` |
| `School adepts.f++` | `onCantTrain`, `onCantTeach`: a mob that refuses a command |
| `tattoo practicer.f++` | `onGreet`, `onSpeech` on a mob |
| `tattoo knife.f++` | `onUse` with `postUse`: a long, mostly linear item sequence on a thread |
| `Train 1.0.f++` | a train on a timetable: `onSpec`, `onArea`, `onLook`, `onEntryLocation` |
| `jew v1.5.f++` | a mob with branching dialogue: `onGreet`, `onGive`, `onTell` and threads |
| `nanny.f++` | character creation: `onConnect`, `onInput`, `onSpeech` |
| `area: machine dreams.f++` | an armor set and special effects: room `onDescr`, mob `postSocial`, `postEmote` |
| `(Cotton) fire v3.6.f++` | fires and matches: item `onUse`, container `onPut`, `onGet`, `onFetch`, `onCantPut`, `onCantFetch`, `onArea` |

They are historical. Some of their idioms are older than the current style.

## Reading order

1. [Fenia-Language](Fenia-Language): types, statements, operators, scope, collections.
2. [Fenia-Gotchas](Fenia-Gotchas): the traps, one line each with the fix.
3. [Fenia-Triggers](Fenia-Triggers): every event you can hook, with arguments and timing.
4. [Fenia-API](Fenia-API): how to find a field or method, and the public helper library.
5. [Fenia-Cookbook](Fenia-Cookbook): working examples.
6. [Fenia-Scripts](Fenia-Scripts): how scripts are loaded, named, saved and removed.
7. [Fenia-Behaviors](Fenia-Behaviors): sharing one scenario between many prototypes.
8. [Fenia-Skills-and-Spells](Fenia-Skills-and-Spells): spell and skill hooks, temporary skills.
9. [Fenia-Grammar](Fenia-Grammar): the formal grammar, for tool authors.

## Your first script

1. Run a local server, see [Local-Setup](Local-Setup). Use the browser client so the script editor opens.
2. Try an expression: `eval ptc("hello")`.
3. Open the editor with `cs web`, paste a script, and press Run. The script is evaluated once and its assignments bind the triggers.
4. Check the binding: `eval ptc(.get_mob_index(3090).rtapi())`.
5. Trigger the event in game and read the server log for any `Exception calling Fenia prog` line.

You need Fenia security 110 for `eval` and `cs`. The two default administrator characters of a local server have it, see [Local-Setup](Local-Setup). Handy test commands are on [Local-Testing](Local-Testing).

## History

Fenia started as a mob-program language for another Kyiv MUD, Forgotten Dungeon. It was rewritten and attached to DreamLand, and the current C++ implementation dates from 2004. The story is on [History](History).

## See also

- [Fenia-Language](Fenia-Language)
- [Fenia-Triggers](Fenia-Triggers)
- [Fenia-API](Fenia-API)
- [Local-Testing](Local-Testing)
- [History](History)
