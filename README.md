<div align="center">

<img src="plugins/cashback-card-finder/assets/logo.png" width="88" alt="Cashback Card">

# Cashback Card

**Which card should I use here?**

![version](https://img.shields.io/badge/version-2.0.1-10b981)
![tests](https://img.shields.io/badge/tests-26%20passing-10b981)
![deps](https://img.shields.io/badge/dependencies-none-10b981)
![license](https://img.shields.io/badge/license-MIT-64748b)

Live in the **ChatGPT plugin directory** · installable in **Claude Code**

</div>

You name a store. It works out which card in your wallet actually nets the most on that purchase — accounting for how the merchant really codes, caps you have partly used, categories you never activated, what your points are genuinely worth, and the fees that quietly cancel the reward.

## Install

### ChatGPT

Open **Plugins** in the sidebar, search for **Cashback Card**, and install it. Then mention it in any chat:

> `@Cashback Card` Which of my cards earns the most at Shell?

### Claude Code

```bash
claude plugin marketplace add harshavgaddam/CashbackFinder
```

```bash
claude plugin install cashback-card-finder@cashback-community
```

Then just ask — the skill triggers on its own when you name a store.

Both hosts read the same `skills/` directory, so there is one implementation behind both.

### What you get

| Skill | What it does |
| --- | --- |
| **Find Best Cashback** | Names the winning card for a specific purchase, and says what would change the answer |
| **Manage Wallet** | Remembers which cards you carry, so you stop re-typing them. Product names only — never card numbers |

## Try it

- "Which of my cards earns the most at Shell?"
- "What should I use at Target today?"
- "Best card for a ₹2,000 fill-up at Indian Oil?"
- "Why didn't I get 6% at Walmart?"
- "I have the Amex BCP, Freedom Flex and Double Cash — remember that."

Covers the **US**, **India** and the **UK**.

## Why this is harder than it looks

Almost every wrong answer to "which card here?" comes from the same handful of traps. They are what this plugin is built around:

| Trap | What goes wrong | How this handles it |
| --- | --- | --- |
| **Merchant coding** | Target sells groceries but codes as a *discount store*, so your 6% supermarket card pays 1% | A merchant table with per-channel categories, likely MCCs and a confidence level |
| **Exclusions by name** | Amex excludes Walmart and Target from supermarket earning explicitly, not just by category | Rules carry `excludes` lists, and rejections are explained in the answer |
| **Caps** | Your 6% is capped at $6,000 a year and you have used $5,800 | Spend, cash and points caps, with the purchase split across bonus and base rates |
| **Activation** | Rotating 5% categories earn 1% unless you opted in | Rules marked `activation_required` are skipped, and it says why |
| **Point values** | "4x points" is worth 4% or 1.2% depending entirely on redemption | Points convert at a stated, conservative value, and the assumption is disclosed |
| **Slab rounding** | "5 points per ₹150" on ₹1,490 earns 45 points, not 49.67 | Indian slab earning is floored, because issuers floor it |
| **Fees** | 2% cashback minus a 3% foreign transaction fee is a loss | FX fees and Indian fuel surcharges (with waiver caps) are netted off |
| **Stale rates** | A rate remembered from six months ago that has since changed | Every rate is dated; past 120 days the answer is downgraded and flagged |

### A worked example

$500 of groceries at Kroger, on an Amex Blue Cash Preferred that has already used $5,800 of its $6,000 annual supermarket cap:

```
merchant  ->  grocery, MCC 5411
rule      ->  6% U.S. supermarkets
split     ->  $200 at 6%, $300 at the 1% base rate
total     ->  $15.00  (effective 3.00%)
```

The intuitive answer is $30. The right answer is $15, and the effective rate is 3% — often low enough to change which card wins. That gap is why the arithmetic runs in code instead of being estimated.

## What it will not do

**It has no live feed of card terms** — nothing running inside a chat assistant does. What it has is a *dated snapshot* plus a hard rule: any rate that decides the recommendation gets verified against the issuer's own page, or gets labelled unverified. Stale data makes it hedge rather than bluff.

**It never asks for a card number.** Product names only. It will not sign in, activate an offer, apply for a card, or touch your accounts.

**It is not financial advice.** It compares published reward terms. It will decline to tell you whether to open a credit line or carry a balance.

## Under the hood

```
plugins/cashback-card-finder/
├── .claude-plugin/plugin.json      Claude manifest
├── .codex-plugin/plugin.json       ChatGPT / Codex manifest
├── assets/                         directory logo + composer icon
└── skills/
    ├── find-best-cashback/
    │   ├── SKILL.md                the workflow the model follows
    │   ├── data/
    │   │   ├── merchants.json      41 stores → category, MCC, confidence, caveats
    │   │   ├── cards-us.json       18 US cards
    │   │   ├── cards-in.json       10 Indian cards
    │   │   └── cards-gb.json       6 UK cards
    │   ├── references/
    │   │   ├── merchant-coding.md  how store types behave, and why
    │   │   └── data-schema.md      catalog format, for contributors
    │   └── scripts/
    │       ├── rank_cards.py       the ranking engine
    │       └── test_rank_cards.py  26 tests, no dependencies
    └── manage-wallet/
        └── SKILL.md                remembers which cards you carry
```

The engine runs standalone:

```bash
cd plugins/cashback-card-finder/skills/find-best-cashback/scripts

python rank_cards.py --merchant shell --channel pump --amount 60 \
    --country US --cards amex-bcp,citi-double-cash

python rank_cards.py --explain-merchant walmart --country US
python rank_cards.py --list-cards IN
python rank_cards.py --help          # full request JSON schema
```

Pure standard library, Python 3.10+. No network, no dependencies, no account, no telemetry.

## Contributing

The valuable contributions are **merchant coding entries** and **card rules** — each with a real `source` URL and an honest `as_of` date.

Please do not "refresh" an `as_of` date without actually re-reading the issuer's page. A stale date makes the plugin cautious. A false one makes it confidently wrong, which is the only failure mode that really matters here.

```bash
python plugins/cashback-card-finder/skills/find-best-cashback/scripts/test_rank_cards.py
```

The tests validate every data file's structure alongside the engine's arithmetic, so they catch most mistakes in a new card entry before you open a PR.

See [`references/data-schema.md`](plugins/cashback-card-finder/skills/find-best-cashback/references/data-schema.md) for the catalog format.

## License

MIT
