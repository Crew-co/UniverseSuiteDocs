![Relics](branding/banners/relics.png)

# Relics

> Equipment with rarities, random affixes, on-hit abilities, kill-based evolution, upgrades, set bonuses, mob drops, crafting recipes, salvage and rare-find announcements. Paper & Folia.

## Features

- **Rarities & affixes.** Relics roll random stats within their rarity's ranges.
- **On-hit abilities.** Lifesteal, critical hits, ignite and more — on melee, bows, crossbows and tridents.
- **Evolution.** Relics evolve as they get kills, gaining power and new names.
- **Upgrades, rerolls & salvage.** The forge GUI (`/relic`) upgrades and rerolls; salvage turns unwanted relics into materials.
- **Sets.** Wearing several pieces of a set grants bonuses.
- **Drops & recipes.** Mobs drop relics by chance; relics can also be crafted. Rare finds are announced.

## Requirements

- Paper 1.16.5 through 26.x (Paper), 1.19.4+ (Folia)
- Java 8+ (whatever your server version needs)
- [UniverseCore](https://crew-co.github.io/UniverseSuiteDocs/UniverseCore/)

**Works with (optional):** [MarketForge](https://crew-co.github.io/UniverseSuiteDocs/MarketForge/)

## Getting started

1. Install UniverseCore and Relics, start once.
2. Edit relics, rarities and drop tables in `plugins/Relics/config.yml`.
3. Hold a relic and run `/relic` to open the forge.

## Commands

| Command | What it does | Permission |
|---|---|---|
| `/relic` (/relics) | Relics and artifacts | — |
| `/relic upgrade` | Upgrade the relic in your hand | — |
| `/relic reroll` | Re-roll the affixes on the relic in your hand | — |
| `/relic salvage confirm` | Break the relic in your hand down for materials and money | — |
| `/relic inspect` | Raw data of the held relic | `relics.admin` |
| `/relic set <kills\|level> <value>` | Edit the held relic | `relics.admin` |
| `/relic refresh [player]` | Rebuild relics from the current config | `relics.admin` |
| `/relic give <player> <id>` | Give a relic to a player | `relics.admin` |
| `/relic list` | All relic types | — |
| `/relic reload` | Reload the config | `relics.admin` |

## Permissions

| Permission | Default | Grants |
|---|---|---|
| `relics.admin` | op | Give, edit, inspect and refresh relics |

## Configuration

Generated at `plugins/Relics/config.yml` on first start. Every option is commented. Errors are listed together at startup and on reload, and a bad reload keeps the previous settings.

??? example "Default config.yml"

    ```yaml
    # Relics — equipment progression without a full RPG plugin.
    # Every relic is uniquely tagged (Sentinel can spot duplicates).
    debug: false
    unbreakable: false
    # Kills by spawner / trial-spawner / spawn-egg mobs don't count toward evolution (stops AFK farms).
    evolution-ignores-spawner-mobs: true
    # Only hostile mobs evolve relics (no chicken farms).
    evolution-hostile-only: true
    # Shown to everyone when a relic of a rarity with announce: true drops or is crafted.
    announce-format: "<gold>✦ {player} found {relic}<gold>!"
    # Particles when crit / ignite / wither proc.
    proc-effects: true

    # salvage: what /relic salvage gives back (plus upgrade-refund × the upgrade costs already paid).
    rarities:
      common:    { color: "<white>", affixes: 0, salvage: { money: 25 } }
      rare:      { color: "<aqua>", affixes: 1, salvage: { money: 100, upgrade-refund: 0.5 } }
      epic:      { color: "<light_purple>", affixes: 2, announce: true, salvage: { money: 250, materials: { DIAMOND: 1 }, upgrade-refund: 0.5 } }
      legendary: { color: "<gold>", affixes: 3, announce: true, salvage: { money: 1000, materials: { NETHERITE_SCRAP: 1 }, upgrade-refund: 0.5 } }

    # Random rolls added to new relics (count set by rarity). Either an attribute bonus or an ability.
    affixes:
      sharp:    { name: "Sharp",     attribute: attack_damage,  min: 0.5, max: 2.0 }
      vital:    { name: "Vital",     attribute: max_health,     min: 1.0, max: 4.0 }
      swift:    { name: "Swift",     attribute: movement_speed, min: 0.004, max: 0.012 }
      sturdy:   { name: "Sturdy",    attribute: armor,          min: 0.5, max: 2.0 }
      vampiric: { name: "Vampiric",  ability: lifesteal,        min: 0.02, max: 0.06 }
      savage:   { name: "Savage",    ability: crit,             min: 0.03, max: 0.08 }

    # On-hit abilities (melee, bows, crossbows and tridents): lifesteal (fraction healed), crit (chance x1.5),
    # ignite, slow, poison, wither (chances), bonus_damage (flat), knockback (strength).
    # soulbound: true keeps the relic on death. reroll: { cost, materials } enables /relic reroll.
    # drop: { mobs: [WITHER_SKELETON] or ["*"] for any hostile, chance: 0.002, looting-bonus: 0.001 } — never from spawner mobs.
    # recipe: { shape: ["ABA", " C ", " C "], ingredients: { A: DIAMOND, B: NETHER_STAR, C: BLAZE_ROD } } — each craft is freshly rolled.
    # Attributes REPLACE the item's vanilla stats — give full values (a netherite sword is 8 attack damage).
    relics:
      crypt_blade:
        material: NETHERITE_SWORD
        name: "Crypt Blade"
        rarity: epic
        set: crypt
        slot: MAINHAND
        lore: ["Forged from the Crypt Lord's bones."]
        attributes: { attack_damage: 9, attack_speed: -2.4 }
        abilities: { lifesteal: 0.05, ignite: 0.15 }
        evolution: { kills: [50, 250], name-suffix: ["Awakened", "Ascendant"], bonus-per-tier: { attack_damage: 1 } }
        upgrade: { max-level: 5, cost: 750, materials: { DIAMOND: 2, NETHERITE_SCRAP: 1 }, per-level: { attack_damage: 0.5 } }
        reroll: { cost: 300, materials: { LAPIS_LAZULI: 16 } }
        soulbound: true
      crypt_helm:
        material: NETHERITE_HELMET
        name: "Crypt Crown"
        rarity: rare
        set: crypt
        slot: HEAD
        attributes: { armor: 3, armor_toughness: 3, max_health: 2 }
        drop: { mobs: [WITHER_SKELETON], chance: 0.004, looting-bonus: 0.002 }
        recipe: { shape: ["DND", "D D"], ingredients: { D: DIAMOND, N: NETHERITE_INGOT } }
        upgrade: { max-level: 3, cost: 500, materials: { DIAMOND: 2 }, per-level: { max_health: 1 } }

    sets:
      crypt:
        name: "Crypt Lord's Regalia"
        bonuses:
          2: { effects: { strength: 0 } }

    # MythicEncounters can drop relics: in its loot use  item: "relic:crypt_blade"
    ```

---
Part of [UniverseSuite](index.md) · [Report a bug](https://github.com/Crew-co/UniverseSuiteDocs/issues) · All rights reserved
