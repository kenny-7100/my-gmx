# ECO-57 — 新Stats页面与Solana集成范围

2026-12-03，角色：只读跨项目调查，非实现负责人。[需求](https://linear.app/gmx-io/issue/ECO-57)属于Analytics Migration: Frontend，B/In Progress；完整正文与关系已读取。前端[#3396](https://github.com/gmx-io/gmx-interface/pull/3396)已合入release，当前release为`891cc0d0bd`。

PR与release路由表明新Stats替换原`/stats`、使用真实Stats API、总量包括EVM与Solana；Solana模式仍保留EVM-only提示，菜单没有开放Stats，不能把跨链统计等同Solana专属页面已交付。它属于其他项目的新成果，不把已取消FESOL-79标为完成或自行恢复范围。需求正文仍有未更新的早期“未push”说明，以实际PR/代码区分阶段。

PR检查含一项失败，其他多项成功，本轮未查失败日志归因、生产部署/数据及页面验收，也未修改业务或Linear。该合并使release比交易preview报告同步基线`8d7bff4ce8`多24条commit；交易最终组合需重核。范围与证据见[整体报告](../solana-progress-2026-12-03.md)。

## 改版与发布分支核验（2026-12-04）

角色：只读查询。用户询问 Stats 最近是否改版；刷新官方 `release`/`master` 并核对 PR 与最终源码。#3396 于北京时间 12 月 3 日 20:45:30 合入 release（`891cc0d0bd`）；[Release 138 #3422](https://github.com/gmx-io/gmx-interface/pull/3422) 于 12 月 4 日 01:35:20 合入 master。当前 release `265d902475`、master `f34a4c5592` 均包含改版；本次查询所在个人基础 `solana-integration` 尚不包含，未合并业务代码。

`src/App/MainRoutes.tsx` 的 `/stats` 已从 `DashboardV2` 切到懒加载的 `pages/Stats/StatsPage`，`/dashboard` 仍重定向。新页面按 DES-94 分为 Overview、Fees、Protocol、Liquidity 四个页签，替换旧总览、token 卡片、buyback dashboard 和 markets list 的单页布局。图表按文档读取 `https://stats.apps.gmxinfra.io/v1/stats/charts/<id>`，五分钟刷新；all-time totals 继续读取 GMX API 的 protocol summary，覆盖 V1/V2/Solana，不能把其口径与始于 2023 年 7 月的图表历史混同。四页签及数据来源已由最终源码核对；Solana 模式入口限制仍保留。本轮未打开生产页面、核对部署或验证线上数据，不把 master 合并等同生产页面验收，也未重新核验 Linear 状态或历史失败检查。

## 旧页面接口兼容性核验（2026-12-04）

用户进一步明确关注底层接口及运行旧版是否要重新对接。对比 #3396 的父版本与最终合并，`getStatsPageApiUrl` 是新增入口；原 `getUiStatsApiUrl`、SDK summary/timeseries 请求、API host 配置、backend 与 indexer 配置未在该 PR 更改。新页仍使用原 summary。结论：当前个人基础保留的旧 Dashboard 无需因这次改版改接新图表 API；新图表文档与旧 summary/timeseries/GraphQL 不是相同契约，不能仅替换 base URL。若在最新代码中恢复旧 UI，则还需恢复本 PR 删除的旧组件/hooks/import，属于源码依赖恢复，不代表旧后端已下线。

本轮携带 localhost Origin 实际只读请求：Arbitrum GMX API 的 `stats/summary?networks=solana`、`stats/timeseries`（fees.total、none、Solana、近七天），Arbitrum/Avalanche V1 server 的 `total_volume`、`position_stats`，三条 EVM 链 Subsquid 的总交易量/总费用 GraphQL 与 Goldsky 的 userStats，以及 Arbitrum/Avalanche `buyback/weekly-stats`，共 14 项旧接口检查均 HTTP 200、返回预期顶层结构及 `Access-Control-Allow-Origin: *`，GraphQL 均有数据且无 errors。新图表 `trading-summary` 也为 200，但结构为 id/fees/kind/unit/volume/dataThrough，区别于原 summary 的 meta/totals/byNetwork/byVersion。边界：仅验证这些请求当前可达及样本结构，未核验各索引数据新鲜度、全部时间窗口、RPC/链上 multicall、完整页面或任意更早历史版本；不承诺旧服务长期保留。未修改业务或外部状态。

同日按用户要求定位保留旧 Stats 的现有 PR：[交易集成 #3337](https://github.com/gmx-io/gmx-interface/pull/3337)，实时 OPEN、分支 `solana-trading-integration-trd-72`、head `5ef58eead94b8085306e42351d03b7ebbfc8da1a`。Git 祖先核验确认该 head 既不包含新 Stats 首个实现提交 `4830ac2bb3`，也不包含合并提交 `891cc0d0bd`；该版本 `src/App/MainRoutes.tsx` 的 `/stats` 仍渲染 `DashboardV2`，旧组件存在而 `src/pages/Stats/StatsPage.tsx` 不存在。该结论固定到上述 head，未核验 preview 部署；查看旧 Stats 需切换到 EVM 网络。
