# Data guide · 数据说明

[Polymarket Research](README.md) · [中文概览](README.zh.md) · [Ning Fang](https://fangnster.pages.dev/about/)

## Historical replay · 历史回放

The two tables report **simulated fills** from the [December 2026 note](https://fangnster.pages.dev/notes/polymarket-event-overlap/). The public [figure data](https://fangnster.pages.dev/figures/events.csv) give the Beijing totals. The note also supplies the group sizes and UTC cross-check. Both tables use counts, with no position sizes or financial returns.

- [group-counts.csv](event-overlap/group-counts.csv) uses the Beijing calendar. Rows A–D label the four repeated games in the order of their published counts. The last row combines all other fills. The two numeric columns count fills in the original and comparison outputs. The first four rows sum to 12 and 4. Adding 24 to both gives 36 and 28.
- [replay-counts.csv](event-overlap/replay-counts.csv) lists totals by calendar. The last column equals baseline minus comparison. The two rows overlap and should never be added together. The 22.2% figure uses the Beijing denominator of 36.

[中文原文](https://fangnster.pages.dev/zh/notes/polymarket-event-overlap/)里的数字都是模拟成交笔数。分组表按北京时间统计，前四行合计从 12 笔变成 4 笔，两列各加上其他 24 笔，得到 36 和 28。日期对照表的最后一列为两次回放的差值。两个日期口径有重叠，不能相加。

## Fictional order book · 虚构订单簿

[fictional-depth.csv](order-book-example/fictional-depth.csv) is a hand calculation from a [separate illustrative note](https://fangnster.pages.dev/notes/replaying-a-trade/). Every row is invented. Prices and cumulative costs are in US dollars. Quantities are counts of contracts. Each row adds the displayed quantity at that price to the previous total. The running cost is the sum of price times quantity across the displayed levels.

The arithmetic is 20 × 0.47 + 50 × 0.49 = 33.90 dollars. The denominator for the average price is 70 contracts. The other 30 have no price in the table. Do not combine this example with the historical replay.

[中文示例](https://fangnster.pages.dev/zh/notes/replaying-a-trade/)中的两行报价全部虚构。单价和累计金额以美元计，数量单位为份。累计金额为各档单价乘以数量后求和。算均价时只用两档覆盖的 70 份。此表与历史回放没有关联。

## Market mapping coverage · 市场映射覆盖率

[Daily audit data](data-quality/coverage.csv) · [Research note](data-quality/) · [中文说明](data-quality/README.zh.md)

| Field | Interpretation | 含义 |
|---|---|---|
| audit_date_utc_plus_8 | Audit date in Beijing time | 北京时间的检查日 |
| eligible_role_rows | Finalized maker and taker observations with a token ID | 已确认且代币编号非空的挂单方和吃单方记录数 |
| mapped_role_rows | Eligible rows with a market match | 能查到市场的记录数 |
| coverage_pct | 100 × mapped rows / eligible rows | 能查到市场的记录占比，单位为百分比 |
| missing_event_group_keys | Distinct matched tokens lacking an event group ID | 查到市场但缺少事件分组标识的去重代币数 |

Adjacent audit windows overlap. The counts describe the sample available in each window. They do not estimate unique trades or establish that the assigned groups are correct.

相邻检查的时间窗口有重叠。每天的数字只描述该窗口内的样本，无法据此统计独立成交笔数或判断分组是否正确。

The files support arithmetic checks and redrawing the figures. They do not contain the inputs needed to reconstruct individual trades or rerun the underlying study.

这些汇总表可用于核对算术和重绘图表，无法用于还原单笔交易或重跑原始研究。
