![Sentinel](https://raw.githubusercontent.com/Crew-co/UniverseSuiteDocs/main/docs/branding/banners/sentinel.png)

Detects economy abuse, alt funnels, x-ray, duplicated unique items and rapid gains — every alert shows the numbers behind it. Container log, persistent economy freezes, staff notes and webhooks. Paper & Folia.

> **Part of [UniverseSuite](https://crew-co.github.io/UniverseSuiteDocs).** Needs [UniverseCore](https://crew-co.github.io/UniverseSuiteDocs/UniverseCore/) (free). Install only the plugins you want — they connect automatically.

## Features

- **Explainable alerts** — Each detection shows exactly what it measured (amounts, windows, locations) so staff can judge, not guess.
- **Detectors** — Economy velocity, payment funnels (many players paying one), x-ray ore ratio, duplicated unique items, rapid item gains, level velocity.
- **Actions** — Log, alert staff, Discord webhook, freeze economy or kick — per detector.
- **Staff tools** — `/sentinel inspect` (alerts, notes, audit trail), container log lookup, teleport to an alert, notes, frozen list.
- **Low false positives** — Refunds and escrow returns from the market don't count as income; auction sales don't look like dupes.

## Requirements

- Paper 1.16.5 through 26.x (Paper), 1.19.4+ (Folia)
- Java 8+ (whatever your server version needs)
- [UniverseCore](https://crew-co.github.io/UniverseSuiteDocs/UniverseCore/)
- Optional: [MarketForge](https://crew-co.github.io/UniverseSuiteDocs/MarketForge/), [Enterprise](https://crew-co.github.io/UniverseSuiteDocs/Enterprise/), [Ascension](https://crew-co.github.io/UniverseSuiteDocs/Ascension/), [Rift](https://crew-co.github.io/UniverseSuiteDocs/Rift/)

## Quick start

1. Install UniverseCore and Sentinel, start once.
2. Give staff `sentinel.staff` and `sentinel.alerts`.
3. Optional: set `webhook-url` for Discord alerts.

## Commands

| Command | What it does | Permission |
|---|---|---|
| `/sentinel` (/sen) | Security investigations | `sentinel.staff` |

Every subcommand, permission and config option is in the **[full guide](https://crew-co.github.io/UniverseSuiteDocs/Sentinel/)**.

## FAQ

**Does it ban people?**  
No. Defaults only log and alert staff — detections are signals, not proof.

## Links

- [Guide](https://crew-co.github.io/UniverseSuiteDocs/Sentinel/) · [All UniverseSuite plugins](https://crew-co.github.io/UniverseSuiteDocs) · [Report a bug](https://github.com/Crew-co/UniverseSuiteDocs/issues)

Free to use on any server. All rights reserved — see the [licence](https://github.com/Crew-co/UniverseSuiteDocs/blob/main/LICENSE).
