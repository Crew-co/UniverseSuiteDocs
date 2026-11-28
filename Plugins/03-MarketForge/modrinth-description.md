![MarketForge](https://raw.githubusercontent.com/Crew-co/UniverseSuiteDocs/main/docs/branding/banners/marketforge.png)

An exact-money economy with a player-run commodity exchange (order books, escrow, price charts), an auction house for unique items, collection box, bank notes and money-supply stats. Vault bridge included. Paper & Folia.

> **Part of [UniverseSuite](https://crew-co.github.io/UniverseSuiteDocs).** Needs [UniverseCore](https://crew-co.github.io/UniverseSuiteDocs/UniverseCore/) (free). Install only the plugins you want — they connect automatically.

## Features

- **Exact ledger** — Balances are stored in exact cents, every transfer is one guarded transaction (balances can't go negative, even under load) and every movement is audited. `/bal history` shows it.
- **Player exchange (`/ex`)** — Every item has an order book. Players post buy and sell orders at their price; the exchange matches best price first. Items and money are held in escrow, so trades can't be backed out of. Market orders, price history, 24h change and sparkline charts.
- **Auction house (`/ah`)** — Fixed-price listings for anything the exchange can't take: enchanted gear, named items, shulkers. Sort, search, confirm screen, listings expire back to the seller.
- **Collection box** — Bought items and returned listings wait safely until collected, and are delivered automatically when online.
- **Fees that drain money** — Exchange and auction fees go to the server treasury, keeping inflation in check. `/eco stats` shows the money supply.
- **Bank notes** — `/banknote` turns money into a dupe-proof paper note players can trade.
- **Vault bridge** — Any plugin that uses Vault uses MarketForge money.
- **Optional server market** — The classic supply/demand server shop is still included, off by default.

## Requirements

- Paper 1.16.5 through 26.x (Paper), 1.19.4+ (Folia)
- Java 8+ (whatever your server version needs)
- [UniverseCore](https://crew-co.github.io/UniverseSuiteDocs/UniverseCore/)
- Optional: [Nexus](https://crew-co.github.io/UniverseSuiteDocs/Nexus/)

## Quick start

1. Install UniverseCore and MarketForge, start once.
2. Set your currency name, format and starting balance under `currency:` in `plugins/MarketForge/config.yml`.
3. Players hold an item and run `/ex` → *Trade what I'm holding*, or `/ah sell <price>` for unique items.
4. On a network, set `exchange.host-server` to the one server that runs the order books.

## Commands

| Command | What it does | Permission |
|---|---|---|
| `/ah` (/auction, /auctionhouse, /listings) | The auction house: buy and sell any item | — |
| `/balance` (/bal, /money) | Show a balance | — |
| `/baltop` (/moneytop, /richest) | Richest players | — |
| `/pay` | Send money to a player | — |
| `/eco` | Economy administration | `marketforge.admin` |
| `/market` (/mf) | Market (the player exchange, plus the server market if enabled) | — |
| `/sell` | Sell to the market | `marketforge.trade` |
| `/worth` (/price) | What the item in your hand is worth | — |
| `/banknote` (/note, /cheque) | Turn money into a tradeable bank note | `marketforge.notes` |
| `/exchange` (/ex, /trade) | The player-run exchange: buy and sell with other players | — |

Every subcommand, permission and config option is in the **[full guide](https://crew-co.github.io/UniverseSuiteDocs/MarketForge/)**.

## Placeholders

`{balance}`

## FAQ

**Where does money come from?**  
Starting balances, jobs/rewards from other modules (bosses, quests, payroll) and NPC shops. Fees on the exchange and auction house remove money.

**Can players sell damaged or enchanted items on the exchange?**  
No — the exchange only takes plain items so every unit is identical. Use the auction house for those.

**Is there a server shop?**  
Yes, set `server-market.enabled: true`. With it off, `/market`, `/sell hand` and `/worth` use the player exchange.

## Links

- [Guide](https://crew-co.github.io/UniverseSuiteDocs/MarketForge/) · [All UniverseSuite plugins](https://crew-co.github.io/UniverseSuiteDocs) · [Report a bug](https://github.com/Crew-co/UniverseSuiteDocs/issues)

Free to use on any server. All rights reserved — see the [licence](https://github.com/Crew-co/UniverseSuiteDocs/blob/main/LICENSE).
