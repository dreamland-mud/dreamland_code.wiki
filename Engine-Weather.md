> **TL;DR:** Weather runs per climate region. Each region has its own pressure and sky, drifts once a tick on the month table plus its own offset, and is pulled a little toward its neighbours' pressure. Areas map to regions in `weather/regions.json`, unlisted areas fall into the default region. A `none` region has no weather at all.
> **Use when:** you read or change the sky from Fenia, add an area to a climate, tune storm frequency, or wonder why it snows in one town and not another.
> **Source of truth:** `plug-ins/updates/weather.cpp`, `plug-ins/updates/weather.h`, `dreamland_world/weather/regions.json`, `plug-ins/feniaroot/root.cpp` and `roomwrapper.cpp` (Fenia bindings).
> **Verified:** 2026-12-13 against dreamland_code 000b99f2, dreamland_world 6a7d8e3b

## Regions

`weather/regions.json` lists the regions. Each entry has:

| Field | Meaning |
|---|---|
| `id` | region key, what `room.weatherRegion` returns |
| `name` | `en`/`ru`/`ua` display name, shown by the `weather` command and the web widget |
| `climate` | `cold`, `normal`, `hot` or `none` |
| `offset` | pressure offset added to the month table. Lower means stormier |
| `neighbours` | region ids whose pressure pulls on this one (fronts) |
| `areas` | area file names (`solace.are`) that belong to the region |
| `default` | `true` on exactly one region. Every unlisted area belongs to it |

The top-level `front` sets the pull: each tick a region moves `1/front` of the way to its neighbours' mean pressure. `0` turns fronts off. The `_doc` field in the file carries the current tuning notes.

The default region's state is the engine's old global `weather_info`, so code that still reads the global sees the default region. Other regions keep their state in core, so a plugin reload or a config reload keeps the weather as it is. A region added later starts from this month's average pressure.

## Climate

| Climate | Snow | Notes |
|---|---|---|
| `cold` | winter months plus Long Shadows, Total Darkness and Great Battles | low offset, storms more often |
| `normal` | winter months | |
| `hot` | never, winter brings rain | high offset, storms rare |
| `none` | never | no weather: the sky stays clear, no messages, `weather` says the weather never changes here |

`weather_snows(region)` answers the snow question. `weather_visible(room)` is false in a `no_weather` room or a `none` region.

## The tick

`weather_update()` runs on the tick (see [Engine-Time-and-Pulses](Engine-Time-and-Pulses)):

1. Every region with weather drifts its pressure on the month table plus its offset.
2. Fronts pull neighbours together, all from one snapshot.
3. Each region turns its own sky (clear, cloudy, rain, thunderstorm) on its pressure and broadcasts the change from `config/weather.xml` to outdoor players in that region only, each in their own language.

A boot never opens in a storm: the first sky is at worst rain.

## Fenia

| Expression | What it gives |
|---|---|
| `room.sky` | sky over the room's region, 0 clear, 1 cloudy, 2 rain, 3 thunderstorm. Writable: it changes the whole region |
| `room.weatherRegion` | the room's region id |
| `.sky` | sky of the default region only. Prefer `room.sky` |
| `.weatherRegions` | List of all region ids |
| `.weatherRegionInfo(id)` | Map: `id`, `nameEn`/`nameRu`/`nameUa`, `climate`, `offset`, `sky`, `mmhg`, `mmhgChange`, `snowSeason`, `neighbours`, `isDefault`. `null` for an unknown id |

`control weather` writes `room.sky` and tells every awake outdoor player in the caster's region. It refuses in a `none` region. The harbourmaster's forecast reads `.weatherRegionInfo` of the neighbours to warn about a storm brewing next door.

## Players see

The `weather` command adds a line naming the region. The web client weather widget (`w.m` in [Client-Web-Protocol](Client-Web-Protocol)) starts with the region name: `The North: cloudy, warm wind`.

## Adding an area

Put its file name into the right region's `areas`, then reload the config (no reboot). An area created later by OLC is mapped on the next tick. An area listed in a region but missing from the world logs a warning.
