# Cycle 3 调整后的 Solana 散落需求核查（2026-12-08）

核验时间：北京时间约17:23–17:32。角色：只读需求归属/排期调查，未调整Linear、认领或实施。接续[同日候选建议](solana-cycle-3-candidates-2026-12-08.md)，用户随后已移动任务，本报告更新排期事实，不重做整表实施优先级。

## 已排入与覆盖范围

Trading Cycle 3 `cfd795ad-1e84-4f3b-bbda-335d224964b5` 现有17条，其中11条属于Unification/Solana集成：TRD-89、90、113、114、115、210、269、309、310、311、312。除210为In Progress，其余为Todo。之前报告“仅269”是17:00–17:20的历史快照，现已被本轮排期取代。

重新读取Unification全项目95条（Trading82条，含归档）、Trading全队两页304条；全局搜索Solana/gmsol/GMTrade/SVM/Unification/rebate，返回102/100/89/5/5/99条，均分页结束。联合清单去重535条；搜索结果受索引/权限影响，不等于全组织所有潜在需求。另沿TRD-101关系补读关键词未返回的INF-4，补查索引迁移项目及7条Cycle 3主任务的子任务。309属于114、310/311/312属于113，均已入Cycle 3；其余已查主任务无额外子任务。

Unification当前34条未结束：**11条Cycle 3、16条Cycle 2、7条无cycle**。Cycle 3中另6条为Trading其他工作，不计入Solana集成。现有Cycle 2收尾不算漏排新需求，In Test/In Review也不等于PR合并；3337本轮直接查询仍OPEN，head `5f06b9af625e4f865186cc5fedd3d44d6abf01be`。

## 项目内仍无 cycle 的7条

| 需求 | 当前状态 | 实际负责人 | PR证据 | 判断 |
| --- | --- | --- | --- | --- |
| [TRD-117 TradFi](https://linear.app/gmx-io/issue/TRD-117) | Backlog | 未分配 | 未确认覆盖整单的前端PR | 最值得再讨论的产品范围；先收敛27市场feed/历史、闭市/盘外动作和条款。未完成本轮全市场就绪核验，不自动认定可整单实施 |
| [TRD-69 原始上市日期](https://linear.app/gmx-io/issue/TRD-69) | Backlog | 未分配 | 未确认专属实现PR | 小范围补充，需权威日期来源；是已Done的TRD-63的未完成子任务，不随父任务Done消失 |
| [DES-65 统一Trade设计交接](https://linear.app/gmx-io/issue/DES-65) | Backlog | Pasha | 编号检索未识别专属PR | 容易漏看。仍要求accepted desktop/mobile、VOB/具体history surface决定；关系关联89/113/101。没有评论/附件不证明设计没做，需确认正式交接证据 |
| [TRD-223 Solana交易核心迁SDK](https://linear.app/gmx-io/issue/TRD-223) | Backlog | Divhead | 前置 [#3337](https://github.com/gmx-io/gmx-interface/pull/3337)，非本单交付PR | 技术后续，正文要求3337及后续重构后做；不与当前核心签名/发送并行另起搬迁 |
| [TRD-118 协议升级提前通知](https://linear.app/gmx-io/issue/TRD-118) | Backlog | Divhead | 不适用 | 协调工作，可继续纳入跟踪；计划明确非首发阻塞 |
| [TRD-272 客服增强评估](https://linear.app/gmx-io/issue/TRD-272) | Backlog | 未分配 | 无已确认实施PR | 明确是否实施待定；不要因找散落任务直接转成必须实现 |
| [TRD-101 交易总计划](https://linear.app/gmx-io/issue/TRD-101) | In Progress | Divhead | 多需求汇总，不对应新增单一PR | 跨cycle总计划，无cycle本身不是漏排。正文仍含本地化、最终验收、发布/监控/回滚工作，需落实执行归属 |

117/69/223/118/272的完整范围沿用同阶段候选调查；本轮刷新字段和结构，不重复声称新做实现就绪检查。

## 项目外需同步跟踪的直接或潜在依赖

| 需求 | 状态 / 实际负责人 | 当前归属 | PR | 与前端集成的关系 |
| --- | --- | --- | --- | --- |
| [PROT-341 延迟Solana pending请求的撤销/更新](https://linear.app/gmx-io/issue/PROT-341) | In Progress / Orion | Protocol，无项目；协议团队自己的cycle | 未找到明确对应PR | 本轮重要新发现。RequestChangeDelay非零时，限价类改单/撤单改成请求→生效→完成；其他pending市价/存取/Shift/GLV请求到期前不能由owner取消。涉及83/84/72和116的动作/状态/费用提示。当前relations只关联PROT-340，未关联前端集成任务。不是已部署规则；delay=0保持旧行为。需协议SDK/IDL/启用时点及前端承接范围确认 |
| [INF-155 TradeEvent迁Envio](https://linear.app/gmx-io/issue/INF-155) | In Progress / Ethan CC | Migrating GMX SVM Indexer to Envio；Infra自己的cycle | 编号及TradeEvent检索未找到明确对应PR | 直接影响89的数据来源协调。目标是TradeEvent历史回填/持续索引/测试GraphQL/与SQD对账；不覆盖全部建改撤单事件，也没有要求前端已立即切源。当前无与89的正式关系 |
| [INF-4 索引恢复/陈旧数据窗口](https://linear.app/gmx-io/issue/INF-4) | Refining / 未分配 | Infra，无项目/无cycle | 关联 [API #340](https://github.com/gmx-io/gmx-api/pull/340)，不是本单完整交付 | 正文Owner Divhead不等于assignee。与107/125/101相关；先基线测量并约定恢复/允许陈旧窗口，再选最小方案。不要把hot standby/零停机自动加成首发门槛 |
| [ECO-3 新GT请求的Keeper/SQD识别](https://linear.app/gmx-io/issue/ECO-3) | In Progress / RoaringKitty (Avyact) | GT Buyback for EVM users；Ecosystem自己的cycle | [gmtrade-sqd #49](https://github.com/gmsol-labs/gmtrade-sqd/pull/49) OPEN、非Draft、base main、head `1d08dc5925a7a9864f905a881a8e439b1548f314` | 正文保留新owner/delegate指令集成问题；当前PR标题/评论主要为EVM proxy卖出索引。不能把proxy devnet测试报告扩大为原生卖出310已满足，需按请求类别核对归属/识别规则 |
| [ECO-35 Solana回购/treasury统计修复](https://linear.app/gmx-io/issue/ECO-35) | In Test / timgmxio@gmail.com | Ecosystem，无项目；该团队自己的cycle | [API #303](https://github.com/gmx-io/gmx-api/pull/303) MERGED，2026-12-03；head `bbeb80527151ee77d8aa54c57f6fe6c0502ffa8a` | 统一统计/外部报表相关，已有修复进入测试，主要是收尾；不是Earn用户级buyback收入数据的替代接口。12月8日评论仍讨论部署前后AC读数，不能据merged直接称生产验收通过 |
| [PRO-4226 GT价格同步阻塞激励结算](https://linear.app/gmx-io/issue/PRO-4226) | Backlog / 未分配 | Incentives scheme，无cycle | 需求关联 [gmx-squid #205](https://github.com/gmx-io/gmx-squid/pull/205)，本轮仓库无法解析，未核实PR状态 | 激励方案的GT价格索引/历史回填与结算运维，不是当前Solana Trade迁移页面的新功能。作为相关后端队列保留，不自动搬进Trading Cycle 3 |

以上为需求/关系与有限PR状态核查，未审全部diff、部署、协议启用或真实钱包。PROT-341完整正文及refinement log、INF-155完整AC、ECO-3完整正文/全部4条评论、ECO-35完整正文/全部11条评论、INF-4/DES-65/TRD-101完整正文与评论均已读，分页结束。没有找到PR不等于证明没有未发布工作。

## 总计划中的隐含执行项

TRD-101仍有未勾选的全迁移本地化：受影响页面/文案清单、翻译工作、对应功能发布前验证；没有看到独立Cycle 3执行任务或明确的专项执行人。TRD-119此前已Duplicate汇入101，不应仅凭旧编号状态忽略这部分，也不因此断言翻译从未开展。

同一总计划明确完整桌面/移动验收、四钱包/切网/拒签/失败/pending恢复、EVM回归，以及公开上线前确认delivery owners、monitoring和rollback。许多测试已由现有需求承接，应先指明现有owner和验收落点，只有没有承接的具体工作才考虑拆任务，不能复制一整套QA需求。

TRD-101文字尚未同步最新字段：仍把222写为Cycle 2独立保护任务、把部分当前Cycle 3任务写为Refining或In Progress；以实时issue字段与222关闭决定为准。计划里的进度/PR冲突文案也不是本轮事实，未以它们判断现有实现是否已合并。记录此差异，未擅自改Linear。

269的数据侧API/收益连续归属前置仍留在269正文；当前没有子任务。移动269进Cycle 3不等于API/SQD开发已分配。与已有309–312不同，这部分数据侧承接仍需明确。

## 其他Solana相关工作与排除依据

外部统一报表项目下ANA-96（CoinGecko）、ANA-101（CMC）、ANA-102（Token Terminal）、ANA-103（Artemis）、ANA-105（Messari）均In Progress、assignee `tanoeth@proton.me`，无cycle。这些是跨网络报表协调，不是本轮前端实施遗漏；清单扫描未逐条做实现调查。INF-127/136/137/138的native TLS、INF-142/ECO-65的KMS及GT Verifier EVM proxy工作属于各自Infra/Ecosystem队列；不把Solana关键字自动转成迁移范围。IN-125 token verification仍Triage、无assignee、正文为模板，评论询问是否仍需要，应先triage。

带GMTrade标签的TRD-157（Kenny/Refining）、TRD-61（Sulliven/Backlog）、TRD-245（Ethan/Todo）属于旧项目。可用于新113/90的兼容性参考，不计Unification新任务；不因本轮检索而重开或移植。已取消222不恢复，保护仍分散在各产品需求中；旧Stats取消也不等于统计能力完成或本轮应恢复。

## 建议动作

最值得补进协调视野的是：**117/69的排期取舍、DES-65的正式交接、PROT-341的前端承接、INF-155与89的数据源安排、269数据侧实际承接，以及101中的本地化/发布验收归属。** 223/118/272可以保留后续或待决定，不建议为了完整清单都塞入Cycle 3。跨团队依赖优先关联/记录接口与交付时点，不改变原团队或负责人。当前查询不授权执行这些Linear修改。

本轮没有重估整体完成率、运行构建/产品测试、变更业务、发送消息、签名交易或部署。原始GitHub只读结果在忽略目录 `.local/cycle3-scattered-20261208/`；本报告是持久知识落点。
