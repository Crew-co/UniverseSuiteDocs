![UniverseCore](branding/banners/universecore.png)

# UniverseCore

> Required by every UniverseSuite module: shared database pool and migrations, service registry, audit trail, scoreboard sidebar, placeholders, GUI/command toolkit and a health dashboard. Paper and Folia.

## Features

- **One database for everything.** SQLite out of the box; MySQL, MariaDB or PostgreSQL for networks. Every module gets versioned migrations and a shared, async connection pool, so nothing blocks the game threads.
- **Module manager.** Install only the modules you want. `/universe modules` shows what's enabled and why anything failed. Modules check they're compatible with your core version and tell you to update if not.
- **Audit trail.** Money moves, trades, level-ups and admin actions are recorded in batches. Staff search it with `/universe audit`; Sentinel watches it for abuse.
- **Sidebar & placeholders.** A per-player scoreboard built from config lines with suite placeholders like `{balance}`, `{kingdom}`, `{season}` and `{skill:mining}`. Per-world layouts, hide-when-empty lines, `/sidebar` toggle.
- **Health dashboard.** `/universe` opens a GUI with database ping, pool and queue sizes, audit backlog, TPS and module states.
- **Built for Folia.** Every scheduler call is region-aware, players move with async teleports, and custom events pick the right thread flag automatically.

## Requirements

- Paper 1.16.5 through 26.x (Paper), 1.19.4+ (Folia)
- Java 8+ (whatever your server version needs)

## Getting started

1. Drop `UniverseCore.jar` into `plugins/` and start the server once.
2. Optional: switch `database.type` in `plugins/UniverseCore/config.yml` to `mysql`/`mariadb`/`postgres` for a network.
3. Add any UniverseSuite modules you want and restart.
4. Run `/universe` to check everything is green.

## Commands

| Command | What it does | Permission |
|---|---|---|
| `/sidebar` (/sb) | Toggle the UniverseSuite sidebar | — |
| `/sidebar placeholders` | List placeholders you can use in scoreboard lines | `universe.admin` |
| `/universe` (/uni) | UniverseSuite administration | `universe.admin` |
| `/universe status` | Suite status in chat | `universe.admin` |
| `/universe health` | Database latency, pool, queues and module health | `universe.admin` |
| `/universe modules` | List installed modules | `universe.admin` |
| `/universe services` | List registered services | `universe.admin` |
| `/universe debug [on\|off]` | Toggle suite-wide debug logging | `universe.admin` |
| `/universe reload` | Reload UniverseCore settings (database changes need a restart) | `universe.admin` |
| `/universe audit [player] [module:<id>] [action:<name>] [since:6h] [limit:20]` | Search the audit log | `universe.admin` |

## Permissions

| Permission | Default | Grants |
|---|---|---|
| `universe.admin` | op | Command access |

## Placeholders

Use these in the UniverseCore sidebar, Automata messages and anything that renders suite placeholders:

- `{class}`
- `{date}`
- `{events}`
- `{max_players}`
- `{online}`
- `{ping}`
- `{player}`
- `{prestige}`
- `{reality}`
- `{season}`
- `{season_progress}`
- `{skill}`
- `{time}`
- `{total_level}`
- `{tps}`
- `{world}`

## Configuration

Generated at `plugins/UniverseCore/config.yml` on first start. Every option is commented. Errors are listed together at startup and on reload, and a bad reload keeps the previous settings.

??? example "Default config.yml"

    ```yaml
    # UniverseCore — shared foundation for the CrewCo UniverseSuite.
    # Supports Paper/Folia 1.21.11+ and 26.x.

    # Suite-wide debug logging (also toggled live with /universe debug).
    debug: false

    database:
      # sqlite  — zero setup, one server (default)
      # mysql / mariadb / postgres — networks or larger servers
      type: sqlite
      sqlite-file: universe.db
      host: localhost
      port: 3306
      name: universe
      user: universe
      password: change-me
      pool-size: 8
      # Extra JDBC driver properties, e.g. useSSL: false
      properties: {}

    audit:
      # Write audit entries to the database (sinks such as Sentinel still receive them when false).
      enabled: true
      flush-seconds: 2
      # Delete audit rows older than this many days (0 = keep forever).
      retention-days: 90

    # Sidebar scoreboard (Paper; Folia has no scoreboard API). Players toggle it with /sidebar.
    # Lines use MiniMessage and placeholders: {player} {online} {max_players} {world} {ping} {tps} {time} {date}
    #   {skill:<skill>} {prestige:<skill>} {total_level} {class} {season} {season_progress} {events} {reality}
    #   {temperature} {temperature_feel} {temperature_state} (WorldPulse climate)
    #   plus module ones: {balance} (MarketForge), {quest} {quest_progress} (QuestWeaver),
    #   {guild} {guild_rank} (GuildCore), {kingdom} (Kingdoms), {business} (Enterprise).
    # Start a line with ? to hide it when its placeholders are empty. /sidebar placeholders lists them all.
    scoreboard:
      enabled: true
      default-on: true
      update-ticks: 20
      title: "<gradient:#7f5af0:#2cb67d><b>UNIVERSE</b></gradient>"
      lines:
        - "<dark_gray>{date} {time}"
        - ""
        - "<gray>Player: <white>{player}"
        - "?<gray>Reality: <white>{reality}"
        - "?<gray>Balance: <yellow>{balance}"
        - "?<gray>Level: <aqua>{total_level}</aqua> <dark_gray>{class}"
        - "?<gray>Guild: <green>{guild}"
        - "?<gray>Kingdom: <gold>{kingdom}"
        - " "
        - "?<gold>{quest}"
        - "?<gray>{quest_progress}"
        - "?<gray>Season: <white>{season}"
        - "?<gray>Temp: <white>{temperature_feel}</white> {temperature_state}"
        - "  "
        - "<gray>Online: <white>{online}"
      # Per-world layouts (world key or name) replace the title/lines above in that world.
      worlds: {}
      #  "minecraft:the_nether":
      #    title: "<red><b>THE NETHER"
      #    lines: ["<gray>Player: <white>{player}", "?<gray>Balance: <yellow>{balance}"]
    ```

## FAQ

**Do I need all the modules?**

No. UniverseCore is the only requirement; each module lists the others it needs (for example Enterprise needs MarketForge).

**Does it work on Folia?**

Yes, everything is Folia-safe. The sidebar is Paper-only because Folia has no scoreboard API.

---
Part of [UniverseSuite](index.md) · [Report a bug](https://github.com/Crew-co/UniverseSuiteDocs/issues) · All rights reserved
