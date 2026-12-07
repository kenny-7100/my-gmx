# GMTrade Crypto USDC-USDC GLV 波动与延迟套利调查

核验日期：2026-12-07。用户要求深入分析指定池最近两天的波动及“延迟套利攻击”说法，随后追问全站所有池合计损失；全站交易固定截止北京时间 12 月 7 日 11:24:13。本文为只读调查，不是协议方事故公告或最终资金审计；未修改协议、前端、Linear 或线上配置，未发送消息、签名或广播。

## 结论与置信边界

**公开事件与链上交易高度支持：一批秒级短线交易者在底层 BTC、SOL、ETH USDC 市场持续获利，LP 承担损耗，是这只 GLV 此轮净值骤降的重要原因；随后多签向底层市场补入资产并销毁对应新铸 GM，解释大幅反弹。** 特征符合延迟套利/有信息优势的短线流量，不宜仅归因于图表延迟、正常 GLV 申赎或 USDC 脱锚。

但本轮尚未完成跨交易所逐笔时钟/基差校正、全部历史 price feed 重放、keeper 接收/调度日志及地址资金归属调查。不能将统计筛选的 23 个地址定性为同一攻击者，不能最终认定某一 oracle/keeper 故障或合约校验绕过，不能把全部底层市场盈利或可疑地址净收益等同于该 GLV 单独承担的损失。反弹不证明漏洞已修复或投资者已获全额补偿。

## 对象、来源与版本

- [用户指定页面](https://gmtrade.xyz/pools/poolDetail/GLV/7uwzUKKbXHNmpC5x67apE7JgAmPoWWQpCf7jJZRTqjMk)。GLV mint：`7uwzUKKbXHNmpC5x67apE7JgAmPoWWQpCf7jJZRTqjMk`；GLV account：`FFht5uQqaopvmCYCyxoDaScGNoQGwZjPw7Qu3w8GCnaT`；Store program：`Gmso1uvJnLbawvw7yezdfCDcPydwW2s2iqG3w6MDucLo`。
- 生产 HTML 当前加载 `https://gmtrade.xyz/assets/index-EYmfS5ii.js`；脚本确认 Web backend、Core SQD、RPC 与 keeper 地址。原生浏览器访问 host/native pipe 不可用，未使用新 Chrome profile 或 DevTools 替代；页面数据取自公开 HTTP 接口并与链上抽样交叉核对，未声称完成浏览器 UI 验收。
- SQD：`https://gmx-solana-sqd.squids.live/gmx-solana-base:prod/api/graphql`。查询未返回 GraphQL errors，首轮 `squidStatus.height=478433815`。原始交易抓取截至约 `2026-12-07T03:24:13Z`；不是持续监控。
- Web：`https://gmtrade-web-backend.gmtrade.xyz/v2/cache/daily/glvPrices?token=7uwzUKKbXHNmpC5x67apE7JgAmPoWWQpCf7jJZRTqjMk&duration=30&type=GLV`，返回真实日序列，包含下跌和反弹；日桶时间不等于桶内实际估值事件时间。
- RPC：`https://rpc-1.gmtrade.xyz/`，请求加 `Origin: https://gmtrade.xyz`。`getGenesisHash` 为 Solana mainnet `5eykt4UsFv8P8NJdTREpY1vzqKqZKvdpKuc147dw2N9d`；抽样交易均 `finalized` 且 `meta.err=null`。
- 本轮 `ls-remote origin refs/heads/main` 核对协议 `15bedeb8be949184e248bd502a2d46b154176e0b`、旧前端 `d552e854d01e1c145c8b90cbc3c82003a92b4e1f`、SQD `554923b113f1209f4e9a9d4c2df4a96222d1b3bb`，本地 HEAD 一致，未移动 checkout/gitlink。协议源码用于解释机制，不将 main SHA 当作已证明的链上部署 SHA。

原始 JSON、生产脚本、聚合摘要与图保留在本机忽略目录 `.local/investigations/glv-20261207/`。长期证据以本文的公开交易链接、查询方法和定量结果为准，不依赖本机目录成为唯一记忆。

## 价格序列：先跌约 45%，补入后仍较峰值低约 25%

直接用 `GlvPricing.value / supply` 计算整枚 GLV 事件估值：value 为 USD20，supply 为 LP9，因此整枚价格为 raw 比值乘 `10^-11`。未使用图表像素或未经校验的价格小数。该值随存入/取出采用最大/最小估值边界，不能无条件称作同一方向、连续可成交的价格。

| 北京时间 | 事件与价格 | 说明 |
| --- | --- | --- |
| 12-05 06:24:24 | Withdrawal，$1.8834446021 | 本次原始事件窗口内峰值，min 估值 |
| 12-05 07:59:27 | Withdrawal，$1.7892595709 | 已开始明显下跌 |
| 12-05 13:30:08 | Withdrawal，$1.1004572197 | 大幅损耗已显现 |
| 12-05 17:05:12 | Deposit，$1.0277805713 | max 估值同样接近低点 |
| 12-05 17:14:31 | Withdrawal，$1.0275440151 | 原始事件最低值，较峰值 -45.4434% |
| 12-05 21:46:29 | Withdrawal，$1.0325782304 | 补入/销毁前仍处低位 |
| 12-05 22:19:08 | 多签销毁底层 GM | 下节说明 |
| 12-05 22:49:24 | Deposit，$1.4486326129 | 销毁后首个抓到的 GLV 估值事件 |
| 12-06 22:50:07 | Deposit，$1.4195705693 | 本轮最新原始事件，较峰值 -24.6290% |

最后一行不是 12 月 7 日实时可成交报价。该原始事件是同小时第二笔，小时表取首笔，所以小时表最新 $1.41949881092 与原始最新值略有差别。小时采样来自 SQD `GlvPriceHourlyProcessor`，每小时取第一个 `GlvPricing`，没有事件就没有点；`updateTime` 是索引产出时间，不是交易 oracle 延迟。小时点不能定位精确下跌起止或证明每秒都有这个价格。

两边估值差异不足以解释整个跌幅：低位前后 Deposit 与 Withdrawal 都在约 $1.028，恢复后相邻小额 Deposit/Withdrawal 均在约 $1.452。不能仅用最大/最小估值方向切换解释约 40% 的反弹。

### GLV 金额口径：剔除正常申赎后的净估值损失

用户追问实际损失后，沿本轮峰值事件至最新原始事件建立估值桥，均采用事件执行前的 value/supply，计入起点动作、排除终点尚未执行的动作。按 Deposit 的 inputValue 作为流入、Withdrawal 的 inputValue 作为赎回份额的估值流出；逐笔重放 minted/burned GLV 数量，与终点 pre-event supply 完全一致。

- 起点：北京时间 12 月 5 日 06:24:24，GLV value **$1,355,252.811901**。
- 补入前最后一个 GLV 事件：12 月 5 日 21:46:29，value **$710,306.625796**；区间存入估值 **$1.027571**、取出估值 **$35,622.124422**，故剔除正常申赎的净估值损耗为 **$609,325.089254**。
- 最新终点：12 月 6 日 22:50:07，value **$966,892.327624**；完整区间存入估值 **$10.177133**、取出估值 **$44,317.872120**，故净估值损失为 **$344,052.789290**。
- 计算式：`起点 value + 区间 GLV 存入估值 - 区间 GLV 取出估值 - 终点 value`。底层补入/烧 GM 带来的受益已包含在终点价值，不能再把三市场合计 $402,383.78 全额扣一次。

因此，对“这一窗口这只 GLV 总共还损失多少”的回答为 **约 $34.4 万净估值损失，补入前约 $60.9 万**。这包括期间已退出份额经历的损耗；若只对终点仍存续的 681,116.070256240 份按起点每份价格计算缺口，则为 **$315,952.058308**，不能混用两者。持续持有固定数量 GLV 的估值损失率为 **24.6290%**。

此估值桥仍不是最终攻击资金审计：窗口从所查峰值起，已包含其间普通交易盈亏、费用与底层补入，未把各因素逐一归因；赎回按 GLV inputValue 估值，非所有用户最终到账现金净额；起点 Withdrawal/min 与终点 Deposit/max 的边界也不完全一致。金额用于回答有明确时间窗的池估值损耗，不能标为精确的“纯攻击已实现损失”或任意持有人自买入以来的实际亏损。

## 底层市场与可疑交易群体

GLV 的 USDC-USDC 命名指抵押资产组合，不保证美元本金稳定。GLV 持有多个 GM 市场份额，交易者盈利会减少底层 LP 的经济权益。按 `glvAccountInfos.owner_eq=FFht...` 查到 19 个历史成员条目，其中 12 个非零，包含 BTC、SOL、ETH 及部分山寨币；不能只查 GLV 自身申赎。

本轮抓取这 12 个非零成员自 `2026-12-04T00:00:00Z` 起的 `tradeEvents`，按 `[timestamp_ASC,id_ASC]` 以 10,000 分页，四页分别 10,000 / 10,000 / 10,000 / 4,434，ID 去重后 34,434 条。对 12 月 4–6 日闭合 UTC 日逐市场汇总，`pnlPnl` 与 `marketDailyStats.dailyTradesPnl` 完全一致。日统计的 count/volume 还包含其他类型业务，不能把它们和单纯 `tradeEvents` 数量/成交量混为同一口径。

以下使用原始 `tradeEvents` 的永续名义成交量和毛盈亏。日期为 UTC 12 月 5 日，即北京时间 12 月 5 日 08:00 至 12 月 6 日 08:00：

| 底层市场 | 永续事件数 | 永续名义成交量 | 交易者已实现毛盈亏 |
| --- | ---: | ---: | ---: |
| BTC/USD USDC-USDC | 7,980 | $795,652,571.81 | +$315,706.72 |
| SOL/USD USDC-USDC | 7,629 | $762,198,716.49 | +$271,718.37 |
| ETH/USD USDC-USDC | 5,009 | $462,181,715.01 | +$166,390.96 |
| 三者合计 | 20,618 | $2,020,033,003.31 | +$753,816.05 |

成交量按 `abs(afterSizeInUsd-beforeSizeInUsd)` 求和，开仓和平仓各计一次，是反复周转的名义量，不是进入协议的新增资金。

为识别高频模式，采用事后描述性筛选：窗口内至少 100 次减仓、以 `beforeIncreasedAt` 估算的持仓时长中位数不超过 10 秒、累计 `pnlPnl > $5,000`。满足者 23 个，集中在上述三个市场：

- 14,803 条事件，7,369 次减仓；6,123 次毛盈亏为正、1,246 次为负，毛胜率 83.0913%。该筛选包含盈利条件，因此不能作为未筛选总体胜率或无偏统计显著性检验。
- 对全部 7,369 次减仓按 position 配对本轮实际开仓事件，均找到完整平仓配对；按两笔区块时间差，中位持仓 6 秒，6,911 次（93.7848%）不超过 10 秒。头部各地址的单独持仓中位数多为 6–7 秒。
- 名义成交量 $1,960,867,724.83；已实现毛盈亏 +$777,012.18；减仓已实现 price impact 合计 +$13,692.41，`priceImpactDiff` 合计为零。
- order+borrowing 费用按 USDC6 合计约 $379,902.50；另有 funding 23.683802 USDC、liquidation 52.205388 USDC。按毛 PnL + 减仓 impact - 上述费用估计剩余约 $410,726.21，未减 SOL 执行费、交易费、链外对冲及其他成本，也未完整核对 funding claim/钱包现金流；USDC 按近 $1 估计。不能称为攻击者最终净利润。
- 主要盈利集中在北京时间 12 月 5 日 07:00–15:00 左右，最高 UTC 02:00 一小时约 +$241,289.94；少量尾仓直到北京时间 17:06 才结束。窗口内未再看到该筛选群体后续相同交易，不证明所有攻击者都停止或机制已修复。

代表地址及全窗口毛盈亏：

| 地址 | 毛盈亏 | 减仓次数 | 毛胜率 | 持仓中位数（state 时间估计） |
| --- | ---: | ---: | ---: | ---: |
| [28GbCK…mqJqC](https://solscan.io/account/28GbCKvMogZZ3UVr7rP53Lg1AuYhCa6USNx1yy4mqJqC) | +$49,777.09 | 337 | 84.57% | 7 秒 |
| [7JpDa4…uxUda](https://solscan.io/account/7JpDa4HPRxkVZQC57Gh7jVjafTUteL87bAyqYeruxUda) | +$46,524.42 | 342 | 87.72% | 7 秒 |
| [BeZpLs…UGFqh](https://solscan.io/account/BeZpLsZnAS1RPbeDGJ5fh9wSDLy9DMD22rFmQEuUGFqh) | +$45,250.10 | 338 | 84.32% | 7 秒 |

并未证明这些地址共同控制。$777,012.18 覆盖 UTC 12 月 4 日至 7 日约 03:24，不能拿它与仅 UTC 12 月 5 日三市场的 $753,816.05 直接比较来计算占比。

## 一组链上 round trip：有效报告仍可能有秒级经济延迟

地址 `28GbCK...` 的 BTC short 例子，时间全部为北京时间 12 月 5 日：

| 时间 | 链上事实 |
| --- | --- |
| 08:34:37 | [创建订单](https://solscan.io/tx/2CvGQMfigaZKg5dg66tbAFp7MHQm2xiztmiYzq7nVYzzro5Q2VEsPGHKnRkE3Cju8x1YkzV9zYAdCTnX2beNv5jy)，slot 477576832 |
| 08:34:39 | 后续开仓使用的 Chainlink v3 报告 observation 时间 |
| 08:34:41 | [发布该报告](https://solscan.io/tx/JjchEijifV6TLbLG4qNzimp8erHLJT3MA1qW4TgNpc9mPTCDAhnNCfDoUuC74cAyFEopEjAbWNXx75wwtu6sjDF)，slot 477576849 |
| 08:34:42 | [执行 short 开仓](https://solscan.io/tx/32hARWXPmX96hyxeUTYH6gvTRii5gwyWqQ784EUad5ByX15vZa9dVchXR2XXE8FMgdT9VqmNT4KPDzkg7p9hfSwH)，名义约 $76,983.42，执行价 $45,006.09179385 |
| 08:34:44 | 后续平仓使用的 Chainlink v3 报告 observation 时间 |
| 08:34:48 | [发布平仓报告](https://solscan.io/tx/2m25eSvAZGpcrG5fYVXQeQ2hH5GW2T9Fs3wby1qZ7wMpmvscFUn4cN7Y63oDMmxu8CN5mgNKLBNskEWtSw3iZLxR)，slot 477576882 |
| 08:34:49 | [执行 short 平仓](https://solscan.io/tx/2vDs6aCB9zXTqvP2ybJZD1DFpBzHqD9acTLnb8bpB6VByCgKqqcggidq2hhh3MtKMcJ8H3HbjDnvYKrG1kRCEcWE)，执行价 $44,955.22150815，毛盈亏 +$85.443097846 |

执行开平仓相隔 7 秒；报告 observation → 发布 → 执行分别为开仓约 2+1 秒、平仓约 4+1 秒。交易执行剩余账户中使用的是不同 price feed account，按各自实际账户追溯；不能只跟踪固定一个 feed buffer，然后把未更新误认为该次交易用旧数据。

报告原始数据来自交易 `update_price_feed_with_chainlink_idempotent` 的 Borsh bytes 参数，用 Snappy raw 解压 signed report，再按 ABI offset 读 v3 report。开仓报告 benchmark=$45,007.69319828545、bid=$45,002.86568066743、ask=$45,011.134209356545；与后续交易引用的同一 feed ID 和价格匹配。平仓报告 benchmark=$44,955.927373972475、bid=$44,952.21368131787、ask=$44,960.156944459518。解码方法对应协议 `crates/chainlink-datastreams/src/report.rs` 和 `utils.rs`。

值得协议侧重点解释的是：该开仓报告原始 bid/ask 全价差约 **1.84 bps**，实际交易 `pricesIndexMin/Max` 为 $45,007.47 / $45,007.91，全价差只有约 **0.098 bps**，收窄约 **18.8 倍**，交易日志也显示 `[Oracle] price is adjusted`。协议 main 中 `try_adjust_price_with_max_deviation_factor` 会把超出 reference±factor 的上下边界向内收窄，行为与样本一致。这里的窄价差是边界选择成本，order fees 和 position impact 仍另外存在；不能把它当作全部交易成本，也不能仅凭它认定根因已闭合。

协议源码存在价格最大年龄、future、跨币种时间范围、订单创建后 oracle ts 与 slot 等校验，见 `programs/store/src/states/oracle/validator.rs`、`time.rs`、`ops/order.rs`。该样本确实使用创建之后的报告，未证明绕过这些校验。源码默认 `OracleMaxAge=3600` 不等于线上实际配置，不以默认值声称线上接受一小时前的价格。

秒级报告通过合法性检查，和报告相对更快市场仍有经济滞后可以同时成立。要最终证明延迟套利，需要逐笔证明订单决策时已可知方向、执行落后于同步基准、平仓系统性兑现优势。当前“秒级大量往返＋高毛胜率＋集中抽走价值＋3–5 秒报告链路＋明显收窄价差”是强一致性证据，不能替代最后这一步。

补查 Binance BTCUSDT spot 1 秒 K 线成功，futures aggTrades 该窗口因接口只允许最近两天而拒绝，futures 1 分钟 K 线成功。现货/永续和美元/USDT 基差、时钟均未逐笔校正；没有据这些不完全可比数据断言 Chainlink 上游错误、被操纵或 keeper 在每次执行均给出了特定 bps 优势。

## LP 损失为何不能用交易者“净利润”替代

23 地址 order fee 约 379,793.40 USDC，其中 receiver 约 375,995.45、pool 约 3,797.94，约 **99% / 1%**。借贷费用约 109.10 USDC，其中 receiver 约 108.01。它们付出的约 $38 万费用，大部分并没有直接回到承受对手盘损失的 LP primary pool。

因此 LP 的经济损耗与交易者扣费后约 $41 万收益不是同一数值；要分别对 PnL、position impact pool、LP fee、protocol receiver、GLV 持有 GM 的比例和外部 LP 进行资产负债桥接。本文未完成该 GLV 全时序 ownership 加权的最终损失审计。峰值到低点固定 GLV 持仓的事件估值跌幅 -45.44% 是直接观察，不需要用缩水 TVL 代替每份损失；供给同期也发生正常赎回。

## 反弹：补入 USDC 后烧掉对应新 GM

北京时间 12 月 5 日：

| 时间 | 市场补入 USDC | 新铸 GM | 执行交易 |
| --- | ---: | ---: | --- |
| 21:56:24 | BTC 146,604.436257 | 293,046.318113012 | [BTC 存入](https://solscan.io/tx/3maZtRQdWBvPuq5NVwaZpi6Ht7piCDbyaDwzMBf8bT3VihJ22LLkpfCySbTZFLUhr3GwdfbSYejs3e8yW7eJFCKC) |
| 21:56:41 | SOL 158,020.054080 | 255,275.427409943 | [SOL 存入](https://solscan.io/tx/4N4XFcVPkStSr9WUwTnEiCPkYM8wheA816jN3Rc3rMtzHu1VnaBhttvhxpVax2NGtrRdgg2oN4GBYy8QBHxQDyeL) |
| 21:56:55 | ETH 97,759.290346 | 146,477.931438927 | [ETH 存入](https://solscan.io/tx/5UM9AoSQrq4yNkSRPfLZUMzhYmmnNGq1JqAVNWz3aQoab4XTGYqsJoBPW4ABEGghZg6Szw9RtcYDeNxoQpVMVvvm) |
| 合计 | **402,383.780683** | 不同 mint 不相加 | 三市场资金，不等于全部归本 GLV |

随后 [22:19:08 多签交易](https://solscan.io/tx/3mWKdGWb9BQjknjZSwPb2gHKxCTjevTjKyH8X4FRcWXxhXdMRTKQHCN2BhmzaG86gkGzfWC7ensBRrDpv5dK3Yht)，slot 477808122，`VaultTransactionExecute` 内部对上述三份 GM 各执行 `burnChecked`，数量逐一完全匹配新铸数量，持有人/authority 为 `ES3bftXyHZ87pWKc8QeFcmhhB7cuEGm1fw1mu3ZxFP6R`。同笔交易还烧了三种其他市场 GM，未将它们的补入额混入上面这只 Crypto GLV 的三市场小计。

普通存款会同时增加池资产和 GM 供给，通常不直接提高每份 NAV；随后销毁 GM，资产留在池里，剩余份额的权益上升，GLV 作为 GM 持有人受益。这解释为何 GLV supply 约 685,168 份基本不变时，事件价格能从约 $1.033 恢复到约 $1.449。22:49 首笔 GLV Deposit 的 inputValue 仅约 $0.09996，不能把它误认成带来反弹的大额 GLV 申购。

这是可验证的经济补入/销毁行为。本文未取得协议官方说明或核实多签法律主体、资金最初来源与补偿方案，故不将其写成官方承诺或已确认全额赔付。提前低位退出的用户也不能仅凭这笔烧 GM 被认为已获补偿。

## 全站所有底层 GM：交易结算损耗与补入

用户进一步追问全站总损失。本节按底层 GM 汇总，GLV 是 GM 的持有人，不再把 GLV 损失加一次。覆盖全部市场而非只取前述 12 个 GLV 成员；固定窗口为 UTC `2026-12-04T00:00:00Z` 至 `2026-12-07T03:24:14Z`（右端不含），即北京时间 12 月 4 日 08:00 至 12 月 7 日 11:24:14，包含异常发生前后的完整交易记录。

### 全站永续交易结算口径

按 UTC 日拆查询、每页 10,000 条、`orderBy:[timestamp_ASC,id_ASC]`，12 月 4 日分页为 10,000 / 10,000 / 7,487，5 日为 10,000 / 10,000 / 6,285，6 日 5,445，7 日截止点前 1,752。ID 去重后 **60,969** 条事件、**82** 个有永续事件的市场，其余无事件市场对本项为零。12 月 4–6 日的全部逐日逐市场毛 PnL 与 `marketDailyStats.dailyTradesPnl` 一致，无不匹配；原始交易算出的逐日扣费后 PnL 同样与日表一致。

| 项目 | 美元事件估值 |
| --- | ---: |
| 全站交易者已实现毛 PnL | +855,317.573203 |
| 减仓已实现 position impact | +13,215.852731 |
| 减仓 priceImpactDiff | 0 |
| 永续交易直接留给 pool 的费用 | 6,281.727781 |
| **池子永续交易结算净支出** | **862,251.698152** |
| 另行进入 receiver 的永续费用 | 621,885.780012 |
| 全站交易者扣上述费用后的结算收益 | +240,365.918141 |

每条事件先用整数计算，最后转 USD20：`pnlPnl +（仅减仓的 priceImpactValue-priceImpactDiff）-poolFeeUsd`；费用价格按 `flags & 2` 选择 `pricesLongMax` 或 `pricesShortMax`。`poolFeeUsd = (orderPool + borrowingTotal-borrowingReceiver + liquidationTotal-liquidationReceiver) × collateralPrice`。不能把所有市场抵押资产都按 USDC6/$1 估算。Funding 是交易者间支付，不在此公式当作 LP 收入或损失；执行 gas、链外对冲等也不在内。

该 **$862,251.70 是永续交易结算对池资产的净支出估计**，不是全站 GM/GLV NAV 差额或最终纯攻击损失。尤其 position impact 同时有专门 reserve 的变化：正 impact 会减少 primary 资产并减少 impact reserve，不能未经 reserve/负债桥接就把全部结算净支出等同于可赎回 LP 净值下降。仅毛 PnL 减直接 pool fee 为 $849,035.85；这也不能替代包含 reserve、未实现 PnL、借贷应计和抵押资产涨跌的完整 NAV 桥。其他 swap/申赎业务的 pool 费用未纳入此“永续结算”小计；已闭合的 12 月 4–6 日这部分共约 $2.10，不影响万元级结果。

| 市场 | 永续结算净支出（美元） |
| --- | ---: |
| SOL/USD USDC-USDC | 315,567.18 |
| BTC/USD USDC-USDC | 305,449.51 |
| ETH/USD USDC-USDC | 212,581.09 |
| 其余全部市场净和（含盈利抵销） | 28,653.93 |
| **全站合计** | **862,251.70** |

窗口敏感性检查：仅取异常集中时段 UTC 12 月 4 日 22:00 至 5 日 10:00，即北京时间 12 月 5 日 06:00–18:00，22,754 条事件的同口径净支出为 $862,177.69。与扩大窗口结果接近，不代表窗口内其他普通交易都属于攻击。

### 六池补入与结算缺口

除前述三个 USDC 主池外，已把同笔多签 burn 的另外三种 mint 反查到存入交易。三笔 RPC 均 finalized、`meta.err=null`，其 `mintTo` 数量分别为 2,293.763343366 / 752.258818145 / 3,674.494133756 GM，逐一与 22:19:08 多签 `burnChecked` 相符。

| 市场 | 实际补入资产 | 存入事件 min 价格估值（美元） |
| --- | ---: | ---: |
| BTC USDC-USDC | 146,604.436257 USDC | 146,563.39 |
| SOL USDC-USDC | 158,020.054080 USDC | 157,974.70 |
| ETH USDC-USDC | 97,759.290346 USDC | 97,731.92 |
| SOL WSOL-USDC | 3,261.564441 USDC | 3,260.65 |
| LINK WSOL-USDC | 543.716853 USDC | 543.56 |
| SOL WSOL-WSOL | 22.006892070 WSOL | 1,214.34 |
| **合计** | **406,189.061977 USDC + 22.006892070 WSOL** | **407,288.56** |

另外三笔公开交易：[SOL WSOL-USDC](https://solscan.io/tx/Cyi6qoXPJwo6MwJFeX15qWMziVu2tydaAdNVZXutSDghGiW7HxHShVfHKGAmJFYQxq5E7SQL5L7nYq9towgqePf)、[LINK WSOL-USDC](https://solscan.io/tx/5c2b8NcNBSYwqjJzrWyUADrssEKuXFPNCpkE6MVfVN6oBkcR3jeVm9UzHLazst1UnBGUbVkDRUtMc2DoqbQti1RW)、[SOL WSOL-WSOL](https://solscan.io/tx/YpicMrL3jCU38Lf4yz7JDuUBybRWgxMbA6RHBzc935wMAUdg2iCcJG6rZ2RXELjnbUp3yvrqEearRxhUemeBrgg)。各 token 都采用自己的原始数量与存入时 oracle min 价格；以 max 计为 $407,322.50。前文 $402,383.78 是前三笔 USDC 面额，不是此处六池统一美元估值，二者范围和估值口径有别。

**将全站永续结算净支出与已核实补入对冲，缺口约为 $454,963.13（约 $45.5 万）**：`862,251.698152 - 407,288.564524`。这只是上述两项的资金桥小计；SOL/LINK 双资产池存入费用合计约 $2.66、impact 及烧 GM 时点估值会造成小额差异，不能把它称为精确剩余 LP NAV 损失或每位投资者未获赔金额。补入资金最初来源未核实；若来自协议手续费金库，对“协议＋receiver＋LP”的合并经济体属于内部转移，不能作为外部回收额再扣一次。

### 可疑地址与全站总数的关系

用相同筛选重新检查全部 82 个活跃市场，仍为原 **23** 地址，仍仅涉及三个 USDC 主池，没有因扩大池范围而发现额外满足该门槛的地址。该群体按事件 collateral 价格统一计费后：毛 PnL $777,012.18，减仓 impact $13,692.41，直接 pool fee $3,799.21，故对应池子结算净支出 **$786,905.38**；receiver fee $376,121.17，交易者扣这些费用后的结算收益 **$410,784.21**。后者未扣 funding、gas 或链外费用，与前文按 USDC 面额并扣估计 funding 的 $410,726.21 口径不同，不是新发现额外利润。

因此“已识别可疑群体对应约 $78.7 万池结算损耗”“全站窗口约 $86.2 万结算损耗”“补入对冲后约 $45.5 万资金桥缺口”各有明确定义，均不能互相替代，也不能加上单只 GLV 的 $34.4 万。不能把 $78.7 万当作严格下界或完整攻击损失：筛选有盈利条件、可能漏掉其他模式，且尚未逐笔剥离普通交易/证明共同控制。

原始证据缓存：`allsite-{day}-{offset}.json`、`allsite-complete.json`、`allsite-summary.json`、`all-replenish.json`、`replenish-relations-exact.json`、`replenish-tx-135732/135820/135835.json`。复核可按上述固定窗口/日分页读取 `tradeEvents`，取得全部本节公式字段；补入用 `depositExecuteds` 的 `reportMinted`、两侧 amount/prices/fees，再通过 `instructionRelations.innerId` 取得 hash 与 RPC 的 mint/burn 核对。未依赖动态不断变动的总 TVL 来推算攻击损失。

## 当前是否解决、下一步验证

原始交易显示主市场单腿 order fee 的小时中位数在 UTC 12 月 5 日早间约 1.8–2 bps，10:00 后约 3.6–4 bps；这与风控调整相符，但费率受方向、用户折扣和 rounding 影响，本轮未追溯配置变更交易。不能据统计费率变化或可疑地址停手，宣告延迟风险消除。净值恢复后仍从约 $1.45 走到约 $1.42，未做足够归因，不能将后续每次下跌也全部算作同一攻击。

协议侧应优先提供/核验以下已有链路证据，不以先调 UI 图表替代：

1. 订单接收、创建、选用 report、发布、调度、执行的逐笔时序；Chainlink 原始 bid/ask 与当前裁剪 factor 的设计意图及事故时实际配置，包含波动高时的适用性。
2. 在同一时钟和基差口径下重放头部地址，比较订单创建/决策时可见价格与执行价格；检验毛/净优势、滑点、position impact、仓位/抵押和费用，而非只看报告有没有过期。
3. 对有效时间窗、价差、费率/LP 留存、单笔/单方向/全市场 OI 与 burst exposure 的组合重新核验。更快推价或提高费用都不是单独充分的安全证明；不能在没有量化取舍时直接设固定参数。
4. 完成 GM primary/impact/fee receiver、GM supply、GLV ownership、普通 LP 和申赎退出者的资金桥接，区分原始损失、补入额、各 LP 实际受益及尚未恢复部分。

## 复核入口

必要原始实体与字段：`glvPricings`（56 条，2026-12-03 起）、`glvPriceHourlies`（165 条，2026-11-01 起）、`glvDepositRemoveds`（11 条，12-04 起）、`glvWithdrawalRemoveds`（34 条，12-04 起）、`glvInfoDailies`、`glvAccountInfos`、`tradeEvents`、`marketDailyStats`、`marketStateUpdateds`、`instructionRelations`。实体 ID 不直接等于交易哈希，用 `instructionRelations.innerId` 找 `txHash`，再用 finalized RPC `getTransaction` 核对。

最小查询示例：

```graphql
query {
  glvPricings(
    where: {
      glvToken_eq: "7uwzUKKbXHNmpC5x67apE7JgAmPoWWQpCf7jJZRTqjMk"
      timestamp_gte: "2026-12-04T00:00:00Z"
    }
    orderBy: [timestamp_ASC, id_ASC]
    limit: 1000
  ) {
    id timestamp kind isValueMaximized value supply
    marketToken inputAmount inputValue outputAmount
  }
  glvAccountInfos(
    where: { owner_eq: "FFht5uQqaopvmCYCyxoDaScGNoQGwZjPw7Qu3w8GCnaT" }
    limit: 100
  ) {
    marketToken balance timestamp
  }
}
```

交易完整复核应保留 `flags`、position、before/after size、beforeIncreasedAt、executionPrice、pnlPnl、priceImpactValue/Diff、全部费用字段与 pricesIndexMin/Max；按 USD20、USDC6、各指数 mint decimals 转换，不能把 BTC/SOL/ETH 的原始执行价按同一指数小数缩放。实际交易范围、分页、来源水位与费用遗漏须独立标注，不将接口 HTTP200、汇总一致或源码审计等同于完整事故归因。
