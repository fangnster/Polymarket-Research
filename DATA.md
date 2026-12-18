# Data guide

[Polymarket Research](README.md) · [Ning Fang](https://fangnster.pages.dev/about/) · [Simplified Chinese](DATA.zh.md)

## Historical replay

The two tables report **simulated fills** from the [December 2026 note](https://fangnster.pages.dev/notes/polymarket-event-overlap/). The public [figure data](https://fangnster.pages.dev/figures/events.csv) give the Beijing totals. The note also supplies the group sizes and UTC cross-check. Both tables use counts, with no position sizes or financial returns.

- [group-counts.csv](event-overlap/group-counts.csv) uses the Beijing calendar. Rows A–D label the four repeated games in the order of their published counts. The last row combines all other fills. The two numeric columns count fills in the original and comparison outputs. The first four rows sum to 12 and 4. Adding 24 to both gives 36 and 28.
- [replay-counts.csv](event-overlap/replay-counts.csv) lists totals by calendar. The last column equals baseline minus comparison. The two rows overlap and should never be added together. The 22.2% figure uses the Beijing denominator of 36.

## Fictional order book

[fictional-depth.csv](order-book-example/fictional-depth.csv) is a hand calculation from a [separate illustrative note](https://fangnster.pages.dev/notes/replaying-a-trade/). Every row is invented. Prices and cumulative costs are in US dollars. Quantities are counts of contracts. Each row adds the displayed quantity at that price to the previous total. The running cost is the sum of price times quantity across the displayed levels.

The arithmetic is 20 × 0.47 + 50 × 0.49 = 33.90 dollars. The denominator for the average price is 70 contracts. The other 30 have no price in the table. Do not combine this example with the historical replay.

## Market mapping coverage

[Daily audit data](data-quality/coverage.csv) · [Research note](data-quality/)

| Field | Interpretation |
|---|---|
| audit_date_utc_plus_8 | Audit date in Beijing time |
| eligible_role_rows | Finalized maker and taker observations with a token ID |
| mapped_role_rows | Eligible rows with a market match |
| coverage_pct | 100 × mapped rows / eligible rows |
| missing_event_group_keys | Distinct matched tokens lacking an event group ID |

Adjacent audit windows overlap. The counts describe the sample available in each window. They do not estimate unique trades or establish that the assigned groups are correct.

The files support arithmetic checks and redrawing the figures. They do not contain the inputs needed to reconstruct individual trades or rerun the underlying study.
