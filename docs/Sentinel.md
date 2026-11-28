![Sentinel](branding/banners/sentinel.png)

# Sentinel

> Detects economy abuse, alt funnels, x-ray, duplicated unique items and rapid gains — every alert shows the numbers behind it. Container log, persistent economy freezes, staff notes and webhooks. Paper & Folia.

## Features

- **Explainable alerts.** Each detection shows exactly what it measured (amounts, windows, locations) so staff can judge, not guess.
- **Detectors.** Economy velocity, payment funnels (many players paying one), x-ray ore ratio, duplicated unique items, rapid item gains, level velocity.
- **Actions.** Log, alert staff, Discord webhook, freeze economy or kick — per detector.
- **Staff tools.** `/sentinel inspect` (alerts, notes, audit trail), container log lookup, teleport to an alert, notes, frozen list.
- **Low false positives.** Refunds and escrow returns from the market don't count as income; auction sales don't look like dupes.

## Requirements

- Paper 1.16.5 through 26.x (Paper), 1.19.4+ (Folia)
- Java 8+ (whatever your server version needs)
- [UniverseCore](https://crew-co.github.io/UniverseSuiteDocs/UniverseCore/)

**Works with (optional):** [MarketForge](https://crew-co.github.io/UniverseSuiteDocs/MarketForge/), [Enterprise](https://crew-co.github.io/UniverseSuiteDocs/Enterprise/), [Ascension](https://crew-co.github.io/UniverseSuiteDocs/Ascension/), [Rift](https://crew-co.github.io/UniverseSuiteDocs/Rift/)

## Getting started

1. Install UniverseCore and Sentinel, start once.
2. Give staff `sentinel.staff` and `sentinel.alerts`.
3. Optional: set `webhook-url` for Discord alerts.

## Commands

| Command | What it does | Permission |
|---|---|---|
| `/sentinel` (/sen) | Security investigations | `sentinel.staff` |
| `/sentinel all` | Recent alerts including resolved | `sentinel.staff` |
| `/sentinel alert <id>` | Show an alert's evidence | `sentinel.staff` |
| `/sentinel resolve <id> [false-positive]` | Close an alert (or mark it a false positive) | `sentinel.staff` |
| `/sentinel inspect <player>` | Alerts + recent audit trail for a player | `sentinel.staff` |
| `/sentinel lookup` | Container log for the block you're looking at | `sentinel.staff` |
| `/sentinel freeze <player> [on\|off]` | Freeze or unfreeze a player's money | `sentinel.admin` |
| `/sentinel frozen` | Players whose economy is frozen | `sentinel.staff` |
| `/sentinel note <player> <text...>` | Leave a note on a player's record | `sentinel.staff` |
| `/sentinel tp <alert id>` | Teleport to where an alert happened | `sentinel.staff` |
| `/sentinel reload` | Reload the config | `sentinel.admin` |

## Permissions

| Permission | Default | Grants |
|---|---|---|
| `sentinel.admin` | op | Sentinel administration |
| `sentinel.alerts` | op | Receive security alerts |
| `sentinel.bypass` | op | Not checked by the x-ray detector (builders, staff) |
| `sentinel.staff` | op | Sentinel staff tools |

## Configuration

Generated at `plugins/Sentinel/config.yml` on first start. Every option is commented. Errors are listed together at startup and on reload, and a bad reload keeps the previous settings.

??? example "Default config.yml"

    ```yaml
    # Sentinel — explainable detections, evidence and staff tooling.
    # Detections are signals for humans, never proof. Defaults only log and alert staff.
    debug: false

    # Same player + detector won't alert again within this many minutes.
    alert-cooldown-minutes: 10
    # Optional Discord-compatible webhook for the WEBHOOK action.
    webhook-url: ""
    inventory-scan-seconds: 30

    alerts:
      keep-resolved-days: 90       # resolved / false-positive alerts older than this are deleted
      staff-join-summary: true     # staff with sentinel.alerts see the open-alert count on join

    container-log:
      enabled: true
      keep-days: 14

    # actions: log, alert_staff, webhook, freeze_economy, kick
    detectors:
      economy-velocity:
        enabled: true
        severity: medium
        threshold: 50000        # money received within the window
        window-minutes: 60
        actions: [log, alert_staff]
        # Money that is really the player's own coming back (refunds, escrow returns) isn't counted.
        ignore-reasons: [admin, refund, "exchange price improvement", "stock price improvement", returned]
      duplicate-unique-item:
        enabled: true
        severity: high
        # Ignore the same item showing up in a new holder within this time after a legit hand-over.
        transfer-grace-seconds: 120
        actions: [log, alert_staff, webhook]
      rapid-item-gain:
        enabled: true
        severity: low
        threshold: 256          # items picked up within the window (per material)
        window-minutes: 10
        materials: [DIAMOND, DIAMOND_BLOCK, NETHERITE_INGOT, NETHERITE_SCRAP, ANCIENT_DEBRIS, EMERALD_BLOCK]
        actions: [log, alert_staff]
      level-velocity:
        enabled: true
        severity: low
        threshold: 25           # level-ups within the window
        window-minutes: 30
        actions: [log]
      payment-funnel:
        enabled: true
        severity: medium
        threshold: 6            # different players paying one player (/pay) within the window
        window-minutes: 60
        actions: [log, alert_staff]
      xray-ratio:
        enabled: true
        severity: medium
        threshold: 0.08         # alert when ores are more than 8% of blocks mined below max-y
        min-ores: 20            # ...and at least this many were found
        max-y: 16
        window-minutes: 60
        ores: [DIAMOND_ORE, DEEPSLATE_DIAMOND_ORE, ANCIENT_DEBRIS]
        actions: [log, alert_staff]
    ```

## FAQ

**Does it ban people?**

No. Defaults only log and alert staff — detections are signals, not proof.

---
Part of [UniverseSuite](index.md) · [Report a bug](https://github.com/Crew-co/UniverseSuiteDocs/issues) · All rights reserved
