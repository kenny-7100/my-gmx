# Solana迁移需求进展核对（2026-12-01）

后续周期状态查询见[2026-12-08 Cycle 1 全量核对](trading-cycle-1-status-2026-12-08.md)：当日 Cycle 1 现存 83 条均已关闭；当前 Cycle 2 的 Unification 仍有 18 条活跃项。该补查仅更新周期清单与任务状态，不重新验证本文历史 PR、代码或验收结论。

北京时间约00:36，角色：只读项目进展调查。当前主目录为干净solana-integration，起点0abe898131。实时读取Unification项目89项全部正文/关系，分页hasNextPage=false；排除普通Ecosystem维护TRD-207后为88条项目相关记录，包含历史、取消、重复和设计，不能作功能完成率分母。关键词跨团队搜索已完成一页且无下一页；补查INF-4和已取消TRD-12，未审计所有其他项目。

## 当前判断

### Cycle归属补查（2026-12-01）

用户追问Cycle 1剩余任务，实时读取Trading全部cycle及Cycle 1全部issue（hasNextPage=false）：Cycle 1为11月16–30日、当前已结束；当前Cycle 2为11月30日–12月14日。Cycle 1现存条目均为Done/Canceled/Duplicate，没有仍挂在Cycle 1的活跃任务。这是当前归属结论，不证明原计划所有任务完成，也未审计逐条迁移历史。进一步实时查询Cycle 2的Unification条目：70/72/78/84、83、107/108/109、158、92/213、110、91仍未完成；116与222也在Cycle 2，不能一律称为从Cycle 1滚入。101总计划不在本次Cycle 2返回列表。Cycle 2另有普通维护207/In Test和119/Duplicate，不计迁移剩余工作。

基础网络/钱包/余额/市场/图表/共享状态、数学和SDK已形成合入成果；交易主线仍需review、合入与组合验收。Swap和收发已出现新PR；Pools新版正在本地实施。完整迁移还包括TradFi、历史/Claims、Pools历史指标与收益、Earn、GT/staking、Referrals、embedded wallet和客服。12月10日仍为TRD-101计划中的验收后公开目标；11月30日组合里程碑没有新的完成证据，不能认定已按期完成。

本轮不计算现有有效需求工作量或完整迁移工作量百分比：未完成所有相关历史/未挂PR分支的逐一代码归并、部署/验收核验及可靠工作包权重；不沿用11月13日40%的旧估计。需求状态条数也不能替代两个口径。

## 重点工作与证据

- 交易TRD-70/72/78/84合并开发线为[前端#3337](https://github.com/gmx-io/gmx-interface/pull/3337)，OPEN/non-Draft/REVIEW_REQUIRED，head 8b7dbfc26ce8a104a5385308ba903d29137cc467，六项可见检查SUCCESS。复读该head sender，包含逐签名前模拟/SOL检查、会话及开关校验、pending/确认处理。已有playground局部交易报告；改单、TP/SL触发、失败恢复、执行驱动刷新及四钱包组合验收仍待完成。PR正文旧master协调事项已被TRD-101说明解决；release继续变化，需要更新后验证。
- 保证金TRD-83：[前端#3335](https://github.com/gmx-io/gmx-interface/pull/3335) OPEN/REVIEW_REQUIRED，最新head f82c912793e890a94bf6d5ff7510bf9186b4071a，已不同于11月28日记录。当前仅两个Pages SUCCESS可见。作者报告手工/类型/局部及全量测试通过，不能当成当前head完整CI或本轮独立交易验收。
- Net Rate TRD-91：[前端#3362](https://github.com/gmx-io/gmx-interface/pull/3362) OPEN/REVIEW_REQUIRED，head d278ca5d51d5170c683f7dc8e726ad2e408477b2，六项SUCCESS。历史自11月19日采集，未补齐更早数据，分支preview验证在正文仍pending。
- Swap TRD-110：Sulliven/In Progress，新增[前端#3377](https://github.com/gmx-io/gmx-interface/pull/3377)，OPEN/REVIEW_REQUIRED，head 70b096c0997b3028ac02ba27631a20d286c58d87；当前两个Pages SUCCESS。正文包含Market/Limit Swap、至多两池路径及独立wrap/full unwrap，作者报告手工及测试通过。复读swapRouting代码，确认由live markets建立graph供共享路由消费。未独立验收报价/签名/keeper/最终余额，不认定已交付。
- 收发TRD-213：Sulliven/In Progress，新增[前端#3378](https://github.com/gmx-io/gmx-interface/pull/3378)，OPEN/REVIEW_REQUIRED，head 051672df20c1d11ab26d4b41e720293e26ee7ca1，两个Pages SUCCESS。复读transfer.ts确认账户/rent检查、模拟、fee、钱包签名验证和发送路径；作者报告手工/测试通过。Send依赖3337共享签名进入release；Receive可独立。父项92不能因连接/余额Done而完成。
- Pools TRD-116：Kenny/In Progress；新版目录gmx-interface-trd-116-v2，head cf0f6b800a，已有签名提交8369960cba（owner验证质押/钱包持仓）、c844ab6e36（当前估值/GLV真实Price）、cf0f6b800a（固定3337依赖）。现场有大量未提交的共享UI/流动性交易/恢复改动；本轮只读，不修改现场。复读数据hook、sender及路由，尚无独立交付PR。新线尚无完整构建/浏览器/交易验收；旧线11月27日GM/GLV四笔真实存取只属历史证据，不能继承为新版通过。详见[116](issues/TRD-116.md)。
- TRD-269：新拆历史指标/质押收益，Refining/未分配，前端8点不含API/SQD开发及回填。Fee APY、performance、GM价格口径、APR历史及质押收益连续归属仍需数据契约/对账；Fee APR可先适配。它不阻塞新版116。最新正文明确允许按EVM数据流直接查询GMTrade SQD，不能再沿用早期全面禁止SQD的限制。详见[269](issues/TRD-269.md)。
- SOL检查TRD-158：订单与保证金/In Progress；当前3337已有检查，但指定文案、失败映射、已有账户误拦截及矩阵未完成。TRD-222 Todo，覆盖Pools/Swap/Send/Claims/GT/referral其余链上动作，随各所属产品集成验收，不能由订单检查推定完成。
- API TRD-107/108仍Divhead/In Progress：已实现真实索引/SDK数学，负责人记录12持仓/28订单对账、960/960受控读取；市场/订单延迟、容量/持续恢复、消费者验收和受控开仓附TP/SL→改单→平仓逐步minContextSlot验证仍未闭合。[API#384](https://github.com/gmx-io/gmx-api/pull/384)于11月30日UTC10:34合并；373/380也已合并，107正文“snapshot fix尚无PR”已过时。合并不证明部署和验收完成。INF-4仍Refining，恢复时限及方案待明确。
- TRD-109仍In Progress：冻结ALT已通过#3325合入；钱包/flags与组合准备仍需收口。TRD-77、136为Done，分别证明SDK构建交付和提前联调能力，不证明整条交易完成。
- 设计DES-88/89/90均In Progress，正式UI PR3211/3220/3226均OPEN；Tester3216/3221/3227标Do not merge，不能算功能完成。DES-65仍Backlog。实际承接先核对正式UI版本。

## 未完成需求台账

以下按实时Linear列出，父子项保留关联，不作为独立工作量相加。

| 需求 | 状态 | Assignee | 内容 |
| --- | --- | --- | --- |
| [TRD-116](https://linear.app/gmx-io/issue/TRD-116/integrate-solana-pools-and-liquidity-actions-into-gmx) | In Progress | kenny | Integrate Solana Pools and liquidity actions into GMX |
| [TRD-222](https://linear.app/gmx-io/issue/TRD-222/extend-insufficient-sol-checks-to-remaining-solana-transaction-flows) | Todo | kenny | Extend insufficient-SOL checks to remaining Solana transaction flows |
| [TRD-269](https://linear.app/gmx-io/issue/TRD-269/complete-solana-pools-historical-metrics-and-staking-aware-earnings) | Refining | 未分配 | Complete Solana Pools historical metrics and staking-aware earnings |
| [TRD-115](https://linear.app/gmx-io/issue/TRD-115/support-the-solana-earn-page-in-gmx) | Backlog | 未分配 | Support the Solana Earn Page in GMX |
| [TRD-69](https://linear.app/gmx-io/issue/TRD-69/confirm-solana-market-listing-dates-for-new-and-recently-listed) | Backlog | 未分配 | Confirm Solana market listing dates for New and Recently Listed |
| [TRD-118](https://linear.app/gmx-io/issue/TRD-118/ask-gmtrade-for-notice-before-program-upgrades) | Backlog | Divhead | Ask GMTrade for notice before program upgrades |
| [TRD-101](https://linear.app/gmx-io/issue/TRD-101/solana-trading-plan) | In Progress | Divhead | Solana trading plan |
| [TRD-107](https://linear.app/gmx-io/issue/TRD-107/load-check-the-solana-service) | In Progress | Divhead | Load-check the Solana service |
| [TRD-117](https://linear.app/gmx-io/issue/TRD-117/support-solana-tradfi-markets-stocks-fx-and-commodities) | Backlog | 未分配 | Support Solana TradFi markets: stocks, FX and commodities |
| [TRD-89](https://linear.app/gmx-io/issue/TRD-89/support-solana-trades-in-gmx) | Refining | 未分配 | Support Solana Trades in GMX |
| [TRD-151](https://linear.app/gmx-io/issue/TRD-151/support-the-support-chat-on-solana) | Refining | 未分配 | Support the support chat on Solana |
| [TRD-210](https://linear.app/gmx-io/issue/TRD-210/support-privy-embedded-solana-wallets) | Backlog | Sulliven An | Support Privy embedded Solana wallets |
| [TRD-113](https://linear.app/gmx-io/issue/TRD-113/support-solana-gt-points-and-staking-in-gmx) | Backlog | 未分配 | Support Solana GT Points and staking in GMX |
| [TRD-90](https://linear.app/gmx-io/issue/TRD-90/support-solana-claims-in-gmx) | Refining | 未分配 | Support Solana Claims in GMX |
| [TRD-114](https://linear.app/gmx-io/issue/TRD-114/support-the-solana-referrals-page-in-gmx) | Backlog | 未分配 | Support the Solana Referrals Page in GMX |
| [TRD-84](https://linear.app/gmx-io/issue/TRD-84/close-positions-edit-and-cancel-orders-on-solana) | In Review | Sulliven An | Close positions, edit and cancel orders on Solana |
| [TRD-109](https://linear.app/gmx-io/issue/TRD-109/prepare-mainnet-testing-lookup-tables-and-ui-flags) | In Progress | Divhead | Prepare mainnet testing: lookup tables and UI flags |
| [TRD-108](https://linear.app/gmx-io/issue/TRD-108/switch-solana-positions-to-the-gmsol-variants-of-the-sdk-trade-math) | In Progress | Divhead | Switch Solana positions to the gmsol variants of the SDK trade math |
| [TRD-78](https://linear.app/gmx-io/issue/TRD-78/show-solana-market-order-sending-and-filling-status) | In Review | kenny | Show Solana Market Order Sending and Filling Status |
| [TRD-70](https://linear.app/gmx-io/issue/TRD-70/adapt-perp-order-entry) | In Review | kenny | Adapt Perp Order Entry |
| [TRD-92](https://linear.app/gmx-io/issue/TRD-92/support-solana-wallets-and-asset-transfers) | In Progress | Sulliven An | Support Solana wallets and asset transfers |
| [TRD-72](https://linear.app/gmx-io/issue/TRD-72/build-check-and-send-solana-order-transactions-with-the-gmsol-sdk) | In Review | kenny | Build, check and send Solana order transactions with the gmsol SDK |
| [TRD-213](https://linear.app/gmx-io/issue/TRD-213/send-and-receive-sol-and-spl-tokens-from-the-solana-wallet) | In Progress | Sulliven An | Send and receive SOL and SPL tokens from the Solana wallet |
| [TRD-110](https://linear.app/gmx-io/issue/TRD-110/support-solana-swap-in-gmx) | In Progress | Sulliven An | Support Solana Swap in GMX |
| [TRD-158](https://linear.app/gmx-io/issue/TRD-158/block-solana-perpetual-order-and-collateral-actions-when-the-wallet) | In Progress | kenny | Block Solana perpetual order and collateral actions when the wallet lacks SOL for gas |
| [TRD-83](https://linear.app/gmx-io/issue/TRD-83/adapt-solana-position-and-order-actions-to-gmx) | In Review | Sulliven An | Adapt Solana Position and Order Actions to GMX |
| [TRD-91](https://linear.app/gmx-io/issue/TRD-91/support-the-solana-net-rate-chart-in-gmx) | In Review | Rainer | Support the Solana Net Rate Chart in GMX |
| [TRD-223](https://linear.app/gmx-io/issue/TRD-223/move-the-solana-transaction-core-into-the-sdk) | Triage | 未分配 | Move the Solana transaction core into the SDK |
| [DES-90](https://linear.app/gmx-io/issue/DES-90/design-the-solana-referrals-page-in-gmx) | In Progress | Pasha | Design the Solana Referrals Page in GMX |
| [DES-89](https://linear.app/gmx-io/issue/DES-89/design-the-solana-gt-points-page) | In Progress | Pasha | Design the Solana GT Points Page |
| [DES-88](https://linear.app/gmx-io/issue/DES-88/design-the-solana-earn-page-in-gmx) | In Progress | Pasha | Design the Solana Earn Page in GMX |
| [DES-65](https://linear.app/gmx-io/issue/DES-65/design-the-unified-gmx-trade-interface-and-network-specific-flows) | Backlog | Pasha | Design the unified GMX Trade interface and network-specific flows |

## 已完成及范围去重

### Cycle 2清单与时间线的差异复核（2026-12-01）

对照实时读取的Cycle 1/2 planning文档（均最后更新11月15日）、TRD-101（11月27日）、TRD-70、DES-65和TRD-119，以及用户提供的Divhead最新更新：之前Cycle 2 issue字段清单没有漏掉该查询返回的条目，但它不是完整发布工作清单。遗漏展开的内容包括：119关闭为Duplicate后仍由101承接的本地化；Design团队DES-65的共享桌面/移动验收及VOB/history已接受决策；四钱包、切网换账户/深链、拒签/失败/未知结果、恢复、交易后刷新和EVM回归的组合验收；108受控开仓附TP/SL→改单→平仓逐步minContextSlot及消费者sign-off；107实际容量/新鲜度/恢复；release同步、依赖PR合入后的组合复验；公开前责任人/监控/回滚确认及11–14日观察。它们大多已有101/70/72/78/83/84/92/107/108/109等归属，不应全部重复新建需求，也不能从没有独立cycle行推断可省略。

70标题摘要还未展开支付币到抵押币兑换、最大杠杆一致性、千倍币价格转换、simulate_order对照、GT VIP/Rewards及Collateral Spread产品确认等AC；本轮没有审代码确认哪些未实现，记录为验收覆盖检查，不能宣称新增缺陷。TRD-101未排入当前Cycle 2返回清单，DES-65属Design；这是查询覆盖边界而非不存在任务。

时间线仍为12月4日实现收口、7–9日验收/阻断修复、10日验收后公开、11–14日监控。用户转述Divhead确认11月30日里程碑已错过、12月10日以本周启动测试为条件；不把原计划写成已完成。当前Cycle 2含91/110/213/116/222，但101仍将相关产品置于After trading，周期归属不自动扩大12月10日首发范围；新版排期若要改变首发范围需明确记录。旧planning的83未分配/Todo、119待开工及FESOL-114仍旧团队等表述已失效，按当前需求接续158/222；INF-4的standby/消除全部重启503不自动扩大为首发门槛，107约定恢复验收仍保留。未修改Linear/计划或新建需求。

Linear Done共38条，包含网络/隔离、钱包连接和余额、市场/图表、SDK数学与构建、API读取、导航及提前联调等。历史原型94/95/96/133/134/135及范围决策132的Done不能等同当前产品整体验收；父子任务与重做成果也不重复计量。准确逐条状态如下。

- Done: TRD-142, TRD-85, TRD-99, TRD-100, TRD-98, TRD-77, TRD-93, TRD-80, TRD-63, TRD-65, TRD-75, TRD-102, TRD-136, TRD-121, TRD-120, TRD-97, TRD-64, TRD-127, TRD-105, TRD-106, TRD-129, TRD-135, TRD-134, TRD-133, TRD-132, TRD-131, TRD-130, TRD-128, TRD-126, TRD-125, TRD-124, TRD-123, TRD-122, TRD-96, TRD-95, TRD-94, TRD-86, TRD-71.
- Duplicate: TRD-119, TRD-112, TRD-111, FESOL-114, TRD-62, TRD-104, TRD-103, TRD-81, TRD-76, TRD-67, FESOL-23, FESOL-22.
- Canceled: FESOL-4, FESOL-1, FESOL-79, FESOL-9, FESOL-2, DES-66.

## 覆盖与未验证边界

在线release=fc52c146e069f2fa16942bb187748cc85613858b；API main=3824f45b0f698fb327f700ef191043b634e6e7d3。分页枚举interface 324、API 294、ADRs 21、协议49、SQD3、个人镜像24个分支；读取前端最近200个PR和API最近100个PR，未穷举全部历史PR，也未逐一审查所有分支代码。源码定向读取3337 sender、3377 routing、3378 transfer、release features、最新ADR-0015和Pools本地新版；其余合入成果复用既有来源与当前PR列表，不作完整代码审计。

项目89项完整正文/关系已取得；补读101/107/108/109/116/269/158/110/213评论，均已到末页。跨团队关键词搜索包含外部报告、EVM GT代理和审计事项，只将明确相关项作为前置/背景；未把这些相邻项目全部扩入前端迁移分母。没有独立重新执行API负载/生产部署、构建、测试、浏览器、链上签名或广播，没有修改Linear或发消息。

原始证据保存在忽略目录.local/solana-progress/20261201-current/，本轮为需求现状核对，未形成完整工作量评估，不更新完整评估latest指针。相对11月28日新增确认：Swap/收发PR、384合入、3335新head、116新版现场及269拆分；区分实际开发、范围重排和旧正文修正。

中文现状：基础能力已合入，交易主线待review、合并及组合验收；Swap、收发和Pools在推进，完整迁移仍有后续产品与数据前置。12月10日是验收后的计划目标，本轮不提供未经充分取证的工作量百分比。

English status: The foundations are merged. The core trading flow still needs review, merging and integrated acceptance. Swap, transfers and Pools are progressing, while the full migration still includes follow-up products and data prerequisites. December 10 remains a planned target subject to acceptance. This review does not provide a workload percentage without sufficient evidence.
