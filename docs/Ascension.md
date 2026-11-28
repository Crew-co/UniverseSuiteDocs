![Ascension](branding/banners/ascension.png)

# Ascension

> Config-driven skills with XP curves, classes, level perks, abilities, skill trees with a GUI, prestige, level rewards and rank XP boosts — with real anti-farm protection. Paper & Folia.

## Features

- **Skills your way.** Define skills, what gives XP (mining, combat, crafting, fishing…), XP curves and level caps in config.
- **Classes & perks.** Classes with stat perks per level (attributes), class change cost, skill trees with a GUI (`/asc tree`).
- **Abilities.** Active abilities triggered by command or sneak + right-click with a trigger item.
- **Prestige & rewards.** Prestige to reset for bonuses; level rewards (money, items, commands) that are only ever paid once.
- **Anti-farm.** No XP from placed blocks, spawners, AFK, craft loops or creative mode.
- **Rank boosts.** `ascension.multiplier.<n>` gives donors or ranks an XP multiplier.

## Requirements

- Paper 1.16.5 through 26.x (Paper), 1.19.4+ (Folia)
- Java 8+ (whatever your server version needs)
- [UniverseCore](https://crew-co.github.io/UniverseSuiteDocs/UniverseCore/)

**Works with (optional):** [Nexus](https://crew-co.github.io/UniverseSuiteDocs/Nexus/)

## Getting started

1. Install UniverseCore and Ascension, start once.
2. Review skills and XP sources in `plugins/Ascension/config.yml`.
3. Players use `/skills` and `/asc`.

## Commands

| Command | What it does | Permission |
|---|---|---|
| `/skills` | Show skill levels | — |
| `/skills top <skill\|total>` | Leaderboard | — |
| `/ascension` (/asc) | Classes, abilities and prestige | — |
| `/asc boost <multiplier> [minutes] \| /asc boost off` | Server-wide XP boost | `ascension.admin` |
| `/asc info <player>` | A player's class, levels and tree nodes | `ascension.admin` |
| `/asc give <player> <skill> <xp>` | Give exact XP (no multipliers) | `ascension.admin` |
| `/asc reset <player> <skill\|all> confirm` | Reset levels and trees | `ascension.admin` |
| `/asc rewards [skill]` | Upcoming level rewards | — |
| `/asc class [id]` | View or choose your class | — |
| `/asc tree [skill]` | Open the skill-tree GUI | — |
| `/asc prestige <skill>` | Reset a maxed skill for a permanent XP bonus | — |
| `/asc ability <id>` | Activate an ability | — |
| `/ascension abilities` | List abilities | — |
| `/asc setlevel <player> <skill> <level>` | Set a player's skill level | `ascension.admin` |
| `/ascension reload` | Reload the config | `ascension.admin` |

## Permissions

| Permission | Default | Grants |
|---|---|---|
| `ascension.admin` | op | Give XP, set levels, reset, boosts, reload |
| `ascension.bypasscooldown` | op | Change class without waiting |

## Placeholders

Use these in the UniverseCore sidebar, Automata messages and anything that renders suite placeholders:

- `{skill_progress}`
- `{skill_xp}`
- `{xp_boost}`

## Configuration

Generated at `plugins/Ascension/config.yml` on first start. Every option is commented. Errors are listed together at startup and on reload, and a bad reload keeps the previous settings.

??? example "Default config.yml"

    ```yaml
    # Ascension — config-driven RPG progression.
    debug: false

    max-level: 100
    # exponential: base * factor^(level-1) | linear: base + step*(level-1) | table: values: [..]
    xp-curve:
      type: exponential
      base: 100
      factor: 1.08

    # Sources: block-break, harvest (fully grown crops), entity-kill, fish, craft.
    # Keys are material / entity type names; "*" matches anything else.
    skills:
      mining:
        display: "<gray>⛏ Mining"
        sources:
          block-break: { STONE: 0.5, DEEPSLATE: 0.8, COAL_ORE: 5, IRON_ORE: 8, DEEPSLATE_IRON_ORE: 9, GOLD_ORE: 10, DIAMOND_ORE: 30, DEEPSLATE_DIAMOND_ORE: 32, ANCIENT_DEBRIS: 60 }
      woodcutting:
        display: "<#8b5a2b>🪓 Woodcutting"
        sources:
          block-break: { OAK_LOG: 3, SPRUCE_LOG: 3, BIRCH_LOG: 3, JUNGLE_LOG: 3, ACACIA_LOG: 3, DARK_OAK_LOG: 3, CHERRY_LOG: 3, MANGROVE_LOG: 3 }
      farming:
        display: "<green>🌾 Farming"
        sources:
          harvest: { WHEAT: 3, CARROTS: 3, POTATOES: 3, BEETROOTS: 3, NETHER_WART: 4, "*": 2 }
      combat:
        display: "<red>⚔ Combat"
        sources:
          entity-kill: { ZOMBIE: 10, SKELETON: 10, SPIDER: 10, CREEPER: 15, ENDERMAN: 20, WITCH: 25, BLAZE: 25, WITHER_SKELETON: 40, WARDEN: 500, ENDER_DRAGON: 2000 }
      fishing:
        display: "<aqua>🎣 Fishing"
        sources:
          fish: { "*": 12 }
      crafting:
        display: "<yellow>⚒ Crafting"
        sources:
          craft: { "*": 1 }

    classes:
      warrior:
        display: "<red>Warrior"
        xp-multipliers: { combat: 1.25 }
        attributes: { max_health: 4, attack_damage: 1 }
      miner:
        display: "<gray>Miner"
        xp-multipliers: { mining: 1.25 }
        attributes: { block_break_speed: 0.15 }
      ranger:
        display: "<green>Ranger"
        xp-multipliers: { woodcutting: 1.15, fishing: 1.15 }
        attributes: { movement_speed: 0.01 }
    class-change-cooldown-hours: 24
    class-change-cost: 0        # money to switch class (the first pick is always free)

    # Permanent attribute bonuses unlocked at skill levels (attribute keys, e.g. max_health).
    perks:
      combat:
        25: { attributes: { max_health: 2 }, message: "<gold>Combat perk: <white>+1 heart" }
        50: { attributes: { attack_damage: 1 } }
      mining:
        25: { attributes: { block_break_speed: 0.1 } }

    prestige:
      min-level: 100
      xp-bonus-per-prestige: 0.05

    # Activatable abilities (/asc ability <id>, the /asc GUI, or the hotkey).
    # effects: effect-key: [amplifier, duration-ticks]
    # trigger: items that fire the ability on sneak + right-click ("*_PICKAXE", "DIAMOND_*", "TRIDENT").
    abilities:
      haste_burst: { skill: mining, unlock-level: 20, cooldown: 120, effects: { haste: [1, 200] }, trigger: ["*_PICKAXE"] }
      berserk:     { skill: combat, unlock-level: 30, cooldown: 180, effects: { strength: [0, 160], speed: [0, 160] }, trigger: ["*_SWORD", "*_AXE"] }

    anti-farm:
      ignore-player-placed-blocks: true
      ignore-spawner-mobs: true     # also trial spawners and spawn eggs
      ignore-creative: true         # no XP in creative/spectator
      afk-minutes: 5                # no XP after this long without moving or looking around (0 = off)
      # Crafts that can be undone (ingot <-> block…) would be an endless XP loop. Globs like "*_BLOCK".
      craft-blacklist: ["*_BLOCK", "*_INGOT", "*_NUGGET", "HAY_BLOCK", "WHEAT", "BONE_MEAL", "SLIME_BALL", "HONEY_BOTTLE", "DRIED_KELP", "REDSTONE", "LAPIS_LAZULI", "EMERALD", "DIAMOND", "COAL", "RAW_IRON", "RAW_GOLD", "RAW_COPPER", "SNOWBALL", "MELON_SLICE", "NETHERITE_SCRAP"]

    # Rank XP multipliers: give players the permission ascension.multiplier.<n> (e.g. ascension.multiplier.1.5).

    # Level rewards. Use a level number or every-<n>. Paid once ever unless repeat: true (then again after prestige).
    # commands run from console: {player} {uuid} {skill} {level}
    rewards:
      mining:
        10: { money: 250, message: "<gold>Mining 10 reward: <white>250 coins" }
        50: { items: { DIAMOND_PICKAXE: 1 }, message: "<gold>Mining 50: a diamond pickaxe!" }
      combat:
        25: { money: 500, commands: ["give {player} golden_apple 3"] }
      "*":
        every-10: { money: 100, message: "<gray>+100 coins for reaching {skill} {level}" }

    display:
      action-bar: true

    # ---------------------------------------------------------------------------
    # Skill trees (/asc tree). Players earn points per level of that skill and
    # spend them on nodes. slot: 0-44 position in the GUI (row*9 + column).
    # Node effects: attributes, xp-bonus (fraction), unlock-ability (gates /asc ability).
    # ---------------------------------------------------------------------------
    skill-points-per-level: 1
    respec-cost: 500

    skill-trees:
      combat:
        title: "<red>⚔ Combat Tree"
        nodes:
          toughness_1: { name: "Toughness I", slot: 10, icon: LEATHER_CHESTPLATE, cost: 1, attributes: { max_health: 2 }, description: "Harder to kill." }
          toughness_2: { name: "Toughness II", slot: 11, icon: IRON_CHESTPLATE, cost: 2, requires: [toughness_1], attributes: { max_health: 2 } }
          toughness_3: { name: "Toughness III", slot: 12, icon: DIAMOND_CHESTPLATE, cost: 3, min-level: 25, requires: [toughness_2], attributes: { max_health: 4, armor: 2 } }
          bloodlust:   { name: "Bloodlust", slot: 28, icon: REDSTONE, cost: 2, requires: [toughness_1], xp-bonus: 0.10, description: "Learn from every fight." }
          sharpened:   { name: "Sharpened Edge", slot: 29, icon: IRON_SWORD, cost: 2, requires: [bloodlust], attributes: { attack_damage: 1 } }
          berserker:   { name: "Berserker", slot: 30, icon: BLAZE_POWDER, cost: 3, min-level: 30, requires: [sharpened], unlock-ability: berserk }
      mining:
        title: "<gray>⛏ Mining Tree"
        nodes:
          quick_hands:  { name: "Quick Hands", slot: 10, icon: WOODEN_PICKAXE, cost: 1, attributes: { block_break_speed: 0.1 } }
          prospector:   { name: "Prospector", slot: 11, icon: RAW_IRON, cost: 2, requires: [quick_hands], xp-bonus: 0.15 }
          deep_delver:  { name: "Deep Delver", slot: 12, icon: DIAMOND_PICKAXE, cost: 3, min-level: 20, requires: [prospector], unlock-ability: haste_burst }
    ```

## FAQ

**Does it save on a network?**

Yes. With Nexus, progress is saved before a player's session moves to another server.

---
Part of [UniverseSuite](index.md) · [Report a bug](https://github.com/Crew-co/UniverseSuiteDocs/issues) · All rights reserved
