# PR #3468 深度自检与问题记录

2026-12-15，北京时间。结论为 **需修改，继续保持 Draft**。风险级别 T2，改动涉及历史金额、共享表格与分页缓存。本轮只审 [PR #3468](https://github.com/gmx-io/gmx-interface/pull/3468) 的 25 个文件及其在最终树中的消费者。base 为 `513030bf3b12a4227ba8afc00752283d9fda7323`，head 为 `bd17867861c909d1f7ec052b8b5f6d8dba334972`。GitHub 的可合并树 `55ae3910b4b6f6fcebffe44fcf4e1a6264c0a0` 与受测 head 的 tree 完全一致。一个提交，GitHub GPG 验证为 valid。未发现该 head 的人工 review 或行内评论。已有 PR 正文承认的限制沿用同一个编号记录。

下列源码链接绑定此次 head。严重度按影响和可达性定级。产品决策、实现缺口及待验条件保留不同状态。

## 问题记录表

| ID | 严重度与状态 | 触发与用户影响 | 证据及收口条件 |
| --- | --- | --- | --- |
| R01 | 高 · 验收冲突，待产品对齐 | Solana 个人 Trades 展示 Mint GT，但 TRD-89 两次明确排除 GT mint/rewards。Kenny 在会话明确要求加入，Linear 正文和评论仍无对应变更。 | 当前列和查询都可达。确认保留时同步验收依据，否则可一起移除这列、专用查询、奖励映射和相应文案。若保留，当前 BigInt 格式化先四舍五入再判断 0.01，0.009 GT 会显示 0.01；匹配唯一性也只核对当前页的成交事件，不能证明整笔执行无同类兄弟事件。该编号覆盖这列及保留时的附带问题。 [表头](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/components/TradeHistory/TradeHistory.tsx#L372) · [TRD-89](https://linear.app/gmx-io/issue/TRD-89) |
| R02 | 高 · 已证实，真实事件与公式 | 仓位 RPNL 加入价格影响，同时适配器未把 `priceImpactUsd` 交给共享费用及价格影响展示。平仓 RPNL 会偏离 GMX 定义，开仓价格影响也会消失。现有测试把 impact-inclusive 结果写成期望。 | 同钱包样本 `000481419231-EFqsC-000100-000005-000006` 的 SQD `pnlPnl` 为 0.0144393059748 USD，impact 为约 0.00110643 USD。两位精度下原始 PnL 可显示 $0.01，当前合计可显示 $0.02。独立传递 base PnL 与适用 impact，核对 capped impact，再用实样断言 RPNL 和 Fees 明细各出现一次。 [适配器](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/domain/gmsol/tradeHistory/fetchGmsolTradeActions.ts#L139) · [共享费用](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/components/TradeHistory/TradeHistoryRow/utils/position.ts#L910) |
| R03 | 高 · 已证实，真实事件与临时探针 | 实际支付的 Funding 在 mapper 里成为负数，共享 Fees 再取负，支付显示为收入。净应计资金费为负时也会反向；两种资产的可申领金额在折回抵押币时还会损失小数。 | 有真实可支持市场的样本，paid 原子数为 35、两个 claimable 均为 0。用一笔 $1 paid、零 claimable 的探针确认 mapper 输出负抵押币金额，消费链明确把它作为正费用贡献。按 GMX 消费契约区分 paid/claimable，保持原币种及精度，核对支付、应收、同时存在及零值。 [mapper](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/domain/gmsol/tradeHistory/fetchGmsolTradeActions.ts#L125) · [消费方](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/components/TradeHistory/TradeHistoryRow/utils/position.ts#L896) |
| R04 | 高 · 已证实，真实历史遗漏 | 等仓位大小的事件直接丢弃。保证金调减已完成也不出现在列表。 | 同钱包最近 100 条 TradeEvent 有 6 条等 size。已独立核对其中一条为 Completed MarketDecrease，抵押量从 5,996,403 降至 5,946,403 原子，size 不变。映射等 size 的已执行抵押变更，按抵押币单位及真实流向复用 GMX 逻辑。 [过滤](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/domain/gmsol/tradeHistory/fetchGmsolTradeActions.ts#L114) · [链上样本](https://solscan.io/tx/4w4kmR1sdzriwJdeMozVNNfkYX8bGrA277pxrXDgwkzmUmmZ2ebzr1fogWpJYFNLjYje7Ervwtn5P3asox4WoUon) |
| R05 | 高 · 已证实，数据完整性与缓存 | 历史行依赖实时交易用的完整 MarketInfo。市场未在前端名单内、实时元数据局部缺失时直接删行，初次全量 metadata 缺失则 loading 持续且历史 hook 没有 error。已缓存旧页会在保持相同游标的重新取页中继续保留旧映射。 | 同钱包 100 条中 6 条市场不在当前静态配置，包含真实 XAU 市场成交。受控 hook 复现 metadata unavailable 时无请求、无 error。更新 metadata 后重新请求第一页，旧 cursor 对应的已映射页未重新获取，最终消费者继续显示旧覆盖。收口为历史身份配置与实时估值解耦，明确部分可用，且市场覆盖恢复后旧页重映射或失效。避免为历史开放交易资格。 [市场构建](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/domain/gmsol/markets/composeGmsolMarkets.ts#L34) · [读取条件](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/domain/synthetics/tradeHistory/useTradeHistory.ts#L141) · [XAU 样本](https://solscan.io/tx/4Aftnwwrp9TuSfybxXCjE5n6uSLEB3LozS6TzCPZjecT7UaBwV8FACMU5dJoRKPLc1H1JaSirVRAKLRvZAi2c74a) |
| R06 | 中 · 已证实，受控反例 | 单条成交缺 OrderRemoved，或一个合法 SQD nullable 数值为 null，整个批次拒绝。同批健康成交不可见。位置和 Swap enrich 串联，单支失败同样撤销另一支整批结果。 | 探针用正常成交加缺关联记录、正常成交加 null 数值，两组均拒绝。Schema 数值是 nullable String。已知关联依赖的 order close 生命周期有异步边界，线上发生比例未测。保留健康行，向 UI 传递部分不可用及重试原因；保留未知与真实 0 的区别。 [关联与异常](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/domain/gmsol/tradeHistory/fetchGmsolTradeActions.ts#L291) · [数值解析](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/domain/gmsol/tradeHistory/fetchGmsolTradeActions.ts#L125) |
| R07 | 高 · 已证实入口未闭合 | Positions 的桌面和移动菜单仍有 View position history，点击后切到 Trades。Solana 清空传给生命周期 resolver 的 position，表格仍显示账户全量历史，容易当作这笔仓位的历史。 | 两种布局持续传入回调，Trades 对 Solana 忽略选中的仓位。实现时按可证明的生命周期边界关联，验证同一 market/direction 平仓后重开。阶段性交付若获同意，先收起此入口。 [桌面入口](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/pages/SyntheticsPage/SyntheticsPage.tsx#L505) · [移动入口](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/pages/SyntheticsPage/SyntheticsPage.tsx#L603) · [resolver](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/components/TradeHistory/TradeHistory.tsx#L97) |
| R08 | 中 · 已证实，分页失败的用户反馈 | 首批可见后，后续 SQD 失败时 SWR 同时返回旧行和 error，表格只在完全空时渲染 error。用户仍看得到旧页，但看不到加载下一批失败或可重试入口。 | React + SWR 探针验证了旧行继续显示、error 存在且还有游标，最终组件仅以 `isEmpty && historyError` 展示错误。保留旧页并在分页位置提示失败与可重试状态。 [最终渲染](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/components/TradeHistory/TradeHistory.tsx#L405) |
| R09 | 中 · 已证实结构限制，真实变体待对账 | Swap 的候选从 Completed OrderRemoved 出发，通过 ID 片段只查订单关闭所在交易。执行与关闭分开时，已成交 swap 被静默跳过。路线必须逐跳连续，未知市场、缺 event relation 或出现额外事件也会丢行。 | 协议 CloseOrderV2 自身有独立处理、失败路径；目前只对上三笔同交易单跳 Market Swap，未证明 keeper 跨交易关闭频率。应按订单身份关联实际执行，检索结果缺段时保留明确 partial/unknown；验证完成后的 Limit、2 跳、关闭延后及与开仓同交易。与 R04 的事件覆盖、R05 的市场元数据分开。 [交易范围](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/domain/gmsol/tradeHistory/fetchGmsolSwapTradeActions.ts#L35) · [路线约束](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/domain/gmsol/tradeHistory/fetchGmsolSwapTradeActions.ts#L141) |
| R10 | 中 · 已证实，查询负载边界 | 市场和抵押品在映射后才过滤。无匹配或匹配稀疏时，一次 SWR fetcher 会逐批扫完该钱包历史，每批含一个主查询和多个关联查询，无扫描预算或取消信号。换筛选或切钱包后旧任务仍会继续消耗请求。 | while 条件仅受“已找到 100 行”或索引耗尽约束。单个 HTTP 默认超时 30 秒不会限制累计成本。优先推至索引的可证实过滤，或公开扫描游标并限制每次处理。用多页全不匹配及切钱包反例测实际请求次数和最终 UI。 [分页循环](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/domain/gmsol/tradeHistory/fetchGmsolTradeActions.ts#L260) |
| R11 | 中 · 代码确认，显示瞬态未录制 | 有保存钱包、Solana session 正在恢复时，地址暂为空，Trades 把它视为未连接且落入 No trades yet。连接恢复前的空态无法区分钱包等待和真实无历史。 | session 明确暴露 `isRestoring`，当前消费者只取 address。传递恢复状态，待身份确定且查询成功后判定真实空；覆盖恢复、断开及切换。钱包 A 旧响应迟到的隔离已通过探针，和这个状态缺失是不同问题。 [session](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/lib/wallets/solanaWalletSession.tsx#L34) · [Trades](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/components/TradeHistory/TradeHistory.tsx#L79) |
| R12 | 中 · 验收范围缺口 | 仓位单的创建、更新、取消、冻结及 ADL 无记录；订单动作筛选被隐藏。当前只接已执行成交，适用的订单生命周期 AC 未闭合。 | 主查询只有 TradeEvent 与 Completed Swap。SQD 有 OrderUpdated/OrderRemoved，完整事件、状态和同时间戳去重仍需定义。记录首次交付事件矩阵并对齐延期范围。已执行保证金独立见 R04，单仓位导航见 R07。 [主查询](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/domain/gmsol/tradeHistory/fetchGmsolTradeActions.ts#L193) · [动作筛选](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/components/TradeHistory/TradeHistory.tsx#L335) |
| R13 | 中 · 验收范围缺口 | Solana CSV 被隐藏，用户无法导出筛选结果。 | 显示处明确禁用；现有导出从 EVM 原始查询取数据。接入 Solana 已归一化数据并保持金额、缺失字段、历史全量边界以及日期和筛选一致，或明确记为延期。 [CSV 入口](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/components/TradeHistory/TradeHistory.tsx#L272) |
| R14 | 中 · 验收缺口，历史数据合同待确认 | Applicable GT VIP Discount 未单列。用户不能从已结算费用判断实际折扣。 | 当前只读 pool/receiver 已结算分项，TradeEvent schema 里未见逐笔独立优惠字段。协议执行使用当时 rank 和推荐状态。先向 Chloe/Ethan 确认是否有历史折扣源，验证 baseline fee、实际 fee 与折扣关系，避免用当前 VIP 或 EVM Referral discount 假充历史折扣。 [费用映射](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/domain/gmsol/tradeHistory/fetchGmsolTradeActions.ts#L120) · [TRD-89](https://linear.app/gmx-io/issue/TRD-89) |
| R15 | 中 · 经济展示证据缺口 | 清算 Action tooltip 还走 EVM 返还保证金推导，用 before-after collateral、估算 PnL/fees 和缺省数据填入。SQD 有真实输出金额与输出币种，但此处未读。利润币与抵押币不同或有 secondary output 时，不能把推导数当作实际返还。 | 源码核查确认字段缺失与共享返还公式可达。当前真实清算用例尚未对账，不能称线上金额已错。沿协议输出字段核对实际返还、双币、费用及缺失值，无法证明时去除该精确标签或标明估计。 [风险公式与标签](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/components/TradeHistory/TradeHistoryRow/utils/position.ts#L694) · [#2729](https://github.com/gmx-io/gmx-interface/pull/2729) |
| R16 | 低 · 已证实的结构债 | 新 adapter 又写一份 SQD GraphQL envelope 处理，history 与 Mint 两处有相同传输和不同缺字段策略，后续迁 Envio 会扩展第二套 fetch 边界。 | 先收口 R01。若 Mint 留在范围，优先复用同一受控 GraphQL 入口，并对 entity 缺失、nullable 和响应错误给出一份边界约定。当前 gmsol lazy import 已正确隔离，保留动态数据源接缝。 [history transport](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/domain/gmsol/tradeHistory/fetchGmsolTradeActions.ts#L227) · [Mint transport](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/domain/gmsol/tradeHistory/fetchGmsolTradeMintedGtAmounts.ts#L23) |
| R17 | 低 · 已证实的审查证据缺口 | 当前正向测试覆盖 order-kind 单笔和单样本，分页用同一订单的生成数据，生产样本数不能证明混合游标、日期边界、错误恢复和 EVM 行为。 | 使用现有 Vitest seam 保留有区分力的最小用例。把 R02/R03/R04/R06 的输入和 UI 输出纳入回归。补同 slot 的混合仓位/Swap 两页及无丢重断言，验证 EVM Trades/CSV/share/lifecycle 与切网。产品问题和验证缺口各自沿原 ID 更新，勿重复立项。 [现有测试](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/domain/gmsol/tradeHistory/__tests__/fetchGmsolTradeActions.spec.ts) |

## 验收对照

| TRD-89 要求 | 当前 head |
| --- | --- |
| 个人交易历史访问、按选网读正确数据 | Solana 钱包对应 SQD 查询已在交付页验证。旧钱包晚到结果不会覆写新钱包。覆盖与错误状态见 R05/R06/R08/R11。 |
| 仓位、保证金、清算、建单改单取消 | 普通仓位成交有真实样本，单跳独立 Market Swap 有真实页面验收。保证金、订单事件缺口见 R04/R12。清算映射已读，但输出未对账，见 R15。 |
| 筛选、分页、CSV、持仓生命周期 | Swaps 真钱包交互验证。日期/市场等源码已追踪，混合分页无跨边界集成证明，见 R08/R10/R17。CSV 与生命周期见 R07/R13。 |
| 历史 Price、RPNL、Fees、impact、VIP | 单跳输入输出及执行价的样本一致。RPNL、Funding、VIP 与清算分别见 R02/R03/R14/R15。 |
| 避免 GT mint/rewards，确认差异 | R01。赠奖、VIP 折扣和当笔费用分别保留独立口径。 |
| DES-65 | 12-14 取舍针对公共市场 Trades 面板、VOB 与两条链的显隐设计。该 PR 实际落在个人 Positions/Orders/Trades 区域，保持个人历史入口，公共市场面板归 DES-65。 |
| INF-155 | Linear In Review，Envio #40 Open/Review Required，范围为 TradeEvent 迁移。本次 live evidence 来自当前 SQD；无需以 Envio 就绪替代前端与现有索引核对。 |

## 历史保护审查账本

| 经验或既有修复 | 当前触发链 | 最终消费者 | 证据与结论 |
| --- | --- | --- | --- |
| RL-02、不把缺失当空，TRD-116 R046 | SQD 事件到 markets/config coverage 到 SWR 映射和游标 | 个人历史列表及可用状态 | 已证伪。真实 XAU 被静默过滤，缺 metadata 时 provider 到 hook 只剩 loading。R05/R06。 |
| RL-06、#2727（0 与未知）、#2729（返还不能猜）、#2812（核对抵押币） | USD20/原币 funding 与 impact 到 GMX TradeAction，再到 tooltip | RPNL、Fees、Margin delta、liquidation | Swap 费用和影响已走共享有符号路径。仓位负号和字段语义已证伪，R02/R03。保证金和清算分别 R04/R15。 |
| RL-04、#3463 R02/R04 及 #3201 的共享回归 | 钱包/网络身份到 SWR 键，旧响应及后页失败 | Trades、分页、EVM 分享与搜索入口 | React/SWR 反例验证 A 请求晚到仍显示 B。后页错误确实与旧数据共存，UI 隐藏见 R08。Solana 恢复状态未消费见 R11。 |
| Close 不是 Execute，TRD-116 R017 | 订单完成到关闭事件，再按交易 ID 范围回找执行 | Swaps 成交与交易链接 | 结构限制已证实，当前只取得同交易正向样本，跨交易闭合和多跳仍待样本。R09。 |
| RL-01/RL-07、#3370 最新市场图标规范 | release 合并树、主网 flags、共享行、各入口 | Solana 有效时的共享表格、EVM off path | GitHub merge tree 与 head 一致。release 的 Swap 图标保留，Solana lazy 导入与 SWR 禁用保护可追踪，Solana 的 EVM multicall 已由底层 null key 防护。账户 Dashboard 与全账户 Actions 属 EVM 路由，未误报其传参被 Solana 覆盖。实际 EVM 切换和移动终端仍未专项验收，见 R17。 |

维护者核对使用 release `513030bf3b` 的 90 天提交窗口、CODEOWNERS 与 open PR。共享 Trades 代码以 Qwinn、Tim 为主要相关作者，Solana domain 以 Divhead 为主要作者，Chloe 对应验收口径，Ethan 对应 SQD/Envio 事件合同。已查看 #3337 的 Divhead review 状态、#3201 实际 Arbitrum 回归评论、#3463 旧问题表、#3370 样式介入，以及 #2727/#2729/#2812 的已合并决定。R01/R02 保留现行需求与会话取舍的证据，R07/R13/R09 保留已在 PR 正文披露的缺口，旧任务的问题本身没有搬入。未发送 reviewer 请求。

## 验证与边界

- 此 head 已有 39 项定向检查、App/Landing 类型、变更文件 ESLint、Prettier 和 GPG 的交付证据。浏览器验证 Solana Trades 与三笔单跳 Market Swap；Mint GT 表头可见。此轮重跑 5 个文件 72 项，含 4 个刻意重现问题的适配器探针。探针通过表示观察到了当前缺陷。通过 4 个 React/SWR 探针，覆盖上一钱包迟到、后页失败、市场缺失与覆盖恢复。第一次覆盖恢复探针使用模拟 focus，测试环境未触发重拉。改用现有 SWR 分页入口重拉后，确认第一页重新取数、第二页仍保留旧映射。
- 生产只做只读样本查询。前 100 条为同一现有钱包的小样本。空值、慢响应、失败状态均在本机测试。没有进行签名、广播、线上注入及全量主动复跑。
- CI 和浏览器有不同证据边界。GitHub Audit、SDK standalone build、回归单元/类型与 Playwright Component Tests 已观察通过，末次核对时标准 Linting/Type Checking/Tests job 已通过，另一工作流中的同名 job 跳过。两个 Pages 预览成功。样本验证不能外推到完整历史回填、真实 Limit Swap、多跳、全部链切换、移动或清算。
