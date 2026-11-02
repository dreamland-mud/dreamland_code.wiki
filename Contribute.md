> **TL;DR:** DreamLand is open source (GPLv3) and short of hands in six areas: building zones, scripting in Fenia, C++, the web client and site, translation, and help writing. Pick a task from the Trello board or a GitHub issue, say hello in Discord, then follow [Contributing-Workflow](Contributing-Workflow).
> **Use when:** you want to help and do not know where, or you are deciding which repository to open.
> **Source of truth:** the repositories under `github.com/dreamland-mud`, the Trello board, and `dreamland_code/LICENSE`.
> **Verified:** 2026-11-02 against dreamland_code 88da8302, dreamland_world 43880467, dreamland_fenia_public c28874b, mudjs 990bf6d

## Where help is wanted

| You are | You can do | Start at |
|---|---|---|
| Builder | Write fantasy zones: rooms, mobs, objects, resets | [Building](Building) |
| Scripter | Give mobs and items behaviors, write quests, spells and skills | [Fenia](Fenia) |
| C++ developer | Engine, Fenia API, performance, low-level fixes | [Local-Setup](Local-Setup) |
| Web developer | The web client (React, JavaScript) and the site | [Clients](Clients) |
| Translator | Fill English, Ukrainian and Russian text so all three read as one voice | [L10n-Translating-Content](L10n-Translating-Content) |
| Help writer | Add missing help articles, improve existing ones | [Help-Articles](Help-Articles) |
| Newbie guide | Write advice for low levels, extend the player FAQ | [Player-FAQ](Player-FAQ) |
| Accessibility tester | Play with a screen reader and report what breaks | [Accessibility](Accessibility) |

## Where tasks live

- The Trello board: https://trello.com/b/r2gUQ6TY/make-dreamland-great-again. It holds bugs and small improvements that suit a first contribution. Offering help on any other direction is welcome too.
- GitHub Issues in each repository. The `mudjs` and `dreamland_web` issue lists are the best places to start on the web side.
- Players report bugs, typos and ideas from inside the game with the `bug`, `typo` and `idea` commands. Those reports land on Trello cards for the maintainers.

## Repositories

| Repository | Holds | Public |
|---|---|---|
| `dreamland_code` | C++ engine, plugins, Fenia interpreter, build system | yes |
| `dreamland_world` | Config, help articles, skills, races, classes, fight and craft tunables | yes |
| `dreamland_fenia_public` | Shared Fenia helper library | yes |
| `mudjs` | Web client | yes |
| `dreamland_web` | Website, help site, item searcher | yes |
| `dreamland_mudlet` | Mudlet package | yes |
| `dreamland_docker` | Docker build of the server | yes |
| Zone files and the main script library | The live world | no |

Zone files and most game scripts live in private repositories. You do not need them to contribute. A local server built from the public repositories boots with the sample zones in `dreamland_world/areas.local`, and the public Fenia folder is enough to try triggers and helpers. For work on the live world, ask a maintainer for access to the builder copy of the world and a vnum range.

## Talk to us

- Discord (English): https://discord.gg/fVtaeePyey. Development news and GitHub feeds go to the `#dream-code` channel.
- Telegram (Ukrainian and Russian): https://t.me/dreamland_rocks
- In game: help article `contact` lists both channels in all three languages.

Developers answer in both places. Pick the one where you will be understood.

## Rules that save a review round

- Commits, pull requests, issues and code comments are written in English. See [Contributing-Workflow](Contributing-Workflow).
- Text players read follows [Writing-Player-Text](Writing-Player-Text).
- Code follows [Code-Style](Code-Style).
- About 30% of active players are blind (maintainer estimate, unverified). Read [Accessibility](Accessibility) before you add a visual.

## See also

- [Contributing-Workflow](Contributing-Workflow)
- [Repositories](Repositories)
- [Local-Setup](Local-Setup)
- [Agent-Index](Agent-Index)
