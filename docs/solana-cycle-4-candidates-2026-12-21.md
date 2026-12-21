# Unification Cycle 4 排期建议（2026-12-21）

本轮为只读排期与就绪分析，未修改 Linear、认领任务、发送评论或实施业务代码。当前窗口为 [Trading Cycle 4](https://linear.app/gmx-io/team/TRD/cycle/4)：2026-12-28 00:00 UTC 至 2027-01-11 00:00 UTC（北京时间 12/28 08:00 至 1/11 08:00）。

## 结论与范围

建议以「完成现有产品链路 + 少量就绪新开发」为主。新开发首选 **TRD-420 网络费展示**；**TRD-115 Earn** 可在现有 GT/Pools 读模型上开工，但完整历史收益验收需 TRD-269。**TRD-381 手动 Claims** 和 **TRD-397 延后 Trades** 应保留各自全部范围，先解决其具体契约/查询性能问题，再决定 Cycle 4 可交付切片。GT、Referrals 的 API 与前端配套应作为结转优先事项。

全项目两页共 **111 条**（Trading 98、Design 5、历史 Solana Frontend 8），包含历史与归档；其中 49 条未结束，排除带 GMTrade 标签的 TRD-394 后为 48 条。43 Done、12 Duplicate、7 Canceled；这些状态不等于本轮代码或部署验收。最初进度消息的 112 为计数误差，最终以两页 111 条为准。当前项目无任务的 cycleId 指向 Trading Cycle 4。全量列表和正文摘要用于筛选，以下候选及关键依赖补读完整正文、关系和评论；未对所有历史完成项做代码审计。

本轮在线确认 release 为 `6109d598f4fdf95e4b57485697fb06b6ba731363`。本地分析时业务 worktree 位于 TRD-89，已有 FESOL-56/TRD-89 文档改动，未改动或提交它们。知识直接写入已检查干净的个人基础 worktree。

## 新增候选：先按可实施性，再按价值

| 顺序 / 建议 | 需求、当前负责人及状态 | Cycle 4 建议范围 | 依据与完成条件 |
| --- | --- | --- | --- |
| 1，优先实施 | [TRD-420 网络费展示](https://linear.app/gmx-io/issue/TRD-420)；Sulliven An；Backlog | Long/Short/Swap 的 SOL、USD 成本与网络费/keeper/rent 明细；TP/SL、路由、wrap 变化后更新，loading/unavailable 不显示零 | release 已有 RPC fee/rent 与 SOL reserve helpers，TradeBox 仍被 networkFeeEstimate=false 隐藏。无需新增 API；不能直接打开共享开关而误启用 EVM gas/Express 路径。需实际订单结构、空值、切网与 EVM 兼容验证。 |
| 2，安排实施但约束完整验收 | [TRD-115 Earn](https://linear.app/gmx-io/issue/TRD-115)；Sulliven An；Refining | 承接正式 UI，接 GT/LP 当前读模型、wallet+staked 估值、独立 loading/ready/N/A、导航和 buyback proceeds；历史收益与 269 联动 | UI #3211 仍空数据 hook；GT #3496 已导出共享读取，Pools #3407 有总持仓模型，基础比 12/8 更成熟。完整 Earn 仍依赖质押连续收益，不把卡片或部分总和当整单完成。 |
| 3，先核验两类领取契约 | [TRD-381 手动 Funding 与 rebate Claims](https://linear.app/gmx-io/issue/TRD-381)；未分配；Refining | 手动 Settle/Claim、返还余额/历史/领取、两类 SOL 保护；若切片需明确保留另一类 | #3464 仅自动 funding 已获批准仍开放；TRD-245 虽 Done，其正文只证明测试网 SQD/Keeper 核验范围，不能推导主网可用。先确认实际可领状态、所需账户/参数/数据源与真实样本，再承诺整单。 |
| 4，有条件实施 | [TRD-397 延后 Trades](https://linear.app/gmx-io/issue/TRD-397)；未分配；Backlog | 优先完整执行活动 CSV 与字段对账；订单活动先解除长历史查询超时，历史 VIP 先确认执行时来源 | #3468 当前只交付执行历史，仍 CHANGES_REQUESTED，最新 QA 提到 All Time 早期历史未展示。已有 CSV/订单活动历史提交可复用，但不能直接恢复：需完整真实长历史导出、collateral/funding/net settlement 语义，以及分页/取消/错误验证。309 的小时合计不能直接替代逐笔 VIP 折扣。 |
| 设计优先 | [DES-65 Trade 流程与未设计状态](https://linear.app/gmx-io/issue/DES-65)；Pasha；Todo | 已实现 Trade 的桌面/移动整体体验审查；双链 VOB/market Trades、开关、不可用动作状态 | 正文已按 Tano 12/14 决定要求 Solana 保留两面板、EVM 增加两面板。旧「不显示 VOB」不再适用；仍需正式设计交接，不推导前端功能已存在。 |
| 设计交接后再承诺开发 | [TRD-365 EVM VOB 与 market Trades](https://linear.app/gmx-io/issue/TRD-365)；未分配；Backlog | 可安排数据契约/设计承接；完整实现以 DES-65 交接为条件 | 本轮用户要求所有 Unification，因此包含 EVM 项。虚拟盘口复用 Depth 数据；近期成交是全市场成交，不能复用个人 Trades 作为等价结果。关系明确 blockedBy DES-65；未核验全市场 API 就绪，不称完整可交付。 |
| 小型确认项 | [TRD-69 原始上市日期](https://linear.app/gmx-io/issue/TRD-69)；未分配；Backlog | 日期定义、可信来源、字段、pool→index 映射、历史覆盖与交付责任 | 本单本身是来源和契约确认；可放 C4 协调。未知日期继续不标 New，不用首 candle/部署日期代替。 |
| 提前 refining，不承诺全量上线 | [TRD-117 TradFi](https://linear.app/gmx-io/issue/TRD-117)；未分配；Backlog | 27 个市场逐项确认执行 feed/价格历史、闭市与盘外操作、SPCX 例外、GMX 域名条款和归属 | 不能只解除 crypto 列表过滤。历史已确认 V8/V11 keeper 通用能力有进展，不能再把旧解码缺口视为当前全部不存在；本轮未重新完成 27 feeds/部署/法律核验。 |
| 故障确认 | [TRD-398 后台返回疑似重载](https://linear.app/gmx-io/issue/TRD-398)；未分配；Triage | 同 origin、构建与钱包条件复现，区分应用更新、浏览器丢弃和数据重连 | 可安排小范围调查；尚未证明 Solana 特有缺陷，不先承诺重写重载机制。若影响交易状态，优先级提升并回原交易线修复。 |

这些是相对选择，不是把九条全部塞进同一轮的容量承诺。若只能新增两条，建议 420 与 115；其中 Earn 先做已可消费的组合层，269 的历史数据验收仍明确保留。若必须选择端到端独立完成的第二条，则先选 69 的契约确认，待 381 前置核实后再承诺领取开发。

## Cycle 3 结转：按剩余工作配对，不重开实现

| 需求 | 当前负责人 / 状态 | C4 建议与依据 |
| --- | --- | --- |
| [TRD-309 手续费优惠历史 API](https://linear.app/gmx-io/issue/TRD-309) | Divhead / Todo | 与 345 配对；需要历史执行时 VIP+referral、小时对齐、缓存与新鲜度。当前折扣 API 不能重建历史。 |
| [TRD-345 优惠历史图表](https://linear.app/gmx-io/issue/TRD-345) | Kenny / Todo | 在 309 契约与样本可用后接入；114 其余部分无需整体等待。 |
| [TRD-310 原生 GT 卖出 API](https://linear.app/gmx-io/issue/TRD-310) | Divhead / Todo | 与 342 配对；ECO-63 的 EVM proxy API 不是替代。先确认 native prepare/submit 与 keeper 接入。 |
| [TRD-342 GT 卖出前端](https://linear.app/gmx-io/issue/TRD-342) | Sulliven An / Todo | #3496 的该动作仍抛 unavailable；完成 native sell 链路与实际确认/恢复验收。 |
| [TRD-311 GM/GLV staking API](https://linear.app/gmx-io/issue/TRD-311) | Divhead / Todo | 与 343 配对；确认 prepare/complete/status 的 session 与分组语义。 |
| [TRD-343 新质押前端](https://linear.app/gmx-io/issue/TRD-343) | Sulliven An / Todo | #3496 的新 stake 仍 unavailable；与已可独立开发的 claim/unstake 区分。 |
| [TRD-312 GT 铸造历史 API](https://linear.app/gmx-io/issue/TRD-312) | Sulliven An / In Progress | 与 344 同版本验收；失败的 provisional 刷新不能推进 cutoff，回填不能阻塞交易索引。 |
| [TRD-344 GT 历史图表](https://linear.app/gmx-io/issue/TRD-344) | Sulliven An / In Review | #3498 已实现适配；必须接真实 312，覆盖 null/stale/刷新。不要重复计入 113 大部分相同 diff。 |
| [TRD-269 Pools 历史与收益](https://linear.app/gmx-io/issue/TRD-269) | Kenny / In Progress | 重点排剩余 list Performance/批量 benchmark、owner staking 收益连续性、定义接受与浏览器验收；已有 #3443 不重做。需明确必要的数据侧责任，不能所有收益都留给前端单独承担。 |
| [TRD-113 GT 与 staking](https://linear.app/gmx-io/issue/TRD-113) | Sulliven An / In Review | 收 #3496 基础及可独立执行的 claim/unstake/rent，余下经 342/343/344 追踪，避免重复估算父子范围。 |
| [TRD-114 Referrals](https://linear.app/gmx-io/issue/TRD-114) | Sulliven An / In Review | 收 #3497 基础与业务规则；优惠图表留在 309/345 配对交付。 |
| [TRD-116 Pools](https://linear.app/gmx-io/issue/TRD-116) | Kenny / In Review | #3407 仍 Draft、冲突，且主 lint/type/tests 失败；先修复/复验当前数据与操作，为 Earn 提供稳定基础。 |

交易/钱包/客服等其他 C3 项仍有 review/test 与已合入后验收工作。70/72/78/83/84 的 #3337 已于 12/14 合入，不能因 Linear Ready to Merge 把它们当作新开发。110 当前有 #3504 改进；89/#3468、90/#3464、384/#3463、210/#3442、213/#3378、151/#3427 等按原需求继续收尾。

## 不应等 C4 才处理的验收与跨项目依赖

- [TRD-409 消费者 API 签收](https://linear.app/gmx-io/issue/TRD-409)（Kenny/Backlog）、[TRD-410 候选版交易后读取](https://linear.app/gmx-io/issue/TRD-410)（Rainer/In Test）、[TRD-411 当前生产 API 指标](https://linear.app/gmx-io/issue/TRD-411)（Divhead/Triage）跟当前 beta 的实际候选和发布节奏走；若跨入 C4 是结转，不因排期而推迟验收。
- 总计划引用的项目外 [TRD-412](https://linear.app/gmx-io/issue/TRD-412) / [TRD-413](https://linear.app/gmx-io/issue/TRD-413) 均 Triage、未分配，涉及保护单状态/覆盖语义，应先明确受影响版本与修复归属。仅阅读问题以评估排期，本轮未重现实验或验证修复。
- [TRD-362](https://linear.app/gmx-io/issue/TRD-362)（Qwinn/In Test）和 [TRD-393](https://linear.app/gmx-io/issue/TRD-393)（Qwinn/In Review）为项目外延迟撤改依赖。现有 Solana #3479 仍按自身目标分支交付；启用时机按协议、keeper、API 和前端组合核验，不自行纳入新的 C4 功能承诺。
- [TRD-101](https://linear.app/gmx-io/issue/TRD-101)（Divhead/In Progress）是总计划，继续承接本地化、组合验收、monitoring/rollback 协调，不能把整张总计划当一个新开发任务。

## 暂不列为主要实施承诺

- [TRD-223 SDK 迁移](https://linear.app/gmx-io/issue/TRD-223)，Divhead/Backlog：#3337 已合入，只满足前置的一部分；原文还要求后续重构稳定。可确认新入口与配置归属，不和当前发布修复并行扩大迁移；本轮未做完整 SDK 可迁移性审查。
- [TRD-272 客服增强评估](https://linear.app/gmx-io/issue/TRD-272)，未分配/Backlog：实现未决定，先基于客服真实问题逐项 accept/defer/decline，不能默认新增第二阶段。
- [TRD-118 协议升级提前通知](https://linear.app/gmx-io/issue/TRD-118)，Divhead/Backlog：持续协调事项，可安排确认通知责任/提前量，不挤占主要前端功能承诺。
- Done、Duplicate、Canceled 不因本轮重新排期恢复；TRD-394 是旧 GMTrade，单独维护。

## 关键源码、PR 和验证边界

- [release features](https://github.com/gmx-io/gmx-interface/blob/6109d598f4fdf95e4b57485697fb06b6ba731363/src/config/features.ts)、[TradeBox](https://github.com/gmx-io/gmx-interface/blob/6109d598f4fdf95e4b57485697fb06b6ba731363/src/components/TradeBox/TradeBoxRows/AdvancedDisplayRows.tsx)、[RPC costs](https://github.com/gmx-io/gmx-interface/blob/6109d598f4fdf95e4b57485697fb06b6ba731363/src/lib/solana/networkCosts.ts)、[reserve helpers](https://github.com/gmx-io/gmx-interface/blob/6109d598f4fdf95e4b57485697fb06b6ba731363/src/domain/gmsol/transactions/solReserve.ts) 已沿调用入口核对。420 的最小范围不需要 gmx-api 新能力。
- [Earn UI #3211](https://github.com/gmx-io/gmx-interface/pull/3211)，head `61a50ac83b`：OPEN/CONFLICTING，7 项检查成功，useSolanaEarnData 仍 gt/lp undefined、assets=[]。
- [GT #3496](https://github.com/gmx-io/gmx-interface/pull/3496)，head `38c0f56cd4`：OPEN/CONFLICTING、REVIEW_REQUIRED；主要检查成功。源码导出共享余额/价格/未领/额度 hooks，卖出及新 staking 仍明确 unavailable。
- [Referrals #3497](https://github.com/gmx-io/gmx-interface/pull/3497)，head `ed16d784c9`，以及 [GT chart #3498](https://github.com/gmx-io/gmx-interface/pull/3498)，head `d9b98c5e61`：OPEN/CONFLICTING，主要检查成功、REVIEW_REQUIRED。检查绿不证明完整业务验收。
- [Pools #3407](https://github.com/gmx-io/gmx-interface/pull/3407)，head `89a14457a5`：OPEN/Draft/CONFLICTING，主检查失败。总持仓读取明确组合 wallet+staked，保持可花余额独立。已有历史恢复评论是否全部解决本轮未作完整 diff 复审。
- [metrics #3443](https://github.com/gmx-io/gmx-interface/pull/3443)，head/merge `90cda79b50`，12/9 MERGED 到 `codex/solana-pools-release-trd-116`，不是 release。固定 release 缺少对应 metric 文件。#3407 当前源码有分期 APY 读取，本轮核对实际 SQD/UTC/缺失值路径；保留原 PR 的剩余 list Performance 与 owner 收益范围，不沿用旧「全部未开发」。
- [Claims #3464](https://github.com/gmx-io/gmx-interface/pull/3464)，head `08b1f62f4f`：OPEN/APPROVED、MERGEABLE；仅自动 funding 范围，不代表手动 381 已完成。
- [Trades #3468](https://github.com/gmx-io/gmx-interface/pull/3468)，head `4a0f2e7549`：OPEN/CHANGES_REQUESTED、MERGEABLE，主要检查成功；完整范围移交 397，保留 QA 长历史反馈。本轮核对执行历史查询，无恢复 397 的订单活动/导出。
- 对前端与 gmx-api 做编号/关键字 PR 搜索，未识别 420/381/397/117 或 309/310/311/312 独立新增交付 PR；搜索可能命中正文引用和无关编号，也可能漏掉未公开实现。API #390/405 仅为 EVM proxy，不能认作 native GT 前置。
- 未运行浏览器、构建、测试、生产调用或交易；未验证完整实时 API 样本或 27 TradFi feeds，也未对所有 PR 做完整 review。因此 420 为代码基础已核实的实施首选，其他项按表中条件排期，不能宣称整组可独立验收。

## 全部未结束项目项（当前字段）

此表用于覆盖检查，不等于全部应排 C4；父子项可能重叠，不可简单累加工作量。

| 需求 | 原标题 | Assignee | 状态 | 当前 cycle |
| --- | --- | --- | --- | --- |
| [DES-65](https://linear.app/gmx-io/issue/DES-65/review-the-solana-trade-flow-in-gmx-and-design-the-open-network-states) | Review the Solana trade flow in GMX and design the open network states | Pasha | Todo | 未排期 |
| [TRD-69](https://linear.app/gmx-io/issue/TRD-69/confirm-solana-market-listing-dates-for-new-and-recently-listed) | Confirm Solana market listing dates for New and Recently Listed | 未分配 | Backlog | 未排期 |
| [TRD-70](https://linear.app/gmx-io/issue/TRD-70/adapt-perp-order-entry) | Adapt Perp Order Entry | kenny | Ready to Merge | C3 |
| [TRD-72](https://linear.app/gmx-io/issue/TRD-72/build-check-and-send-solana-order-transactions-with-the-gmsol-sdk) | Build, check and send Solana order transactions with the gmsol SDK | kenny | Ready to Merge | C3 |
| [TRD-78](https://linear.app/gmx-io/issue/TRD-78/show-solana-market-order-sending-and-filling-status) | Show Solana Market Order Sending and Filling Status | kenny | Ready to Merge | C3 |
| [TRD-83](https://linear.app/gmx-io/issue/TRD-83/adapt-solana-position-and-order-actions-to-gmx) | Adapt Solana Position and Order Actions to GMX | Sulliven An | Ready to Merge | C3 |
| [TRD-84](https://linear.app/gmx-io/issue/TRD-84/close-positions-edit-and-cancel-orders-on-solana) | Close positions, edit and cancel orders on Solana | Sulliven An | Ready to Merge | C3 |
| [TRD-89](https://linear.app/gmx-io/issue/TRD-89/support-solana-trades-in-gmx) | Support Solana Trades in GMX | kenny | In Review | C3 |
| [TRD-90](https://linear.app/gmx-io/issue/TRD-90/support-solana-claims-in-gmx) | Support Solana Claims in GMX | kenny | Ready to Merge | C3 |
| [TRD-92](https://linear.app/gmx-io/issue/TRD-92/support-solana-wallets-and-asset-transfers) | Support Solana wallets and asset transfers | Sulliven An | In Review | C3 |
| [TRD-101](https://linear.app/gmx-io/issue/TRD-101/solana-trading-plan) | Solana trading plan | Divhead | In Progress | 未排期 |
| [TRD-107](https://linear.app/gmx-io/issue/TRD-107/load-check-the-solana-service) | Load-check the Solana service | Divhead | In Progress | C3 |
| [TRD-108](https://linear.app/gmx-io/issue/TRD-108/switch-solana-positions-to-the-gmsol-variants-of-the-sdk-trade-math) | Switch Solana positions to the gmsol variants of the SDK trade math | Divhead | In Progress | C3 |
| [TRD-109](https://linear.app/gmx-io/issue/TRD-109/prepare-mainnet-testing-lookup-tables-and-ui-flags) | Prepare mainnet testing: lookup tables and UI flags | Divhead | In Progress | C3 |
| [TRD-110](https://linear.app/gmx-io/issue/TRD-110/support-solana-swap-in-gmx) | Support Solana Swap in GMX | Sulliven An | Improvement | C3 |
| [TRD-113](https://linear.app/gmx-io/issue/TRD-113/support-solana-gt-points-and-staking-in-gmx) | Support Solana GT Points and staking in GMX | Sulliven An | In Review | C3 |
| [TRD-114](https://linear.app/gmx-io/issue/TRD-114/support-the-solana-referrals-page-in-gmx) | Support the Solana Referrals Page in GMX | Sulliven An | In Review | C3 |
| [TRD-115](https://linear.app/gmx-io/issue/TRD-115/support-the-solana-earn-page-in-gmx) | Support the Solana Earn Page in GMX | Sulliven An | Refining | 未排期 |
| [TRD-116](https://linear.app/gmx-io/issue/TRD-116/integrate-solana-pools-and-liquidity-actions-into-gmx) | Integrate Solana Pools and liquidity actions into GMX | kenny | In Review | C3 |
| [TRD-117](https://linear.app/gmx-io/issue/TRD-117/support-solana-tradfi-markets-stocks-fx-and-commodities) | Support Solana TradFi markets: stocks, FX and commodities | 未分配 | Backlog | 未排期 |
| [TRD-118](https://linear.app/gmx-io/issue/TRD-118/ask-gmtrade-for-notice-before-program-upgrades) | Ask GMTrade for notice before program upgrades | Divhead | Backlog | 未排期 |
| [TRD-151](https://linear.app/gmx-io/issue/TRD-151/support-the-support-chat-on-solana) | Support the support chat on Solana | Rainer | In Review | C3 |
| [TRD-158](https://linear.app/gmx-io/issue/TRD-158/complete-sol-insufficiency-feedback-and-balance-check-edge-cases-for) | Complete SOL insufficiency feedback and balance-check edge cases for perpetual actions | kenny | In Review | C3 |
| [TRD-210](https://linear.app/gmx-io/issue/TRD-210/support-privy-embedded-solana-wallets) | Support Privy embedded Solana wallets | Sulliven An | In Review | C3 |
| [TRD-213](https://linear.app/gmx-io/issue/TRD-213/send-and-receive-sol-and-spl-tokens-from-the-solana-wallet) | Send and receive SOL and SPL tokens from the Solana wallet | Sulliven An | In Review | C3 |
| [TRD-223](https://linear.app/gmx-io/issue/TRD-223/move-the-solana-transaction-core-into-the-sdk) | Move the Solana transaction core into the SDK | Divhead | Backlog | 未排期 |
| [TRD-269](https://linear.app/gmx-io/issue/TRD-269/complete-solana-pools-historical-metrics-and-staking-aware-earnings) | Complete Solana Pools historical metrics and staking-aware earnings | kenny | In Progress | C3 |
| [TRD-272](https://linear.app/gmx-io/issue/TRD-272/evaluate-gmtrade-specific-support-enhancements-implementation) | Evaluate GMTrade-specific support enhancements (implementation undecided) | 未分配 | Backlog | 未排期 |
| [TRD-305](https://linear.app/gmx-io/issue/TRD-305/self-test-review-fixes-and-testing-follow-up-for-solana-support-chat) | Self-test, review fixes and testing follow-up for Solana support chat | Sulliven An | In Review | C3 |
| [TRD-309](https://linear.app/gmx-io/issue/TRD-309/serve-solana-trader-fee-discount-history-from-gmx-api) | Serve Solana trader fee-discount history from gmx-api | Divhead | Todo | C3 |
| [TRD-310](https://linear.app/gmx-io/issue/TRD-310/serve-native-solana-gt-sell-prepare-and-submit-through-gmx-api) | Serve native Solana GT sell prepare and submit through gmx-api | Divhead | Todo | C3 |
| [TRD-311](https://linear.app/gmx-io/issue/TRD-311/provide-solana-gmglv-staking-preparation-and-execution-through-gmx-api) | Provide Solana GM/GLV staking preparation and execution through gmx-api | Divhead | Todo | C3 |
| [TRD-312](https://linear.app/gmx-io/issue/TRD-312/serve-daily-solana-gt-minting-history-from-gmx-api) | Serve daily Solana GT minting history from gmx-api | Sulliven An | In Progress | C3 |
| [TRD-342](https://linear.app/gmx-io/issue/TRD-342/integrate-native-solana-gt-buyback-sell-with-gmx-api) | Integrate native Solana GT buyback sell with gmx-api | Sulliven An | Todo | C3 |
| [TRD-343](https://linear.app/gmx-io/issue/TRD-343/integrate-solana-gmglv-staking-execution-with-gmx-api) | Integrate Solana GM/GLV staking execution with gmx-api | Sulliven An | Todo | C3 |
| [TRD-344](https://linear.app/gmx-io/issue/TRD-344/integrate-daily-solana-gt-minting-history-chart-with-gmx-api) | Integrate daily Solana GT minting history chart with gmx-api | Sulliven An | In Review | C3 |
| [TRD-345](https://linear.app/gmx-io/issue/TRD-345/integrate-solana-trader-fee-discount-history-chart-with-gmx-api) | Integrate Solana trader fee-discount history chart with gmx-api | kenny | Todo | C3 |
| [TRD-365](https://linear.app/gmx-io/issue/TRD-365/add-a-virtual-order-book-and-a-market-trades-panel-to-the-evm-trade) | Add a virtual order book and a market Trades panel to the EVM Trade page | 未分配 | Backlog | 未排期 |
| [TRD-381](https://linear.app/gmx-io/issue/TRD-381/support-manual-solana-funding-and-price-impact-rebate-claims-in-gmx) | Support manual Solana funding and price impact rebate claims in GMX | 未分配 | Refining | 未排期 |
| [TRD-383](https://linear.app/gmx-io/issue/TRD-383/support-routed-solana-margin-payments) | Support routed Solana margin payments | kenny | Improvement | C3 |
| [TRD-384](https://linear.app/gmx-io/issue/TRD-384/fix-solana-trade-order-size-small-funding-payouts-and-transaction) | Fix Solana Trade order size, small funding payouts, and transaction recovery | kenny | In Review | C3 |
| [TRD-394](https://linear.app/gmx-io/issue/TRD-394/gmtrade-restore-est-pnl-and-receive-previews-for-pending-tpsl-orders) | GMTrade: Restore Est. PnL and Receive previews for pending TP/SL orders | kenny | Ready to Merge | C3；旧 GMTrade |
| [TRD-397](https://linear.app/gmx-io/issue/TRD-397/complete-deferred-solana-trades-functionality) | Complete deferred Solana Trades functionality | 未分配 | Backlog | 未排期 |
| [TRD-398](https://linear.app/gmx-io/issue/TRD-398/investigate-solana-trade-reloading-after-returning-to-a-background-tab) | Investigate Solana Trade reloading after returning to a background tab | 未分配 | Triage | 未排期 |
| [TRD-399](https://linear.app/gmx-io/issue/TRD-399/restore-default-slippage-settings-for-solana-trading) | Restore default slippage settings for Solana trading | 未分配 | In Test | C3 |
| [TRD-409](https://linear.app/gmx-io/issue/TRD-409/confirm-the-solana-trading-api-contract-with-consumers) | Confirm the Solana trading API contract with consumers | kenny | Backlog | 未排期 |
| [TRD-410](https://linear.app/gmx-io/issue/TRD-410/verify-solana-post-trade-api-reads-on-the-release-candidate) | Verify Solana post-trade API reads on the release candidate | Rainer | In Test | C3 |
| [TRD-411](https://linear.app/gmx-io/issue/TRD-411/capture-current-solana-api-production-metrics-for-acceptance) | Capture current Solana API production metrics for acceptance | Divhead | Triage | 未排期 |
| [TRD-420](https://linear.app/gmx-io/issue/TRD-420/display-solana-network-fee-in-tradebox-execution-details) | Display Solana network fee in TradeBox execution details | Sulliven An | Backlog | 未排期 |

