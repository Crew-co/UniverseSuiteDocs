![Automata](https://raw.githubusercontent.com/Crew-co/UniverseSuiteDocs/main/docs/branding/banners/automata.png)

Rules that react to joins, kills, quests, boss kills, seasons, wars, market activity and more, with conditions, once-per-day claims with streaks, variables, delays and custom commands. Paper & Folia.

> **Part of [UniverseSuite](https://crew-co.github.io/UniverseSuiteDocs).** Needs [UniverseCore](https://crew-co.github.io/UniverseSuiteDocs/UniverseCore/) (free). Install only the plugins you want — they connect automatically.

## Features

- **Triggers** — Joins, first join, deaths, block breaks, kills, level-ups, quests, rifts, boss kills, seasons, world events, wars, temperature, realities, schedules, timers, custom commands — and any audited action (`audit marketforge:auction.sale`).
- **Conditions** — Permission, world, chance, time, money, online count, skill level, variables, streaks, temperature, season, world event, kingdom, guild.
- **Actions** — Messages, titles, sounds, commands, items, money, XP, potions, teleports, variables, delays, `if … then`.
- **Daily rewards done right** — `once-per: day|week|month|ever` claims are stored in the database with streak tracking — relogging can't claim twice.

## Requirements

- Paper 1.16.5 through 26.x (Paper), 1.19.4+ (Folia)
- Java 8+ (whatever your server version needs)
- [UniverseCore](https://crew-co.github.io/UniverseSuiteDocs/UniverseCore/)
- Optional: [MarketForge](https://crew-co.github.io/UniverseSuiteDocs/MarketForge/), [Ascension](https://crew-co.github.io/UniverseSuiteDocs/Ascension/), [Multiverse](https://crew-co.github.io/UniverseSuiteDocs/Multiverse/)

## Quick start

1. Install UniverseCore and Automata, start once.
2. The example rules (welcome, daily login, starter kit…) work immediately; add your own under `rules:`.

## Commands

| Command | What it does | Permission |
|---|---|---|
| `/automata` (/auto) | Automation rules | `automata.admin` |

Every subcommand, permission and config option is in the **[full guide](https://crew-co.github.io/UniverseSuiteDocs/Automata/)**.

## Links

- [Guide](https://crew-co.github.io/UniverseSuiteDocs/Automata/) · [All UniverseSuite plugins](https://crew-co.github.io/UniverseSuiteDocs) · [Report a bug](https://github.com/Crew-co/UniverseSuiteDocs/issues)

Free to use on any server. All rights reserved — see the [licence](https://github.com/Crew-co/UniverseSuiteDocs/blob/main/LICENSE).
