![Kingdoms](branding/banners/kingdoms.png)

# Kingdoms

> Territorial nations with a real factions loop: power from active citizens limits land and lets enemies overclaim, a Heart block to defend, conquest and raid wars with chunk capture, shields and peace treaties, kingdom upgrades, citizen plots, outposts, outlaws, per-rank permissions, taxes and a treasury. Needs MarketForge.

## Features

- **Power & overclaiming.** Each citizen holds power that regenerates while online and drops on death. A kingdom can only hold as much land as its power allows — fall below it and enemies can overclaim your chunks.
- **The Heart.** Every kingdom places a Heart block. Enemies at war who break it win the war on the spot; it's immune to explosions.
- **Raid and conquest wars.** Declare a raid for points and reparations, or a conquest to capture chunks by standing on them. A live war bar, kill scores, peace offers, surrender and draws.
- **Shields.** New kingdoms start shielded; buy more protection from the treasury. Declaring war drops your own shield.
- **Upgrades.** Spend the treasury on Barracks, Expansion, Granary, Watchtower (entry alerts), Fortifications, Sanctuary and Healing.
- **Plots & outposts.** Sell, give and trust plots to citizens; claim detached outposts away from the capital.
- **Outlaws & permissions.** Ban players from your land; decide which rank may invite, claim, withdraw, declare war and more with `/k perms`.
- **Treasury & taxes.** Daily citizen tax and land upkeep, inactive kingdoms decay, full ledger. Kingdom tags in chat and coloured entry titles.
- **Factions-style map.** `/k map` draws the land around you with a compass, a letter per kingdom coloured by relation, weak land underlined, and hover details. `/k map auto` redraws it on every chunk you enter.
- **Warzone & Safezone.** Admins claim server land with `/k admin zone warzone|safezone [radius]`. Warzone: PvP for everyone, no building, double power loss. Safezone: no PvP, no damage, no monsters.
- **WorldGuard support.** Optional. Kingdoms can't claim inside protected regions (configurable), and three region flags — `kingdoms-claim`, `kingdoms-warzone`, `kingdoms-safezone` — let you control it per region.
- **Sworn guilds.** GuildCore guilds pledge allegiance, fight in your wars, get land plots and pay tribute.

## Requirements

- Paper 1.16.5 through 26.x (Paper), 1.19.4+ (Folia)
- Java 8+ (whatever your server version needs)
- [UniverseCore](https://crew-co.github.io/UniverseSuiteDocs/UniverseCore/)
- [MarketForge](https://crew-co.github.io/UniverseSuiteDocs/MarketForge/)

## Getting started

1. Install UniverseCore, MarketForge and Kingdoms, start once.
2. Players run `/k found <name>`, `/k claim` and `/k heart` to place their Heart.
3. Check `/k power` before claiming too far.

## Commands

| Command | What it does | Permission |
|---|---|---|
| `/kingdom` (/k, /kingdoms) | Kingdoms | — |
| `/k found <name>` | Found a kingdom | `kingdoms.found` |
| `/kingdom claim` | Claim the chunk you're in | — |
| `/kingdom unclaim` | Release the chunk you're in | — |
| `/k map [auto]` | Territory map around you (auto: show it on every chunk you enter) | — |
| `/kingdom invite` | Invite a player | — |
| `/kingdom deny` | Decline a kingdom invite | — |
| `/k join [kingdom]` | Join a kingdom that invited you (or an open one) | — |
| `/kingdom leave` | Leave your kingdom | — |
| `/kingdom kick` | Remove a citizen | — |
| `/k noble <citizen>` | Make a citizen a noble | — |
| `/k demote <noble>` | Make a noble a citizen | — |
| `/k crown <citizen>` | Pass the crown to another member | — |
| `/k tax <amount per day>` | Set the daily citizen tax | — |
| `/kingdom deposit` | Put money in the treasury | — |
| `/kingdom withdraw` | Take money from the treasury | — |
| `/kingdom ledger` | Recent treasury movements | — |
| `/k rename <new name>` | Rename the kingdom | — |
| `/k set <open\|build\|containers\|pvp> <value>` | Kingdom settings (ruler) | — |
| `/k c <message>` | Message your kingdom | — |
| `/k ac <message>` | Message your kingdom and its allies | — |
| `/k chat [kingdom\|ally\|off]` | Toggle talking in kingdom chat | — |
| `/k top [land\|citizens\|level\|wars]` | Kingdom leaderboard | — |
| `/kingdom ally` | Propose or accept an alliance | — |
| `/kingdom enemy` | Declare a kingdom an enemy | — |
| `/kingdom neutral` | Return to neutral relations | — |
| `/k war [declare <kingdom> [raid\|conquest]\|peace\|surrender]` | Declare war or surrender | — |
| `/kingdom list` | All kingdoms | — |
| `/kingdom autoclaim` | Claim wilderness automatically as you walk (noble+) | — |
| `/kingdom border` | Show chunk borders around you for 10 seconds | — |
| `/kingdom sethome` | Set the kingdom home (king, inside your land) | — |
| `/kingdom home` | Teleport to the kingdom home | — |
| `/k admin <unclaim\|zone <warzone\|safezone\|clear> [radius]\|disband <kingdom>\|setking <kingdom> <player>\|kick <kingdom> <player>\|endwar <kingdom>>` | Kingdom administration | `kingdoms.admin` |
| `/k guild <list\|invite\|accept\|expel\|tribute> [guild] [amount]` | Guilds sworn to your kingdom | — |
| `/k plot [sell\|buy\|give\|evict\|trust\|untrust\|release\|list\|grant\|revoke]` | Grant the chunk you stand in to a sworn guild | — |
| `/k power [player\|kingdom]` | Power: what holds your land | — |
| `/kingdom upgrades` | Buy kingdom upgrades | — |
| `/kingdom heart` | Place or move the kingdom's Heart where you stand | — |
| `/k shield [hours]` | Protection from wars and overclaiming | — |
| `/kingdom outpost` | Claim land away from your territory | — |
| `/k outlaw <player>` | Ban a player from your land | — |
| `/k pardon <player>` | Lift an outlaw ban | — |
| `/kingdom outlaws` | Players banned from your land | — |
| `/k perms [<permission> <citizen\|noble\|king>]` | What nobles and citizens may do | — |
| `/k tag <2-5 letters\|none>` | Short tag shown in chat | — |
| `/k desc <text>` | Text shown to visitors entering your land | — |
| `/k disband confirm` | Disband your kingdom | — |
| `/kingdom reload` | Reload the config | `kingdoms.admin` |

## Permissions

| Permission | Default | Grants |
|---|---|---|
| `kingdoms.admin` | op | Kingdom administration (/k admin, reload) |
| `kingdoms.bypass` | op | Build anywhere regardless of claims and zones |
| `kingdoms.bypasscooldown` | op | Skip the kingdom home cooldown |
| `kingdoms.found` | everyone | Found a kingdom |
| `kingdoms.zone.build` | op | Build in the Warzone and Safezone |

## Placeholders

Use these in the UniverseCore sidebar, Automata messages and anything that renders suite placeholders:

- `{kingdom}`
- `{kingdom_here}`
- `{kingdom_land}`
- `{kingdom_level}`
- `{kingdom_power}`
- `{kingdom_rank}`
- `{kingdom_tag}`
- `{power}`

## Configuration

Generated at `plugins/Kingdoms/config.yml` on first start. Every option is commented. Errors are listed together at startup and on reload, and a bad reload keeps the previous settings.

??? example "Default config.yml"

    ```yaml
    # Kingdoms — player civilizations with land, treasury, taxes, diplomacy and war.
    debug: false
    invite-seconds: 120

    costs:
      found: 5000           # paid by the founder
      claim: 250            # paid from the treasury per chunk
      upkeep-per-claim: 10  # daily, from the treasury; unpaid land is released (newest first)
      rename: 1000          # from the treasury

    land:
      worlds: []            # world keys where kingdoms may claim; empty = all
      base-claims: 8
      claims-per-citizen: 2
      claims-per-level: 5
      border-buffer: 2      # chunks of wilderness required next to other kingdoms
      allies-can-build: false

    # Kingdom level = highest row whose thresholds are met.
    levels:
      - { level: 2, citizens: 3, claims: 10 }
      - { level: 3, citizens: 8, claims: 25 }
      - { level: 4, citizens: 15, claims: 50 }
      - { level: 5, citizens: 30, claims: 100 }

    citizens:
      max: 0                # citizens per kingdom at level 1 (0 = unlimited)
      per-level: 0          # extra citizen slots per level above 1

    taxes:
      max-daily: 100        # kings set /k tax up to this; collected from citizens once per UTC day
      exile-after-missed-days: 0   # remove citizens who can't pay this many days in a row (0 = never)

    treasury:
      withdraw-rank: KING   # KING or NOBLE may /k withdraw (all movements are in /k ledger)

    chat:                   # /k c <msg>, /k ac <msg>, or /k chat to toggle
      format: "<gold>[{kingdom}]</gold> <white>{player}</white><gray>: {message}"
      ally-format: "<aqua>[Allies]</aqua> <gold>{kingdom}</gold> <white>{player}</white><gray>: {message}"

    war:
      # /k war declare <kingdom> [raid|conquest]
      #   raid:     the loser pays reparations (below).
      #   conquest: costs more to declare; if the attackers win they keep every chunk they captured.
      declare-cost: 2500
      conquest-cost-multiplier: 2
      # Sieges: attackers standing in an enemy chunk that touches their land (or a chunk they already took)
      # capture it after this many seconds; defenders standing in it push the progress back; both = contested.
      capture-seconds: 60
      points-per-capture: 3      # a war kill is worth 1 point
      warmup-minutes: 30    # time to prepare after a declaration
      duration-hours: 2     # during the war, enemies can build/break in each other's land and PvP is on
      cooldown-hours: 48
      reparation-fraction: 0.2   # loser (fewer kills) pays this share of its treasury...
      reparation-cap: 25000      # ...up to this amount
      require-online-defender: true    # can't declare on a kingdom with nobody online
      repeat-kill-cooldown-minutes: 5   # killing the same player again within this doesn't score (stops alt farming)

    home:
      cooldown-seconds: 60
      warmup-seconds: 3

    # Guilds (GuildCore) can swear allegiance to a kingdom: /guild pledge <kingdom>, or the kingdom
    # invites with /k guild invite <guild>. Sworn guild members fight for the kingdom in wars (their kills
    # score, they can siege, they're safe from its citizens), can be granted plots (/k plot grant <guild>)
    # where they build regardless of citizenship, and pay any daily tribute the ruler sets.
    guilds:
      max-per-kingdom: 10
      max-plots-per-guild: 4
      max-tribute: 500               # daily, from the guild bank to the treasury
      revoke-after-missed-tribute: 3 # days unpaid before the oath is broken (0 = never)
      guild-xp-per-war-kill: 25      # guild XP when a member scores a war kill

    # ---- Power (factions-style) ---------------------------------------------------------------------
    # Every player has power. It grows while they're online and drops when they die in PvP. A kingdom's
    # power is its citizens' power plus bonuses; it limits how much land it can hold, and if its land
    # ever exceeds its power, enemies can take ("overclaim") chunks that border their own with /k claim.
    power:
      enabled: true
      start: 10
      max: 10
      min: -10
      regen-per-minute: 0.2
      offline-regen-per-minute: 0
      pvp-death-loss: 4
      pve-death-loss: 0
      own-land-loss-multiplier: 0.5   # dying while defending your own land costs half
      per-level-bonus: 5              # extra kingdom power per kingdom level above 1
      limits-land: true
      overclaim: true

    # ---- The Heart -----------------------------------------------------------------------------------
    # /k heart places it where the ruler stands (inside the main land, not an outpost). Right-click it
    # for the kingdom menu. It can't be broken or blown up — except by enemies during a war, which wins
    # them the war. It's restored when the war ends.
    heart:
      block: LODESTONE
      break-wins-war: true

    # ---- Upgrades (bought from the treasury with /k upgrades) -----------------------------------------
    # costs: price of each level in order (the list length is the max level). value: the per-level amount.
    upgrades:
      barracks:       { costs: [5000, 15000, 40000], value: 10 }   # +10 max kingdom power per level
      expansion:      { costs: [4000, 12000, 30000], value: 10 }   # +10 land slots per level
      granary:        { costs: [3000, 9000, 20000], value: 15 }    # crops grow 15% faster per level
      watchtower:     { costs: [3000, 8000], alert-cooldown-seconds: 60 }
      fortifications: { costs: [6000, 18000, 45000], value: 20 }   # 20% of blocks survive explosions per level
      sanctuary:      { costs: [8000, 25000] }
      healing:        { costs: [5000, 15000] }

    # ---- Shields ---------------------------------------------------------------------------------------
    # No wars can be declared on a shielded kingdom and its land can't be overclaimed. New kingdoms start
    # shielded. Declaring a war drops your own shield.
    shields:
      new-kingdom-hours: 72
      cost-per-hour: 100
      max-hours: 72

    # ---- Outposts (/k outpost): land that doesn't touch your territory ---------------------------------
    outposts:
      base: 0
      per-level: 1
      cost: 1000

    # ---- Citizens' plots ---------------------------------------------------------------------------------
    # Nobles sell chunks with /k plot sell <price> (money to the treasury) or /k plot give <citizen>.
    # Owners build there with whoever they /k plot trust; other citizens can't.
    plots:
      max-per-citizen: 2

    # ---- Inactivity ---------------------------------------------------------------------------------------
    # A kingdom whose citizens have all been offline this long loses its newest land each day (never the Heart).
    inactivity:
      days: 21
      claims-lost-per-day: 2

    # ---- Territory map ---------------------------------------------------------------------------------
    # /k map shows the land around you, factions-style: north is up, the compass shows where you face,
    # + is you, # your kingdom, H your Heart, letters other kingdoms (colour = relation, underlined = weak
    # enough to overclaim), W/S Warzone/Safezone, % protected regions. Hover any cell for details.
    # /k map auto shows it again every time you walk into a new chunk.
    map:
      width: 39              # chunks across (odd numbers keep you in the middle)
      height: 11             # chunks down
      auto-map-on-join: false
      show-protected: true   # shade WorldGuard regions that can't be claimed

    # ---- Warzone & Safezone ----------------------------------------------------------------------------
    # Server land nobody can claim. Admins: stand in a chunk and run
    #   /k admin zone warzone [radius]   /k admin zone safezone [radius]   /k admin zone clear [radius]
    # (radius in chunks, 0-25). With WorldGuard you can also mark regions: /rg flag <region> kingdoms-warzone allow
    warzone:
      power-loss-multiplier: 2.0   # PvP deaths here cost this many times the normal power
      ally-pvp: false              # true: allies can hurt each other here too (the same kingdom never can)
      protect-blocks: true         # no building or explosions (kingdoms.zone.build bypasses)
    safezone:
      no-damage: true              # players take no damage (except the void); PvP is always off
      block-hostile-mobs: true     # no naturally spawning monsters
      protect-blocks: true

    # ---- WorldGuard (optional) -------------------------------------------------------------------------
    # When WorldGuard 7 is installed, Kingdoms adds three region flags:
    #   kingdoms-claim     deny = no kingdom claims here; allow = claimable even when the rule below blocks regions
    #   kingdoms-warzone   allow = this region is a Warzone
    #   kingdoms-safezone  allow = this region is a Safezone
    worldguard:
      enabled: true
      block-claims-in-regions: true   # chunks overlapping any region can't be claimed (unless the region says kingdoms-claim allow)
      allow-region-members: true      # ...but members/owners of that region may claim it
      ignore-regions: []              # region ids that never block claims, e.g. [wilderness-pvp]
    ```

## FAQ

**Is this a factions plugin?**

It plays like one — power, overclaiming, raids — but wars are declared and timed, so nobody gets wiped while offline.

---
Part of [UniverseSuite](index.md) · [Report a bug](https://github.com/Crew-co/UniverseSuiteDocs/issues) · All rights reserved
