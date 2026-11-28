# Economy Guide

UniverseSuite's economy is **player-run**. Players set prices by trading with each other; the server's job is to put money in at a sensible rate and take some out through fees.

## Where money comes from
- **Starting balance** for new players (`currency.starting-balance` in MarketForge).
- **Rewards** from other plugins: boss kills (split by damage), quests, dungeon completions, Automata rules such as the daily login bonus, Ascension level rewards.
- **Wages** paid by player businesses (that money came from customers, so it moves rather than appears).
- **NPC shops** in LivingWorld buy items from players.

## Where money goes
- **Exchange fee** (default 2% of each sale, paid by the seller).
- **Auction house fees** (5% sale fee; optional listing fee).
- **Stock trading fee** (1%) and the **IPO listing fee**.
- **Payroll tax**, **sales tax** on business chest shops, **kingdom upkeep**, license fees, class changes and other costs.

All fees go to the server **treasury** account. `/eco stats` shows the total money supply and recent activity, so you can see whether you're printing money too fast.

## Trading items

### The exchange — `/ex`
For **plain, stackable goods** (ores, crops, blocks, potions…). Every item has an order book:
- **Sell order:** `/ex sell diamond 64 12.50` — the 64 diamonds leave your inventory now and sell to anyone who bids 12.50 or more.
- **Buy order:** `/ex buy diamond 64 12` — 768 is reserved from your balance and fills when someone sells at 12 or less. If you get it cheaper, the difference comes back.
- **Market orders:** use `market` as the price to buy or sell right away at the best available price. Whatever doesn't fill comes back.
- Bought items arrive in your **collection box** (`/ex collect`), delivered automatically while you're online.
- `/ex` opens the GUI: every traded item with its last price, 24-hour change, best buyer and seller, and a page per item with the order book.

### The auction house — `/ah`
For **unique items** the exchange can't take: enchanted or damaged gear, named items, shulker boxes. Hold the item and run `/ah sell <total price>`. Listings last 48 hours by default; unsold items come back through the collection box.

## Businesses and stocks (Enterprise)
1. `/biz create <name> <license>` — pay the license fee and found a business.
2. `/biz deposit`, `/biz hire <player> <wage>` — fund it and hire staff; wages are paid automatically each period from the business account.
3. `/biz shop create buy 16 40 <business>` while looking at a chest — customers **buy** 16 items for 40 from the chest and the money goes to the business (`sell` makes a chest that buys items from players).
4. `/stock ipo BAKE 10000 5` — take the company public: 10,000 shares at 5 each. By default the owner keeps at least 51%; the shares sold to the public raise money **for the business**.
5. Shares trade with `/stock buy BAKE 100 5.50` / `/stock sell …` (same order-book rules as the exchange). `/stock portfolio` shows what you own.
6. `/stock dividend BAKE 2000` pays 2,000 from the business account to shareholders, split by shares held. If a listed business is disbanded, its remaining balance goes to all shareholders.

## Tuning tips
- **Inflation rising?** Raise the exchange/auction fees, lower starting balances or quest rewards, or add costs (kingdom upkeep, licenses).
- **Too little money around?** Lower fees, add an Automata daily bonus, or have NPC shops buy common items.
- **Keep NPC shops in check.** NPC shops create money when they buy from players. Keep their prices low enough that farming one item to sell to an NPC doesn't flood the economy, and let players prefer trading with each other.
- **Block items** that shouldn't trade with `exchange.blocked` (spawn eggs, command blocks and similar are blocked by default).
- **Want a server shop as well?** Set `server-market.enabled: true` to bring back the classic supply/demand market alongside the exchange.

## Safety
- Balances are exact (stored in cents) and can't go negative, even with many transactions at once.
- Items and money in open orders are held in escrow; trades can't be undone halfway.
- Every money movement is in the audit log (`/bal history`, `/eco history <player>`), and **Sentinel** flags unusual income, money funnels from many accounts, and duplicated unique items.
