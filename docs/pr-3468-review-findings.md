# PR #3468 深度自检与问题记录

2026-12-15，北京时间。结论为 **需修改，继续保持 Draft**。风险级别 T2，改动涉及历史金额、共享表格与分页缓存。本轮只审 [PR #3468](https://github.com/gmx-io/gmx-interface/pull/3468) 的 25 个文件及其在最终树中的消费者。base 为 `513030bf3b12a4227ba8afc00752283d9fda7323`，head 为 `bd17867861c909d1f7ec052b8b5f6d8dba334972`。GitHub 的可合并树 `55ae3910b4b6f6fcebffe44fcf4e4f1a6264c0a0` 与受测 head 的 tree 完全一致。一个提交，GitHub GPG 验证为 valid。未发现该 head 的人工 review 或行内评论。已有 PR 正文承认的限制沿用同一个编号记录。

下列源码链接绑定此次 head。严重度按影响和可达性定级。产品决策、实现缺口及待验条件保留不同状态。

## 问题记录表

截至第四轮共 24 项。R01–R23 沿用原编号，新增 R24。先处理会造成财务含义错误或历史遗漏的 R02–R07、R22，并行确认 R01、R12–R14 的验收边界。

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
| R15 | 中 · 经济展示证据缺口 | 共享 formatter 仍计算清算返还保证金，但 Solana Row 清空 `priceComment`。当前清算 PRICE 不展示该返还明细。若按需求恢复详情，现有 EVM 公式会用 before-after collateral、估算 PnL/fees 和缺省数据推导。SQD 有真实输出金额与输出币种，但此处未读。利润币与抵押币不同或有 secondary output 时，不能把推导数当作实际返还。 | 源码核查确认字段未请求、共享公式会执行，并核对最终渲染处已遮蔽该 tooltip。当前缺口是清算详情及结算证据。沿协议输出字段核对实际返还、双币、费用及缺失值，无法证明时去除该精确标签或标明估计。 [风险公式与标签](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/components/TradeHistory/TradeHistoryRow/utils/position.ts#L694) · [#2729](https://github.com/gmx-io/gmx-interface/pull/2729) |
| R16 | 低 · 已证实的结构债 | 新 adapter 又写一份 SQD GraphQL envelope 处理，history 与 Mint 两处有相同传输和不同缺字段策略，后续迁 Envio 会扩展第二套 fetch 边界。 | 先收口 R01。若 Mint 留在范围，优先复用同一受控 GraphQL 入口，并对 entity 缺失、nullable 和响应错误给出一份边界约定。当前 gmsol lazy import 已正确隔离，保留动态数据源接缝。 [history transport](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/domain/gmsol/tradeHistory/fetchGmsolTradeActions.ts#L227) · [Mint transport](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/domain/gmsol/tradeHistory/fetchGmsolTradeMintedGtAmounts.ts#L23) |
| R17 | 低 · 已证实的审查证据缺口 | 当前正向测试覆盖 order-kind 单笔和单样本，分页用同一订单的生成数据，生产样本数不能证明混合游标、日期边界、错误恢复和 EVM 行为。 | 使用现有 Vitest seam 保留有区分力的最小用例。把 R02/R03/R04/R06 的输入和 UI 输出纳入回归。补同 slot 的混合仓位/Swap 两页及无丢重断言，验证 EVM Trades/CSV/share/lifecycle 与切网。产品问题和验证缺口各自沿原 ID 更新，勿重复立项。 [现有测试](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/domain/gmsol/tradeHistory/__tests__/fetchGmsolTradeActions.spec.ts) |
| R18 | 中 · 已证实的维护问题，执行价与委托阈值职责错位 | Solana adapter 给未知的 `acceptablePrice` / `minOutputAmount` 填 `0n`。共享 position formatter 先生成委托价格字段，Swap formatter 先算最小兑换率并为 Limit Swap 生成 acceptable price 提示。Row 再对两条路径分别去掉 tooltip，仓位额外替换主价格。新增成交类型、恢复 tooltip 或接入导出时要在两处维持同一个隐含约定。 | 现有 Row 已屏蔽这些价格提示，本轮未证实虚构阈值已显示给用户。让 formatter 一次消费真实成交价/兑换率及明确的委托阈值可用性，把处理移到已有 `OrderExecuted` 分支。保持盘面价与执行价的定义、真实零与未知、EVM Limit/Stop 阈值、共享费用和 tooltip。源字段明确后局部建模，避免全局放宽 SDK 的订单字段类型。清算返还仍由 R15 验证。 [零占位](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/domain/gmsol/tradeHistory/fetchGmsolTradeActions.ts#L165) · [Swap formatter](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/components/TradeHistory/TradeHistoryRow/utils/swap.ts#L74) · [Row 覆盖](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/components/TradeHistory/TradeHistoryRow/TradeHistoryRow.tsx#L357) |
| R19 | 中 · 已证实的维护问题，分页请求合同 | SWR 键包含来源、账户、日期、筛选及分页，fetcher 却只从键取 `key[9]`、`key.at(-2) as number`，其余重读闭包。结果又用 `"nextCursor" in page` 同时判定数据来源和终页字段。修改键顺序、来源或参数时，要同步两套定义。把终页的 undefined 游标改成省略字段，也会让当前读法过滤掉该页的成交。 | 先把 key 改成 SWR 支持的具名请求描述，由 fetcher 从同一描述读所有查询参数，用明确来源判别翻页输入和返回页。各自保持 EVM offset/首批 totalCount、Solana cursor/终页及动态加载。EVM 原始页组装后按当前 metadata 投影的生命周期继续保留；Solana metadata 变化的失效范围见 R05。前轮已验证的钱包 A 晚到隔离和 R08/R10 的交互证据继续适用。 [Key 与 fetcher](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/domain/synthetics/tradeHistory/useTradeHistory.ts#L138) · [页面消费](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/domain/synthetics/tradeHistory/useTradeHistory.ts#L208) |
| R20 | 低 · 已证实的维护问题，查询身份归属 | 桌面和移动的 `/trade` 都传 EVM wallet account，通用表格在 Solana 静默替换为 session owner，hook 再从全局读取来源。Synthetics Provider 已经把当前 Solana owner 写进 `globals.account`。账户 Dashboard 与 Actions 又分别依赖显式账户和全量模式。 | 在 `/trade` 两个入口使用已有 account selector 提供 owner，保留表格显式 account 语义，由调用边界提供请求来源。可随 R19 从同一查询描述派生 UI 分页重置身份，保留展示页和网络分页的各自状态。检查 Dashboard/Actions 的 EVM override、EVM share 的 5 行轮询、Solana share 无请求、桌面/移动钱包切换。恢复中的缺失账户状态仍见 R11。行内 `useChainId` 只读 Context，doc 监听在 Provider，无每行 listener 问题。 [两处入口](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/pages/SyntheticsPage/SyntheticsPage.tsx#L535) · [现有账户 owner](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/domain/gmsol/GmsolSyntheticsStateProvider.tsx#L332) · [表格覆盖](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/components/TradeHistory/TradeHistory.tsx#L79) |
| R21 | 低 · 已证实的重复实现，仓位订单类型 | 历史 adapter 复制了已有 `GMSOL_ORDER_TYPES` 的五种普通仓位订单映射。现有订单状态标题已消费原映射。协议或 UI 增加一种类型后，订单状态和个人历史需要独立同步。 | 直接复用已有五项映射，历史索引独有的 liquidation 在历史边界单列，ADL 可用性继续归 R12，Swap kind 继续在已执行 Swap adapter 验证。移除五条重复映射，可用已有类型表达仓位 kind。保留对 indexer 未知值的运行时分支，也保留 UI OrderType 与 Borsh ordinal 的区分。 [重复表](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/domain/gmsol/tradeHistory/fetchGmsolTradeActions.ts#L72) · [现有常量](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/domain/gmsol/transactions/orderKinds.ts#L5) · [现有消费者](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/domain/gmsol/orderTracking/orderStatusTitles.ts#L19) |
| R22 | 中 · 已证实，普通增减仓的保证金变化口径 | 将仓位 state 的 before/after 差额写进 `initialCollateralDeltaAmount`。GMSOL 增仓先从实际入金扣掉费用，再把净额计入仓位余额。用户零入金加仓且扣 2 USDC 时，当前 Size tooltip 报 `Margin delta -2 USDC`，同笔 Fees 另列 2 USDC。用户实际入金与净状态变化在 UI 中混用。平仓的整个旧余额同样不能代表本次主动提取额。 | 固定协议源和当前 mapper 到共享 formatter 已追通。用零入金、旧抵押 10 USDC、扣费 2 USDC 后变为 8 USDC 的受控反例串接生产 mapper 与共享 formatter，实际输出 `Margin delta -2.00 USDC`。核对执行时的实际抵押增减金额。可独立得到净变化时，明确使用其含义。校验零入金加仓、实际补保证金、无提取部分减仓、追加提取、全平。R04 跟踪等 size 的整行丢失，R15 跟踪清算结算。 [协议费用扣减](https://github.com/gmsol-labs/gmx-solana/blob/7fe4008292ffc09061f3a733ad9b5cd2e6235fa8/crates/model/src/action/increase_position.rs#L364-L385) · [映射](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/domain/gmsol/tradeHistory/fetchGmsolTradeActions.ts#L141-L160) · [共享 Size tooltip](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/components/TradeHistory/TradeHistoryRow/utils/position.ts#L1108-L1147) |
| R23 | 低 · 已证实，同表 Fees 表头与 Swap 单元格定义不一致 | Solana 表头只描述操作费，独立 Swap 的 Fees 金额与明细仍包含 `Swap price impact`。例如 $0.10 fee 和 -$0.90 impact 时，Fees 显示 -$1.00，而表头只描述 fee。 | 让表头跟随最终确定的 GMX 费用口径，检查同一页的仓位与 Swap 两种明细及非零正负 impact。R02 单独跟踪仓位金额字段。 [表头](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/components/TradeHistory/TradeHistory.tsx#L363-L372) · [Swap 费用汇总](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/components/TradeHistory/TradeHistoryRow/utils/swap.ts#L354-L369) |
| R24 | 低 · 已证实的重复解码，有定向差分 | Chart 标记和个人 Trades 都读 SQD `TradeEvent`，分别解码方向与增减仓。Chart 还手写执行价缩放，Trades 已使用 SDK 的 `gmsolUnitPriceToAppTokenPrice`。合法值目前一致，输入不符合 u128 时处理已分叉。 | 在 GMSOL 索引边界共用一个纯 flags 解码函数，直接复用 SDK 的价格单位转换。决定 Chart 如何处理非法价格后再接入校验，保持 Chart 的可见区间、仓位生命周期和刷新缓存，以及 Trades 的保证金活动范围。无需引入共享查询编排。 [协议 TradeFlag](https://github.com/gmsol-labs/gmx-solana/blob/15bedeb8/crates/utils/src/order.rs#L191-L205) · [Chart 解码](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/domain/gmsol/tradingview/createGmsolChartTradesFetcher.ts#L170-L199) · [Trades 解码](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/domain/gmsol/tradeHistory/fetchGmsolTradeActions.ts#L103-L124) · [SDK 转换](https://github.com/gmx-io/gmx-interface/blob/bd17867861/sdk/src/utils/gmsol/units.ts#L132-L144) |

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
| RL-06、#2727（0 与未知）、#2729（返还不能猜）、#2812（核对抵押币） | USD20/原币 funding 与 impact 到 GMX TradeAction，再到 tooltip | RPNL、Fees、Margin delta、liquidation | Swap 单元格费用和影响已走共享有符号路径，表头描述另见 R23。仓位负号和字段语义已证伪，R02/R03。保证金和清算分别 R04/R15。 |
| RL-04、#3463 R02/R04 及 #3201 的共享回归 | 钱包/网络身份到 SWR 键，旧响应及后页失败 | Trades、分页、EVM 分享与搜索入口 | React/SWR 反例验证 A 请求晚到仍显示 B。后页错误确实与旧数据共存，UI 隐藏见 R08。Solana 恢复状态未消费见 R11。 |
| Close 不是 Execute，TRD-116 R017 | 订单完成到关闭事件，再按交易 ID 范围回找执行 | Swaps 成交与交易链接 | 结构限制已证实，当前只取得同交易正向样本，跨交易闭合和多跳仍待样本。R09。 |
| RL-01/RL-07、#3370 最新市场图标规范 | release 合并树、主网 flags、共享行、各入口 | Solana 有效时的共享表格、EVM off path | GitHub merge tree 与 head 一致。release 的 Swap 图标保留，Solana lazy 导入与 SWR 禁用保护可追踪，Solana 的 EVM multicall 已由底层 null key 防护。账户 Dashboard 与全账户 Actions 属 EVM 路由，未误报其传参被 Solana 覆盖。实际 EVM 切换和移动终端仍未专项验收，见 R17。 |

维护者核对使用 release `513030bf3b` 的 90 天提交窗口、CODEOWNERS 与 open PR。共享 Trades 代码以 Qwinn、Tim 为主要相关作者，Solana domain 以 Divhead 为主要作者，Chloe 对应验收口径，Ethan 对应 SQD/Envio 事件合同。已查看 #3337 的 Divhead review 状态、#3201 实际 Arbitrum 回归评论、#3463 旧问题表、#3370 样式介入，以及 #2727/#2729/#2812 的已合并决定。R01/R02 保留现行需求与会话取舍的证据，R07/R13/R09 保留已在 PR 正文披露的缺口，旧任务的问题本身没有搬入。未发送 reviewer 请求。

## 验证与边界

- 此 head 已有 39 项定向检查、App/Landing 类型、变更文件 ESLint、Prettier 和 GPG 的交付证据。浏览器验证 Solana Trades 与三笔单跳 Market Swap；Mint GT 表头可见。此轮重跑 5 个文件 72 项，含 4 个刻意重现问题的适配器探针。探针通过表示观察到了当前缺陷。通过 4 个 React/SWR 探针，覆盖上一钱包迟到、后页失败、市场缺失与覆盖恢复。第一次覆盖恢复探针使用模拟 focus，测试环境未触发重拉。改用现有 SWR 分页入口重拉后，确认第一页重新取数、第二页仍保留旧映射。
- 生产只做只读样本查询。前 100 条为同一现有钱包的小样本。空值、慢响应、失败状态均在本机测试。没有进行签名、广播、线上注入及全量主动复跑。
- CI 和浏览器有不同证据边界。GitHub Audit、SDK standalone build、回归单元/类型与 Playwright Component Tests 已观察通过，末次核对时标准 Linting/Type Checking/Tests job 已通过，另一工作流中的同名 job 跳过。两个 Pages 预览成功。样本验证不能外推到完整历史回填、真实 Limit Swap、多跳、全部链切换、移动或清算。

## 第二轮维护性专项自检

同一 head `bd17867861`。结论仍为 **需修改**。R18–R21 均有实际消费者，未将维护性意见升格为生产故障。R01、R05、R07、R09、R10、R13、R16、R17 的补证沿用原编号。

| 原编号 | 本轮补证与精简边界 |
| --- | --- |
| R01 | 先落实 TRD-89 与会话对 Mint GT 的取舍。若按现行文档移除，三份专用生产模块当前共 **144 行**，可整组移除，连同对应列、测试、locale 字符串。共享表格骨架主题有表格加载消费者。若确认保留 Mint GT，首屏与列内复用 `TableSkeletonTheme`，末列对齐也有明确验收要求。 [骨架主题](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/components/Skeleton/Skeleton.tsx#L21) |
| R05 / R10 | EVM 已有较好的 owner 边界，缓存索引页，取出后再用当前元数据 transform。Solana 可沿用同样的分界，将解析和必要事件关联保留在索引侧，把依赖会变动的展示投影后移。先让游标独立于市场展示可用性，再决定哪些筛选可下推。当前 Solana 的过滤还决定扫几批才能凑足一页，移动投影时要保留 sparse 查询的进度语义。Solana 按市场、方向、抵押币做完整 OR 匹配，EVM 的前置 GraphQL 和 Limit 兑换后抵押币过滤有不同语义，跨链共用 matcher 会扩大改动。 [EVM 投影](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/domain/synthetics/tradeHistory/processTradeActions.ts#L36) · [Solana 扫描](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/domain/gmsol/tradeHistory/fetchGmsolTradeActions.ts#L260) |
| R07 / R13 | CSV 下载 hook 只在用户发起导出时读取数据。自动分享在 Solana 使用 null key，行级 share 入口也有 guard。共享挂载增加了阅读成本，但无新增 EVM 查询的证据；可在原编号定义时统一入口具备的能力。 [CSV 生成回调](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/components/TradeHistory/useDownloadAsCsv.tsx#L57) · [自动分享](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/domain/synthetics/tradeHistory/useShareSuccessClosedPosition.ts#L64) |
| R09 | 执行对账调整时，按已验证的 execution id 一次分组 hop，并保留每组顺序，可去掉逐订单全批 `events.filter` 和 formatter 里第二次 relation 查询。批次上限为 500，此点随执行归属修正处理即可。连续资产/数额、输入输出端点、owner/store 和部分历史约束均需保留。 [逐订单扫描](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/domain/gmsol/tradeHistory/fetchGmsolSwapTradeActions.ts#L86) · [路线约束](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/domain/gmsol/tradeHistory/fetchGmsolSwapTradeActions.ts#L141) |
| R16 | 又定位到已有 chart SQD reader 的第三份 envelope 校验。Trades、Chart 都将 GraphQL `errors` 或整个 `data` 缺失视为请求失败，适合共用一个小入口。通用 SDK `graphqlFetcher` 只返回 data，直接替换会放行 HTTP 200 的 GraphQL 错误，也会丢失当前 `HttpClient` 的请求超时约定。复用 envelope 和可注入 `postJson` 即可，各读取方继续负责自己的实体字段和缓存。Chart 的图表区间与生命周期缓存仍归 widget。 [Chart](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/domain/gmsol/tradingview/createGmsolChartTradesFetcher.ts#L27) · [SDK GraphQL](https://github.com/gmx-io/gmx-interface/blob/bd17867861/sdk/src/utils/graphqlFetcher/utils.ts#L3) |
| R17 | 实施精简后沿现有测试 seam 证明关闭 tooltip 的条件仍准确。用同一种 Limit 执行对比 EVM 有真实阈值与 Solana 缺阈值。用非空终页、同 slot 的位置成交和 Swap、钱包晚到、EVM override 针对请求和最终可见行分别断言。保留已有真实输入和异步反例，避免为复用常量新增只验证映射字面量的测试。 |

按改动收益排序，先决定 R01 并收掉 R21 的确定性重复，随后处理 R19/R20 的请求身份和 R18 的成交价格字段。R05/R09 涉及真实历史覆盖和执行关联，可在各自的功能修复中落下结构精简；R16 的传输清理可独立验证。144 行是当前专用模块的实际体量，其他项的净变化需在实现并核对消费者后才能确认。

| 经验或规范 | 当前路径 | 最终消费者 | 证据与结论 |
| --- | --- | --- | --- |
| RL-01 · #3193 Divhead 对复制 mapper 和无人消费机制的意见 | 普通仓位 kind 在下单、订单状态和历史各自映射 | 订单状态标题及 Trades Action | 已证伪复用。两张表的五项逐一一致，已有状态消费者。R21 可以删去重复，索引特有类型仍独立。 |
| RL-04 / RL-07 · #3201 的 EVM collateral 回归 | 页面账户、表格与分页 hook 的来源，以及 ChainContext | 个人 Trades、EVM Actions/Dashboard、关闭仓位自动分享及交易链接 | 部分已保护。Provider 持有网络监听，前轮钱包晚到探针有效。R19/R20 明确同一请求的数据来源，保留 EVM override 和禁用分支。改后组合验证仍待实施。 |
| RL-06 · #2727 与 #2812 的实际字段和抵押币规则 | Solana 历史映射进入共享价格/费用 formatter | 价格、Action、费用和导出 | 已证伪字段契约。Row 覆盖遮住了价格分支中的占位值。价格精简走 R18，资金和实际返还走原 R02/R03/R15。 |
| RL-07 · #3370 的共享市场图标与布局取舍 | release 中的 `SwapMarketIcons` 到共享 Row，Mint GT 首屏/单列主题 | EVM 与 Solana Trades 表格 | 已保护。共享组件仍被实际渲染，单列和首屏共用骨架主题，可删候选集中在 Mint GT 专用链路。 |

本轮沿提交树、真实调用方、共享 contract 和历史 review 核对。在相同 head 上重跑成交适配器、分页、共享行 formatter 和 Chart SQD reader 共 4 个测试文件、66 项，全部通过。精简方案的最终行为仍需在实施后验证。核验 #3468 仍为 Draft、head/base 相同、人工 review/行内评论均为 0。历史判断依据为 [#3193 Divhead 总评](https://github.com/gmx-io/gmx-interface/pull/3193#pullrequestreview-5789044554)、[#3201 Divhead 的 Arbitrum 复现](https://github.com/gmx-io/gmx-interface/pull/3201#discussion_r4519631690)、[#2727](https://github.com/gmx-io/gmx-interface/pull/2727)、[#2812](https://github.com/gmx-io/gmx-interface/pull/2812)、[#3370](https://github.com/gmx-io/gmx-interface/pull/3370)。

## 第三轮深度复审与反例补证

2026-12-15，同一 head/base。结论仍为 **需修改**。核对实时 [TRD-89](https://linear.app/gmx-io/issue/TRD-89) 与 [DES-65](https://linear.app/gmx-io/issue/DES-65)。TRD-89 的两条 Linear 评论是分工通知及回复，未改变验收条款。GitHub 合并候选 tree 与受测树均为 `5954a6b95161397629da3ffbb883f7bf9f5861b0`。PR 仍为 Draft，正式 review、行内评论和人类普通评论均为 0。Sulliven 曾指出丢弃旧市场会让真实数据消失，Divhead 曾在共享 guard 引入后复现 Arbitrum 回归。本次把两条历史意见落实到数据和路由的最终消费者。 [#3193 旧市场讨论](https://github.com/gmx-io/gmx-interface/pull/3193#discussion_r4490450787) · [#3201 Arbitrum 反例](https://github.com/gmx-io/gmx-interface/pull/3201#discussion_r4519631690)

| 原编号 | 本轮新增证据与范围 |
| --- | --- |
| R01 | 受控反例中，有 Mint 更新且缺该更新的 InstructionRelation。当前关联 helper 输出 `0n`，最终列会格式化为 `0.00`。若决定保留 MINT GT，完整关联才可显示确定零，未知应继续显示未知。 |
| R02–R03 | 正确预期由 TRD-89 和共享 formatter 的符号契约独立计算。适配器和 Fees 消费函数串接后，$10 base、-$2 impact 实得 RPNL $8、Fees $0，期望分别为 $10、-$2。仅有 $2 payable funding 实得 Fees +$2，期望 -$2。另一次生产只读采样取 25 条近期仓位成交，25 条均查到按 order 的关闭记录和 TradeEvent relation。11 条按历史 min prices 重算为净应付，其中 `000481640453-HcjUB-000055-000004-000004` 约 -$1.13825。该采样与受控两层符号反例共同证明此问题有常规输入可达。 |
| R04–R05 | 新反例分别覆盖抵押增加但 size 不变，以及已有成交但传入空市场映射。适配器均返回零行。全量 markets 失败时，provider 的 `error` 已可用，但 SWR 因无 markets 关闭读取，表格只消费 SWR error。该路径支持此前 R05 的 hook 结论。 |
| R06 | 本次 25 条已有样本均成功关联，R06 的风险仍由此前混合批次反例证明。关联缺失的线上频率待测。 |
| R07 | 同一 release 里的 Chart Trades 已用 `afterTradeId` 和 `afterUpdatedAtSlot` 与活仓快照对齐，再找 0→非零的 opening。该路径给单仓导航提供现有依据。Chart 的窗口和 widget 缓存归它自己，应复用经证实的生命周期边界含义。历史关闭、重开、选中/切钱包仍须单独验证。 [Chart 生命周期校验](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/domain/gmsol/tradingview/createGmsolChartTradesFetcher.ts#L91-L130) |
| R09 | 从生产 SQD 再对账 3 笔 Completed Limit Swap。按当前 PR 的同交易前缀均找到唯一 V2 execution 和对应 hop relation，路线分别为 1、3、4 跳。三条路线均满足静态市场配置、首尾 mint、相邻 mint 和相邻原子数量连续。关闭事件 ID 为 `000478152512-E73Rw-000378-000003-000003`、`000478150524-6thRn-000087-000005-000003`、`000478146526-Due5A-000129-000001-000002`。证据覆盖生产 payload 的关联条件，实际浏览器渲染、实时市场可用性、费用、跨交易关闭和旧执行版本仍未闭合。 |
| R15 | 纠正先前对 Action tooltip 可见性的判断。该清算分支填的是 `priceComment`，Row 在 Solana 将它清空。生产只读查询见到 3 条 Liquidate 指令和 3 条 Liquidation 关闭记录。用于联查实际输出的后续请求超时，仍缺逐笔金额。 |
| R17 / R19 | 满 100 条时当前 adapter 会返回最后一条的游标，即使它刚好是最终一条。受控反例确认会产生一次探测读取。表格根据已加载行计算可点页数，因此这里暂只记录精确整页和请求数检查。混合页排序、无丢重及稳定总页数仍走原编号。 |
| R20 | 反证 EVM Trader Profile 和 Actions 会被当前 Solana session 改写的初期猜测。Solana 主路由将 `/traders`、`/actions`、`/accounts` 导向 EVM-only notice，切换网络还会重挂载 SWR 边界。owner 设计债继续保留，EVM 上正常路线的运行时回归留 R17。 [Solana 路由](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/App/MainRoutes.tsx#L148-L185) · [SWR 边界](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/App/App.tsx#L48-L54) |

本轮独立重跑 PR 适配、Mint GT、共享历史、行 formatter 和生命周期标题，共 5 个文件 52 项全通过。另用临时 spec 对照 7 条正确行为，其中 5 条复现既有编号的缺陷，1 条复现新增 R22，1 条观察到满最终页的额外游标探测。临时文件运行后清理。SQD schema 对照已固定 PR gitlink `554923b113f1209f4e9a9d4c2df4a96222d1b3bb` 和新读取的官方 main `360cbc893171b65c1609cbadfaaff011a2a882d6`。生产部署证据以只读返回为准。没有重新启动浏览器或全量测试。桌面/移动、flag on/off、真实清算金额、部分失败后最终渲染仍须按对应编号复验。

## 第四轮维护性专项自检

2026-12-15，仍为 head `bd17867861` 对 `release` 的 `513030bf3b`。结论 **需修改**。TRD-89 的验收和两条 Linear 评论未变更前轮判断。GitHub 复核仍为 Draft，合并候选 tree 与受测 tree 均为 `5954a6b95161397629da3ffbb883f7bf9f5861b0`。当前 head 的标准 Linting, Type Checking, and Tests、SDK 独立构建、回归套件、组件测试和两个 Pages 检查均有成功记录。同名替代工作流另有跳过项。R24 是唯一新增问题。

| 原编号 | 本轮核实的精简方案 |
| --- | --- |
| R01 | 按当前 Linear 口径处理时，最直接的减量仍是整组移除 Mint GT 专用查询、聚合、列和骨架分支。若产品确认保留，沿用 R01 的精度和关联证据。前者可移除三份专用生产模块的 144 行，尚未实施。 |
| R07 / R18 | Row 已有 `isPositionTradeAction`，SDK 同时提供 `isSwapTradeAction`。两个 adapter 都在标准化阶段写入 `type` 与 `orderType`，formatter 分派可直接用判别字段，去掉两处强转及重复的类型判定。Row 对 settlement 的资格还判断了两次，一次决定是否提供 Fees tooltip，一次在 tooltip 内决定是否查 EVM lifecycle。可从 Row 传已判定的 close candidate，tooltip 直接消费它，保留只有 EVM 可查的路径。另有 Solana 按钮被隐藏但每条仓位行仍挂载 `ShareClosedPosition` 并计算抵押价值和杠杆，可以沿已有分享能力收起该消费。当前证据支持局部删减，EVM 关闭弹窗再打开及无费用全平时的 tooltip 需要在改后复验。 [分派与强转](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/components/TradeHistory/TradeHistoryRow/TradeHistoryRow.tsx#L347-L374) · [tooltip 查询](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/components/TradeHistory/TradeHistoryRow/TradeHistoryRow.tsx#L257-L284) · [行内提交给弹窗](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/components/TradeHistory/TradeHistoryRow/TradeHistoryRow.tsx#L691-L698) · [弹窗计算](https://github.com/gmx-io/gmx-interface/blob/bd17867861/src/components/TradeHistory/TradeHistoryRow/ShareClosedPosition.tsx#L31-L68) |
| R16 / R19 / R20 | 优先收口一个查询身份和一个 SQD transport。继续复用共享 Trades 表格和 pagination hook，保留客户端可见页与服务端游标各自的状态。共享 SQD transport 时只合并 envelope 和 HTTP 入口，经 Chart 和 Trades 的实际读取验证。Chart 的时间窗、对齐活仓的更新版本与缓存仍属于图表。 |
| R21 | 复用现有纯订单类型映射的收益已确定。无需同期统一下单、索引和订单 ABI 枚举。 |

| 经验或规范 | 当前触发路径 | 最终消费者 | 证据与结论 |
| --- | --- | --- | --- |
| RL-01 · #3193 的重复 mapper 意见，TRD-116 的同协议逐层对照 | 同一 `TradeEvent.flags` 与执行价分别进入 Chart 与 Trades | 图表买卖标记、个人历史成交价 | 已证实重复解码。8 种协议 flags 用两个真实 mapper 对照，方向、增减仓、抵押侧及 $70,000 独立预期通过。输入价格 -1 时 Chart 生成负价格，Trades 抛 RangeError。该反例用于界定校验行为，线上可达性未核验。R24。 |
| RL-01 / RL-06 · 共用单位原语和保留各自的业务语义 | positions 和 swaps 都转换整数金额与价格 | Position/Swap Fees 和价格 | 已保护合法执行价单位。仓位资金费与 Swap 影响继续按 R03/R23 的契约处理。两条路径的带符号 USD 转换可以就地去重，保留 SDK 的无符号范围检查及各字段的经济含义，不新增问题编号。 |
| RL-04 / RL-07 · #3201 的 Arbitrum 回归，#3193 的旧市场可见性讨论 | 共享 Row 的数据类型、功能资格及 EVM lifecycle 入口 | EVM Fees、行内分享、位置历史及 Solana Trades | 源码确认两条 formatter 的输入都有稳定判别字段，Solana 不会发 EVM settlement 请求。R07/R18 的删减候选可以减少重复资格判断，真实 tooltip 和 share 交互的组合证据待实施后取得。R05 的历史市场覆盖判断继续沿用。 |

本轮在交付 checkout 上跑了 4 个现有测试文件和 1 个临时差分文件，共 75 项通过，含 9 项差分。临时文件已清理，业务树无差异。未重跑浏览器、全量套件或生产钱包验证。复审依据见 [Divhead #3193 总评](https://github.com/gmx-io/gmx-interface/pull/3193#pullrequestreview-5789044554)、[Sulliven 的旧市场讨论](https://github.com/gmx-io/gmx-interface/pull/3193#discussion_r4490450787)、[Divhead #3201 的 Arbitrum 反例](https://github.com/gmx-io/gmx-interface/pull/3201#discussion_r4519631690) 和 [#3337 维护性复盘](pr-3337-maintainability-review.md)。

## R01–R24 逐项实施判断

2026-12-15。以 PR 初始 head `bd17867861` 和最新核实的 TRD-89 验收为起点。成本是实施与对应测试的量级，按共享改动的单项范围估算。评估中「局部」意为只完成列出的保护或修正。业务验收差异仍按原编号追踪。

| ID | 真实性与用户影响 | 取舍与最简方案 | 成本、风险收益与搁置代价 |
| --- | --- | --- | --- |
| R01 | Linear 明确排除 Mint GT，会话明确要求保留。另有 0.009 四舍五入及缺关联误判零的反例。 | 保留列和共享骨架。用原子量判断阈值，关联缺失时保留未知。保留正式验收对齐项。固定版本执行指令最多发出一个关联 TradeEvent，本轮无需为页面归属增加全量查询。 | 约 5–10 行加定向测试。提示精度修正收益高、回归面小。继续并行保留两份验收口径会让 review 反复，需产品确认。 |
| R02 | 真。基础 PnL 随 impact 改变，Fees 缺 impact。 | 实施。RPNL 用 `pnlPnl`，Fees 采用有符号的已应用 impact，扣除协议记录的差额。复用 GMX 表头和行。 | 约 10–20 行。低结构风险，直接解决财务含义错误。延后会继续显示错误 RPNL。 |
| R03 | 真，资金费支付可显示为收入，并损失跨币种精度。 | 实施。按历史价格转换为 USD 后直接传净资金费，由共享费用行按支付契约取负；EVM 仍读原币金额。 | 约 15–25 行且替换现有换算。低风险、高收益。延后会继续反转支付/收入方向。 |
| R04 | 真，有真实已完成的同 size 减保证金样本。 | 实施。仅允许余额按正确方向变化的 MarketIncrease/MarketDecrease 等 size 事件进入既有保证金展示。 | 约 10–15 行加两方向反例。低风险；延后会漏主流程记录。 |
| R05 | 真。有 XAU 等不在当前历史映射覆盖内的成交，恢复后后页可停在旧映射。 | 局部实施。消费市场来源错误，缺映射明确显示历史部分可用。市场地址覆盖变化时隔离缓存键。完整旧市场身份和代币元数据需历史来源。 | 约 12–25 行。恢复/错误反馈收益高。补全部旧市场需额外身份契约及至少两处组合测试，临时用交易名单扩表会混淆交易资格。延期仍可能缺旧市场行。 |
| R06 | 真，合法 nullable 输入和缺 order 关联可拖垮整批。 | 实施。两种 enrich 独立等待，保留健康行和 partial 状态。无可显示结果且整个 enrich 请求失败时重试原页。 | 约 35–55 行，保持 cursor 进度和健康行。部分状态真实可见，延后时一个坏事件可遮掉整页。 |
| R07 | 真，单仓入口会显示账户全量。 | 局部实施。暂时收起桌面和移动的 Solana 单仓入口。完整接入要用真实 opening/closing 边界校验历史。 | 紧急保护约 5 行。完整实现预计 60–120 行并要验证平仓后重开。延期代价是暂时只能查账户历史，已消除误导入口。 |
| R08 | 真，SWR 后页失败仍给旧行，原 UI 隐藏错误。 | 实施。Solana 保留旧行并提供分页区的失败和重试反馈；市场数据未就绪时由其原数据源恢复。 | 约 20–30 行，和 R10 共用控制区。低风险，高收益；延后会让用户误以为已到末尾。 |
| R09 | 同交易假设已证实，三笔真实 Limit 多跳满足当前关联。跨交易和旧版本线上覆盖待验证。 | 暂缓协议查询重写。尝试按 order 和 parent id 读生产索引时两次超时，仓库迁移也未见对应索引。延用 R06 的 partial 提示。 | 预计 35–60 行及实际索引查询/多跳对账。缺少延迟证据时可能让主流 Swap 慢或超时。延期仍可能缺跨交易/旧版本 Swap。 |
| R10 | 真，空筛选可能扫完整账户，单 HTTP 超时无法控制总量。 | 实施。每次扫描与请求页尺寸对应的固定批次，空批次保留明确 Load more；EVM 保持原预取。 | 约 10 行 adapter 加 R08 共用 UI。中低风险，稀疏筛选需额外点击。延期是长加载、请求放大。单批中的请求取消留给传输层改造。 |
| R11 | 真，恢复中 owner 暂无，桌面/移动可落入假空。 | 实施。使用 session 已有 `isRestoring` 保持加载。 | 约 5 行，风险低。延后会在恢复网络较慢时误报无记录。 |
| R12 | 真，初次 PR 只覆盖执行事件。 | 暂缓。OrderUpdated/Removed 可见，但需一并验证创建/修改/取消/冻结/ADL、去重和动作筛选。 | 约 100–200 行及多类真实事件。分支在主路径修复后独立交付；延期用户暂时只查已执行记录。 |
| R13 | 真，Solana 没有可用 CSV。 | 暂缓。现有导出入口依赖 EVM 原始页与不同查询语义。需校验完整区间、日期、筛选及格式。 | 约 60–120 行及导出对账。盲接会生成不完整财务记录；延期需使用独立历史来源导出。 |
| R14 | 缺少 VIP 项为真，逐笔折扣来源未证实。 | 暂缓。需逐笔历史等级/折扣或权威折扣字段，沿用实际结算费用。 | 未知数据合同决定成本；即使 UI 只改几行，也不能用当前等级历史回算。延期用户无法拆出折扣，实际 Fees 保留。 |
| R15 | 目前缺清算返还详情；旧 EVM 推导已被 Row 遮蔽。 | 局部实施。Solana 执行格式化直接绕开 EVM 返还推导；保留 action 状态、执行价及可核验影响。实际返还待对账。 | 约 5–10 行，与 R18 同路径。低风险；延期逐笔详情仍不可见，但不会以估算冒充。 |
| R16 | 真，Trades、Mint、Chart 对 envelope 各自有一份校验。 | 实施。复用一个采用现有 `postJson` 的边界，各用途持有自己的实体字段和缓存。 | 小模块 13 行，替代约 20 余行。低风险，减少错误策略漂移；延后主要是维护成本。 |
| R17 | 真，先前测试未覆盖本轮修复的边界。 | 实施本轮鉴别性用例。保留普通映射、关联、金额的测试，并覆盖空批次/终页/下页重试。真实清算、全量旧市场、Limit 跨交易及完整移动端继续跟踪。 | 约 100 行测试同步覆盖多项，不重复生产逻辑。延期会使修复无法抵御回归。 |
| R18 | 真，订单阈值占位后从 Row 抹去两条 formatter 输出。 | 局部实施。由共享 formatter 显式选成交价或委托价显示，移除 Row 后处理。适配器保留共享类型目前需要的占位；实际阈值字段获取归订单历史。 | 几十行局部替换。低于放宽整个 SDK union 的风险，收益为共享 Row 简化和可显示已证实影响。延期会继续把同一规则维护在两处。 |
| R19 | 真，分页从位置下标和闭包混读，来源由可省略字段判定。 | 实施。具名请求键 + 明确来源页类型，保留 EVM offset 和 Solana cursor。 | 主要替换同一 hook 内约 60 行，净减为目标。需验缓存隔离、分页语义；延期每次新增参数有键和请求漂移风险。 |
| R20 | 真，查询身份归属分散。路由已反证当前 EVM Dashboard 被写成 Solana owner。 | 实施。Trade 页面从已存在的 account selector 提供历史 owner，表格消费明确账户。EVM share 仍用原入口。 | 约 15 行局部替换。低风险；延期需要长期维护页面与表格的隐含账户规则。 |
| R21 | 在交付 base 真，普通五项已有共用表；原开发分支缺该模块。 | 暂缓跨分支复用。保留 guard 并由历史本地表派生类型。待开发基础吸收现有 owner 后才能用一次小改动复用。 | 复用约 8 行；现在要为几条映射移植上游订单模块或增加两处差异，收益低。延期保留小型重复。 |
| R22 | 真，有零入金、2 USDC 扣费的共享 formatter 反例。 | 局部实施。普通增减仓显示有符号的 Net margin change。实际用户入金/提取的历史字段需独立验证。 | 约 15 行。低风险地澄清经济语义；延期会继续把净余额变化误读成入金或提取。 |
| R23 | 真，Swap 单元格含 impact，表头只报 fees。 | 实施，和 R02 一起复用 GMX 表头。 | 约 5 行删除，低风险。延期会继续误解非零 impact 的 Swap。 |
| R24 | 真。合法输入等价，非法负价格处理分叉。 | 实施。共用事件 flags 解码和既有 SDK 价格单位校验，保持 Chart 的 range/cache。 | 9 行纯 helper 加既有调用点替换。合法值风险低；坏价格采用 SDK 明确错误。延期可能让同笔历史出现跨视图单位或方向漂移。 |

原需求分支的签名提交为 `ffb9581728`，release 对应签名提交为 `e983b3759b`，range-diff 显示补丁等价。增量生产 TypeScript 为 +302/−266（净增 36），测试为 +208/−17，locale 为 +99/−59。开发目录 208 个用例通过（相同 104 项在两个 Vitest project 中运行），交付目录 104 项通过。现有生产浏览器验证归初始 head；新 head 完成 SDK 声明、App/Landing 类型、变更文件 ESLint/Prettier、断言和 locale 编译。业务 PR 保留 Draft。仍待正式验收对齐的条目以上表为准。

## 第五轮目标深度复审（2026-12-17）

**结论：需修改。** 对象为 [#3468](https://github.com/gmx-io/gmx-interface/pull/3468) 的 `f22d1ae16e`，主审区间是上次完整自审 `bd17867861` 至该 head 的 19 个提交、40 个文件。Divhead 的正式评审绑定 `61627e1992`，覆盖其中早期版本。GitHub 记录在当前 head 的 Kenny COMMENTED 来自反馈回复。同轮核对当前 release `fad071b383` 的 GitHub 合并树 `44624729fe`，父提交为该 release 和本轮 head。合并差异为 39 个文件，与 PR head 的 Trades、Pagination、生命周期查询、页面入口及历史 SDK 类型一致。上游有 SWR 重试策略、市场配置和交易通知改动，已核对相关消费者，未在合并树重新做浏览器验证。风险 T2，涉及有符号财务展示、共享 Hook 与缓存。此次仅记录审查及验证。

### 复审问题记录表

依据当前最终树去重。R01–R24 中仍影响交付的原问题在本表接续。独立问题从 R25 起。严重度衡量实际影响，验证缺口和结构建议保留对应类别。

| ID | 严重度与状态 | 触发、证据与用户影响 | 最小收口 |
| --- | --- | --- | --- |
| R25 | **高 · 新发现 · 复现** | Solana 首批历史可以持续陈旧。签名后台化提交同时设置 `revalidateFirstPage: false`。SWR 2.x 在普通轮询或重新聚焦时会进入 infinite fetcher，但有缓存且没有显式 `mutate` 的页会直接复用。订单状态回调也没有刷新这条历史。真实 Hook、真实 SWR、模拟索引的探针先显示 `old`，索引随后提供 `new,old`，多个刷新周期后页面仍显示 `old`。空缓存也可能继续显示无成交。现有“续页时不要重复拉首批”的测试无法区分普通刷新。 [Hook](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/domain/synthetics/tradeHistory/useTradeHistory.ts#L200) | 分开处理首批刷新和向后翻页，继续复用健康旧页。验证同 owner 有新 fill、空历史随后首次有成交、向后翻页不重复查首批，以及切钱包时旧结果不覆盖当前列表。首批变化时要同时验证旧游标链的衔接。 |
| R06 | **高 · 原编号 · 局部修复仍有缺口** | 坏 position row 不再摧毁健康同批结果，但当一类关联查询失败且另一类成功、或市场元数据缺失时，处理会推进游标并仅保留 `isPartial`。表格有任意健康行时完全忽略 `isPartial`。空页耗尽时显示通用失败，但 Retry 只在 `historyError` 存在时出现。现有测试已能构造健康行加缺关联行，最终 UI 分支只在空页消费标记。已知旧市场缺覆盖见 R05，跨交易 Swap 见 R09。 [适配器](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/domain/gmsol/tradeHistory/fetchGmsolTradeActions.ts#L332) · [最终空态](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/components/TradeHistory/TradeHistory.tsx#L463) | 保持可读行和当前分页。将索引覆盖不足与可重试关联失败明确传给 UI，用现有错误反馈位置表达状态。Kenny 之前要求减少分页区按钮和插入提示，具体提示位置需要沿用约定的界面方式。补健康行混合缺失、筛选后空页、关联恢复三个断言。 |
| R10 | **中 · 原编号 · 复现** | 单次 adapter 查询有扫描预算，组件预取仍会串行读完整个稀疏账户。Action 筛选在映射后执行，稀疏批次期间 `pageCount < currentPage + 2` 恒成立。探针只在首批返回一个可见行，随后十批均为空，在未翻页时发出 11 批请求。工作流可在长钱包上重现原先的等待累加。 [预取](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/components/TradeHistory/usePrefetchTradeHistory.ts#L11) · [筛选位置](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/domain/gmsol/tradeHistory/fetchGmsolTradeActions.ts#L371) | 定义用户继续请求和有限自动预取的边界，保留游标与已加载行。可推到 SQD 的筛选按字段和混合游标证据决定。Action 当前仍会读取仓位与 Swap 两个来源，确定只需要其中一类时可先缩小来源。验证少量空批可跨过、密集后页能继续、历史长度增长时自动成本有界。 |
| R07 | **中 · 原编号 · 复现活仓重试边界** | Trades 的已成交入口已用浏览器验证开平两轮；活仓入口另有时序风险。点击时固化 `tradeId/updatedAtSlot`，resolver 只查最新事件并要求完全等于点击快照。如果索引在请求到达前已从 slot 90 移到 91，即便是同一轮，Retry 仍对旧 anchor 重查最新事件，持续失败。真实 resolver 探针验证两次旧 anchor 均失败，重新取 slot 91 才成功。错误隔离保护没有回退到钱包全量历史。 [选择与重试](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/components/TradeHistory/TradeHistory.tsx#L109) · [活仓边界](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/domain/gmsol/tradeHistory/gmsolPositionLifecycle.ts#L40) | 优先核对能否按点击快照查历史锚点。若需更新锚点，先证明仍为同一生命周期，遇关闭重开时提示重新选择。用活仓、索引落后及索引超前、重开反例覆盖真实入口。 |
| R08 | **中 · 原编号 · 错误可见，重试仍可放大** | 后页整批失败现在有提示、旧行保留。前端 Retry 直接调用 bound `mutate()`，SWR 按全部当前页重新取数。以已有分页回归为正向对照，追加独立断言后确认 Retry 成功恢复，但此前只查一次的健康首批又查一次。页数大时会重做失败页之前的请求，且刷新出来的不同首批可能重建游标链。 [Retry](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/domain/synthetics/tradeHistory/useTradeHistory.ts#L242) | 区分恢复首屏、恢复失败游标与刷最新记录。使用明确的失败页范围，验证后页重试保留选中页、首批健康行和失败页恢复。与 R25 共用刷新策略设计。 |
| R24 | **中 · 原编号 · 复现 Chart 回归** | 共用 SDK 单位函数后，负执行价会抛 RangeError。Chart 在归一化前已将原始事件提交进范围缓存。一个正常事件加一个负价事件时，整个结果拒绝，正常标记也无法返回。旧 Chart 的直接乘法不会在这个位置抛异常。该输入是受控反例，生产频率未核实。 [Chart 缓存提交及投影](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/domain/gmsol/tradingview/createGmsolChartTradesFetcher.ts#L149) | 保留单位约束，在事件项边界诊断坏记录，确保其不能破坏同批健康标记或长期污染缓存。测试同时断言合法绝对价、坏行隔离及后续刷新。 |
| R26 | **中 · 新发现 · 源码确认** | 签名移出分页后，`solanaSignatures` 只消费 data，关闭焦点刷新和自动重试。后台请求失败、或索引一时还没有 instruction relation 时，合法成交行的 Solscan 链接会消失，页面没有签名专属状态。历史 Retry 只调用另一套 SWR key。正常浏览器场景已证实签名成功时链接正确，失败恢复路径仍无集成证据。 [签名 Hook](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/components/TradeHistory/TradeHistory.tsx#L215) · [链接消费者](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/components/TradeHistory/TradeHistoryRow/TradeHistoryRow.tsx#L503) | 保持签名取数独立于列表。让签名未知和请求失败有可恢复的路径，并保留行展示。优先复用已知批量请求与单独缓存键，验证失败恢复、索引迟到、翻页时旧结果归属。 |
| R27 | **低 · 新发现 · 层级与所有权不符** | 共享 `TradeHistory` 组件直接持有两组 Solana 专属 SWR 请求、动态 import、取数错误和签名重试决策。此前实际消费者只有 UI，但 Solana 规范要求共享 UI 通过 domain Hook 接入。Action 输入类型又由 SWR hook 定义后供纯索引 adapter 引用，两个生命周期解析器各自编码最新 revision guard。现状增加了后续修改覆盖面。 [组件取数](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/components/TradeHistory/TradeHistory.tsx#L122) · [Chart 解析](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/domain/gmsol/tradingview/createGmsolChartTradesFetcher.ts#L93) | 将两组只读取数收口到现有历史 domain 边界，组件保留选中、清除和表格交互。Action 选项与 domain 入参使用同一类型来源。两类生命周期读取有不同输出和缓存边界，先统一共享 guard 或边界规则，避免把两个读取器合成通用框架。 |
| R28 | **低 · 新发现 · 可直接精简** | 范围回退时遗留了新增的 `GMSOL_GT_DECIMALS`、仅被本文件调用的导出 `TableSkeletonTheme` 和无人传入的 `hideActions`。十个 locale 的 `Load more trades` 也只剩测试中的否定断言。对当前合并树查全仓消费者确认。Mint GT 已按 R01 移除，此条只跟踪残留维护面。 [常量](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/config/gmsol/program.ts#L3) · [Skeleton](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/components/Skeleton/Skeleton.tsx#L21) | 删除无消费者的入口、翻译和常量，保留 Solana 与 EVM 的实际骨架列。确认部分恢复方案若重新引入按钮，按届时产品行为配置文案。 |
| R29 | **交付检查 · 继承自 release** | 两个 Audit job 因 Vite 6.4.3 的已知公告失败。当前 release 的 lockfile 已有同一版本，此 PR 对 package、lockfile 与 Audit workflow 均无改动。其他已有 CI 包括组件、lint、类型与回归通过。 [失败日志](https://github.com/gmx-io/gmx-interface/actions/runs/50013874943/job/154170014725) · [release lockfile](https://github.com/gmx-io/gmx-interface/blob/fad071b383/yarn.lock) | 通过上游依赖修复恢复 Audit 后再核对交付检查。此项归发布依赖维护。 |

### R01–R24 其余状态核对

| 条目 | 最终结论 |
| --- | --- |
| R01、R12–R14 | Mint GT 功能已移除。真实 ADL 已展示，Action 能区分 ADL 与普通减仓。建单、改单、撤单、全部导出和历史 VIP 符合最新范围拆分，归 [TRD-397](https://linear.app/gmx-io/issue/TRD-397)。冻结属于未执行订单活动，当前仅成交范围内不构成缺陷。 |
| R02、R03、R04、R18、R22、R23 | 基础 RPNL、影响及费用分项沿 adapter 到最终行消费。用 SQD 固定来源核对 `pnlPnl` 独立于 impact、`priceImpactDiff` 是需扣的正值。资金费正值为成本，共享费用行取负。定向样本覆盖等 size 存取、保证金净变化标签、真实执行价及隐藏委托阈值、ADL 单独标签。全量成交金额对账和清算返还仍未完成。 [SQD 金额来源](https://github.com/gmsol-labs/gmtrade-sqd/blob/554923b113f1209f4e9a9d4c2df4a96222d1b3bb/squids/core/src/utils/volume/volume-processor.ts#L71) |
| R05、R09、R15 | 仍留原编号。当前可交易市场清单不能覆盖历史市场，跨交易执行和关单的 Swap 仍可能遗漏，清算结算详情尚未对账。清算已绕开 EVM 的返还金额估算，旧市场也不会因此获得交易资格。缺失提示共因归 R06。 |
| R11、R16、R19、R20 | UI 已用钱包恢复态区分假空；共用 GraphQL envelope、具名 SWR 请求、来源页类型和页面账户 selector 都已落地。旧 owner 或日期的延迟结果未覆盖新列表的现有测试通过。数据源网络切换、重挂载和 EVM Share 联动仍需完整浏览器复测。 |
| R17 | 增量测试覆盖从页尾预取、空批续读、失败恢复、旧结果迟到、市场与 Action 稀疏筛选、保证金和 ADL 展示。现有 Paginator/Hooks 两个新增 spec 位于模块根，项目新测试要求放对应 `__tests__/`。首次刷新、稀疏总量、重试请求范围和图表坏行补证已纳入对应问题。 |
| R21 | 仍待清理。最新 release 的 `transactions/orderKinds.ts` 已具备普通仓位订单映射。历史适配器可复用已有映射，保留 ADL、清算及运行时未知分支。当前映射一致，此为维护问题。 |

### 经验与验收核对

| 经验 | 当前触发路径 | 最终消费者 | 证据与结论 |
| --- | --- | --- | --- |
| RL-02/RL-04 的新鲜度与会话归属 | 新成交入索引、钱包或日期切换、首批缓存 | Trades 可见行 | **需修改。** 迟到隔离对照通过，首次缓存刷新在同钱包新成交后失效，见 R25。 |
| RL-04 的有界续查和部分成功 | Slot、游标、关联响应到页面 | 分页、Retry、可见行 | **需修改。** 按单批限量无法限制自动串行总量。失败页恢复会重读成功页，部分结果可无提示，见 R06/R07/R08/R10。 |
| RL-01/RL-06 的共享接缝及金额口径 | 历史原子值、市场 decimals、flags、费用分项 | Trades 的执行价、RPNL、Fees 和图表标记 | **部分已保护。** 合法样本保持单位、符号和 ADL 显示。图表的坏价格异常污染同批结果，见 R24。 |
| RL-05/RL-07 的验收证据与范围 | DES-65、TRD-89、TRD-397、Divhead 的反馈和最终远端 | 个人 Trades 与 review | **部分已保护。** 公共市场面板的 DES-65 决议不影响个人历史，执行版保留个人入口，落实范围拆分。真实 ADL 与历史单仓 UI 已有证据。最新远端的 All Time 浏览器连续翻页、活仓入口、移动端、切网和 flag off 仍未覆盖。 |

验收对照：已执行仓位、保证金调整、Swap 及 ADL 可映射，清算返还与历史覆盖仍有限。日期、市场、方向、Action、已执行仓位成交的单仓入口有源码和定向证据。活仓单仓导航有复现的重试缺口。真实 QA 地址已按 head 查询和游标读到 2025 年记录，不能替代浏览器连续翻页。已知部分历史时的可见反馈仍需补齐。Mint/rewards 排除和 TRD-397 拆分已核验。

验证：在干净的交付 checkout `f22d1ae16e`，本轮 **10 个正式定向文件、110 项通过**，含分页、适配器、图表、共享行、生命周期和 EVM Trades/Claims CSV。临时反例中，4 项用于标出当前不满足的预期，均在目标断言失败，另有 1 项 resolver 探针复现旧锚点不恢复且新锚点成功。临时文件已清理。现有 CI 的组件、标准类型和测试、SDK standalone 通过，Audit 见 R29。审查了当前 release 合并树和针对相关路径的内容差异，未在合并树重跑全量、移动浏览器、真实钱包切网或 flag-off。审查使用历史生产读样本与本地模拟失败，没有对生产端做负载或故障注入。

维护与交接：最新 release 的 90 天 ownership 报告显示 Qwinn 为共享 Trades、Pagination 和 SDK 历史主要联系人，Tim 为 Trades 高相关作者，Rainer 为图表路径主要联系人。Divhead 已对较早版本反馈，最新 head 的共享改动和关键恢复问题仍需独立复审。Chloe 对应历史范围和缺失数据口径，Ethan 对应 SQD 关联及覆盖。#3478 与本 PR 的共享目录重叠限于 EVM 导出 hook，该文件不在最终合并差异。当前建议保持 TRD-89 为 In Review，先修正确性与恢复问题再复验。未改 Linear、PR、业务分支或 reviewer 状态。

## 第六轮维护性专项复审（2026-12-17）

**结论仍为需修改。** 对象仅为 `bd17867861..f22d1ae16e` 的后续增量，保留第五轮正确性结论。核对实时 TRD-89、PR head、release `fad071b383` 与合并树 `44624729fe`，均未变。以真实调用方、最小充分设计和状态归属为主。独立的简化项新增 R30–R32，其他发现回填既有编号。

### 维护性问题记录表

| ID | 类别与优先级 | 实现负担与最小替代 | 验证与保护 |
| --- | --- | --- | --- |
| R30 | **中 · 新发现 · 已验证精简候选** | Solana 历史 adapter 的运行时只有 `useTradeHistory` 一个入口，Trades 每次请求 100 条，并始终传 `deferSignatures: true`。共享 Share hook 用 5 条但在 Solana 禁用，CSV 已撤回。当前 adapter 仍保留批内多次扫描、同步 position 签名查询、可选关联响应和两套签名赋值。将 adapter 收敛为一次索引批次，保留外层游标续页；position 签名由现有可见页查询补齐，Swap 继续在其关联请求中解析签名，因 `parentId` 是路线归属条件。Order kind 改用同一 query 的变量传递，并继续走 `queryGmsolIndexer`。 [唯一生产调用](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/domain/synthetics/tradeHistory/useTradeHistory.ts#L200) · [双路径](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/domain/gmsol/tradeHistory/fetchGmsolTradeActions.ts#L217) | 存在 1、10、100 条 fixture，保持所有 1–100 的页大小仍可完成，当前运行时没有超过 100 的调用。用只存在于临时文件的候选核对 **19/19** 适配器用例；position 签名断言改为现网延后读取契约，Swap 签名预期保留。与 R26 的签名失败恢复独立，与 R10 的跨请求预算独立。 |
| R31 | **中 · 新发现 · 已验证逻辑等价** | 已排序的两路数据各最多 100。任何来源满批，其末 ID 以下的候选一定在合并前 100 之外，因为该来源自身已有 100 个不小于末 ID 的候选。当前再次求 `mergeBoundary` 并过滤，和直接取合并排序前 100 等价。继续条件可由任一来源满批或两路合计超过上限推导。 [合并与游标](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/domain/gmsol/tradeHistory/fetchGmsolTradeActions.ts#L295) | 证明依赖生产 GraphQL 的 ID 降序和各源的固定上限。4 个批大小共 **40,000** 组排序源差分，页内容和 continuation 一致；保留无进展校验、空/稀疏批游标、末批终止和提前填满时的行游标。候选先独立通过 19/19，再与 R30 合并验证。与 R19 的请求键结构问题独立。 |
| R32 | **低 · 新发现 · 状态归属可精简** | 后续变更让 `usePagination` 内部对切片限页，`TradeHistory` 再用 `selectedPage/currentPage` 限页，并用 effect 把派生结果写回。分页栏、预取、表格切片依赖两个位置对同一页边界做一致解释。归到已有 `usePagination`，在明确启用的已加载游标分页模式里，由同一个有效页驱动切片和控件，只在真实结果已到达且页数缩小时提交回退。 [共享切片](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/components/Pagination/usePagination.ts#L29) · [Trades 镜像状态](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/components/TradeHistory/TradeHistory.tsx#L208) | **13,668** 组静态切片对照一致。完整状态迁移仍需测试：旧第 4 页缩到第 2 页后再扩张须留在第 2 页；请求暂时未返回时保留有效选择；换筛选回到首页。Claims、Markets、Pools、Referrals、User Incentives 沿用当前分页调用语义。R19 继续只跟踪请求身份，R10 继续只跟踪取数预算。 |
| R07 | **原编号 · 请求步骤可减** | 从已成交行进入时，事件 ID 已知。现有第一请求只取同仓位的最新事件，第二请求用它给结束和下次开仓查询加上界。在同一索引快照内，可把 latest、opening、previous close、next opening 和 close 放到同一 GraphQL 操作，读取最邻近的边界并在结果内验证。历史入口可从两次串行 HTTP 缩为一次，同时消除跨两次取数的时间窗口。 [历史 resolver](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/domain/gmsol/tradeHistory/gmsolPositionLifecycle.ts#L27) | **131,072** 个小型事件序列/锚点组合在固定索引快照下返回相同边界。该验证未实际运行新 GraphQL，也未测线上耗时。保持缺开仓、前后两轮交叉拒绝与结束回退。活仓入口的 revision 确认和已复现的过期锚点问题另沿 R07 处理，不能机械改用历史模式。 |
| R27 | **原编号 · 可落地的组件和 domain 收口** | 提取签名和生命周期的两处取数责任时应同时消掉组件中的 pending/error/retry 转译，不把整块搬成再返回一串低层状态的包装。历史 Action 的选项、选中值、查询输入目前分散声明同组字段，ADL 增量出现了重复标记。用同一个 history filter 类型，由 UI 选项扩充标签和网络可用性；`executedOnly` 同时代表 Solana 能力、禁用 TWAP 和启用 ADL，应在现有筛选入口直接说明网络或支持范围。Chart 的 `query` 只改变 positional 参数形状，移除该转发可直接用已有 envelope。 [组件取数](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/components/TradeHistory/TradeHistory.tsx#L122) · [筛选](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/components/TradeHistory/filters/ActionFilter.tsx#L212) · [Chart 转发](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/domain/gmsol/tradingview/createGmsolChartTradesFetcher.ts#L29) | 保留 EVM/Solana 独立选择，保留 per-widget Chart 缓存，只共享经核验的查询/解析规则。SDK 不接收 React/SWR 类型。暂不新建通用历史状态机。 |
| R18、R21、R28 | **原编号 · 可执行删减** | R18：Solana execution 的仓位价格在返回值处覆盖，MarketDecrease 等分支仍组装后来丢弃的委托价说明。优先在同 formatter 由 execution 分支生成成交价和实际 impact，EVM 分支保留委托阈值与原行为。R21：复用合并树的普通五类订单映射，历史层单列 StopIncrease、Liquidation 和 ADL，并保留运行时未知判断；不可用 Borsh ordinal 替代 UI enum。R28：与范围回撤一并清理未消费常量、Skeleton 公共出口及 locale 条目。 | 不扩共享订单 enum 以表达后端历史特有类别，不能把 ADL 直接等同普通减仓，也不要用删除阈值展示换取代码减少。用现有 EVM/Solana formatter 绝对金额、ADL 独立分类和缺字段用例分别证明。 |

### 保留的设计与实施顺序

| 经验与规则 | 当前触发 | 真实消费者 | 判断 |
| --- | --- | --- | --- |
| RL-01 的调用方和状态归属 | 只读历史分页、可见页签名、共享交互 | Trades、Share、Chart | **先删有证据的冗余。** R30/R31 可在局部一起收口，后续用真实 Hook 检查首批刷新和失败游标。撤回的同步签名路径不再为已延期 CSV 保留。 |
| RL-02/RL-04 的缓存正确性 | 后续批次入库、空页、失败重试、钱包和筛选变化 | 表格、页码和继续按钮 | **继续 R06/R08/R10/R25。** SWR 缓存按请求范围保留，后页可重试，已加载健康行应继续显示。位置和 Swap 的失败隔离不能为了合并查询或删分支而改成一处失败全页失败。 |
| RL-01/RL-06 的精确复用 | 执行价、订单种类、仓位复用 | formatter、单仓导航、图表 | **区分协议事实和 UI 形状。** 可复用共享金额和状态规则，历史开平区间与活仓 revision 保持各自证明。继续 R07/R18/R21/R24/R27。 |
| RL-05/RL-07 的验证和最终需求 | 本期仅成交，范围回退及新候选 | 个人 Trades、EVM 导出、review | **对照当前需求。** TRD-397 保留原实现引用，当前 PR 只需承担实际消费者。新增候选以定向行为证据衡量，浏览器和真实 SQD 仍需在实施后复验。 |

本轮候选同时应用 R30/R31 时，adapter 从 **431 行减到 398 行**。该数字是临时原型观测，主要收益是移除两组无人使用的执行分支和一次无效筛选，而不是压缩代码格式。仅操作临时文件及个人记录，临时文件已清理。R32 的状态接线、R07 的新 GraphQL 和 R27 的收口方案尚未改业务或运行真实浏览器；上一轮合并树证据仍有效。不要由本轮专项判断覆盖第五轮的正确性、数据覆盖与 Audit 结论。

## 独立增量正确性复审（2026-12-17）

**需修改。** 审查固定为 `bd17867861..f22d1ae16e` 的 19 个提交，从 `e983b3759b` 起，40 个文件。初版仅用于确认消费者、历史保护及归因。开始和结束远端一致，GitHub head 为 `f22d1ae16e`，目标为 `release`，PR 元数据仍返回原 base SHA `513030bf3b`。实时 release 为 `fad071b383`。GitHub 合并提交 `44624729fe` 的父提交是实时 release 和本轮 head，tree `aef1b0f43b2c00c436ce683e6f4f4fcc408775e3` 与本地 `git merge-tree --write-tree` 一致，合并后对 release 的差异为 39 文件。历史表格、分页、适配器、图表历史读取器及页面入口的审查文件在 head 与合并树内容相同。上游 SWR 只为 `MulticallBatchError` 修改重试时序，当前 SQD 请求、比较器和轮询策略维持原合同。19 个提交本地签名均为 `G`。PR 当前为非 Draft、可干净合并、GitHub 状态 Blocked。R29 继承的两项 Audit 失败仍在。 [PR #3468](https://github.com/gmx-io/gmx-interface/pull/3468) · [合并提交](https://github.com/gmx-io/gmx-interface/commit/44624729fe)

实时 TRD-89 为 Kenny / In Review。本期交付个人已执行活动、筛选、分页和单仓导航。建单、改单、撤单、全部 Solana CSV 和历史 GT VIP 折扣已移到 TRD-397。Mint GT 已移除。DES-65 的市场 Trades 与 VOB 面板决定保留用户个人历史。Divhead 在 `61627e1992` 要求范围对齐、移除 Mint GT、覆盖 ADL。范围回帖和现行 Linear 一致，两个行内评论也都有最终代码和回帖。ADL 独立分类保留，当前 head 尚未取得 Divhead 新批准。Rainer 在 #3464 报告的 All Time 缺旧历史以及 Trades/Claims 切语言，分别对照当前游标、真实索引已有 2025 年旧记录及 `778dfdfead` 的响应式标签。长钱包的最终页面连续翻页继续跟踪 R10/R17。 [TRD-89](https://linear.app/gmx-io/issue/TRD-89) · [TRD-397](https://linear.app/gmx-io/issue/TRD-397) · [DES-65](https://linear.app/gmx-io/issue/DES-65) · [Divhead review](https://github.com/gmx-io/gmx-interface/pull/3468#pullrequestreview-6347664466) · [范围回帖](https://github.com/gmx-io/gmx-interface/pull/3468#issuecomment-7801309422) · [Rainer QA](https://github.com/gmx-io/gmx-interface/pull/3464#issuecomment-7725833326)

### R33 Solscan 签名更新被缓存比较器丢弃

- **严重度中，受控复现。** `d7bd810759` 把签名查询从游标移出，最终 `f22d1ae16e` 的 fetcher 返回 `Map`，共享 SWR 沿用当前 lockfile 对应的 `dequal/lite`。该实现比较可枚举属性并将不同 `Map` 判为相等。SWR 收到第二个响应后保留初始 Map。可见页用缓存 Map 逐行查 ID，旧数据直接决定 Solscan 链接是否渲染。 [签名返回类型](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/domain/gmsol/tradeHistory/fetchGmsolTradeSignatures.ts#L6) · [查询和行消费](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/components/TradeHistory/TradeHistory.tsx#L215) · [链接渲染](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/components/TradeHistory/TradeHistoryRow/TradeHistoryRow.tsx#L503)
- **触发和影响。** 首次查询成功但 relation 还未入库，返回空或部分 Map。保持当前页和签名 key，轮询随后取回 relation。受控 React + 真实 SWR 探针确认同一 key 请求超过两次且已返回含签名的 Map，链接消费者仍读空值。相同请求和轮询时序下，普通对象对照更新为签名。生产样本 20/20 有签名，提供正常关联对照。发生频率待验。
- **最小修正。** 让签名 fetcher 返回 `Record<string, string>`，按 ID 取值，保留可见页独立取数和已有 Swap 签名。补首次空或部分结果、同 key 补齐、签名值变更和切页旧结果隔离断言。R26 继续跟踪传输失败后的恢复路径，R33 即使反复成功请求仍可触发。

### 既有条目补证

| ID | 本轮确认、影响和最小修正 |
| --- | --- |
| R25 · 高 | `f22d1ae16e` 真实历史 Hook + SWR 带轮询，模拟同钱包新成交入索引。约七个轮询周期后只请求过一次首批，列表仍是旧记录。续查正常的既有测试同时通过。需分别处理首批更新和向后扫描，用新首批建立一致游标链。 [首批选项](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/domain/synthetics/tradeHistory/useTradeHistory.ts#L193) |
| R06 · 高 | 当前适配器在有健康记录时可丢失一支关联并推进 cursor，UI 有行时不展示 `isPartial`。另以受控的方向 flags 与 size 变动不一致的已知 MarketDecrease 试验，返回终页空数组且 `isPartial: false`，能触发假空。ADL 已有单独保护，同类无法表示的其他已执行记录仍走静默分支，实际异常频率未核实。标记未能映射的执行记录，并在保留健康行时显示覆盖状态。暂时性失败保留可重试边界。 [映射](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/domain/gmsol/tradeHistory/fetchGmsolTradeActions.ts#L348) · [空态](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/components/TradeHistory/TradeHistory.tsx#L463) |
| R07 · 中 | 用 `f22d1ae16e` resolver 模拟 revision 90 被同一仓位的 91 超过。旧点击和 Retry 都拒绝，91 的新锚点成功。生产同一地址 6 月 6 日有相邻关闭、开仓、关闭、再开仓，重放两步 bounds 查询正确取 04:38:47–05:01:46 UTC，排除了 04:07:49 和 05:03:46 的相邻事件。以原快照找到可验证的锚点并保留跨周期 guard。桌面和移动源代码均传相同 revision，两个响应式容器互斥，跨断点会重挂载并失去 TradeHistory 局部筛选，实际导航与切换待浏览器核验。 [Resolver](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/domain/gmsol/tradeHistory/gmsolPositionLifecycle.ts#L19) · [桌面](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/pages/SyntheticsPage/SyntheticsPage.tsx#L511) · [移动](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/pages/SyntheticsPage/SyntheticsPage.tsx#L608) |
| R08/R10 · 中 | 既有定向测试验证有进展的空批、首批失败、后页失败后保留旧行、末页箭头和迟到请求。源码仍是无限稀疏链自动续读，Retry 仍走无限列表的全页 `mutate()`，沿用第五轮复现证据。增加总扫描预算与失败页恢复策略后需检查健康页、有效页选择和最新成交同时保留。 [预取](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/components/TradeHistory/usePrefetchTradeHistory.ts#L11) · [Retry](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/domain/synthetics/tradeHistory/useTradeHistory.ts#L235) |
| R24 · 中 | 最终 chart fetcher 探针放入一条有效记录与一条负执行价，调用两次均报 RangeError，而且第二次用第一次缓存，健康记录始终未返回。只有健康行的对照返回标记。Rainer 的并发范围累积与 Divhead 的 revision guard 继续受到现有用例保护。坏行应在写入范围缓存前隔离，并继续验证单位、范围与 revision。 [Chart 投影](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/domain/gmsol/tradingview/createGmsolChartTradesFetcher.ts#L155) · [Rainer 增量缓存](https://github.com/gmx-io/gmx-interface/commit/bab746182f) · [Divhead revision 修复](https://github.com/gmx-io/gmx-interface/commit/6e27ba02e1) |
| R26 · 中 | 使用真实 SWR 模拟签名查询抛错，之后即使服务恢复也保持一次调用。该 Hook 继承 app 轮询，SWR 遇到 error 时暂停例行取数，而 Hook 禁用了错误自动重试和聚焦刷新。缓存 key 变化、重挂载或网络重连仍可能触发新请求。保留签名查询独立于历史分页并提供自身恢复。成功响应的比较器问题见 R33。 [Hook](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/components/TradeHistory/TradeHistory.tsx#L219) |

### 验收与证据

| 经验或验收条件 | 生产入口及消费者 | 本轮证据与边界 |
| --- | --- | --- |
| RL-02/RL-04 的身份与新鲜度 | 钱包 owner、真实 network、日期、市场/方向、Action、单仓边界 → SWR key → 游标与可见页 | **部分保护。** 既有 Hook 测试实际更换 owner 或日期再释放旧页，当前列表仍正确。网络由 route 和 `SWRConfig` 的 network key 重挂载。真实浏览器切网及 flag off 未跑。R25 首批停更，R33 在成功请求后仍可丢签名更新。 |
| RL-04 的有界读取与部分结果 | 日期和单仓先传索引，市场/方向/抵押币和 Action 过滤归一化结果 → 页码、列表、错误和重试 | **需修改。** 组合探针断言请求内 owner、日期端点及单仓界限，并对同批空项、错误方向和独立保证金 Action 进行鉴别，终页只保留匹配普通减仓。生产 owner/date/仓位 ID 闭区间查询返回边界内行。已读取正常终页的控制条件成立，R06/R08/R10 仍有反例。 |
| RL-01/RL-06 的金额与共享消费者 | SQD flags、原子费用、USD20 和单位价格 → 共享 row formatter、独立 Swap 路线与 Chart | **部分保护。** 生产只读样本有 8 MarketIncrease、4 MarketDecrease、4 ADL、4 Liquidation，20 笔关联均有签名且时间为整秒。测试核对保证金调整、Swap 行、ADL 与普通减仓分开、执行价、基本 RPNL、费用方向和精度。SQD 官方 main `ff570e17` 的 volume processor 将 `pnlPnl` 与 impact 分开，扣除正值 `priceImpactDiff`，与本期共享显示的口径一致。样本没有保证金调整或非零 `priceImpactDiff`，完整结算与清算返还未链上逐笔对账，跨交易/历史 Swap 和旧市场继续按 R05/R09/R15。 [SQD 口径](https://github.com/gmsol-labs/gmtrade-sqd/blob/ff570e17/squids/core/src/utils/volume/volume-processor.ts#L71) |
| RL-05/RL-07 的交付范围与 EVM 保护 | Solana 路由、桌面与移动 Positions → 个人 Trades，EVM formatter、CSV 和 Share 仍使用既有路由与数据 | **部分保护。** 真实路由定向用例、共享 formatter 与分页用例通过，Solana 入口动态加载，EVM 导出配置及既有 order 价策略仍由各自的消费者调用。历史记录提供当前 head 的桌面 ADL 与单仓浏览器对照。本轮未操作 Chrome，活仓、移动端、跨断点/切网、EVM Share/导出可点击路径和 flag off 仍待端到端实测。 |

验证执行于干净的交付 checkout `f22d1ae16e`。正式定向 10 文件、109 项通过，含日期、分页、共享历史行、生命周期、SQD 适配、图表缓存及路由。另有 8 项独立临时探针，覆盖首批刷新、签名失败/补齐/普通对象对照、组合筛选与静默遗漏、活仓 revision 和坏图表行。签名补齐探针初版以链接应出现为预期，实际失败，随后追加请求次数及普通对象对照，确认失败发生于成功请求后的缓存比较。探针均已清理。生产样本使用公开只读 SQD，覆盖 ADL、清算、订单类型、签名和同地址重开，另一次无 owner 的位置查询在 18 秒超时。未运行全量测试或合并树运行时测试。下一次就绪判断仍需关闭关键恢复和可见缺失项，补实际浏览器和历史结算关口，并复查当前版本的人工 review 及 Audit。业务树与远端 review 保持原状。

## 独立增量维护性复审（2026-12-17）

结论仍为 **需修改**。固定范围 `bd17867861..f22d1ae16e`，从 `e983b3759b` 起 19 个提交、40 个文件。GitHub head 为 `f22d1ae16e`，目标 `release` 为 `fad071b383`，PR 元数据 base SHA 仍为 `513030bf3b`。GitHub 合并提交 `44624729fe` 的两个父提交为当前 release 和 head，本地合并 tree 一致，审查路径在 head 和合并树源码一致。Divhead 的 `61627e1992` 仅用于查评审取舍。实时 TRD-89/TRD-397 继续确认本期只有个人已执行活动、筛选、分页和单仓导航。现有 R01–R33 的结论保留，本轮沿用原编号。 [PR #3468](https://github.com/gmx-io/gmx-interface/pull/3468) · [TRD-89](https://linear.app/gmx-io/issue/TRD-89) · [TRD-397](https://linear.app/gmx-io/issue/TRD-397)

| 原编号 | 实际消费者、最小替代及保护 |
| --- | --- |
| R30/R31 · 行为等价候选 | 唯一 Solana caller 是 Trades 的 SWR adapter 入口，每次请求固定 100，EVM Share 的 5 条走另一个分支。候选直接接收一个固定索引批次，删除 Solana adapter 的 `pageSize`、批内扫描、提前凑齐 UI 页的出口和 `deferSignatures`。UI 每页条数继续由共享分页决定。两源各最多 100，当任一源满批时，其末 ID 以下必已在合并前 100 之外，因此只取合并前 100，并用满源或溢出决定继续。保留严格降序、无进展防护、非匹配满批继续、独立 Swap 与仓位关联的失败隔离。仓位关联只读 kind，变量化既有 GraphQL；Swap 仍读取执行和 relation，签名与 parentId 同时服务路线归属。 [生产入口](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/domain/synthetics/tradeHistory/useTradeHistory.ts#L200) · [游标](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/domain/gmsol/tradeHistory/fetchGmsolTradeActions.ts#L274) |
| R30/R07 · 测试独占字段 | `41b89d8144` 为已按单仓查询的 Solana 行再写 EVM 形状的 `positionLifecycleId`。唯一正向读取是适配器测试断言。生产 Solana 行入口用 `positionKey + eventId`，选定后以已解析生命周期决定筛选和隐藏导航，EVM settlement/Share 与 CSV 都不消费 Solana 行。删除此赋值，保留查询的 position/opening/end 约束与 EVM 行字段。原型差分只从旧输出去除此无消费者字段。 [赋值](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/domain/gmsol/tradeHistory/fetchGmsolTradeActions.ts#L355) · [按钮](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/components/TradeHistory/TradeHistoryRow/TradeHistoryRow.tsx#L461) |
| R21 · 可并入适配器候选 | 复用 `GMSOL_ORDER_TYPES` 的五种基础类型，历史局部扩充 ADL、Liquidation、StopIncrease，保留运行时 own-property guard。已有共同消费者为订单状态标题、交易步骤及历史分类。候选在已知类别以及未知字符串和 `toString` 对照中保持现行为。保持相同 IDL 之外的 UI 类型映射语义，勿把历史特有类型放进支持下单的集合。 [已有映射](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/domain/gmsol/transactions/orderKinds.ts#L6) |
| R32/R19/R10 · 状态和请求所有权 | 页码由 `usePagination` 一个有效值同时驱动切片、按钮和预取。只有已加载结果收缩时写回选择。opt-in 原型通过未解析→恢复页 4、页 4 缩到页 2 后扩张仍在页 2、换 key 回页 1，以及旧默认和显式远端总数对照。域内请求仍保有完整 owner/network/date/market/action/lifecycle bounds。UI 重置身份可以来自域内已规范化参数，但需保留 UI 的首次选择、调试选项及市场元数据变化政策，不能直接以 SWR 序列化键替代。UI 继续决定何时接近页尾，历史域掌管一次只允许一个游标请求并提供受约束的继续/重试操作，避免外露 `pageIndex`、`loadedBatchCount` 和 setter 组合。完整 SWR 接线仍需验收。 [分页 Hook](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/components/Pagination/usePagination.ts#L29) · [组件状态](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/components/TradeHistory/TradeHistory.tsx#L183) |
| R27/R16 · 职责收口 | 已有 `useTradeHistory` 层适合持有历史查询 scope、生命周期解析后的查询资格和恢复。组件只持有用户选中意图、清除和页尾交互。将生命周期结果在域内表达为待解析、可读取或已失败，恢复动作由当前失败的读取方绑定。签名要等 UI 切出可见页，宜独立域读取并使用 R33 的普通对象响应，保留 R26 的独立恢复。避免返回整份 SWR 或把可见页签名提前耦合到游标加载。Action 选项只增补本地化和可见性，筛选字段类型归共享历史 domain。Chart 可直接复用已有 GraphQL envelope，删 positional 转发，保留 Rainer 的 widget 缓存和 Divhead 的活仓 revision 校验。 [组件取数](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/components/TradeHistory/TradeHistory.tsx#L122) · [Chart 转发](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/domain/gmsol/tradingview/createGmsolChartTradesFetcher.ts#L29) |
| R28 · 可直接清理 | 合并树里 `GMSOL_GT_DECIMALS` 无读取方，`TableSkeletonTheme` 只有本文件调用，`hideActions` 没有传入者，`Load more trades` 仅余 locale 与旧负向断言。保持七列骨架和前后翻页体验，删除废弃入口及翻译。反查后保留 EVM Share 的刷新配置、EVM 导出 Hook/格式和 `TRADE_ACTION_FIELDS` 公开常量，后者仍被 settlement 读取。Solana 下 CSV Hook 没有生成请求，Positions constants 已由 Multicall 的 null key 阻止 EVM RPC，拆 EVM 导出 UI 可列为可选，而非请求削减。 [骨架](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/components/Skeleton/TradesHistorySkeletonStructure.tsx#L5) · [Multicall gate](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/lib/multicall/useMulticall.ts#L50) |
| R18 · 保留共享 formatter | 优先让 execution 模式在 Price 产生处选真实成交价和 impact，避免组装后覆盖订单阈值提示。现行共享输出同时服务 EVM 多类委托及 Solana 成交流程。保持 EVM 真阈值、Solana 独立 Swap 成交率、ADL、基本 RPNL 和保证金净变化。SDK 的净保证金与历史 funding USD 有实际行消费者及不同单位语义，保留现有字段。局部价格重排待实施验证。 [仓位 formatter](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/components/TradeHistory/TradeHistoryRow/utils/position.ts#L800) |

| 历史经验 | 本轮触发 | 最终消费者 | 判断 |
| --- | --- | --- | --- |
| Kenny 的范围缩减及 Divhead 对重复映射的反馈 | CSV 撤回、Mint GT 移除、固定批次 | Trades、EVM Share 与 CSV | **等价候选有证据。** 清退测试独占模式，保留 EVM 实际调用；五类 kind 表共享，历史专用类别留在适配层。 [范围回帖](https://github.com/gmx-io/gmx-interface/pull/3468#issuecomment-7801309422) · [Divhead #3193](https://github.com/gmx-io/gmx-interface/pull/3193#pullrequestreview-5789044554) |
| Sulliven 的旧市场反馈 | 索引记录缺当前 MarketInfo | Trades 部分结果 | **保留契约。** 候选仍传 partial，R05/R06 的 UI 告知与历史覆盖待修；不按市场的交易资格推断旧成交不存在。 [旧市场讨论](https://github.com/gmx-io/gmx-interface/pull/3193#discussion_r4490450787) |
| Rainer 的区间缓存及 Divhead 的 revision 约束 | Chart 与 Trades 的近似查询 | 图表标记与个人单仓导航 | **保持各自责任。** 已有图表回归通过；历史点击可尝试 R07 的一请求候选，当前活仓 revision 与 chart range 不共用缓存。 [Rainer 缓存](https://github.com/gmx-io/gmx-interface/commit/bab746182f) · [Divhead revision](https://github.com/gmx-io/gmx-interface/commit/6e27ba02e1) |

**实施顺序。** 先做 R28 和 R30/R31/R21，删确定无消费者的模式并保持双源顺序、部分错误和关联身份。再将 R27 的签名和生命周期归属随 R26/R33、R07 的恢复修正在现有 domain 接缝落地。然后用 R32 的单页码来源复验 R08/R10/R25 的首批刷新、页面缩放、稀疏预算和失败游标。R18 可独立做。上线前定向覆盖旧 owner/过滤迟到、非空终页、满批但无匹配、双源混排及单支失败、签名晚到、重开与旧 revision，并验 EVM Share、CSV 和有委托价行。保留此前正确性复审与 Audit 结论。

验证在 `f22d1ae16e` checkout。适配器候选 431→385 行，保留用户能读到的记录、游标、错误与签名归属，省掉的是测试独占合同及冗余路径。56 组固定批次组合、独立 Swap 和 Position/Swap 混批正常及故障对照，现有 Chart、行 formatter 和 EVM history 同组共 80 项通过。页码原型与现有分页回归 9 项通过。探针首次发现 mock 错送生产请求未选择的签名字段，修正 mock 合同后差分通过。R27 的完整域接线、R18 的 formatter 重排、R07 的单请求仍属源码候选。本轮未运行浏览器、生产查询或全量测试，临时原型在验证后清理。

### 独立维护性补证（2026-12-17）

**需修改。** 本轮从 `e983b3759b` 开始，固定审查 `bd17867861..f22d1ae16e` 的 19 个签名提交、40 个文件。开始和结束的远端一致。GitHub head 为 `f22d1ae16e`，目标为 `release`，PR base 元数据为 `513030bf3b`，远端 release 实际为 `fad071b383`。GitHub 合并提交 `44624729fe` 的父提交是实际 release 和 head，本地复算得到同一 tree `aef1b0f43b2c00c436ce683e6f4f4fcc408775e3`。核心审查路径在合并树和指定 head 内容一致。Divhead 的 `61627e1992` 用于核对早期范围与取舍。实时 TRD-89、TRD-397 的描述、关系和讨论确认本期只交付已执行活动、筛选、分页和单仓历史，建单、改单、撤单、全部 Solana CSV 和历史 GT VIP 折扣延期，GT mint/rewards 排除。TRD-397 已保留相应实现提交的引用。以下更新归入原编号。 [PR #3468](https://github.com/gmx-io/gmx-interface/pull/3468) · [合并树](https://github.com/gmx-io/gmx-interface/commit/44624729fe) · [TRD-89](https://linear.app/gmx-io/issue/TRD-89) · [TRD-397](https://linear.app/gmx-io/issue/TRD-397)

| 原编号 | 本轮新增证据与最小替代 | 实施时应保留的行为 |
| --- | --- | --- |
| R10、R06、R08 | **请求可减，过滤后恢复仍需验收。** `421e73b914` 增加的 Action 只在仓位、Swap 各自完成关联后生效。由现有 Market/direction、单仓和 Action 的交集决定 `@include` 两个来源。用 SDK 的 `isSwapOrderType` 判断来源，保留归一化后的 Action 匹配做 ADL、保证金、方向和抵押币判断。互斥的单仓和 Swap Action 可直接结束。四项临时适配器对照中，普通减仓结果逐行相同，跳过 Swap 时总 HTTP 调用从 3 到 2，连同一次基查询里的 Swap 字段一并省去。旧版还会因无关 Swap 的缺关联或失败给普通减仓标 partial。反过来，只选 Swap 且 Swap 失败时，旧版用无关仓位把失败降成终页空的 partial。候选将这次相关来源的失败传给已有历史重试。混选时健康仓位与 partial 均保留。 [来源判定](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/domain/gmsol/tradeHistory/fetchGmsolTradeActions.ts#L267) · [失败与筛选顺序](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/domain/gmsol/tradeHistory/fetchGmsolTradeActions.ts#L366) | 在相同筛选下核对跨页记录、严格游标进展和耗尽，旧新实现的批次边界可以不同。复验只读 Swap、只读仓位、ADL、保证金、混选及目标来源失败后恢复。保留 R10 的稀疏批预算议题。Kenny 已确认默认后台预取和常规页码，后续如调整自动扫描预算，需同时明确什么时候继续，否则可以把可达旧历史停在禁用箭头后。先做来源裁剪再测剩余扫描成本。Chart 的 `marketToken_in` 证明位置实体具备字段过滤，直接用当前支持列表裁剪会改变 R05/R06 的未知市场覆盖判断，留作待验收候选。 |
| R07、R27 | **精确活仓快照解析成功后可停止例行轮询。** 生命周期 SWR 沿用全局刷新周期。活仓点击的 key 已固定 owner、position、tradeId、slot。resolver 每次重新读 latest，再确认该固定 revision。临时测试用真实 SWR 和 resolver 先解析 slot 90，再让索引推进至同一仓位 slot 91。当前策略继续查询并产生 error，SWR 同时保留已解析的 90；组件已有 data 时忽略此错误。成功后停止该 anchor 的定时轮询，结果同为 90，且仅执行初次 latest/bounds 两次 HTTP。这是 R07 首次解析已过期反例之外的请求开销。 [组件缓存](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/components/TradeHistory/TradeHistory.tsx#L122) · [解析器](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/domain/gmsol/tradeHistory/gmsolPositionLifecycle.ts#L40) | 只对已经验证成功的固定快照应用。已成交行的 anchor 可能属于尚未结束的生命周期，应按其边界是否已确认关闭决定更新策略。保留可见的首次错误与重试、重新点击新 revision、清除选择、换 owner 和迟到旧请求。Chart 的 `current` 模式消费实时 positions，保留 Rainer 的区间累积、Divhead 的 revision 校验和 R24 坏行隔离。 |
| R19、R27、R32 | **统一契约，完整接线待验收。** 组件当前把 `openingId` 重新写进 `positionLifecycleId`，但 Solana 请求只读三段 bounds，EVM 才消费生命周期 ID；Solana 分页 reset 真正需要的是选择范围。域内统一选择身份、有效 bounds 和当前失败恢复动作。组件保留选中意图、摘要/清除和近页尾判断；已有 `usePagination` 用同一有效页服务切片、控件和预取。保留独立可见页签名读取，并在 domain 内落实 R26/R33，避免随 cursor 等待签名。对 `ActionFilter` 的仓位和 Swap 类型筛选可共用规范化字段，EVM 继续生成自己的 GraphQL 条件。 [分页身份](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/components/TradeHistory/TradeHistory.tsx#L158) · [两类请求键](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/domain/synthetics/tradeHistory/useTradeHistory.ts#L157) | 验证切筛选立即回第一页，旧页迟到不入当前列表，暂时未解析保留有效选择，真正收缩后回退且扩张不跳回，继续与 Retry 只作用于当前范围。保持 EVM Share 的 5 条刷新、EVM CSV、全账号模式和其他共享分页消费者。 |
| R28、R30、R31、R21 | **先做等价删减。** 在合并树再次反查，`GMSOL_GT_DECIMALS` 无读取，`TableSkeletonTheme` 只在本文件使用，Trades skeleton 的 `hideActions` 无传入，`Load more trades` 仅余目录与测试的否定断言。适配器保留固定 100 索引批，合并取降序前 100，去掉同步 position 签名模式和测试独占的 Solana 行 `positionLifecycleId`。复用订单状态与交易步骤使用的五项基础 order kind，Solana 历史边界负责 StopIncrease、Liquidation、ADL 和未知值。 [适配器](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/domain/gmsol/tradeHistory/fetchGmsolTradeActions.ts#L217) · [订单映射](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/domain/gmsol/transactions/orderKinds.ts#L6) | 依据原 R30/R31 原型和证明，保护两源各自降序及固定上限、满批后稀疏续查、混合排序、游标拒绝无进展，以及位置与 Swap 关联的失败隔离。Swap 的 `parentId` 和签名仍参与路线归属。保留实用的 SDK `fundingFeeUsd`、`netCollateralDeltaAmount` 和 ADL 区分。 |
| R18 | **可选的接口精简。** 两个 formatter 的 `relativeTimestamp` 只有共享 Row 使用，始终传 `true`，其余调用为测试且沿用默认值。本轮新模式形成了必须传 `true` 才能选 execution 的位置参数。可以在重排价格分支时删这两个 formatter 的参数，直接保留 helper 的相对时间行为，第三参接价格模式。底层时间 helper 的调用范围独立。 [唯一生产调用](https://github.com/gmx-io/gmx-interface/blob/f22d1ae16e/src/components/TradeHistory/TradeHistoryRow/TradeHistoryRow.tsx#L354) | 同一行继续显示相同时间、执行价、实际影响及净额。EVM Limit/Stop/TWAP 保留委托价和原说明，Solana Limit Swap 保留真实成交兑换率。此接口建议为调用方静态核对，重排 formatter 后再做输出差分。 |

Kenny 对后台预取和撤回全量导出的决定约束 R10/R30。Divhead 在 #3193 对重复 mapper 的意见用于 R21 的五项基础映射，#3468 的 ADL 反例要求保留独立 Action。Sulliven 对下架市场仍有仓位的反馈约束市场查询裁剪，保留旧成交的缺失边界。Rainer 的 Chart 缓存调整约束读取重用，表格和图表可以共享同一协议解码和 GraphQL envelope，图表继续持有区间、并发和当前仓位快照。 [Kenny 的范围取舍](https://github.com/gmx-io/gmx-interface/pull/3468#issuecomment-7801309422) · [Divhead #3193](https://github.com/gmx-io/gmx-interface/pull/3193#pullrequestreview-5789044554) · [ADL 反馈](https://github.com/gmx-io/gmx-interface/pull/3468#discussion_r4926770196) · [Sulliven 的旧市场反馈](https://github.com/gmx-io/gmx-interface/pull/3193#discussion_r4490450787) · [Rainer 的缓存提交](https://github.com/gmx-io/gmx-interface/commit/bab746182f)

**实施顺序。** 先合做 R28 和 R30/R31/R21，缩减固定批适配器的生产合同。其次将 R10 来源裁剪与 R06/R08 的相关来源恢复放在一起验证。再在已有历史 domain 完成 R07/R27/R26/R33，并以 R32 的有效页接入 R25 首批刷新。最终定向检查持仓重开、旧 revision、失败和迟到关联、换钱包/切网、新成交入索引、长历史稀疏跨页、EVM CSV/Share 与 Solana flag off。R18 可独立处理。当前 review 就绪仍受 R25 的首批新鲜度、R06 的覆盖及错误可见性、R07 的活仓恢复影响。此前记录的 R29 Audit 归属维持。

指定 head 的 8 个正式测试文件共 93 项通过，另有 4 项来源裁剪和 2 项 SWR 生命周期轮询临时对照通过。首次轮询探针使用了当前 Testing Library 版本未提供的 `renderHook`，改用实际组件 `render` 后重跑通过。临时文件已清理。没有本轮浏览器、真实 SQD 原型请求或全量回归结果。业务代码和 PR/Linear 讨论均仅做读取。

## 增量问题实施决策

评估对象为 `bd17867861..f22d1ae16e` 的 19 个提交及它们引入或留下的行为。已在范围起点存在的问题保留证据与归因。本轮以防止错看成交、降低恢复请求或删冗余为实施依据。下面的成本是相对工程量。

| ID | 真伪与用户影响 | 决策、成本和风险收益 | 搁置代价或验证重点 |
| --- | --- | --- | --- |
| R01 | 旧版确有 Mint GT 范围冲突，增量已撤入口与查询。 | 已关闭。R28 清理失去消费者的常量和组件形参。成本低，风险低。 | 无用户缺口。 |
| R02 | 旧版 RPNL 将 impact 混入基础 PnL，增量已独立传递。 | 保留已交付修复。重复改动风险是经济含义回退。 | 基础 PnL 和 capped impact 已有对照。 |
| R03 | 旧版资金费支出方向错误，增量按符号及币种处理。 | 保留已交付修复。重新映射须重新验证资金费契约。 | 语义证据见本表原编号。 |
| R04 | 旧版漏等 size 的真实保证金调整，增量已覆盖。 | 保留已交付修复。保证金条件改动会影响 Action。 | 已有存取和净变动用例。 |
| R05 | 真实旧市场可能缺元数据并漏行。 | 本轮通过 R06 告知缺失。完整历史身份需要 SQD 与老市场元数据契约，成本高。 | 旧市场成交仍可能不可见，不能依靠放开交易市场名单修复。 |
| R06 | 部分历史可和健康行一起返回，原 UI 不提示。 | 显示部分不可用与 Retry，按部分页恢复。成本低至中，收益是避免把部分历史误当完整。 | 缺数据时保留健康行。永久缺市场等条件仍要求数据侧修复。 |
| R07 | 活仓点击的快照可在请求前被索引推进，原 Retry 始终比较最新 revision。 | 用 position、tradeId、slot 精确找当时事件。固定快照停止周期轮询。成本低至中，与钱包及仓位身份校验兼容。 | 继续保留历史成交入口的两步查询。单请求优化须证明同生命周期边界收益。 |
| R08 | 后页报错可见，原 Retry 会重拉全部健康页。 | 只重读缺缓存、部分页或失败的刷新入口。成本中，收益随已查页数增加。 | 既有失败后恢复用例同时断言健康首批只读一次。 |
| R09 | 跨交易执行和关单时可能漏 Swap，当前未量化真实发生频率。 | 搁置。需另找稳定事件关联和真实多跳样本，成本中至高。 | 部分成交仍可能无法解析，R06 显示已知缺失。 |
| R10 | 运行时可以串行查询稀疏旧历史，Action 过去会同时取无关来源。 | 实施来源裁剪及单次适配器固定一批。总量限额候选的空批续查未通过回归，撤回该交互改动。成本中，收益是少发无关来源请求。 | 很稀疏的筛选仍可能走多个批次。上线测量与可靠继续行为是总量治理的前提。 |
| R11 | 钱包恢复时的假空态存在于旧版，增量已处理。 | 无进一步修复。避免引入新的钱包身份判断。 | 迟到的旧 owner 回归保留。 |
| R12 | ADL 已纳入，订单创建、修改、取消、冻结等属于未执行活动。 | 订单活动归 TRD-397。当前保留执行类 Action。 | 当前交付只覆盖已执行活动。 |
| R13 | Solana 导出已按确认的范围撤回。 | 归 TRD-397。复用记录已保留。 | 当前用户无法导出 Solana Trades，符合范围取舍。 |
| R14 | 当前无独立历史 VIP 折扣数据源。 | 归 TRD-397。核对当时已结算口径需要索引契约，成本较高。 | 本期无法逐笔核对 VIP 折扣。 |
| R15 | 清算返还详情缺独立结算证据，旧 EVM 估算已屏蔽。 | 搁置。正确实现需协议输出额、资产和可能的 secondary output 对账。 | 用户少一项清算详情，但当前不展示未经验证的返还金额。 |
| R16 | 重复 GraphQL envelope 已收敛。 | 保留现有边界。Chart 小转发清理收益低，可随相关图表改动处理。 | 原错误和超时契约继续保护。 |
| R17 | 刷新、错误恢复、坏价格与旧 anchor 有覆盖缺口。 | 在现有相关测试补能识别回归的断言。目录迁移推迟，避免增加审查噪音。 | 浏览器及大规模负载覆盖见验收边界。 |
| R18 | 共享 formatter 仍有先计算后覆盖的价格分支，当前显示正确。 | 搁置。影响多类 EVM 委托及 Solana 执行值，需要输出矩阵，重排收益小。 | 维护冗余保留，行为风险已由现有测试约束。 |
| R19 | 请求身份与页类型原有漂移风险，增量已收敛为具名键。 | 保留已交付修复。 | owner、日期、来源和生命周期仍决定缓存范围。 |
| R20 | 账户归属原先分散，增量从交易页面明确传入。 | 保留已交付修复。 | 共享 EVM Share 入口继续用自身身份。 |
| R21 | 交付线与现有订单域确有五项映射重复，开发线缺该模块。 | 暂缓。为少数相同枚举值迁移上游业务模块或制造两条开发差异，成本大于收益。 | 等原开发基础吸收同一 owner 后可做局部复用。 |
| R22 | 旧标签混淆用户入金和保证金净变动，增量已澄清。 | 保留已交付修复。 | 保留费用扣减及净变动用例。 |
| R23 | 旧 Swap 表头漏 impact 范围，增量已复用共享表头。 | 保留已交付修复。 | 无需独立表头。 |
| R24 | 负执行价可使图表整批失败，坏行还能进入区间缓存。 | 在写缓存处只保存合法正整数价格，坏行仍推进索引最新 ID。成本低，避免污染健康标记及反复查询同一坏行。 | 覆盖同批健康行和异常价格。 |
| R25 | 缓存首批被重复使用，同钱包新成交可能持续不可见。 | 前台在线定向刷新首批，保持续页时不重拉健康首批。成本中。 | 首批游标改变时需要沿新游标补页。大量历史页加载后的真实请求性能尚未压测。 |
| R26 | 可见页签名请求失败后链接可能一直缺，尤其后台关联晚到。 | 签名独立按 SWR 配置恢复，限制自动错误重试次数。成本低。 | 签名缺失期间成交行可读。 |
| R27 | 组件兼有签名和生命周期取数职责，Action 判断存在重复语言。 | 暂缓整体搬迁。当前提取会引入多段状态转译，直接用户收益小。 | 保留当前职责位置和可见页策略，未来按用例减少实际状态后再移。 |
| R28 | 确认常量、公开骨架入口、参数和旧文案没有消费者。 | 清理。成本低，与现有骨架列数兼容。 | 无用户行为依赖。 |
| R29 | Vite Audit 失败来自 release 的既有依赖。 | 交还上游依赖维护，TRD-89 无依赖修改。 | CI 仍以实际执行结果为准。 |
| R30 | 运行时无人使用同步 position 签名或批内多次扫描。 | 删除不可达模式，保留可见页签名和 Swap 关联，订单读改为 GraphQL variables。成本中，适配器缩减。 | 验证 Swap 路线、签名和部分失败隔离。 |
| R31 | 满批边界重算与固定合并前 100 等价。 | 删除重复边界。成本低，保留严格游标推进和终页条件。 | 两来源各自 ID 降序且限制 100 是前提。 |
| R32 | 现有共享 hook 与 Trades 重复理解有效页码，当前结果一致。 | 暂缓。引入共享分页模式须复验其他消费者、首次解析与收缩行为。 | 维护成本较小。避免为修正确性而一并改变状态架构。 |
| R33 | SWR 对 Map 内容比较不足，签名迟到后链接可能不更新。 | 使用普通对象响应，按可见成交 ID 读取。成本低，不阻塞分页。 | 后到关联应触发相同页面重渲染。 |

交付验证基于签名提交 [a04c17f3db](https://github.com/gmx-io/gmx-interface/commit/a04c17f3db)。交付目录 10 个定向测试文件、111 项通过，覆盖分页和重试、成交映射、仓位历史、图表、共享行与 EVM Trades/Claims 导出。应用类型、变更文件 lint、Lingui 编译和 diff 检查通过。生产 SQD 只读查询确认订单关联接受变量，旧活仓事件 `000478791192-2CARZ-000436-000004-000006` 在同仓位最新事件变为 `000481538429-4SRrD-000254-000004-000006` 后仍可按点击快照准确查询。全量 CI、Kenny Chrome 交互与生产稀疏账户负载未在本轮执行。

2026-12-17 后续决定：按 Kenny 要求，Solana Trades 移除部分历史提示、加载错误提示和手动 Retry，使用 EVM 的普通空态文案。已有成交继续展示，活仓索引查询失败时允许有限的后台重试。见 [#3468 交付提交](https://github.com/gmx-io/gmx-interface/commit/4717e758b6)。

## 七提交增量深度自审（2026-12-21）

**结论：需修改（NEEDS CHANGES），主要是 R06 的不完整历史恢复；不是新增七个问题。** 固定范围为 `f22d1ae16ef654ffa40e5661aaa693c4e5be866c..4a0f2e75495aa6fb6232d0386b4a9c5503bac3a3` 的七个 first-parent 提交，六个业务/测试提交和一次 release 合并。按用户请求使用 `gmx-pr-self-review`，结合当前 frontend 0.3.0 的 review、architecture、Solana、tests 和 ownership 规范。业务只读，未改 PR/Linear、发评论或请求 reviewer。此结论替代只读状态查询时“无新确认代码缺陷”的判断；R06 的反例是本轮深入验证得到的新增证据。

### 版本、需求和归因

开始/结束 GitHub HEAD 均为 `4a0f2e7549`，七个提交本地 GPG 均为 G；实际运行的 HEAD CI 全成功，重复触发的 skipped 不算失败。PR 可合并但仍 Changes requested。GitHub 元数据的 baseRefOid 仍为 `03f8cd0d41`，本轮远端真实 release 为 `22acee27b2`，不可混用。抓取到的 GitHub merge ref `4e51fb9a35` 的 release 父节点仅为 `6109d598f4`；另对真实 release 执行只读 `merge-tree --write-tree`，得到无冲突 tree `45715a05a48a75bc13a515873894be6e388f5a2a`。该 tree 的 Trades、分页、历史域、图表读取与 SWR 配置和受测 HEAD 一致；SyntheticsPage 增加其他网络提示与 TP/SL 回调，不改变历史入口传参。未把整个 release 上游历史记为 Kenny 未审业务。

实时 TRD-89 为 Kenny / In Review：本期执行记录、日期/市场/方向/Action、分页和单仓历史；建单/改单/撤单、全部 Solana CSV、历史 VIP 归 TRD-397；禁止 Mint GT。Linear 仍写“隐藏首尾按钮”，但 Kenny 12 月 21 日明确要求恢复首尾按钮并已本地验收，最新用户决定优先，见 R34。Divhead 12 月 15 日 review 对范围/ADL/Mint GT 的反馈及 Kenny 的拆分回复沿用；未发现后续新的人类 GitHub review。12 月 18 日群中要求加载失败不能伪装成 No trades yet 的证据沿用 TRD-89 群讨论记录，本轮未重新浏览 Telegram，不声明覆盖之后的新群消息。

| 提交 | 本轮审查与结果 |
| --- | --- |
| `a04c17f3db` | 首批刷新、部分页 retry、快照精确查询、签名普通对象、坏图表行隔离、固定单批删减。大部分原问题已保护；部分页 retry 未进入正常后台刷新，见 R06。 |
| `4717e758b6` | 按用户决定移除提示。区分授权的 UX 取舍与非预期恢复缺口；R06/R08/R17 沿旧编号接续。 |
| `dae8c20ffa` | 首次请求抛错的空态和 Retry 已修复；没有覆盖成功返回但 `isPartial` 的空页。 |
| `185b55706d` | Envio 客户端、链过滤、排序、结算接口和翻译合并。相关调用方、EVM 定向用例及当前合并 tree 无新反例。 |
| `72451b8b4c` | 主查询之前的生命周期失败正确进入独立 Retry，沿 owner/position/revision 恢复。 |
| `6d18fc81de` | 测试时间戳使用 bigint，与真实入口类型一致；不是额外业务行为。 |
| `4a0f2e7549` | 首尾复用共享组件、四页提前量、单批串行及保持选择。现有和补充游标测试通过；稀疏扫描总量仍沿 R10 已知取舍。 |

### 当前问题表（去重）

| ID / 类别 | 当前问题、触发与影响 | 证据、归因与最小处理 |
| --- | --- | --- |
| **R06 · 已关闭：按 EVM 基准接受已知限制** | **后续部分页在来源恢复后仍持续漏行。** 某一后续批次保留健康行，同时因缺订单关联或一支 enrichment 失败返回 `isPartial: true`。它有缓存、没有抛错，正常轮询只刷新首批；若首批游标没变，该部分页一直复用。用户不能从正常列表发现缺失，也无法调用域层已有 retry。 | [刷新谓词](https://github.com/gmx-io/gmx-interface/blob/4a0f2e7549/src/domain/synthetics/tradeHistory/useTradeHistory.ts#L222) 只重读 `!page`/head；[手动 retry](https://github.com/gmx-io/gmx-interface/blob/4a0f2e7549/src/domain/synthetics/tradeHistory/useTradeHistory.ts#L261) 才包含 `page.isPartial`。真实 Hook + SWR 探针先返回 `a,b` 和部分页 `c`，恢复来源后经历多个 25ms 测试周期，首批确已重复读、后页仍只读一次，最终仍 `a,b,c`。直接调用现有 retry 后立刻成为 `a,b,c,d` 且 partial 清除。这是 R06 既有数据缺失的恢复证据，不复用 R25 首批停更标题。最小处理：在现有周期恢复中定向重读可恢复部分页，或提供与既有 UX 决定兼容的明确恢复入口；保留健康页和单批请求控制，不要求重拉全部历史。永久缺元数据应与可恢复失败区分，避免无界重试放大。 |
| **R06 · 已关闭：按 EVM 基准接受空态限制** | **终页全部不可表示时仍显示“没有交易”。** adapter 成功返回 `{ tradeActions: [], isPartial: true }`，`hasMorePages=false`；当前组件只看 thrown error，忽略 partial，显示 No trades yet / 筛选无匹配。已有旧事件并不等于已证实没有成交。 | adapter 的[缺 kind / 元数据分支](https://github.com/gmx-io/gmx-interface/blob/4a0f2e7549/src/domain/gmsol/tradeHistory/fetchGmsolTradeActions.ts#L324) 与正式用例证明此返回可达；真实 TradeHistory/SWR 临时探针在“不可显示不等于零”断言失败。`dae8c20ffa` 只修了抛异常，未覆盖此分支。`4717e758b6` 是当时明确的简化决定，因此必须同时呈现该背景；这仍和后续“失败不得伪装空态”的要求存在空隙。最小处理：仅对无健康行且已知 partial 的终态使用不可用状态/适当恢复，不必恢复所有已移除的部分提示。 |
| **R08 · 中 UX / 当前授权取舍，不作为新阻断** | 有行时后续请求失败仍没有可见错误或手动 retry；预取因 `error` 暂停。 | 真实组件探针确认已加载行保留、没有 Retry。域层简化 harness 有 Retry 不代表产品有。该行为早已是 R08，且移除提示有用户授权；默认 SWR 仍可自动重试、重连/换 key 也可恢复，因此不声称永久卡死。是否重新提供反馈由用户决定。与 R06 的“成功返回 partial 导致根本不进入错误重试”严格区分。 |
| **R17 · 中证据缺口，低规范问题** | 分页 spec 的 `PaginatedHistory` 自己渲染 `history.error && <button>Retry</button>`，因此“后页失败点 Retry 恢复”只验证域层，不验证真实 UI；新 `TradeHistory.loadError.spec.tsx` 只测首批抛错和生命周期，不测有行后页错误/无行 partial。另外这份新增文件仍在组件根目录，不符合新测试入 `__tests__/` 的现行规则。 | [测试独立入口](https://github.com/gmx-io/gmx-interface/blob/4a0f2e7549/src/domain/synthetics/tradeHistory/useTradeHistoryPagination.spec.tsx#L58) 与[它验证的 Retry](https://github.com/gmx-io/gmx-interface/blob/4a0f2e7549/src/domain/synthetics/tradeHistory/useTradeHistoryPagination.spec.tsx#L134)。不要删除有效 hook/分页覆盖；在真实组件用一个有区分力的回归保护最终决定的行为，并将本轮新增 spec 放所属 `__tests__/`、修相对 mock 路径。已存在测试的位置问题沿本编号，不新列一个“风格 bug”。 |
| **R34 · 已关闭（2026-12-21）** | 自审时 Linear 的 Solana Exceptions 仍要求隐藏首尾按钮，落后于 Kenny 最新决定。按 Kenny 后续明确授权，已更新需求分页段落，与现有代码和 PR 正文对齐。 | [TRD-89](https://linear.app/gmx-io/issue/TRD-89/support-solana-trades-in-gmx) 已明确 First/Previous/页码/Next/Last、尾页仅到已加载边界、游标继续读取、剩余四页时后台预取及保持当前页。修改后回读确认仅分页段落变化，其他正文不变，更新时间 `2026-12-21T12:41:59.726Z`。未改业务代码或扩大验收结论。 |

### 经验应用与最终消费者账本

| 经验 / 规范 | 当前触发路径 | 最终消费者 / 效果 | 证据与结论 |
| --- | --- | --- | --- |
| RL-02/RL-04：请求成功不等于完整、恢复需到最终消费者 | SQD 两类 enrichment → `isPartial` → 页缓存 → 定向刷新 / UI | 记录覆盖、空态与继续翻页 | **需修改 R06**：来源已恢复、旧页仍缺行；手调 retry 恢复是反证控制组。 |
| RL-04/R25：新事实后旧结果迟到、缓存必须一致 | 新成交进入首批 → 新 cursor → 后页 key → 合并行 | 第一页和旧页无丢重、页尾资格 | **已保护**：真实 Hook/SWR 从 `a,b,c,d` 更新为 `new,a,b,c`，再续页得到 `new,a,b,c,d`，无重复；正式旧 owner/日期/手动页选择迟到用例通过。 |
| R07 / TRD-89 错误入口复盘：主请求前置失败单独恢复 | 固定 owner/position/tradeId/slot → lifecycle → 历史 key | 单仓列表和清除操作 | **已保护已测部分**：正式 Retry 用例保持原身份，精确查询不再因最新 revision 推进失效；额外真实组件探针在未完成时清除筛选，再释放旧 response，仍显示全账户行，旧 bounds 未进入请求。活仓浏览器仍未闭合。 |
| R26/R33：SWR 比较值要到实际链接消费者 | 可见 ID → 签名独立 SWR → 普通对象 → row 的 transactionHash | Solscan 链接数据 | **已保护**：真实组件先收到空关系，随后同 key 补齐，row 获得新签名。生产 row 用该 prop 构造链接的代码已核对；探针用轻量 row 截取 prop，不把它称作真实浏览器点击。 |
| R30/R31 / Divhead #3193 品味：删除无人使用路径但保护契约 | 固定100来源合并、Action 来源裁剪、异步签名 | 排序、游标严格前进、独立失败隔离 | **已保护已测部分**：正式 mapper/ADL/过滤/小页边界用例通过，单一生产 fetcher 不再提供废弃同步签名模式；保留 base58 大小写和未知数据处理。R10 稀疏全链扫描仍是已知取舍。 |
| R24 / Rainer 图表累积 / Divhead revision guard | 坏 price → 缓存写入过滤；ID 仍推进 | 健康图表标记和后续增量读取 | **已保护已测部分**：负值/非法 price 与健康行、旧 revision 和区间扩展正式回归通过。没有把 Trades 固定点击快照策略推广到实时 Chart。 |
| RL-01/RL-05：共享/EVM 最终消费不能被新网络破坏 | Envio 链过滤/排序 → EVM lifecycle/settlement；Solana 分支门控 | EVM 行/导出/Share，Solana 网络隔离 | **部分保护**：相关 EVM 用例与 formatter/export 回归通过；Share 在 Solana 传 undefined account、EVM 5条/1s 的参数未改；新重试按钮只在 Solana 分支。App SWR 按 networkId 重挂载。未做本轮真实跨网/移动/flag-off 浏览器验收。 |

### 验证边界、候选反证与交接

当前 HEAD 执行正式定向 **12 个文件、147 项通过**：历史 mapper、生命周期、图表、分页、错误空态、EVM 查询/结算、首单、EVM lifecycle hook、行 formatter/settlement 和 Trades export。新增临时探针共六个：四个保护/诊断对照通过，两个真实 UI 的预期断言按 R06/R08 失败；“后页 partial 来源恢复仍漏行”首先在应恢复的断言失败，再以同一真实 Hook 手调 retry 的控制组证明来源和转换已经能返回完整数据。早期另一个候选只说明本地 timer 未读取自定义 SWR interval，而生产全局与本地 fallback 都为5秒、没有确认的受影响消费者，因此不升级为产品 finding。临时 UI 行 stub 扩展显示签名后曾使旧文本断言失配，修正选择器后重新得到原来的缺 Retry 断言失败；不把该探针错误归因于业务。

本轮没有跑全量测试、构建或重新做真实钱包浏览器验收；现有 HEAD CI 和先前本地首尾/2025记录验收只作为已有证据。合并 tree 中受测模块与 HEAD 相同，但没有运行整站合并后浏览器，因此不称完整集成验收。尚未验证：最新远端预览/活仓入口与故障恢复、移动断点/跨网/flag off、大规模稀疏筛选负载、所有历史市场与清算/跨交易 Swap 对账。旧 R05/R09/R15 保留数据限制，不重复报“新缺陷”；R18/R21/R27/R32 仍是先前低收益维护项，不要求为本轮重构。

Ownership 按 HEAD、90天和本轮相关路径运行：共享 Trades 的 Qwinn（8/39近期、85/156全历史）及 Tim（4/39近期），历史 hook 的 Qwinn（7/21近期）、Divhead（25/135全历史）是合适的上下文联系人；Solana历史由 Kenny 实施、Divhead已有审查经验。CODEOWNERS 为 `@gmx-io/gmx-interface-devs`。本轮 ownership 工具原命令受本机 Node22 的 TS/ESM入口限制，使用内容相同的临时 `.mts` 入口运行；未修改安装包，未发送联系。没有以作者统计替代已完成独立 review，建议当前 Linear 继续 **In Review**；先处理 R06，并把 R17/R34 的证据与决定对齐，再请求 Divhead/共享 Trades 维护者复审。

### R06 的 EVM 对照（2026-12-21）

按 Kenny 追问核对同一 HEAD，EVM 没有可直接照搬的 `isPartial` 页恢复。EVM `fetchRawTradeActions` 一次读取 Envio 的 `tradeActions`（及首批 totalCount），核心字段已在同一索引实体；SWR 缓存原始页。`processRawTradeActions` 在 memo 中结合当前 markets/tokens 转换，依赖包含两者，所以当前元数据缺失过滤掉的记录仍留在原始页，元数据更新能再次转换。源码为 `useTradeHistory.ts:208,238`、`processTradeActions.ts:35`、SDK `utils/tradeHistory/utils.ts:24,96`。这不等于后端漏行或历史字段缺失一定自动修复。

EVM 继承全局5秒刷新和 SWR 错误重试，`revalidateFirstPage: true`。当前安装 SWR 的 infinite 实现通常重读首批、缺缓存页或明确要求重验的页，健康后页复用；不能说每5秒重拉全部历史。网络/GraphQL 请求拒绝会进入 SWR error，旧成功数据保留，缺缓存的失败页可在重试时重取。EVM 没有部分覆盖标记与手动 Retry 接口，当前共享表格的错误提示还限定 `isSolana`，不能以 EVM UI 证明其已完整解决“不可用不能显示为空”的问题。

Solana 先查事件，再关联订单类型/Swap，将已转换且可能少行的结果写入页缓存。`isPartial` 是成功返回而非 error；正常刷新只查首批，旧页关联即使恢复也不进入自动错误重试。近期修正优先复用现有页缓存、partial 标记和定向恢复逻辑，保持健康页及当前选择；不用为贴近 EVM 改成全页重拉。若后续要复用 EVM 的原始页→动态转换架构，须独立处理 Solana 异步关联、游标与恢复边界，不作为本次最小修复前置。此轮为源码和安装库实现核对，未新增测试或业务修改。


### R06 最终处置：按 EVM 基准接受（2026-12-21）

**状态：已关闭。** Kenny 随后明确要求关闭 R06；本次两个子项均从当前待办移除，结案原因为接受与 EVM 基准一致的已知限制，并非代码修复。后续 review 不因相同证据重复开启；若有新的实际影响或用户重新要求，再说明差异后评估。

Kenny 后续明确标准：“如果 EVM 也有问题，那么我们不需要修复；EVM 有可以借鉴的可以借鉴。”据此调整本轮 R06 两个子项为**当前不要求修改，保留已知限制**，不再以此阻断 #3468。上面的“需修改”与最小方案保留为该决定前的自审历史，不代表当前实施要求。范围仅限本次讨论的部分历史恢复和对应空态，不扩大为其他 Solana 缺陷或未来全部任务的豁免。

依据是当前 EVM 也没有对已缓存旧页的后端缺记录/缺字段保证自动补齐，缺元数据会过滤行，且没有统一 partial 空态机制。这个判断来自源码及已安装 SWR 的恢复契约，不是已用生产 EVM 钱包复现同等频率或影响。EVM 原始页缓存与元数据更新后重新投影有可借鉴价值，但它解决的是已有原始行的本地转换依赖，不自动补齐 Solana 后端异步关联；迁移该结构不是本次必要修改。Solana 对真正抛错的现有错误重试继续保留，不为此撤销已交付保护或增加新UI。R17 中此前以“应补 R06 修复”为前提的新增回归要求相应不再单独阻断；测试证据不能冒充真实 UI 与测试位置规范仍保留独立说明。未改业务或 Linear。

## 七提交维护性与架构品味复审（2026-12-21）

**结论：需小范围规范整理；没有证据支持整块重构。** 本轮按 Kenny 指令创建专项目标，继续使用 `gmx-pr-self-review`，重点为职责、重复、复用及等价简化。范围仍是 `f22d1ae16e..4a0f2e7549` 七个主线提交和它们实际依赖的消费者，风险 T2。不是重启全部历史正确性问题。开始时 HEAD `4a0f2e7549`、release `22acee27b2`，与上一轮相同；复用已经核实的合并 tree 和 ownership 证据。需求已改为首尾控件及四页提前预取。R06 已关闭、R34 已关闭；R08 授权 UX 取舍及 TRD-397 延期保持，不用“简化”之名改变产品范围。

本轮新增规范项 R35/R36；重复类型、单批 adapter、测试位置分别接续 R27/R30/R17，不重复立项。下面的“建议整理”与“可选简化”分别表达，不把节省几行升级为功能缺陷。

### 当前维护性问题表

| ID / 优先级 | 具体负担与依据 | 最小候选、实测与处置 |
| --- | --- | --- |
| **R35 · 低 · 新增明确规范项** | `a04c17f3db` 新增[首批刷新 timer](https://github.com/gmx-io/gmx-interface/blob/4a0f2e7549/src/domain/synthetics/tradeHistory/useTradeHistory.ts#L222)，使用 `setInterval`。当前 gmx-kits `code-guidelines.md` Timers 明确要求递归 `setTimeout`，复杂情况才用 `PauseableInterval`。现有 isValidating/cleanup 已有保护，未证明线上出现重叠请求，不能夸大成性能故障。 | **建议整理**：原 effect 内用递归 timeout，等待 mutate，再决定是否安排下一次；保留隐藏/离线检查、显式 refreshInterval=0、请求中清理和卸载标记。候选增加约7行，价值是明确调度生命周期和规范一致，不是减行。`usePolling` 的“成功即停止”语义不同；`PauseableInterval` 首次立即执行会改变初始时序，也引入本功能不需要的 pause/resume 状态，不为复用而强接。 |
| **R36 · 低 · 新增明确规范项** | [usePrefetchTradeHistory](https://github.com/gmx-io/gmx-interface/blob/4a0f2e7549/src/components/TradeHistory/usePrefetchTradeHistory.ts#L5) 已是4个位置参数，本轮又追加第五个 pagesAhead；currentPage/pageCount 同为数字。违反当前“3+参数用对象”的规范，并让调用方依赖整份 `TradeHistoryResult`，实际只读6个字段。属于继承后被本次扩大的接口负担，不是运行时 bug。 | **建议整理**：命名参数对象 `{ enabled, currentPage, pageCount, history, pagesAhead }`，history 类型用对应6字段的 Pick。直接修改已有 hook，保留所有 guard 和默认提前量，不增一层 adapter。临时候选的9项分页/预取用例通过。增加少量类型行，但调用更清楚、测试无需构造整份 SWR 返回值。 |
| **R27 · 低 · 原编号，可选局部简化** | [TradeHistory 的本地 ActionFilter](https://github.com/gmx-io/gmx-interface/blob/4a0f2e7549/src/components/TradeHistory/TradeHistory.tsx#L56) 与 [ActionFilter Props 的 value/onChange](https://github.com/gmx-io/gmx-interface/blob/4a0f2e7549/src/components/TradeHistory/filters/ActionFilter.tsx#L211) 重复声明同一组选中值字段三次。新增 ADL 已需要同步三处，下一次加筛选字段还会重复维护。 | **建议作为小清理**：在现有筛选组件模块导出一个 `ActionFilterValue`，value/onChange 和 TradeHistory state 用同一类型。不要把 query 层可选字段全部改成必填，也不要为此新建模块；选项 Item 的可选布尔值与标准化选中值有真实差异，保留。候选两文件总计净减12行；应用类型检查和3项实际 TradeHistory 错误/生命周期用例通过。没有新增运行时依赖。 |
| **R30 · 低 · 原编号，低收益可选简化** | [adapter 的 pageSize](https://github.com/gmx-io/gmx-interface/blob/4a0f2e7549/src/domain/gmsol/tradeHistory/fetchGmsolTradeActions.ts#L218) 及[提前返回分支](https://github.com/gmx-io/gmx-interface/blob/4a0f2e7549/src/domain/gmsol/tradeHistory/fetchGmsolTradeActions.ts#L350) 保留1–100的小页能力。现有唯一 Solana 生产调用固定100，UI的25条切片已有独立 owner；小 pageSize 只见测试。a04 已删除批内多次扫描，但尚保留这部分可变契约。 | **可选，不必为了5行现在改**：Solana adapter 始终返回一个固定索引批，删除本地 pageSize 参数及提前凑页分支；共享 hook 的 pageSize 仍服务 EVM，不全局删除。临时候选403→398行，303组合法生产参数对照完全相同；完整候选 adapter 用例通过。小页测试改成生产整批契约，是显式缩窄测试独占能力，不能声称所有旧1–100契约等价。 |
| **R17 · 低 · 原编号的独立规范部分** | 新 `TradeHistory.loadError.spec.tsx` 仍在模块根，不满足新建测试放所属 `__tests__/`。此前 R06 的新增功能回归要求已随用户取舍解除。简化 harness 的 Retry 仍只能证明 hook，不是产品入口。 | 小范围移动新文件并改相对 import/mock 路径即可；不搬所有历史测试、不补已关闭 R06 的功能、不删除有用的分页回归。名称/文案只准确声明验证层次，不以更多测试数为目标。此轮未实施移动。 |

### 保留、延期与否决的候选

| 候选 / 原编号 | 当前结论和实质理由 |
| --- | --- |
| 生命周期与签名全部移入新 hook（R27） | 暂不做。把同一段代码搬出，再返回 pending/error/retry/data 多个状态，没有减少状态所有者或转译。当前已用共享 SWR，签名必须以可见页为输入，不能为减少 import 让分页等待签名。只建议上表的重复选中类型收口。 |
| EVM / Solana 统一预取策略（R19/R27） | 暂不强合。EVM 用 offset/count，Solana 用 cursor、单批在途和不同提前量。把两段 effect 塞入通用策略需新 flag/回调，或者改变 EVM 现有触发行为。可以复用控件，但当前证据不足以证明合并取数策略更简单。 |
| 共享 usePagination 统一 clamp（R32） | 暂缓整体修改。确认 ReferralsDistributionsTab、AffiliatesStats、UserIncentiveDistribution 仍消费 `getCurrentData`，Claims/GmList 也用此 hook。不能为删本组件的 selectedPage 同步 effect 就删除已有公共返回值或改全局默认。已有 opt-in 方案仍需引入一种模式和复验收缩/恢复，收益不高于本轮风险。 |
| 复用 GMSOL_ORDER_TYPES 五项基础映射（R21） | 保留延期。交付线有该模块，原开发 head `b979c68abb` 仍没有；这项已知差异本轮未变化。为数个枚举值迁入上游交易模块或让两条线不同实现，不比保留局部映射更简洁。ADL/Liquidation/StopIncrease 必须仍留历史边界，不能把它们混入可下单集合。 |
| 重排 formatter / 去相对时间参数（R18） | 不扩大本轮范围。对应 formatter 没有在这七提交内变化，前轮已记录“先计算订单价再覆盖”的冗余。重排需覆盖 EVM Limit/Stop/TWAP 和 liquidation 输出，当前没有新增事实改变低收益判断；保留明确 execution 模式及历史金额语义。 |
| 删除 toSignedAppUsd / 合并价格 helper（R16/R28） | 否决机械内联。SDK `gmsolUsdToAppUsd` 会拒绝负数且检查 u128，上层先绝对值再恢复符号有真实合同；不能以直接乘10^10代替而绕过范围检查。两个单位相近不等于同一规则。 |
| 删除 own-property 和空/坏行 guard（R06/R30） | 不做。未知 order kind、可枚举继承属性和 nullable SQD 输入是真实外部边界；R06 已关闭不等于授权删除健康行隔离或校验。保留当前容错行为及返回语义。 |
| 把 GraphQL envelope 包成新 service / class（R16/R27） | 不做。已有 queryGmsolIndexer 统一 errors/data 检查；增加新 service 未减少职责。Chart 的小转发仍是原已知可选项，7提交仅触及坏行缓存，没必要扩大清理。 |

### 本轮经验账本与验证边界

| 经验/规范 | 当前触发路径 | 最终消费者 | 证据与结论 |
| --- | --- | --- | --- |
| Divhead #3193 / RL-01：删除无人使用机制，不机械加 abstraction | 可变小页、重复选中类型、领域查询 wrapper | adapter、UI state、过滤回调 | **部分可简化**：R27净减12行且保留类型约束；R30只在生产100条等价，不伪造支持全部旧输入。 |
| RL-04：生命周期清理必须随真正的运行责任 | 周期首批刷新、隐藏/离线、请求中、卸载 | SWR缓存及当前列表 | **规范需整理 R35**；候选保留 isValidating 清理和停止标记，旧/候选按相同状态检查，未把 setInterval 本身当成线上并发反例。 |
| RL-05 / R17：测试证明的层次要准确 | 调度候选、简化分页 harness、真实 TradeHistory | 页码/行、错误空态与重试 | **明确区分**：适配器差分和真实组件用例分开；没有用自制 Retry 证明产品可恢复 R06。 |
| R19 / 现行参数与类型规范 | 五位置参数、整份返回值类型耦合 | 唯一生产预取入口及测试 | **可局部收口 R36**：命名对象+Pick保留默认值和guard；不新增状态机，不改共享EVM行为。 |
| R07/R24/R33 历史保护 | 固定仓位身份、坏price隔离、签名普通对象 | lifecycle、Chart、Solscan字段 | **保留**：本轮不把这些具体规则当冗余删除；沿用前轮有效测试及源码证据。 |

临时候选只放在独立 `.scratch` 文件，生产文件、现有分支和 PR 没有修改。验证包含：适配器候选、303组差分和 timer 分页合计29项通过；命名参数预取候选另9项通过；筛选类型候选的真实组件3项通过；应用 `tsc -p tsconfig.json --noEmit --incremental` 通过。候选不是正式交付。原实现和递归 timeout 候选各2项调度生命周期用例通过，覆盖隐藏页恢复、稳定 pending 阶段不持续增加查询、卸载后不再调度。探针初版把初始化请求数硬定为2，在原实现和候选上同样失败；最终先等待初始化/React effect稳定，再观察 pending 期间的增量，不将该探针假设误报为生产缺陷，也不声称两者所有请求时序逐毫秒相同。全部本轮临时源文件和探针已清理；没有重跑全量测试、生产构建、浏览器或生产负载。

本轮只建议先整理 R35/R36 这两项明确规范及 R27 的小型重复类型；R17 文件位置可随同整理，R30为可选。建议 Linear 继续 In Review；已有人类 Changes requested 不因本轮技术建议自动解除。当前判断不代表所有可能维护性问题都不存在，也不承诺整站验收。


## 维护性五项实施与复验（2026-12-21）

Kenny 明确同意实施 R35/R36/R27/R30/R17 的既定方案。原开发线签名提交 `e8c5254269874dba5d657abacad4a73b4ed86d52`，精确 cherry-pick 为交付线签名提交 `1f981617c383491dec1d5f2bda2d0a260d55fcaf`，两者 patch-id `ea495f1f313d75b71308ea6713e039f9690f6e6f` 一致，GPG均G。只提交8个本任务文件，原开发两份既有dirty文档哈希一致、保留原样。

| ID | 本次实施及当前处置 |
| --- | --- |
| R35 | **本轮规范项已处理**。首批刷新改递归 timeout，等待 mutate，隐藏/离线仍周期检查，保留 isValidating门控、停止标记及卸载清理。没有恢复已关闭R06的partial补查或提示。 |
| R36 | **本轮规范项已处理**。预取使用命名对象，history只要求所读6字段，生产和测试调用均同步；提前量默认1、Solana4、游标单批guard不变。 |
| R27 | **本轮类型重复已处理**。现有ActionFilter模块导出ActionFilterValue，三个选中值声明共用，query的可选类型不改。原大范围职责抽取仍维持暂缓，不把整个历史编号标成全部完成。 |
| R30 | **本轮固定批次简化已处理**。Solana adapter删除pageSize及提前截断分支，固定一个索引批；测试改为100条完整批及末行cursor，市场/Action稀疏续查和坏行隔离保留。EVM pageSize保持原合同。 |
| R17 | **本轮新增测试位置已处理**。TradeHistory.loadError.spec.tsx移动至所属__tests__，相对导入/mock路径随之更新。未删除原分页域层重试测试，不以其自建Retry声明产品入口；其他真实浏览器验收边界仍独立保留。 |

复验：开发4文件在两个Vitest project执行共70项（35个用例），应用类型、8个改动源码/测试ESLint及Prettier、diff检查通过；实际delivery4文件35项、应用类型、同8文件ESLint/Prettier/diff通过。原开发线旧Subsquid和交付线Envio差异由cherry-pick正确保留。复用本轮审查已验证的303组固定批差分及旧/候选timer生命周期证据，输入与本次实现一致，不冒充本轮重新执行。

按gmx-pr-self-review检查最终delta：共享EVM取数/排序/导出未改；Solana异步关联、签名普通对象、固定仓位身份和页码保持不变；无新依赖、缓存owner或动态import。最新release `ff9533e26a`与交付HEAD合并tree `51ddbd4f52ccf81955785db0fce6b883b3f05ef4` 无冲突，本次改动模块与HEAD相同。该合并中旧CSV CoinLedger上游变化不属本任务，Solana导出仍延期。不将旧HEAD绿灯冒充新提交CI或预览验收。未跑全量、生产构建或新浏览器；QA #3469仍是`98c8fd430f`，本轮不自动同步。结论：本次五项修改可提交人工review，现有人工Changes requested及其他验收边界不因此自动解除。


## Release 同步冲突复审（2026-12-22）

本轮仅处理Divhead要求的release同步，未重开TRD-397范围或新增独立功能。最新release `278781bf06`，delivery merge `ab166c7bc6`，development merge `beccafee74`，签名及历史均保留。冲突来源是已合并[#3488/TRD-402](https://github.com/gmx-io/gmx-interface/pull/3488)的Action列保护；选择最终268px/1308px、自适应Size、min-w-0/ellipsis/shrink-0，同时保留#3468的Solana筛选和按网络异步签名链接。不是整份ours/theirs覆盖。R06的Divhead有行Retry、R32分页及生命周期等原保护均复核；没有新增同根finding。

经验账本：RL-07→检查正式PR最终决定而非旧Linear笔记→采用Tim批准的268px而非旧240px；RL-03→交易链接消费者→保留transactionHash可选和networkId，不将Solana mint/签名当EVM；RL-04/05→真实TradeHistory失败后有行→既有组件回归通过，Retry/页码/恢复保留；RL-01→共享布局owner→直接复用release SCSS/类名，无Solana专属布局分叉。development额外Envio测试mock对齐、locale合并及现场保护见[实施记录](issues/TRD-89.md#同步最新-release-与冲突解决2026-12-22)。

delivery14文件180项定向通过；development23文件289项报告含部分重复执行，不作为更多独立场景；lint/格式/翻译/diff通过。没有新增source架构问题；此结论是冲突delta与组合的本地就绪，不代替新CI、预览浏览器或最终人工批准。
