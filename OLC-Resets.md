> **TL;DR:** A room has an ordered list of resets, run top to bottom every time its area resets. `resets` edits the list of the room you stand in. Order matters: a mob line must come right before the `give` and `equip` lines that belong to it, and a container must come before the items that go inside it. Mobs and items already in the world are never replaced, only topped up to the limits.
> **Use when:** you place mobs and items in a room, give a mob its gear, fill a chest, mark an item as random loot, clean up a cluttered area or need to know why a reset did nothing.
> **Source of truth:** `plug-ins/olc/resets.cpp` and `resetops.h` (the command and the shared edit functions), `plug-ins/updates/update_areas.cpp` (`area_update`, `reset_area`, `reset_room`, `ResetRules`, `item_reset_chance`, `reset_one_mob`), `plug-ins/areas/xmlroom.cpp` (`XMLResetList`), `plug-ins/olc/aedit.cpp` (`reset`, `reset purge`), `plug-ins/olc/oedit.cpp` and `medit.cpp` (`list`), `src/core/exits.cpp` (door reset), `src/bits.conf` (`reset_flags`)
> **Verified:** 2026-11-20 against dreamland_code d1932f4c, dreamland_areas 84b4417

## The command

Resets are edited for the room you stand in. You need rights on that room's vnum.

```text
resets
resets <index> mob <vnum> [max in world] [max in room]
resets <index> obj <vnum> <wear location>
resets <index> obj <vnum> inside <container vnum> [limit] [count]
resets <index> obj <vnum> room
resets <number> delete
resets <number> flag <flags>
resets <number> rand normal|rand_stat|rand_all
resets <number> tier <1-5>
resets <number> wear <wear location>
resets search <vnum> [normal|rand_stat|rand_all]
resets search rand_stat|rand_all
resets void
```

`resets` with no argument prints the list. Each line starts with its number. Lines for mobs and floor items (`M`, `O`) have bright numbers, lines that depend on an earlier line (`G`, `E`, `P`) have dim ones and are indented.

| Form | Result |
|---|---|
| `mob <vnum> [world] [room]` | Adds a mob line. `world` is the most copies of this mob that may exist in the whole world, `room` the most in this room. Both default to 1. The mob must exist. |
| `obj <vnum> <wear location>` | Gives the item to the mob of the nearest `mob` line above. With the wear location `none` the mob carries it in the inventory (a `give` line). With any other location the mob wears or wields it (an `equip` line). `olchelp wearloc` lists the locations. |
| `obj <vnum> inside <container>` | Puts the item into a container. The container must be of type `container`. `limit` is the world count at which the chance to create it drops, `count` is how many of this item the container is filled up to. Default 1 and 1. |
| `obj <vnum> room` | Puts the item on the floor of the room (a `drop` line). |
| `<number> delete` | Removes the line. |
| `<number> flag <flags>` | Toggles reset flags: `always`, `never` (`olchelp reset_flags`). Running it twice clears the flag again. |
| `<number> rand <kind>` | Marks a weapon line as random loot, see [Random weapons](#random-weapons). |
| `<number> tier <1-5>` | Best weapon tier of a random line. |
| `<number> wear <location>` | Changes the wear location of a `give` or `equip` line. Switching between `none` and a real slot turns a `give` into an `equip` and back. |
| `search <vnum>` | Finds every room that places that item. Add `normal`, `rand_stat` or `rand_all` to filter. |
| `void` | Adds a `random` line, which shuffles the exits of the room at every reset. Only one per room. It shuffles all six exits (`minDoor` 0, `maxDoor` 6). |

The `<index>` of an adding command means "after line `<index>` as the list shows it". `resets 0 mob 3001` puts the line first, `resets 2 mob 3001` makes it line 3 and a number larger than the list appends it. The `<number>` of the other commands is the number shown in the list.

Examples:

```text
resets 99 mob 3010 1 1
resets 99 obj 3011 wield
resets 99 obj 3012 none
resets 99 obj 3013 room
resets 99 obj 3014 inside 3013 5 2
```

The first line creates the guard. The second puts a sword in its hands, the third a purse in its pack. The fourth puts a chest on the floor, and the fifth fills the chest with items 3014.

### Other places that show resets

| Command | Shows |
|---|---|
| `oedit` `list` | Every reset of the item, grouped by kind: on the floor, inside a container, in a mob's inventory, worn by a mob, plus the shops that sell it. Shopkeepers are marked. |
| `medit` `list` | Every room with a `mob` line for this mob. |
| `oedit` `where`, `medit` `where` | Where live copies are now, not where resets put them. |
| `resets search <vnum>` | Every line for the item, as reset lists. |

The [batch endpoint](OLC-Batch-API#reset) edits resets with no one in the game: `get`, `add` (with `after`), `delete`, `set` (`flag`, `rand`, `tier`, `wearloc`) and `randomize`. It runs the same edit functions as `resets`. Fenia reads resets through `room.resetMobiles`, `obj.reset_room`, `obj.reset_mob` and `reset_num` of an item prototype ([Fenia-API](Fenia-API)).

## How a reset runs

An area reset runs every room of the area in vnum order. For each room, in this order:

1. If it is raining and the room is outdoors, the room's track history drops its oldest entry, and only when it holds more than 10 entries. Rain does not wipe the tracks, even though awake players standing outdoors in the area who know `track` above 50 percent are told it washed all of them away.
2. Every exit and extra exit goes back to the state saved in the area file: doors close and lock again as built, even if a player is standing next to them.
3. Mobs that already stand in the room get their missing gear back, see [Mobs that are already there](#mobs-that-are-already-there).
4. The reset list runs from top to bottom.
5. Rangers and thieves created by resets that wield nothing get a class weapon, see below.
6. The room's Fenia `onReset` trigger fires ([Fenia-Triggers](Fenia-Triggers)).

When all rooms are done the area behavior runs its update, and every awake character in the area sees the area's reset message, or a line about chiming bells when the area has none.

### The lines

| Line | Rule |
|---|---|
| `mob` | Creates one copy of the mob unless the world already holds `world` copies of it or this room already holds `room` copies. A world value of -1 means no world check. Any other world value below 1, and any room value below 1, means the line never creates anything. |
| `give`, `equip` | Applies to the mob of the chain, see [Chaining](#chaining). |
| `drop` | Creates the item on the floor, unless a copy already lies on the floor of this room or the item's global limit is reached. |
| `put` | Needs the container in the room, see [Containers](#containers). Creates items until the container holds `count` of the listed vnums. |
| `random` | Shuffles the exits with door numbers from `minDoor` up to, but not including, `maxDoor`. Doors are numbered 0 north, 1 east, 2 south, 3 west, 4 up, 5 down. |

One `mob` line creates at most one mob per reset. A line with `room` 3 fills the room over three resets. For three guards at once, write three lines.

### Chaining

`give` and `equip` lines have no mob of their own. The reset remembers two things while it walks the list: the last mob it created, and whether the last line before this one did something.

- A `mob` line that creates its mob sets both. A `mob` line that is skipped (limits reached, flag `never`) marks the chain as failed, and every `give` and `equip` under it is skipped too.
- A `drop` or `put` line also sets or fails the chain, but it does not change the remembered mob.
- A `give` or `equip` line whose item is not created (limit, chance) leaves the chain as it was, so the next `give` still goes to the same mob.

So a `give` that follows a successful `drop` or `put` goes to whatever mob was created last, even when its own `mob` line was skipped. Keep each mob's `give` and `equip` lines directly under its `mob` line, and put floor items before or after the mob blocks, never between a mob and its gear.

### Containers

A `put` line looks for its container by vnum in one pass over the floor: each floor item, then the items directly inside it, then the next floor item. So a matching bag inside the first chest wins over a matching bag lying on the floor after that chest. Only then does it search the inventory and equipment of every mob in the room. It takes the first match. If two mobs in the room carry the same bag, the first one found gets the items, not necessarily the mob above the line.

With several vnums on one line the reset picks one at random for each item it creates, and does not pick the same vnum twice until only one is left. Duplicates in the list collapse (it is a set), so a vnum cannot be weighted by repeating it.

Every time a `put` line runs, its container's lock state goes back to the prototype's, unless floor items are blocked at that moment (see the next section).

### Who decides: flags, players and forced resets

A reset is either periodic (the area timer) or forced. Forced resets are `aedit` `reset`, `redit reset`, the Fenia `reset()` methods of an area or room ([Fenia-API](Fenia-API)) and the first reset of every area at boot.

| Condition | Mobs | Floor items and floor containers |
|---|---|---|
| Forced reset | created | created |
| Line flag `never`, periodic reset | skipped | skipped |
| Line flag `always`, or a `dungeon` area | created | created |
| A mortal in the area, `popular` area | created | created |
| A mortal in the area, any other area | created | skipped, chest locks not restored |
| No mortal in the area | created | created |

Immortals do not count as players here. To see what players see, test with a mortal character.

The flags `always` and `never` are read only by `mob`, `drop` and `put` lines. On a `give` or `equip` line they do nothing: those follow their mob through the chain. A `put` into a container carried by a mob runs whatever its flags say, because the flags gate floor items only.

### Items with a global limit

These rules apply to items whose prototype has a `limit` (see [OLC-Objects](OLC-Objects#limit)):

- Nothing is created when the world already holds that many copies. This holds for forced resets too.
- An item carried by a mob (`give`, `equip`) or placed in a container (`put`) is created only while no mortal is in the area, and then with a 10 percent chance per reset. A forced reset into a container skips the chance. A forced reset does not skip it for mob gear.
- A mob that receives a limited item announces it to the room ("the grace of the gods descends on...") when the item comes from the gear top-up.

For a `put` line on an item without a global limit, the line's own `limit` matters: once the world count of that item reaches it, each item is created with a 25 percent chance. A `limit` of 0 means no such check. The fill stops at the first failed roll.

Every other item is created every time. Goods that a shopkeeper receives through `give` lines are marked as shop stock.

### Mobs that are already there

Resets never move or remove a mob. Before the list runs, every mob in the room that came from a reset of this area and is not charmed gets a top-up:

- The engine finds the first `mob` line for that vnum in the mob's home room (the room whose reset created it) and takes the `give` and `equip` lines under it, up to the next `mob`, `drop` or `random` line. `put` lines in between are passed over: containers a mob carries are not refilled by the top-up.
- Missing gear is created again with the chances above. A weapon the mob was disarmed of and still carries goes back into its hand or slot. An item the mob wears that should be carried goes back to the inventory.
- A mob standing in its home room in its default position goes back to its start position (sits, sleeps, rests).

The top-up takes gear from the first `mob` line of that vnum. Two guards of one vnum with different gear in one room both get the first guard's gear. Give them different vnums.

A mob that wandered off still counts toward its `world` limit but not toward the room count, so the next reset may create a new one in its home room. A mob that wandered out of its area is not topped up until it comes back.

### Class weapons

After the list, a mob created by a reset with the act flag `ranger` or `thief` that wields nothing gets a generated bow or dagger, if it is sentient, can wield, is level 10 or more, is not a shopkeeper and can use `bow` or `backstab`. A disarmed one picks its own class weapon back up instead. A fitting weapon in its pack counts as the builder's choice, and then nothing is added.

## Area timing

The full schedule is on [Engine-Time-and-Pulses](Engine-Time-and-Pulses#area-resets). What a builder needs:

- The area clock ticks every 110 seconds. After a reset an area waits 1 to 3 ticks before anything else can happen.
- An area that a mortal visited since its last reset resets once no mortal is inside it, or 12 to 15 ticks (about 22 to 27 minutes) after its last reset even with mortals inside. The first mortal to enter a quiet area restarts its clock from 0.
- An area nobody visited resets after 28 to 31 ticks (about an hour).
- A visited `popular` area resets every tick while it is empty and every second tick while mortals are inside.
- Due areas reset one per quiet pulse, so they do not all land at once. At boot every area is queued with a forced reset.

## Area-wide tools

| Command | What it does |
|---|---|
| `redit reset` | Forced reset of the room you stand in. |
| `aedit` `reset` | Forced reset of the whole area. Nothing is removed first, so it only tops up. |
| `aedit` `reset purge` | Clears every room of the area that has no player in it, then runs a forced reset. Reports how many mobs and items it removed and how many rooms it skipped. |
| `redit purge all\|mob\|obj\|<name>` | Destroys mobs and items in the room you stand in, with no rules. |

`aedit reset purge` removes only what a reset can bring back, and keeps everything a player might miss:

| Kept | Removed |
|---|---|
| Players, linkdead players, mobs a player is switched into | Mobs whose vnum has a `mob` line somewhere in this area |
| Mobs with no `mob` line in this area (summons, quest mobs, visitors) | Items lying on the floor that no rule keeps |
| Mobs with a player as master, leader or rider | |
| Mobs with the `nopurge` flag or carrying an item that is kept | |
| Player corpses, owned items, items with a global limit, `nopurge` items and containers holding any of those | |

Rooms with a player in them are skipped whole, and immortals count as players here, so the room you stand in is not cleared. Items a removed mob dropped on the way out are judged by the same rules. Saved rooms are written right after the sweep, so a persisted shop or room does not bring the removed things back at the next boot.

## Random weapons

A weapon line can ask for a generated weapon.

| `rand` value | Meaning |
|---|---|
| `normal` | The prototype as written. |
| `rand_stat` | The weapon keeps its names. Its stats are generated. |
| `rand_all` | Names and stats are generated. |

`tier` is the best quality tier the roll may give: 1 is the best, 5 the worst, 3 the default. Setting `rand` on a line that has no tier sets it to 3. For a mob's wielded weapon, `rand` also moves the wear location from `wield` to `sheath` (and back when you set `normal`). The page [Item-Power](Item-Power) explains the tiers.

## Resets in the area file

Each room carries its list in a `<resets>` element, in order. The line kinds are leaf elements:

| OLC kind | Element | Attributes |
|---|---|---|
| mob | `<mob>` | `vnum`, `limit` (world), `maxHere` (room) |
| give | `<give>` | `vnum` |
| equip | `<equip>` | `vnum`, `to` (wear location name) |
| drop | `<drop>` | `vnum` |
| put | `<put>` | `vnum` (one or several, space separated), `in` (container vnum), `limit`, `maxHere` (the fill `count`) |
| void | `<random>` | `minDoor`, `maxDoor` |

Every element may also carry `flags` (`always`, `never`), `rand` and `bestTier`. The room a `mob` or `drop` line belongs to is not stored: it is the room the list sits in. An example, a guard with gear and a filled chest:

```xml
<resets>
  <mob limit="18" maxHere="2" vnum="3060"/>
  <equip to="light" vnum="3365"/>
  <equip to="sheath" vnum="3350"/>
  <drop vnum="3013"/>
  <put bestTier="4" in="3013" limit="0" maxHere="1" vnum="51 52 53 54"/>
</resets>
```

Door states are not reset lines in the file. The state a door returns to at every reset is the exit's `flags` (`closed`, `locked`), see [Area-Format](Area-Format#rooms) and [OLC-Rooms](OLC-Rooms#exits).

## Pitfalls

- A `give` or `equip` placed after a `drop` or `put` line lands on the last mob created, see [Chaining](#chaining).
- A `world` limit of 0 or a `room` limit below 1 creates nothing. Use -1 for "no world limit". The room limit has no such value.
- A `<put>` with several vnums keeps its whole list through `asave` and autosave. The `resets` listing shows the lowest vnum and the others on an `or:` line. `resets search`, `oedit list` and the item search find the line by any of its vnums.
- A mob that is saved with its room is restored at boot from the saved copy. A new `give` or `equip` line will not reach it, and deleting its `mob` line will not remove it: [OLC-Mobiles](OLC-Mobiles#mobs-that-persist).
- The list prints "No Previous Mobile" for a `give` or `equip` with no `mob` line above it, and also for one that follows a `drop` line. The first kind does nothing. The second lands on the last mob created, see [Chaining](#chaining).
- `resets <index> obj ... inside` fails if the container prototype is not of type `container`.
- `resets void` shuffles all six exits. To shuffle only the four compass exits, set `maxDoor="4"` in the area file.
- Door state lines (`D`) can still show in the list format, but the XML does not store them and `resets` cannot create them. Doors reset from the exit flags.
- Testing as an immortal hides the "players in the area" rules: immortals are not counted.
- Limited gear on a mob is not forced by `aedit reset`. It still needs an empty area and the 10 percent roll.

See also: [OLC-Rooms](OLC-Rooms), [OLC-Mobiles](OLC-Mobiles), [OLC-Objects](OLC-Objects), [OLC-Batch-API](OLC-Batch-API), [Area-Format](Area-Format).
