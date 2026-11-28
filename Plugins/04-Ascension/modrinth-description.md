![Ascension](https://raw.githubusercontent.com/Crew-co/UniverseSuiteDocs/main/docs/branding/banners/ascension.png)

Config-driven skills with XP curves, classes, level perks, abilities, skill trees with a GUI, prestige, level rewards and rank XP boosts — with real anti-farm protection. Paper & Folia.

> **Part of [UniverseSuite](https://crew-co.github.io/UniverseSuiteDocs).** Needs [UniverseCore](https://crew-co.github.io/UniverseSuiteDocs/UniverseCore/) (free). Install only the plugins you want — they connect automatically.

## Features

- **Skills your way** — Define skills, what gives XP (mining, combat, crafting, fishing…), XP curves and level caps in config.
- **Classes & perks** — Classes with stat perks per level (attributes), class change cost, skill trees with a GUI (`/asc tree`).
- **Abilities** — Active abilities triggered by command or sneak + right-click with a trigger item.
- **Prestige & rewards** — Prestige to reset for bonuses; level rewards (money, items, commands) that are only ever paid once.
- **Anti-farm** — No XP from placed blocks, spawners, AFK, craft loops or creative mode.
- **Rank boosts** — `ascension.multiplier.<n>` gives donors or ranks an XP multiplier.

## Requirements

- Paper 1.16.5 through 26.x (Paper), 1.19.4+ (Folia)
- Java 8+ (whatever your server version needs)
- [UniverseCore](https://crew-co.github.io/UniverseSuiteDocs/UniverseCore/)
- Optional: [Nexus](https://crew-co.github.io/UniverseSuiteDocs/Nexus/)

## Quick start

1. Install UniverseCore and Ascension, start once.
2. Review skills and XP sources in `plugins/Ascension/config.yml`.
3. Players use `/skills` and `/asc`.

## Commands

| Command | What it does | Permission |
|---|---|---|
| `/skills` | Show skill levels | — |
| `/ascension` (/asc) | Classes, abilities and prestige | — |

Every subcommand, permission and config option is in the **[full guide](https://crew-co.github.io/UniverseSuiteDocs/Ascension/)**.

## Placeholders

`{skill_progress}`, `{skill_xp}`, `{xp_boost}`

## FAQ

**Does it save on a network?**  
Yes. With Nexus, progress is saved before a player's session moves to another server.

## Links

- [Guide](https://crew-co.github.io/UniverseSuiteDocs/Ascension/) · [All UniverseSuite plugins](https://crew-co.github.io/UniverseSuiteDocs) · [Report a bug](https://github.com/Crew-co/UniverseSuiteDocs/issues)

Free to use on any server. All rights reserved — see the [licence](https://github.com/Crew-co/UniverseSuiteDocs/blob/main/LICENSE).
