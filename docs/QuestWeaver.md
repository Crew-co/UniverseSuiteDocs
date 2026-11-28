![QuestWeaver](branding/banners/questweaver.png)

# QuestWeaver

> Branching multi-stage quests written in YAML or built in-game, daily/weekly repeats, NPC offers and turn-ins, a quest log GUI with tracking, and objective types other plugins can add. Paper & Folia.

## Features

- **Branching quests.** Multi-stage quests where choices lead to different branches and rewards.
- **In-game editor.** `/quest editor` builds quests without touching YAML.
- **Repeats.** Daily, weekly or cooldown-based quests that reset on the calendar.
- **Quest log & tracking.** `/quest` opens the log; track a quest to show it in a boss bar.
- **NPCs.** With LivingWorld, NPCs offer quests and accept turn-ins in dialogue.
- **Rewards.** Money, skill XP, relics, items and commands.

## Requirements

- Paper 1.16.5 through 26.x (Paper), 1.19.4+ (Folia)
- Java 8+ (whatever your server version needs)
- [UniverseCore](https://crew-co.github.io/UniverseSuiteDocs/UniverseCore/)

**Works with (optional):** [Nexus](https://crew-co.github.io/UniverseSuiteDocs/Nexus/), [LivingWorld](https://crew-co.github.io/UniverseSuiteDocs/LivingWorld/), [MarketForge](https://crew-co.github.io/UniverseSuiteDocs/MarketForge/), [Ascension](https://crew-co.github.io/UniverseSuiteDocs/Ascension/), [Relics](https://crew-co.github.io/UniverseSuiteDocs/Relics/)

## Getting started

1. Install UniverseCore and QuestWeaver, start once.
2. Try the example quests, then add your own in `config.yml` or with `/quest editor`.

## Commands

| Command | What it does | Permission |
|---|---|---|
| `/quest` (/quests, /q) | Quests | — |
| `/quest start <id> [player]` | Start a quest for a player | `questweaver.admin` |
| `/quest choose` | Pick a branch in a quest | — |
| `/quest abandon <id>` | Give up a quest | — |
| `/quest track [quest\|off]` | Show a quest in the boss bar | — |
| `/quest admin <complete\|reset\|inspect> <player> [quest]` | Manage a player's quests | `questweaver.admin` |
| `/quest list` | All quests | `questweaver.admin` |
| `/quest editor` | Open the visual quest editor | `questweaver.admin` |
| `/quest reload` | Reload the config | `questweaver.admin` |

## Permissions

| Permission | Default | Grants |
|---|---|---|
| `questweaver.admin` | op | Start/complete/reset quests for players, editor, reload |

## Placeholders

Use these in the UniverseCore sidebar, Automata messages and anything that renders suite placeholders:

- `{quest}`
- `{quest_progress}`

## Configuration

Generated at `plugins/QuestWeaver/config.yml` on first start. Every option is commented. Errors are listed together at startup and on reload, and a bad reload keeps the previous settings.

??? example "Default config.yml"

    ```yaml
    # QuestWeaver — branching, multi-stage quests.
    debug: false

    # Boss bar showing the tracked quest (/quest track). auto-track follows the newest quest.
    tracker:
      enabled: true
      auto-track: true
    max-active-quests: 10

    # Daily quests reset at this time each day, weekly ones on Monday at this time.
    reset-time: "00:00"
    timezone: server        # or e.g. America/Chicago
    # Kills of spawner / trial-spawner / spawn-egg mobs don't count (no mob-grinder farming).
    ignore-spawner-mobs: true

    # Objective types: kill, break, collect (have N in inventory), craft, fish, talk (LivingWorld NPC id),
    #   reach ("x,y,z" or "minecraft:overworld:x,y,z", with radius), travel (Multiverse reality id), custom (reported by addons).
    # repeat: none | daily | weekly | cooldown (with cooldown-hours)
    # Also: place, smelt, enchant, breed (entity type), consume (food/potion material).
    # time-limit-minutes: fail the quest if it isn't finished in time.
    # announce: true tells the whole server when someone completes the quest.
    # collect objectives with consume: true check the items are still there when the quest completes.
    # "break" objectives ignore blocks players placed (no place-and-break farming).
    #
    # Quests with an `npc` are started from LivingWorld dialogue:  actions: ["event quest_offer <quest>"]
    # "talk" objectives complete with:                             actions: ["event quest_talk"]
    # Stage choices are picked in chat, or from dialogue with:     actions: ["event quest_choice <quest>:<choice>"]
    quests:
      first_steps:
        name: "First Steps"
        description: "Prove you can survive out here."
        repeat: none
        stages:
          - id: gather
            text: "Gather wood and stone"
            objectives:
              - { type: break, target: OAK_LOG, amount: 8 }
              - { type: break, target: STONE, amount: 16 }
            next: hunt
          - id: hunt
            text: "Defeat a few monsters"
            objectives:
              - { type: kill, target: "*", amount: 5 }
        rewards:
          money: 100
          xp: { combat: 50, mining: 50 }

      blacksmith_ore:
        name: "Iron for Tom"
        description: "Tom the Blacksmith needs iron."
        npc: tom
        repeat: daily
        requires:
          quests: [first_steps]
          reputation: { tom: 20 }
        stages:
          - id: collect
            text: "Bring Tom 16 iron ingots"
            objectives:
              - { type: collect, target: IRON_INGOT, amount: 16, consume: true }
              - { type: talk, target: tom }
            choices:
              coins: { next: end, rewards: { money: 150 } }
              favor: { next: end, rewards: { reputation: { tom: 10, "faction:town": 5 } } }
        rewards:
          xp: { mining: 200 }
          reputation: { tom: 5 }
    ```

---
Part of [UniverseSuite](index.md) · [Report a bug](https://github.com/Crew-co/UniverseSuiteDocs/issues) · All rights reserved
