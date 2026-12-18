# How reliable is the data behind a Polymarket backtest?

[Ning Fang](https://fangnster.pages.dev/about/) · 18 December 2026 · [Original note](https://fangnster.pages.dev/notes/polymarket-data-quality/) · [Simplified Chinese](README.zh.md)

In a [previous replay](../event-overlap/), I counted 12 markets on four games. To repeat that comparison, I first need to get from the token in a trade record to a market and find an event group for it. How often does that lookup come up empty?

![Each of 14 daily checks mapped 100% of eligible observations. Counts ranged from 265,876 on December 13 to 1,093,323 on December 6.](coverage.png)

[Daily counts (CSV)](coverage.csv) · [Data dictionary](../DATA.md) · [Figure (PNG)](coverage.png)

## What I counted

Each audit covered the finalized maker and taker observations on file with a nonempty token ID. A maker supplies an order and a taker trades against it. These are role observations. A single trade may contribute several rows.

I checked each role separately. Both reached 100% market mapping coverage on all 14 audit dates. I also checked the matched tokens for an empty event group identifier. I found none.

## Rechecking the figures

Divide mapped rows by eligible rows within each audit. On December 18, that gives **365,836 / 365,836 = 100%**. The CSV combines both roles. It lets you check the combined arithmetic, but you would need the underlying observations to repeat the lookups.

The date is the Beijing date of the audit. Adjacent windows overlap, so I don't add the counts to estimate unique trades or market volume.

## What would slip through?

Two contracts on the same game might carry different group IDs. Both would pass this check. To assess accuracy I would compare the groupings against actual fixtures. This audit also cannot detect trades I never collected or establish how a strategy would perform.
