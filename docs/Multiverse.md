![Multiverse](branding/banners/multiverse.png)

# Multiverse

> Realities hosted as whole servers or as worlds on one server, travel by command, portal or shard with gates, per-reality inventories, money, XP and more, read-only and auto-reverting realities. Paper & Folia.

## Features

- **Realities.** Group worlds (or whole servers with Nexus) into realities players travel between.
- **Travel & gates.** Command, portal or shard travel with permission, quest, cost and cooldown requirements.
- **Data scopes.** Inventory, ender chest, XP, health/food and money can each be shared, per reality or per group.
- **Special realities.** Read-only realities and realities that revert player changes on a schedule.

## Requirements

- Paper 1.16.5 through 26.x (Paper), 1.19.4+ (Folia)
- Java 8+ (whatever your server version needs)
- [UniverseCore](https://crew-co.github.io/UniverseSuiteDocs/UniverseCore/)

**Works with (optional):** [Nexus](https://crew-co.github.io/UniverseSuiteDocs/Nexus/), [MarketForge](https://crew-co.github.io/UniverseSuiteDocs/MarketForge/), [QuestWeaver](https://crew-co.github.io/UniverseSuiteDocs/QuestWeaver/), [WorldForge](https://crew-co.github.io/UniverseSuiteDocs/WorldForge/)

## Getting started

1. Install UniverseCore and Multiverse, start once.
2. Define realities in `config.yml`, then `/reality`.

## Commands

| Command | What it does | Permission |
|---|---|---|
| `/reality` (/realities, /mv) | Travel the multiverse | — |
| `/reality travel <id>` | Travel to a reality | `multiverse.travel` |
| `/reality back` | Return to your previous reality | `multiverse.travel` |
| `/reality info` | Details about a reality | — |
| `/reality send <player> <id>` | Send a player to a reality | `multiverse.admin` |
| `/reality item <id> [player]` | Give a travel item | `multiverse.admin` |
| `/reality revert <id>` | Undo player changes now | `multiverse.admin` |
| `/reality reload` | Reload the config | `multiverse.admin` |

## Permissions

| Permission | Default | Grants |
|---|---|---|
| `multiverse.admin` | op | Manage realities |
| `multiverse.bypass` | op | Ignore reality entry requirements |
| `multiverse.travel` | everyone | Travel between realities |

## Configuration

Generated at `plugins/Multiverse/config.yml` on first start. Every option is commented. Errors are listed together at startup and on reload, and a bad reload keeps the previous settings.

??? example "Default config.yml"

    ```yaml
    # Multiverse — realities spread across servers and worlds.
    #
    # List ONLY the realities this server hosts. Every server publishes its own to the shared
    # database, so /reality shows the whole multiverse. A reality can be a whole server or a
    # few worlds on a shared server. Travel teleports locally, or goes through Nexus/Velocity
    # (requires the Nexus module) when the reality lives on another server.
    debug: false

    realities:
      prime:
        display: "<gold>Prime"
        type: prime                # free-form label shown in /reality
        worlds: ["minecraft:overworld", "minecraft:the_nether", "minecraft:the_end"]
        # spawn: "minecraft:overworld:0,80,0"   # optional, defaults to the first world's spawn
      # reality-7:
      #   display: "<aqua>Reality-7"
      #   type: alternate
      #   parent: prime
      #   worlds: ["universe:reality_7"]
      #   travel: { permission: "multiverse.reality7", quest: first_steps, cost: 100, cooldown-seconds: 60 }
      # echo:
      #   display: "<gray>The Echo"
      #   type: echo
      #   parent: prime
      #   worlds: ["universe:echo"]
      #   build: false             # read-only reality
      # sandbox:
      #   display: "<green>Sandbox"
      #   worlds: ["universe:sandbox"]
      #   revert-every: 6h         # player changes are undone on a schedule (30m, 6h, 1d)

    # What follows the player between realities:
    #   shared      — one copy everywhere
    #   per-reality — each reality keeps its own
    #   per-group   — realities in the same group (below) share; others are separate
    # On a network (Nexus), shared/grouped data is synced through the database when players change servers.
    scopes:
      inventory: per-group
      enderchest: shared
      xp: shared
      vitals: per-reality
      money: shared

    groups:
      prime-family: [prime]
      # alternates: [reality-7, reality-12]

    # Step into the box to travel. Coordinates are block corners (inclusive).
    portals: []
    #  - { world: "minecraft:overworld", from: [100, 64, 100], to-corner: [102, 67, 100], reality: reality-7 }

    travel-item:
      material: ECHO_SHARD       # /reality item <id> gives a right-click travel shard
    ```

---
Part of [UniverseSuite](index.md) · [Report a bug](https://github.com/Crew-co/UniverseSuiteDocs/issues) · All rights reserved
