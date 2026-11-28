![MarketForge](branding/banners/marketforge.png)

# MarketForge

> An exact-money economy with a player-run commodity exchange (order books, escrow, price charts), an auction house for unique items, collection box, bank notes and money-supply stats. Vault bridge included. Paper & Folia.

## Features

- **Exact ledger.** Balances are stored in exact cents, every transfer is one guarded transaction (balances can't go negative, even under load) and every movement is audited. `/bal history` shows it.
- **Player exchange (`/ex`).** Every item has an order book. Players post buy and sell orders at their price; the exchange matches best price first. Items and money are held in escrow, so trades can't be backed out of. Market orders, price history, 24h change and sparkline charts.
- **Auction house (`/ah`).** Fixed-price listings for anything the exchange can't take: enchanted gear, named items, shulkers. Sort, search, confirm screen, listings expire back to the seller.
- **Collection box.** Bought items and returned listings wait safely until collected, and are delivered automatically when online.
- **Fees that drain money.** Exchange and auction fees go to the server treasury, keeping inflation in check. `/eco stats` shows the money supply.
- **Bank notes.** `/banknote` turns money into a dupe-proof paper note players can trade.
- **Vault bridge.** Any plugin that uses Vault uses MarketForge money.
- **Optional server market.** The classic supply/demand server shop is still included, off by default.

## Requirements

- Paper 1.16.5 through 26.x (Paper), 1.19.4+ (Folia)
- Java 8+ (whatever your server version needs)
- [UniverseCore](https://crew-co.github.io/UniverseSuiteDocs/UniverseCore/)

**Works with (optional):** [Nexus](https://crew-co.github.io/UniverseSuiteDocs/Nexus/)

## Getting started

1. Install UniverseCore and MarketForge, start once.
2. Set your currency name, format and starting balance under `currency:` in `plugins/MarketForge/config.yml`.
3. Players hold an item and run `/ex` → *Trade what I'm holding*, or `/ah sell <price>` for unique items.
4. On a network, set `exchange.host-server` to the one server that runs the order books.

## Commands

| Command | What it does | Permission |
|---|---|---|
| `/ah` (/auction, /auctionhouse, /listings) | The auction house: buy and sell any item | — |
| `/ah sell <total price> [amount]` | List the item in your hand | `marketforge.trade` |
| `/ah search <text>` | Find listings by item or name | — |
| `/ah mine` | Your listings (click to cancel) | — |
| `/ah collect` | Items that came back or that you bought | — |
| `/ah cancel <id>` | Take one of your listings down | — |
| `/ah remove <id>` | Take a listing down (item goes back to the seller) | `marketforge.admin` |
| `/balance` (/bal, /money) | Show a balance | — |
| `/bal history` | Your recent transactions | — |
| `/baltop` (/moneytop, /richest) | Richest players | — |
| `/pay` | Send money to a player | — |
| `/pay confirm` | Confirm a pending payment | — |
| `/pay cancel` | Cancel a pending payment | — |
| `/eco` | Economy administration | `marketforge.admin` |
| `/eco give <player> <amount>` | Add money to a player | `marketforge.admin` |
| `/eco take <player> <amount>` | Remove money from a player | `marketforge.admin` |
| `/eco set <player> <amount>` | Set a player's balance | `marketforge.admin` |
| `/eco freeze <player> [on\|off]` | Freeze or unfreeze a player's money | `marketforge.admin` |
| `/eco stats` | Money supply and activity | `marketforge.admin` |
| `/eco info <player>` | Balance, status and activity | `marketforge.admin` |
| `/eco history <player> [limit]` | A player's recent transactions | `marketforge.admin` |
| `/market` (/mf) | Market (the player exchange, plus the server market if enabled) | — |
| `/market collect` | Pick up items from your market collection box | — |
| `/market price <item>` | Prices for an item | — |
| `/market buy <item> [amount]` | Buy from the server market | `marketforge.trade` |
| `/market sell <item\|hand> [amount\|all]` | Sell to the server market | `marketforge.trade` |
| `/market history <item>` | Recent prices for an item | — |
| `/market admin <setstock <item> <amount>\|reset <item\|all>> [market]` | Adjust market stock | `marketforge.admin` |
| `/market reload` | Reload the config | `marketforge.admin` |
| `/sell` | Sell to the market | `marketforge.trade` |
| `/worth` (/price) | What the item in your hand is worth | — |
| `/banknote` (/note, /cheque) | Turn money into a tradeable bank note | `marketforge.notes` |
| `/exchange` (/ex, /trade) | The player-run exchange: buy and sell with other players | — |
| `/ex buy <item\|hand> <amount> <price each\|market>` | Place a buy order (or buy now with 'market') | `marketforge.trade` |
| `/ex sell <item\|hand> <amount\|all> <price each\|market>` | Place a sell order (or sell now with 'market') | `marketforge.trade` |
| `/ex cancel <order id>` | Cancel an open order | — |
| `/exchange orders` | Your open orders | — |
| `/ex book <item\|hand>` | Order book and recent prices for an item | — |
| `/exchange collect` | Pick up items from your market collection box | — |

## Permissions

| Permission | Default | Grants |
|---|---|---|
| `marketforge.admin` | op | Economy and market administration |
| `marketforge.balance.others` | everyone | See other players' balances |
| `marketforge.notes` | everyone | Print bank notes |
| `marketforge.trade` | everyone | Buy and sell on the market |

## Placeholders

Use these in the UniverseCore sidebar, Automata messages and anything that renders suite placeholders:

- `{balance}`

## Configuration

Generated at `plugins/MarketForge/config.yml` on first start. Every option is commented. Errors are listed together at startup and on reload, and a bad reload keeps the previous settings.

??? example "Default config.yml"

    ```yaml
    # MarketForge — exact-money economy and dynamic markets.
    debug: false

    currency:
      singular: coin
      plural: coins
      # {amount} is replaced by the formatted number.
      format: "${amount}"
      decimals: 2
      starting-balance: 100.0

    # Regional markets: each keeps its own stock, so prices differ by region.
    # worlds: world keys or names; "*" = fallback for any world.
    markets:
      global:
        worlds: ["*"]
        price-multiplier: 1.0
      nether:
        worlds: ["minecraft:the_nether"]
        price-multiplier: 1.25

    trading:
      max-units-per-trade: 2304
      # Max change of the mid price a single trade may cause (0.15 = 15%).
      max-price-impact: 0.15
      # Anti-manipulation: units of one item a player may trade per window.
      volume-cap: 4096
      volume-window-minutes: 60
      default-spread: 0.08

    simulation:
      # Stock drifts back toward target by this fraction every reversion-minutes.
      reversion-rate: 0.02
      reversion-minutes: 5
      history-minutes: 15
      history-keep-days: 30

    # Player payments (/pay).
    pay:
      minimum: 0.01
      # Ask for a click-to-confirm above this amount (0 = never).
      confirm-above: 1000

    # Bank notes (/banknote <amount>): paper worth money, redeemed by right-click. Each note can
    # only be cashed once (copies are worthless).
    notes:
      enabled: true
      minimum: 1

    # ---- Player exchange (/ex, /market) -----------------------------------------------------------
    # The economy is player-run: players post buy and sell orders and the exchange matches them
    # (best price first, then oldest). Buyers' money and sellers' items are held until the order fills
    # or is cancelled, so nobody can back out of a trade. Bought items arrive in the collection box
    # (/ex collect, delivered automatically when online).
    exchange:
      # "*" = any plain item; or list the materials that may be traded.
      items: ["*"]
      # Never tradeable. A leading/trailing * matches a pattern, e.g. "*_SPAWN_EGG".
      blocked: [BEDROCK, BARRIER, LIGHT, COMMAND_BLOCK, CHAIN_COMMAND_BLOCK, REPEATING_COMMAND_BLOCK, COMMAND_BLOCK_MINECART,
                STRUCTURE_BLOCK, STRUCTURE_VOID, JIGSAW, DEBUG_STICK, KNOWLEDGE_BOOK, SPAWNER, TRIAL_SPAWNER, VAULT,
                END_PORTAL_FRAME, REINFORCED_DEEPSLATE, "*_SPAWN_EGG"]
      # Cut of each sale, paid by the seller, sent to the server treasury (0.02 = 2%).
      fee: 0.02
      max-orders-per-player: 50
      max-quantity: 100000
      # Nexus networks only: the server-id that runs the order books (all servers share the database).
      # Leave "" on a single server. Other servers tell players to trade there; /ah works everywhere.
      host-server: ""

    # ---- Auction house (/ah) --------------------------------------------------------------------
    # Fixed-price listings for any item, including enchanted, named or damaged ones the exchange can't take.
    listings:
      enabled: true
      duration-hours: 48       # unsold items come back through /ah collect
      max-per-player: 10
      min-price: 1
      listing-fee: 0.0         # share of the asking price paid up front, kept even if it doesn't sell
      sale-fee: 0.05           # share of the sale price taken from the seller (to the treasury)

    # The original server-run market (fixed stock, dynamic prices, /market buy|sell against the server).
    # Off: /market, /sell and /worth use the player exchange instead. Its settings below are kept.
    server-market:
      enabled: false

    # Rank sell bonus: give marketforge.sellbonus.<n> (e.g. marketforge.sellbonus.1.1 = +10% when selling).

    baltop:
      # /baltop reads the database at most this often.
      cache-seconds: 60

    # price = clamp(base * (target-stock / stock) ^ elasticity, floor, ceiling)
    # category: the market GUI tab (optional — farming, minerals, wood, blocks or general is picked automatically).
    items:
      WHEAT:        { base: 2.0,   target-stock: 20000, elasticity: 0.4 }
      CARROT:       { base: 2.0,   target-stock: 20000, elasticity: 0.4 }
      OAK_LOG:      { base: 4.0,   target-stock: 10000, elasticity: 0.5 }
      COBBLESTONE:  { base: 0.5,   target-stock: 50000, elasticity: 0.3 }
      IRON_INGOT:   { base: 12.0,  target-stock: 5000,  elasticity: 0.6 }
      GOLD_INGOT:   { base: 20.0,  target-stock: 3000,  elasticity: 0.6 }
      DIAMOND:      { base: 100.0, target-stock: 1000,  elasticity: 0.7, floor: 40, ceiling: 600 }
      EMERALD:      { base: 60.0,  target-stock: 1500,  elasticity: 0.6 }
      NETHERITE_INGOT: { base: 900.0, target-stock: 100, elasticity: 0.8, spread: 0.12 }

    # Vault bridge: lets Vault-based plugins (shops, jobs, ranks) use MarketForge money.
    vault:
      enabled: true
      # Vault is synchronous; writes wait this long for the ledger before failing safely.
      timeout-ms: 2000

    # Network: share one market across every server (requires the shared MySQL/MariaDB/Postgres
    # database). Trades lock the stock row, so prices stay consistent between servers. With the
    # Nexus module, servers also push stock changes to each other instantly.
    network:
      shared-stock: false
      refresh-seconds: 5
    ```

## FAQ

**Where does money come from?**

Starting balances, jobs/rewards from other modules (bosses, quests, payroll) and NPC shops. Fees on the exchange and auction house remove money.

**Can players sell damaged or enchanted items on the exchange?**

No — the exchange only takes plain items so every unit is identical. Use the auction house for those.

**Is there a server shop?**

Yes, set `server-market.enabled: true`. With it off, `/market`, `/sell hand` and `/worth` use the player exchange.

---
Part of [UniverseSuite](index.md) · [Report a bug](https://github.com/Crew-co/UniverseSuiteDocs/issues) · All rights reserved
