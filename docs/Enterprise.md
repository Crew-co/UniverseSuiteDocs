![Enterprise](branding/banners/enterprise.png)

# Enterprise

> Players found businesses, hire employees, pay wages automatically, run chest shops and take their company public: IPOs, share trading on an order book, dividends and shareholder payouts. Needs MarketForge.

## Features

- **Businesses.** Licenses with fees and employee caps, roles (owner, manager, employee), hiring with invites, wages, ownership transfer, rename, ledger.
- **Payroll.** Wages are paid automatically each period from the business account, highest rank first, exactly once per period even across restarts. Payroll tax goes to the treasury.
- **Chest shops.** `/biz shop create buy|sell` turns a chest into a business shop. Holograms, sales tax, double chests, hopper/explosion/break protection.
- **Stock exchange (`/stock`).** Owners IPO their company and keep a majority stake; the public float is sold by the company so the money raised funds the business. Shares trade on an order book with escrow.
- **Dividends & payouts.** Owners pay dividends from the business account to every shareholder. If a listed company closes, its balance is split between shareholders.
- **Portfolio & charts.** Company pages with price charts, order books and top shareholders; a portfolio GUI with stakes and market value.

## Requirements

- Paper 1.16.5 through 26.x (Paper), 1.19.4+ (Folia)
- Java 8+ (whatever your server version needs)
- [UniverseCore](https://crew-co.github.io/UniverseSuiteDocs/UniverseCore/)
- [MarketForge](https://crew-co.github.io/UniverseSuiteDocs/MarketForge/)

**Works with (optional):** [Nexus](https://crew-co.github.io/UniverseSuiteDocs/Nexus/)

## Getting started

1. Install UniverseCore, MarketForge and Enterprise, start once.
2. Set license types and fees in `plugins/Enterprise/config.yml`.
3. Players run `/biz create <name> <license>`, then `/biz hire` and `/biz shop create`.
4. Owners go public with `/stock ipo <TICKER> <shares> <price>`.

## Commands

| Command | What it does | Permission |
|---|---|---|
| `/business` (/biz) | Player businesses | — |
| `/business licenses` | License types and fees | — |
| `/biz create <name...> <license>` | Found a business | `enterprise.create` |
| `/biz info <name>` | Balance and members of a business | — |
| `/business list` | All businesses | — |
| `/biz deposit <name...> <amount>` | Put money into a business | — |
| `/biz withdraw <name...> <amount>` | Take money out of a business | — |
| `/biz hire <player> <wage> <business...> [manager]` | Invite a player to work for you | — |
| `/business accept` | Accept a job offer | — |
| `/business decline` | Decline a job offer | — |
| `/biz fire <player> <business...>` | Remove an employee | — |
| `/biz wage <player> <amount> <business...>` | Change an employee's wage | — |
| `/biz leave <business...>` | Quit a business you work for | — |
| `/biz promote <player> <business...>` | Make an employee a manager (owner only) | — |
| `/biz demote <player> <business...>` | Make a manager an employee (owner only) | — |
| `/biz rename <business...> -> <new name...>` | Rename a business (owner only) | — |
| `/biz ledger <business...>` | Recent money in and out (members only) | — |
| `/biz transfer <member> <business...>` | Hand the business to another member | — |
| `/biz upgrade <license> <business...>` | Move to a better license | — |
| `/biz disband <business...> confirm` | Close the business (balance is paid out) | — |
| `/biz shop <create <buy\|sell> <amount> <price> <business...>\|remove\|list <business...>>` | Chest shops for your business (look at a container, hold the item) | — |
| `/biz admin <disband\|setowner <player>\|info> <business...>` | Business administration | `enterprise.admin` |
| `/business payroll` | Run an extra payroll now (once per period) | `enterprise.admin` |
| `/business reload` | Reload the config | `enterprise.admin` |
| `/stock` (/stocks, /shares) | Business stock exchange | — |
| `/stock info <ticker>` | Price, chart, order book and top holders | — |
| `/stock buy <ticker> <shares> <price each\|market>` | Buy shares (price each, or 'market') | — |
| `/stock sell <ticker> <shares\|all> <price each\|market>` | Sell shares (price each, or 'market') | — |
| `/stock cancel <order id>` | Cancel an open stock order | — |
| `/stock orders` | Your open stock orders | — |
| `/stock portfolio` | Shares you own | — |
| `/stock ipo <ticker> <shares> <price each> [public %] [business...]` | Take your business public (owner only) | — |
| `/stock dividend <ticker> <total amount>` | Pay shareholders from the business account | — |

## Permissions

| Permission | Default | Grants |
|---|---|---|
| `enterprise.admin` | op | Business administration, payroll, remove any shop |
| `enterprise.create` | everyone | Found a business |

## Placeholders

Use these in the UniverseCore sidebar, Automata messages and anything that renders suite placeholders:

- `{business}`
- `{business_role}`
- `{businesses}`

## Configuration

Generated at `plugins/Enterprise/config.yml` on first start. Every option is commented. Errors are listed together at startup and on reload, and a bad reload keeps the previous settings.

??? example "Default config.yml"

    ```yaml
    # Enterprise — player businesses (requires MarketForge for money).
    debug: false

    # System account that receives license fees and payroll tax.
    treasury-account: treasury
    max-owned-per-player: 2
    max-jobs-per-player: 3      # businesses a player can work for (as employee/manager)
    withdraw-rank: MANAGER      # MANAGER or OWNER may /biz withdraw (everything is in /biz ledger)
    invite-expiry-seconds: 120
    # Highest wage a business may pay anyone per period (0 = no cap). Stops a rogue manager draining the account.
    max-wage: 0

    payroll:
      # Wages are paid once per period from the business account (idempotent across restarts).
      period-hours: 24

    licenses:
      shop:
        display: "<green>Shop"
        fee: 500
        max-employees: 5
        payroll-tax: 0.05
      company:
        display: "<aqua>Company"
        fee: 5000
        max-employees: 25
        payroll-tax: 0.08
      corporation:
        display: "<gold>Corporation"
        fee: 25000
        max-employees: 100
        payroll-tax: 0.12

    # Chest shops: a manager looks at a chest/barrel, holds the item and runs
    #   /biz shop create buy <amount> <price> <business>   (customers buy from the business)
    #   /biz shop create sell <amount> <price> <business>  (the business buys from customers)
    # Customers left-click for info and right-click to trade; members open it normally to restock.
    # Sales go straight into the business account. Shops can't be broken, drained by hoppers or blown up.
    shops:
      sales-tax: 0.0        # share of each sale sent to the treasury account
      max-price: 0          # highest price per trade (0 = no cap)
      max-per-business: 20
      holograms: true       # floating text above each shop

    # ---- Stock exchange (/stock) ------------------------------------------------------------------
    # Owners can take a business public: shares are created, the owner keeps most of them, and the rest
    # are offered to players (the money raised goes to the business account). Shares then trade between
    # players on an order book. Owners pay dividends from the business account; if a listed business is
    # disbanded, its balance is split between all shareholders.
    stocks:
      enabled: true
      ipo-fee: 5000              # paid from the business account when listing
      min-shares: 100
      max-shares: 1000000
      max-float: 0.49            # most of the company that may be sold at IPO (owner keeps a majority)
      trading-fee: 0.01          # cut of every trade, paid by the seller, to the treasury
      max-orders-per-player: 50
      announce-ipo: true
      # Nexus networks only: the server-id that runs the stock order books. "" on a single server.
      host-server: ""
    ```

## FAQ

**Can an owner lose control at IPO?**

Not by default: `stocks.max-float: 0.49` keeps the owner's majority.

**Does it work on a network?**

Yes. Set `stocks.host-server` to the one server that runs the stock order books.

---
Part of [UniverseSuite](index.md) · [Report a bug](https://github.com/Crew-co/UniverseSuiteDocs/issues) · All rights reserved
