![WorldForge](branding/banners/worldforge.png)

# WorldForge

> Per-world rules (PvP, flags, game rules, time/weather locks, borders, entry permissions), structure templates you save in-game, and a Folia-safe instance grid used by dungeons and arenas.

## Features

- **World profiles.** Per world: PvP, difficulty, game rules, locked time or weather, world border, entry permission with a custom deny message.
- **Flags.** Block break/place, mob spawning, explosions, PvP damage (arrows and TNT included), fire spread, item drops, hunger, fall damage, crop trampling, elytra and ender pearls. `worldforge.bypass` ignores them.
- **Templates.** Select two corners with `/wf pos1` and `/wf pos2`, save with `/wf save <id>`. Templates are standard Structure Block files.
- **Instance grid.** Dungeon runs and arenas are pasted into far-apart cells so each runs in its own Folia region. Cells are cleared after use, recovered after a crash, and released automatically if an addon forgets one.
- **Built-in examples.** Generates a ready-to-use crypt dungeon and six catacomb rooms on first start, used by Rift's example dungeons.

## Requirements

- Paper 1.16.5 through 26.x (Paper), 1.19.4+ (Folia)
- Java 8+ (whatever your server version needs)
- [UniverseCore](https://crew-co.github.io/UniverseSuiteDocs/UniverseCore/)

## Getting started

1. Install UniverseCore and WorldForge, start once.
2. Edit `profiles:` in `plugins/WorldForge/config.yml` to set rules per world (keys are world keys like `minecraft:overworld`).
3. `/wf reload` applies the changes.

## Commands

| Command | What it does | Permission |
|---|---|---|
| `/worldforge` (/wf) | World management | `worldforge.admin` |
| `/worldforge status` | Status in chat | `worldforge.admin` |
| `/worldforge worlds` | List loaded worlds and their profiles | `worldforge.admin` |
| `/wf tp <world>` | Teleport to a world's spawn | `worldforge.admin` |
| `/wf create <name> [void\|flat\|normal]` | Create a world (Paper only) | `worldforge.admin` |
| `/worldforge instances` | List active instances | `worldforge.admin` |
| `/wf alloc <template>` | Allocate a test instance | `worldforge.admin` |
| `/wf visit <id-prefix>` | Teleport into an active instance | `worldforge.admin` |
| `/worldforge pos1` | Set selection corner 1 to where you stand | `worldforge.admin` |
| `/worldforge pos2` | Set selection corner 2 to where you stand | `worldforge.admin` |
| `/wf save <id> [entities]` | Save your selection as a template (spawn = where you stand, if inside) | `worldforge.admin` |
| `/wf release <id-prefix\|all>` | Release instance(s) | `worldforge.admin` |
| `/worldforge reload` | Reload config and re-apply profiles | `worldforge.admin` |

## Permissions

| Permission | Default | Grants |
|---|---|---|
| `worldforge.admin` | op | Manage worlds, instances and templates |
| `worldforge.bypass` | op | Ignore world profile rules |

## Configuration

Generated at `plugins/WorldForge/config.yml` on first start. Every option is commented. Errors are listed together at startup and on reload, and a bad reload keeps the previous settings.

??? example "Default config.yml"

    ```yaml
    # WorldForge — world profiles, templates and the instance grid.
    debug: false

    # Instances (dungeon runs, arenas…) are pasted into cells of a grid far from
    # normal play. On Folia each cell is its own region, so instances tick in parallel.
    instance-grid:
      # World key hosting the grid. On Folia, use a world that exists at startup
      # (Folia cannot create worlds from plugins).
      world: "minecraft:overworld"
      origin-x: 2000000
      origin-z: 2000000
      y: 100
      # Blocks between cell origins. Keep >= 512 on Folia so cells never share a region.
      spacing: 1024
      columns: 32
      max-cells: 256
      # Layers cleared per tick when an instance is released (higher = faster, more lag).
      clear-layers-per-tick: 2
      # Instances older than this are released automatically, in case an addon crashed and forgot one (0 = never).
      max-age-minutes: 240

    # Built in (generated into templates/ on first start, always available):
    #   example_crypt                     - Rift's "crypt" dungeon, 33x12x33
    #   cata_start, cata_hall_1, cata_hall_2, cata_cross, cata_treasure, cata_boss
    #                                     - Rift's procedural "catacombs" rooms, 16x10x16
    # Delete a generated .nbt to regenerate it, or edit it with a Structure Block.
    # Defining an id here overrides the built-in entry.
    templates:
      example_crypt:
        structure: templates/example_crypt.nbt
        # Spawn point relative to the paste origin.
        spawn: [3.5, 1.0, 3.5]
        clear-padding: 2

    # Per-world rules, applied on startup, /wf reload and world load. Keys are world
    # keys (recommended — names are obsolete on 26.x) or legacy world names.
    #   time:    lock the clock — day, noon, sunset, night, midnight, sunrise or 0-23999
    #   weather: lock the weather — clear, rain, thunder
    #   flags:   block-break, block-place, mob-spawning, explosions, pvp-damage (incl. arrows/TNT),
    #            fire-spread, item-drop, hunger, fall-damage, crop-trample, elytra, ender-pearls
    #            (false = blocked; worldforge.bypass ignores)
    #   border:  size (diameter in blocks) and optional center: [x, z]
    profiles:
      "minecraft:overworld":
        pvp: true
        difficulty: normal
        game-rules:
          keep_inventory: false
        flags:
          block-break: true
          block-place: true
          mob-spawning: true
          explosions: true
          pvp-damage: true
          fire-spread: true
          item-drop: true
          hunger: true
          fall-damage: true
          crop-trample: true
          elytra: true
          ender-pearls: true
        entry-permission: ""
        deny-message: "<red>You don't have access to that world."
        # time: noon
        # weather: clear
        # border:
        #   size: 20000
        #   center: [0, 0]

    # Worlds to create at startup (Paper only — ignored on Folia).
    worlds: {}
    #  arena:
    #    environment: NORMAL     # NORMAL | NETHER | THE_END
    #    generator: void         # void | flat | default
    #    seed: 12345
    ```

## FAQ

**Can it create worlds?**

On Paper, yes (`/wf create` and `worlds:` in config). Folia can't create worlds from plugins, so instances use cells of an existing world there.

---
Part of [UniverseSuite](index.md) · [Report a bug](https://github.com/Crew-co/UniverseSuiteDocs/issues) · All rights reserved
