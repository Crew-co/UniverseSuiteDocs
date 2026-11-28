![LivingWorld](branding/banners/livingworld.png)

# LivingWorld

> NPCs that follow daily routines, branching dialogue, NPC and faction reputation, memory of past conversations, and NPC shops with daily limits. Paper & Folia.

## Features

- **Routines.** NPCs move between points (home, market, work) on a daily schedule.
- **Dialogue.** Branching, deterministic conversations with conditions and actions.
- **Reputation.** Per-NPC and per-faction reputation with tiers that unlock dialogue and discounts.
- **Shops.** NPC shops with reputation pricing and per-player daily limits.
- **Quest hook.** Dialogue starts and completes QuestWeaver quests.

## Requirements

- Paper 1.16.5 through 26.x (Paper), 1.19.4+ (Folia)
- Java 8+ (whatever your server version needs)
- [UniverseCore](https://crew-co.github.io/UniverseSuiteDocs/UniverseCore/)

**Works with (optional):** [MarketForge](https://crew-co.github.io/UniverseSuiteDocs/MarketForge/), [Ascension](https://crew-co.github.io/UniverseSuiteDocs/Ascension/)

## Getting started

1. Install UniverseCore and LivingWorld, start once.
2. Move the example NPC's points in `config.yml`, then `/lw reload`.

## Commands

| Command | What it does | Permission |
|---|---|---|
| `/livingworld` (/lw) | NPC ecosystem | — |
| `/livingworld choose` | Pick a dialogue option | — |
| `/lw rep [player]` | Show reputation | — |
| `/lw tp <npc>` | Teleport to an NPC | `livingworld.admin` |
| `/lw setrep <player> <subject> <delta>` | Set a player's reputation | `livingworld.admin` |
| `/lw info <npc>` | Where an NPC is and what it's doing | `livingworld.admin` |
| `/lw sethome <npc>` | Move an NPC's home to where you stand | `livingworld.admin` |
| `/lw respawn <npc>` | Respawn an NPC at its home | `livingworld.admin` |
| `/livingworld reload` | Reload the config | `livingworld.admin` |

## Permissions

| Permission | Default | Grants |
|---|---|---|
| `livingworld.admin` | op | Manage NPCs and reputation |

## Placeholders

Use these in the UniverseCore sidebar, Automata messages and anything that renders suite placeholders:

- `{rep}`
- `{rep_tier}`

## Configuration

Generated at `plugins/LivingWorld/config.yml` on first start. Every option is commented. Errors are listed together at startup and on reload, and a bad reload keeps the previous settings.

??? example "Default config.yml"

    ```yaml
    # LivingWorld — NPCs with routines, deterministic dialogue, reputation and memory.
    # No external AI service is used or required.
    debug: false

    talk-range: 6
    session-seconds: 90
    # NPCs turn to look at you when you talk to them.
    face-player: true

    reputation:
      min: -100
      max: 100
      # Tiers (from min upward). discount: shop price change (0.1 = 10% cheaper; negative = surcharge).
      tiers:
        - { name: Hated,      min: -100, color: "<dark_red>", discount: -0.25 }
        - { name: Unfriendly, min: -50,  color: "<red>",      discount: -0.10 }
        - { name: Neutral,    min: -10,  color: "<gray>",     discount: 0.0 }
        - { name: Friendly,   min: 20,   color: "<green>",    discount: 0.05 }
        - { name: Honored,    min: 50,   color: "<aqua>",     discount: 0.10 }
        - { name: Exalted,    min: 80,   color: "<gold>",     discount: 0.20 }

    # NPC shops, opened from dialogue with the action "shop <id>". Prices follow your reputation tier with that NPC.
    # limit: units a player may buy (and separately sell) per day (0 = unlimited).
    # Selling never pays more than 90% of the (discounted) buy price, so good reputation can't create a money loop.
    # Tip: NPC shops create and destroy money. Keep NPC sell prices (what they pay players) low enough that
    # farming an item to sell here doesn't flood the economy, and buy prices high enough that players
    # still prefer trading with each other on the exchange (/ex) and auction house (/ah).
    shops:
      forge:
        title: "<gold>Tom's Forge"
        min-reputation: -10
        items:
          - { item: IRON_SWORD,   buy: 60, sell: 12 }
          - { item: IRON_PICKAXE, buy: 70, sell: 14 }
          - { item: SHIELD,       buy: 45 }
          - { item: IRON_INGOT,   amount: 8, buy: 90, sell: 40, limit: 64 }
          - { item: COAL,         amount: 16, sell: 8, limit: 256 }

    npcs:
      tom:
        name: "<gold>Tom the Blacksmith"
        entity: VILLAGER
        profession: weaponsmith
        faction: town
        attack-penalty: 10
        # y: surface snaps to the ground, so the example works on any world.
        home: { world: "minecraft:overworld", x: 100.5, y: surface, z: 200.5 }
        locations:
          forge:  { x: 104.5, y: surface, z: 204.5 }
          market: { x: 130.5, y: surface, z: 210.5 }
        # Ticks of the Minecraft day (0 = sunrise, 6000 = noon, 12000 = dusk, 18000 = midnight).
        schedule:
          - { from: 0,     to: 6000,  at: forge,  activity: work }
          - { from: 6000,  to: 11000, at: market, activity: wander }
          - { from: 11000, to: 24000, at: home,   activity: sleep }
        dialogue: blacksmith

    dialogues:
      blacksmith:
        start: greet
        nodes:
          greet:
            text: "Need something forged, {player}?"
            variants:
              - { if: "memory:attacked", text: "You've got some nerve coming back here." }
              - { if: "rep < -20", text: "Get out of my forge." }
              - { if: "time night", text: "*yawns* We're closed. Come back at sunrise." }
            options:
              - { text: "Tell me about the town.", goto: town }
              - { text: "Show me your wares.", actions: ["shop forge"] }
              - { text: "A gift for you. (10 coins)", if: "money >= 10 and !memory:gifted", actions: ["take-money 10", "rep +5", "faction-rep +2", "remember gifted 3600"], goto: thanks }
              - { text: "Got any work for me?", if: "rep >= 20", actions: ["event quest_offer blacksmith_ore"], goto: work }
              - { text: "I brought the iron.", actions: ["event quest_talk"], goto: thanks }   # completes QuestWeaver "talk" objectives
              - { text: "Sorry about earlier…", if: "memory:attacked and money >= 25", actions: ["take-money 25", "forget attacked", "rep +5"], goto: thanks }
              - { text: "Goodbye." }
          town:
            text: "Quiet place. The miners keep my forge busy — mostly iron these days."
            options:
              - { text: "Thanks.", goto: greet }
          thanks:
            text: "Much obliged. I'll remember that."
            options:
              - { text: "Bye." }
          work:
            text: "Bring me iron and I'll make it worth your while."
            options:
              - { text: "Deal.", actions: ["message <green>Tom will reward you for iron."] }
    ```

---
Part of [UniverseSuite](index.md) · [Report a bug](https://github.com/Crew-co/UniverseSuiteDocs/issues) · All rights reserved
