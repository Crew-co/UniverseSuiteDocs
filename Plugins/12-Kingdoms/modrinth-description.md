![Kingdoms](https://raw.githubusercontent.com/Crew-co/UniverseSuiteDocs/main/docs/branding/banners/kingdoms.png)

Territorial nations with a real factions loop: power from active citizens limits land and lets enemies overclaim, a Heart block to defend, conquest and raid wars with chunk capture, shields and peace treaties, kingdom upgrades, citizen plots, outposts, outlaws, per-rank permissions, taxes and a treasury. Needs MarketForge.

> **Part of [UniverseSuite](https://crew-co.github.io/UniverseSuiteDocs).** Needs [UniverseCore](https://crew-co.github.io/UniverseSuiteDocs/UniverseCore/) (free). Install only the plugins you want — they connect automatically.

## Features

- **Power & overclaiming** — Each citizen holds power that regenerates while online and drops on death. A kingdom can only hold as much land as its power allows — fall below it and enemies can overclaim your chunks.
- **The Heart** — Every kingdom places a Heart block. Enemies at war who break it win the war on the spot; it's immune to explosions.
- **Raid and conquest wars** — Declare a raid for points and reparations, or a conquest to capture chunks by standing on them. A live war bar, kill scores, peace offers, surrender and draws.
- **Shields** — New kingdoms start shielded; buy more protection from the treasury. Declaring war drops your own shield.
- **Upgrades** — Spend the treasury on Barracks, Expansion, Granary, Watchtower (entry alerts), Fortifications, Sanctuary and Healing.
- **Plots & outposts** — Sell, give and trust plots to citizens; claim detached outposts away from the capital.
- **Outlaws & permissions** — Ban players from your land; decide which rank may invite, claim, withdraw, declare war and more with `/k perms`.
- **Treasury & taxes** — Daily citizen tax and land upkeep, inactive kingdoms decay, full ledger. Kingdom tags in chat and coloured entry titles.
- **Factions-style map** — `/k map` draws the land around you with a compass, a letter per kingdom coloured by relation, weak land underlined, and hover details. `/k map auto` redraws it on every chunk you enter.
- **Warzone & Safezone** — Admins claim server land with `/k admin zone warzone|safezone [radius]`. Warzone: PvP for everyone, no building, double power loss. Safezone: no PvP, no damage, no monsters.
- **WorldGuard support** — Optional. Kingdoms can't claim inside protected regions (configurable), and three region flags — `kingdoms-claim`, `kingdoms-warzone`, `kingdoms-safezone` — let you control it per region.
- **Sworn guilds** — GuildCore guilds pledge allegiance, fight in your wars, get land plots and pay tribute.

## Requirements

- Paper 1.16.5 through 26.x (Paper), 1.19.4+ (Folia)
- Java 8+ (whatever your server version needs)
- [UniverseCore](https://crew-co.github.io/UniverseSuiteDocs/UniverseCore/)
- [MarketForge](https://crew-co.github.io/UniverseSuiteDocs/MarketForge/)

## Quick start

1. Install UniverseCore, MarketForge and Kingdoms, start once.
2. Players run `/k found <name>`, `/k claim` and `/k heart` to place their Heart.
3. Check `/k power` before claiming too far.

## Commands

| Command | What it does | Permission |
|---|---|---|
| `/kingdom` (/k, /kingdoms) | Kingdoms | — |

Every subcommand, permission and config option is in the **[full guide](https://crew-co.github.io/UniverseSuiteDocs/Kingdoms/)**.

## Placeholders

`{kingdom}`, `{kingdom_here}`, `{kingdom_land}`, `{kingdom_level}`, `{kingdom_power}`, `{kingdom_rank}`, `{kingdom_tag}`, `{power}`

## FAQ

**Is this a factions plugin?**  
It plays like one — power, overclaiming, raids — but wars are declared and timed, so nobody gets wiped while offline.

## Links

- [Guide](https://crew-co.github.io/UniverseSuiteDocs/Kingdoms/) · [All UniverseSuite plugins](https://crew-co.github.io/UniverseSuiteDocs) · [Report a bug](https://github.com/Crew-co/UniverseSuiteDocs/issues)

Free to use on any server. All rights reserved — see the [licence](https://github.com/Crew-co/UniverseSuiteDocs/blob/main/LICENSE).
