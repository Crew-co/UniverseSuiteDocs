![Enterprise](https://raw.githubusercontent.com/Crew-co/UniverseSuiteDocs/main/docs/branding/banners/enterprise.png)

Players found businesses, hire employees, pay wages automatically, run chest shops and take their company public: IPOs, share trading on an order book, dividends and shareholder payouts. Needs MarketForge.

> **Part of [UniverseSuite](https://crew-co.github.io/UniverseSuiteDocs).** Needs [UniverseCore](https://crew-co.github.io/UniverseSuiteDocs/UniverseCore/) (free). Install only the plugins you want — they connect automatically.

## Features

- **Businesses** — Licenses with fees and employee caps, roles (owner, manager, employee), hiring with invites, wages, ownership transfer, rename, ledger.
- **Payroll** — Wages are paid automatically each period from the business account, highest rank first, exactly once per period even across restarts. Payroll tax goes to the treasury.
- **Chest shops** — `/biz shop create buy|sell` turns a chest into a business shop. Holograms, sales tax, double chests, hopper/explosion/break protection.
- **Stock exchange (`/stock`)** — Owners IPO their company and keep a majority stake; the public float is sold by the company so the money raised funds the business. Shares trade on an order book with escrow.
- **Dividends & payouts** — Owners pay dividends from the business account to every shareholder. If a listed company closes, its balance is split between shareholders.
- **Portfolio & charts** — Company pages with price charts, order books and top shareholders; a portfolio GUI with stakes and market value.

## Requirements

- Paper 1.16.5 through 26.x (Paper), 1.19.4+ (Folia)
- Java 8+ (whatever your server version needs)
- [UniverseCore](https://crew-co.github.io/UniverseSuiteDocs/UniverseCore/)
- [MarketForge](https://crew-co.github.io/UniverseSuiteDocs/MarketForge/)
- Optional: [Nexus](https://crew-co.github.io/UniverseSuiteDocs/Nexus/)

## Quick start

1. Install UniverseCore, MarketForge and Enterprise, start once.
2. Set license types and fees in `plugins/Enterprise/config.yml`.
3. Players run `/biz create <name> <license>`, then `/biz hire` and `/biz shop create`.
4. Owners go public with `/stock ipo <TICKER> <shares> <price>`.

## Commands

| Command | What it does | Permission |
|---|---|---|
| `/business` (/biz) | Player businesses | — |
| `/stock` (/stocks, /shares) | Business stock exchange | — |

Every subcommand, permission and config option is in the **[full guide](https://crew-co.github.io/UniverseSuiteDocs/Enterprise/)**.

## Placeholders

`{business}`, `{business_role}`, `{businesses}`

## FAQ

**Can an owner lose control at IPO?**  
Not by default: `stocks.max-float: 0.49` keeps the owner's majority.

**Does it work on a network?**  
Yes. Set `stocks.host-server` to the one server that runs the stock order books.

## Links

- [Guide](https://crew-co.github.io/UniverseSuiteDocs/Enterprise/) · [All UniverseSuite plugins](https://crew-co.github.io/UniverseSuiteDocs) · [Report a bug](https://github.com/Crew-co/UniverseSuiteDocs/issues)

Free to use on any server. All rights reserved — see the [licence](https://github.com/Crew-co/UniverseSuiteDocs/blob/main/LICENSE).
