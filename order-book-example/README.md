[Polymarket Research](../README.md) · Fictional example · [Simplified Chinese](README.zh.md)

# What could a Polymarket follower buy at 47 cents?

[Ning Fang](https://fangnster.pages.dev/about/) · 16 December 2026 · [Original note](https://fangnster.pages.dev/notes/replaying-a-trade/)

**All prices and quantities below are invented.** They illustrate a measurement error in a replay and have no connection to the historical sample in the [event study](../event-overlap/).

Suppose a wallet bought 100 contracts at 40 cents each. By the time a follower sees the market, the lowest displayed offer is 47 cents. Multiplying 100 by that price would assume that somebody had offered all 100 at 47 cents. Here is the book I used to check that assumption.

![A fictional order book covers 20 contracts at the first price and 70 across both prices, leaving 30 unpriced.](quoted-depth.png)

| Displayed price | Quantity at this price | Cost at this level | Cumulative quantity | Cumulative cost |
|---|---:|---:|---:|---:|
| $0.47 | 20 | $9.40 | 20 | $9.40 |
| $0.49 | 50 | $24.50 | 70 | $33.90 |

At the first price the book covers 20% of the desired quantity. Including the second level brings coverage to 70%. For those 70 contracts, the weighted average price is $33.90 ÷ 70 ≈ **48.43 cents**. Nothing here prices the remaining 30.

This arithmetic assumes the displayed offers remain available and ignores fees. The actual book can change before an order arrives. A historical trade price alone leaves the available quantity unknown.

[Fictional CSV](fictional-depth.csv) · [Data guide](../DATA.md) · [Polymarket order book documentation](https://docs.polymarket.com/market-data/prices-order-books)
