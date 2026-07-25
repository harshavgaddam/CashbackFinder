# Cashback Card Finder

A plugin for **Claude** and **ChatGPT/Codex** that answers one question well:

> *"I'm at Shell — which of my cards should I use?"*

You name a store. It works out which card in your wallet actually nets the most on that purchase.

## Why this is harder than it looks

Almost every wrong answer to "which card here?" comes from the same handful of traps, and they are what this plugin is built around:

| Trap | What goes wrong | How this handles it |
| --- | --- | --- |
| **Merchant coding** | Target sells groceries but codes as a *discount store*, so your 6% supermarket card pays 1% | A merchant table with per-channel categories, likely MCCs and a confidence level |
| **Exclusions by name** | Amex excludes Walmart and Target from supermarket earning explicitly, not just by category | Rules carry `excludes` lists, and rejections are explained in the answer |
| **Caps** | Your 5% is capped at $1,500 a quarter and you have used $1,200 | Spend, cash and points caps, with the purchase split across bonus and base rates |
| **Activation** | Rotating 5% categories earn 1% unless you opted in | Rules marked `activation_required` are skipped, and it says why |
| **Point values** | "4x points" is worth 4% or 1.2% depending entirely on redemption | Points are converted at a stated, conservative value, and the assumption is disclosed |
| **Fees** | 2% cashback minus a 3% foreign transaction fee is a loss | FX fees and Indian fuel surcharges (with waiver caps) are netted off |
| **Stale rates** | A rate from memory that changed six months ago | Every rate is dated; past 120 days the answer is downgraded and flagged |

## What it does not do

It does not have a live feed of card terms — nothing that runs inside a chat assistant does. What it has is a **dated snapshot** plus a hard rule that any rate deciding the recommendation must be verified against the issuer's own page, or labelled as unverified. That is the honest version of this product.

It also never asks for a card number, and never signs in, activates an offer, or applies for anything on your behalf.

## Install

**Claude Code**

```bash
claude plugin marketplace add harshavgaddam/CashbackFinder
```
```bash
claude plugin install cashback-card-finder@cashback-community
```

To develop against a local clone instead, skip installing and load from source:

```bash
claude --plugin-dir /path/to/CashbackFinder/plugins/cashback-card-finder
```

Installing copies the plugin into a versioned cache, so edits to a local clone are not picked up until you bump `version` and reinstall. `--plugin-dir` reads the working tree directly.

**ChatGPT / Codex**

Add this repository as a marketplace in the Codex app, then install `cashback-card-finder`. The `.agents/plugins/marketplace.json` manifest is already in place.

Both hosts read the same `plugins/cashback-card-finder/skills/` directory, so there is one implementation to maintain.

## Try it

- "Which of my cards earns the most at Shell?"
- "What should I use at Target today?"
- "Best card for a ₹2,000 fill-up at Indian Oil?"
- "Why didn't I get 6% at Walmart?"
- "I have the Amex BCP, Freedom Flex and Double Cash — remember that."

## Layout

```
plugins/cashback-card-finder/
├── .claude-plugin/plugin.json      Claude manifest
├── .codex-plugin/plugin.json       Codex manifest
└── skills/
    ├── find-best-cashback/
    │   ├── SKILL.md                the workflow the model follows
    │   ├── data/
    │   │   ├── merchants.json      store → category, MCC, confidence, caveats
    │   │   ├── cards-us.json       18 US cards
    │   │   ├── cards-in.json       10 Indian cards
    │   │   └── cards-gb.json       6 UK cards
    │   ├── references/
    │   │   ├── merchant-coding.md  how store types behave, and why
    │   │   └── data-schema.md      catalog format, for contributors
    │   └── scripts/
    │       ├── rank_cards.py       the ranking engine
    │       └── test_rank_cards.py  24 tests, no dependencies
    └── manage-wallet/
        └── SKILL.md                remember which cards you carry
```

## The engine standalone

```bash
cd plugins/cashback-card-finder/skills/find-best-cashback/scripts

python rank_cards.py --merchant shell --channel pump --amount 60 \
    --country US --cards amex-bcp,citi-double-cash

python rank_cards.py --explain-merchant walmart --country US
python rank_cards.py --list-cards IN
python rank_cards.py --help          # full request JSON schema
```

Pure standard library, Python 3.10+. No network, no dependencies, no account.

## Contributing

The valuable contributions are **merchant coding entries** and **card rules** — with a real `source` URL and an honest `as_of` date.

Please do not "refresh" an `as_of` date without actually re-reading the issuer's page. A stale date makes the plugin cautious; a false one makes it confidently wrong.

```bash
python plugins/cashback-card-finder/skills/find-best-cashback/scripts/test_rank_cards.py
```

The tests validate every data file's structure alongside the engine's arithmetic, so they will catch most mistakes in a new card entry.

## Not financial advice

This compares published reward terms. It is not investment or financial advice, and it will decline to tell you whether to open a credit line or carry a balance.

## License

MIT
