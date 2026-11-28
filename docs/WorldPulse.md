![WorldPulse](branding/banners/worldpulse.png)

# WorldPulse

> Real-time seasons with temperature and climate (clothing, shelter, heat sources, comfort bands), seasonal crops, harvests and mobs, world events with boss bars, ambient particles and regional ore depletion. Paper & Folia.

## Features

- **Seasons.** Spring, summer, autumn and winter in real time, each with crop growth, storms, effects, particles, harvest bonuses and mob swaps (strays in winter).
- **Temperature & climate.** Air temperature from biome, altitude, season, day/night, rain and shelter; body temperature with clothing and wetness; freezing and heatstroke bands with effects.
- **Greenhouses.** Frost slows crops outside; any roof counts as a greenhouse.
- **World events.** Blizzards, heatwaves, thunderstorms, meteor showers and bountiful harvests with boss bars, surviving restarts.
- **Ore depletion.** Mining one area hard thins its veins; areas recover over time.

## Requirements

- Paper 1.16.5 through 26.x (Paper), 1.19.4+ (Folia)
- Java 8+ (whatever your server version needs)
- [UniverseCore](https://crew-co.github.io/UniverseSuiteDocs/UniverseCore/)

## Getting started

1. Install UniverseCore and WorldPulse, start once.
2. `/season` shows the calendar; `/season temp` explains how warm you are and why.

## Commands

| Command | What it does | Permission |
|---|---|---|
| `/season` (/worldpulse, /wp) | Seasons and world events | — |
| `/season info` | Season, events and ore state as text | — |
| `/season temp` | How warm or cold it is where you stand, and why | — |
| `/season set <spring\|summer\|autumn\|winter>` | Set the current season | `worldpulse.admin` |
| `/season skip` | Jump to the next season | `worldpulse.admin` |
| `/season event <list\|start\|stop> [id] [minutes]` | List, start or stop world events | `worldpulse.admin` |
| `/season depletion [top\|reset <here\|all>]` | Inspect or reset ore depletion | `worldpulse.admin` |
| `/season reload` | Reload the config | `worldpulse.admin` |

## Permissions

| Permission | Default | Grants |
|---|---|---|
| `worldpulse.admin` | op | Set seasons, run events, reset depletion |

## Placeholders

Use these in the UniverseCore sidebar, Automata messages and anything that renders suite placeholders:

- `{events}`
- `{season_day}`
- `{season_display}`
- `{season_left}`
- `{temperature}`
- `{temperature_feel}`
- `{temperature_state}`

## Configuration

Generated at `plugins/WorldPulse/config.yml` on first start. Every option is commented. Errors are listed together at startup and on reload, and a bad reload keeps the previous settings.

??? example "Default config.yml"

    ```yaml
    # WorldPulse — seasons, world events and regional resource depletion.
    debug: false

    season-length-days: 7      # real days per season (spring -> summer -> autumn -> winter)
    worlds: []                 # world keys affected; empty = all overworld-type worlds

    announce:
      season-title: true       # big on-screen title when the season turns
      event-bossbar: true      # boss bar with time left while an event runs

    # growth: crop growth multiplier (<1 slows, >1 can add an extra stage)
    # player-effects: applied every few seconds; optional biome filter (biome keys like snowy_plains)
    # particle: ambient particle shown around players who are outdoors (any data-less particle key)
    # harvest-bonus: chance (0-1) that a fully grown crop drops one extra when harvested
    # spawn-swaps: natural spawns of one mob replaced by another, e.g. { SKELETON: { to: STRAY, chance: 0.5 } }
    seasons:
      spring: { display: "<green>Spring", temperature: 0, growth: 1.25, storm-chance-per-hour: 0.25, particle: cherry_leaves, particle-count: 10 }
      summer:
        display: "<yellow>Summer"
        temperature: 8         # °C added to every biome
        growth: 1.0
        storm-chance-per-hour: 0.05
        spawn-swaps: { ZOMBIE: { to: HUSK, chance: 0.25 } }
        player-effects:
          - { effect: hunger, amplifier: 0, biomes: [desert, badlands, savanna] }
      autumn: { display: "<gold>Autumn", temperature: -3, growth: 0.9, harvest-bonus: 0.25, storm-chance-per-hour: 0.2, particle: spore_blossom_air, particle-count: 8 }
      winter:
        display: "<aqua>Winter"
        temperature: -12
        growth: 0.4
        storm-chance-per-hour: 0.3
        particle: snowflake
        particle-count: 25
        spawn-swaps: { SKELETON: { to: STRAY, chance: 0.6 } }
        player-effects:
          - { effect: slowness, amplifier: 0, biomes: [snowy_plains, snowy_taiga, frozen_peaks, ice_spikes, snowy_slopes, frozen_river] }

    # Events roll every minute in their seasons. cooldown-minutes (default 60) stops one repeating right after it ends.
    events:
      bountiful_harvest: { display: "<green>A Bountiful Harvest", chance-per-hour: 0.08, duration-minutes: 30, seasons: [summer, autumn], growth: 2.0, harvest-bonus: 0.5 }
      blizzard:
        display: "<aqua>A Blizzard"
        chance-per-hour: 0.1
        duration-minutes: 15
        seasons: [winter]
        storm: true
        growth: 0.5
        temperature: -15
        player-effects: [ { effect: slowness, amplifier: 1 } ]
      heatwave: { display: "<red>A Heatwave", chance-per-hour: 0.06, duration-minutes: 25, seasons: [summer], temperature: 12, growth: 0.8 }
      thunderstorm: { display: "<dark_purple>A Great Thunderstorm", chance-per-hour: 0.05, duration-minutes: 10, seasons: [spring, summer], storm: true, lightning-per-minute: 6 }
      meteor_shower: { display: "<light_purple>A Meteor Shower", chance-per-hour: 0.02, duration-minutes: 8, meteor-items: [IRON_NUGGET, GOLD_NUGGET, RAW_IRON, AMETHYST_SHARD] }

    # Mining the same area over and over thins its veins; areas recover over time.
    depletion:
      enabled: true
      threshold: 300          # ores mined in a 128x128 area before losses start
      max-loss: 0.6           # drop-loss chance at 2x threshold
      recovery-per-hour: 30
      blocks: [COAL_ORE, DEEPSLATE_COAL_ORE, IRON_ORE, DEEPSLATE_IRON_ORE, COPPER_ORE, DEEPSLATE_COPPER_ORE, GOLD_ORE, DEEPSLATE_GOLD_ORE, DIAMOND_ORE, DEEPSLATE_DIAMOND_ORE, EMERALD_ORE, DEEPSLATE_EMERALD_ORE, NETHER_GOLD_ORE, NETHER_QUARTZ_ORE, ANCIENT_DEBRIS]

    # Temperature & climate. Air temperature comes from the biome (colder up high), the season and
    # events above, day/night, rain, shelter and nearby blocks. Each player's body temperature drifts
    # toward it, adjusted by clothing and being wet. Bands below apply effects (and optional damage).
    # Placeholders: {temperature} {temperature_feel} {temperature_state}. /season temp explains it.
    climate:
      enabled: true
      unit: C                  # C or F (display only; config numbers are always °C)
      comfort: { min: 8, max: 30 }
      adapt-rate: 0.25         # how fast the body follows the air (per 5s); 1 = instantly
      wet-seconds: 60          # stay soaked this long after rain/water
      air:
        day-night-swing: 6     # colder at night under open sky
        rain: -4
        thunder: -6
        in-water: -3
        wet: -5                # while soaked, unless it's already hot
        shelter: 0.5           # under a roof, move this fraction toward 'indoor'
        indoor: 18
        nether: 45
        end: -10
      source-radius: 3         # blocks around the player that warm/cool them (lit furnaces/campfires only)
      sources: { CAMPFIRE: 8, SOUL_CAMPFIRE: 6, FIRE: 8, SOUL_FIRE: 6, LAVA: 12, MAGMA_BLOCK: 4, FURNACE: 3, BLAST_FURNACE: 3, SMOKER: 3, TORCH: 1, LANTERN: 1, ICE: -2, PACKED_ICE: -3, BLUE_ICE: -4, SNOW_BLOCK: -1, POWDER_SNOW: -2 }
      armor:
        warmth: { LEATHER: 3, CHAINMAIL: 1, IRON: 1, GOLDEN: 1, COPPER: 1, DIAMOND: 1.5, NETHERITE: 2 }   # per piece, only when cold
        heat: { CHAINMAIL: 0.5, IRON: 1.5, GOLDEN: 1.5, COPPER: 1.5, DIAMOND: 1, NETHERITE: 2 }             # per piece, only when hot
      crops:
        freeze-below: 0        # crops in air below this grow at freeze-growth (a roof counts as a greenhouse)
        freeze-growth: 0.3
        scorch-above: 42
        scorch-growth: 0.5
      bands:
        freezing: { below: -10, display: "<blue>Freezing", damage: 1.0, effects: [ { effect: slowness, amplifier: 1 }, { effect: mining_fatigue, amplifier: 0 } ] }
        cold: { below: 2, display: "<aqua>Cold", effects: [ { effect: slowness, amplifier: 0 } ] }
        chilly: { below: 8, display: "<dark_aqua>Chilly" }
        warm: { above: 30, display: "<yellow>Warm" }
        hot: { above: 38, display: "<gold>Hot", effects: [ { effect: hunger, amplifier: 0 } ] }
        scorching: { above: 46, display: "<red>Scorching", damage: 1.0, effects: [ { effect: hunger, amplifier: 1 }, { effect: weakness, amplifier: 0 } ] }
    ```

---
Part of [UniverseSuite](index.md) · [Report a bug](https://github.com/Crew-co/UniverseSuiteDocs/issues) · All rights reserved
