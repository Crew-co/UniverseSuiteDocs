![MythicEncounters](branding/banners/mythicencounters.png)

# MythicEncounters

> Multi-phase bosses built from reusable mechanics, scaled to party size, with damage-share rewards, personal loot, per-boss cooldowns, kill and speed leaderboards and scheduled world bosses. Paper & Folia.

## Features

- **Phases & mechanics.** Bosses change behaviour at health thresholds using reusable mechanics (shockwaves, summons, pulls, lightning, teleport strikes, shields, potion auras).
- **Party scaling.** Health and damage scale with the number of players fighting.
- **Fair rewards.** Money and XP split by damage dealt; loot is personal so nobody steals drops.
- **World bosses.** Scheduled bosses with announcements; `/bosses` shows what's up next.
- **Leaderboards.** Kills and fastest kills per boss.

## Requirements

- Paper 1.16.5 through 26.x (Paper), 1.19.4+ (Folia)
- Java 8+ (whatever your server version needs)
- [UniverseCore](https://crew-co.github.io/UniverseSuiteDocs/UniverseCore/)

**Works with (optional):** [MarketForge](https://crew-co.github.io/UniverseSuiteDocs/MarketForge/), [Ascension](https://crew-co.github.io/UniverseSuiteDocs/Ascension/), [Relics](https://crew-co.github.io/UniverseSuiteDocs/Relics/)

## Getting started

1. Install UniverseCore and MythicEncounters, start once.
2. `/boss spawn <id>` to try an example boss.

## Commands

| Command | What it does | Permission |
|---|---|---|
| `/bosses` (/worldbosses) | World bosses, leaderboards and your boss stats | — |
| `/bosses top <boss> [kills\|time]` | Leaderboard for a boss | — |
| `/bosses stats` | Your boss kills and best times | — |
| `/encounter` (/boss) | Boss encounters | `encounters.admin` |
| `/boss spawn <id> [difficulty] [world x y z]` | Spawn a boss here (or at coordinates) | `encounters.admin` |
| `/boss info <id>` | Phases, mechanics and rewards of a boss | `encounters.admin` |
| `/boss tp <instance-prefix>` | Teleport to an active boss | `encounters.admin` |
| `/encounter active` | Bosses alive right now | `encounters.admin` |
| `/boss despawn <id-prefix\|all>` | Remove an active boss | `encounters.admin` |
| `/encounter reload` | Reload the config | `encounters.admin` |

## Permissions

| Permission | Default | Grants |
|---|---|---|
| `encounters.admin` | op | Spawn, inspect and despawn bosses |

## Configuration

Generated at `plugins/MythicEncounters/config.yml` on first start. Every option is commented. Errors are listed together at startup and on reload, and a bad reload keeps the previous settings.

??? example "Default config.yml"

    ```yaml
    # MythicEncounters — config-authored boss fights.
    debug: false

    rewards:
      # Players who dealt less than this share of the damage get nothing.
      min-damage-share: 0.05
      # personal: every eligible fighter rolls their own loot straight into their inventory (nobody can steal it).
      # ground: one roll dropped at the arena centre.
      loot-mode: personal

    # Summoned adds: drop normal loot / count as kills for skills & quests?
    adds:
      drop-loot: false
      give-credit: false

    # Top damage dealers shown to participants when a boss dies (0 = off).
    damage-summary: 5

    # Mechanics: aoe, summon, potion-aura, pull, knockback, teleport-strike, lightning, fireball, heal, shield
    #   every: ticks between uses (20 = 1s)   radius / damage / strength
    #   summon: entity, count     potion-aura: effect, amplifier, duration
    #   lightning: count (players struck)    fireball: strength (speed)
    #   heal: strength = % of max health     shield: duration (ticks of invulnerability)
    # aoe and lightning are telegraphed (warning ring / sparks) for telegraph-ticks before they land.
    # enrage: { after-seconds, message } — after that long the boss gets faster, stronger and hits 50% harder.
    encounters:
      crypt_lord:
        display: "<dark_red><b>The Crypt Lord</b>"
        entity: WITHER_SKELETON
        health: 400
        damage: 9
        armor: 8
        scaling: { per-extra-player: 0.35, max-players: 8 }
        boss-bar-color: RED
        arena-radius: 28
        idle-despawn-seconds: 120
        telegraph-ticks: 20
        reward-cooldown-minutes: 0     # each player gets this boss's rewards at most once per N minutes (0 = every kill)
        enrage: { after-seconds: 300, message: "<dark_red><b>The Crypt Lord has grown impatient!</b>" }
        phases:
          - below: 1.0
            mechanics:
              - { type: aoe, every: 120, radius: 5, damage: 5, message: "<gray>The ground cracks…" }
              - { type: summon, every: 240, entity: ZOMBIE, count: 2 }
          - below: 0.5
            message: "<red><b>The Crypt Lord enrages!</b>"
            mechanics:
              - { type: aoe, every: 80, radius: 6, damage: 7 }
              - { type: potion-aura, every: 100, radius: 8, effect: slowness, amplifier: 1, duration: 60 }
              - { type: pull, every: 160, radius: 16, strength: 1.3, message: "<dark_purple>You are dragged toward the Lord!" }
          - below: 0.2
            message: "<dark_red>The Crypt Lord makes a final stand!"
            mechanics:
              - { type: teleport-strike, every: 60, radius: 20, damage: 8 }
              - { type: lightning, every: 140, radius: 20, damage: 6, count: 2, message: "<yellow>The air crackles…" }
              - { type: shield, every: 400, duration: 60, message: "<aqua>Bones knit into a shield!" }
              - { type: summon, every: 160, entity: WITHER_SKELETON, count: 1 }
        rewards:
          money: 750
          xp: { combat: 500 }
          loot:
            - { item: DIAMOND, amount: 3-6, chance: 1.0 }
            - { item: GOLDEN_APPLE, amount: 1-2, chance: 0.6 }
            - { item: NETHERITE_SCRAP, amount: 1, chance: 0.25, unique: true }
            - { item: "relic:crypt_blade", amount: 1, chance: 0.10 }   # needs the Relics module

    # World bosses that spawn on a timer (only one alive per schedule at a time).
    schedules: []
    #  - { encounter: crypt_lord, world: "minecraft:overworld", x: 120, y: 64, z: -340, every-minutes: 180, announce: true }
    ```

---
Part of [UniverseSuite](index.md) · [Report a bug](https://github.com/Crew-co/UniverseSuiteDocs/issues) · All rights reserved
