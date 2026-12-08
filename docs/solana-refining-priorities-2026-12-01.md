# Solana 后续 refining 与团队介入建议（2026-12-01 15:10，北京时间）

后继重评见[2026-12-08 Cycle 3 候选建议](solana-cycle-3-candidates-2026-12-08.md)：269已排入Cycle 3；114因详细方案/局部后端依赖收敛升为新增实施首选；151已进入交付，210已有3442，不再重复新开。本文件保留当时事实与排序。

本轮目标是为团队建立可并行接续的需求队列，当前 Pools/TRD-116 已由 Kenny 推进；本表不是实施就绪或首发承诺。首选 TRD-269：独立数据/计算契约工作可与 Pools 主线并行，并被 Earn 复用；TRD-89 与151因允许同EVM路径直连SQD而应重新评估，不再沿用全面禁止旧SQD的历史排序。建议首轮269、89、151，并由原负责人先核验210配置；117跨团队前置同步启动，不等待前端开发排到它。

## 范围与版本

实时读取Unification项目全部89项（76条Trading，无下一页），排除Canceled/Duplicate、Done、普通Ecosystem207、旧项目需求及已有交付队列。11个候选/关键协调项完整正文、关系、评论已读，评论均无下一页。已在推进的116/110/213/91/158/222和交易3337/3335不重复认领；118及223归Divhead/后端或架构协调，不作为新增前端实施候选。

线上基线：frontend release `fc52c146e069f2fa16942bb187748cc85613858b`；API main `ad6e719d07ac682c217bdc17c736eb0ed2edec55`；SQD main `554923b113f1209f4e9a9d4c2df4a96222d1b3bb`。只经GitHub API读固定源码，未fetch/pull或移动checkout/gitlink。原始只读响应在忽略目录 `.local/refining-20261201/`。

## 推荐顺序与可分工成果

| 顺序 | 需求 / 当前负责人状态 | 完整工作与现在值得介入的原因 | 本轮refining具体产出 | 开发/验收边界 |
| --- | --- | --- | --- | --- |
| 1 | [TRD-269 Pools历史指标与质押收益](https://linear.app/gmx-io/issue/TRD-269)；Refining/未分配 | Fee APY、performance、GM Price、GM/GLV Fee APR及GM累计/7d/365d费用；已从116拆出且不阻塞116，直接复用到Earn | 前端+数据侧逐指标列出来源/字段/精度/时间窗/费用与基准定义/缺失状态；先对账Fee APR真实GM/GLV样本；明确质押期间收益归属与API负责人 | APR可先适配/对账；APY/performance/用户收益已查路径404，完整实施仍缺契约；不将真实GLV Price或当前总持仓重复搬入269 |
| 2 | [TRD-89 Trades历史](https://linear.app/gmx-io/issue/TRD-89)；Refining/未分配/High | 共享Trades全部事件、过滤分页导出、单仓生命周期；有真实SQD事件，可尽早确认历史缺口 | 事件覆盖矩阵：开/加/减/平/清算/保证金/建改撤单；按GMX定义对账Price/RPNL/Fees/impact/VIP折扣；确定跨来源稳定排序、去重、游标、生命周期键和真实样本 | EVM共享历史直连SQD，可按用户许可研究Solana直连；样本存在不证明事件完整/历史折扣可还原，未证明缺失前不自动要求新API；个人历史不受DES-65市场面板争议取消 |
| 3 | [TRD-151 Support Chat](https://linear.app/gmx-io/issue/TRD-151)；Refining/Kenny（15:53复查；此前未分配） | 共享Intercom、网络钱包属性、volume/Tier、失败诊断；现有基础可复用，较少业务页面冲突 | 核实累计/滚动30天volume和Tier规则、精度、范围及数据缺失；确定钱包/网络切换和会话延续；定义失败时快照、拒签排除、去重、不明结果语义，给出Intercom验收环境/负责人 | EVM对应volume目前直查SQD，可按同路径原则研究；不能把“必须另建GMX volume API”当既定前置，也不能用gtRank/0替代Tier；完整交付须真实Intercom验收，交易错误接3337 |
| 4 | [TRD-210 Privy embedded钱包](https://linear.app/gmx-io/issue/TRD-210)；Backlog/Sulliven/High | 现有Privy/钱包会话/资产展示与3378可复用，较接近可形成开发切片 | 原负责人确认当前Privy app/订阅/登录方式的Solana能力，定义selected-wallet身份和签名契约、刷新恢复/显式断开/失败重试矩阵；列出与3378共享部分 | 未核验配置不等于无权限；不另写收发币；由Sulliven协调调查与接续，不擅自转派；真实登录/签名未验证 |
| 5 | [TRD-90 Claims](https://linear.app/gmx-io/issue/TRD-90)；Refining/未分配 | 自动funding结算+保留手动Settle/Claim、rebate实际可领与历史 | 拆清funding同额同动作与rebate accrued/claimable；核实5天规则、keeper授权、实际可领状态、来源/部署与历史覆盖；列交易参数、刷新和222 SOL保护接口 | 当前源码有rebate resolver不等于线上启用；本次公开SQD query字段未暴露对应rebate查询，需确认权威入口；五天经过不等于能领，不能强迫自动结算改为手动 |
| 6 | [TRD-114 Referrals](https://linear.app/gmx-io/issue/TRD-114)；Backlog/未分配 | 正式UI3226可承接；绑定/创建/链接和历史权益分层细化 | 对接正式UI字段；确认码创建/绑定规则与签名、GMX新链接和旧GMTrade链接归属；逐交易VIP+referral实际节省、奖励/额度/referees历史契约及样本 | 不能百分比直接相加或用当前VIP倒算历史；绑定/创建状态独立；先做静态协议/数据对账，不以UI完成替代业务完成 |
| 7 | [TRD-113 GT Points与Stake](https://linear.app/gmx-io/issue/TRD-113)；Backlog/未分配 | UI3220已有My/Global/Buyback/Stake；scope大，适合先拆读模型/动作/历史 | 盘点GT/VIP、全局排行与铸造、quota/buyback、租金回收、stake/claim/unstake和历史；明确链上参数/精度/批量部分失败/归属，复用116已验证质押持仓读取 | 116当前质押本金不证明GT奖励/解押/历史完成；独立receiver租金边界参考157，不把旧前端合并当新端验收；不同时堆全部动作 |
| 8 | [TRD-115 Earn](https://linear.app/gmx-io/issue/TRD-115)；Backlog/未分配 | UI3211可承接，聚合116/269/113读模型，提前定义可少返工 | Summary、GT、LP、My Assets和Discover每字段来源表；wallet+staked总额、unclaimed GT、LP lifetime+GT buyback去重；跨页导航与错误/缺失约定 | 复用统一数据不另建读模型；只有资产卡片不代表完整Earn；历史收益/GT统计未闭合不称可整页交付 |
| 9 | [TRD-117 TradFi](https://linear.app/gmx-io/issue/TRD-117)；Backlog/未分配 | 计划要求crypto首发后优先；前置跨keeper/API/产品，必须提前启动协调 | 27市场支持矩阵：V8/V11价格/历史、closed/off-hours状态和动作、SPCX例外、SDK/列表/mint映射、GMX域名条款；明确各方负责人和已完成证据 | 不把Arbitrum同symbol/V3当Solana执行价；本轮未实测27 feeds和链上状态，不断言全部仍缺；推荐现在协调，当前非整条前端ready |
| 10 | [TRD-69 上市日期](https://linear.app/gmx-io/issue/TRD-69)；Backlog/未分配 | 可由产品+数据+前端快速细化，低冲突 | 确认原始上市定义、pool到index映射、来源字段/单位/时区/历史覆盖、空值和交付归属 | 不用迁移/部署/首candle日期推断；未知不打New，非首发阻碍 |

## 关键核验

- release `useTradeHistory.ts` 的 `getSubsquidGraphClient → fetchRawTradeActions` 直接查询tradeActions；不能继续以“所有历史必须新增GMX API”排除89。线上Solana SQD introspection返回tradeEvents/orderRemoveds/createOrders/createOrderV2s/orderUpdateds/updateOrders等；实际查询2条tradeEvent、1条OrderRemoved和1条OrderUpdated成功，含position/order/价格/PnL/费用等字段。只证明该样本与查询存在，不是完整事件/历史生命周期验收。GT rewards仍不进入Trades/tooltips。
- 客服 `useSupportChat.ts → useIsLargeAccountVolumeStats`：release的volume reader从Arbitrum/Avalanche Subsquid直取accountStatById/periodAccountStats，再汇总14/30天和累计；Environment仍固定EVM、Solana入口暂隐藏。151评论的全面SQD禁止已过时；可调查对应Solana SQD聚合，但尚未证明其统计边界/30天覆盖/去重和Tier契约符合产品。
- API最新源码yield仍用requireAddress，apy/performance调用现有EVM market/glv服务；本轮Solana `/v1/apy?period=7d`、`/v1/performance/annualized?period=90d`、`/v1/yield/gm-user-earnings?account=11111111111111111111111111111111`均404。合法base58公开探测值非收益样本；404不证明所有可能数据服务不存在。269沿EVM API路径，不能将SQD许可扩大为绕过API。
- SQD最新源码保留TradeEvent before/after、PnL/fee、stake/unstake与rebate resolver；当前公开base endpoint introspection没有对应rebate查询。没有重复查询keeper私人仓库/部署，不把源码当生产claimable已就绪。最新fee view有版本/时间窗计算，不能仅复用旧记录断言质押归属肯定未修复；269需真实stake/unstake样本验证。
- 正式UI：[3211 Earn](https://github.com/gmx-io/gmx-interface/pull/3211) head `61a50ac83b83471406cecbef030008b66feeb2a8`；[3220 GT](https://github.com/gmx-io/gmx-interface/pull/3220) head `43319659dfbe5aca46655d40f3eff9bfcad1d74f`；[3226 Referrals](https://github.com/gmx-io/gmx-interface/pull/3226) head `d20fcb7494488192e713d3bdf48a1a8b991f44bd`，均OPEN/非Draft/release base/REVIEW_REQUIRED/MERGEABLE、七项返回checks成功；reviews为空、reviewThreads为空且无下一页，不代表已获功能/设计最终认可。读实际diff（3220大diff不可取，改读file patches）及固定hook：Earn gt/lp undefined、assets空，GT四块undefined且动作只toast，Referrals业务undefined、apply/create抛未接线。承接正式UI，不重写页面，不使用Tester冒充实现。
- 关键交易依赖3337仍OPEN/`8b7dbfc26c`/CONFLICTING；3377 `70b096c099`、3378 `051672df20`均OPEN/CONFLICTING/REVIEW_REQUIRED；现有工作按原负责人推进。frontend/API开放PR完整列表分别68/14条，未见89/90/269/151等专属交付PR；列表与编号搜索不证明没有本地/未发布工作。
- 210 release WalletProvider只有ethereum embedded创建配置，外部Solana connector存在；不能因为Privy已接外部钱包就认定embedded已实现或无需配置。
- TRD-223现Backlog/Divhead，正文明确3337及后续重构合并后再搬SDK；可先确认配置注入/可选peer/入口与bundle边界，不推荐现阶段另人并行搬迁校验代码。118为程序升级通知协调，保留Divhead归属。

## 本轮如何安排

建议三个并行成果：269的指标/收益契约与样本表，89的历史事件映射/缺口表，151的volume/Tier与失败诊断方案。可由前端分别牵头、请数据侧/产品定向确认，负责人由Kenny/团队决定，本轮不认领或发送消息。Sulliven继续110/213，210先做配置/登录能力调查，不新增一套transfer；117立即发起跨团队前置讨论（此为建议，尚未发送）。若需要接近实现的小项，可优先研究269 Fee APR切片或210能力验证，通过后再确定开发。

每条refining收尾应给出：完整范围保留、已具备来源/接口/正式UI、确切缺口与负责人、真实对账样本/验收场景、可独立实施的最小切片和剩余依赖。无需等3337合并才做上述只读/契约工作；真实交易和最终组合交付仍需核验依赖。没有承诺工期、改变cycle或删除AC。

## 相比上一轮与验证边界

上一轮[11月27实施候选](solana-readiness-2026-11-27.md)着重Kenny下一条可实施任务，158为首选；本轮任务是给团队找后续refining，116/110/213/91已推进，不重复推荐。新增269独立范围；SQD边界改变让89/151的数据调查优先上升。Earn/GT/Referrals UI heads已更新，仍不等于业务完成。

未核验Privy控制台/订阅、Intercom真实环境、27 TradFi feeds/法务确认、rebate keeper部署、所有索引历史覆盖，也未做完整协议审查。未运行测试/构建/浏览器、签名广播/部署、修改业务/Linear或发评论。新正式API/索引数据、产品范围/依赖变化、人员交接或真实样本对账可改变本排序。


状态补充（12月1日15:53）：TRD-151已分配Kenny，仍Refining，issue updatedAt为15:14；正文/评论及无硬阻塞关系不变。本轮未重新检索PR，不把assignee变化视为实施已经开始。
