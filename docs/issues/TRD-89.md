# TRD-89 — Solana 个人 Trades 历史

## Cycle 3 候选复核（2026-12-08 17时）

角色：只读推荐调查。仍Refining/未分配/无cycle，未识别专属业务PR。最新release `d5a00deb048a319d2da2d095fda351dcbf14bb86` 的共享history仍由getSubsquidGraphClient查询tradeActions，而client在Solana选中时返回null；前端适配属于本单工作。公开SQD再次读到2条tradeEvents、1条orderRemoveds和1条orderUpdateds，无GraphQL errors，最新tradeEvent时间12月8日08:57:31Z；未验证完整覆盖或生命周期/费用语义。推荐Cycle 3高价值候选，先确认事件矩阵和历史Price/RPNL/fee/impact/VIP样本、跨来源稳定分页与独立position lifecycle，再承接共享UI。与方案更明确的114相比保留前置调查，不默认要求新增API。版本/比较/限制见[Cycle 3报告](../solana-cycle-3-candidates-2026-12-08.md)；未改Linear或业务。

## 团队后续 refining 全局复核（2026-12-01）

优先级上升。当前EVM共享useTradeHistory直接查Subsquid，按后续用户许可可研究Solana SQD适配，不应默认必须新增API。线上tradeEvents/orderRemoveds/orderUpdateds小样本查询成功；完整事件、历史折扣、RPNL/fee/impact及生命周期仍待矩阵和对账，不能称整单ready。 完整排序、版本和证据见[本轮报告](../solana-refining-priorities-2026-12-01.md)。角色为只读调研；未修改Linear、业务、配置或执行钱包操作。

2026-11-24，参与角色：只读 refining 调研，未认领实现。[Linear](https://linear.app/gmx-io/issue/TRD-89)。

已核对 release 共享 tradeActions 字段、旧站 tradeEvents/orderRemoveds 与最新 SQD schema。原始事件丰富但尚未证明有可供 GMX 全历史消费的完整接口。下一步事件覆盖/费用/PnL/折扣/lifecycle/分页矩阵和真实样例；DES-65 市场面板争议与个人历史区别处理，GT rewards 不进入 Trades。

完整固定版本、代码/PR/生产查询证据及排序理由见 [11 月 24 日 refining 调研](../solana-refining-priorities-2026-11-24.md)。本文未完成业务实现或验收；恢复时刷新受影响依赖。

## 全局实施候选复核（2026-11-27）

角色：只读就绪调查。仍 Refining / 未分配；核对正式API与release历史调用路径，未证明有Solana完整历史接口，快照不替代事件索引。 完整证据、优先顺序和验证边界见 [本轮报告](../solana-readiness-2026-11-27.md)。未开发、运行页面/交易或修改 Linear。
