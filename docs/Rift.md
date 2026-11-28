![Rift](branding/banners/rift.png)

# Rift

> Parties and instanced dungeon runs with difficulties, lives, time limits, cooldowns, leaderboards, crash recovery and reconnect grace — single-template or procedurally generated. Needs WorldForge and MythicEncounters.

## Features

- **Instanced runs.** Every party gets its own copy of the dungeon in WorldForge's instance grid.
- **Procedural dungeons.** `layout: procedural` builds a new seeded room tree each run from your room templates.
- **Rules.** Difficulties, lives, time limits, cooldowns, boundary and command lockdown.
- **Recovery.** Survives crashes and lets players reconnect within a grace period.
- **Reality rifts.** With Multiverse, players can open temporary portals to other realities.

## Requirements

- Paper 1.16.5 through 26.x (Paper), 1.19.4+ (Folia)
- Java 8+ (whatever your server version needs)
- [UniverseCore](https://crew-co.github.io/UniverseSuiteDocs/UniverseCore/)
- [WorldForge](https://crew-co.github.io/UniverseSuiteDocs/WorldForge/)
- [MythicEncounters](https://crew-co.github.io/UniverseSuiteDocs/MythicEncounters/)

**Works with (optional):** [MarketForge](https://crew-co.github.io/UniverseSuiteDocs/MarketForge/), [Ascension](https://crew-co.github.io/UniverseSuiteDocs/Ascension/), [Multiverse](https://crew-co.github.io/UniverseSuiteDocs/Multiverse/)

## Getting started

1. Install UniverseCore, WorldForge, MythicEncounters and Rift, start once.
2. `/rift` opens the dungeon browser; the example crypt works immediately.

## Commands

| Command | What it does | Permission |
|---|---|---|
| `/rift` | Instanced dungeons and parties | — |
| `/rift start <dungeon> [difficulty]` | Start a dungeon run with your party | `rift.play` |
| `/rift open <reality> [seconds]` | Tear a rift to another reality | — |
| `/rift seal` | Close your open reality rift | — |
| `/rift key <reality\|*> [player] [amount]` | Give rift keys | `rift.admin` |
| `/rift resetcooldown <player> [dungeon]` | Clear rift cooldowns | `rift.admin` |
| `/rift kick <player>` | Remove a player from their rift | `rift.admin` |
| `/rift leave` | Leave your current rift | — |
| `/rift party [invite <player>\|accept\|leave\|disband]` | Create, invite to or leave a party | — |
| `/rift top <dungeon>` | Fastest clears | — |
| `/rift active` | Runs in progress | `rift.admin` |
| `/rift close <id-prefix\|all>` | End a run | `rift.admin` |
| `/rift reload` | Reload the config | `rift.admin` |

## Permissions

| Permission | Default | Grants |
|---|---|---|
| `rift.admin` | op | Give rift keys and manage rifts |
| `rift.bypass` | op | Use any command / teleport out of a run |
| `rift.open.*` | op | Open rifts to any reality |
| `rift.open.free` | op | Open reality rifts without paying |
| `rift.play` | everyone | Start and join rift dungeons |

## Configuration

Generated at `plugins/Rift/config.yml` on first start. Every option is commented. Errors are listed together at startup and on reload, and a bad reload keeps the previous settings.

??? example "Default config.yml"

    ```yaml
    # Rift — instanced dungeons built on WorldForge (instances) + MythicEncounters (bosses).
    debug: false

    party:
      max-size: 6
      invite-seconds: 60

    # Player-opened rifts to other Multiverse realities (needs the Multiverse module).
    # Players need rift.open.<reality> / rift.open.* or a rift key (/rift key <reality|*>).
    reality-rifts:
      enabled: true
      duration-seconds: 30        # how long the portal stays open
      max-duration-seconds: 120   # cap for /rift open <reality> <seconds>
      cooldown-seconds: 300
      cost: 250                   # 0 = free; keys and rift.open.free skip the cost
      costs:                      # per-reality overrides
        # wasteland: 1000
      radius: 1.4                 # how close you must step to travel
      party-only: true            # only the opener and their /rift party may use it
      respect-requirements: true  # apply the reality's own entry conditions
      max-uses: 0                 # 0 = unlimited while open
      blocked: []                 # realities that can never be opened
      guardian:                   # optional encounter that may guard the rift
        encounter: ""
        chance: 0.0

    # Seconds between clearing a rift and being sent home.
    return-delay-seconds: 15

    # A disconnected player keeps their place this long and is put back in on rejoin (0 = leave at once).
    rejoin-grace-seconds: 60

    # Only these commands work inside a run (so /home, /spawn, /tpa can't skip out with the loot).
    # Players can't walk, pearl or teleport out of their instance either. rift.bypass ignores both.
    allowed-commands: [rift, msg, tell, w, r, reply, sc, staffchat, g, guild, k, skills, asc, quest, bal, balance]

    dungeons:
      crypt:
        display: "<dark_purple>The Forgotten Crypt"
        template: example_crypt       # WorldForge template id
        boss: crypt_lord              # MythicEncounters encounter id
        boss-offset: [16.5, 1.0, 24.5]
        min-party: 1
        max-party: 4
        time-limit-minutes: 20
        cooldown-minutes: 30
        lives: 3
        difficulties:
          normal: { multiplier: 1.0, reward-multiplier: 1.0 }
          hard:
            multiplier: 1.6
            reward-multiplier: 1.8
            permission: rift.hard
            player-effects: { mining_fatigue: 0 }
        rewards:
          money: 400
          xp: { combat: 300 }
          commands: []                # e.g. "give {player} diamond 2" (runs as console)

      # Procedural dungeon: a new layout every run, built from room templates
      # (room-size x room-height x room-size, a doorway centred on all four sides;
      # unused doorways are bricked up). The cata_* rooms are built into WorldForge.
      catacombs:
        display: "<dark_aqua>The Shifting Catacombs"
        boss: crypt_lord
        boss-offset: [8.5, 1.0, 8.5]     # inside the boss room
        min-party: 1
        max-party: 4
        time-limit-minutes: 25
        cooldown-minutes: 45
        lives: 3
        layout:
          type: procedural
          room-size: 16
          room-height: 10
          rooms: 6-10
          max-width: 5
          treasure-chance: 0.5
          templates:
            start: [cata_start]
            normal: [cata_hall_1, cata_hall_2, cata_cross]
            treasure: [cata_treasure]
            boss: [cata_boss]
          door: { width: 3, height: 4, y: 1, wall: DEEPSLATE_BRICKS }
        difficulties:
          normal: { multiplier: 1.0, reward-multiplier: 1.0 }
          hard: { multiplier: 1.7, reward-multiplier: 2.0, permission: rift.hard }
        rewards:
          money: 600
          xp: { combat: 450 }
    ```

---
Part of [UniverseSuite](index.md) · [Report a bug](https://github.com/Crew-co/UniverseSuiteDocs/issues) · All rights reserved
