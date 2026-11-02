DreamLand is a text MUD from the DikuMUD, ROM and Anatolia line, online since the late 1990s and rebuilt since 2018. It plays in English, Ukrainian and Russian, in one shared world, and it is fully playable with a screen reader. A C++ engine holds the core. Most of what players see (spells, skills, mob behavior, quests, item tricks) is written in Fenia, DreamLand's own scripting language.

This wiki is for people who build the game. To play, open [dreamland.rocks/play](https://dreamland.rocks/play), use Mudlet, or telnet to `dreamland.rocks` port 9000. New players start with the [Player FAQ](Player-FAQ) and the in-game `help`.

## Start by role

- **I want to build zones:** [Building](Building), then [OLC](OLC) and [Area-Format](Area-Format).
- **I want to script in Fenia:** [Fenia](Fenia), then [Fenia-Language](Fenia-Language) and [Fenia-Gotchas](Fenia-Gotchas).
- **I want to work on the C++ engine:** [Engine-Architecture](Engine-Architecture) and [Local-Setup](Local-Setup).
- **I want to translate:** [L10n](L10n) and [L10n-Translating-Content](L10n-Translating-Content).
- **I want to work on the web client or Mudlet:** [Clients](Clients).
- **I want to run a server on my machine:** [Local-Setup](Local-Setup) and [Local-Testing](Local-Testing).
- **I am an AI agent:** [Agent-Index](Agent-Index).

Before your first pull request, read [Contribute](Contribute) and [Code-Style](Code-Style).

## Repositories

The engine, the world configuration, the public Fenia library, the web client, the Mudlet package and the site are public under [github.com/dreamland-mud](https://github.com/dreamland-mud). Game scripts and area files are private, mostly because they hold quest solutions. Details: [Repositories](Repositories).

## Community

- Discord, in English: https://discord.gg/fVtaeePyey (development news in `#dream-code`)
- Telegram, in Ukrainian and Russian: https://t.me/dreamland_rocks
- Task board: [Trello](https://trello.com/b/r2gUQ6TY/make-dreamland-great-again)

## License and history

The code is GPLv3. The Russian version of this wiki, as it stood before the 2026 English rewrite, is archived in [`dreamland_code/docs/archive/wiki-ru`](https://github.com/dreamland-mud/dreamland_code/tree/master/docs/archive/wiki-ru) and under the tag `ru-archive-2026-11` of this wiki's repository. More in [History](History).
