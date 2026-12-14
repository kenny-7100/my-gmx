# TRD-89 — Solana 个人 Trades 历史

## 首阶段实施：SQD 已执行仓位成交（2026-12-14）

在已有开发分支 `codex/trd-89-trades-history` 继续实施，保留原本地改动及 FESOL-56 文档现场。使用 Divhead 已确认的 GMTrade SQD，不等待 Envio。将协议查询与字段适配放在 `src/domain/gmsol/tradeHistory/`；共享 `useTradeHistory` 根据实际 networkId 动态加载该适配器，EVM 仍使用原 Subsquid 查询和原 chainId cache key。Trades 页面沿用 GMX 组件、日期/市场/方向筛选和分页；Solana 隐藏 GMTrade Trades 不提供的 action filter、CSV、PnL 分析和 position-lifecycle 入口，并显示当前历史仅覆盖已执行仓位成交的提示。

首阶段将 SQD `TradeEvent.flags` 解为方向、抵押侧和增减仓；关联 `OrderRemoved.kind` 得到真实的 market/limit/stop-loss/liquidation 类型，并由 `InstructionRelation.txHash` 补区块浏览器签名。USD、执行价、市场历史价、PnL、订单费、借贷费、资金费和清算费按 GMSOL/GMX 单位转换为共享 `TradeAction`。缺少订单 kind 时返回可见查询错误，缺少签名仍保留成交行但不显示区块浏览器入口。

本轮记录的行为取舍：GMTrade Trades 历史把 `pnlPnl` 和 `priceImpactValue` 相加显示为 RPNL，Solana 行沿用该显示口径并将 price impact 合入 `basePnlUsd`，避免共用 GMX 费用明细再次重复计入。其他费用字段沿共享 `TradeAction`/GMX 行组件计算与展示。GMTrade 历史按价格区间中点折算费用；共享 GMX 历史费用使用 `TradeAction` 中的 collateral min price。本首阶段选择复用 GMX min-price 费用口径，避免另建行组件或平行费用计算。GMTrade 历史列表不单列 VIP 折扣，SQD `TradeEvent` 也没有逐笔折扣金额，本轮不从当前 VIP 等级推算历史金额。用户可见的简短 RPNL/费用提示按网络说明上述口径差异。

首阶段不包含 swap 成交、仅调整保证金而仓位 Size 不变的活动、Auto Deleveraging、订单创建/改单/取消历史、逐仓生命周期筛选与导出。SQD IDL 明确旧版 `create_order` / `update_order` 不保证写入 `OrderUpdated`，完整订单创建/修改历史有索引覆盖缺口；不将缺失事件当作“没有活动”。市场 swap 与 ADL 没有映射到 GMX 现有共享订单语义，本轮也不冒充普通仓位成交。Tano 报告的 8 笔交易尚未逐笔拿到 owner/signature 并对账。该实现是可供人工验证的首阶段，不代表 TRD-89 完整 AC 通过。

本地验收服务从该开发 checkout 在 `http://localhost:3029/trade` 运行，服务健康及 Trade 路由 HTTP 200，Vite 成功转换动态适配模块和 Trade 页。定向适配及相邻 hook 测试为 34 项通过，修改文件 ESLint、Prettier、差异检查通过；未进行真实钱包逐笔对账或完整 Trades 交互浏览器验收。

## Tano 的上线反馈与前端根因（2026-12-14）

Tano 在 [#3337](https://github.com/gmx-io/gmx-interface/pull/3337) 手测报告 8 笔成交后个人 Trades 仍显示 “No trades yet”，列为上线前紧急项。[TRD-89](https://linear.app/gmx-io/issue/TRD-89) 已覆盖个人交易及订单历史、筛选/分页/导出和仓位生命周期，当前 Todo、未指派、无评论，未找到专属实现 PR。[TRD-101](https://linear.app/gmx-io/issue/TRD-101) 将其列入 Trading Cycle 3，同时要求保留个人历史访问。Tano 的优先级与现有计划的发布口径待团队对齐。

核对 #3337 head `21d7e59dd6`：桌面和移动均渲染共用 TradeHistory；Solana 在 `getSubsquidGraphClient` 返回 null，以免借用的 Arbitrum chainId 误查 EVM。没有 Solana 历史适配，`useTradeHistory` 的 SWR key 为 null，个人历史请求不发出，也无网络错误可以展示；可落入 “No trades yet” 空态。提交 `0bbea7967d` 引入该隔离。订单/仓位快照、keeper 回执和图表标记有各自入口，不会填充个人 Trades。当前 EVM 查询结果及解析依赖 `tradeActions` 结构，接入需适配 Solana 数据合同与不可用状态。

公开 Solana SQD 小样本在本次返回 `tradeEvents`、`orderUpdateds`、`orderRemoveds`，最近成交样本时间 `2026-12-14T03:32:52Z`。未按 Tano 的钱包核对 8 笔原单，未验全量覆盖。公开 Solana API 上 SDK 所用的 `GET /v1/trades?limit=1` 返回 404。[INF-155](https://linear.app/gmx-io/issue/INF-155) 提供候选 TradeEvent 数据源，范围和验收证据见 [INF-155 记录](INF-155.md)。最终数据源、事件与字段适配及发布安排仍待确认。本轮无业务改动。

2026-12-14，后端 Ethan CC 告知 Kenny，INF-155 是 SQD 到 Envio 迁移的第一阶段，完整迁移需要时间，期间继续使用所需的 SQD 数据。前端接入不应等待 Envio 全量迁移，也不能仅凭 #40 本地回填对账推定 Envio 生产端点已可用。完整证据见 [INF-155 记录](INF-155.md)。

## 实施条件复核（2026-12-14）

**可以开始实现 SQD 到共享 Trades history 的适配，但尚不能把全 AC 视为已具备验收证据。** 依据后端反馈，过渡期使用现有 SQD。主项目已配置公开 GraphQL 地址，并由 GMSOL chart trade fetcher 直接查询；本轮只读请求在 2026-12-14 04:42 UTC 返回近期 Solana `tradeEvents`，证明该入口当前可达，不代表历史完整性或每个钱包的数据均已对账。此前用户已允许新 GMX 前端按需求直接使用 GMTrade SQD，沿用该授权范围。

TRD-89 的范围高于单一成交事件。GMX 共用 `TradeHistory` 目前要求 Subsquid `TradeAction`，并由它承接账户/市场/方向/动作/日期/生命周期筛选、排序分页、CSV 导出及行内 PnL/费用展示。本地 `createGmsolChartTradesFetcher` 仅为图表消费部分 TradeEvent 字段，不能直接代替该 adapter。当前 SQD schema 有 `TradeEvent` 的 before/after 仓位、执行价、价格影响、PnL、费用及输出字段，也有 `OrderUpdated`、`OrderRemoved` 和 `Liquidate` 等实体/指令数据，可作为实现来源。字段单位、GMX 行项目口径、跨实体稳定合并分页、订单创建/修改/取消映射及同一 position account 多 lifecycle 分组仍需实现和独立核对。

具体未闭合条件：

- 当前 `TradeEvent` schema 包含费用分项，但没有显式 VIP discount 字段。schema 另有带时间戳的 `UserGtInfo.vip`，尚无证据证明它足以恢复每笔成交时适用的折扣及 GMX fee breakdown。实现前需确认协议公式及历史等级时间边界，或明确告知 Chloe 哪些行无法准确提供。
- 当前只重查到近期全局事件样本，尚未取得 Tano 8 笔交易对应的 owner/signatures 并完成逐笔对账；没有证明从初始化历史到持续跟头的覆盖、异常/缺字段状态与重复分页行为。
- 实时 TRD-89 为 Todo / Chloe，updatedAt `2026-12-08T09:23:10.304Z`；未见与 INF-155 的正式 Linear 关系。INF-155 为 In Review / Ethan CC。gmx-envio #40 当前仍 OPEN、非 Draft、四项所见 CI 成功，但它是迁移第一阶段，不能作为当前前端的部署依赖。

因此可先按已批准的 SQD 过渡来源实施数据读取、事件归一化、共享 UI 接线与确定性测试；全量验收前需完成历史金额字段与 VIP 折扣契约核对、真实用户事件对账、筛选/分页/CSV/position-lifecycle 组合验证，并对数据不可用/缺失显示明确状态。此判断不是要求等待 Envio 全量迁移，也不授权修改后端或 Linear。

## Cycle 3 候选复核（2026-12-08 17时）

角色：只读推荐调查。仍Refining/未分配/无cycle，未识别专属业务PR。最新release `d5a00deb048a319d2da2d095fda351dcbf14bb86` 的共享history仍由getSubsquidGraphClient查询tradeActions，而client在Solana选中时返回null；前端适配属于本单工作。公开SQD再次读到2条tradeEvents、1条orderRemoveds和1条orderUpdateds，无GraphQL errors，最新tradeEvent时间12月8日08:57:31Z；未验证完整覆盖或生命周期/费用语义。推荐Cycle 3高价值候选，先确认事件矩阵和历史Price/RPNL/fee/impact/VIP样本、跨来源稳定分页与独立position lifecycle，再承接共享UI。与方案更明确的114相比保留前置调查，不默认要求新增API。版本/比较/限制见[Cycle 3报告](../solana-cycle-3-candidates-2026-12-08.md)；未改Linear或业务。

## 团队后续 refining 全局复核（2026-12-01）

优先级上升。当前EVM共享useTradeHistory直接查Subsquid，按后续用户许可可研究Solana SQD适配，不应默认必须新增API。线上tradeEvents/orderRemoveds/orderUpdateds小样本查询成功；完整事件、历史折扣、RPNL/fee/impact及生命周期仍待矩阵和对账，不能称整单ready。 完整排序、版本和证据见[本轮报告](../solana-refining-priorities-2026-12-01.md)。角色为只读调研；未修改Linear、业务、配置或执行钱包操作。

2026-11-24，参与角色：只读 refining 调研，未认领实现。[Linear](https://linear.app/gmx-io/issue/TRD-89)。

已核对 release 共享 tradeActions 字段、旧站 tradeEvents/orderRemoveds 与最新 SQD schema。原始事件丰富但尚未证明有可供 GMX 全历史消费的完整接口。下一步事件覆盖/费用/PnL/折扣/lifecycle/分页矩阵和真实样例；DES-65 市场面板争议与个人历史区别处理，GT rewards 不进入 Trades。

完整固定版本、代码/PR/生产查询证据及排序理由见 [11 月 24 日 refining 调研](../solana-refining-priorities-2026-11-24.md)。本文未完成业务实现或验收；恢复时刷新受影响依赖。

## 全局实施候选复核（2026-11-27）

角色：只读就绪调查。仍 Refining / 未分配；核对正式API与release历史调用路径，未证明有Solana完整历史接口，快照不替代事件索引。 完整证据、优先顺序和验证边界见 [本轮报告](../solana-readiness-2026-11-27.md)。未开发、运行页面/交易或修改 Linear。
