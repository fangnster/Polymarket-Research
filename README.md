# Polymarket Research · Wallet signals and trade replay

[Ning Fang](https://fangnster.pages.dev/about/) · [Research homepage](https://fangnster.pages.dev/research/polymarket/) · [Simplified Chinese](README.zh.md)

**How many distinct bets would a follower actually take?** This quantitative study of copy trading examines three questions. Which trades depend on the same event? Can each record be linked to a market? How much of a trade could execute at the quoted price?

## One fill per game reduced simulated fills from 36 to 28

The baseline replay covered **36 distinct markets**. Twelve simulated fills depended on just **four games**. Limiting each game to one fill removed eight fills, a **22.2%** reduction in the count. Estimating the change in financial exposure would also require position sizes and directions.

![The same 24 other fills appear in both replays. Fills on the four games fall from 12 to 4.](event-overlap/event-overlap.png)

### Historical replay · 1–14 December 2026

A winner market and a score market can settle on the same game. Grouping by event revealed four clusters of 4, 3, 3 and 2 fills. The remaining 24 fills appeared in both replays. Their independence has not been established.

| Calendar used for replay | Baseline | One fill per game | Difference |
|---|---:|---:|---:|
| Beijing time (UTC+8) | 36 | 28 | −8 |
| UTC | 35 | 27 | −8 |

Changing the day boundary moved the totals by one fill. The eight-fill difference held under both calendars.

[Read the analysis](event-overlap/) · [Counts by group](event-overlap/group-counts.csv) · [Calendar cross-check](event-overlap/replay-counts.csv) · [Original note](https://fangnster.pages.dev/notes/polymarket-event-overlap/)

## Data quality · 14 daily checks, up to 1,093,323 records per check

From 5 to 18 December 2026, **100% of eligible maker and taker records** mapped to a market in each check. All had an event group ID. Eligibility required a collected, confirmed record with a nonempty token ID.

![Daily checks ranged from 265,876 to 1,093,323 records, with complete market mapping in each window.](data-quality/coverage.png)

**What the check establishes.** The lookup succeeded for the records examined. A game split across two event groups can still pass this test. Compare group assignments with the fixture schedule before interpreting concentration. Overlapping windows and multiple roles per trade prevent summing daily counts as unique trades.

[Method and limits](data-quality/) · [Daily counts](data-quality/coverage.csv) · [Original note](https://fangnster.pages.dev/notes/polymarket-data-quality/)

## Execution feasibility · What can a follower buy at 47¢?

**Worked example with fictional quotes and quantities.** A follower wants 100 contracts. The best ask covers only 20 at $0.47. Another 50 at $0.49 bring the displayed total to **70 contracts for $33.90**. Pricing the remaining 30 requires more depth.

![Of 100 requested contracts, 20 are offered at 47 cents, 50 at 49 cents and 30 have no visible price in the example.](order-book-example/quoted-depth.png)

[Work through the example](order-book-example/) · [Fictional depth table](order-book-example/fictional-depth.csv) · [Original note](https://fangnster.pages.dev/notes/replaying-a-trade/)

## Research method and next test

- **Wallet analysis.** Group fills by underlying event before using market counts as a diversification signal.
- **Point-in-time replay.** A follow-up test would restrict each decision to information available at that instant, then compare a follower’s fills under different delays and liquidity constraints.
- **Execution quality.** Report filled quantity, average execution price and unfilled quantity separately. The public results do not establish live profitability or a repeatable wallet ranking.

## Data and citation

The [data guide](DATA.md) explains how to verify the totals, what the labels mean and which conclusions the data support. This independent research collection contains public aggregates and an illustrative example. It reports no live performance. Source code, trading strategies, parameters and wallet records remain private.

Cite the [individual notes](references.bib) for specific results or use [CITATION.cff](CITATION.cff) for this collection. This project is independent of Polymarket.
