# Polymarket Research

**How many events are behind a wallet’s trades? How many contracts could a follower buy at the quoted price?**

[Ning Fang](https://fangnster.pages.dev/about/) · [Research homepage](https://fangnster.pages.dev/research/polymarket/) · [中文](README.zh.md)

I study wallet behavior and copy trading on Polymarket through historical replay. Two details can change how I read a trading record. Several markets can depend on the same game, and the best price on the screen may cover only a fraction of an order.

## 01 · Twelve markets, four games

**Historical replay · December 2026**

I counted 36 simulated fills with 36 different market IDs. When I grouped them by game, four games accounted for 12 fills. Those games explain the entire difference between the two replay totals, **36 and 28**. The other 24 fills appeared in both.

![Simulated fills by group. The four games account for 12 fills in the baseline and 4 in the comparison. The other 24 stay the same.](event-overlap/event-overlap.png)

The count fell by 22.2%. That figure measures the change in the number of fills. To assess financial exposure I would also need the size and direction of each position.

[Read the analysis](event-overlap/) · [Counts by group](event-overlap/group-counts.csv) · [Calendar cross-check](event-overlap/replay-counts.csv) · [Original note](https://fangnster.pages.dev/notes/polymarket-event-overlap/)

## 02 · How many contracts were available at 47 cents?

**Worked example · All quotes and quantities are fictional**

I made up a two-level order book so the arithmetic can be checked by hand. A follower wants 100 contracts. Only **20** are displayed at 47 cents. The next 50 cost 49 cents each. Together the two levels cover 70 contracts for $33.90. The cost of the remaining 30 is unknown from those levels.

![Fictional depth for 100 requested contracts. Twenty are displayed at 47 cents, fifty more at 49 cents and thirty are beyond the two levels shown.](order-book-example/quoted-depth.png)

[Work through the example](order-book-example/) · [Fictional depth table](order-book-example/fictional-depth.csv) · [Original note](https://fangnster.pages.dev/notes/replaying-a-trade/)

## 03 · Could I find a market for every record?

**Data audit · 5–18 December 2026**

Across 14 daily checks, all eligible maker and taker observations mapped to a market and had an event group ID. Two contracts on the same game could still have been assigned to different groups. Both would pass this check.

![The 14 checks covered between 265,876 and 1,093,323 observations each, with 100% market mapping coverage.](data-quality/coverage.png)

[Method and limits](data-quality/) · [Daily counts](data-quality/coverage.csv) · [Original note](https://fangnster.pages.dev/notes/polymarket-data-quality/)

## Data and citation

The [data guide](DATA.md) explains how to verify the totals, what the labels mean and which conclusions the data support. This independent research collection contains public aggregates and an illustrative example. It reports no live performance. Source code, trading strategies, parameters and wallet records remain private.

Cite the [individual notes](references.bib) for specific results or use [CITATION.cff](CITATION.cff) for this collection. This project is independent of Polymarket.
