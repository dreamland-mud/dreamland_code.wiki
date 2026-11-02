> **TL;DR:** A spell or skill keeps its configuration in world XML and its logic in Fenia hooks: `run<Target>`, `preRun<Target>` and `apply<Target>` for spells, `run`, `preRun` and `apply` for skill commands. A hook that exists replaces the C++ body completely. Inside a hook the cast is `this`, so `ch`, `vict`, `level` and `dam` are in scope without parameters.
> **Use when:** you write or change a spell, a skill command or an affect, give a temporary skill, or change how well a skill is known.
> **Source of truth:** `dreamland_code/plug-ins/skills_impl/feniaskillaction.cpp`, `defaultspell.cpp`, `defaultskillcommand.cpp`, `plug-ins/feniaroot/feniaspellext.cpp`, `skillwrapper.cpp`, `plug-ins/loadsave/affects.cpp`, `dreamland_world/generic-skills/*.xml`, `dreamland_fenia_public/spell/armor/runVict`, `skillcommand/camp/run`
> **Verified:** 2026-11-02 against dreamland_code 88da8302, dreamland_world 43880467, dreamland_fenia_public c28874b. Private script repositories were read for behaviour only.

Strings in the examples are English for readability. In shipped scripts the source string is Russian and EN/UA come from the translation catalog, see [L10n-Fenia](L10n-Fenia).

## How the engine calls the hooks

### Spells

The cast chooses the hook from the kind of target the caster gave:

| Cast target | Run hook | Pre-run hook | Apply hook |
|---|---|---|---|
| a character | `runVict` | `preRunVict` | `applyVict` |
| an item | `runObj` | `preRunObj` | `applyObj` |
| a room | `runRoom` | `preRunRoom` | `applyRoom` |
| a free argument (no target object) | `runArg` | `preRunArg` | `applyArg` |
| an exit | `run` | `preRun` | `apply` |

Which kinds are possible comes from the `<target>` flags in the spell's XML. `bless` lists `char_room obj_inv obj_equip obj_room`, so `c bless sword` calls `runObj` and `c bless` or `c bless <name>` calls `runVict`.

- **`run<Target>`:** if the hook exists, the engine calls it and does **not** run the C++ body, even when the hook is empty. Define only the target kinds you handle. The rest still use the C++ code.
- **`preRun<Target>`:** called before the cast. Returning `false` vetoes the cast. A missing hook, or one that returns nothing, lets the cast go on.
- **`apply<Target>`:** applies the effect to the target. The hook's boolean result is handed back to the caller of `apply`.
- **Return value of `run`** is ignored.
- **Exceptions.** An exception inside a hook is logged and the hook still counts as having handled the cast. The caster sees nothing happen. A thrown "victim is dead" or "caster is dead" ends the spell cleanly. See [Fenia-Gotchas](Fenia-Gotchas).

### Skill commands

Skills with a command (`dirt`, `steal`, `camp`) run in this order:

1. The engine checks that the skill is usable and parses the arguments according to the `<argtype>` in the skill's `<command>` block. A failure prints the error and stops.
2. `preRun`, if defined. Returning `false` stops the command before anything is spent. Put eligibility checks here.
3. Mana and move costs are checked and **charged**, then the wait is set to the skill's beats.
4. `run`, if defined. If it exists the C++ body does not run. Otherwise the C++ body runs.
5. A skill with a fighting target marks the character as fighting.

`apply(ch, victim, level)` is a separate hook for code paths that perform the skill without the command, such as a defence triggered during a blow. It must return a boolean. Returning an object throws on every successful call. Call it with `.Skill("name").apply(ch)` and omit the victim when there is none. Passing `null` explicitly throws `(measured live)`.

With a non-empty `argtype` (`char_room`, `char_fight`, `obj_here`, and so on) `vict` or `obj` is already resolved and a failed lookup has already printed the error. Without one, read `argAll`, `argOne`, `argTwo`.

Registering the hooks is done by assigning to the wrapper:

```javascript
.Spell("bless").runObj = function() { ... }
.SkillCommand("camp").run = function() { ... }
.AffectHandler("poison").onUpdateChar = function(ch, af) { ... }
```

`skedit` opens the right template: `fenia runVict`, `fenia preRun`, `fenia run`, `fenia <trigger> clear`. The script gets the subject `spell/<name>/<hook>`, `skillcommand/<name>/<hook>` or `affect/<name>/<trigger>`.

## The spell context

Inside `run`, `preRun` and `apply`, `this` is a context object. The names below resolve without a prefix.

| Name | Meaning |
|---|---|
| `ch` | the caster |
| `vict`, `victim` | target character (`runVict`). You may assign to it to change the target. |
| `obj` | target item (`runObj`) |
| `room` | target room. **Null in `runVict` and `runObj`.** Use `ch.in_room` there. |
| `arg` | target string (`runArg`) |
| `door`, `extraExit`, `doorOrExtraExit` | exit targets |
| `level` | spell level of this cast |
| `dam` | current damage. Pre-filled before your hook starts. |
| `state` | a fresh struct per cast for temporary values |
| `skill`, `spell` | the skill and spell wrappers |
| `sect`, `sector` | sector name of the caster's room |
| `rel` | the caster's religion, or a random god for an unbeliever |

Methods, from `feniaspellext.cpp`:

| Method | Does |
|---|---|
| `msgChar(fmt, ...)` | message to the caster |
| `msgVict(fmt, ...)` | message to the victim |
| `msgNotVict(fmt, ...)` | message to everyone except caster and victim |
| `msgRoom(fmt, ...)` | message to everyone except the caster |
| `msgAll(fmt, ...)` | message to everyone in the room |
| `msgArea(fmt, ...)` | message to the rest of the area |
| `calcDamage()` | recompute `dam` from `level` and the `<tier>` in the skill XML. The tier itself is not readable from scripts. |
| `savesSpell([damtype, damflags])` | halve `dam` if the victim saves. Returns whether it saved. |
| `damage([damtype, damflags])` | deal `dam` to `vict`. The damage type defaults to the spell's. |
| `damageRoom(fn)` | call `fn` for everyone in the room who is not protected from the spell. `vict` is set to each in turn. |
| `damageItems(fn)` | call `fn` for each item the victim carries or wears. `obj` is set to each in turn. |
| `groupCast(fn)` | call `fn` for each group member in the room who is not protected |
| `checkDispel(skill)` | try to strip the named affect from the victim |
| `applyPenalty()` | take health, mana and moves on success |
| `effectBlind()`, `effectCurse()` | apply blindness or a curse to the victim |
| `isWater()`, `isNature()`, `isOutside()`, `hasWaterParticles()`, `hasDust()`, `hasParticles()` | environment checks for the caster's room |
| `graveFind()`, `graveOwner()`, `graveDestroy()` | the vampire grave in the room |
| `yellPanic()` | the new victim calls for help |
| `wait(seconds)`, `waitSameRoom(seconds)` | pause the hook |
| `start(fn, args...)` | start a new thread. Works only in a spell hook. |

The message functions take the format first. In the format, **argument 1 is the caster and argument 2 is the target** (the victim, else the item, else the room, else the string). Your own arguments are numbered from 3. `%1$^C1` is the caster's name with a capital, `%2$C4` the victim in the accusative. Messages written with `._()` are rendered in each reader's language. The placeholder language is on [Output-Format](Output-Format).

Points that cause most spell bugs:

- `dam` is already computed when the hook starts (`createContext` calls `calcDamage` for every Fenia spell), which is why many spells end in a bare `damage()`. `damageRoom` recomputes `dam` before each victim and overwrites yours. Put a roll you want to keep in `state` and copy it to `dam` inside the callback. If the spell has no `<tier>` in its XML, `dam` is 0, silently. On a spell implemented in C++, `<tier>` is documentation only.
- A callback passed to `damageRoom` or `damageItems` is a plain `function() {}` and captures nothing. Reach outer values through `state`. A callback that reads an outer local throws on the first victim and skips everyone after that.
- A helper called as `.Spell("x").helper(...)` gets the spell wrapper as `this`, not the context. It has `skill` but no `ch`, `obj` or `level`. Pass every actor as a parameter.
- `start(fn)` works only inside a spell hook. In a helper the same word resolves to a method of the surrounding object.

## Examples

A single-target buff, based on the shipped one in `dreamland_fenia_public/spell/armor/runVict` and simplified. It refuses when already affected, prints a message to the target and the room, then builds an affect:

```javascript
.Spell("armor").runVict = function() {
    if (vict.isAffected(skill.name)) {
        ch.act(._("%1$^C1 is already protected by armor."), vict);
        return;
    }

    vict.act(._("Magical armor surrounds you."));
    vict.recho(._("Magical armor surrounds %1$^C4."), vict);

    var af; af = .Affect();
    af.type      = skill.name;
    af.level     = level;
    af.duration  = 7 + level / 6;
    af.location  = .tables.apply_flags.ac;
    af.modifier  = -1 * level * 5 / 12;
    vict.affectAdd(af);
}
```

An area spell, as an illustration. It keeps the roll in `state`, uses `damageRoom`, and uses the luck-aware roll for the side effect:

```javascript
.Spell("earthquake").runRoom = function() {
    msgChar(._("The ground shakes under your feet!"));
    msgRoom(._("%1$^C1 makes the ground shake."));

    damageRoom(function() {
        if (vict.flying)
            return;

        if (vict.in_room.sector_type == .tables.sector_table.mountain)
            dam = dam * 4;

        damage();

        if (.tmp.chance(skill.effective(ch) / 2, ch)) {
            vict.wait = 2 * 12;     // pulses, 6 seconds
            vict.position = .tables.position_table.rest;
        }
    });
}
```

A shipped skill command (`dreamland_fenia_public/skillcommand/camp/run`). It checks, rolls, trains the skill, then delegates the effect to `apply`, which the same file defines on the skill command:

```javascript
.SkillCommand("camp").run = function() {
    if (ch.isAffected(skill.name)) {
        ch.act(._("You cannot make camp yet, wait a little."));
        return;
    }
    if (!.chance(skill.effective(ch))) {
        ch.act(._("You try to make camp but fail."));
        skill.improve(ch, false);
        return;
    }
    skill.improve(ch, true);
    skill.apply(ch);
}
```

`wait` and `cooldown` for a skill command: the engine has already set the wait from the skill's beats before `run` starts. `cooldown(duration)` (command context) puts a cooldown affect on the character.

## Temporary skills

A script can grant a skill the character's profession does not have, for as long as an item is worn or for a number of days.

```javascript
if (.Skill("dodge").giveTemporary(ch, 75)) {
    ch.act(._("You feel quick and nimble."));
}
.Skill("dodge").giveTemporary(ch, 100, 3);   // learned 100%, for 3 world days
.Skill("dodge").removeTemporary(ch);
```

- `giveTemporary(ch[, learned[, days[, origin]]])` defaults to 75% and no expiry. It returns `false` and does nothing when the skill is already known, permanently or temporarily. So a second copy of an item grants once and stays silent.
- `removeTemporary(ch[, origin])` removes only what was granted with that origin. It is safe to call without checks.
- `skill.available(ch)` says whether the character may have the skill at all. `skill.usable(ch)` says whether it can be used now. `skill.learned(ch[, percent])` reads or sets the learned percent.

## Affects that change how well skills are known

An affect on a player can add to the known percent of skills, or to their level.

| `af.location` | Effect |
|---|---|
| `.tables.apply_flags.learned` | adds to how well a skill is known (capped at 100) |
| `.tables.apply_flags.level` | adds to the level of skills (all, one group, or one skill) |
| `.tables.apply_flags.slevel` | adds to the level of **cast** spells only |

Scope comes from `af.where` and `af.global`: with `where = affwhere_flags.skills`, `global` is a space-separated list of skill names. With `affwhere_flags.skill_groups` it is a list of group names. With neither, `learned` and `level` apply to everything. Non-players ignore these. A bonus does not teach a skill the character does not have.

```javascript
var af; af = .Affect();
af.type     = "clumsiness";
af.location = .tables.apply_flags.learned;
af.modifier = -50;
af.where    = .tables.affwhere_flags.skills;
af.global   = "dodge parry 'enhanced damage'";
af.duration = 10;
af.level    = ch.level;
ch.affectAdd(af);
```

For items, `oedit` has the same effects: `addaffect learned <mod> skills|skill_groups <name>` and `addaffect level <mod> [skills|skill_groups <name>]`, see [OLC-Objects](OLC-Objects).

**An affect keeps one bitvector slot.** A second `af.bitvector(table, flags)` call on the same `Affect` replaces the first. To set flags in two tables, call `affectAdd` once per table and reuse the same `af`. Several flags in one table go in one string, separated by spaces.

## Skill kinds and where they are configured

| Kind | World data folder | Code |
|---|---|---|
| class skills and spells | `generic-skills` | `plug-ins/groups` |
| clan skills | `clan-skills` | `plug-ins/clan` |
| ancient languages | `languages` | `plug-ins/languages` |
| craft skills | `craft-skills` | `plug-ins/craft` |
| card skills | `card-skills` | `plug-ins/cards` |

A skill file can hold a `<spell>` block (`target`, `damtype`, `position`, `type`, `flags`, `tier`), a `<command>` block (`argtype`, `order`, `position`, the command names) and an `<affect>` block. A skill whose only job is to give an affect a name needs no spell or command.

A skill's help id doubles as the id of its handler, so never delete or move a skill's help node. Hide a skill by raising its level instead `(unverified)`.

## See also

- [Fenia-Triggers](Fenia-Triggers)
- [Fenia-Gotchas](Fenia-Gotchas)
- [OLC-Other-Editors](OLC-Other-Editors)
- [Output-Format](Output-Format)
- [Item-Power](Item-Power)
