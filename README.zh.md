# Polymarket 研究

**一个钱包的交易涉及多少场比赛？跟单的人看到一个报价，能按这个价格买到多少份？**

[方宁](https://fangnster.pages.dev/zh/about/) · [研究主页](https://fangnster.pages.dev/zh/research/polymarket/) · [English](README.md)

我用历史回放研究 Polymarket 上的钱包行为和跟单。看交易记录时，我会先核对两件事。几个不同的市场，可能都在押同一场比赛。屏幕上显示的最低卖价，也可能只够买到一小部分合约。

## 01 · 12 个市场，背后只有 4 场比赛

**历史回放 · 2026 年 12 月**

我数到 36 笔模拟成交，对应 36 个市场编号。按比赛归组后，发现其中 12 笔只涉及 4 场比赛。两次回放的总数从 **36 笔变为 28 笔**，少掉的 8 笔全在这 4 场里。其余 24 笔在两份清单中都能找到。

![四场比赛对应的模拟成交从 12 笔变为 4 笔，其余 24 笔保持不变。](event-overlap/event-overlap.png)

成交笔数少了 22.2%。风险究竟变了多少，还得看各笔持仓的方向和金额。

[研究笔记](event-overlap/README.zh.md) · [分组数据](event-overlap/group-counts.csv) · [日期口径对照](event-overlap/replay-counts.csv) · [网站原文](https://fangnster.pages.dev/zh/notes/polymarket-event-overlap/)

## 02 · 看到 47 美分，能买到多少份？

**手算示例 · 所有价格和数量均为虚构**

假设跟单者想买 100 份。47 美分的卖单只有 **20 份**。再往上一档，49 美分还有 50 份。把这两档加起来，一共 70 份，合计 33.90 美元。剩下 30 份要花多少钱，从这两档报价看不出来。

![虚构的 100 份需求中，47 美分有 20 份，49 美分有 50 份，剩余 30 份超出图中两档报价。](order-book-example/quoted-depth.png)

[手算过程](order-book-example/README.zh.md) · [虚构报价表](order-book-example/fictional-depth.csv) · [网站原文](https://fangnster.pages.dev/zh/notes/replaying-a-trade/)

## 03 · 每条记录都能找到对应的市场吗？

**数据核查 · 2026 年 12 月 5 日至 18 日**

我连续 14 天检查交易记录。每次纳入核查的挂单方和吃单方记录都能查到市场，也都有事件分组标识。即使把同一场比赛拆进了两个组，这项检查也可能通过。

![每天核查的记录数介于 265,876 和 1,093,323 之间，映射率均为 100%。](data-quality/coverage.png)

[核查方法和局限](data-quality/README.zh.md) · [每日数据](data-quality/coverage.csv) · [网站原文](https://fangnster.pages.dev/zh/notes/polymarket-data-quality/)

## 数据及引用

[数据说明](DATA.md)列出了每张表的口径和核算方法。仓库提供数据核查汇总、历史回放汇总和虚构示例，不报告实盘收益。核心代码、交易策略、参数和钱包记录均未公开。

引用单篇研究可使用 [BibTeX](references.bib)，引用整套资料可使用 [CITATION.cff](CITATION.cff)。这是个人独立研究，与 Polymarket 官方无隶属关系。
