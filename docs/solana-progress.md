# Solana 迁移实际进度评估

本流程于 2026-10-24 经用户确认，入口为 [gmx-solana-progress](../.agents/skills/gmx-solana-progress/SKILL.md)。目标是评估实际完成的迁移工作量，结合实时 Linear 与多个仓库的真实代码提供两个进度口径，并输出可直接使用的中英文简述。

## Unification 当前状态（2026-12-29）

**同日后续更正：** 用户补充聊天截图，Qwinn 已报告 `solana enabled in prod`，并请 Rainer 做生产基本测试；Rainer 随后回复 `Everything looks good from my side`。因此下方仅依赖 TRD-101/INF-229 旧记录的 OFF 判断不能继续作为当前开放状态。当前证据应表述为“团队聊天已报告生产开启及基本测试正常；具体启用时间、live flag 与完整验收范围未独立核实”。截图没有日期，不能编造开放时间。公开 ui-flags 主/备用入口本轮均 HTTP 403，不能据此认定 OFF。新发现、对应三项问题和源码核对见 [TRD-464](issues/TRD-464.md)。

北京时间约 13:30，只读核对 Unification 项目全部 119 条正文、状态、负责人、标签、父项、关系与已关联 PR（50+50+19，无下一页；含 8 Canceled、12 Duplicate，以及 TRD-207 普通维护和 TRD-365 EVM 范围，不能按条数算迁移完成率）。定向补读 TRD-101/410/411/449/448/456/468、INF-229 评论与关系，读取前端 12 月 7 日以来更新的 172 条 PR、API 47 条 PR（各少于请求上限），核对主要交付 PR 当前 head/checks/review/base。前端在线 release 为 `5f018d26f84787e7915b5000f8f9069ec9d4d020`。本轮是现状续核，未穷举多仓全部分支、重新审计代码或建立工作量权重，不给两个迁移口径的无依据百分比，不更新完整评估 latest。

- 阶段：核心 Trade 已交付，首个公开 beta 仍在安全、数据与组合验收收口。Release 141 #3542 已于 12 月 24 日合 master；TRD-101 记载 Tim 报告当日 17:46 UTC 生产部署。最新 12 月 28 日 17:00 UTC 评论仍要求 public discovery OFF，未批准新上线日期。该记录不是本轮直接读取生产 flag 的证明。
- 已合入：核心交易 #3337、Swap #3377/#3494/#3504、routed margin #3466、Trades #3468、自动 funding Claims #3464、precision/recovery #3463、Net Rate #3362、fee/rent #3520、早期 TP/SL #3522/#3524。Linear 中多个已合 PR 仍 Ready to Merge/In Review；按 GitHub 区分交付，不将滞后的 issue 状态视为代码未合入，也不把 merge 当最终验收。
- 最新安全/兼容收口：Kenny 的 TRD-449 hotfix #3554 于 12 月 28 日 11:18 UTC 合 master，经 #3559 于 15:39 UTC 同步 release，部署与最终组合 QA 未建立；issue 当前 In Review / Kenny。Sulliven 的 TRD-448/#3556 仍 OPEN / REVIEW_REQUIRED、当前检查成功。新增 TRD-468 / Qwinn：12 月 28 日生产场景中钱包提高 compute budget 导致签名校验拒绝，未广播、未移动资金；hotfix #3562 当前 OPEN / REVIEW_REQUIRED、检查成功，真实开平仓与 SOL+TP/SL 验收未确认。
- API：TRD-456 已 Done，Store v0.12.0 decoder #448 于 12 月 28 日 12:47 UTC 合 main；当前 serving revision/rollout receipt 仍未确立。TRD-463 / Tim 的 index reconciliation #449 仍 OPEN / REVIEW_REQUIRED，两个测试检查成功、OpenTofu Plan WAITING。277 个订单与 453 个持仓的历史链/索引比对发现一个已关闭订单仍返回；根因推断与恢复验收分开。
- TRD-411 / Divhead 最新被动生产样本为 UTC 12 月 27 日 12:05 至 28 日 12:05：config p95 68.90 ms（5847）、values 84.28（3075）、orders 74.45（764）、positions 550.14（417）、fee discount 65.77（212），对应目标 50/50/50/300/1500 ms，四路未达标。index age 最大 11.863 s，1440 个分钟桶中一个超过 10 s；exact 429 系列和 refresh failure 系列缺失不等于零。服务版本未独立确认，TRD-107/108/109/409/411 仍开放；TRD-465 跟进隔离的离线优化，不把实验结果说成生产改善。
- TRD-410 当前 Done / Rainer，但正文仍有 pending QA receipt，评论为空，本轮未取得逐签名/slot/≤3 秒及旧 TP/SL 清除明细；不能仅据状态称最终组合验收完成。公开开启还需明确发现关闭、交易关闭和 keeper 不可用时，已记忆与全新会话的同钱包管理/退出路径，以及产品范围和技术 sign-off。
- 独立模块：Pools #3407 仍 Draft、有 release 冲突且 Lint/Types/Tests 失败；TRD-269 #3443 合入的是 Pools 分支，不是 release。headline Store TVL 依赖 API #326（仍 OPEN），Performance 与 staking-aware earnings 继续按 TRD-269 收尾。GT #3496、Referrals #3497、GT history #3498 均 OPEN / REVIEW_REQUIRED、有 release 冲突；不以 CI 成功当最终接入/验收完成。收发 #3378 有冲突及 CHANGES_REQUESTED，Privy #3442 有冲突，客服 #3427 仍待 review。
- 完整迁移仍含 Earn TRD-115（Refining、设计 DES-88 当前 In Progress）、手动 funding/rebate claims TRD-381/444、Trades 延后范围 TRD-397（订单活动、CSV、历史 VIP 折扣）、GT 回购/质押/折扣历史的成对 API/前端工作，以及 TradFi TRD-117/433。是否属于首 beta 按产品确认，不将这些工作默认为首发阻塞或永久删去。

关键来源：[交易计划与最新协调评论](https://linear.app/gmx-io/issue/TRD-101/solana-trading-plan#comment-3d4dd8cf)、[生产指标](https://linear.app/gmx-io/issue/TRD-411/capture-current-solana-api-production-metrics-for-acceptance)、[钱包 hotfix](https://github.com/gmx-io/gmx-interface/pull/3562)、[TP/SL hotfix](https://github.com/gmx-io/gmx-interface/pull/3554)、[API decoder](https://github.com/gmx-io/gmx-api/pull/448)、[索引恢复](https://github.com/gmx-io/gmx-api/pull/449)、[Pools](https://github.com/gmx-io/gmx-interface/pull/3407)。未执行测试、构建、浏览器、交易、部署、生产探测或 Linear 写入；当前业务目录两份既有 dirty issue 记录未改动。

### 昨日讨论的 Sulliven 两个 PR 续核（2026-12-29 约 13:30 北京时间）

从 12 月 28 日「查看 Sulliven 最新两个 PR」原对话确认，用户当时询问 Qwinn review、组内互审、Rainer QA 和 hotfix 协助，明确指 #3556 与 #3547，不将所有 Sulliven 开放 PR 混为同一批。只读 GitHub 回查：

- [#3547 Depth 图](https://github.com/gmx-io/gmx-interface/pull/3547)：OPEN，release，head `15ea0ebbc43d202e8fce2a634e2447c9f91ff853`，APPROVED / MERGEABLE / CLEAN，七项检查成功。Qwinn 于 UTC 12 月 28 日 11:01（北京时间 19:01）批准；此前 oracle price 被横轴裁掉的意见，作者已回复加入 oracle price 与 10% padding、补测试。线程仍未 resolve，但 approval 已存在，不称无人 review 或仍等待首次批准。尚未合并，不证明 hotfix 发布；作者回复仍明确未手工验证 desktop/390px。
- [#3556 TRD-448](https://github.com/gmx-io/gmx-interface/pull/3556)：OPEN，release，head `7a85ebb921dc96da5baa46b23ea1ef6dcc2d0bb1`，REVIEW_REQUIRED / MERGEABLE / BLOCKED，七项检查成功，组件报告北京时间今天 10:44 更新。Qwinn 已多轮 COMMENTED，最近 UTC 12 月 28 日 16:07 指出跨页签查询失败/落后节点空响应被误判 SL 未创建，可能诱导重复签 SL；作者 UTC 12 月 29 日 01:58（北京时间 09:58）[回复](https://github.com/gmx-io/gmx-interface/pull/3556#discussion_r5080971046)已区分 yes/no/unknown，未知时提示 may not have been sent。该回复是作者修复说明，不是本轮独立代码/实链复验；仍无 Approve，8 个线程均 unresolved（当前均 outdated），待 reviewer 复核，不能仅因未 resolve 断言八个问题仍存在。

本轮仅查询状态与讨论，未执行代码 review、测试、QA、合并或发布，也未代发昨日拟议文本。

## 当前与下一个 cycle 现状（2026-12-28）

角色：只读 cycle / 交付状态调研，未执行完整迁移工作量评估。北京时间约 13:40，官方 MCP 枚举 [Trading Cycle 4](https://linear.app/gmx-io/team/TRD/cycle/4) 全部 102 条（50+50+2，无下一页）、[Cycle 5](https://linear.app/gmx-io/team/TRD/cycle/5) 全部 3 条，以及 Unification 全部 116 条项目元数据（50+50+16，无下一页，含设计、历史重复/取消及非迁移项）。不把项目总量或 cycle 指标当迁移完成率，不更新完整评估 latest。

- Cycle 4：UTC 2026-12-28 00:00 至 2027-01-11 00:00；In Review 29、Todo 31、In Progress 18、In Test 8、Ready to Merge 15、Duplicate 1。Unification 项目其中 43 条（11 Review、11 Todo、7 Progress、13 Ready、1 Test），包含聚合/拆分，不能相加估算工作量。Kenny 当前 cycle assignee 共 18 条，含旧 GMTrade 的 TRD-157，不能全部算新架构迁移。
- Cycle 5：UTC 2027-01-11 至 01-25，仅 [TRD-446](https://linear.app/gmx-io/issue/TRD-446) API 2.2.1 数学、[TRD-370](https://linear.app/gmx-io/issue/TRD-370) One-Click Re-sign 保留 TP/SL 输入、[TRD-369](https://linear.app/gmx-io/issue/TRD-369) TWAP 取消竞态，三条 assignee 均 Qwinn、Todo、无关联 PR。370/369 正文 Owner Tano 与 assignee 不同，报告沿用 assignee。没有 Unification 项目任务被排进 Cycle 5，不能把下轮候选说成已批准排期。
- 核心 Trade [#3337](https://github.com/gmx-io/gmx-interface/pull/3337) 已于 12 月 14 日合 release；[Release 141 #3542](https://github.com/gmx-io/gmx-interface/pull/3542) 于 12 月 24 日合 master。实时 TRD-101 记录生产 behind flags，公开入口曾短暂 ON 后 OFF、未批准新公开日期。Trades [#3468](https://github.com/gmx-io/gmx-interface/pull/3468)、Funding [#3464](https://github.com/gmx-io/gmx-interface/pull/3464)、精度/恢复 [#3463](https://github.com/gmx-io/gmx-interface/pull/3463)、路由付款 [#3466](https://github.com/gmx-io/gmx-interface/pull/3466)、限价 [#3516](https://github.com/gmx-io/gmx-interface/pull/3516)、全仓 TP/SL [#3524](https://github.com/gmx-io/gmx-interface/pull/3524) 已合入；Linear 多项仍 Review/Ready，不等于尚未开发，也不等于最终验收完成。
- 首发门槛：[TRD-449](https://linear.app/gmx-io/issue/TRD-449) In Test / assignee 空；release [#3546](https://github.com/gmx-io/gmx-interface/pull/3546) 与 master hotfix [#3554](https://github.com/gmx-io/gmx-interface/pull/3554) 均 Open、Approved、Mergeable，尚未合并。新旧订单、支持的 collateral 与组合 TP/SL QA 以原 issue/计划边界接续，不能将窄修复扩大为所有存量单已安全。TRD-410/Rainer 仍 In Test，需确切部署身份下交易后首次 minContextSlot 读取、3 秒目标与关仓旧 triggers 消失证据；TRD-411/Divhead 仍 In Progress，需真实 serving revision/traffic 和完整可比 24 小时窗口。
- API 新正确性问题：[TRD-463](https://linear.app/gmx-io/issue/TRD-463)/Tim In Progress，12 月 25 日链上比对 277 orders / 453 positions 留 1 个已关闭订单仍返回；原因归属未完全证实。[API #449](https://github.com/gmx-io/gmx-api/pull/449) Open、Review Required。Store v0.12.0 兼容 [TRD-456](https://linear.app/gmx-io/issue/TRD-456)/Tim Ready，[API #448](https://github.com/gmx-io/gmx-api/pull/448) Open、Approved。两者均未合并。API 141 [#446](https://github.com/gmx-io/gmx-api/pull/446) 已合 main，不代表上述后续问题或完整验收闭合。
- Pools [#3407](https://github.com/gmx-io/gmx-interface/pull/3407) 当前 head 89a14457a5，Draft / Conflicting / Review Required，Linting, Type Checking, and Tests 失败；其余所见六检查成功。未读失败日志归因，不称业务测试失败。历史局部通过不能替代当前 release 组合。TRD-269 已 In Progress、assignee Kenny，旧文档 Todo/未分配只属历史。
- 其他待交付：Transfers [#3378](https://github.com/gmx-io/gmx-interface/pull/3378) Open / Changes Requested；Privy [#3442](https://github.com/gmx-io/gmx-interface/pull/3442)、Support [#3427](https://github.com/gmx-io/gmx-interface/pull/3427) Open / Review Required；GT [#3496](https://github.com/gmx-io/gmx-interface/pull/3496)、Referrals [#3497](https://github.com/gmx-io/gmx-interface/pull/3497)、GT minting [#3498](https://github.com/gmx-io/gmx-interface/pull/3498) Open。图表恢复 [#3528](https://github.com/gmx-io/gmx-interface/pull/3528) Open，虽 TRD-398 Ready，尚未合并。
- 排期接缝：当前 cycle 的 TRD-117/Kenny Todo 依赖 TRD-433/Sulliven Backlog、未排 cycle 的 27 TradFi 市场/执行一致 V8/V11 feed 与闭市状态 API；TRD-381/Sulliven Todo 的 rebate 路径依赖 TRD-444/Sulliven Backlog、未排 cycle，manual funding 可独立推进。TRD-345/Kenny Todo 依赖 TRD-309/Divhead Todo；TRD-343/Sulliven Todo 依赖 TRD-311/Divhead Todo；TRD-342/Sulliven Todo 依赖 TRD-310/Divhead Todo。Earn TRD-115/Kenny Refining、未排 cycle，设计 DES-88/Pasha In Progress；设计 #3211 曾合入后回退，不把它当当前可用 UI。TRD-397/Kenny Todo 是订单活动/全部 CSV/历史 VIP 折扣的确认后置；TRD-272/Kenny Todo 只是客服增强评估，未决定实施，不阻塞基础客服。

完整当前/下轮清单在本机忽略目录 .local/solana-progress/20261228-cycle-review.md。上述影响判断的结论保存本主题，普通列表扫描不逐条建 issue 档。只查询了相关元数据、关键正文/关系/评论及前端最近 100 / API 最近 60 PR 和定向旧 PR；未穷举所有仓库/分支、重跑产品测试、访问浏览器、生成生产负载、签名交易或核验当前线上 flags/指标。未修改 Linear、PR 或发布外部消息。下轮建议按首发门槛、当前待交付收尾、前后端成对排期排序；这是建议，不是批准的新计划。

## 两个口径与完成标准

| 口径 | 分母 | 含义 |
| --- | --- | --- |
| 现有需求范围进度 | 本轮 Linear 中全部有效迁移需求归并、去重后的工作量 | 已列出的迁移工作实际完成多少 |
| 完整迁移进度 | 按已确认完整迁移标准所需的全部工作量，包括未建单的必需缺口 | 距完整完成迁移还有多远 |

两者均为工作量估计，不按 Done 条数计算，不等同于上线就绪度或工期预测。现有需求范围不以 Trading（TRD）团队总数为分母：排除旧 `GMTrade` 维护需求，按实际范围纳入其他团队的迁移需求；项目与标签冲突按[查询规则](linear-requirements.md)处理。取消项不增加剩余工作，重复项归并；被新方案替代的旧代码，只计当前目标仍可复用的成果，不把历史投入当作完成量。

完整迁移的基准：在现有 GMX 架构和统一数据流下承接已约定的 Solana 产品能力，旧前端退出不再影响这些能力，并消除对旧后端的长期依赖。每轮依据用户确认、最新需求和架构决策形成带版本/日期的完成标准，不从旧前端功能清单自动推导必须迁移的全部功能。

按标准检查产品功能、数据与计算、钱包和交易、历史、必要的安全与错误恢复、状态隔离、EVM 兼容、部署监控及人工验收。Crypto-only 首发与完整迁移分开：TradFi 等已确认后续范围属于完整迁移时纳入；尚未确认的范围列为待确认项，不自作主张加入确定分母。只有影响口径且无法从现有证据确定的问题，才简短向用户澄清。

## 取证步骤与覆盖

### Linear

- 按 [gmx-linear-requirements](../.agents/skills/gmx-linear-requirements/SKILL.md) 同步全量并读取正文和状态。核对范围、验收条件、层级、拆分、取消、重复及旧方案；不能仅统计标题或状态。
- 沿迁移需求、项目及相关链接查询其他团队的 API、SDK、设计、协议和基础设施需求。工具仅覆盖 FESOL 时，使用可用的只读 Linear API/连接器补充；无法访问则明确覆盖缺口，不能宣称读完所有相关团队。
- 对影响范围、完成判断、验收结论或关键阻塞的条目实时补读评论和双向关系；不必重复抓取与结论无关的所有附件，但未读取的设计/附件影响验收时须保留缺口。

### GitHub、多个分支及本地代码

先按[参考仓库说明](solana-reference-repositories.md)建立本轮相关仓库清单。主前端、gmx-api 及实际涉及的 SDK、协议、架构和索引项目按需纳入；旧前端和旧后端用于行为对照，不能计作目标架构已完成。

1. 在线分页枚举相关仓库的分支、开放 PR 和相关已关闭/已合并 PR；记录仓库、remote、目标分支和分页覆盖。不能只搜索带 `solana` 的分支名或只看开放 PR。结合需求编号、旧编号、父子任务、正文链接、提交信息和改动路径识别关联工作。
2. 对识别出的所有相关分支/PR 核对 head SHA、base、实际代码和差异。多个 head 相同或共享实现可复用读取结果；无关分支记录排除依据，不逐行审查无关代码。相关分支未挂 PR 也要纳入，只有分支名、无法读代码的不能算已验证。
3. 在线确认上游目标分支的最新 SHA。主前端交付基线为 `release`；其他仓库按真实发布流程核实，不能一律假定也叫 `release`。本地 remote-tracking refs 不代表在线最新；优先用 GitHub CLI/API 读指定提交的文件和比较结果，不自动 fetch/pull 或改动分支。
4. 查看相关调用路径、共享状态入口、契约、未解决审查意见及最新 head 的 CI/自测证据，检查回退、后续修改和重复实现。需要判断具体正确性时按[编码与自审规范](coding-and-self-review.md)读取适用的 frontend@gmx-kits 细则；评估不是全仓库完整代码审计。
5. 只读检查本地工作区与相关本地分支，区分未提交、未推送、开放 PR、上游合并与部署状态。只有在目标架构可复用且有代码依据时，未交付实现才可计入开发成果；不把它表述为已经上线。
6. 按工作包核对 API 实际是样例还是真实链上数据、SDK/IDL/协议部署版本、必要配置和部署/人工验收记录。源码、CI 通过或 merged 均不能单独证明端到端能力可用；无权限查部署时明确未知，不发送交易或自行部署。

完整相关分支列表可能随查询变化，记录开始/结束时间。明确已访问和未访问的仓库、分支、PR、需求及部署边界；权限、分页或网络失败不能静默变成“没有相关工作”。

## 工作包、权重与完成量

建立互不重叠的工作包，而非给每条 issue 一票。可按网络与运行隔离、钱包资产、市场数据/API、共享交易状态、计算、下单和执行追踪、持仓管理、历史、Pools 及其他已确认产品能力组织；这只是归类示例，不是预设范围或固定权重。

每个工作包至少记录：

| 字段 | 内容 |
| --- | --- |
| 范围与归属 | 稳定工作包 ID、验收结果、对应需求、属于哪个分母，排除/归并原因 |
| 工作量 | 相对权重及依据：实现复杂度、改动面、跨仓库整合、验证和剩余交付工作；已有可靠 estimate 可参考但需校验一致性 |
| 实际成果 | 已完成的可复用子范围、代码/PR/提交链接，相关 base/head SHA |
| 交付与验收 | 未提交/未推送/PR 待合并/上游已合并/部署及真实验收证据分别记录 |
| 剩余与不确定性 | 尚缺实现、集成、审查修复、资源或验收；完成比例的低值/中心/高值及理由 |

父任务只作聚合，子项计量后不再重复计父任务；原需求与拆分切片按验收范围划分。多个分支的同一实现只计一次；互斥方案不能相加。即使 Done，存在实质缺口也按当前证据评估；即使 Todo，已有目标架构可复用代码也可计入有证据的完成量。

采用相对工作量单位，说明权重依据，不用行数、提交数、issue 数或消耗时间直接代替工作量。不预设“代码完成 70%、合并 90%”等状态系数。按已完成与剩余的具体子工作估算，包括必要的集成、修复和验收；最终交付/验收未完成时不能标 100%。明确展示重要的已开发未交付能力，避免工作量百分比掩盖上线阻碍。

两个口径使用同一工作包的相同权重和完成估计。令 `w_i` 为相对工作量、`c_i` 为实际完成比例，则各口径进度为 `sum(w_i * c_i) / sum(w_i)`。先确定范围和有依据的权重，再计算，不为得到期望数字倒推权重。若权重本身不确定，对合理的权重方案和完成低/高值做敏感性检查，报告估计区间；该区间不是统计置信区间。

一般取整数约数，证据粗糙时按 5 个百分点取整，不给小数制造精确感。置信度按覆盖完整性、契约确定性、代码/验收证据和权重敏感性给高/中/低及原因，两个口径可不同。影响总量的未知范围较大或关键仓库无法核实时，暂停数字结论，提供已确认事实和缺口；不将未知当零或已完成。

## 未建单缺口与范围变动

完整迁移口径主动检查需求覆盖缺口，尤其是仍依赖拟废弃服务、未覆盖的错误恢复、数据/计算契约和集成验收。每项缺口必须链接已确认完成标准与具体代码/契约证据，说明已有需求或 PR 是否覆盖。

已确认必需且未覆盖的工作加入完整迁移分母；纯设想和未确认产品范围单列情景，不自动建单。为两个分母使用共同的覆盖映射：超出已确认完整迁移标准的 Linear 范围应显式说明，而不是悄悄删掉或强行假定第二个进度必然更低。

## 本地记录与历史比较

默认保存到被 Git 忽略的 `.local/solana-progress/<UTC timestamp>/`，每轮保存 `assessment.md`（结论、范围与方法）和 `evidence.json`（仓库/分支/PR SHA、需求映射、工作包权重与完成区间、缺口及来源链接）。两者都不含凭据。复用 Linear 快照路径，不复制一套同步器；本轮纯手工结构化记录即可，不为未验证的 API 格式预建采集脚本。

保存完并验证计算、去重和覆盖后，才更新 `.local/solana-progress/latest.json` 指向该轮目录。失败或关键取证未完成时，可保留标明不完整的记录，但不得更新最新指针或覆盖历史。部分信息受限仍能形成有依据的完整评估时，应注明限制和置信度；不能省略未知项来制造完整性。

对照上一轮，分别解释实际推进、分母增减（新增/取消/确认缺口）以及证据/估算修正。必要时在相同范围和权重下再比较一次，避免把分母变化当作退步；首次评估没有历史基线，不编造趋势。

## 面向用户的输出

默认用中文解释并提供下表；数字只有实际评估后填写，模板变量不是预估结果。

| 进度口径 | 约数 | 估计区间 | 置信度 |
| --- | --- | --- | --- |
| 现有有效 Linear 迁移需求工作量 | 待核验 | 待核验 | 待核验 |
| 已确认完整迁移标准所需工作量 | 待核验 | 待核验 | 待核验 |

注明两个分母的范围及主要排除项。各用一个简短段落提供中文现状和英文现状，事实、数字、范围和确定性保持一致：说明完成到哪里、主要剩余工作、当前瓶颈，以及必要的已开发未交付区别。不要将旧项目成果当作新架构已完成，不输出未经证实的上线承诺。

随后只列关键证据、主要缺口及与上一轮的变化，链接详细本地记录；注明北京时间核验时间和覆盖边界。百分比不是发布日期，未解决的关键上线阻碍应明确列出，即使权重占比较小。

## 验证状态

2026-12-03完成[项目现状核对](solana-progress-2026-12-03.md)：90项完整响应/关系、前端/API全PR和六仓分支分页；确认3337新预览及七检查成功、保证金3335已关闭且在3337验收、Pools3407新head、151 In Progress及API单SDK3.1.1。release已在预览同步基线后推进，最终组合/真实钱包/API验收仍开放；不给无依据百分比，不更新完整评估latest。

2026-12-02完成[现状核对](solana-progress-2026-12-02.md)：90项全部正文/关系、前端/API全部PR元数据与六仓分支分页；确认重构已进3337、Pools Draft3407、三设计Done、151/210 Todo及API SDK3.0.1。仍缺最终集成与验收，未算工作量百分比、不更新完整评估latest。

2026-12-01 北京时间约00:36完成[全项目需求现状核对](solana-progress-2026-12-01.md)：读取项目89项全部正文/关系，排除TRD-207普通维护；新增确认Swap #3377、收发 #3378、API #384合入、保证金#3335新head及Pools新版本地现场/269拆分。交易主线仍待合并与组合验收。已分页枚举六仓分支、定向读代码及PR，未穷举历史/所有分支或验证生产验收，因此不计算工作量百分比，不更新完整评估latest；报告含全部未完成需求台账。

### 2026-12-07 周报续核（11 月 30 日至 12 月 6 日）

北京时间 11:39，角色：只读团队周报起草，用户自行发布。沿用下方 12 月 6 日事实整理及 11 月 28 日线上更新格式；只形成上周团队概述、需求分组和剩余验收，不执行完整工作量评估或更新 latest。最新五条项目更新仍以 11 月 28 日为首，返回更早页游标；未穷举更早更新。Trading＋Unification 82 项、无下一页，排除普通维护 TRD-207，不将 12 月 7 日字段变化倒算成上周成果。

实时补读 101/158/116/151/107/108/110/213/210 正文与关系，101/107/108 评论均为空且无下一页；枚举前端 84 条、API 35 条 11 月 29 日以来更新的 PR（均少于请求上限），定向核对 3337/3424/3407/3427/3377/3378/3362 当前 head、正文及检查。3337、3407、3377、3378、3362 均与 release 冲突；3337 七项检查成功，不能替代冲突解决后的组合复验。3335 已关闭，保证金继续在 3337 验收。151 已 In Review，3427 七项检查成功；真实 Intercom 验证及交易上线后的错误求助接线仍开放。

本周新状态单列：3424 已推进到 `126f389eda`，当前两项 Pages 检查失败，与下方 12 月 6 日 `fc20bccffb` 的成功结果不同；不能称当前预览可用或检查全绿，原因和接续以 [158 记录](issues/TRD-158.md)为准。Pools 3407 仍 Draft / `55e234c241`，最新 follow-up 未统一验证，丢失请求恢复与最新交易/release 组合仍开放。上述今天的回查不作为上周新增成果。

周报建议状态 At risk：实时 101 明确 12 月 4 日功能里程碑未完成，12 月 7–9 日组合验收与阻碍修复仍为计划，12 月 10 日只是以验收完成为前提的公开交易目标。正文不复述旧 SDK pin，不给整体百分比，不把设计/契约梳理、局部真实钱包或旧版本测试扩大为最终验收。未运行产品测试、构建、浏览器、链上、生产容量或部署验证，未修改 Linear、PR 或发布消息。

### 2026-12-06 周报事实核对（11 月 30 日至 12 月 6 日）

角色：只读团队周报起草。沿用 [11 月 28 日项目更新](https://linear.app/gmx-io/project/gmx-and-gmtrade-frontend-unification-0774804d1299/activity#project-update-593a56b9) 的“团队概述＋需求分组＋剩余验收/下一步”格式；中文在前、英文在后，不发布线上更新。

- 核心交易 [#3337](https://github.com/gmx-io/gmx-interface/pull/3337) 仍 OPEN / REVIEW_REQUIRED，head `5ef58eead9`、七项检查成功。实时 TRD-101 确认重构后的 12 月 3 日预览、真实钱包及 EVM 验收安排，并明确 **12 月 4 日里程碑未完成**。保证金 #3335 已关闭未合并，改在 #3337 验收，不再列为独立待合并项。最新 release 冲突与组合仍待收口；不能将旧正文“保证金独立”当当前事实。
- SOL 不足保护 [#3424](https://github.com/gmx-io/gmx-interface/pull/3424) head `fc20bccffb`、临时 base 为 #3337 开发分支，只有两项 Pages 成功，不能写 release CI 全绿。当前 14 文件 / 445 定向测试及类型、构建等证据见 [158 记录](issues/TRD-158.md)。早期版本的真实订单/保证金与准备取消后 WSOL 复用、用户四主流程反馈有效；后续成本/诊断修复仅离线复验，精确耗尽、真实余额竞态及失败链上交易整页恢复未实链覆盖。测试预算质量残余和 release 组合仍开放。接口实时 `isDraft=false`，与 PR 正文/本地记录的 Draft 不一致；本轮只记录，不代改状态。
- Swap [#3377](https://github.com/gmx-io/gmx-interface/pull/3377)、收发 [#3378](https://github.com/gmx-io/gmx-interface/pull/3378) 均 In Review，head 分别 `b1711227a1` / `91ecc5cd21`；作者报告手测通过，当前只见两项 Pages 成功，非完整最终组合验收。内嵌钱包 TRD-210 已 In Progress。
- Pools Draft [#3407](https://github.com/gmx-io/gmx-interface/pull/3407) 当前 head `55e234c241`，推进钱包＋质押持仓、共享表单/通知、第三个 Crypto GLV 和显示修复；最新 follow-up 未完成统一检查。真实开发/交付版本和旧局部验证分别见 [116 记录](issues/TRD-116.md)，不把本地新增改动都描述为已交付。丢失请求恢复、最新交易/release 组合仍开放；历史指标和质押收益归属在 TRD-269。
- API 本周合入 #384 slot 落后指标、#401 v1 replay、#402 可选快照预取、#404 重叠部署重试说明、#409 八秒关闭上限；#399/#406 完成统一 SDK 3.1.1 的对应阶段。预取生产 canary 在实时 101 中仍未启动，性能/恢复、真实交易后一次 minContextSlot 读取和消费者 sign-off 未完成。优化合入不等于容量与新鲜度验收完成。
- 客服 [#3427](https://github.com/gmx-io/gmx-interface/pull/3427) OPEN / REVIEW_REQUIRED、七检查成功；TRD-151/305 继续实施/自测跟进，真实 Intercom 验证仍开放。Earn/GT/Referrals 三条需求已 Refining；本周明确 UI 承接与数据/业务缺口，新增 309–312 涉及折扣历史、GT 回购、GM/GLV staking 和每日 GT minting 等契约，均不计为功能完成。
- Net Rate #3362 仍开放/待 review，不能把上周进入 review 当本周新增合入。12 月 7–9 日组合验收为下一步，12 月 10 日仍须以验收完成为前提，不给上线保证或整体百分比。

覆盖：官方 MCP 查询最近五条项目更新（足够覆盖本次格式/基线，未穷举更早更新）；Trading＋Unification 共 82 条需求、无下一页（不含其他团队设计项，不能与此前跨团队 90 项直接比较）；定向读取 101/158/116/151/210/110/213/107/108/115/113/114/269 正文、部分关系，101/72/107/108 评论均空且无下一页。GitHub 查询本周更新的 UI 84 条、API 35 条 PR（均少于请求上限），补读七个关键 UI PR 的实时 head/body/checks，复用本周已有 issue 验证记录。未重新执行产品测试、浏览器、链上、部署或生产容量检查，未改 Linear/PR/外部消息；本轮只是周报事实整理，不更新完整迁移评估 latest。

### 2026-11-28 周报事实核对

北京时间18:22，角色：只读团队周报整理。以实时项目更新（11月23日）为上期基线，枚举Unification项目88项（hasNextPage=false），补读101/107/108/109/72/83/91/110/213正文及关系、101/107空评论，并核对前端最近150个PR、API最近70个PR及关键PR当前head/checks。仅形成周报，不作全量迁移工作量评估、不更新完整评估latest。

- 交易[#3337](https://github.com/gmx-io/gmx-interface/pull/3337) `8b7dbfc26ce8a104a5385308ba903d29137cc467`、保证金[#3335](https://github.com/gmx-io/gmx-interface/pull/3335) `664fa1ac5c6b334f12d8af6afe8c8a3d41ee0bdc`、Net Rate[#3362](https://github.com/gmx-io/gmx-interface/pull/3362) `d278ca5d51d5170c683f7dc8e726ad2e408477b2`均OPEN / REVIEW_REQUIRED，所见六项检查均SUCCESS。3335已接续3337；11月26日记录中的旧head/检查缺口不能当作当前结论。3337正文保留的master协调事项被实时101的新记录说明已完成，剩余为继续同步release及review/真实钱包验收。CI通过不等于组合交易验收通过。
- Price/Depth[#3223](https://github.com/gmx-io/gmx-interface/pull/3223)于UTC11月25日18:30（北京时间26日02:30）合并；TRD-85早于实际合并已标Done，周报按GitHub合并时间记本周成果。3362说明历史从11月19日起采集，不能称已有完整30天历史。
- API[#366](https://github.com/gmx-io/gmx-api/pull/366)延迟/真实payload新鲜度观测、[#373](https://github.com/gmx-io/gmx-api/pull/373)gzip冷快照、[#380](https://github.com/gmx-io/gmx-api/pull/380)扩大有界积压重放均于本周合并；[#384](https://github.com/gmx-io/gmx-api/pull/384)RPC slot落后观测仍OPEN。107正文的“373优化尚无PR”已过时。23日960/960受控读取与12持仓/28订单参考比对为负责人记录的有限证据，不代表生产容量、受控交易序列或持续恢复验收完成；本轮未独立复跑部署/负载。
- 101实时正文明确11月30日开仓→执行→刷新→平仓目标在11月27日仍有风险；12月10日公开目标以验收为前提。剩余含改单、TP/SL触发、失败恢复、执行驱动刷新、四钱包、保证金与SOL不足保护、API负载/恢复和108消费者/受控交易验收。158保留永续/保证金，222承接其他动作；Swap/收发在研、Privy embedded Backlog，Pools/历史/Claims等仍须后续交付，不能把设计Tester视作功能完成。

本轮未运行测试、构建、浏览器、链上或线上部署检查，未修改Linear或发布周报；只读证据支持团队周报，不能据此新增验收结论或上线承诺。

### 2026-11-26 项目现状有限核对

北京时间21:22，角色：只读现状分析。当前为基础已合入、交易实现待审与组合验收阶段。在线 release=`d733f8956d6b590c04bfd96d586e3a4bfcc08a27`，API main=`04e2dafb2d399d0cb224e0d0197a2aef2e02c460`。本地主目录为干净的 `solana-integration`，HEAD=`4d976cd5fb`，与当时个人远端一致；个人基础不代表最新 release 或交易PR。release 已消费 `file:vendor/gmsol-sdk`，不能从个人基础的 npm pin 推断当前交付版本。

- 已合并基础：市场/header #3201、余额 #3195、共享状态 #3193、SDK数学 #3242、单位转换 #3287、持仓订单展示 #3286、自建WASM #3314、Price/Depth #3223。重新读取 #3314/#3223 head/checks/改动清单，未重新验收页面。
- [#3337](https://github.com/gmx-io/gmx-interface/pull/3337) OPEN、非Draft、REVIEW_REQUIRED，head=`32dde58aa76a173f3ecefb71b0dd11975b36e51b`，承接TRD-72/70/78/84，旧 #3315/#3316/#3317/#3293 已关闭。指定head的sender仍在签名前做RPC模拟/余额检查。当前仅两个Pages SUCCESS；正文报告的历史全量测试不等于当前head全量CI。正文明确仍缺改单、TP/SL触发、失败恢复、执行后刷新及更多钱包覆盖，并需协调携带的master改动。
- 保证金 [#3335](https://github.com/gmx-io/gmx-interface/pull/3335) OPEN、REVIEW_REQUIRED，head=`4359c0682fc96959ee9a70745bfa7ce449dc4c34`，所见lint/types/tests、组件、SDK build、Audit及Pages成功；未验证与3337的组合。
- Net Rate [#3362](https://github.com/gmx-io/gmx-interface/pull/3362) OPEN、REVIEW_REQUIRED，head=`b5a2d2e7b34d6965f963f27aef6b5462c990e054`。指定head的useRateSnapshots已按Solana networkId选SDK/cache，修复11月24日识别的路由缺口；所见检查含成功/跳过，未合并，不证明完整历史已验收。
- 实时TRD-101仍以12月10日为验收后的公开目标，11月30日复核开仓/执行/刷新/平仓组合，12月4日必需实现、7–9日验收修复。TRD-107/108仍In Progress：受控开仓附TP/SL→改单→平仓及每步minContextSlot消费者验收、负载/新鲜度/恢复尚未收口；四钱包和flags准备仍需完成。API #373冷快照优化已合并、#380积压重放仍OPEN，故107正文的“本地尚无PR”属于旧阶段，优化合并也不等于验收完成。
- TRD-158已缩至永续订单/保证金，其他发送动作检查移入TRD-222，见[原记录](issues/TRD-158.md)。TRD-213收发、TRD-110 Swap为Sulliven/In Progress，210 embedded为Backlog。历史/Claims/客服Refining，Pools/Earn/Referrals/GT Backlog。总计划仍将这些放在交易之后；设计/Tester不代表功能完成。新[TRD-223](issues/TRD-223.md)是交易主线及后续重构合并后的SDK迁移技术债。
- [TRD-157](issues/TRD-157.md)属于旧GMTrade前端，沿当日记录保留合并/部署与真实第三方样本缺口，不计新GMX迁移成果。

覆盖：官方MCP实时枚举Unification项目88项、hasNextPage=false（含历史/重复/取消/设计及非迁移项，不作为完成率分母），补读72/70/78/77/101/107/108/109/223完整正文与关系；72/101/107/108/223评论均空。GitHub检查前端最近180个PR、API最近60个PR及上述关键head/checks/四个源码文件。未补查全部其他项目、穷举仓库/分支/历史PR或读取全部需求正文，未重新执行生产API、链上、测试、构建或浏览器验收。因此不计算两个工作量百分比，不更新完整评估latest；原始证据在忽略目录 `.local/solana-progress/20261126T132214Z/`。

2026-11-15 已执行[有限覆盖的项目现状核对](solana-progress-2026-11-15.md)：确认数学 #3242 已合并、四条交易相关 Draft 的当前 HEAD/checks 与 release 占位路由；线上 67 市场仍缺 tradeMath。当前 Linear 仅可见 40 条且关键 issue 连稳定 UUID 也不可读，原因未明，故本轮不更新工作量百分比或完整评估 latest 指针。

2026-11-13 已执行一轮[带工作包权重的进度粗估](solana-progress-2026-11-13.md)：交易首发约 55%，当前有效需求及确认完整迁移均约 40%。包含在线 Linear、GitHub、当前源码和本地未提交实现；infra 权限、部署验收与部分历史代码覆盖仍有限，未更新完整成功评估的最新指针。这些数字只作该日期的工程估计，不作为当前验收或后续轮次的默认进度。

创建时仅验证 skill 格式、文档链接和规则一致性，尚未执行一轮真实的跨仓库进度评估。首次评估后记录实际覆盖、估算稳定性和发现的限制，再基于证据改进方法；不得把格式验证或历史未经完整取证的估计当作流程验收。


### 2026-12-20 周报事实核对（12 月 14–20 日）

角色：只读团队周报起草，用户自行发布。沿用 [12 月 13 日项目更新](https://linear.app/gmx-io/project/gmx-and-gmtrade-frontend-unification-0774804d1299/activity#project-update-8eee1d3c) 的团队概述、需求分组与下一步格式，中英文含义一致。时间按 Asia/Shanghai；未更新 Linear 或发布消息。

- 核心交易 #3337 于 14 日合入；实时 TRD-101 记载随 Release 140 于 17 日受 flags 保护进入生产，不等于公开上线。Swap #3377 于 15 日、QA #3494 与默认滑点 #3482 于 18 日合入；路由支付 #3466 于 18 日合入且 TRD-383 In Test。Net Rate #3362 于 18 日合入，TRD-91 于 20 日 Done。
- [TRD-89](issues/TRD-89.md) / #3468 当前 6d18fc81de，Open / Changes requested。本周完成已执行活动、游标预取、Action/ADL、单仓历史及加载失败重试修复；订单活动、全部导出及历史 GT VIP 折扣已延期到 TRD-397。当前组件检查失败；已有日志记录是 gh-pages 报告发布竞争，组件用例通过，不能称 CI 全绿。新版单仓失败恢复浏览器复测及 All Time 旧记录反馈仍开放。
- TRD-384 / #3463 的订单大小、微额 funding 和签名恢复修复仍待 review；当前七检查成功，真实钱包恢复复验开放。TRD-90 / #3464 已 Approved、仍 Open，最终组合 funding 自动结算/刷新验收仍开放。
- [TRD-116](issues/TRD-116.md) / #3407 当前 89a14457a5，Draft / Conflicting，综合 lint/type/tests 检查失败；本周已处理一轮 release 冲突和共享图表接续并通过记录的本地组合检查，不代表当前最新 release 无冲突。Store TVL 恢复依赖既有 API #326，按 17 日记录仍未验收。
- [TRD-269](issues/TRD-269.md) 本周对账周期标签、Fee APY/APR 算法和三处摘要。最新日 APR 均值修复 a93dfcf6c3 / 本地交付 31cf60822d 尚未推送，不能写成 #3407 已交付；列表 Performance 和 staking-aware 实赚收益仍开放。此前 #3443 的指标合入属上周成果。
- TRD-113/114/344 当前 In Review，分别对应 #3496/#3497/#3498；Transfers #3378、Privy #3442、Support #3427 均仍 Open。当前 Support 正文明确真实 Intercom 验收未完成。
- 实时 TRD-101 工作目标改为 21–25 日，未批准公开日期/开关。首批范围、TP/SL 风险 TRD-412/413、最终组合 QA 和 API sign-off 仍是条件。TRD-410 由 Rainer 在确切 QA SHA 验证交易后 minContextSlot 读取；TRD-411 由 Divhead 留当前生产指标，TRD-409 消费者确认仍开放。历史数据及旧环境测试不能替代这些验收。

查询覆盖：官方 MCP 最近四条项目更新（有更早页，本次格式足够）；Trading + Unification 自北京时间 14 日更新的 50 项返回无下一页，列表扫描不作为逐条实质分析；定向读取 101/89/116/269/384/383 正文及关系、410/411 正文。GitHub 查询本周更新的 Solana 相关前端 PR 和 API PR，并核对 3407/3468/3463/3464/3442/3427 当前 head/review/checks；未全量盘点迁移或计算百分比，未重跑业务测试、浏览器、链上或生产指标。当前开发目录的两份既有 dirty 文档保持原样，周报证据直接在干净个人基础沉淀。
