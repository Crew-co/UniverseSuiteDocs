![Automata](branding/banners/automata.png)

# Automata

> Rules that react to joins, kills, quests, boss kills, seasons, wars, market activity and more, with conditions, once-per-day claims with streaks, variables, delays and custom commands. Paper & Folia.

## Features

- **Triggers.** Joins, first join, deaths, block breaks, kills, level-ups, quests, rifts, boss kills, seasons, world events, wars, temperature, realities, schedules, timers, custom commands — and any audited action (`audit marketforge:auction.sale`).
- **Conditions.** Permission, world, chance, time, money, online count, skill level, variables, streaks, temperature, season, world event, kingdom, guild.
- **Actions.** Messages, titles, sounds, commands, items, money, XP, potions, teleports, variables, delays, `if … then`.
- **Daily rewards done right.** `once-per: day|week|month|ever` claims are stored in the database with streak tracking — relogging can't claim twice.

## Requirements

- Paper 1.16.5 through 26.x (Paper), 1.19.4+ (Folia)
- Java 8+ (whatever your server version needs)
- [UniverseCore](https://crew-co.github.io/UniverseSuiteDocs/UniverseCore/)

**Works with (optional):** [MarketForge](https://crew-co.github.io/UniverseSuiteDocs/MarketForge/), [Ascension](https://crew-co.github.io/UniverseSuiteDocs/Ascension/), [Multiverse](https://crew-co.github.io/UniverseSuiteDocs/Multiverse/)

## Getting started

1. Install UniverseCore and Automata, start once.
2. The example rules (welcome, daily login, starter kit…) work immediately; add your own under `rules:`.

## Commands

| Command | What it does | Permission |
|---|---|---|
| `/automata` (/auto) | Automation rules | `automata.admin` |
| `/automata run <rule> [player]` | Run a rule now (skips its trigger) | `automata.admin` |
| `/automata log` | Recent executions | `automata.admin` |
| `/automata vars <player>` | A player's rule variables | `automata.admin` |
| `/automata claims <rule> <player> [reset]` | See or reset a player's once-per claim, streak and cooldown | `automata.admin` |
| `/automata reload` | Reload rules | `automata.admin` |

## Permissions

| Permission | Default | Grants |
|---|---|---|
| `automata.admin` | op | Run, inspect and reload automation rules |

## Configuration

Generated at `plugins/Automata/config.yml` on first start. Every option is commented. Errors are listed together at startup and on reload, and a bad reload keeps the previous settings.

??? example "Default config.yml"

    ```yaml
    # Automata — trigger / condition / action rules. Replaces lots of tiny one-off plugins.
    debug: false

    # TRIGGERS
    #   player-join | player-quit | player-death | first-join | reality-enter [REALITY] | temperature-change [FREEZING|COLD|…|COMFORTABLE]
    #   block-break [MATERIAL] | entity-kill [ENTITY] | level-up [skill] | quest-complete [quest] | rift-complete [dungeon] | season-change [SEASON]
    #   boss-kill [ENCOUNTER] (everyone who damaged it) | world-event [EVENT] | world-event-end [EVENT] | kingdom-war [START|END]
    #   audit [MODULE:ACTION]  anything a module records, for the player who did it — e.g. audit marketforge:auction.sale,
    #                          audit marketforge:exchange.trade, audit enterprise:stock.ipo, audit enterprise:business.create
    #   command /name     (registers the command)
    #   schedule HH:mm    (daily, server local time)      every 30s|10m|2h
    # CONDITIONS (all must pass; prefix "not " to negate)
    #   permission <node> | world <key> | chance 0.25 | time day|night | first-join
    #   season winter | world-event blizzard | kingdom [name] | guild [name]
    #   money >= 100 | online < 10 | temperature < 0 (how warm they feel, °C) | streak >= 7 | level <skill> >= 20 | var <name> == 3 | reality <id>
    # ACTIONS (run in order)
    #   message <mm> | broadcast <mm> | title <title> | <subtitle> | sound minecraft:entity.player.levelup
    #   console <cmd> | player <cmd> | give <MATERIAL> [n] | money give|take <n> | xp <skill> <n>
    #   potion <effect> [seconds] [amplifier] | teleport [world:]x,y,z | var set|add <name> <n>
    #   delay <ticks> | for-all <action> | stop
    #   if <condition> then <action>      e.g. "if streak >= 7 then money give 100"
    # LIMITS
    #   cooldown: <seconds>        rolling cooldown per player (survives restarts)
    #   once-per: day|week|month|ever   calendar limit per player; resets at reset-time below.
    #                              Tracks a streak of consecutive days/weeks/months ({streak}, "streak >= 7").
    #   already-claimed-message: shown when they try again ({wait} = time until reset)
    # Placeholders: {player} {world} {online} {streak} {var:name}

    reset-time: "00:00"     # when a new day starts for once-per rules (HH:00)
    timezone: server        # or e.g. America/Chicago

    rules:
      welcome_new:
        trigger: first-join
        actions:
          - "broadcast <gold>Everyone welcome <white>{player}</white> to the server!"
          - "give BREAD 8"
          - "delay 60"
          - "title <gold>Welcome! | <gray>Try /quest and /skills"

      daily_login:
        trigger: player-join
        once-per: day          # first login of each day only — relogging does nothing
        conditions: ["not first-join"]
        actions:
          - "var add logins 1"
          - "money give 25"
          - "message <green>Daily login bonus! <gray>Day <white>{streak}</white> in a row."
          - "if streak >= 7 then money give 100"
          - "if streak >= 7 then message <gold>7-day streak! +100 bonus."

      lucky_diamond:
        trigger: block-break DIAMOND_ORE
        conditions: ["chance 0.05"]
        actions:
          - "give DIAMOND 1"
          - "sound minecraft:entity.player.levelup"
          - "message <aqua>Lucky! An extra diamond."

      starter_kit:
        trigger: command /starterkit
        once-per: day
        already-claimed-message: "<red>You've had today's kit. Come back in {wait}."
        actions:
          - "give STONE_SWORD 1"
          - "give COOKED_BEEF 16"
          - "message <green>Here's your kit. Come back tomorrow."

      freezing_warning:
        trigger: temperature-change FREEZING
        cooldown: 300
        actions:
          - "title <blue>You're freezing! | <gray>Find shelter, a campfire, or put on leather armor"
          - "sound minecraft:block.glass.break"

      hourly_tip:
        trigger: every 1h
        conditions: ["online >= 1"]
        actions: ["broadcast <gray>Tip: <white>/rift</white> starts a dungeon with your party."]

      winter_warning:
        trigger: season-change WINTER
        actions:
          - "broadcast <aqua>❄ Winter is here. <gray>Wear leather and stay near fires — crops grow slowly outside a greenhouse."

      first_auction_tip:
        trigger: audit marketforge:auction.list
        once-per: ever
        actions:
          - "message <light_purple>Your item is on the auction house! <gray>You'll get the money when it sells, or the item back in /ah collect if it doesn't."
    ```

---
Part of [UniverseSuite](index.md) · [Report a bug](https://github.com/Crew-co/UniverseSuiteDocs/issues) · All rights reserved
