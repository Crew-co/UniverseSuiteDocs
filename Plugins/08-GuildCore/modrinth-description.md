![GuildCore](https://raw.githubusercontent.com/Crew-co/UniverseSuiteDocs/main/docs/branding/banners/guildcore.png)

Guilds that work across borders: a contracts and bounties board with escrowed rewards, recruitment with applications, specialisations, a rank permission matrix, levels and perks, a logged shared vault, weekly missions and alliances. Pairs with Kingdoms — kingdoms hold land, guilds get hired. Paper & Folia.

> **Part of [UniverseSuite](https://crew-co.github.io/UniverseSuiteDocs).** Needs [UniverseCore](https://crew-co.github.io/UniverseSuiteDocs/UniverseCore/) (free). Install only the plugins you want — they connect automatically.

## Features

- **Contracts board** — Players, guilds and kingdoms post paid jobs — hunt mobs, gather blocks, deliver items — and guilds take them on. The reward sits in escrow: paid on completion, refunded on cancel or expiry, pro-rata for half-finished deliveries.
- **Bounties** — `/bounty <player> <reward>` puts a price on someone's head. Guildmates, kingdom-mates and the poster can't cash it in. Big bounties are announced.
- **Recruitment** — Open, applications or invite-only. `/guild list` browses guilds; officers get clickable accept/deny prompts.
- **Specialisations** — Artisans, Mercenaries, Adventurers or Warband (or your own in config) — each boosts a different way of earning guild XP.
- **Rank permissions** — `/guild perms` decides who may invite, kick, open the vault, withdraw, take contracts, set the home and make allies.
- **Levels, vault & bank** — Guild XP unlocks member XP boosts, more slots and a bigger vault. Every vault visit is logged (`/guild vaultlog`); the bank has a full ledger.
- **Weekly missions** — Shared goals that reset weekly: kill, mine, craft, fish, quests, world bosses, rifts and kingdom war kills.
- **Alliances, chat & MOTD** — Allies, guild and ally chat, rankings, and a message of the day shown on login.
- **Kingdoms integration** — Swear allegiance to a kingdom: fight in its wars, get granted land plots, pay daily tribute.

## Requirements

- Paper 1.16.5 through 26.x (Paper), 1.19.4+ (Folia)
- Java 8+ (whatever your server version needs)
- [UniverseCore](https://crew-co.github.io/UniverseSuiteDocs/UniverseCore/)
- Optional: [MarketForge](https://crew-co.github.io/UniverseSuiteDocs/MarketForge/), [QuestWeaver](https://crew-co.github.io/UniverseSuiteDocs/QuestWeaver/), [Ascension](https://crew-co.github.io/UniverseSuiteDocs/Ascension/)

## Quick start

1. Install UniverseCore and GuildCore (MarketForge for the bank, contracts and bounties), start once.
2. Players run `/guild create <tag> <name>`, then `/guild recruit open` and `/guild focus`.
3. Open the board with `/contract`.

## Commands

| Command | What it does | Permission |
|---|---|---|
| `/contract` (/contracts, /jobs) | The contracts board: hire guilds, post bounties | — |
| `/bounty` (/bounties) | Put a price on someone's head | — |
| `/guild` (/g) | Guilds | — |

Every subcommand, permission and config option is in the **[full guide](https://crew-co.github.io/UniverseSuiteDocs/GuildCore/)**.

## Placeholders

`{bounty}`, `{guild}`, `{guild_level}`, `{guild_rank}`, `{guild_tag}`

## FAQ

**Can money get lost on a contract?**  
No. The reward leaves the poster when the job is posted and is held in a system escrow account until it's paid out or refunded.

**Do boss, rift and war missions need other plugins?**  
Yes — MythicEncounters, Rift and Kingdoms. They ship commented out in config.yml so guilds never roll a mission they can't do.

## Links

- [Guide](https://crew-co.github.io/UniverseSuiteDocs/GuildCore/) · [All UniverseSuite plugins](https://crew-co.github.io/UniverseSuiteDocs) · [Report a bug](https://github.com/Crew-co/UniverseSuiteDocs/issues)

Free to use on any server. All rights reserved — see the [licence](https://github.com/Crew-co/UniverseSuiteDocs/blob/main/LICENSE).
