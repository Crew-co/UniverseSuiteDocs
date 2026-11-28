![UniverseCore](https://raw.githubusercontent.com/Crew-co/UniverseSuiteDocs/main/docs/branding/banners/universecore.png)

Required by every UniverseSuite module: shared database pool and migrations, service registry, audit trail, scoreboard sidebar, placeholders, GUI/command toolkit and a health dashboard. Paper and Folia.

## Features

- **One database for everything** — SQLite out of the box; MySQL, MariaDB or PostgreSQL for networks. Every module gets versioned migrations and a shared, async connection pool, so nothing blocks the game threads.
- **Module manager** — Install only the modules you want. `/universe modules` shows what's enabled and why anything failed. Modules check they're compatible with your core version and tell you to update if not.
- **Audit trail** — Money moves, trades, level-ups and admin actions are recorded in batches. Staff search it with `/universe audit`; Sentinel watches it for abuse.
- **Sidebar & placeholders** — A per-player scoreboard built from config lines with suite placeholders like `{balance}`, `{kingdom}`, `{season}` and `{skill:mining}`. Per-world layouts, hide-when-empty lines, `/sidebar` toggle.
- **Health dashboard** — `/universe` opens a GUI with database ping, pool and queue sizes, audit backlog, TPS and module states.
- **Built for Folia** — Every scheduler call is region-aware, players move with async teleports, and custom events pick the right thread flag automatically.

## Requirements

- Paper 1.16.5 through 26.x (Paper), 1.19.4+ (Folia)
- Java 8+ (whatever your server version needs)

## Quick start

1. Drop `UniverseCore.jar` into `plugins/` and start the server once.
2. Optional: switch `database.type` in `plugins/UniverseCore/config.yml` to `mysql`/`mariadb`/`postgres` for a network.
3. Add any UniverseSuite modules you want and restart.
4. Run `/universe` to check everything is green.

## Commands

| Command | What it does | Permission |
|---|---|---|
| `/sidebar` (/sb) | Toggle the UniverseSuite sidebar | — |
| `/universe` (/uni) | UniverseSuite administration | `universe.admin` |

Every subcommand, permission and config option is in the **[full guide](https://crew-co.github.io/UniverseSuiteDocs/UniverseCore/)**.

## Placeholders

`{class}`, `{date}`, `{events}`, `{max_players}`, `{online}`, `{ping}`, `{player}`, `{prestige}`, `{reality}`, `{season}`, `{season_progress}`, `{skill}`, `{time}`, `{total_level}`, `{tps}`, `{world}`

## FAQ

**Do I need all the modules?**  
No. UniverseCore is the only requirement; each module lists the others it needs (for example Enterprise needs MarketForge).

**Does it work on Folia?**  
Yes, everything is Folia-safe. The sidebar is Paper-only because Folia has no scoreboard API.

## Links

- [Guide](https://crew-co.github.io/UniverseSuiteDocs/UniverseCore/) · [All UniverseSuite plugins](https://crew-co.github.io/UniverseSuiteDocs) · [Report a bug](https://github.com/Crew-co/UniverseSuiteDocs/issues)

Free to use on any server. All rights reserved — see the [licence](https://github.com/Crew-co/UniverseSuiteDocs/blob/main/LICENSE).
