# TRD-89 — Solana 个人 Trades 历史

## Tano 的上线反馈与前端根因（2026-12-14）

Tano 在 [#3337](https://github.com/gmx-io/gmx-interface/pull/3337) 手测报告 8 笔成交后个人 Trades 仍显示 “No trades yet”，列为上线前紧急项。[TRD-89](https://linear.app/gmx-io/issue/TRD-89) 已覆盖个人交易及订单历史、筛选/分页/导出和仓位生命周期，当前 Todo、未指派、无评论，未找到专属实现 PR。[TRD-101](https://linear.app/gmx-io/issue/TRD-101) 将其列入 Trading Cycle 3，同时要求保留个人历史访问。Tano 的优先级与现有计划的发布口径待团队对齐。

核对 #3337 head `21d7e59dd6`：桌面和移动均渲染共用 TradeHistory；Solana 在 `getSubsquidGraphClient` 返回 null，以免借用的 Arbitrum chainId 误查 EVM。没有 Solana 历史适配，`useTradeHistory` 的 SWR key 为 null，个人历史请求不发出，也无网络错误可以展示；可落入 “No trades yet” 空态。提交 `0bbea7967d` 引入该隔离。订单/仓位快照、keeper 回执和图表标记有各自入口，不会填充个人 Trades。当前 EVM 查询结果及解析依赖 `tradeActions` 结构，接入需适配 Solana 数据合同与不可用状态。

公开 Solana SQD 小样本在本次返回 `tradeEvents`、`orderUpdateds`、`orderRemoveds`，最近成交样本时间 `2026-12-14T03:32:52Z`。未按 Tano 的钱包核对 8 笔原单，未验全量覆盖。公开 Solana API 上 SDK 所用的 `GET /v1/trades?limit=1` 返回 404。[INF-155](https://linear.app/gmx-io/issue/INF-155) 提供候选 TradeEvent 数据源，范围和验收证据见 [INF-155 记录](INF-155.md)。最终数据源、事件与字段适配及发布安排仍待确认。本轮无业务改动。

2026-12-14，后端 Ethan CC 告知 Kenny，INF-155 是 SQD 到 Envio 迁移的第一阶段，完整迁移需要时间，期间继续使用所需的 SQD 数据。前端接入不应等待 Envio 全量迁移，也不能仅凭 #40 本地回填对账推定 Envio 生产端点已可用。完整证据见 [INF-155 记录](INF-155.md)。

## Cycle 3 候选复核（2026-12-08 17时）

角色：只读推荐调查。仍Refining/未分配/无cycle，未识别专属业务PR。最新release `d5a00deb048a319d2da2d095fda351dcbf14bb86` 的共享history仍由getSubsquidGraphClient查询tradeActions，而client在Solana选中时返回null；前端适配属于本单工作。公开SQD再次读到2条tradeEvents、1条orderRemoveds和1条orderUpdateds，无GraphQL errors，最新tradeEvent时间12月8日08:57:31Z；未验证完整覆盖或生命周期/费用语义。推荐Cycle 3高价值候选，先确认事件矩阵和历史Price/RPNL/fee/impact/VIP样本、跨来源稳定分页与独立position lifecycle，再承接共享UI。与方案更明确的114相比保留前置调查，不默认要求新增API。版本/比较/限制见[Cycle 3报告](../solana-cycle-3-candidates-2026-12-08.md)；未改Linear或业务。

## 团队后续 refining 全局复核（2026-12-01）

优先级上升。当前EVM共享useTradeHistory直接查Subsquid，按后续用户许可可研究Solana SQD适配，不应默认必须新增API。线上tradeEvents/orderRemoveds/orderUpdateds小样本查询成功；完整事件、历史折扣、RPNL/fee/impact及生命周期仍待矩阵和对账，不能称整单ready。 完整排序、版本和证据见[本轮报告](../solana-refining-priorities-2026-12-01.md)。角色为只读调研；未修改Linear、业务、配置或执行钱包操作。

2026-11-24，参与角色：只读 refining 调研，未认领实现。[Linear](https://linear.app/gmx-io/issue/TRD-89)。

已核对 release 共享 tradeActions 字段、旧站 tradeEvents/orderRemoveds 与最新 SQD schema。原始事件丰富但尚未证明有可供 GMX 全历史消费的完整接口。下一步事件覆盖/费用/PnL/折扣/lifecycle/分页矩阵和真实样例；DES-65 市场面板争议与个人历史区别处理，GT rewards 不进入 Trades。

完整固定版本、代码/PR/生产查询证据及排序理由见 [11 月 24 日 refining 调研](../solana-refining-priorities-2026-11-24.md)。本文未完成业务实现或验收；恢复时刷新受影响依赖。

## 全局实施候选复核（2026-11-27）

角色：只读就绪调查。仍 Refining / 未分配；核对正式API与release历史调用路径，未证明有Solana完整历史接口，快照不替代事件索引。 完整证据、优先顺序和验证边界见 [本轮报告](../solana-readiness-2026-11-27.md)。未开发、运行页面/交易或修改 Linear。
