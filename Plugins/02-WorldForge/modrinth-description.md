![WorldForge](https://raw.githubusercontent.com/Crew-co/UniverseSuiteDocs/main/docs/branding/banners/worldforge.png)

Per-world rules (PvP, flags, game rules, time/weather locks, borders, entry permissions), structure templates you save in-game, and a Folia-safe instance grid used by dungeons and arenas.

> **Part of [UniverseSuite](https://crew-co.github.io/UniverseSuiteDocs).** Needs [UniverseCore](https://crew-co.github.io/UniverseSuiteDocs/UniverseCore/) (free). Install only the plugins you want — they connect automatically.

## Features

- **World profiles** — Per world: PvP, difficulty, game rules, locked time or weather, world border, entry permission with a custom deny message.
- **Flags** — Block break/place, mob spawning, explosions, PvP damage (arrows and TNT included), fire spread, item drops, hunger, fall damage, crop trampling, elytra and ender pearls. `worldforge.bypass` ignores them.
- **Templates** — Select two corners with `/wf pos1` and `/wf pos2`, save with `/wf save <id>`. Templates are standard Structure Block files.
- **Instance grid** — Dungeon runs and arenas are pasted into far-apart cells so each runs in its own Folia region. Cells are cleared after use, recovered after a crash, and released automatically if an addon forgets one.
- **Built-in examples** — Generates a ready-to-use crypt dungeon and six catacomb rooms on first start, used by Rift's example dungeons.

## Requirements

- Paper 1.16.5 through 26.x (Paper), 1.19.4+ (Folia)
- Java 8+ (whatever your server version needs)
- [UniverseCore](https://crew-co.github.io/UniverseSuiteDocs/UniverseCore/)

## Quick start

1. Install UniverseCore and WorldForge, start once.
2. Edit `profiles:` in `plugins/WorldForge/config.yml` to set rules per world (keys are world keys like `minecraft:overworld`).
3. `/wf reload` applies the changes.

## Commands

| Command | What it does | Permission |
|---|---|---|
| `/worldforge` (/wf) | World management | `worldforge.admin` |

Every subcommand, permission and config option is in the **[full guide](https://crew-co.github.io/UniverseSuiteDocs/WorldForge/)**.

## FAQ

**Can it create worlds?**  
On Paper, yes (`/wf create` and `worlds:` in config). Folia can't create worlds from plugins, so instances use cells of an existing world there.

## Links

- [Guide](https://crew-co.github.io/UniverseSuiteDocs/WorldForge/) · [All UniverseSuite plugins](https://crew-co.github.io/UniverseSuiteDocs) · [Report a bug](https://github.com/Crew-co/UniverseSuiteDocs/issues)

Free to use on any server. All rights reserved — see the [licence](https://github.com/Crew-co/UniverseSuiteDocs/blob/main/LICENSE).
