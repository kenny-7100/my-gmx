# Solana Cycle 3 候选建议（2026-12-08）

后继整表重评：[2026-12-21 Cycle 4 排期建议](solana-cycle-4-candidates-2026-12-21.md)。下文为12/8历史记录。

用户随后调整了排期，当前Cycle 3已有11条Solana集成任务。最新清单与散落事项见[17:23之后的范围核查](solana-cycle-3-scope-audit-2026-12-08.md)；下文保留17:00–17:20的候选比较和当时状态，不再作为当前cycle字段快照。

本轮面向 Kenny 的 Solana 前端推进协调，寻找下一 cycle 值得实施的需求。**新增实施首选 TRD-114 Referrals；已经进入 Cycle 3 的 TRD-269 继续推进，但需同步安排数据侧交付；TRD-89 是下一项高价值候选，TRD-113 先提供共享读取切片，TRD-115 再承接聚合。** 这是候选和实施边界建议，不是整条需求已 ready 或一个 cycle 全部完成的承诺。

## 范围与实时状态

核验日期为 2026-12-08，北京时间约 17:00–17:20。Trading Cycle 3 的 ID 为 `cfd795ad-1e84-4f3b-bbda-335d224964b5`，时间为 **12 月 14 日 08:00 至 12 月 28 日 08:00（北京时间）**。按当前 `cycleId` 判断已排期范围；直接查询 Unification + Cycle 3，仅返回 **TRD-269**，Todo、8 points、未分配。其余下表是建议候选，不称已进入 Cycle 3。

全量读取当前 Trading / Unification 清单 82 项、Trading 团队两页共 299 项（均翻页结束），排除其他项目和历史 GMTrade / Planning Test 需求。候选及关键依赖 15 条补读完整正文、关系和全部评论：269、89、90、113、114、115、117、210、69、309、310、311、312、272、223。列表返回的截断正文不冒充每条完整需求深查；本轮深查集中于实际候选。

## 建议新增的实施队列

负责人列只沿用当前 Linear assignee；Sulliven 是 GT/Referrals/Earn 的 refining 跟进人，不据此把未分配实现任务写成其名下。UI PR 与业务 PR 分开说明。排名比较完整需求，实施切片不替代整条验收。

| 顺序 | 需求 | 当前状态 / 负责人 | 对应 PR | 建议与最小实施起点 | 完整交付限制 |
| --- | --- | --- | --- | --- | --- |
| 1 | [TRD-114 Referrals](https://linear.app/gmx-io/issue/TRD-114) | Refining / 未分配 | 正式 UI [#3226](https://github.com/gmx-io/gmx-interface/pull/3226)；未识别专属业务 PR | 新增实施首选。承接现有 UI，接读取/绑定/创建推荐码、新旧链接归属、交易量、奖励和 referees；复用 GT Store/holders hooks | 历史实际费用节省由309提供；GT共享读取由113提供；写入接3337并验收签名、模拟、确认和SOL检查。缺失只影响对应模块，不把整页全部等后端 |
| 2 | [TRD-89 Trades 历史](https://linear.app/gmx-io/issue/TRD-89) | Refining / 未分配 | 未识别专属业务 PR | 核心交易体验缺口，值得 Cycle 3 推进。先对齐事件覆盖与真实样本，再适配共享历史、筛选、分页、导出和单仓生命周期 | 需确认全部建改撤单/仓位/保证金/清算事件，以及历史 RPNL、Price、fee/impact/VIP 折扣；目前只验证原始事件可读，不能直接承诺完整历史验收 |
| 3 | [TRD-113 GT Points / Stake](https://linear.app/gmx-io/issue/TRD-113) | Refining / 未分配 | 正式 UI [#3220](https://github.com/gmx-io/gmx-interface/pull/3220)；未识别专属业务 PR | 先交付 GT余额/VIP、Store配置、holders、未领取staking GT及只读回购数据的共享 hooks，供114/115复用；复用116 staking decoder | 原生卖出310、新增质押311、每日累计铸造312各阻塞对应功能。Claim GT、Unstake、Claim Rent可独立开发，仍需交易验收；不建议在未收敛子任务前承诺整单Done |
| 4 | [TRD-115 Earn](https://linear.app/gmx-io/issue/TRD-115) | Refining / Sulliven An | 正式 UI [#3211](https://github.com/gmx-io/gmx-interface/pull/3211)；未识别专属业务 PR | 作为容量备选；现在可承接 UI、约定字段和loading/ready/N/A，组合116/269/113的数据 | 完整组合依赖上述生产者，缺失不填0、部分成功不算总额成功；不另造第三套GT/LP读取。UI误导空态仍有未解决review |
| 5 | [TRD-90 Claims](https://linear.app/gmx-io/issue/TRD-90) | Refining / 未分配 | 未识别专属业务 PR | 先核实 funding 手动 Settle/Claim 和 rebate 实际claimable的权威来源，取得真实验收样本后提高优先级 | 保留自动funding；5天经过不等于可领。keeper授权、可领状态、历史及生产启用未在本轮证明，不用已有resolver源码替代部署证据 |
| 6 | [TRD-117 TradFi](https://linear.app/gmx-io/issue/TRD-117) | Backlog / 未分配 | 未确认可覆盖整单的前端 PR | 现在启动跨团队前置协调；逐市场确认27项feed/历史、closed/off-hours动作、静态映射和GMX域名条款 | 本轮未验证27 feeds/keeper部署，不复制旧缺口为当前全部缺失，也不把同symbol的EVM价格当Solana执行价。前置收敛后可上调 |
| 7 | [TRD-69 上市日期](https://linear.app/gmx-io/issue/TRD-69) | Backlog / 未分配 | 未确认专属实现 PR | 小容量备选；先由产品/数据确认原始上市日期、pool到index映射、来源和覆盖，再接New/Recently Listed | 不用迁移时间、部署时间、首candle推断上市日期；没有权威来源时不能称可直接实现 |

## 已进入 Cycle 3：TRD-269

| 需求 | 当前状态 / 负责人 | PR | 建议 |
| --- | --- | --- | --- |
| [TRD-269 Pools历史指标与质押收益](https://linear.app/gmx-io/issue/TRD-269) | Todo / 未分配 / Cycle 3 / 8 points | 未识别专属业务 PR；关联基础 [TRD-116 / #3407](https://github.com/gmx-io/gmx-interface/pull/3407) | 保留为Cycle 3主线，前端可先做Fee APR历史适配/口径对账，数据侧同步补APY/performance/用户收益契约与staking归属；完整验收不是仅前端8点 |

已查线上 Solana `/v1/apy?period=7d`、`/v1/performance/annualized?period=90d`、`/v1/yield/gm-user-earnings?account=11111111111111111111111111111111` 均 HTTP404。地址是公开合法base58探测值，不是收益对账样本。`/swagger.json` HTTP200，仅列 rates、positions、orders、markets/config、markets/values、fee-discount。API main的Solana routes也未见对应历史指标契约。这证明已查路径仍不可直接接入，不证明所有服务/未发布分支不存在。

Pools最新固定head的 `GmsolPoolsDataProvider.tsx` 明确把APY、performance、snapshots、earnings留为 deferred/unknown；`SolanaPoolGraphs.tsx` 只接GLV Price历史，其余显示不可用。**GLV Price、当前wallet+staked持仓、存取款留116；GM Price、Fee APR/APY、performance与历史收益属269**，不重复实现。staking的累计/7d收益必须跨部分/全部解押、多position连续归属，365d估计则独立使用当前总持仓×7d APY。

269可开工的局部能力与完整实施条件分开：Fee APR可先适配，GM Price仍需同义定义；API指标需要数据侧契约/交付，历史收益需要真实staking连续归属样本及回填边界。当前Todo与blockedBy为空不构成这些已解决的证据。若数据侧无法同cycle承接，应优先增加114这类前端可推进范围更大的任务，不能用前端占位算269完成。

## 需要配套推进的后端子任务

以下均有Sulliven assignee，但API/索引实际承接人与资源需团队确认；不擅自转派Divhead。逐条计为依赖，不与父任务重复计算功能产出。

| 需求 | 当前状态 / 负责人 | PR | 影响与最小交付 |
| --- | --- | --- | --- |
| [TRD-309 历史费用节省](https://linear.app/gmx-io/issue/TRD-309) | Backlog / Sulliven An | 未识别专项 PR | 优先配套114；按交易当时VIP+referral实际折扣聚合，不能当前VIP倒算；仅阻塞fees-saved曲线 |
| [TRD-310 原生GT卖出](https://linear.app/gmx-io/issue/TRD-310) | Refining / Sulliven An | 未识别专项 PR | 113 Sell GT的prepare/submit及keeper构造/共同签名；不能用EVM代理回购替代 |
| [TRD-311 新增GM/GLV质押](https://linear.app/gmx-io/issue/TRD-311) | Refining / Sulliven An | 未识别专项 PR | 113新stake所需prepare/complete/status、服务端定价和签名；不阻塞所有读取/Claim GT/Unstake |
| [TRD-312 每日GT铸造历史](https://linear.app/gmx-io/issue/TRD-312) | Refining / Sulliven An | 未识别专项 PR | 113每日累计铸造图的数据聚合；其他My/Global当前数据可先接RPC/SQD |

## 当前交付队列与排除项

Cycle 2的review和验收工作仍消耗团队容量。116/#3407、158/#3424、72/70/78/83/84/#3337、110/#3377、213/#3378、91/#3362、151/#3427、305均已有工作推进，不当作无人接手的新任务；92为父任务。107/108/109为Divhead当前基础/服务工作，作为依赖协调。

| 需求 | 当前状态 / 负责人 | PR | 本轮判断 |
| --- | --- | --- | --- |
| [TRD-210 embedded钱包](https://linear.app/gmx-io/issue/TRD-210) | In Progress / Sulliven An / 当前无cycle | [#3442](https://github.com/gmx-io/gmx-interface/pull/3442) OPEN | 相比今日早前已出现专属PR；不再推荐为新开任务。需要协调收尾/是否带入Cycle 3，实际双链登录/签名未验收 |
| [TRD-223 SDK交易核心迁移](https://linear.app/gmx-io/issue/TRD-223) | Backlog / Divhead | 前置 [#3337](https://github.com/gmx-io/gmx-interface/pull/3337) | 正文要求3337及后续重构后处理，不建议另一人此时并行搬迁交易核心 |
| [TRD-272 客服增强评估](https://linear.app/gmx-io/issue/TRD-272) | Backlog / 未分配 | 无已确认实施 PR | 明确是否实施待定；先做收益/范围决定，不自动加入实施承诺 |
| [TRD-118 协议升级通知协调](https://linear.app/gmx-io/issue/TRD-118) | Backlog / Divhead | 不适用 | 非本轮新增前端业务候选 |
| [TRD-222 非perp SOL保护](https://linear.app/gmx-io/issue/TRD-222) | Canceled / kenny | 不另建PR | 用户已撤销，保护分别留在Pools/Swap/Transfer/Claims/GT/Referrals，不重新推荐统一issue |

## PR、代码与查询证据

上游frontend release为 `d5a00deb048a319d2da2d095fda351dcbf14bb86`，API main为 `ad06a95a514588d45dff36aa457ac6395c6014d9`，SQD main为 `554923b113f1209f4e9a9d4c2df4a96222d1b3bb`。通过GitHub API读取固定源码/完整tree，未fetch/pull或移动子仓库。

| PR | 固定head | 状态/审查/检查与实际边界 |
| --- | --- | --- |
| [#3226 Referrals UI](https://github.com/gmx-io/gmx-interface/pull/3226) | `d20fcb7494488192e713d3bdf48a1a8b991f44bd` | OPEN/非Draft/release/CONFLICTING/REVIEW_REQUIRED，7项返回检查成功；reviews/threads为空。与12月1日同head，复用已读diff/hook：业务数据为空，创建/绑定未接线 |
| [#3220 GT UI](https://github.com/gmx-io/gmx-interface/pull/3220) | `43319659dfbe5aca46655d40f3eff9bfcad1d74f` | OPEN/非Draft/release/CONFLICTING/REVIEW_REQUIRED，7项成功；reviews/threads为空。同head，四块业务undefined、交易确认toast不等于真实交易 |
| [#3211 Earn UI](https://github.com/gmx-io/gmx-interface/pull/3211) | `61a50ac83b83471406cecbef030008b66feeb2a8` | OPEN/非Draft/release/CONFLICTING/REVIEW_REQUIRED，7项成功；1条未解决当前review：余额未知时不能显示No GM or GLV。数据hook同head仍未接业务 |
| [#3407 Pools](https://github.com/gmx-io/gmx-interface/pull/3407) | `00d6f96bd2a01a7800e3fdbd79bfa766fe390fa6` | OPEN/Draft/release/REVIEW_REQUIRED，返回2项预览成功，不代表完整CI；Divhead曾指出pending recovery/与3337组合/多交易准备复杂度，作者正文报告已修部分，仍列release冲突、组合验证和其他收尾。未独立验收修复；不得称116已完成 |
| [#3337 交易主线](https://github.com/gmx-io/gmx-interface/pull/3337) | `5f06b9af625e4f865186cc5fedd3d44d6abf01be` | OPEN/非Draft/release/MERGEABLE/REVIEW_REQUIRED；检查有进行中/跳过/成功，非全绿结论。读取发送代码存在session/模拟/签名/确认保护；新动作仍需适配，不推断可不经接线直接调用perp sender |
| [#3442 embedded钱包](https://github.com/gmx-io/gmx-interface/pull/3442) | `379f8d411fb9cee436e158e56b3912d097e0ddf4` | OPEN/非Draft/release/CONFLICTING/REVIEW_REQUIRED，返回2项预览成功、无正文/reviews/threads；读取WalletProvider出现Solana登录意图/双链会话配置。不是只凭标题认定已完成embedded |

三条正式UI仍开放，未进入release；早期开放列表未显示它们不足以判断已合并，已分别直接查询确认。Tester不作实现或可合并证据。PR threads分页均已结束。编号检索加开放PR标题/分支/父子范围交叉检查，未识别89/269/90/113/114/115/309–312专属业务PR；269命中3407只是拆分说明。结论不覆盖未发布工作。

共享历史的[release代码](https://github.com/gmx-io/gmx-interface/blob/d5a00deb048a319d2da2d095fda351dcbf14bb86/src/domain/synthetics/tradeHistory/useTradeHistory.ts) 仍走 `getSubsquidGraphClient → fetchRawTradeActions`；[client](https://github.com/gmx-io/gmx-interface/blob/d5a00deb048a319d2da2d095fda351dcbf14bb86/src/lib/indexers/clients.ts) 在Solana选中时返回null，尚无Solana共享历史适配。公开Solana SQD本轮查询 `tradeEvents` 2条、`orderRemoveds` 1条、`orderUpdateds` 1条无GraphQL errors，最新tradeEvent时间为12月8日08:57:31Z。仅证明样本查询存在，不证明事件全集/费用语义/稳定分页/生命周期可验收。

允许同EVM路径直连SQD，不再套用“全禁旧SQD”。269中API-backed指标继续通过GMX API；旧Web backend、Marin或stake服务源码仅作迁移参考，不自动成为前端长期依赖。

## 建议的周期承诺与验收

Cycle 3首先给当前review/验收收尾留容量；保留269，新增114为实施首选，并让113共享读取作为其明确前置切片。若仍有实施容量，再选89；115作为生产者到位后的聚合备选。309建议与114同步安排；310/311/312先确认实际API承接和契约，不把“全GT”一次压入周期。没有成员容量/数据侧承诺证据，不能据此认定这组工作都能在两周内Done。

114的最小可核验交付是：真实推荐码读取/创建/绑定、链接预填与钱包网络隔离、交易量/奖励/referees，复用单一GT hooks；完整验收再覆盖历史费用节省、holders、写交易成功/拒签/失败/未知结果和刷新。309缺失时仅相应曲线不可用，不缩减原AC或宣称整条完成。代码可开发不要求先合入全部前置；可在需求分支精确集成固定UI/#3337前置，但上游合并、域名重定向和真实钱包交易分别验证。

89在开写主要页面前应有GM/GLV无关的真实交易生命周期样本：同market/direction平仓后重新开仓不会混合；Price/RPNL/fee/impact/VIP按历史值对账，包含取消/更新/清算及过滤分页导出。DES-65争议只影响对应市场面板，不能取消个人历史。GT rewards不进入Trades。

会改变建议的条件：269数据契约和连续收益真实样本到位则提高完整实施确定性；309/GT共享读取无法交付则降低114完整验收预期；89事件/生命周期矩阵确认完整则可升为核心交易首选；TradFi外部矩阵到位则重新比较。未知配置/权限不等于已确认缺失。

本轮只读Linear/GitHub/公开API/SQD及维护知识，未改Linear、认领任务、发消息、修改业务、运行构建/产品测试、操作钱包或部署。原始响应保留在忽略目录 `.local/cycle3-recommend-20261208/`，本报告保存可接续的证据与限制。
