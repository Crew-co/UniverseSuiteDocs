![GuildCore](branding/banners/guildcore.png)

# GuildCore

> Guilds that work across borders: a contracts and bounties board with escrowed rewards, recruitment with applications, specialisations, a rank permission matrix, levels and perks, a logged shared vault, weekly missions and alliances. Pairs with Kingdoms — kingdoms hold land, guilds get hired. Paper & Folia.

## Features

- **Contracts board.** Players, guilds and kingdoms post paid jobs — hunt mobs, gather blocks, deliver items — and guilds take them on. The reward sits in escrow: paid on completion, refunded on cancel or expiry, pro-rata for half-finished deliveries.
- **Bounties.** `/bounty <player> <reward>` puts a price on someone's head. Guildmates, kingdom-mates and the poster can't cash it in. Big bounties are announced.
- **Recruitment.** Open, applications or invite-only. `/guild list` browses guilds; officers get clickable accept/deny prompts.
- **Specialisations.** Artisans, Mercenaries, Adventurers or Warband (or your own in config) — each boosts a different way of earning guild XP.
- **Rank permissions.** `/guild perms` decides who may invite, kick, open the vault, withdraw, take contracts, set the home and make allies.
- **Levels, vault & bank.** Guild XP unlocks member XP boosts, more slots and a bigger vault. Every vault visit is logged (`/guild vaultlog`); the bank has a full ledger.
- **Weekly missions.** Shared goals that reset weekly: kill, mine, craft, fish, quests, world bosses, rifts and kingdom war kills.
- **Alliances, chat & MOTD.** Allies, guild and ally chat, rankings, and a message of the day shown on login.
- **Kingdoms integration.** Swear allegiance to a kingdom: fight in its wars, get granted land plots, pay daily tribute.

## Requirements

- Paper 1.16.5 through 26.x (Paper), 1.19.4+ (Folia)
- Java 8+ (whatever your server version needs)
- [UniverseCore](https://crew-co.github.io/UniverseSuiteDocs/UniverseCore/)

**Works with (optional):** [MarketForge](https://crew-co.github.io/UniverseSuiteDocs/MarketForge/), [QuestWeaver](https://crew-co.github.io/UniverseSuiteDocs/QuestWeaver/), [Ascension](https://crew-co.github.io/UniverseSuiteDocs/Ascension/)

## Getting started

1. Install UniverseCore and GuildCore (MarketForge for the bank, contracts and bounties), start once.
2. Players run `/guild create <tag> <name>`, then `/guild recruit open` and `/guild focus`.
3. Open the board with `/contract`.

## Commands

| Command | What it does | Permission |
|---|---|---|
| `/contract` (/contracts, /jobs) | The contracts board: hire guilds, post bounties | — |
| `/contract post <hunt\|gather\|delivery> <target> <amount> <reward> [hours] [as:guild\|as:kingdom]` | Post a job for guilds (the reward is held until it's done) | — |
| `/contract take <id>` | Take a contract for your guild (officers) | — |
| `/contract abandon <id>` | Put a contract back on the board | — |
| `/contract cancel <id>` | Withdraw a contract nobody has taken (reward refunded) | — |
| `/contract deliver <id>` | Hand in items for your guild's delivery contract | — |
| `/contract collect` | Collect items delivered for your contracts | — |
| `/contract info <id>` | Details of a contract | — |
| `/contract mine` | Contracts you posted | — |
| `/bounty` (/bounties) | Put a price on someone's head | — |
| `/guild` (/g) | Guilds | — |
| `/guild create <tag> <name...>` | Create a guild | `guildcore.create` |
| `/guild invite <player>` | Invite a player | — |
| `/guild decline` | Decline a guild invite | — |
| `/guild join [guild]` | Accept an invite, or join an open guild | — |
| `/guild leave` | Leave your guild | — |
| `/guild kick <member>` | Remove a member | — |
| `/guild promote <member> [leader]` | Promote a member | — |
| `/guild demote <member>` | Demote an officer | — |
| `/guild disband confirm` | Disband your guild | — |
| `/guild vault` | Open the shared guild vault | — |
| `/guild missions` | This week's guild missions | — |
| `/guild top` | Guild rankings | — |
| `/guild ally <guild> \| /guild ally remove <guild>` | Propose or accept an alliance | — |
| `/guild deposit <amount>` | Put money in the guild bank | — |
| `/guild chat [message] \| /guild chat ally\|off` | Message your guild, or toggle guild chat mode | — |
| `/guild ac <message>` | Message your guild and its allies | — |
| `/guild ledger` | Recent guild bank movements (officer+) | — |
| `/guild rename <new name>` | Rename the guild (leader, paid from the bank) | — |
| `/guild pledge <kingdom> \| /guild pledge leave` | Swear your guild to a kingdom (leader) | — |
| `/guild balance` | The guild bank balance | — |
| `/guild withdraw <amount>` | Take money from the guild bank (officer+) | — |
| `/guild sethome` | Set the guild home here (leader) | — |
| `/guild home` | Teleport to the guild home | — |
| `/guild admin <setleader <guild> <player>\|disband <guild>\|kick <guild> <player>\|addxp <guild> <xp>>` | Guild administration | `guildcore.admin` |
| `/guild reload` | Reload the config | `guildcore.admin` |
| `/guild recruit <open\|apply\|closed>` | How players can join | — |
| `/guild apply <guild> [message]` | Apply to join a guild | — |
| `/guild applications` | Players who applied to your guild | — |
| `/guild accept <player>` | Accept an application | — |
| `/guild deny <player>` | Turn down an application | — |
| `/guild list` | Browse guilds and who's recruiting | — |
| `/guild motd <text\|clear>` | Message members see when they log in | — |
| `/guild desc <text>` | Shown in the guild browser | — |
| `/guild focus [specialisation]` | Choose what your guild specialises in | — |
| `/guild perms [<permission> <member\|officer\|leader>]` | What officers and members may do | — |
| `/guild vaultlog` | Who put in and took out what (officer+) | — |

## Permissions

| Permission | Default | Grants |
|---|---|---|
| `guildcore.admin` | op | Guild administration |
| `guildcore.bypasscooldown` | op | Skip the guild home cooldown |
| `guildcore.create` | everyone | Create a guild |

## Placeholders

Use these in the UniverseCore sidebar, Automata messages and anything that renders suite placeholders:

- `{bounty}`
- `{guild}`
- `{guild_level}`
- `{guild_rank}`
- `{guild_tag}`

## Configuration

Generated at `plugins/GuildCore/config.yml` on first start. Every option is commented. Errors are listed together at startup and on reload, and a bad reload keeps the previous settings.

??? example "Default config.yml"

    ```yaml
    # GuildCore — guilds with shared progression. (Territory lives in Kingdoms.)
    debug: false

    create-cost: 1000
    rename-cost: 500          # from the guild bank
    invite-seconds: 120
    # Can guildmates (and allied guilds) hurt each other? Covers arrows and TNT too.
    friendly-fire: false

    bank:
      withdraw-rank: OFFICER  # OFFICER or LEADER can /guild withdraw (all movements in /guild ledger)

    chat:                     # /guild c <msg>, /guild ac <msg>, /guild chat [ally|off]
      format: "<dark_aqua>[{tag}]</dark_aqua> <white>{player}</white><gray>: {message}"
      ally-format: "<aqua>[Allies]</aqua> <dark_aqua>[{tag}]</dark_aqua> <white>{player}</white><gray>: {message}"

    # Guilds can swear allegiance to a Kingdoms kingdom with /guild pledge <kingdom>:
    # members fight for it in wars, can be granted plots, and pay any tribute it sets (see kingdoms/config.yml).

    home:
      enabled: true
      cooldown-seconds: 60
      warmup-seconds: 3      # stand still this long before teleporting

    leveling:
      base: 1000      # XP from level 1 to 2
      step: 500       # extra XP per level after that
      max-level: 30

    xp:
      skill-xp-share: 0.10   # fraction of members' Ascension XP that feeds the guild
      per-quest: 50          # guild XP per QuestWeaver quest a member completes

    # Perks unlock at levels; later entries override earlier ones.
    perks:
      1: { vault-rows: 1, max-members: 10 }
      3: { vault-rows: 2, xp-boost: 0.03 }
      5: { vault-rows: 3, max-members: 20, xp-boost: 0.05 }
      10: { vault-rows: 6, max-members: 40, xp-boost: 0.10 }

    # Weekly missions: each guild gets missions-per-week picked from this pool (rotates Mondays 00:00 UTC).
    # type: kill | break | craft | fish | quest | boss | rift | war
    #   boss — a world boss/encounter (target = encounter id or "*"); every guild member who fought counts
    #   rift — a cleared dungeon run (target = dungeon id or "*");  war — a kill in a Kingdoms war (target "*")
    missions-per-week: 3
    missions-ignore-spawners: true   # kills of spawner mobs don't count (stops mob-grinder farming)
    missions:
      - { id: zombies, text: "Slay 200 zombies", type: kill, target: ZOMBIE, amount: 200, reward-xp: 600 }
      - { id: miners, text: "Mine 500 stone", type: break, target: STONE, amount: 500, reward-xp: 400 }
      - { id: diamonds, text: "Mine 32 diamond ore", type: break, target: DEEPSLATE_DIAMOND_ORE, amount: 32, reward-xp: 800, reward-money: 500 }
      - { id: anglers, text: "Catch 100 fish", type: fish, target: "*", amount: 100, reward-xp: 500 }
      - { id: smiths, text: "Craft 64 iron ingots' worth of tools", type: craft, target: IRON_PICKAXE, amount: 16, reward-xp: 400 }
      - { id: questers, text: "Complete 10 quests", type: quest, target: "*", amount: 10, reward-xp: 700 }
      # Uncomment when the matching module is installed (otherwise a guild could roll a mission it can't do):
      # - { id: slayers, text: "Defeat 3 world bosses", type: boss, target: "*", amount: 3, reward-xp: 900 }
      # - { id: delvers, text: "Clear 5 rifts", type: rift, target: "*", amount: 5, reward-xp: 800 }
      # - { id: warband, text: "Win 25 kills in kingdom wars", type: war, target: "*", amount: 25, reward-xp: 900 }

    # Contracts board (/contract, /bounty): players, guilds and kingdoms post paid jobs that guilds take on.
    # The reward is held in escrow the moment a job is posted, so nobody gets stiffed: it pays the guild on
    # completion, refunds the poster on cancel/expiry, and pays out pro-rata for half-finished deliveries.
    contracts:
      enabled: true
      min-reward: 100
      max-hours: 168                 # longest a job can stay up
      max-amount: 10000              # most mobs/items one job can ask for
      max-open-per-player: 5
      max-active-per-guild: 3        # jobs a guild can be working on at once
      posting-fee: 0.05              # 5% of the reward, not refunded (stops board spam)
      guild-xp: 100                  # guild XP per finished job...
      guild-xp-per-coin: 0.1         # ...plus this much per coin of reward
      announce-bounties-over: 1000   # server-wide broadcast for big bounties (0 = never)

    # Specialisations (/guild focus): one per guild. The first pick is free; changing costs the guild bank.
    specialisation:
      change-cost: 2500
      cooldown-days: 7
    specialisations:
      artisans:  { display: "<gold>Artisans", icon: ANVIL, description: "+15% skill XP for members", xp-boost: 0.15 }
      mercenaries: { display: "<red>Mercenaries", icon: IRON_SWORD, description: "+50% guild XP from contracts", contract-xp-bonus: 0.5 }
      adventurers: { display: "<aqua>Adventurers", icon: MAP, description: "+40% guild XP from weekly missions", mission-xp-bonus: 0.4 }
      warband:   { display: "<dark_red>Warband", icon: NETHERITE_AXE, description: "+75% guild XP from kingdom war kills", war-xp-bonus: 0.75 }

    # Recruitment (/guild recruit open|apply|closed, /guild list) and the vault log (/guild vaultlog).
    recruitment:
      application-days: 7            # unanswered applications expire after this
      motd-on-join: true             # show the guild MOTD (and waiting applications to officers) on login
    vault-log-days: 14
    ```

## FAQ

**Can money get lost on a contract?**

No. The reward leaves the poster when the job is posted and is held in a system escrow account until it's paid out or refunded.

**Do boss, rift and war missions need other plugins?**

Yes — MythicEncounters, Rift and Kingdoms. They ship commented out in config.yml so guilds never roll a mission they can't do.

---
Part of [UniverseSuite](index.md) · [Report a bug](https://github.com/Crew-co/UniverseSuiteDocs/issues) · All rights reserved
