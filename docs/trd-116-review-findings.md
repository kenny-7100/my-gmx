# TRD-116 持续 Review 问题清单

## R049 修复与定向复审（2026-12-03）

**R049 已闭合，本次修复 delta 通过；整 PR 仍关键证据不足。** 用户授权先修 R049。原 development `78c99753bf` → 签名 `641508b662`，精确转入既有 delivery `72ccf962a5` → 签名 `7d0c942dd484809c3bb5e9cb8f9d41d5d06a6322`；完整 tree 同为 `6f3f785535e99582162d88e13554958509f93e02`。实际继承 #3337 祖先仍为 `58669046a4`，未升级前置或修改其他开放项。

**最小设计与恢复约束：** `fetchGmsolLiquidityRequestOutcome` 仅在交易详情或 meta 缺失、扫描已无法前进时清除当前 history cursor，并继续返回 `pending/historyComplete=false`。下一次自动或手动 check 从最新历史重查，因此旧创建 C 持续缺失不再永久屏蔽后来产生的 keeper K。正常逐条进度、20 条分页、每次 500 条及原超时边界均未改变；达到预算仍保留 cursor。没有新增 head-only 固定窗口、第二套扫描状态或通用 tracker。代价是受阻后会重新扫描已读前缀，但每次成本仍有界；不跨过缺失交易猜测执行，不保证所有 RPC 错误或任意缺口均能恢复。未知 pending、可信 program/authority/identity 校验、确认事实与 floor 持久化门禁保留。

**反例及永久测试：** 沿现有 tracker spec 增加一条 `it`，内部表覆盖完成／取消 × 短历史/null receipt 与 520 条历史/null meta。先确认旧 C 已被读取且仍缺失、runtime 保持 executionPending、durable 确认事实保留且无 refresh，再插入可信 K；长场景还把 K 放到 520 条更新失败记录之后，跨下一次有界 check 完成。最终断言正确终态、清 pending、恰一次 refresh，且每次最多 25 页。相同回归在旧实现于 completed 断言实得 executionPending，修复后全部组合通过。使用真实 PDA、事件 codec、tracker、runtime 与 localStorage，仅控制 RPC 来源、时钟及刷新副作用，未复制新 harness；原缺回执恢复、520 条续查及 floor 写失败不清 pending 回归继续通过。

| 经验／规范 | 当前触发路径 | 最终消费者／外部效果 | 证据与结论 |
| --- | --- | --- | --- |
| RL-04：旧进度不能屏蔽新事实 | F cursor → C receipt/meta 缺失 → 新 K | runtime 完成／取消、durable pending 与 refresh | 已保护：一条永久回归含四组合，旧代码目标断言失败；修复后均消费 K，C 始终不恢复 |
| RL-04：预算续查与未知分开 | 500 条预算 → 下一 check；真正缺详情 → 下次重查 head | 有界 RPC 消耗、可继续查询，不误清 pending | 已保护：旧 520 条回归、新 K 位于 520 条之后、缺详情时保留确认事实均通过；超时机制源码未改，未新增时钟超时反例 |
| RL-04／RL-07：终态资格到达实际消费者 | 可信 Removed → requireSlot → durable clear → runtime → controller | floor 先持久化、只终态刷新、submission 撤销后允许后续 review | 已保护于受控范围：真实 runtime 断言、既有 floor 持久化失败回归与 controller suite 通过；最终 UI 可操作性沿原 submission/canReview 源码推理，未新做浏览器验收 |
| RL-01／RL-05：最小修复与有效反证 | 既有 tracker 一处受阻分支 → 同一真实 runtime | 无新 owner／镜像状态，测试可区分原缺陷 | 已保护：生产 5 增 1 删、现有 spec 一条新增 it；没有扩大为分页重构或清 unknown pending |

**实际验证：** development 与实际 clean delivery 各 5 个正式文件／53 项通过（tracker 13、controller/sender/floor 合计 29、expiry 11）；两目录 app/landing `yarn tscheck`、修改两文件 ESLint 零 warning、显式文件 Prettier 与 diff 检查通过。Node 22.17.0／Yarn 4.12.0／Vitest 4.1.11，Node 命令级 8 GiB。仅修纯 tracker 分支，无 imports、SDK、构建配置、文案或 locale 变化，本轮未重跑 production build／全量，也未以旧 build 冒充新运行。日志 `/tmp/trd116-r049/`；旧实现目标失败见 `before.log`，正式测试见 `tracker.log`、`adjacent-dev.log`、`expiry-dev.log`、`focused-delivery.log`。

**范围与整体验收：** 实时 TRD-116 正文／关系／评论未变，updatedAt `2026-12-02T02:40:12.691Z`；TRD-269 与 Earn 既有边界保留。#3337 本轮观察 head 已变为 `5ef58eead94b8085306e42351d03b7ebbfc8da1a`，仍 OPEN，未纳入本次修复。最新 fetch release `8d7bff4ce81c64714fd605a82a56c41e38944e43`；最终 head 只读 merge-tree 仍 24 个内容冲突（10 locales），未解冲突／验证组合。40 条 116 增量 commit 验签全 G；原开发 8 个无关 dirty 文件逐文件 SHA256 原样保留，delivery clean。R017／R039／R044 与完整 release／前置组合继续开放；没有新浏览器、真实钱包签名／广播、keeper 或部署验收，没有修改 Linear 或发布 review 评论。下一新问题编号 R050。

**交付与沉淀：** development 已推 `my-gmx/solana-pools-v3-trd-116`，delivery 已推 `origin/codex/solana-pools-release-trd-116`，同一 Draft #3407 远端 head 已核对为 `7d0c942dd4`，正文更新本次恢复行为、实际验证和 release 观察。最后观察新 head 的 home Pages 检查 IN_PROGRESS，未当作功能验收。两角色 binding／note 接续。三文档定向 docs-check 仍有 207 项既有诊断（147 missing-heading-anchor／60 unsupported-link-syntax），本次变更行零诊断；diff 检查通过，不称全篇检查通过。个人知识在基础独立签名提交并推 my-gmx，业务不回流个人基础。

## Divhead Review 预测（2026-12-03）

**对象：#3407 `72ccf962a51d8c1400a7cb07085f02424f938ceb`，tree `39c0892e52116827db5d07c42685b6b14e0b3773`；结论：需修改（新增 R049），其余关键证据缺口继续保留。** 用户要求创建目标，尽最大可能结合历史复盘、实际 review 与项目品味预测 Divhead 会问什么。本节是有证据的预测，不是 Divhead 已发表的意见；未修业务、发评论或修改 PR／Linear。下一新问题编号为 R050。

**排除边界：** 以已集成、且经祖先核验的 #3337 `58669046a411351e06c2c25af3d25a6490408553` 到本 head 的直接 diff 为 116 范围，共133文件；GitHub `pr view` 的 commits/files 各返回100条，不据该截断列表计算完整范围。增量39条commit本地验签均G；133文件含99生产文件（6164增／462删）、24测试／fixture（5108增／20删）及10本地化（2780增）。不按总行数宣称一半可删，不把 #3337 后续 `a54b8489ff` 的业务缺陷归给116；只核其与116新增消费者的接口兼容性。

**预测依据：** 重新读取 Divhead 在 [#3193 总评](https://github.com/gmx-io/gmx-interface/pull/3193#pullrequestreview-5789044554)、[缺价与资产完整性](https://github.com/gmx-io/gmx-interface/pull/3193#discussion_r4466217370)、[切网后 replacement 生命周期](https://github.com/gmx-io/gmx-interface/pull/3193#discussion_r4469286763)、[复用 freshness](https://github.com/gmx-io/gmx-interface/pull/3193#discussion_r4483646291)，以及 #3201 的 [setter保留用户意图](https://github.com/gmx-io/gmx-interface/pull/3201#discussion_r4483355226)、[无区分力测试](https://github.com/gmx-io/gmx-interface/pull/3201#discussion_r4483355273)、[修复遗漏EVM identity](https://github.com/gmx-io/gmx-interface/pull/3201#discussion_r4519631690)原始评论。#3337直接修复／独立重构沿[既有逐提交复盘](solana-trading-dependencies.md#divhead-交易链路修改的系统复盘2026-11-30)与[职责和异步契约复盘](solana-trading-dependencies.md#独立重构与统一实现的差异2026-12-01)使用，不伪造不存在的 inline 意见。

下列高／中／低表示历史倾向与当前证据对“可能提出该问题”的支持强弱，不是统计概率；与缺陷严重度分开。

| 预测的提问／要求 | 支持强度、性质 | 当前具体依据与应准备的回答 |
| --- | --- | --- |
| 分页恢复卡在旧回执时，为什么不再检查新出现的keeper事件？ | 高；已证实P2，R049 | tracker:79从旧游标开始、104遇null返回；真实runtime完成／取消反例均保留pending且没有终态refresh。应修当前tracker并保留历史有界续查，不清未知pending |
| 单独的Solana交易表单为何丢了USD、价格影响及高影响／高费用确认？ | 高；原R044待产品决策 | `PoolLiquidityForm.tsx:41`只展示原子金额换算，quote的`priceImpactUsd20`无UI消费者；EVM有`GmFees`／`useGmWarningState`。先明确各动作覆盖、unknown、阈值及费用口径，不能说滑点已覆盖不利报价，也不能因此从零重做UI |
| keeper执行后close未完成时，谁负责恢复？为什么还一直显示等待执行？ | 高；原R017证据／产品缺口 | tracker只认可信Removed，runtime无Removed保持executionPending；协议允许close skip，但真实keeper保证未核验。需部署／运行证据或明确owner恢复方案，不能凭Completed header报到账／清pending |
| 5秒两次getProgramAccounts是否得到生产RPC支持，为什么必须如此频繁？ | 高；原R039运维证据缺口 | `fetchPoolHoldings.ts:78/110`前后discover用于检测staking集合变动；正常可见轮询约24次／分钟／owner，重试／显式刷新另计。需许可、成本及外部staking变化策略；历史终端403不证明浏览器或单方法被禁，不盲加缓存 |
| 当前release和最终前置版本组合后真的能编译、交易、保留EVM吗？ | 高；集成前置，不重报3337问题 | 本轮fetch实际release `8d7bff4ce81c64714fd605a82a56c41e38944e43`，只读merge-tree 24文件内容冲突（10 locales）；包括116修改的GmListItem及继承交易路径，不能全部归116。最新3337 transport的broadcast要求abortSignal，wait要求fetchTradingEnabled，当前116调用尚沿固定旧契约；选择最终前置后只适配消费者并验组合，不称当前head本身typecheck失败 |
| 恢复为何挂在详情controller？重载在列表／Trade时何时恢复pending？ | 中；新观察，源码推理／待行为范围确认 | 全部生产restore调用只有`GmsolLiquidityController.tsx:360`；`SolanaPools`列表不挂controller。已有timer支持同一文档内导航／卸载，但完整重载在列表不会靠该入口自动启动，直到进入详情。未做本轮浏览器反例，不新增P2；需确定页面外恢复契约，再在现有合适owner最小接续 |
| 取消原因已经解码，为何只看到通用取消提示？ | 中；原R010相关的反馈追问，不重开已修链接 | tracker返回`reason`，runtime:153/160只显示通用取消消息；没有保留reason给表单。若作为产品改进，应映射已知原因并保留未知诊断，不直接显示未经处理的协议字符串；keeper／creation双链接当前保护有效 |
| 测试是否真正覆盖了runtime／缓存，而非controller mock？ | 高（证据追问）；不等于整批测试应删 | controller正式suite mock quote／prepare／runtime，而tracker有真实runtime与storage；R049证明“旧回执缺失＋新终态”的组合未被现有绿测覆盖。应保留一条能在旧代码失败的紧凑回归，不能用测试总数或复制一套mock harness替代 |
| render-prop只传静态函数、额外lazy边界、剩余controller推导还能否更直接？ | 低至中；可选品味，接续R032／R034 | 需给出简化前后总维护面与加载边界；R034输出／费用映射和具名handler已实施，广泛input抽取／清理合并仍未证更好。无需因为519行就继续拆文件，也不为免一次提问新增公共框架 |

**反证与不应重新提出的旧建议：** R001/R005/R008/R015/R045–R048已修，不用旧版本复现冒充当前发现。GLV支持名单与LP program id是支持范围／部署身份锚点，不因静态常量判为坏硬编码；严格storage保护pending／floor，吞异常的Storage不能直接替换；估值与持仓已分离，不能再建议删除不存在的双路余额；prepare／签名前后模拟与钱包返回校验各有不同信任边界；raw ABI布局常量、cap零语义、wallet-only支出及EVM默认均需保留。不将历史指标TRD-269、Earn延期或额外Shift支持重新报成116缺功能。

| 经验／规范 | 当前触发路径 | 最终消费者／外部效果 | 证据与结论 |
| --- | --- | --- | --- |
| RL-04有界历史进度不能饿死新事实 | 旧before→旧创建receipt null→新keeper事件插入head | runtime终态／pending／refresh，controller新review资格 | **已证伪：R049**。真实tracker、事件codec、PDA、runtime与durable存储，完成／取消两反例失败，健康两对照通过，旧详情恢复后两反例均能完成 |
| RL-02／#3193未知与完整性 | 稳定mint身份→LP／staking→估值后合并→共享余额selector／TVL | 资产列表、总额、wallet-only支出 | **已保护（定向范围）**：本轮pool／staking／WASM／selector正式suite通过；源码保留R001/R015/R046，未新验生产数据 |
| RL-04 floor必须到达实际读方 | confirmed／keeper floor→wallet／LP／account snapshot→controller | 可见余额、Max、review／confirm | **已保护（现有受控范围）**：wallet、floor、snapshot、controller正式回归通过；R049导致终态floor/refresh不到达须独立修复，不以相邻绿测豁免 |
| RL-04多步部分成功与发送资格 | sender→prepare事实／durable→恢复；session→初发／重发 | 已wrap资金、pending、防重复与广播 | **已保护（现有受控范围）**：sender／order兼容suite通过，R045/R047保护保留；未真实签名广播或keeper |
| RL-05/07独立反例与最终目标 | 当前head定向tests→真实release／3337契约 | review就绪与交付 | **局部已保护／组合未闭合**：16正式文件126项通过；scratch4项2失败2通过；release24冲突、R017/R039/R044未闭合；不能APPROVE |

**验证边界：** 实际delivery checkout上正式16文件126项通过，覆盖controller、sender、tracker、pool／wallet／staking、真实固定WASM、共享余额selector、snapshot／expiry、订单发送兼容及两个form suites。新scratch先用较宽场景发现，再收敛为下述最小序列；最终4项中2个预期业务断言失败、2个健康对照通过，两失败case内部的receipt恢复对照通过。scratch备份到本机`/tmp/trd116-review/`后移除，业务HEAD/tree不变、checkout clean；未新增永久测试／业务提交。历史当前同tree的type/lint/build证据仍只按原记录复用，本轮没有新跑全量、typecheck、构建、浏览器、真实钱包／广播／keeper／部署。两项Pages SUCCESS只证明已报告的分支构建，不证明最新release组合。#3407仍Draft，无人工review和inline；未发布预测或改变外部状态。

**沉淀检查：** 三文档定向docs-check仍为failed，207项既有诊断（147 missing-heading-anchor／60 unsupported-link-syntax），本轮新增行无诊断；新增R049引用使用真实标题锚点，既有round18显式锚点保持原章节归属。人工核对新增本地链接目标及diff检查通过，不称全篇链接检查通过。只在个人基础维护本次三文档，签名提交并推my-gmx；业务现场保持原样。

**R034 三项局部优化实施（2026-12-03，交付 `72ccf962a5`）：已按用户确认实施，定向新旧行为对照通过；整 PR 仍关键证据不足。** 输出／费用纯映射归入现有金额模块，review／close／confirm／准备恢复 ack 使用局部具名 handler，展示错误和阶段在返回前推导。controller 547→519行，两文件合计净增52行，收益是职责与阅读顺序清晰，不称总代码缩减或性能提升。R034 的广泛 input 抽取与清理 effect 合并仍不采纳；详见[本次实施与复审](#controller-local-optimization-20261203)。下一新编号仍 R049。

**R020 集合精简实施（2026-12-03，交付 `61428163e4`）：可选整理已完成，本次 delta 定向复审通过；整 PR 仍关键证据不足。** VI 筛选与价格覆盖守卫共用现有 memo 返回的 requiredMarkets Set，异常／加载路径仍保留市场作用域；生产仅一个文件17增21删，净少4行。开发／交付各3正式文件37项及1个scratch内54组新旧对照通过，类型／lint／格式与diff通过。原R020保持已闭合，下一新编号R049，细节见[实施记录](#quote-scope-optimization-20261203)。

**第十九轮维护性／品味 review（2026-12-03，交付 `17786d9a38`）：未发现需要新增编号的维护性缺陷，整 PR 仍关键证据不足。** R048／R020 优化保留；报价 hook 的所需市场集合可以局部合并，最终 Set 副本在54组受控对照中保持报价／错误／加载状态一致，格式化后净少4行，归入 R020 可选后续，不重开、不新增 R049。正式16文件126项通过；release22冲突及 R017／R039／R044 继续开放。详见[第十九轮记录](#round19-20261203)，下一新编号仍 R049。

**R048／R020 授权优化（2026-12-03，交付 `17786d9a38`）：R048 已闭合，R020 的估值／持仓可选精简已实施；本次 delta 定向复审通过，整 PR 仍关键证据不足。** 复用 provider 的 qualified 支付余额及共享 token 合并，刷新绑定原 owner/key；GM／GLV composer 只负责估值，持仓集中后置合并。细节、证据与恢复约束见[优化实施记录](#r048-与-r020-优化实施与定向复审2026-12-03)。下一新编号仍 R049。以下第十八轮记录保留实施前版本的审查结论。

**第十八轮维护性／品味 review（2026-12-03，`1de27868d6`）：整体仍关键证据不足；新增 [R048](#r048)（P3，建议收敛支付余额读取与合并 owner），[R020](#r020) 补充余额与估值耦合的可选精简证据，不重复编号、不重开已修复的 capacity／VI 子项。** 局部替代已受控验证，尚未实施业务修复；详见[本轮记录](#round18-20261203)。下一新编号 R049。历史 R047 修复结论继续有效。

本文件是 TRD-116 / [PR #3407](https://github.com/gmx-io/gmx-interface/pull/3407) 多轮 review 的统一问题落点。**上一切片 R047 授权修复与定向复审（2026-12-03，交付 head `1de27868d6`）：R047（P2）已闭合，修复 delta 通过；整 PR 仍关键证据不足。** 成功创建事实已持久化，可信 keeper 终态独立对账；长期空历史／确认写入失败不再误清 pending，近期真实过期保留退出路径。详见[修复复审](#r047-授权修复与定向复审2026-12-03)及原[R047](#r047)。R015／R008、R001、R045、R046 的最新修复保护保留；R017/R039/R044 补证／决策及 release 最终组合仍未闭合。历史判断只对应各自版本，不代表本版需求验收或合并就绪。

## R047 授权修复与定向复审（2026-12-03）

**结论：R047（P2）已闭合，本次修复 delta 定向复审通过；整 PR 仍关键证据不足。** 用户明确授权实施，继续原开发线并精确转入既有 delivery／同一 Draft #3407；排除继承 #3337 的业务归因，不升级前置，不改其他开放项或 release 冲突。原失败序列和真实性依据保留在 [R047](#r047)，下一新编号仍 R048。

**修复契约：** 现有 durable submission 在广播前保存 `broadcastSlot`，成功确认后保存 `confirmedRequestSlot`；后者是观察到的确认及余额 floor，不声称 finalized 或 keeper 已执行。恢复不会用后来的 null history 抹掉确认事实。runtime 先查询现有可信 tracker，成功完成／取消可独立确立结果；在异步返回后复核 request＋signature，保留终态 floor、刷新、交易链接和反馈路径。没有终态且证据不足继续保留 pending，controller 继续阻断重复 review／提交并保留 Check status；confirmed 的明确链上错误仍按失败处理，没有把 confirmed 变成永不回滚。

**存储失败与旧记录：** 初版仅加格式版本和成功字段，复审发现确认写入失败后仍可误过期，因此追加一条有独立提交的补强，不改写首条历史。最终不依赖版本号：旧记录缺少广播／成功事实时保留未知；新记录即使确认字段写入失败，广播前已保存的 slot 仍限制过期证明。只有最终签名读取处于广播后小于300个绝对slot、读取节点不落后于广播和finalized slot、且finalized height已超过lifetime时，null才可用于退出。超出近期缓存时保守保留请求，而不是声称从未上链；旧代码已经删除的记录无法自动找回。prepare 原退出政策及已确认 wrap 的降级／确认保护保留，确认失败不触发新签名／自动重付。

独立常量依据：[Agave固定812c7f9的status_cache](https://github.com/anza-xyz/agave/blob/812c7f9c76916aff194cb89b235f6301c3a4b204/runtime/src/status_cache.rs#L20)以MAX_RECENT_BLOCKHASHES控制root条数，[purge_roots](https://github.com/anza-xyz/agave/blob/812c7f9c76916aff194cb89b235f6301c3a4b204/runtime/src/status_cache.rs#L239)按root cutoff移除旧条目；[solana-sdk固定9f76afc的clock](https://github.com/anza-xyz/solana-sdk/blob/9f76afc40236a96d722a330e5962748721611d20/clock/src/lib.rs#L149)定义300。使用小于300的绝对slot差，按标准recent-cache保留契约取保守范围；不假定归档可用、不用墙钟推导旧记录。共享expiry helper只新增可选范围证明、参数改为对象；订单与短时发送调用不传该范围，原政策不变，全部生产调用和既有测试适配。

**版本与交付：** 原开发起点 `eeff632a6e`，delivery起点 `df6090a825`，同tree `1851e402d5`。开发两条签名提交 `aead43d18f`→`19925723c6`，精确签名cherry-pick为delivery `d81e14dedf`→`1de27868d6763d65bbf5b745fc1c2c1ed550eb38`，保留顺序、message及逐提交tree；首对tree `b6d3807275`，最终同tree `e250ffda1733d4b2e3db9bd052618fc113c72688`。四条新提交均验签G，开发8个既有无关格式文件逐一SHA256原样保留、不混入业务提交，delivery clean。两条业务线分别推my-gmx／origin，同Draft正文更新实际契约与验证。

| 经验／规范 | 当前触发路径 | 最终消费者／外部效果 | 证据与结论 |
| --- | --- | --- | --- |
| RL-04：成功事实和未知不能互相覆盖 | sender→strict storage→live／restore→creation reconcile | executionPending／confirming、重复提交阻断和检查入口 | 已保护：真实sender＋SDK/WASM＋本地合成签名；新／旧／确认写入失败×live／reload×完成／取消／无终态18组，断言runtime与durable结果 |
| RL-04/05：多步部分成功不能丢准备资金 | 首prepare确认→后续拒签／链上失败／preflight／过期／写入失败→restore | prepared/wrappedLamports与ack前阻断 | 已保护：复用已有实际sender七种失败组合，正式suite通过；恢复检查不重新签名或广播 |
| RL-02/04：外部未知不是确定失败 | 最终状态读取→recent-cache边界＋finalized lifetime | 近期真实过期可退出，长期未知仍可恢复 | 已保护：共享既有table扩展299／300／301边界、落后节点；scratch检查两次读取跨过边界、初次未知真实过期及长期模糊广播 |
| RL-04/07：独立终态与迟到身份保护 | trusted tracker→request＋signature重查→terminal slot floor→refresh | completed／cancelled、原创建与keeper回执、余额新鲜度 | 已保护：完整终态无需creation历史；scratch注入creation RPC抛错、替换signature／迟到结果，原记录不被旧结果清理；tracker与floor既有suite通过。最终UI消费为源码追踪，未新做浏览器 |
| RL-05/07：能失败的反证与实际交付身份 | 旧缺陷→新增回归→两目录验证→逐提交tree | 修复闭合判断与同Draft；release组合独立 | 已保护／组合未闭合：新增持久化回归it初版在旧代码有36处目标断言失败；修复后两目录各6文件141项通过。release仍22冲突，不把delta通过当整PR APPROVE |

**实际验证：** 开发和clean delivery各6文件／141项通过（sender、tracker、controller、holdings slot tracker、共享expiry、order sender）；两处app TypeScript、8文件零warning ESLint、定向Prettier和diff检查通过。生产app build两目录分别成功（开发 56.40 秒／交付 52.99 秒），8GiB命令级Node设置。新增一个R047 table it，扩展共享expiry既有table，没有新测试框架。11项补充scratch覆盖确认写入失败、legacy升级、近期真过期、confirmed后链上错误、终态独立于creation RPC、异步替换、malformed记录、history失败及cache边界；备份后精确移除。首次补充组合中一个真过期断言撞上fake timer触发的并行check，等待已有check退出后重验通过，不改生产语义。现有依赖注解、locale import、Sass、Browserslist及chunk-size警告保留；无新增产品本地化文案。

**文档与远端：** 三文档定向链接检查仍报193项（137 missing-heading-anchor、56 unsupported-link-syntax），来自既有显式HTML锚点／复杂语法限制；变更行中的三项对应已存在的R047显式锚点，新增修复标题链接无诊断，人工核对目标和diff通过，不称全篇文档检查通过。远端已核对最新head，仍OPEN Draft／CONFLICTING；本次推送自动触发的Pages检查仍运行，不冒充CI已通过。

**边界：** 没有全量测试、新浏览器／真实钱包／广播／keeper／部署，也未证明生产RPC出现历史缺失的频率。R017、R039、R044、开放前置 #3337（本线继承固定 `58669046a4`）和release `af5e06dca7`的22冲突继续独立；最新前置仍 `a54b8489ff`，未将其新增差异算入116。个人基础只沉淀本表／issue／RL，不混入业务PR，不改Linear、不发review评论／请求、不转Ready或合并。

## R015／R008 修复与定向复审（2026-12-03）

**结论：R015（P2）与 R008（P3）已闭合，本次修复 delta 定向复审通过；整 PR 仍关键证据不足。** 用户确认真实性后授权实施，继续原开发线，精确转入同一 Draft #3407；不升级前置 #3337，不改其他开放项或 release 冲突。两项原问题、误判排除及实际影响边界保留在原编号下。

**版本／现场：** 原开发 `solana-pools-v3-trd-116` 起点 `bdaa16f6d9`，交付 `codex/solana-pools-release-trd-116` 起点 `967f2d97c9`，起点 tree 均 `dfd082fbc9`。开发签名提交 `efe7fc3abd`（R015）→`eeff632a6e`（R008），按相同拆分、顺序和 message 精确签名 cherry-pick 为交付 `08cbdf6c5e`→`df6090a825dc5aad7f9bdf5055a83e6050e4851e`。两对中间／最终 tree 逐一相同，最终 tree `1851e402d5421eb8af85956c97fdccc511acc937`。四条新 commit 均验签 G；交付相对继承前置 `58669046a4` 的 33 条 commit 本地验签全部 G。开发原有 8 个无关格式改动保留，不纳入两条提交；交付 clean。业务差异只含本次 7 个源码／测试文件。

**R015：** controller 不再用同时混入 LP/staking 来源的 `pools.isStale` 判定所有操作。估值可用性消费独立 `pools.marketError`，并沿用报价层的价格、VI、账户 slot／新鲜度检查；实际支付资产仍通过 fields 的 walletBalance 判断未知／不足。估值失败沿用现有本地化报价错误文案。相同 readiness 贯通 review、已有 review 的 onConfirm 及提交前 predicate。LP/staking 失败不会阻断 USDC 存入；LP 作为支付来源时未知仍禁止；普通 collateral 来源失败不阻 GM-as-pay 的既有保护保留。SOL/rent 预算、签名／session／pending owner 保护未动。

**R008：** 共享 CAP helper 使用对象参数并增加默认 `minPrice` 的可选 priceType；两个生产调用方及既有测试全部适配。composition 将已有 depositPriceType 传入 GLV 分支，Solana details 既有 maxPrice 选择到达数量 CAP 的美元换算；EVM 默认仍 minPrice，GM 分支原政策保留。USD cap 继续独立取严格上限，Solana 单侧／双侧零 cap 仍按原协议语义处理。没有修改报价、minimum、签名金额或链上 cap 校验。

| 经验／规范 | 当前触发路径 | 最终消费者／外部效果 | 证据与结论 |
| --- | --- | --- | --- |
| RL-02/03：来源错误必须双向隔离 | LP/staking 刷新失败→独立估值／支付来源→controller | USDC 存入 review、已有确认、提交前资格 | 已保护：健康→review→仅 LP 来源失败→仍可确认→恢复；真实 holdings RPC 解码／hook、WASM、quote、provider／form 的受控组合检查通过 |
| RL-03/04：可用性不能削弱真实资金来源 | fields walletBalance、marketError、preview.error→latest.ready | 未知／不足的实际支付资产与估值失败阻断 | 已保护：controller 永久回归覆盖支付未知、估值失败、报价错误、恢复及 LP 退出未知；既有 GM-as-pay、slot 和 wallet suites 通过 |
| RL-01/06/07：共享参数要到达全部分支 | details maxPrice→GM/GLV 分派→CAP helper→CompositionTable | 同页 CAP、TVL 与 Buyable 价格政策 | 已保护：10,000 GM、min=$1/max=$1.01 时 CAP=$10,100，实际表格包含 $10.1k；默认 EVM、equal-price、USD cap 与零 cap 对照通过 |
| RL-05：回归须能区分原缺陷 | 临时恢复旧 mixed-stale 和 minPrice 判断→新增两个 it | 最终 canReview／confirm 与 CAP 数值／DOM | 已保护：两项均在目标断言失败，恢复修复后通过；不是初始化／导入错误的假红 |
| RL-07：固定目标与发布组合分别证明 | 原开发→逐提交 tree 对照→实际交付验证→release 预演 | 同 Draft PR 与可合入判断 | 局部已保护／组合未闭合：两目录各 6 文件 29 项通过；release 仍 22 个内容冲突，未解决或验收最终组合 |

**验证：** 两个永久回归分别复用 `GmsolLiquidityController.spec.tsx` 与 `poolComposition.spec.tsx`，各新增一个 it。原缺陷反证失败后，开发与交付目录分别执行 controller、composition、pool data、holdings slot tracker、wallet balances、共享 EVM GLV helper 共 6 文件／29 项，全部通过；两处 app TypeScript、7 文件零 warning ESLint、定向 Prettier 及 diff 检查通过。开发与交付目录各自生产 app build 通过（约 61／74 秒）；交付使用 clean 源码重新构建，避免将开发目录保留的无关格式改动算成交付构建输入。现有依赖注释、locale import、Sass、Browserslist 和 chunk-size 警告保留。新错误使用已有文案，无新增 Lingui 文案。没有全量测试。

**额外组合证据与限制：** scratch 复用此前真实 holdings 读取复核，先成功获取零 LP，再只令 staking discovery RPC 失败；真实 hook／固定 WASM／quote／provider／form 保持 USDC 余额和正输出，review／confirm 按钮可用且 onConfirm 到达 submit 边界，页面仍保留通用持仓来源告警。恢复、支付余额失败、估值失败对照通过。首次运行沿用旧反例“确认后弹窗仍在”的断言，因修复后提交正常清空 review 而失败，改为检查恢复后的 review 按钮后通过，不作新业务 finding。临时 spec 已备份到 `/tmp/trd116-r008-r015-repair/` 并精确移除。transport、selector、prepare、submit 等边界受控；不代表真实浏览器／钱包、广播、keeper 或线上故障验收。

**交付与文档检查：** 开发已推 my-gmx，交付已快进推 origin，同一 Draft #3407 正文已更新实际行为与验证范围。个人基础统一维护本表、issue 摘要与 RL 经验，不把知识混入业务 PR。三文件 `agent:docs-check` 仍失败（185 项：131 个 missing-heading-anchor、54 个 unsupported-link-syntax），检查器对既有显式 HTML 锚点／复杂链接的限制继续保留；本轮新增标题锚点链接没有诊断，人工核对目标存在、diff 检查通过，不称全篇链接检查通过。本机日志 `docs-check.json`。

**来源／剩余边界：** 实时 TRD-116 七条 AC／唯一评论未变（updatedAt `2026-12-02T02:40:12.691Z`）；#3337 head 仍 `a54b8489ff`，仅继承固定 `58669046a4`，SDK／协议／WASM 版本未改。fetch 最新 release `af5e06dca76610408fcc06944901df1224a23f6e` 后，只读 merge-tree 仍 22 个内容冲突。R017 keeper 执行后未关闭恢复、R039 生产 RPC 许可／负载、R044 USD／price impact／高影响确认策略及真实页面／钱包／广播／keeper 均保留原缺口；保持 Draft，不请求 reviewer、不合并、不修改 Linear／发布评论／部署。本机 red、focused、real-read、types、lint、build、delivery-*、release-merge 和 signatures 日志均在上述 tmp 目录，临时证据不作为永久可移植依赖。

<a id="r045-r046-repair-20261203"></a>

## R045／R046 修复与定向复审（2026-12-03）

**结论：两项已闭合，修复 delta 定向复审通过；整 PR 仍关键证据不足。** 用户授权实施，按原开发线→精确转入既有 delivery→目标目录复验处理，不重建历史、不升级 #3337、不处理 R017/R039/R044 或 release 冲突。沿 gmx-pr-self-review 与当前 interface-dev/review、Solana、tests 规范，检查修复 delta、全部调用方及历史保护。R045/R046 根因、旧反例及真实性判断保留在原编号下，下一项仍 R047。

**版本及归属：** 原开发 `/Volumes/kenny/gmx/gmx-interface-trd-116-v3`、分支 `solana-pools-v3-trd-116`，起点 `53b1f43bdcb4046ff9b2a9ab6f14d9d83411d5a2`；交付 `/Users/kenny/.codex/worktrees/trd-116-draft/gmx-interface`、分支 `codex/solana-pools-release-trd-116`，起点 `4aadde8281b2467ebf9b30a211d74d951fd74a1b`。两处起点完整 tree 同为 `1a225e737330a4c357c06734aa9682c3e0738468`，均 clean。原开发提交 `0e5173ed68`→`bdaa16f6d9db52716012a1c544835e27d073a4c0`，按原顺序精确签名 cherry-pick 为 `8fffab9833`→`967f2d97c9ca7ffd417944fb895d3a814935dee5`；逐提交 tree 相同，最终 tree 均 `dfd082fbc9abc106dbe51cb35df498a5622a0abe`。所有四条新 commit 验签通过；最终 delivery 相对继承祖先 `58669046a411351e06c2c25af3d25a6490408553` 的31条提交本地签名全部 G。开发已推 my-gmx、交付已快进推 origin，并更新同一 Draft #3407 正文。

**需求／依赖刷新：** TRD-116 updatedAt 仍 `2026-12-02T02:40:12.691Z`，七条 AC 及唯一拆分评论未变，Earn 延期／TRD-269 边界不变。#3337 仍 OPEN、最新 `a54b8489ff847b43c615b7eb63c088bc9b241d74`，本线仍仅继承 `58669046a4`；SDK/WASM 0.11.0-beta.1、协议 `7fe4008292ffc09061f3a733ad9b5cd2e6235fa8` 未动。本轮 fetch 官方 release 至 `af5e06dca76610408fcc06944901df1224a23f6e`，最终交付只读 `merge-tree --write-tree HEAD origin/release` 报22个内容冲突，含10个 locales文件。旧版12文件结果仅属历史；没有修改真实工作区、解冲突或验证最终组合，也不把这些冲突当作两项局部修复阻碍。

| 经验／规范 | 当前触发路径 | 最终消费者／外部效果 | 证据与结论 |
| --- | --- | --- | --- |
| RL-04：每个主动副作用入口须有发送资格 | runtime 原 session→sender→confirmation shouldResend→原 RPC | 同一签名后续广播 | 已保护：wallet/network/flag失效后五秒仍仅首次1次，健康为3次；pending request/signature 检查保留 |
| RL-04／#3201：输入意图与已发生事实分开 | isIntentCurrent→签名前／首次广播；session→后续重发 | 新签名资格与已签交易正常传播 | 已保护：签名前 intent=false 不签不发；广播后仅改 intent 仍3次相同 bytes，不清 pending；断连、同地址换连接器及网络离开再返回补充检查通过 |
| RL-04/05：未知不当失败，晚确认可恢复 | 已持久 signature→资格失效→只读 status→runtime | 旧 owner 的 pending 与 executionPending | 已保护：旧 owner 记录保留、新 owner 无记录；迟到 confirmed 后 runtime 正常进入 executionPending，未把停止重发标成取消 |
| RL-02／#3193：局部可用不等于完整总额 | API merge/coverage→marketsError→provider TVL→页面标签 | 完整公共总TVL／健康池LP估值 | 已保护：1000→缺900时undefined→恢复1000；request/stale 同样unknown，健康池真实WASM价格仍有效、marketErrors为空；disabled合法排除、无关wallet错误不隐藏公共总额 |
| RL-07：最终版本与真实组合分别证明 | 同tree／锁／配置／WASM→开发构建／交付定向复验→release | 两条业务线一致性及发布判断 | 局部已保护／组合未闭合：逐提交tree相同、两目录正式与静态通过；release22冲突、R017/R039/R044及真实钱包／keeper证据不由局部结果替代 |

**正式回归与反证：** 复用两个 owning suite，各新增一个 table-driven `it`，未新建 harness。原代码运行2文件20项，18通过／2失败，合计六处目标 soft 断言失败：wallet/network/flag失效后三处仍重发3次；coverage/request/stale三处仍给出总额。最小修复后同组20项全部通过。sender 使用真实 SDK/WASM builder、validator、crypto signer、runtime、active session和 durable storage，RPC、status、时钟受控；pool测试使用真实 hook／SWR／WASM／provider/context，selector和账户源受控，金额为独立手算 USD30 的100+900。测试并非仅验证 mock 回调或 helper 被调用。

开发与交付实目录分别运行 `yarn vitest run --project isolated` 的相关 **12文件／100项，全部通过**。集合为 pools 下 `sendLiquidityTransactions`、`useGmsolPoolData`、`GmsolLiquidityController`、`PoolHoldingsSlotTracker`、`trackLiquidityRequest`、`marketTokenPricing.wasm`、`composeGlvs.wasm`、`poolComposition`，加 `useGmsolWalletBalances`、共享 `selectMultichainMarketTokenBalances`、EVM `depositCapacity`、订单 `useGmsolOrderTransactions`。开发12.96秒、交付24.58秒。最后仅调整测试的JSX对象创建方式以满足零warning规则，所属pool suite另跑8项通过，再对最终tree执行交付整组100项；没有以旧文件结果冒充新目标。两目录 app `tsc -p tsconfig.json --noEmit --incremental`、五个修改TS/TSX的ESLint `--max-warnings=0`、Prettier和 `git diff --check` 均通过。Node22.17.0／Yarn4.12.0／Vitest4.1.11 isolated，Node命令级8GiB。

**消费者和状态转换补证：** 两份临时 table／消费者检查通过后精确移除。R045 覆盖断连、同 owner 换连接器、Solana离开再返回，各自session失效后停止重发且晚确认与pending仍保留。R046 补真实React18 `PoolsContent/PoolsTvl/UsdValue`、真实merge/coverage／market composer、pool hook及固定WASM，确认缺项时总额为unknown且DOM不再把100标成完整TVL，恢复1000。来源／RPC／无关布局仍受控，不称浏览器验收。临时源码备份 `/tmp/trd116-r45-r46-repair-probes/`，日志 `/tmp/trd116-r45-r46-{session,consumer}-dev.log`，不是永久回归或可移植依赖。

**构建与历史保护：** 开发 `NODE_OPTIONS=--max-old-space-size=8192 yarn build-app` 通过，约65秒；最终修改仅为测试JSX写法，生产输入未变。交付源码tree／锁／构建配置／固定WASM相同，复用该生产构建，不称在交付目录重复构建。保留既有PURE annotation、locale导入、Sass、Browserslist及chunk warnings。未新增产品文案，无Lingui增量。静态追踪全部sender调用方，仅原runtime与测试helper需更新；不改共享transport／订单策略，不清pending、不重签或修改bytes，不削弱双模拟、签名校验、storage失败和多步prepare事实；相关正式回归继续通过。TVL只收紧Solana provider完整性，未改健康池compose／动作资格或EVM provider，R001持仓身份与总额保护继续保留。

**边界与恢复约束：** 反证／正式／static／build日志分别在 `/tmp/trd116-r45-r46-before.log`、`-after.log`、`-formal-dev.log`、`-formal-delivery.log`、`-pool-final.log`、`-types-*.log`、`-lint-*.log`、`-format-*.log`、`-build-dev.log`；最终release预演 `/tmp/trd116-r45-r46-release-final-merge.txt`。这些是本机运行证据，临时文件可能清理，仓库永久回归保留在原suite。未全量测试、真实浏览器／钱包签名、链上广播、真实keeper或部署。R017执行后未关闭责任、R039生产RPC许可／成本／频率、R044 USD／priceImpact／高影响确认策略仍待补证／决策；未修改Linear、发布评论、转Ready、请求review或合并。后续修复继续回原开发线，精确转现有delivery；不将本轮通过解释为完整AC验收或可合入。

**文档检查：** 三文件 `agent:docs-check` 仍未通过，179项诊断（126项 `missing-heading-anchor`、53项 `unsupported-link-syntax`），较前轮多出的6项来自本轮显式HTML锚点引用。检查器不识别该既有格式；已人工核对本轮引用目标存在、三个相关id各唯一，diff检查通过。没有修改检查器或声称文档检查全绿；本机日志 `/tmp/trd116-r45-r46-docs-check.log`。

此前十四项P2与十九项P3的评估、修复和验证保留为历史，其中P3十七项已修复，R032/R034有证据跳过；逐项依据见[十九项P3评估表](#p3-verification-20261203)及[十四项P2评估表](#p2-verification-20261203)。实际sender部分prepare确认后失败/存储失败/重建runtime已有受控组合证据，不能扩为真实浏览器、钱包、广播或keeper验收。完整历史见[TRD-116](issues/TRD-116.md)；此前只读review轮次与本轮实施记录按下文日期区分。

## 范围与维护方式

- 当前范围为TRD-116增量，排除属于#3337的实现；范围外依赖只记录影响及来源，不混入本任务缺陷。
- 后续发现继续追加到本文件，下一项从`R050`继续递增；同一根因补充原条目及新版本证据，不重复编号。编号在修复、撤回或重建分支后保留。
- 区分已证实缺陷、明确规范问题、证据缺口及可选建议。状态可用待统一处理、待补证、已修复待复审、已闭合、重开、已评估跳过、已撤回；改变判断时保留原因与对应版本。
- 统一修复时按条记录开发/交付commit、实际验证与复审结论；不能仅凭代码已改或其他测试通过标记闭合。每轮review在轮次记录追加实际head/base和新增/更新编号。
- 本文件维护问题正文及后续处理状态；issue记录保留阶段结论与验证历史，通过链接接续，避免两处同步维护同一问题。

## 问题总览

| 编号 | 问题 | 级别 | 类别 | 状态 |
| --- | --- | --- | --- | --- |
| [R001](#r001) | 估值／API市场来源失效后已知GM/GLV持仓身份消失 | P2 | 已证实业务缺陷 | 已闭合（API身份接缝修复复审） |
| [R002](#r002) | Solana零cap被composition解释为零容量 | P2 | 已证实的合法配置边界错误 | 已闭合（P2） |
| [R003](#r003) | GLV与Market解码仍有内联ABI布局数字 | P3 | 明确规范不符合 | 已闭合（P3） |
| [R004](#r004) | slot tracker使用private methods | P3 | 明确规范不符合 | 已闭合（P3） |
| [R005](#r005) | 支付代币余额绕过已知确认slot下限 | P2 | 已证实的展示与review资格缺陷 | 已闭合（P2） |
| [R006](#r006) | 有价格的disabled GM持仓从列表与后备行同时消失 | P2 | 已证实业务缺陷 | 已闭合（P2） |
| [R007](#r007) | GLV backing composition未按vault实际持有份额加权 | P2 | 已证实的组合展示缺陷 | 已闭合（P2） |
| [R008](#r008) | GM/GLV composition CAP与Buyable使用不同价格口径 | P3 | 已证实的显示口径不一致 | 已闭合（R015／R008 修复复审） |
| [R009](#r009) | 估值RPC账户接受旧slot快照且仍标fresh | P2 | 已证实的估值新鲜度缺陷 | 已闭合（P2） |
| [R010](#r010) | 终态回执丢弃keeper执行/取消交易链接 | P3 | 已证实的终态反馈缺陷 | 已闭合（P3） |
| [R011](#r011) | 正数LP输入产生零输出仍可review并构建请求 | P2 | 已证实的原子金额边界缺陷 | 已闭合（P2） |
| [R012](#r012) | GLV成员已满/超正cap仍给出可review的有效存入报价 | P2 | 已证实的容量与动作资格缺陷 | 已闭合（P2） |
| [R013](#r013) | disabled Market 的动作资格未覆盖 Shift 原始账户 | P2 | 已证实的动作资格缺陷 | 已闭合（开放项评估） |
| [R014](#r014) | 终态事件移出最新20条地址历史后持续pending | P2 | 已证实的终态恢复缺陷 | 已闭合（P2） |
| [R015](#r015) | 余额来源阻断未按实际支付资产限定 | P2 | 已证实的可用性与错误反馈缺陷 | 已闭合（R015／R008 修复复审） |
| [R016](#r016) | 价格来源失败后保留报价仍允许review与确认 | P2 | 已证实的价格可用性与动作资格缺陷 | 已闭合（P2） |
| [R017](#r017) | 已执行但未关闭请求的恢复策略尚未闭合 | P2风险 | 协议已核实的恢复证据缺口 | 待补证/待决策 |
| [R018](#r018) | GLV成员自动回退更换支付币却复用原币金额 | P2 | 已证实的输入单位与交易意图缺陷 | 已闭合（P2） |
| [R019](#r019) | Pools费用准备绕过已有Solana费用与rent读取入口 | P3 | 有证据的维护/复用问题 | 已闭合（P3） |
| [R020](#r020) | 容量与VI身份推导依赖过宽，随无关输入重复计算 | P3 | 有证据的维护/计算边界问题 | 已闭合（P3） |
| [R021](#r021) | 准备确认动作由runtime与controller重复发起刷新 | P3 | 已验证的重复工作与owner问题 | 已闭合（P3） |
| [R022](#r022) | Solana Pools未提交输入未接入既有自动更新刷新保护 | P2 | 已证实的输入生命周期接缝缺陷 | 已闭合（P2） |
| [R023](#r023) | 表单保留仅验证mock回调转发的重复用例 | P3 | 明确测试准入不符合/可精简 | 已闭合（P3） |
| [R024](#r024) | 流动性交易解码与钱包校验复制订单交易层，且字面量偏离已具名策略 | P3 | 有证据的重复策略/可删减 | 已闭合（P3） |
| [R025](#r025) | store指令解码器按ABI表复制一份，reader迁移后保留两处别名转发 | P3 | 有证据的重复实现/转发层 | 已闭合（P3） |
| [R026](#r026) | 同一plan的逐交易事实由validator、prepare、sender三处各自重解码推导 | P3 | 有证据的重复推导/结构简化 | 已闭合（P3） |
| [R027](#r027) | Pools重写主网校验、RPC超时、签名状态及空ATA判定等lib/solana既有原语 | P3 | 有证据的重复策略 | 已闭合（P3） |
| [R028](#r028) | pending记录的失败降级与prepare累加分散在sender与runtime多处且形状不一致 | P3 | 有证据的状态转换归属问题 | 已闭合（P3） |
| [R029](#r029) | 刷新路径以字面量匹配SWR key（含不存在的key），holdings读取闭包与key重复构造 | P3 | 有证据的死代码/重复构造 | 已闭合（P3） |
| [R030](#r030) | 错误文案按英文message字符串匹配，未复用订单的类型化错误分类 | P3 | 有证据的重复策略/反馈偏差 | 已闭合（P3） |
| [R031](#r031) | Solana专属表单契约放在EVM synthetics领域，stage联合类型双份维护 | P3 | 归属/类型重复 | 已闭合（P3） |
| [R032](#r032) | Pools Providers以render-prop回传仅依赖配置的静态函数 | P3 | 可选简化 | 已评估跳过（P3） |
| [R033](#r033) | 已有具名常量/工具时仍内联explorer、LP精度、U64上限与账户尺寸 | P3 | 明确规范尾项/可删减 | 已闭合（P3） |
| [R034](#r034) | controller内联输入构建、输出/费用映射等纯推导，清空输入重复四处 | P3 | 可测试性/可选简化 | 已评估跳过（P3） |
| [R035](#r035) | Pools滑点读写全局交易Allowed slippage，偏离EVM LP固定策略 | P2 | 跨功能副作用成立，策略差异已评估 | 已闭合（开放项评估） |
| [R036](#r036) | solanaTrading关闭时Pools仍可review/prepare，确认后落通用错误 | P3 | 动作资格前置与反馈不准确 | 已闭合（开放项评估） |
| [R037](#r037) | 无pending记录的拒签/失败错误按owner全局保留，换池/换输入仍显示 | P3 | 已证实的过期反馈 | 已闭合（开放项评估） |
| [R038](#r038) | Shift在切到GLV或深链时保持选中，缺EVM同款回退 | P3 | 已证实的EVM一致性缺口 | 已闭合（开放项评估） |
| [R039](#r039) | 持仓快照每5秒两次getProgramAccounts，生产RPC许可与成本未核实 | P2风险 | 证据缺口/RPC负载 | 待补证 |
| [R040](#r040) | LP program id与WSOL mint定义在domain，未归属config/gmsol | P3 | 明确规范不符合 | 已闭合（开放项评估） |
| [R041](#r041) | submissionGate新增两个无消费者导出 | P3 | 死代码/可删减 | 已闭合（开放项评估） |
| [R042](#r042) | PoolsTimeRange与SolanaLiquidityBox两份spec不满足测试准入 | P3 | 明确测试准入不符合/可精简 | 已闭合（部分采纳，误判纠正） |
| [R043](#r043) | PR正文含内部过程、相对R013/R015过期，缺flag与共享/sdk变更说明 | P3 | 交付表达/规范清单 | 已闭合（开放项评估） |
| [R044](#r044) | Solana LP表单缺价格影响、USD值及高影响/高费用确认 | P2风险 | EVM产品一致性/待决策 | 待决策 |
| [R045](#r045) | 广播后切换钱包／网络资格失效仍自动重发同签名交易 | P2 | 已证实的交易生命周期缺陷 | 已闭合：发送会话与意图分离，重发复核会话／网络 |
| [R046](#r046) | 市场覆盖部分缺失时将健康子集的和显示为完整总 TVL | P2 | 已证实的数据完整性与展示缺陷 | 已闭合：市场来源错误时完整总 TVL 保持未知 |
| [R047](#r047) | 已成功创建的请求因后续签名历史为空被判过期并清除恢复记录 | P2 | 已证实的终态恢复与反馈缺陷 | 已修复并定向复审通过（`1de27868d6`） |
| [R048](#r048) | Pools 支付余额同时由 provider 和 controller 独立读取、合并及刷新 | P3 | 有证据的重复数据 owner／可精简 | 已闭合：provider 单一 qualified owner，共享 tokens 与绑定原 owner/key 的刷新；见优化实施记录 |
| [R049](#r049--旧回执缺失时历史游标饿死后来新增的keeper终态) | 旧回执缺失时历史游标饿死后来新增的keeper终态 | P2 | 已证实的恢复／进度缺陷 | 已闭合；交付 `7d0c942dd4`，见[修复复审](#r049-修复与定向复审2026-12-03) |

<a id="open-verification-20261203"></a>

## 第十三轮后开放项逐项评估与修复（2026-12-03）

用户授权对R013、R015、R017及R035–R044逐项核实真实性、误判可能、实际影响和修复价值，值得修复的实施，不值得或尚无充分依据的跳过。起点开发`b898548e5d`、交付`3c6870f8c8`，完整tree均`33957a67ac`；两处均clean。实时TRD-116七条AC/唯一评论未变，#3337仍OPEN/`a54b8489ff`，实际继承`58669046a4`；固定协议/WASM仍`7fe4008292ff`。本轮没有整支升级前置或重建历史。

**决定：13项均已评估，10项处理（含R042部分采纳及R043正文），3项跳过自动代码修复。** 不把尚缺依据的事项算作已修复，也不因某个子问题误判就撤回整条。

| 编号 | 真实性／误判核实 | 实际影响与价值 | 决定及结果 |
| --- | --- | --- | --- |
| R013 | 成立。固定Rust的CreateShiftOperation分别validate源/目标Market，WASM只建模价格流动性；源/目标Enabled位清零仍报价的反例重现 | 提供协议必拒的Shift预览/review；未证广播成功或资金损失。补现有资格owner成本低、价值高 | 修复：Deposit与Shift共用原始Enabled检查，Shift覆盖两端；正常/禁用/恢复及disabled Withdrawal的真实WASM回归通过 |
| R015 | 成立。GM→GLV的支付数量由独立LP holdings提供，普通collateral源不是其owner；原反例重现 | 无关RPC失败阻断合法操作。反向也须保护真实支付余额，价值高 | 修复：以实际表单支付资产的balanceError作为统一readiness，贯通review和confirm；无关源失败仍可prepare，GM未知/不足及已有review后变未知禁止提交。补充确认回调反例在前一版失败、最终通过 |
| R017 | 协议确实允许execute后close skip，但尚无实际keeper自动修复/重试保证和合法close-skip运行fixture；“永久卡单/已损失”不能成立 | 恢复体验风险存在，直接清pending或把Completed header当到账反会撤销防重复保护；owner-close增加协议、资金和产品范围 | 本轮跳过代码修复，保持待补证/待决策。重读固定Close::close及Withdrawal::process，不能从协议源码证明部署keeper责任；须补keeper运行保证或明确owner恢复方案 |
| R035 | 共享Trade设置的副作用成立。EVM固定滑点是当前产品差异，不能单独推成必须删Solana已有控件 | Pools与Trade互改滑点会改变另一功能的min-output，修复价值高；删除已有UI需额外产品取舍 | 修复共享副作用：保留控件，值改为表单local state，默认复用getLpDepositSlippageAmount；选项去重排序。旧设置30bps、表单改200bps的scratch在旧版失败、新版通过；不新增持久化key |
| R036 | 成立。发送端早已拦截，不是可绕过kill switch的漏洞；readiness和错误映射有缺口 | 用户无效prepare且收到错误指引。复用已有flag hook和类型化分类，价值中 | 修复：显式true才允许review/confirm；sender仍在签名前及发送前复核，关闭时抛unavailable code并显示既有文案；关闭→已有review→禁确认/禁prepare→恢复回归通过 |
| R037 | 成立。无pending拒签错误以owner保存且未限定intent，切输入/池后仍显示；旧反例和真实runtime拒签证据有效 | 过期反馈误导用户；修复价值中。pending和storage错误的作用域不能一起缩小 | 修复：无pending失败保存opaque intent，已知失败请求保留经校验池identity；消费者只隐藏无关失败。局部prepare错误随intent/session失效；全局storage/refresh/gate错误清除旧失败scope，保持可见。pending仍按owner恢复及阻断，不能因换池清除 |
| R038 | 成立。真实路由state会在GM→列表→GLV及GLV Shift深链保留Shift | GLV出现不可用表单，未构造错误交易。局部复用成本低、价值中 | 修复：抽出EVM现有operation回退hook供两个box使用，保留availability未知时不回退的原行为；真实Solana state+memory router验证导航/深链/正常Withdrawal/加载→就绪；EVM原operations和related-markets用例通过 |
| R039 | 两次discover/5s的源码事实成立，通常约24次/分钟/钱包；生产不允许或计费不可接受尚未证实 | 潜在RPC成本/可用性风险。降低发现频率需新缓存及外部staking变化策略，未证实收益前会增加状态与陈旧风险 | 本轮跳过优化，保持待补证。对配置的生产fallback路由单次getProgramAccounts及getSlot对照均HTTP403（约0.37s/0.28s），说明当前终端访问受阻，不能认定方法级禁用或浏览器失败；没有负载测试或改代理 |
| R040 | 成立。program id位置违反现规范，WSOL/filter有重复来源；没有发现原常量值错误 | 降低后续漂移，局部修改成本低，价值中 | 修复：LP program id移至config/gmsol/program；WSOL引用现有native-token wrappedAddress；base58 filter从现有discriminator派生。真实staking/PDA/controller/vault、持仓新鲜度回归通过 |
| R041 | 成立。全src搜索仅命中定义，两项导出无人消费 | 无运行故障，删除两行可减少无效公共表面，成本极低 | 修复：删除无消费者导出，保留同一submissionGate实例及其全部行为 |
| R042 | 部分误判。PoolsTimeRange确为少数范围的多mock接线检查；SolanaLiquidityBox实际使用真实blocker、真实update decision，并验证clear/unmount，绝非只断言mock hook被调用 | 前者不满足volume门且mock查询/最终列表，维护收益有限；后者保护跨组件PWA生命周期，删除会损失有效证据 | 部分采纳：仅删除PoolsTimeRange；保留SolanaLiquidityBox并适配共享operation hook选择器。保留用例验证真实blocked状态、offer决策及释放，不按mock数量决定去留 |
| R043 | 成立。原正文仍宣称已修复重开的R013/R015，过程标签和SHA/tree占比大，flag及共享/SDK影响未交代清楚 | 容易误导review范围和验收状态；重写成本低、价值高 | 已重写同Draft #3407正文，按实际能力、flag、共享/SDK影响、验证及剩余缺口组织；保留前置依赖和release冲突事实，删除内部轮次/签名过程清单 |
| R044 | 缺USD/price-impact展示及高影响确认的源码事实成立；“已证明存在≥80bps可达大额报价”尚未成立 | 有产品一致性及信息缺失风险，但存入/GLV/取出/Shift的影响字段覆盖不同，统一门槛还需明确；不能把滑点保护误称为保护报价本身 | 本轮跳过UI/确认策略扩展，保持待决策；不删除priceImpact字段来掩盖缺失。固定WASM/USDC单边存入1、100、10000单位的负影响约9bps，1000000单位因max pool amount拒绝；只对应该市场/fixture，不能据此认定其他市场无高影响。需明确动作覆盖、unknown策略、阈值与费用口径后实施 |

**实现及交付身份：** 原开发线签名提交`0ac4ca28b73065a08bad3c1ca3eba475fff78120`，精确签名cherry-pick至原交付线`a09acffd0d344d72fc466c88e066e6a3c365cfc0`；两侧完整tree同为`20bc05d53f3401462602b878b3016a76d47ec300`。新commit验签有效，交付固定前置之后28条commit均为GPG Good；开发已推送my-gmx，交付已推送origin，同Draft #3407正文已按最终行为重写。未升级前置或改写既有历史。

**验证与复审：**

- 初始三文件28项中4个目标用例失败、24通过，失败落在Shift两端原始Enabled、GM-as-pay误阻断、flag前置和共享滑点；修复后28项通过。随后新增“已有review后实际GM余额未知”的确认回调反例在中间版确切失败，统一readiness后通过，不仅依赖disabled按钮。
- 最终正式相关集合：isolated 10文件73项，shared 2文件8项通过，合计12文件81项。最后错误scope补充后受影响controller/tracker/sender三文件36项定向复跑通过；原未变集合复用，不声称全仓测试。
- 补充scratch覆盖local滑点、真实runtime拒签及failedIntent、真实Solana state+memory router的共享回退、重载已知失败请求identity、WASM影响量化。各项通过后备份到本机`/tmp/trd116-new-review-probes/`并删除，不提交辅助测试或依赖临时路径作为永久证据。
- app TypeScript、19个实际修改/新增TS/TSX文件定向零warning ESLint、Prettier及diff检查通过；最后runtime delta重验类型/lint通过。Lingui提取/编译通过，十种catalog只更新既有消息的源码位置，无新增文案。最终production app build通过（55.95秒）；保留既有注解、locale导入、大chunk及Sass警告，不改工具链来消警告。
- 原交付实目录重新执行相关isolated 10文件71项与shared 2文件8项，共12文件79项通过；app类型、19个变更TS/TSX零warning lint、定向Prettier及diff检查通过。交付选择含marketTokenPricing的相关集合，与开发81项集合不完全相同，分别计数。源码/tree、lock/config与固定WASM一致，复用开发生产构建，不冒称交付再次构建。推送未触发本地全仓/CT/SDK pre-push集合，不把未执行门禁算作通过。
- 本次文档diff检查通过；现有链接检查器对HTML显式锚点报unsupported/missing-heading，工具未通过，不作为链接全绿。新增评估链接的目标文件及`open-verification-20261203`显式id已单独核对存在，未改工具或全篇历史锚点。
- 自检覆盖本轮delta的职责与复用、协议/交易资格、guard双向、unknown/zero/单位、表单/确认消费者：保留slot floor与迟到响应拒绝、disabled持仓可见、价格错误阻断、GLV cap、严格pending存储、共享钱包锁、签名前后校验/模拟、多步部分成功恢复和keeper终态身份。未变的更早真实钱包证据不作为本轮重新验收。

| 经验／规范 | 当前触发路径 | 最终消费者／外部效果 | 证据与结论 |
| --- | --- | --- | --- |
| RL-02/03：按真实支付来源限定错误 | collateral失败→GM-as-pay；GM本身未知/不足 | 字段余额、review/confirm及prepare | 已保护：正式controller健康/失败/恢复与确认回调反例；SOL/rent仍在prepare独立核验 |
| RL-04/05：新事实撤销资格 | 原始Market Enabled变化；keeper flag关闭 | quote error、readiness、签名前/发送前复核 | 已保护：真实WASM两端禁用/恢复；flag已有review禁止submit；未广播 |
| RL-03/04：owner级pending与intent级反馈分开 | A拒签→换输入/池；重载已知失败；全局storage错误 | 当前错误、stage及全局pending防重复 | 已保护：controller/runtime scratch及正式转换；不清pending、不解析opaque intent |
| RL-01/07：复用不撤销原行为 | EVM fallback→共享hook→Solana box | 真实路由操作及EVM默认 | 已保护：EVM两suite、真实Solana路由scratch，保留加载未知边界；R042按真实断言纠正误判 |
| 测试与证据边界 | 单次RPC403、WASM约9bps、Close skip协议 | 生产许可/成本、产品门槛、keeper恢复 | 未闭合：R017/R039/R044保留；不由相邻绿色测试关闭 |

本轮处理完成不代表整PR验收或可合入。对当前release `131547ea9d7`的只读merge-tree仍有12文件冲突，与修复前观察一致；最终release组合仍须解决冲突并验证；无全仓测试、最新真实浏览器/钱包/广播/keeper或人工部署验收，保持Draft。


<a id="p3-verification-20261203"></a>

## 十九项P3逐项复核与取舍（2026-12-03）

用户要求逐条核实后再决定是否修复，优先简明正确、易审查维护。起点为开发`3938495039`、交付`1963acf675`，完整tree均为`a57c99234d`，继承前置#3337 `58669046a4`及协议/SDK `7fe4008292ff`。十九项源码现象均存在；维护建议的成立不自动意味着当前行为错误或必须重构。**最终十七项修复、两项跳过**，没有把跳过记为修复或误判撤回。

| 编号 | 真实性／是否误判 | 影响与边界 | 修复价值／决定 | 实施或跳过依据与验证 |
| --- | --- | --- | --- | --- |
| R003 | GLV/Market/VI/Mint仍有裸布局偏移，成立；未发现原值错误 | 维护布局易漏字段，非已证解码事故 | 中：局部成本小、规范明确；修复 | 对照固定Rust定义具名GLV/成员/VI/Market偏移和宽度；Mint依标准SPL字段顺序用Kit struct decoder，保留82字节、authority option、initialized及owner限制；真实字节/WASM回归 |
| R004 | tracker有private methods，成立；私有字段不属此项 | 明确规范不符，不等于floor失效 | 低但改动直接；修复 | 仅移除五个方法private；字段私有、订阅绑定、floor持久化与作用域不变；slot/恢复回归 |
| R008 | CAP按mid、Buyable按max，成立 | 同页显示口径不一致，不参与链上结算 | 中：用户可见且可局部修正；修复 | composition增可选depositPriceType，Solana显式max、EVM默认mid；数量/USD cap、两侧价格与同抵押渲染对照，旧版目标断言失败、新版通过 |
| R010 | tracker给keeper B，runtime终态仍留创建A，成立 | 完成/取消链接无法直接核对执行；终态事实本身正确 | 中：保留两种证据即可；修复 | 分别保存terminal/creation签名，最终form区分执行、取消、创建链接；A≠B完成/取消、换池、新pending/新review与真实Button href核验 |
| R019 | 独立读取rent/fee，成立 | 重复超时/未知费用策略易漂移，未证旧预算错误 | 中：现有primitive能覆盖；修复 | 复用fetchSolanaRentExemptMinimums/fetchSolanaMessageFee；仅实际账户size+wallet0，fee携带context slot、null拒绝；五动作+原生SOL共六形状新旧funding逐字段相等 |
| R020 | capacity/VI依赖含无关快照与金额，成立 | 输入/timeRange触发重复WASM或身份推导；未量化页面延迟 | 中：收窄依赖即可；修复 | capacity独立memo，VI仅依账户和market/GLV/target身份；金额仍重新报价、不共享可变simulator；旧版多算、新版调用数/真实quote对照通过 |
| R021 | acknowledge后runtime/controller各刷新一次，成立 | 重复RPC和副作用owner模糊，未证资金错误 | 中：删除一处调用；修复 | 保留runtime唯一refresh owner，删controller重复调用；真实runtime/controller一次ack一次refetch对照 |
| R023 | 一个it只测mock组件转发mock回调，成立 | 无区分力、重复真实controller保护 | 中：删除即减维护；修复 | 仅删该it；小金额/unknown渲染及真实review→prepare→confirm保护继续通过 |
| R024 | Pools交易解码/钱包校验复制订单层，成立 | 重复canonical、签名/消息和费率策略易分叉，非新安全漏洞 | 中高：共享实现已有真实消费者；修复 | 删除两个副本，公共decoder/钱包validator接最小类型；Pools空LUT及协议guard仍独立、priority上限复用、keeper费局部具名；SDK字节/篡改/真实签名差分、两次模拟及订单回归 |
| R025 | 两份ABI表驱动解码逻辑及reader别名转发，成立 | 重复修复与无意义迁移层 | 中：单一decoder显式ABI参数即可；修复 | order/liquidity各传自己的静态白名单，不合并ABI范围；直用SolanaInstructionReader；真实SDK/非法账户与订单回归 |
| R026 | validator/prepare/sender重复推导相同交易事实，成立 | 易漂移费用首次归属、request和wrap判断；未证旧数值错误 | 中：返回已验证事实足够；修复 | validator返回各tx的createsRequest/wrap/preparedUser/tokenAccounts，prepare/sender直接消费；更新blockhash后及钱包返回仍安全解码/校验；六形状funding差分与真实拆分SDK计划回归 |
| R027 | 主网/timeout/status/空ATA判断重复，成立 | 重复规则维护，缓存校验与主动检查不能混同 | 中：复用或局部单一owner；修复 | 共享mainnet常量/assert/主动verify、现有signature-status/空账户函数；15s批读与20s通用超时保留原值；tracker仍缓存、prepare/send仍主动校验，slot/坏账户/错误网络回归 |
| R028 | 降级/累加多处形状不一，成立；原来未证错误后果 | 临时字段可能漂移，部分成功恢复维护风险 | 中高：两个纯转换足够；修复 | toPrepared/confirmPreparation复用，降级清未知signature/lifetime/ownWrap，确认只累计已确认wrap；实际sender、真实SDK字节/签名、七种后续失败及重建runtime不重复计数回归；严格存储仍阻断 |
| R029 | SWR字面量过滤含不存在key、holdings闭包重复，成立 | 无效扫描/重复构造，作用域维护脆弱 | 中：用现有key owner；修复 | getSolanaBalancesKey精确mutate；poll/refetch复用memo holdingsKey/readHoldings；保留owner/RPC绑定、确认floor与迟到响应拒绝；P2最终hook/controller反例继续通过 |
| R030 | 英文message子串分类、timeout落generic，成立 | 可操作反馈不准确，文案改动会破坏分类 | 中：小类型+现有parser足够；修复 | parseError识别拒签、现有timeout/SOL error专门分类，四种Pools code稳定；未知继续generic+诊断，不套含“Nothing executed”的订单多步错误；code4001/ACTION_REJECTED/timeout/余额/未知对照 |
| R031 | Solana表单契约放synthetics、stage重复，成立 | 类型归属和运行态联合易漂移 | 中：迁移文件+type-only引用；修复 | 移至domain/gmsol/pools，stage从LiquidityOperation派生；共享组件仅type import，保留动态加载边界；app types、lint、生产构建通过 |
| R032 | render-prop回传静态函数确实存在；仅为可选建议 | 未见错误；现结构维持Solana外层lazy Providers导入边界 | 低：替换成本高于收益；跳过 | 共享层静态导入config/gmsol违反现边界，为删callback新增动态loader反而更复杂；保留现有两消费者和lazy owner，不强行重构 |
| R033 | explorer/LP精度/U64/账户size内联，成立；旧值未证错误 | 相同语义有多份来源，容易后续漂移 | 中：替换现成常量/单位表达；修复 | getExplorerUrl、LP9及派生UNIT、SDK U64_MAX、TOKEN_ACCOUNT_SIZE；GLV历史显式USD20→app单位再乘LP单位，与原10^19完全等价；真实价格/容量/WASM历史回归 |
| R034 | 内联纯推导/四处clear确实存在；仅为可选建议 | 未发现当前错误，重复少量语句不等于职责失控 | 原广泛方案跳过；用户后续确认三项局部优化已实施 | 仅将outputs/fees归入已有金额模块、命名局部handler、提前推导展示状态，见[实施记录](#controller-local-optimization-20261203)；input与intent/session/review生命周期及各处清理边界保留，不广泛抽hooks/helpers |

开发签名提交`b898548e5d3dbc5eeb206893c71b0df25cf7d926`，精确cherry-pick为既有交付分支`3c6870f8c8d044510b987b943bbff44b05035064`；两侧完整tree同为`33957a67aceca21c591dd37fd2e0d0a14023e809`，新增commit签名均G，GitHub交付commit验证为verified/valid；TRD-116相对固定前置的27条增量提交本地签名均G，历史及message保留。开发线已推my-gmx，交付已快进推origin并更新原Draft #3407正文；不新建PR或整支升级#3337。实时TRD-116七条AC/唯一拆分评论未变，#3337仍OPEN、最新head `a54b8489ff`，本线继承固定`58669046a4`。

验证证据：修复前后反例对照六文件17项中，旧行为七个目标断言失败、十项通过，修复后17项全通过（CAP、completed/cancelled签名、capacity/VI重复计算、ack双刷新、timeout）。全部14项P2原反例与本轮相关probe最终组合**49文件426项通过**；临时probe备份到本机`/tmp/trd116-p3-verified-probes/`后精确移除，不把辅助测试提交为业务成果。最终正式相关集合**27文件381项通过**；随后仅调整新增sender测试的Kit只读字节适配，所属文件11项复跑通过。新旧交易解码/钱包验证及六种计划费用逐字段差分一致，额外的真实form链接与EVM默认价格口径核验通过。保留原有controller、交易篡改/签名/WASM、slot/storage/freshness及PWA保护。

开发app TypeScript、精确修改源码/测试ESLint零warning、Prettier、diff检查通过；Lingui提取/编译成功，十种catalog只新增四条本轮文案，production app build约一分钟成功。保留第三方注解、locale静态/动态导入和大chunk既有警告；未因警告修改工具链。过程发现的新增测试只读字节TS错误已用现有copySolanaBytes修正并复验；早期harness/预期适配问题也已修正，没有跳过失败测试。格式命令误命中全量脚本曾被及时停止，八个本轮无关纯格式文件精确恢复，最终diff无该噪音；入口补明使用yarn exec prettier。

本机日志：`/tmp/trd116-p3-{counterexamples,counterexamples-fixed,probes-final,formal-final,sender-final,types-final,format-check-final,lint-check-final,lingui-final,build-final}.log`。临时文件并非永久证据；独立预期/重建条件见各问题原文及所属正式测试。实际交付目录正式同组27文件381项、app TypeScript、定向零warning ESLint、格式及diff检查全部通过（日志`/tmp/trd116-p3-delivery-{tests,types,lint,format}.log`）；新提交tree、lockfile、配置和固定WASM与开发完全相同，复用开发构建结果，不冒称交付目录重建。

| 经验／规范 | 当前触发链 | 最终消费者／外部效果 | 证据与结论 |
| --- | --- | --- | --- |
| RL-01：复用不扩大策略 | SDK bytes→公共decoder/钱包校验→Pools独立ABI/禁LUT→签名前后模拟 | reviewed消息、真实签名和广播资格 | SDK/字节篡改差分、订单+Pools正式回归；已保护，受控RPC不冒充广播 |
| RL-04：部分成功是持久事实 | 首prepare确认→后续拒签/失败/过期/存储失败→durable submission→新runtime→ack | 已确认wrap/签名不丢失、不重复累计，ack前不能新send | 实际sender+真签名七种失败组合；已保护，未验证真实页面/链上重载 |
| RL-02/04：刷新owner与floor资格 | 单一ack refresh→memo读取/key→minContextSlot/返回复核→最终hook/controller | 旧/失败数据仍unknown、不可review，恢复后可用 | 十四P2原反例加入最终426项组合，保留低slot/迟到/切换边界；已保护 |
| RL-02：显示政策与回执身份显式 | maxPrice cap→共享composition；创建A/keeper B→runtime→controller→form href | Solana CAP与Buyable一致、终态可核查，EVM默认保留 | before七失败/after17通过、真实渲染/不同签名对照；已保护 |
| 结构归属及最小充分设计 | ABI布局/类型stage/单位→领域owner；lazy Providers与controller生命周期 | 维护者单一规则来源、共享层无Solana运行时倒依赖 | 固定Rust/SPL布局、types/lint/build；R032/R034低收益跳过，未当作必改缺陷 |

T3最终复审按资金与费用、签名消息、异步状态与恢复、金额单位/有效输出、展示五遍核对本轮delta和相邻消费者，保留14项P2的floor/source-error/minimum/cap/disabled/输入/PWA保护。本次delta未发现需继续修复的已证问题；整PR仍为**关键证据不足**：R017仍缺keeper保证与恢复决策；release `131547ea9d`对新head的只读merge-tree仍12文件内容冲突，未解决和验收最终组合；本轮无全量测试、真实浏览器/钱包/签名广播/keeper或部署。已补的实际sender受控组合解除原先“完全没有串联验证”的缺口，不替代上述独立边界。

<a id="p2-verification-20261203"></a>

## 十四项P2逐项复核与修复（2026-12-03）

复核起点：开发`53a1fab593`、交付`b55e15ba10`，完整tree同为`65de68e0e7`；已继承前置#3337 `58669046a4`。逐项先尝试反证，再按固定协议/SDK `7fe4008292ff`与最终消费者判断。十四份受控探针在原版本共39例，20个业务断言失败、19例通过，十四个目标反例全部成立；它们证明合法输入或来源故障下的可达行为，不证明线上已发生同样故障，更不证明资金损失。

| 编号 | 真实性／是否误判 | 实际影响与边界 | 修复价值与决定 | 已实施的修复与关闭证据 |
| --- | --- | --- | --- | --- |
| R001 | GM/GLV估值源失败会撤销已知持仓身份，成立 | 用户资产从正常行与后备行消失；不是链上资产丢失 | 高：资产可发现性必须保留；修复 | 持仓mint与估值来源解耦；保留owner/RPC范围已知身份，数量失格为unknown；分别验证GM/GLV失败→恢复、健康GM独立、真实后备展示 |
| R002 | Solana零cap被当作零容量，成立；当前fixture未含零cap | 合法配置下TVL/CAP错误；未证实线上已用零cap | 中：协议合法边界成本小且明确；修复 | Solana显式opt-in，各零cap独立不限制；双零使用u64协议上界；单零/双零/正值与EVM默认回归 |
| R005 | 支付余额未消费确认slot floor，成立 | 旧余额可进入Balance/Max/review；未证明能绕过prepare/模拟广播 | 高：影响可花费数量与动作资格；修复 | 余额读取带minContextSlot，按owner/RPC单调接受并在最终字段/review消费；低slot、floor提高、手动刷新失败及追上恢复验证 |
| R006 | 有价格disabled GM同时被正常/后备列表排除，成立 | 持仓身份隐藏；不是资产归零或已证实无法取出 | 高：不能因禁止新存入隐藏已有资产；修复 | Solana后备列表接纳有余额或已知身份的disabled项；区分市场禁用与无估值文案；真实provider/列表反例复验 |
| R007 | backing忽略vault持有GM份额，成立 | 组合敞口图不随真实持仓权重变化；不参与结算 | 中：影响组合判断；修复 | Solana显式按gmBalance/totalSupply加权；9:1→1:9→零份额及EVM默认验证；非零成员缺数据不发布完整100%图 |
| R009 | Market/Mint/GLV/VI读取丢弃slot，旧估值仍fresh，成立 | 供给、估值、容量与报价输入可倒退；未证明资金损失 | 高：估值资格须接上已知执行事实；修复 | 账户批读取传floor并保留context范围，快照跨刷新单调，按owner/RPC/来源隔离；低slot、在途floor变化、恢复与最终hook撤销价格验证；多批不宣称原子快照 |
| R011 | 正LP输入仍可得到零输出/滑点后零minimum，成立 | 无有效接收量仍可进入收费请求计划；未执行真实交易 | 高：原子金额边界直接影响有效交易；修复 | quote拒绝无正minimum的输出，plan再次校验；GM/GLV存取、1atom/滑点边界、正常正输出及合法单边取出验证 |
| R012 | SDK模型不校验GLV成员正cap，成立 | 已知超限请求仍可review，keeper规则不能由模型成功替代 | 高：避免已知不可执行请求；修复 | 校验post-deposit成员amount与精确SDK pool value/supply（USD20）；包含GM-as-pay和collateral→GM路径；等于cap通过，多1atom／value少1atom拒绝 |
| R013 | API/raw Market禁用仍能获得存入报价，成立 | 用户可review已知会被创建程序拒绝的动作；未证明费用损失 | 高：动作资格与协议一致；修复 | 模拟入口核对固定Market Enabled位，controller消费API disabled并撤销review资格；enabled→disabled、旧确认不提交与恢复对照 |
| R014 | 可信事件落到最新20条之外即漏查，成立 | pending无法通过重复查首页推进；与R017“根本没有Removed事件”不同 | 高：恢复路径必须能遍历到已有事实；修复 | before分页、创建签名边界、单次500条/20秒上限，保留逐条扫描进度并隔离RPC；20/60/520条、missing receipt重试、runtime重建、完成/取消及持久化失败保护验证；未查完保留pending并提示同步 |
| R015 | 无关collateral余额错误阻断LP卖出，成立 | 已有可核验LP不能卖出且无提示；不是应给无关错误再加阻断文案 | 高：按动作依赖恢复可用性；修复 | collateral错误只阻断deposit；withdraw/shift仍依赖LP、报价和prepare资金预算；余额失败→卖出仍可review、LP不足仍阻断验证 |
| R016 | 价格源失败后grace内旧报价仍有提交资格，成立 | 旧价格被当作当前可交易依据；旧快照可展示与可交易分开 | 高：贯通最终review/confirm/predicate；修复 | quote消费市场来源request/stale/coverage错误；coverage仅阻断本次依赖市场；真实价格hook→WASM→controller错误/恢复及旧review不submit验证 |
| R018 | fallback改mint后把原数字解释为新币单位，成立 | 旧review已失效，但新review仍可使用错误支出意图；没有自动扣款 | 高：币种与金额必须属于同一意图；修复 | 有效first/pair mint改变时即时撤销input并清空金额；初始化、暂时缺来源及同mint tick不误清；GM→USDC fallback、新review禁止及恢复验证 |
| R022 | Solana box漏接已有输入自动刷新blocker，成立 | 尚未提交的金额可能被自动更新重载清掉；Modal已有独立保护 | 中高：复用现有生命周期保护即可；修复 | 实际SolanaLiquidityBox接useBlockAutoReload与hasPendingInput selector；有输入offer、清空/卸载释放验证；未执行真实浏览器重载 |

本轮业务提交均GPG签名有效（`%G?=G`），原历史保持不变：

| 逻辑切片 | 开发提交 | 同一Draft PR交付提交 |
| --- | --- | --- |
| 快照／身份与动作资格 | `ba784c823236559d045b689791fe6f550d604bf2` | `a3f8b056ff0e207a161d071adacb4b318cb0dfdc` |
| 输出／成员cap与组合 | `db5396de7ae743059be289cc2345e319997ce479` | `b85ba607ae6fabd14778b34ae454925a72b3abcc` |
| 终态分页／输入生命周期与文案 | `3938495039705ed8ab9135a18006a92a01084072` | `1963acf6759d43fe523c7d4db493cffb65e17b97` |

逐提交及最终tree均一致，最终`a57c99234d151e8a4c54e0d0cf63b1a14c9231c3`。开发分支已推`my-gmx`，交付分支已快进推`origin`，#3407正文按最终范围/验证/限制重写，保持Draft。十四项均完成本轮行为复审，没有“因为优先级低而跳过”的条目。R014第十一轮附带的重复事件扫描原语仍属后续维护建议，不能因P2功能关闭推断该维护建议已落实；其余十九项P3也未顺带关闭。

实际验证：原始十四个反例修复后与相关既有套件共31文件139项通过；临时探针已备份后移除，永久回归留在所属模块（余额/快照/持仓源失败/估值/零输出与cap/组合/runtime恢复/controller）。最终交付目录正式回归18文件105项全部通过（含新增多批RPC context与实际Box永久回归），开发目录PWA shared决策9项通过。两目录app TypeScript与本次所有源码/测试零warning ESLint均通过；开发目录Lingui和production app build通过（约65秒），交付源码/tree、lockfile、配置、WASM与开发完全相同，复用构建结果而不冒称交付目录重建。`git diff --check`通过。过程中的renderHook测试API错误、BigInt/import/lazy-boundary lint及增强反例失败均已修正并复跑；139项集合中一份临时probe退出出现fork终止警告，最终正式105项集合无该警告，不用临时进程退出警告掩盖测试结果。原始基线、最终139项与后续增量日志分别为本机`/tmp/trd116-p2-baseline.log`、`/tmp/trd116-p2-final-verified.log`、`/tmp/trd116-p2-final-delta.log`；临时文件可能清理，因此可重建条件与独立预期保留在各原条目和永久测试中。

| 经验／约束 | 当前触发链 | 最终消费者／效果 | 证据与结论 |
| --- | --- | --- | --- |
| RL-02：身份、数量、价格和动作资格分离 | 估值失败／disabled→progressive身份→Solana后备列表 | 已有GM/GLV身份数量仍可见，未知不冒充0或旧价 | 来源失败/恢复、真实provider与后备渲染，已保护 |
| 确认事实与轮询水位分离 | keeper slot→持久execution floor→各读取minContextSlot→接受时重查 | 钱包Balance/Max、估值与quote/controller资格 | owner/RPC隔离、低slot与迟到结果、reload后普通poll不抬执行floor，已保护 |
| RL-06：有效输出与协议cap | 输入→真实WASM→post-state cap/minimum→plan二次校验 | review与未签名计划 | 独立原子边界、exact cap、合法单边与EVM默认回归，已保护 |
| RL-03：按用途依赖 | 价格源/余额错误→quoteReady→review/confirm→提交predicate | 有关错误阻断，无关collateral错误不阻断LP卖出 | 真实价格/quote/controller与余额consumer组合；链上执行未测，代码资格已保护 |
| RL-04：终态依据与恢复 | 创建签名→有界历史游标→可信成功事件→持久floor→清pending→刷新 | completed/cancelled与余额资格 | 520条续查、缺回执重试、runtime重建、storage失败不清pending；R017仍未闭合 |
| RL-04：输入生命周期 | 有效mint变化／未提交金额→清空单位旧值／全局刷新blocker | 新review不重用旧单位、PWA决策offer | 真实React状态/WASM/Box/blocker对照，已保护；浏览器/真实钱包未测 |

未运行全仓测试、浏览器钱包签名/广播、keeper或部署。本轮未执行实际sender“prepare部分成功后失败/存储失败/页面重载”的完整组合；既有seeded pending/runtime恢复测试不冒充该证据。最终交付head对release `131547ea9d`的只读merge-tree仍报告12文件冲突，未合并前置仍为`58669046a4`；须单独解决冲突并验收，不能拿本需求分支通过替代。最终105项、types、lint及merge预演日志在`/tmp/trd116-p2-delivery-{regression,types,eslint}.log`与`/tmp/trd116-p2-final-release-combination.log`。本轮26个TRD-116交付增量提交本地签名验证全部G；前置与其祖先的历史信任/缺key状态不由本轮改写。

## 首轮来源与证据边界

发现日期：2026-12-02。审查PR head `b55e15ba108161e1a31ca815e5c66ea77a7e0305`，排除的前置#3337 head `58669046a411351e06c2c25af3d25a6490408553`。开发v3 head `53a1fab593af8db7b1c59e4eb5c9875186677d42`，与PR完整tree均为`65de68e0e7d588373d25667cee197e888d2a9fd2`。以下行号属于该版本，后续定位以模块/行为为准。

首轮既有定向测试20文件218项通过，但两项新反例在目标业务断言失败。完整经验应用账本、实际运行范围、日志及集成限制见[首轮复审](issues/TRD-116.md#当前-head-深度复审2026-12-02排除-3337)。临时探针已从业务目录移除；本机`/tmp`副本和日志可能被清理，不能作为唯一长期证据，下面保留可重建的失败序列及独立预期。

<a id="r001"></a>

## R001 — 估值／API市场来源失效后已知GM/GLV持仓身份消失

**状态：已闭合（2026-12-03，开发 `53b1f43bdc`／交付 `4aadde8281`）。级别：P2。类别：已证实业务缺陷。** 第十四轮在 `a09acffd0d` 重开的 API 身份接缝现已修复；静态支持 mint 负责持仓发现，API raw markets 只决定估值资格。首次 raw 不可用、partial／整份失效、持续刷新与恢复、真实后备 DOM、完整总额及交易资格已作定向验证，见[本次实施与复审](#r001-repair-20261203)。此前[关闭结论](#p2-verification-20261203)仅覆盖 RPC 故障，以下重开证据继续保留。

**第十四轮新证据与定位：** [useGmsolPoolData.ts:39](https://github.com/gmx-io/gmx-interface/blob/a09acffd0d344d72fc466c88e066e6a3c365cfc0/src/domain/gmsol/pools/useGmsolPoolData.ts#L39)以当前`rawMarketsInfoData`派生GM addresses，随后余额查询token全集（:68）、progressive身份（:114）都依赖它。`knownHoldings`（:107）虽按owner/RPC记住非零mint，却仅以地址数组返回；[GmsolPoolsDataProvider.ts:77](https://github.com/gmx-io/gmx-interface/blob/a09acffd0d344d72fc466c88e066e6a3c365cfc0/src/domain/gmsol/pools/GmsolPoolsDataProvider.tsx#L77)先枚举当前progressive，再检查known地址，无法为已缺席的mint补行。GLV有静态配置身份，不代表GM也已完全解耦。

当前可达的上游契约并非任意错误输入：`mergeMarketsConfigValues`（`sdk/src/utils/markets/utils.ts:727`）对没有value的config执行continue；继承自#3337的`getGmsolMarketValuesGaps`明确允许部分缺项、保留其他市场（正式测试`composeGmsolTradeData.spec.ts:120`），`useGmsolRawMarketsInfo.ts:125`又在整份快照过期时返回undefined。本条不要求修改#3337的coverage/grace策略；归因是116新增持仓消费者将“当前可估值集合”再次当作资产身份全集。

**可重建的失败序列（真实React18 createRoot／SWR／固定WASM／pool hook／provider／UnavailablePoolHoldings，RPC数据边界受控）：**

1. 同一owner、RPC，fixture中配置GM `DAY6Qr1FKgJQFvjJAhFUZUWHzx8UbbbkRmt6G6AYswWG`及另一健康GM；前者wallet `1500000000` atom、staked `1688520428` atom，均9 decimals。初始withdrawal余额和known地址断言通过。
2. 仅使该GM缺少API value：以真实`mergeMarketsConfigValues(configs, [healthyValue])`产生partial raw，并先断言`getGmsolMarketValuesGaps`为`isStale:false / missingMarketAddresses:[mint]`。余额mock严格按调用方tokens返回，避免用仍返回全部mint的fixture掩盖身份过滤。等待另一GM重新估值成功后，known仍含原mint，但其progressive项undefined、真实后备DOM无mint；两项目标soft断言失败。健康GM独立成功。
3. 独立用例将raw设undefined，对应上游grace过期的输出契约；known仍含原mint，progressive与后备行同样消失。此分支动态验证116消费者，未动态推进上游grace计时器；过期触发由源码确认。
4. 两例均恢复原raw，wallet/staked重新可见的对照通过；不是setup失败或不可恢复的永久丢失。

**影响与最小修正：** 用户已有资产从正常列表及后备行同时失去身份，违反AC3/5；API警告不能替代逐资产展示。部分缺项还可能让`GmList.tsx:206`只枚举剩余GM的unknown检查漏过、计算不完整总额；该后果本轮为源码推理，未渲染完整GmList，不作为第二个独立缺陷。不是链上资产丢失、错误支出或资金损失。以已核验支持的GM配置／owner-RPC已知身份保留身份及必要余额读取范围，将当前估值资格单独消费；数量确实不可核验时显示Unavailable，不能回填旧价、伪造0或放开交易。保留静态GLV身份、disabled持仓、owner/RPC隔离、execution floor及其他健康池可用性。

**追加关闭条件：** 在此前RPC来源失败／恢复条件外，补API values部分缺项、整份raw失效及恢复，断言真实后备身份、数量资格、完整总额unknown与交易禁用；覆盖owner/RPC切换不泄漏旧身份。不能只断言knownHoldingAddresses仍包含mint。

以下原发现保留为历史依据：

**P2，已证实：GLV账户源失败会移除已知持仓身份。** `useGmsolPoolData.ts:188`将GLV失败转为`glvs: []`；54/94行又以成功解码的glvs作为余额mint列表及progressive身份全集。健康GM保留，但两个GLV的正常行和UnavailablePoolHoldings后备行都失去输入。真实hook探针先加载wallet123/staked456 GLV，再仅令GLV账户源失败：GM wallet100保留、glvError明确，但GLV progressive项变undefined；经真实GmsolPoolsDataProvider/UnavailablePoolHoldings渲染，mint身份也不存在。页面仍有警告，不是静默显示零，但警告不能替代资产身份。最小修正：将已配置且已核验的mint身份/余额读取与估值账户可用性解耦；估值失败仍保留不可估值持仓，身份/余额未知时明确unknown、禁止交易，保留owner/floor隔离，不使用旧估值冒充新鲜。单个GLV账户解码失败当前还会使整个fetchGlvAccounts拒绝，两个GLV一起受影响。

失败序列：同一owner成功加载wallet123/staked456 GLV→仅GLV账户来源reject→GM余额仍为100且GLV error存在→GLV progressive项为undefined，真实GmsolPoolsDataProvider/UnavailablePoolHoldings渲染中没有该mint。来源读取被mock，hook、WASM及后备展示组件为真实实现；未向线上注入故障。

第三轮同根补证：`useGmsolPoolData.ts:46`在pool accounts来源error时将`current`撤销；71–72行因此不再compose，最终`progressiveDepositMarketTokensData`也丢掉已知GM。真实RPC批读取/Market与Mint解码、WASM及最终hook的探针，先加载有效GM身份及wallet/staked，再仅令pool-account transport reject；主动refetch拒绝并重新验证SWR直至`marketError`存在，原mint的progressive项变undefined。此探针到达hook身份断言失败；本轮没有再次渲染完整GM后备列表，provider依赖该progressive的链路由源码确认，不能冒充本轮GM页面实测。与GLV来源失败属于同一“估值来源撤销资产身份”保护边界，补入R001，不新增编号。

**关闭所需证据：** 分别覆盖同一owner健康加载→仅GLV来源失败/仅pool accounts来源失败→恢复，断言已知身份与仍可核验的wallet/staked数量留在降级展示；数量失去资格时明确unknown，不能使用陈旧估值或放开交易。仅GLV失败时健康GM不被阻断；owner切换和slot floor保护继续有效。

<a id="r002"></a>

## R002 — Solana零cap被composition解释为零容量

**状态：已闭合（本轮P2复核；见[逐项评估](#p2-verification-20261203)）。级别：P2。类别：已证实的合法配置边界错误。**

**P2，合法配置边界已证实：composition误读Solana零cap。** `composeGlvs.ts:69`将原始maxValue/maxAmount直接放入共享GlvMarket；`useCompositionData.ts:94`调用EVM `getMaxUsdCapUsdInGmGlvMarket`取两cap的min，任一零即显示`TVL/$0`。固定协议`7fe4008292ff:programs/store/src/states/glv.rs`的validate_balance仅在对应cap>0时校验；零是该项不限制，getGlvMintable已正确实现这一点，composition未接续。探针修改真实fixture的首个constituent value-cap字节为0，经真实decoder和WASM compose，再走共享cap helper；amount cap为2,000,000 GM、独立$1价格时应为$2,000,000，实际0。两份原始fixture当前所有cap均正，未证实线上已出现零cap；这是合法协议配置下的显示错误，未证明错误签名或资金损失。最小修正是在Solana适配/容量owner统一此语义供composition消费，EVM保留原默认；两cap均零时明确表达不限制/协议上界，不伪造零容量。

失败序列：真实GLV fixture首个成员的value-cap字节置零，保留正amount cap→真实decoder/WASM compose→composition所用共享helper。amount cap为2,000,000 GM、独立$1价格，应得$2,000,000上限，实际0。固定协议依据：[GlvMarketConfig::validate_balance](https://github.com/gmsol-labs/gmx-solana/blob/7fe4008292ffc09061f3a733ad9b5cd2e6235fa8/programs/store/src/states/glv.rs#L629)。当前两份原始fixture所有cap均正，因此只确认合法配置边界，未确认当前线上触发。

**关闭所需证据：** 对amount cap/value cap分别为零、均为零及均为正的合法配置验证composition最终TVL/CAP；与固定协议的零值语义一致，并与容量headline口径协调。保留EVM默认行为，不把当前未观察到的线上配置写成已触发故障。

<a id="r003"></a>

## R003 — GLV与Market解码仍有内联ABI布局数字

**状态：已闭合（本轮P3复核；见[逐项评估](#p3-verification-20261203)）。级别：P3。类别：明确规范不符合。**

**P3，明确规范尾项：ABI具名化尚未覆盖整条116增量。** 前轮stakingAccounts与report两文件修复有效，但`decodeGlv.ts:20–48`的store/mint/count、成员字段、rebalance offsets仍内联，`fetchPoolAccounts.ts:35`仍内联Market store的216/248边界。按当前ABI规范在所属decoder具名并关联固定版本即可，不要求通用框架，未发现这些offset当前计算错误。不能把两个文件完成扩大为整PR结构规范全部闭合。

第二轮同根补证：新增文件[fetchVirtualInventories.ts](https://github.com/gmx-io/gmx-interface/blob/b55e15ba108161e1a31ca815e5c66ea77a7e0305/src/domain/gmsol/pools/fetchVirtualInventories.ts#L21)仍内联Market VI pubkey边界8920/8952、VI账户长度344、store字段40/72及版本字节8。合并在R003，不新增编号；此次确认的是具名布局规范尚未落实，未声称这些字节当前错误。具名化应在所属解码边界完成，不增加全仓ABI框架。

**关闭所需证据：** 在所属decoder内具名实际使用的字段offset/长度，关联固定协议定义；核对字段顺序、宽度和版本。保持既有合法解码、身份校验及异常拒绝语义，复用独立字节布局测试，不用生产常量反向生成测试预期。

**第十一轮同根补证（不重复编号）：** 116新增的`lib/solana/mints.ts:14–22`以DataView裸偏移82/36/44/45/46解码SPL Mint。同目录既有`lib/solana/balances.ts:29`已用kit `getStructDecoder`按具名字段解码token账户，这是本仓库对SPL布局的现行写法。Mint可按同一方式声明mintAuthorityOption/mintAuthority/supply/decimals/isInitialized/freezeAuthorityOption/freezeAuthority，保留82字节长度、option≤1与已初始化校验，偏移随字段声明消失。不新增直接依赖（`@solana-program/token`只是传递依赖）；未发现当前偏移有误。

<a id="r004"></a>

## R004 — slot tracker使用private methods

**状态：已闭合（本轮P3复核；见[逐项评估](#p3-verification-20261203)）。级别：P3。类别：明确规范不符合。**

**P3，明确规范尾项：新slot owner使用private methods。** `PoolHoldingsSlotTracker.ts:22–46`的key/notify/getState/load/persist与现行code-guidelines的“No Private Methods”冲突；字段私有不属于此问题。最小调整方法可见性，保留订阅绑定和floor行为。此项没有证明余额保护失效，优先级低于前两条业务问题。

**关闭所需证据：** 按现行规范调整方法可见性，保留私有字段、订阅绑定及floor语义；定向复验旧结果迟到、持久化失败、owner/RPC隔离与重挂载，不能因结构调整削弱数据保护。

<a id="r005"></a>

## R005 — 支付代币余额绕过已知确认slot下限

**状态：已闭合（本轮P2复核；见[逐项评估](#p2-verification-20261203)）。级别：P2。类别：已证实的展示与review资格缺陷。**

**位置与触发：** 新增[GmsolLiquidityController.tsx:65](https://github.com/gmx-io/gmx-interface/blob/b55e15ba108161e1a31ca815e5c66ea77a7e0305/src/domain/gmsol/pools/GmsolLiquidityController.tsx#L65)直接把useGmsolWalletBalances成功数据当作可花费余额；quoteReady（261行）只检查普通balances.error与LP pools.isStale，最终450行canReview未检查支付余额的slot资格。已实现的PoolHoldingsSlotTracker保护LP持仓，未传入这条支付代币读取链。既有余额hook的key仅networkId/owner，fetchSolanaBalances经SolanaRpcTracker.fetchAccounts读取confirmed账户，未传minContextSlot，并丢弃RPC context.slot。完成回调中的mutate会重新读取，但不会补上这个契约。应用有5秒全局刷新，问题不是完全不轮询。

**失败序列与独立预期：** 在同一有效owner下，真实fetchSolanaBalances/ATA推导/账户解码、真实SolanaRpcTracker.fetchAccounts、SWR及controller先读slot200、支付余额100。将真实pool tracker确认floor提高到300，控制LP上下文已追上；再主动刷新支付余额，RPC响应context.slot100、合法Token账户余额150。请求实际只有encoding/base64与commitment/confirmed，无minContextSlot；最终字段150、error undefined、canReview true。应当拒绝/撤销低于已知执行slot的可花费余额，保持unknown或明确同步状态，追上后恢复。探针仅替换getRpc返回的传输响应；钱包、报价和LP上下文受控，不含真实keeper或链上操作。

**影响与归属：** 交易确认后支付额可能回到交易前的较高值，Balance/Max及“可review”资格可以基于旧账户；LP已经追上不证明支付余额也追上。这是116新增消费者未把本任务已知floor传到底的缺陷，既有余额基础设施仅作必要契约定位，不将#3337本身重新列入审查。prepare仍重新检查资金账户且sender有模拟；本证据不证明旧余额能够绕过后续检查成功广播，也不证明资金损失。

**最小修正与关闭证据：** 为116支付余额提供owner/RPC范围的slot资格，使确认floor进入读取、接受结果和最终controller/Max/review判断；可复用现有持仓读取或扩展既有余额读取契约，不另造通用缓存/重试框架。验证confirmed/keeper floor产生后LP先追上、支付账户仍旧→旧结果迟到/普通轮询/主动刷新→支付账户追上；断言最终字段、同步/错误及canReview。保留owner/RPC隔离、真实零与未知区分；不能仅加一次mutate或只检查请求参数。

<a id="r006"></a>

## R006 — 有价格的disabled GM持仓从列表与后备行同时消失

**状态：已闭合（本轮P2复核；见[逐项评估](#p2-verification-20261203)）。级别：P2。类别：已证实业务缺陷。**

**位置与触发：** 116新Pools页面接入共享useFilterSortPools；其[178行](https://github.com/gmx-io/gmx-interface/blob/b55e15ba108161e1a31ca815e5c66ea77a7e0305/src/components/GmList/useFilterSortPools.tsx#L175)无条件排除isDisabled，默认排序的sortGmTokensDefault:31也提前排除。上游composeGmsolMarkets有意保留API仍返回的disabled market，新增composeMarketTokens能保留其wallet/staked及价格；但[GmsolPoolsDataProvider.tsx:52](https://github.com/gmx-io/gmx-interface/blob/b55e15ba108161e1a31ca815e5c66ea77a7e0305/src/domain/gmsol/pools/GmsolPoolsDataProvider.tsx#L52)只将无价格的正持仓交给UnavailablePoolHoldings。因此有价格且有持仓的disabled GM在正常列表与后备列表均无身份。

**失败序列与独立预期：** 使用真实useFilterSortPools、GmsolPoolsDataProvider、UnavailablePoolHoldings和共享context，控制selector/read model为已配置GM、wallet12、staked34、价格$1。all分类、无搜索、默认排序下先断言mint可见；只把同一市场isDisabled改为true，所有余额/价格保持不变。正常行消失，unavailableHoldings长度0，最终渲染不含该mint。应该保留已拥有资产的可发现身份和wallet/staked数量，并明确disabled/可用操作；禁止新存入与隐藏用户资产是不同条件。当前没有确认部署中已有该配置，证据覆盖合法API状态。

**影响与归属：** 违反116完整持仓展示要求，也命中#3193里Sulliven“disabled市场仍可能有仓位”的既有经验。共享过滤是继承代码，缺陷在116将新的Solana持仓读模型接入后未承接其展示语义；不是要求顺带修全量EVM列表。总Balance仍可能计入此资产，直达详情也未被此探针证明不可用，不能写成资产归零或无法取出。

**最小修正与关闭证据：** 在Solana列表/降级边界保留有wallet或staking持仓的disabled市场，只读身份/数量可以独立于可交易列表；不放开deposit，不全局删除EVM禁用筛选。验证enabled→disabled→恢复，wallet-only、staking-only、有价格/无价格、owner切换及默认/显式排序，最终可见身份不丢，不能以总额仍存在代替逐资产展示。

<a id="r007"></a>

## R007 — GLV backing composition未按vault实际持有份额加权

**状态：已闭合（本轮P2复核；见[逐项评估](#p2-verification-20261203)）。级别：P2。类别：已证实的组合展示缺陷。**

**位置与触发：** 新增composeGlvs:66–71正确提供成员gmBalance；116的PoolsDetailsContent:89直接接入共享useCompositionData。[useCompositionData.ts:104](https://github.com/gmx-io/gmx-interface/blob/b55e15ba108161e1a31ca815e5c66ea77a7e0305/src/components/MarketStats/hooks/useCompositionData.ts#L104)的backing分支逐一取得每个成员池全部long/short backing，再按token相加，全程未消费vault所持gmBalance或成员GM supply/价值权重。market图使用了gmBalance，但这不能保护另一个backing消费者；零持有成员也照样贡献整个池。

**失败序列与独立预期：** 用两个已配置、相同WSOL/USDC抵押的成员市场，各池总backing $1000、GM supply100、GM价$10；A池900/100，B池100/900。GLV仅持A池9 GM（$90）及B池1 GM（$10）。独立预期为WSOL $81+$1=$82、USDC $9+$9=$18，即82%/18%；真实useCompositionData与CompositionTable渲染50%/50%。在这个无PnL、同估值的简单合法样本中，无论按GM所有权份额还是持仓价值归一化都应得82/18，测试预期不依赖生产helper生成。没有证明当前线上恰好出现该比例。

**影响与归属：** 用户看到的是成员池整体分布，而非GLV实际backing；GLV调仓改变其GM权重时，backing图可能不随之变化，影响对流动性组合敞口的判断。算法是继承共享实现，本轮记录116新增Solana GLV消费者对当前composition需求的适用缺陷；不声称此次引入了EVM旧算法。未发现该图参与签名金额或链上结算。

**最小修正与关闭证据：** 在Solana适配/明确的composition策略中按实际持有GM份额或等价的持仓价值及各池backing比例聚合，处理零份额、未知supply/估值及舍入；优先保持共享渲染，不复制整套页面，也不未经评估改变EVM口径。验证9:1→1:9调仓、某成员零持有、单成员及USDC/USDC成员，最终图随真实权重变化；缺成员估值不能冒充完整100%敞口。

<a id="r008"></a>

## R008 — GM/GLV composition CAP与Buyable使用不同价格口径

**最新状态：已闭合（交付 `df6090a825`），P3。** 本轮补齐 GLV CAP 价格策略，独立数值／真实表格及 EVM／零 cap 对照通过，见[R015／R008 修复复审](#r015r008-修复与定向复审2026-12-03)。以下重开证据保留为修复前历史： 先前 GM 分支的 maxPrice 修复仍有效；新增参数没有传到 GLV 分支，是同一容量展示 invariant 的遗漏消费者，不新编号。此前“已闭合”仅保留为历史。

**当前定位：** [useCompositionData.ts:59](https://github.com/gmx-io/gmx-interface/blob/967f2d97c9ca7ffd417944fb895d3a814935dee5/src/components/MarketStats/hooks/useCompositionData.ts#L59) 调用 GLV 分支时丢弃 `depositPriceType`；:92 的 used TVL 用 GM maxPrice，:97 的 CAP 调 [glv.ts:20](https://github.com/gmx-io/gmx-interface/blob/967f2d97c9ca7ffd417944fb895d3a814935dee5/src/domain/synthetics/markets/glv.ts#L20)，amount cap 仍按 GM minPrice 换算。Solana details 已传 maxPrice，但不是所有分支都消费。该 helper 的零 cap 适配是116增量，当前 Solana GLV 消费者属于本次范围，不重报 #3337。

**第十六轮可重建反例：** 配置内 GM/GLV 地址，GM 9位、supply 20,000 GM，价格 min=$1/max=$1.01；成员持有9,950 GM、amount cap 10,000 GM、value cap=0（独立不限制）。真实 `getGmsolGlvMintable` 得 Buyable $50.5；真实 hook 的 TVL=$10,049.5、CAP=$10,000。按同页已选 max 口径应为 CAP=$10,100。真实 React18 `CompositionTable` 渲染 `$10.0k/$10.0k`，应有的 `$10.1k` 不存在；数值和 DOM 两处目标断言失败。等价 min=max 时 CAP=$10,000，以及 EVM 既有默认换算的对照通过。金额为 USD30；有效受控 read model，不是线上行情捕获或真实WASM完整估值串联。固定协议 `GlvMarketConfig::validate_balance` 的正 amount cap／零 value cap 语义仍已独立核对；这证明展示政策不一致，不证明错误签名、链上 cap 被绕过或资金损失。

**真实性／实际影响复核（2026-12-03，用户追问）：保留P3，影响收窄。** 补充使用仓库 `glvValuation.json` 捕获的原始账户、供给、抵押品价格与时间（2026-11-27T06:54:15.303Z；记录源为rpc.gmx.io/solana/dev及oracle tickers，不冒称当前生产状态），接真实固定WASM `composeGmsolMarketTokens`／`composeGmsolGlvs`、真实CAP/Buyable函数及hook／React18表格。没有手填GM价格或修改GLV cap：WSOL-USDC vault的11个成员中5个CAP与同一max口径独立预期不同。例如 `2dVHX…` GM min约$0.8571980833／max约$0.8573174931，amount cap=2,000,000GM、value cap=$2,000,000，现实现CAP约$1,714,396.17，同max口径约$1,714,634.99，低约$238.82；另三例低约$85.60／$273.42／$126.48。GM价差是实际模型输出可达，并非只由上一轮人为1%价差制造。

将CAP替换成一致口径后重新渲染，**该历史快照的缩写DOM完全相同**：百万美元量级的一位缩写掩盖了差额。本轮没有证明当前线上可见“超限”；上一轮近cap样本是合法条件下的展示反例。影响是CAP美元口径偏差，价差更大或接近舍入边界时才可能肉眼可见；该字段不参与quote、minimum、签名金额或交易资格。建议作为小范围展示一致性修正，优先级低于R015，不能升级成交易安全或交易阻断。一项按当前行为断言的scratch通过，日志 `/tmp/trd116-r16-verify-real-v4.log`，精确数值 `/tmp/trd116-r008-captured-observations.json`，探针备份 `/tmp/trd116-r16-verification-probes/` 后删除；无真实网络／浏览器／交易验收。

**最小修正／关闭条件：** 将 Solana 明确选择的容量估值政策传至 GLV CAP 最终消费者，或用明确产品文案解释不同政策；保留 EVM 既有默认和零 cap sentinel。补 GLV 非零价差、amount/value cap 主导、零 cap、接近满额与真实表格对照；不只测 GM 分支或新增参数存在。不得为本 P3 去改协议数量上限或不必要地重构共享 helper。

**以下为旧轮次历史：**

**状态：已闭合（本轮P3复核；见[逐项评估](#p3-verification-20261203)）。级别：P3。类别：已证实的显示口径不一致。**

**位置与触发：** 116给getStrictestMaxPoolUsdForDeposit/getMintableMarketTokens增加显式maxPrice选项，保留EVM midpoint默认。[PoolsDetailsAbout.tsx:45](https://github.com/gmx-io/gmx-interface/blob/b55e15ba108161e1a31ca815e5c66ea77a7e0305/src/pages/PoolsDetails/PoolsDetailsAbout.tsx#L45)对Solana正确opt-in maxPrice；[useCompositionData.ts:157](https://github.com/gmx-io/gmx-interface/blob/b55e15ba108161e1a31ca815e5c66ea77a7e0305/src/components/MarketStats/hooks/useCompositionData.ts#L157)的GM TVL/CAP仍调用默认midPrice。同一详情两个容量展示未使用一致的价格政策，composition没有说明另取mark-to-market口径。

**反例与边界：** 合法受控min$1/max$3，long数量cap40、USD cap$1000、现存long10、short容量0。真实Solana maxPrice mintable路径返回Buyable $90，对应按该口径的cap $120；真实composition却显示CAP $80（40×mid$2）。探针直接走真实hook与CompositionTable，断言$120时实际$80。固定协议[liquidity.rs:61](https://github.com/gmsol-labs/gmx-solana/blob/7fe4008292ffc09061f3a733ad9b5cd2e6235fa8/crates/model/src/market/liquidity.rs#L61)确实以maximize=true校验deposit pool value；但amount cap本身是token数量，其美元标记可采用不同估值政策。因此此条只确认页面口径不一致，不把$80直接称为违反协议的token cap，也不据此声称误签名或资金损失。宽价格区间是放大区分度的合法样本，不是当前线上价格观测。

**最小修正与关闭证据：** 统一Solana容量政策在Buyable、tooltip及composition的消费；若composition有意展示midpoint估值，需明确标示与协议deposit容量的差别，使同页比较可解释。保留EVM默认行为。定向验证amount cap主导、USD cap主导、两侧不同价格及同抵押池；断言最终展示而不只测新增helper。此条与R002的GLV零cap sentinel不同根因，不合并也不重复计数。

<a id="r009"></a>

## R009 — 估值RPC账户接受旧slot快照且仍标fresh

**状态：已闭合（本轮P2复核；见[逐项评估](#p2-verification-20261203)）。级别：P2。类别：已证实的估值新鲜度缺陷。**

**位置与触发：** 新增`fetchPoolAccounts.ts`、`fetchGlvAccounts.ts`和`fetchVirtualInventories.ts`沿用`fetchSolanaAccounts`读取Market/Mint/GLV/VI；继承的`SolanaRpcTracker.fetchAccounts`（`lib/solana/rpc.ts:100–110`）只取value，丢弃context.slot且没有minContextSlot。`useGmsolPoolData.ts:41–46`据SWR墙钟freshness接受这批估值，50行的持久floor仅保护另一路holdings。于是“刚收到响应”和“LP数量追上执行slot”均不能证明估值账户快照已追上或未倒退。

**失败序列与独立预期：** 真实RPC批读取、Market/Mint解码、固定WASM compose及最终`useGmsolPoolData`，先接受slot200，GM supply为432441474260171、USD30价格为1138713317886953750990000000000、wallet100。把已知执行floor抬到300，holdings返回slot300/wallet90；估值transport却返回slot100，受控合法SPL Mint字节的supply为原值两倍。最终hook接受supply864882948520342、价格569356658943476875490000000000，wallet90，`isStale=false`且error undefined。两次估值请求均只有encoding/base64与commitment/confirmed。断言不接受较旧供给的业务预期失败；应拒绝/标记这批低slot估值为同步未知，追上后恢复。传输响应受控，GLV来源为空及holdings受控用于隔离；没有伪造线上发生过这组slot/supply序列。

**影响与归属：** 旧供给/池状态可以改变GM估值及由它派生的持仓价值、容量和报价输入；本轮实际动态证明GM供给/价格最终hook失去新鲜度，GLV/VI共享读取入口为静态定位，未逐一做同类动态探针。问题归于116新增估值消费者未建立所需快照契约，不将#3337继承helper本身重新列为缺陷。R005针对可花费支付余额，R009针对估值Market/Mint/GLV/VI，两条独立读取与接受边界都须闭合；修复LP数量floor不能自动关闭任一条。本证据不证明绕过签名前模拟或链上资金损失。

**最小修正与关闭证据：** 为估值来源保留network/RPC/账户身份与slot范围，跨刷新保持单调，并按已知执行事实约束读取及迟到结果接受；资格贯通最终估值/quote消费，不另造通用缓存框架。覆盖已接受较新快照→低slot刷新、在途响应后floor抬高→拒绝/同步未知→追上恢复，以及无钱包浏览、GLV/VI、RPC切换和重挂载。断言最终价格/供给、错误/同步与quote资格，而不只检查RPC参数；多批账户不冒充原子快照，保留EVM默认行为。

<a id="r010"></a>

## R010 — 终态回执丢弃keeper执行/取消交易链接

**状态：已闭合（本轮P3复核；见[逐项评估](#p3-verification-20261203)）。级别：P3。类别：已证实的终态反馈缺陷。**

**位置与触发：** `trackLiquidityRequest.ts:82`核验事件后返回keeper signature及完成/取消事实；`liquidityOperations.ts:169`却将`terminalSignature`设为`result.signature`，即创建请求的交易。`GmsolLiquidityController.tsx:461`在submission清除后使用该terminalSignature，`PoolLiquidityForm.tsx`的唯一View transaction链接也消费它。完成和取消终态均无法从该回执直接查看实际执行/取消交易中的到账/归还事实。

**失败序列：** 使用真实LiquidityOperations、恢复/持久化、request outcome tracker及事件解码，仅RPC响应受控；保存创建签名A，返回该创建已确认及身份匹配的keeper签名B事件。分别给completed和cancelled事件，运行恢复轮询后状态均正确、pending均清除，但terminalSignature仍为A。两个以B作为终态链接预期的断言失败；controller到唯一链接由源码追踪，本轮未渲染浏览器或表单链接。

**影响与最小修正：** 创建交易链接本身有效，未发现终态判断错误；此条限定为终态反馈可核查性P3，不作为交易安全问题或单独的最高优先阻断项。保留创建与执行两种签名事实，pending可继续链接创建交易，终态提供明确标示的执行/取消链接；不以覆盖创建证据或新增通用工作流解决。关闭时覆盖完成、取消、恢复、换池和下一次请求，最终链接确实指向当前请求的对应keeper交易，创建链接仍可按需要追溯。本轮没有把未消费的取消reason另拆为重复问题。

<a id="r011"></a>

## R011 — 正数LP输入产生零输出仍可review并构建请求

**状态：已闭合（本轮P2复核；见[逐项评估](#p2-verification-20261203)）。级别：P2。类别：已证实的原子金额边界缺陷。**

**位置与触发：** `simulateLiquidity.ts:132–137`直接接受GLV deposit的output_amount并按滑点生成min_receive_amount，未检查正数输入是否产生正数输出；相邻Shift路径101行已明确拒绝零minimum。`GmsolLiquidityController.tsx:261/450`只要求quote对象及一般余额/状态资格，零输出quote仍可以review；真实builder及`validateGmsolLiquidityPlan`也接受其零minimum。

**两段动态证据：** 第一段使用原始`glvValuation.json`固定账户、真实vendor WASM、`simulateGmsolLiquidity`、SDK builder及unsigned plan validator。GLV `7r3XADNMW12k8QiLPaFjW1giYMJNZzUjmDA5HiK7hAPu`，成员GM `2dVHXNgzC7vvcsDi89S6crSkX3Y6HzPgZfmWqttEzvmo`，marketTokenAmount=1 atom、long/short=0、slippage100bps；真实quote的outputAmount/min_receive_amount均为0，计划仍通过校验，spend=1 atom GM，executionLamports=200000（0.0002 SOL），另有网络费/所需rent。第二段单独render真实controller，把上述已证实quote形状作为报价边界输入、有效wallet/充足余额和read model受控；最终支付字段0.000000001 GM、输出0/min0、error undefined、canReview=true。两项保护预期分别在WASM输出正数及controller不可review断言失败；不是同一个render中串联WASM→controller，不声称已签名或广播。

**第五轮同根补证（2026-12-03）：** 零输出不只出现在GM→GLV存入。使用相同原始fixture、固定Date及真实WASM，选择上述GLV/成员GM，分别进行GM withdrawal和GLV withdrawal，tokenAmount=1atom、slippage100bps；两种quote均longOutputAmount=0、shortOutputAmount=0、两侧min_receive=0。真实SDK builder及unsigned validator均通过，分别支出1atom GM/GLV并含200,000lamports执行费。独立render真实controller，输入0.000000001 GM，报价边界提供这组已证实双零形状，LP钱包100GM、普通余额读取成功，最终输出0、error undefined、canReview=true。WASM/build/validate两项及controller一项均在目标业务断言失败；不是同一render串联真实WASM，也没有动态验证GLV withdrawal的最终controller。此轮确认UI/未签名计划可达，不将GLV取出中间GM舍入、keeper最终执行或burn扩大为已验证；不能因有一侧0便拒绝合法单边取出，应检查两侧合计有效输出及相应minimum。合并R011，不新增编号。

**独立协议核对与影响：** 固定Rust `7fe4008292ffc09061f3a733ad9b5cd2e6235fa8`的`crates/sdk/src/glv/model.rs:35`允许舍入出0；`programs/store/src/ops/glv.rs:460`换算后调用`states/glv.rs:832`的validate_output_amount，后者只要求amount≥min_glv_token_amount，0≥0不会替前端拒绝。既有GLV supply下的此输入可构建无输出的付费动作，暴露dust输入与执行费风险；未实签/广播，不能扩大为已发生burn或线上资金损失，也不推断所有deposit都如此。命中原生单位/舍入及预览/费用AC，不是应增加任意USD门槛的产品建议。

**最小修正与关闭证据：** 在动作所属quote/提交资格边界检查有意义的正数输出与最小接收，复用已有Shift边界原则；按具体动作处理，不能要求所有withdrawal的long/short两侧都非零，也不硬编码最低USD。覆盖零预期输出、正1atom但滑点后minimum为0、刚好产生正的受保护输出、正常GM-as-pay及合法单边取出，断言最终controller资格及unsigned参数。prepare/签名前重算也应保留同一约束，不能仅在格式化显示层隐藏零。

<a id="r012"></a>

## R012 — GLV成员已满/超正cap仍给出可review的有效存入报价

**状态：已闭合（本轮P2复核；见[逐项评估](#p2-verification-20261203)）。级别：P2。类别：已证实的容量与动作资格缺陷。**

**位置与触发：** 新增[simulateLiquidity.ts:124](https://github.com/gmx-io/gmx-interface/blob/b55e15ba108161e1a31ca815e5c66ea77a7e0305/src/domain/gmsol/pools/simulateLiquidity.ts#L124)调用真实simulate_glv_deposit后直接返回quote；前置只检查isDepositAllowed，没有按成员存入后的GM余额/价值校验maxAmount/maxValue。getGlvMintable已经计算展示容量，但不是选中成员本次输入的guard。[useGmsolLiquidityQuote.ts:49](https://github.com/gmx-io/gmx-interface/blob/b55e15ba108161e1a31ca815e5c66ea77a7e0305/src/domain/gmsol/pools/useGmsolLiquidityQuote.ts#L49)接收成功quote，controller:261/450因此允许review。真实WASM的GLV模型仅累加余额、计算mint数量，没有这项协议执行校验；未签名builder/validator也不补此规则。与R002零cap显示语义、R011零输出是不同根因，本例输出和minimum均为正。

**可重建的失败序列与独立预期：** 使用PR固定glvValuation.json及vendor WASM，Date固定为fixture.now。GLV为7r3XADNMW12k8QiLPaFjW1giYMJNZzUjmDA5HiK7hAPu，选中可存成员2dVHXNgzC7vvcsDi89S6crSkX3Y6HzPgZfmWqttEzvmo，原余额35,106,932,177,077atom GM。分别变更真实原始GLV成员字节（entry为456+index×80）：amount cap位于entry+32，设为当前余额、value cap置0；或amount cap置0、entry+48/+56组成的USD20 value cap设为1（合法的已超cap治理状态）。真实decode后输入1GM（1,000,000,000atom），slippage100bps。两个样本均输出665,642,496atom GLV、minimum658,986,071，并通过真实unsigned build/validate，含200,000lamports执行费；“不应提供有效quote”断言失败。正cap已满/当前已超cap时再增加余额，独立协议预期均为拒绝，不依赖生产容量helper生成预期。

同一真实quote hook→SWR→WASM→controller渲染链再验证amount cap=当前余额、钱包10GM、输入1GM，最终error undefined、canReview true，预期禁止review的断言失败。钱包、selector/read model、pools上下文受控，VI来源为fixture；quote hook、SWR和WASM未mock，prepare/submit未调用。另将输入改为1USDC（shortAmount=1,000,000，GM-as-pay为0），真实WASM先mint1,164,332,923atom GM，再报775,029,476atom GLV/min767,279,181，仍未拒绝满amount cap；证明修正不能只覆盖直接GM存入。该collateral样本只验证simulator，不冒充controller/unsigned plan组合验证。

**独立协议核对与影响：** 固定Rust 7fe4008292ffc09061f3a733ad9b5cd2e6235fa8的[SDK GLV model deposit](https://github.com/gmsol-labs/gmx-solana/blob/7fe4008292ffc09061f3a733ad9b5cd2e6235fa8/crates/sdk/src/glv/model.rs#L35)没有cap guard；[keeper执行](https://github.com/gmsol-labs/gmx-solana/blob/7fe4008292ffc09061f3a733ad9b5cd2e6235fa8/programs/store/src/ops/glv.rs#L448)却按next_market_token_balance及存入后的poolValue/supply调用validate_market_token_balance。后者的[validate_balance](https://github.com/gmsol-labs/gmx-solana/blob/7fe4008292ffc09061f3a733ad9b5cd2e6235fa8/programs/store/src/states/glv.rs#L629)独立执行正amount/value cap，零仅关闭该项限制。已核对CreateGlvDeposit账户约束及operation:102–225，创建阶段校验身份、enabled、参数/余额，没有该post-deposit cap校验；创建交易模拟不能替代后续keeper规则。已知无容量仍允许用户走向注定不能执行的请求，存在网络/keeper费用及等待/取消成本风险。未签名/广播，没有证实当前线上配置已触发或本金损失，不把固定源码等同当前部署实测。

**最小修正与关闭证据：** 在GLV动作quote owner按固定协议校验本次存入后的成员GM余额与价值，复用已有容量语义并保留零cap关闭规则；不能仅禁用GLV全局Buyable=0或只看存入前headline。覆盖amount-only/value-only、刚好到cap/多1atom、已有超cap、零cap关闭、GM-as-pay及collateral→GM→GLV的实际post-state，最终quote/controller应拒绝已知违规且合法输入仍可用；准备/签名前数据更新后应保留同一资格约束。builder安全校验不必膨胀成全协议模拟器。

<a id="r013"></a>

## R013 — disabled Market 动作资格未覆盖全部真实消费者

**最新处理：** 见[开放项逐项评估](#open-verification-20261203)，本轮已处理；下方发现及旧状态保留为历史。

**状态：重开（第十二轮，当前 head `3c6870f8c8`）。级别：P2。类别：已证实的动作资格缺陷。** 原 Deposit 问题已在P2修复并验证；本轮发现同一原始账户资格约束遗漏 Shift，旧版失败序列保留在下方。

**第十二轮同根补证：** [simulateLiquidity.ts:71](https://github.com/gmx-io/gmx-interface/blob/3c6870f8c8d044510b987b943bbff44b05035064/src/domain/gmsol/pools/simulateLiquidity.ts#L71)将原始 Market Enabled 检查放在 `input.operation === "deposit"` 分支内；Shift 只核对静态 pair/目标兼容性并调用SDK模型。[controller:146](https://github.com/gmx-io/gmx-interface/blob/3c6870f8c8d044510b987b943bbff44b05035064/src/domain/gmsol/pools/GmsolLiquidityController.tsx#L146)及input路径只核对API的 `isDisabled`，未核对已读取的原始源池/目标池flags。API仍显示enabled、RPC已返回disabled是两个独立来源正常更新先后的可达状态，不要求API报错或长期失效。

**实际反例及独立协议：** 使用现有 `composeGlvs.wasm.spec.ts` 的真实fixture、固定Date与vendor WASM，选择首个可存GLV成员GM及第一个有原始账户的兼容Shift目标；输入50,000,000atom GM（0.05GM）、slippage100bps。健康样本正输出；分别只将源池、目标池base64账户byte10的bit0清零，保留其余flags/账户/价格。两个样本仍正输出，真实SDK builder与unsigned validator均通过，`tokenSpends`为源GM/50,000,000atom；“disabled应拒绝报价”的两项独立预期均失败。恢复该bit后两个健康对照通过。固定协议 [CreateShiftOperation::validate_markets](https://github.com/gmsol-labs/gmx-solana/blob/7fe4008292ffc09061f3a733ad9b5cd2e6235fa8/programs/store/src/ops/shift.rs#L100)在create执行中分别调用from/to `market.validate(store)`，后者明确要求Enabled；因此模型成功不能证明协议支持该动作。

**最终消费者与影响边界：** 另用真实controller的既有harness，API两池enabled、正数Shift quote、足够LP时error undefined、canReview true；仅加入quote error后最终error可见且canReview false，对照通过。该controller测试的quote/selector受控，和上述真实WASM/build并非同一次render串联；quote hook调用同一simulator由源码追踪确认。当前遗漏允许提供协议必拒的预览/Review入口；后续prepare的RPC创建模拟应拒绝，未证明可签名/广播成功、支付keeper费或发生损失。

**最小下一步与关闭矩阵：** 在现有动作资格owner按固定协议补齐Shift的源池及目标池原始Enabled约束，并贯通quote error/最终资格；不用新增状态或复制一套ABI策略。覆盖API/RPC一致及API滞后、源/目标分别禁用、已有review后禁用、恢复、原Deposit与合法Withdrawal边界。保持R006的disabled持仓可见及R016价格错误保护。不要将本条扩成强制重构controller，R034的有据跳过仍有效。

**位置与触发：** [GmsolLiquidityController.tsx:182](https://github.com/gmx-io/gmx-interface/blob/b55e15ba108161e1a31ca815e5c66ea77a7e0305/src/domain/gmsol/pools/GmsolLiquidityController.tsx#L182)仅在Shift分支检查poolInfo.isDisabled，deposit路径未接此资格。simulateLiquidity/createPoolSimulator把原始Market转为价格/流动性模型后，真实SDK模拟也未执行Market的Enabled guard。controller:261/450只因quote成功而允许review，未提供disabled错误。该入口可从直接详情访问，或在已打开页面时由enabled转disabled；列表隐藏不是动作边界。与R006的持仓可发现性/共享列表过滤不同，不能以修R006放开disabled存入来解决。

**失败序列与独立预期：** 使用R012同一固定fixture的成员GM，先运行enabled对照，输入1USDC、真实quote/controller允许review；再只清原始Market flags的Enabled位（含discriminator的byte10由17→16，保留其余flags），同步将selector市场读模型isDisabled=true，其他价格/余额/输入不变。固定Rust MarketFlag::Enabled为ordinal0。真实useGmsolLiquidityQuote/SWR/WASM/controller最终仍报1,164,332,923atom GM、minimum1,152,689,593，error undefined、canReview true；预期canReview false断言失败，enabled对照通过。只mock来源/钱包/上下文和未调用的prepare/submit，未mockquote及SWR，未签名或广播。该样本证明的是合法disabled原始账户与API读模型一致时的错误动作资格，未声称当前部署存在该状态。

**独立协议核对与影响：** 固定Rust的[CreateDepositOperation::execute](https://github.com/gmsol-labs/gmx-solana/blob/7fe4008292ffc09061f3a733ad9b5cd2e6235fa8/programs/store/src/ops/deposit.rs#L67)在创建时调用market.validate；[Market::validate_with_options](https://github.com/gmsol-labs/gmx-solana/blob/7fe4008292ffc09061f3a733ad9b5cd2e6235fa8/programs/store/src/states/market/mod.rs#L337)要求is_enabled，否则DisabledMarket。因此当前UI提供的是程序明确不支持的存入操作，后续创建模拟应能拦截，不声称已成功创建请求、支付keeper费或发生资金损失。命中TRD-116“不出现错误可用动作”和有效preview要求。

**最小修正与关闭证据：** 在动作所属资格边界核对当前市场enabled/disabled并向最终controller提供明确不可用原因，签名前资格不得仅依赖SDK价格模型成功。保留有资产的disabled市场只读身份，不通过全局隐藏或清空持仓处理。覆盖direct link、页面enabled→disabled→恢复、已有review后状态改变，断言最终preview错误/按钮资格；与R006持仓展示和现有Shift guard组合复验。对withdrawal/GLV选中成员及其他状态须按各自固定协议另核资格，不机械复用deposit条件。

<a id="r014"></a>

## R014 — 终态事件移出最新20条地址历史后持续pending

**状态：已闭合（本轮P2复核；见[逐项评估](#p2-verification-20261203)）。级别：P2。类别：已证实的终态恢复缺陷。**

**位置与触发：** [trackLiquidityRequest.ts:56](https://github.com/gmx-io/gmx-interface/blob/b55e15ba108161e1a31ca815e5c66ea77a7e0305/src/domain/gmsol/pools/trackLiquidityRequest.ts#L56)只请求getSignaturesForAddress(request, limit:20)，跳过失败交易后查找可信CPI终态，没有before游标或续页。[liquidityOperations.ts:153](https://github.com/gmx-io/gmx-interface/blob/b55e15ba108161e1a31ca815e5c66ea77a7e0305/src/domain/gmsol/pools/liquidityOperations.ts#L153)将未找到事件继续设为executionPending并保留durable submission；下一次Check status/5秒轮询仍从同一首页开始。地址历史包含失败及无关引用，最新20条不是该请求生命周期的完整历史。若合法完成/取消事件早于20条较新记录，终态将无法被发现，重载也不能改变查询窗口。

**可重建序列与反证：** 真实LiquidityOperations、submission持久化/reconcile、请求PDA推导及CPI事件解码，仅RPC响应受控。owner为CTDLvGGXnoxvqLyTpGzdGLg9pD6JexKxKXSV8tqqo8bN，market使用GMSOL_MARKETS首个真实配置mint，nonce为32字节零，真实deposit PDA为HpAVKBScLDnzXSpmqHZ4AQckVTUZLqC2uvWs5mJss7gt。创建签名slot100 confirmed，正确store/program/event authority/request/market/owner的completed事件slot200；正常首页直接含keeper时runtime完成并清pending（通过对照）。只加入20条更近、err非null的合法签名记录，RPC分页模型在before存在时才返回较早keeper和创建签名。连续两次真实check均未提供before，historyReads=2、transactionReads=0，stage仍executionPending、localStorage仍含本请求，完成/清pending断言失败。证明的是受控合法历史排序，不是线上已发生或真实失败交易注入；cancelled同查询路径属源码结论，本轮动态仅completed。

**影响与归属：** 请求已终结但116 runtime无法消费终态、更新终态floor或解除该owner的池操作pending；用户无法通过重载/重复Check status解决。不同于R010“找到终态却丢keeper链接”，本条根本读不到事件。不能因账户不存在就猜测已执行，也不能直接清pending来绕过防重复支付；未证明链上资金损失。

**第十一轮复用方向补充（不重复编号）：** 续查不必在Pools另写一套分页器。#3337基线`orderTracking/readOrderLifecycle.ts:30–110`已实现“以已验证创建签名为下界、before游标续页、PAGE_SIZE/总量上限/截止时间、重复签名防护、historyComplete区分未查完”的读取循环，单笔交易经`lib/solana/rpc.ts:142`的`fetchSolanaTransaction`读取（含403归一）；`decodeOrderEvents.ts`另含v0 loadedAddresses合并与内层指令提取。Pools的`trackLiquidityRequest.ts:52–87`自行实现单页读取、账户展开和CPI扫描，并另用20秒裸超时。Pools durable记录已有创建签名，可满足同一下界条件。建议把“按地址、以创建签名为界续页收集签名”抽成订单与Pools共用的读取部分，终态解码各自保留：Removed事件布局不同于订单事件，不能套orderEventLayout。若改动#3337文件的成本或归属不合适，至少在Pools沿用同一边界/游标/完整性语义，不再引入第三种历史读取策略；抽取时订单reader的现有行为与测试保持不变。

**最小修正与关闭证据：** 按请求创建边界和游标有界续查可信终态，保留进度并区分尚未查完与真正仍pending，避免每轮无界全扫；仅把20增大不能闭合。覆盖首页终态、事件第21条及多页失败/无关记录、completed/cancelled、确实未执行、重载恢复及恢复后下一次操作，保持成功交易、program/authority和请求身份校验及防重复支付。

<a id="r015"></a>

## R015 — 余额来源阻断未按实际支付资产限定

**最新状态：已闭合（交付 `df6090a825`），P2。** 已按实际用途隔离 LP holdings、支付余额与估值错误，真实读取／form 组合及永久回归通过，见[R015／R008 修复复审](#r015r008-修复与定向复审2026-12-03)。以下重开证据保留为修复前历史： [开放项逐项评估](#open-verification-20261203)修复的“普通 collateral 错误不影响 GM-as-pay”仍有效；反向的“LP/staking 来源失败不影响普通 collateral 存入”仍遗漏。根因同属按实际支付资产限定来源依赖，继续用 R015，不新编号。

**真实性／实际影响复核（2026-12-03，用户追问）：保留P2，值得修复。** 补入真实 `fetchGmsolPoolHoldings`，有效base58 owner、支持mint/ATA推导、真实tracker/SWR、固定WASM pool估值/quote、真实controller、`GmsolPoolsDataProvider`及 `PoolLiquidityForm`。受控RPC初始对staking discovery返回成功空集合、LP ATA返回null，真实读取确认wallet/staking均0，说明没有已有LP也可触发；主动成功刷新后进入1USDC存入review。只使 `getProgramAccounts.send` 抛错，池账户／VI和100USDC支付余额仍正常：实际form的购买按钮与review确认按钮都disabled、输出878,042,526atom GM不变、controller error仍undefined，调用onConfirm不进入submit。恢复该RPC方法后LP读取、资格及确认按钮恢复；必要支付余额／池估值失败对照仍禁止review。按现有行为断言的一项补证测试通过，非业务已修复；日志 `/tmp/trd116-r015-real-final.log`，观察 `/tmp/trd116-r015-real-observations.json`。

**纠正“没有提示”的范围：** 真实provider的page error会收到holdings错误；源码中 `PoolsDetailsContent` 因此显示通用 `Pool data is unavailable. Please try again.` 警告。实际缺口是表单／确认框无具体原因，不能说整页完全无提示。通用警告也不改变“不必要的LP来源失败阻断普通collateral存入”的事实。方法级失败可来自独立限流、超时、服务方法权限或读取时持仓变化，本轮不声称这些已在当前生产RPC发生。来源恢复前会阻断新购买及已有review确认；该操作没有广播，不产生该动作的网络费或资金损失。

边界：RPC响应、pool/VI来源、支付余额hook和selector仍受控，prepare stub／submit spy不触发签名；Modal/Button及无关布局使用受控壳，最终禁用逻辑来自真实form，不称原生浏览器点击验收。首次探索未等真实holdings快照就绪，已改为先完成一次真实成功refetch、确认LP零余额再注入失败，未把初始化时序当业务finding。scratch备份到 `/tmp/trd116-r16-verification-probes/` 后删除，业务HEAD/tree未变。

**当前定位：** [useGmsolPoolData.ts:229](https://github.com/gmx-io/gmx-interface/blob/967f2d97c9ca7ffd417944fb895d3a814935dee5/src/domain/gmsol/pools/useGmsolPoolData.ts#L229) 的混合 `isStale` 包含 `holdings.freshness.isStale`；[controller:344](https://github.com/gmx-io/gmx-interface/blob/967f2d97c9ca7ffd417944fb895d3a814935dee5/src/domain/gmsol/pools/GmsolLiquidityController.tsx#L344)对所有动作无条件要求 `!pools.isStale`，:505 的 canReview 及 :543 的 onConfirm 都消费该混合资格。当前 error 链未消费 `pools.balancesError`。普通 USDC→GM 支出不依赖已有 GM/staking 持仓数量，prepare 仍独立读取支付 ATA、SOL/fee/rent。

**第十六轮失败序列与对照：** 真实 `useGmsolPoolData`／SWR／固定 SDK-WASM 的 GM估值、VI和 `useGmsolLiquidityQuote`、真实 controller／active session，使用既有 `glvValuation.json` 原始账户及固定时间。USDC wallet=100、Single 输入1USDC，正常输出878,042,526 atom GM；canReview=true，进入真实 controller review。只令 holdings transport reject（`Only staking discovery is offline`），池估值／VI和 USDC 钱包保持正常：`marketError` 仍 undefined、支付字段100USDC、正输出不变，但 `isStale=true`、`canReview=false`、`error=undefined`；调用已有 review 的 onConfirm 未到 submit。期待来源隔离后的 canReview=true／submit一次两处目标断言失败。恢复 holdings 后无需重载恢复 canReview=true、isStale=false。再仅使必要支付余额源失败，最终报 `Wallet balance is unavailable` 且禁止review；池估值源失败同样禁止review，两个必要来源对照通过。

**边界和修正：** 这里 pool hook/报价/controller 真实串联；账户与holdings/VI transport、支付余额hook、selector映射和prepare边界受控，submit仅spy拦截，没有签名或广播。不是纯手填 `pools.isStale=true` 的假上下文，也没有验证 staking RPC 子步骤的真实网络故障。当前缺陷为不必要的LP来源阻断正常存入且缺提示，不是安全guard被绕过。按估值/VI、实际支付余额、持仓展示拆清资格；保留确认slot floor、支付LP未知/不足、owner/RPC隔离、必要价格/池数据及SOL预算保护。不能简单删除 `!pools.isStale`。关闭须覆盖两个方向来源隔离、已有review确认、健康→单源失败→恢复，并断言最终error/余额/资格；本轮未实施修复。

**以下为旧轮次历史：**

**状态：重开（第十二轮，当前 head `3c6870f8c8`）。级别：P2。类别：已证实的可用性与错误反馈缺陷。** 原LP卖出问题已在P2修复并验证；本轮发现同根条件仍误伤GM→GLV存入，原始历史保留在下方。

**第十二轮同根补证：** [controller:306](https://github.com/gmx-io/gmx-interface/blob/3c6870f8c8d044510b987b943bbff44b05035064/src/domain/gmsol/pools/GmsolLiquidityController.tsx#L306)仍以 `(operation !== Operation.Deposit || !balances.error)` 判断quoteReady，:492对所有Deposit显示普通余额源错误。GM作为GLV支付币来自独立的 `depositTokens`/已验证holdings，`getGmsolDepositAmounts`将其映射为marketTokenAmount，long/short均为0；普通collateral余额源不是该GM支付数量的owner，prepare独立读取GM ATA与SOL费用/rent。

**实际反例和恢复：** 在真实controller既有harness中，GLV `7r3XADNMW12k8QiLPaFjW1giYMJNZzUjmDA5HiK7hAPu`成员GM作为Single支付币，wallet为100,000,000,000atom（100GM）、输入1GM，正数glvDeposit quote/minimum。健康时canReview true；只将普通余额hook结果改为error，GM字段/100GM余额/有效quote保留，但error变为 `Wallet balance is unavailable`、canReview false，调用onReview未进入prepare。两项业务预期失败。保持该error且将输入改为101GM，仍由 `Insufficient token balance` 阻断，对照通过；恢复普通余额源并将输入还原1GM，无需重载即error undefined、canReview true，实际进入review且prepare被调用一次。普通collateral Deposit未知仍阻断和LP卖出恢复已有正式用例，本轮重跑通过。

**修正与证据边界：** 按实际支付mint/marketTokenAmount限定必需的余额源，而非只按Deposit/Withdrawal分类；保留GM余额未知/不足/过期、collateral/native存入未知及prepare的SOL/rent与simulation保护。补GM→GLV健康→无关源失败→恢复、GM不足/未知、普通币/Pair/native必要来源失败的最终字段、error、canReview及prepare对照。该新探针mock余额hook、selector、quote及prepare/submit边界，证明实际controller依赖错误，不代表该场景真实RPC/WASM/sender或链上成交组合；第五轮原始卖出反例采用真实余额hook的证据仍仅对应原场景。

**位置与触发：** [GmsolLiquidityController.tsx:261](https://github.com/gmx-io/gmx-interface/blob/b55e15ba108161e1a31ca815e5c66ea77a7e0305/src/domain/gmsol/pools/GmsolLiquidityController.tsx#L261)的quoteReady对所有动作无条件要求!balances.error。withdrawal实际支付wallet LP来自独立withdrawalTokens/holdings，prepare还会独立读取SOL、LP tokenSpends及费/rent预算；普通collateral余额并非本次取出的支出来源。最终error链没有接入balances.error，于是这一路源失败可使完整LP余额及有效报价的卖出按钮false，却无可见原因。Shift静态上也受同一全局条件影响，本轮未动态验证Shift。

**可重建序列与反证：** 真实useGmsolWalletBalances、SWR、SolanaRpcTracker余额RPC/解码及controller，仅getRpc返回的传输响应受控；LP上下文/selector/quote受控，prepare/submit未调用。GM wallet100、输入1、正数取出quote，普通余额读取成功时canReview=true。仅令该普通余额getMultipleAccounts刷新reject，LP/read model/quote保持有效，最终字段walletBalance=100,000,000,000atom GM、输出仍正、error undefined、canReview=false，两项业务预期在目标断言失败。恢复该RPC后主动mutate，无需重载便canReview=true且error undefined（恢复断言已执行并通过）。未以本探针声称真实WASM、完整sender或链上成交组合通过。

**影响与归属：** 单个不必要的来源错误扩大为退出入口不可用且用户看不到原因，违背116失败处理与正确动作资格要求；借用#3193错误范围应隔离到真实消费者的人工review经验，不能只因两种动作共用hook就共用阻断条件。R005要求支付余额不能冒充fresh，本条要求按动作判断余额来源是否关键，修复不能牺牲任一边界。不推断所有余额RPC失败时取出都应放行：LP数量未知/过期及独立SOL资金检查仍须阻断。

**最小修正与关闭证据：** 按deposit/withdrawal/shift实际消费限定余额依赖；取出保留LP资格、quote及独立funding/preflight，存入仍严格要求当前支付余额。必须阻断的来源错误贯通最终可见错误/同步状态，避免静默false；不增加推测性兜底。覆盖成功→仅collateral失败→恢复，LP源失败、deposit支付未知、SOL预算不足及切owner/RPC，断言最终余额、error、canReview和准备前资金保护；不能简单删除所有余额错误判断。

<a id="r016"></a>

## R016 — 价格来源失败后保留报价仍允许review与确认

**状态：已闭合（本轮P2复核；见[逐项评估](#p2-verification-20261203)）。级别：P2。类别：已证实的价格可用性与动作资格缺陷。**

**位置与触发：** 既有useGmsolTokensData在刷新失败后的短暂grace内保留最后正常价格供展示，同时返回error及unavailableReason=request；GmsolSyntheticsStateProvider:157–190已将该状态提供为marketsInfo.error，并有意保留展示数据。116新增[useGmsolPoolData.ts:27](https://github.com/gmx-io/gmx-interface/blob/b55e15ba108161e1a31ca815e5c66ea77a7e0305/src/domain/gmsol/pools/useGmsolPoolData.ts#L27)只接收tokensData，没有价格可用性契约，isStale:179也不含价格来源。新增[useGmsolLiquidityQuote.ts:54](https://github.com/gmx-io/gmx-interface/blob/b55e15ba108161e1a31ca815e5c66ea77a7e0305/src/domain/gmsol/pools/useGmsolLiquidityQuote.ts#L54)的error链未消费tokensDataResult/marketsInfo错误，因此保留价格仍能形成正报价。[GmsolLiquidityController.tsx:261](https://github.com/gmx-io/gmx-interface/blob/b55e15ba108161e1a31ca815e5c66ea77a7e0305/src/domain/gmsol/pools/GmsolLiquidityController.tsx#L261)据此保持quoteReady，450行canReview及487–495行onConfirm/提交意图predicate都继续允许；最终PoolLiquidityForm:208/253也只按busy/canReview禁用按钮。

**可重建序列与独立预期：** 固定glvValuation.json及其now、真实SDK 0.11.0-beta.1 WASM，选GM 2dVHXNgzC7vvcsDi89S6crSkX3Y6HzPgZfmWqttEzvmo、有效owner 3AJ51G2X6ah3mkxt7PcEfqXduJjCcBut2TjxJCEEpSjd，short侧1USDC（1,000,000atom）、long侧0、slippage100bps。真实useGmsolTokensData/SWR、useGmsolPoolData、useGmsolLiquidityQuote/WASM及controller先得到1,164,332,923atom GM、minimum1,152,689,593，canReview=true并进入review。仅让fetchGmsolPrices刷新reject为oracle refresh unavailable，再主动refetch；实际token hook已报request/error，但保留价格，最终输出不变、pools.isStale=false、form error undefined、stage=review、canReview=true。调用onConfirm后被拦截的submit实际收到一次调用，其真实意图predicate返回true；独立预期是该关键价格来源不可用时canReview=false、不调用submit且已提供的predicate不再授权。三项soft业务断言均失败。恢复同一价格来源并refetch后error清除、canReview=true，恢复断言通过。

**探针边界与影响：** 真实价格hook/快照资格、池数据hook、WASM估值/报价、controller及session/flag setter参与；价格/pool/GLV/holdings/VI来源响应、钱包/余额及context/selector适配受控。prepare返回冻结的真实quote和受控funding，submit被拦截；未完整render生产provider，未执行实际prepare、sender、签名或广播。源码另核对生产provider确实保留tokensData并发布market error，表单也直接消费上述资格。问题命中AC4有效预览/最终交易和AC5失败时不出现错误可用动作；历史#3193的“保留快照并警告”不能被新消费者解释为仍可交易。只证实刷新失败后grace窗口内漏阻断，不声称价格无限过期、minimum被改写、已广播/成交或资金损失。后续sender/链上模拟和keeper minimum保护仍存在，不代替前端明确价格可用性契约。

**归属、最小修正与关闭证据：** 这是116新增Pools消费者遗漏已有价格可用性，不把#3337既有价格hook重列为缺陷。与R005支付余额slot、R009估值账户slot及R015非必要余额来源误阻断分别去重。在quote/动作资格owner接续当前价格来源的availability，并贯通最终可见error、canReview、review后onConfirm及提交期predicate；保留供展示的快照，不为掩盖错误清空资产，也不把局部coverage扩大到无关市场。覆盖健康→已有review→仅oracle失败（grace内）→恢复、首次失败、超期、受影响/不受影响market coverage及owner/RPC切换；断言最终quote/error/按钮/submit和签名前predicate，不只测hook返回error。原冻结quote/minimum、LP及支付余额freshness、会话/钱包变更保护必须保留。

<a id="r017"></a>

## R017 — 已执行但未关闭请求的恢复策略尚未闭合

**状态：待补证/待决策。级别：P2风险。类别：协议已核实的恢复证据缺口，不认定为已证实永久卡单或资金损失。**

**已核实的协议边界：** 固定Rust/SDK `7fe4008292ffc09061f3a733ad9b5cd2e6235fa8`的[execute_withdrawal.rs:167](https://github.com/gmsol-labs/gmx-solana/blob/7fe4008292ffc09061f3a733ad9b5cd2e6235fa8/programs/store/src/instructions/exchange/execute_withdrawal.rs#L167)在执行结果确定后设置completed/cancelled并转入请求escrow，不在此关闭请求。独立[Close::close:123](https://github.com/gmsol-labs/gmx-solana/blob/7fe4008292ffc09061f3a733ad9b5cd2e6235fa8/programs/store/src/utils/internal/action.rs#L123)仅在process返回true时发出Removed并关闭账户；返回false会记录“Some ATAs are not initialized, skip the close”并正常返回。其preprocess区分owner与keeper，owner路径允许补建接收ATA；[withdrawal.rs:318](https://github.com/gmsol-labs/gmx-solana/blob/7fe4008292ffc09061f3a733ad9b5cd2e6235fa8/programs/store/src/instructions/exchange/withdrawal.rs#L318)将此身份传为init_if_needed，[token.rs:158](https://github.com/gmsol-labs/gmx-solana/blob/7fe4008292ffc09061f3a733ad9b5cd2e6235fa8/programs/store/src/utils/token.rs#L158)在有escrow金额、接收ATA缺失且不允许初始化，或ATA authority不匹配时返回false。因此“已执行/取消”和“归还及关闭已完成”是独立事实，协议本身支持尚无Removed的终态账户。

**当前消费者与可重建观测：** [trackLiquidityRequest.ts:52](https://github.com/gmx-io/gmx-interface/blob/b55e15ba108161e1a31ca815e5c66ea77a7e0305/src/domain/gmsol/pools/trackLiquidityRequest.ts#L52)只从地址历史解析可信Removed，不读存活请求状态；无事件一律pending。[liquidityOperations.ts:160](https://github.com/gmx-io/gmx-interface/blob/b55e15ba108161e1a31ca815e5c66ea77a7e0305/src/domain/gmsol/pools/liquidityOperations.ts#L160)将其映射executionPending、清除error，只有可信Removed分支才提高floor、清pending并refresh。controller:450/500/501因此禁用新review，只提供Check status；acknowledge仅适用于无signature的prepare，PoolLiquidityForm:157继续显示Waiting for execution，未见终态账户结算恢复入口。

定向探针保存一份合法身份、创建签名已confirmed的pending submission，历史中有成功创建/另一成功交易但没有Removed；为transport提供按固定布局准备的2224-byte请求header形状、state分别为1/2及store/market/owner字段。真实runtime、持久化、reconcile和事件tracker参与，每例创建两次runtime模拟重载并检查：均为executionPending、error undefined、pending保留，request account读取0次、refresh0次。随后加入成功交易中的可信program/authority/identity匹配Removed：分别正常进入completed/cancelled、清pending并refresh一次。该对照证明当前终态识别依赖Removed，也保留了有可信事件时的恢复能力。

**证据与影响的限制：** 上述账户只是header形状，不是由真实程序执行生成或经完整decoder验证的fixture；探针没有执行Rust、制造真实close skip、调用keeper、签名或广播。由于生产代码根本未读取它，两项失败说明“缺少Removed时没有区分结算状态/提供解释”的当前行为，不证明它已读取并错误分类了真实Completed账户；区分stage及恢复说明属于待决策的期望，不能仅凭该期望升级成已确认AC违约。SDK创建withdrawal时本来会准备接收ATA（固定`crates/sdk/src/client/ops/exchange/withdrawal.rs:238`），不能声称普通首次取出必然缺ATA；可进一步验证创建后接收ATA被关闭/改authority、close被跳过或其他执行后关闭异常。当前尚未核实实际keeper的原子组合、自动修复及重试保证，没有线上实例。保留pending本身防止重复提交是必要保护，不能直接凭header Completed清pending或宣称资金已到钱包。

**归属与去重：** R014是Removed已产生却被20条历史窗口漏读；本项是close未完成、Removed尚不存在，分页不能解决，二者不合并。借鉴#3337“订单终态不等于已关闭”的经验，但本项落在116新增Pools请求恢复消费者，不重报3337订单问题。它也不是此前延期的实际sender多步prepare部分成功恢复组合；本轮没有运行该组合。TRD-116要求失败/等待和到账结果正确，但尚无明确“必须新增owner-close UI”的决定，因此只登记待补证/待决策，不自动扩为通用取消或交易框架需求。

**最小下一步与关闭证据：** 核实实际keeper是否把执行/关闭原子组合、close返回false后如何发现及补ATA重试、异常恢复由谁负责，并对合法的“执行已确认→关闭失败/skip→重载→修复→可信Removed”做定向组合验证。若部署策略保证自动完成，记录独立部署/运行证据、等待与失败边界；若需要owner恢复，再决定补ATA/owner-close或明确可执行的人工恢复路径。任何方案均须保留program/owner/request身份验证、unknown保护、确认slot floor和pending防重复；完成/取消提示与可花费到账必须以各自可信事实为依据。不能以账户消失、模拟成功或相邻测试通过直接关闭本项。

<a id="r018"></a>

## R018 — GLV成员自动回退更换支付币却复用原币金额

**状态：已闭合（本轮P2复核；见[逐项评估](#p2-verification-20261203)）。级别：P2。类别：已证实的输入单位与交易意图缺陷。**

**位置与触发：** [GmsolLiquidityController.tsx:148](https://github.com/gmx-io/gmx-interface/blob/b55e15ba108161e1a31ca815e5c66ea77a7e0305/src/domain/gmsol/pools/GmsolLiquidityController.tsx#L148)按isDepositAllowed过滤GLV存入成员，原成员失效即使用第一个可用成员；162–177行据新成员生成支付币options，原firstAddress不在其中就回退options[0]；178行使用新币decimals解析未改变的firstValue。显式setPayTokenAddress:81及onMarketChange会清空输入，但数据刷新引发的自动回退不经过这些setter。改变有效支付mint后仍复用原数字，且新quoteReady/canReview允许直接进入新review。

**可重建序列与独立预期：** 使用固定glvValuation.json、真实SDK 0.11.0-beta.1 WASM、真实Market/GLV解码/compose及quote hook，owner为CTDLvGGXnoxvqLyTpGzdGLg9pD6JexKxKXSV8tqqo8bN。选择GLV 7r3XADNMW12k8QiLPaFjW1giYMJNZzUjmDA5HiK7hAPu的首成员2dVHXNgzC7vvcsDi89S6crSkX3Y6HzPgZfmWqttEzvmo，通过真实controller字段onTokenChange选择该GM，再onChange("1")，以React useState实际承接共享setter，得到9 decimals的1 GM输入和665,642,496atom GLV输出，进入review。仅将原GLV bytes第一个成员的isDepositAllowed位清零（固定布局offset 456+40），重新真实decode/compose并刷新，其余余额/价格保持合法。有效成员自动改为3pHXv5NsrxwkDdus2e1rTHoaNK9zUUnGwcwg1oeeCGzd，支付币改成6 decimals的USDC EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v，输入仍为"1"、error undefined、canReview=true，新输出775,094,849atom GLV。

调用新的onReview后，受控prepare实际收到真实glvDeposit quote：market_token为新成员、short_pay_amount=1,000,000atom，market_token_amount缺省为0。独立预期为有效支付币变化不能沿用原GM的数字并继续review，应清空/要求重新输入或明确阻断。最终临时用例仅在“金额应清空”和“canReview应false”两项soft业务断言失败，证明原币数量被重新解释为另一币数量；不是将decimals换算误当美元换算。

**正对照、反证与边界：** 同一用例确认旧review立即回到idle，调用旧确认入口不会触发submit；新onReview才准备新支付币quote。恢复原始GLV成员资格后，原firstAddress再次匹配GM，输入"1"又回到GM单位；显式切到USDC则正确清空输入且canReview=false。后两个对照均通过，自动路径与正常setter行为有可定位差异。prepare/funding和submit受控，selector/provider输入、余额及VI来源受控；真实controller、输入setter、SWR、WASM报价和固定账户解码参与，未完整render生产provider/页面或执行实际prepare/sender。没有签名、广播或资金损失证据，不称旧review继续签名、后台自动扣款或新报价被隐藏；有效mint已显示改变，但用户输入被未经重新确认地赋予新单位。

**归属、最小修正与关闭证据：** 根因在116新增GLV表单的成员/支付币fallback，不重报#3337；与R012成员满cap、R013 disabled GM动作资格不同，本例无需满cap或disabled市场。命中AC4预览/最终支出与用户输入一致、AC5刷新/不可用状态正确。按[历史#3201对旧输入与setter的review](https://github.com/gmx-io/gmx-interface/pull/3201#discussion_r4483355226)及RL-04/06，区分初始化默认和已有输入失效：有效支付mint变化时清空或要求重新选择，不把已有输入套到fallback币种；以原状态owner维护原子一致性，保留旧review/intent失效保护。关闭时覆盖GM→collateral、collateral/native与成员变化、成员消失/恢复、显式切币/切成员、首次初始化；同mint价格/余额正常tick不应清空有效输入，owner/network/pending保护不能退化。断言最终显示mint/value、quote金额、canReview、prepare及旧确认不提交，而非仅确认setter被调用。

<a id="r019"></a>

## R019 — Pools费用准备绕过已有Solana费用与rent读取入口

**状态：已闭合（本轮P3复核；见[逐项评估](#p3-verification-20261203)）。级别：P3。类别：有证据的维护/复用问题，非新增资金缺陷。**

**位置、真实owner与维护后果：** `prepareLiquidityTransactions.ts:97–119`自行组织按size去重的rent查询、wallet rent查询及逐message fee查询，重复规定timeout/commitment/null处理。实际继承的#3337基线已提供`lib/solana/networkCosts.ts`的`fetchSolanaRentExemptMinimums`和`fetchSolanaMessageFee`，订单sender/操作provider已经使用；共同责任是Solana RPC成本读取，不是订单策略。Pools路径重复读取静态rent，且fee未携带本次blockhash slot、不使用既有slot追赶入口。后续timeout、fee未知/追赶策略调整须同时维护两路。此处不证明费用计算错误、当前线上RPC失败或资金损失。

**具体简化：** 保留Pools的账户尺寸、请求验证、spend/rent归属、`transactionCosts`分配与余额预算；仅将rent/fee获取组合到现有成本owner。rent一次传入所需size（含wallet=0），fee传当前message及`latest.context.slot`，仍由Pools把null解释为不可继续review。不能把`GMSOL_LIQUIDITY_ACCOUNT_SIZES`替成订单尺寸，也不能删除发送前后模拟。当前`networkCosts`的message缓存范围本身不因本轮对照自动获批；最新#3337已改为带slot范围的`SolanaMessageFeeCache`，正式修复应承接届时实际前置API，而非为旧名字加永久转发层。

**实际补证：** 离线真实固定WASM生成GM deposit/withdrawal、GLV deposit/withdrawal、shift五类quote与unsigned计划，均经生产validator。逐message把fee来源先设null再5000，现有公共helper允许unknown后重新读取且返回5000；全部8类账户size加wallet rent对照独立`1234+size×100`预期通过。这里验证公共读取契约兼容，不是改用公共helper后的完整prepare集成结果，也不是批准缓存任意可变账户。关闭时在正式修复版本复验真实plan的预算、fee null/slot追赶、RPC失败重试及共同订单消费者，保留错误与资金规则。

<a id="r020"></a>

## R020 — 容量与VI身份推导依赖过宽，随无关输入重复计算

**状态：已闭合（本轮P3复核；见[逐项评估](#p3-verification-20261203)）。级别：P3。类别：有证据的维护/计算边界问题，未量化用户延迟。**

**后续实施：** 本段可选集合整理已在交付 `61428163e4` 完成，详见[实施与复审](#quote-scope-optimization-20261203)。下文保留实施前判断。

**第十九轮可选后续（`17786d9a38`）：** 报价 hook 在 VI memo 和 price coverage 守卫分别拼接主市场／Shift目标／GLV成员。可在现有 memo 中保留一份 `requiredMarkets: Set<string>`，由账户筛选和 coverage 守卫共同消费；无需新增 helper、缓存或模块。54组真实hook／SWR／固定WASM对照通过，格式化后113→109行。集合必须在缺账户和解码异常时仍返回，不能让价格错误的作用域依赖 VI 解码成功；保留现有身份依赖和 `.has` 查询。收益小，维持可选且未实施，不改变本项已闭合状态，不另报重复问题。具体边界见[第十九轮](#round19-20261203)。

**实施条件核验（2026-12-03，用户追问）：** 具备局部实施条件，无需SDK／API／协议／#3337升级或产品决定。原开发`e18c399b14`与delivery／PR `17786d9a38`提交tree仍相同；delivery clean，开发8个既有无关改动不涉及目标hook，应原样保留、精确暂存。实施仅收敛该hook的集合推导，保持价格守卫在账户缺失／解码失败时可用、GLV／Shift相关性、memo身份依赖、空输入和floor语义。54组既有临时对照支持方案，但不是正式修改已完成；落地后须在真实目标文件复验对照和受影响回归／类型／lint，再按原开发→既有delivery精确转移并复验。R017／R039／R044及release22冲突不阻碍这项局部整理，也不因此闭合。当前仅回答实施条件，未获本次业务修改指令、未实施。

**后续授权实施：** 估值／持仓可选补充已在 `17786d9a38` 落地；两个 composer 移除余额参数和字段拼装，现有 hook 用 `mapValues` 统一合并当前数量，并删除 GLV 重复后备 token 拼装。该切片生产代码净少11行，持仓单独变化时两 composer 均零次再执行，价格／供给变化仍更新估值。它没有解耦全局 collateral `tokensData` 中的余额，也没有页面耗时收益结论。保护、正式回归与原型边界见[优化实施记录](#r048-与-r020-优化实施与定向复审2026-12-03)；下文保留实施前的证据，不重开原 capacity／VI 修复。

**第十八轮同类可选补充（`1de27868d6`，不重开原 capacity／VI 修复）：** `useGmsolPoolData.ts:128–180` 将 `balances` 放入整段 GM／GLV WASM 估值 memo；两个 composer 仅把余额字段附到 token，价格、供给、池状态均不消费钱包／质押数量。同一 owner 下仅从 1.5 GM wallet 改为 2 GM，账户、价格源、totalSupply 不变，真实 hook/SWR/固定 WASM 探针仍观察到两个 composer 再执行，最终价格完全相同。原 R020 的输入／周期及 VI 身份依赖修复仍有效；本例是剩余估值与持仓合并边界，归入原编号避免重复。

临时 hook 副本将估值 memo 的 composer 输入余额置为 undefined，再在后续 memo 为 deposit／withdrawal／progressive／glvData 合并当前余额；同一余额变更时两个 composer 均零次再执行，wallet/staked 数量仍更新。该副本通过原 hook 的 8 项回归及新增检查，共9项，涵盖缺价、来源失败／恢复、owner切换、floor及已知身份保护。此原型增加了一段合并映射，未证明净删行或页面性能收益，也未完成正式类型／构建与真实 provider 全组合验证，因此**只作可选优化，不因减少 WASM 调用强制拆层**。若后续采纳，应同时简化 composer 的余额参数／重复字段合并，保留逐 GLV 错误隔离、unknown/floor、各独立可变 simulator 及 EVM 行为；不能建立全局 simulator cache。相关原型备份及证据边界见[本轮记录](#round18-20261203)。

**位置与触发：** `GmsolPoolsDataProvider.tsx:40–74`把TVL、持仓后备、timeRange及capacity全塞进同一个`useMemo`，依赖整个`pools`。`useGmsolPoolData.ts:151`每次render返回新对象；共享provider又拥有输入状态，因此输入变化会重渲染上层，即使账户、token价格和池选择均未变，仍执行`getGmsolPoolSellable`。GM需重新decode/to_model/free，GLV需重建全部成员graph/simulator；切历史周期或余额变化也会重算不依赖这些输入的容量。

**真实补证与边界：** scratch组合真实`useGmsolPoolData`、SWR、`GmsolPoolsContext`、`GmsolPoolsDataProvider`和固定WASM，外部账户/SDK来源受控，selector与wallet边界受控。稳定GM容量加载后，仅令同一上层React输入状态依次变为`1`、`12`，生产`getGmsolPoolSellable`用spy委托真实实现，计数为2；poolAccounts及depositMarketTokensData引用、最终sellable数值均不变且无error。无需重算预期0的断言失败。这是与真实provider同构的输入重渲染证据，不是完整SyntheticsStateProvider/page运行或GLV耗时基准；未证明可感知卡顿。

**最小简化：** 让capacity计算只依赖实际sdk/account/price/selected-pool输入，展示provider再组合timeRange/持仓/错误；可以在现有provider内单独memo容量，无需新cache class、全局WASM实例或通用服务。余额与mintable可能通过目前混合token对象耦合，先保留必要引用变化，勿为躲重算遗漏价格/供给更新。验收时输入/周期更新不重建容量，但pool、账户、供给、价格更新必须重算；保留GLV成员隔离、error恢复和每次可变模拟器独立释放。该建议不要求缓存quote模拟器。

**第十轮同类依赖边界补证（独立修正位点，不重复编号）：** `useGmsolLiquidityQuote.ts:18–35`的VI身份推导依赖整个`input`。实际只消费marketAddress、glvAddress、shift的toMarketAddress及账户/GLV成员来源；金额、slippage、native pay/receive变化不改变VI地址，却重做筛选、base64解码、完整Market布局校验及pubkey提取。真实hook/SWR/WASM探针先用固定GLV与1 USDC报价，再仅改为2、3 USDC；两次地址推导，预期零次的断言失败，报价确实递增且最终params为3,000,000 atom、error undefined。没有证明RPC重复发送或用户可感知卡顿。

**已验证的局部替代及边界：** 在临时模块副本中将该memo依赖收窄为`accounts、marketAddress、glvAddress、toMarketAddress、glvAccounts`，报价memo仍依赖完整input。相同真实WASM探针通过：金额变更时地址推导零次，报价及params更新；poolAccounts或glvAccounts引用变更各触发一次推导。正式文件未改，副本验完删除。这一对照没有覆盖全部shift目标、缺失输入、成员内容变更、RPC失败/slot及完整页面；修复后仍须按真实来源变化复验。此处和capacity是两个局部修改点，关闭R020不能只改其中一个；不新建缓存、共享可变simulator或跳过账户字节校验。

<a id="r021"></a>

## R021 — 准备确认动作由runtime与controller重复发起刷新

**状态：已闭合（本轮P3复核；见[逐项评估](#p3-verification-20261203)）。级别：P3。类别：已验证的重复工作与owner问题。**

**位置与触发：** `GmsolLiquidityController.tsx:504`调用`liquidityOperations.acknowledge`，该方法在`liquidityOperations.ts:268`已经调用owner-scoped refresher；controller又在512行直接`refresh()`。由于restore登记的正是同一refresh，一次“Review balances and start again”启动两条`refetchPools + mutate`链。`useGmsolPoolData.refetch`主动调用fetchPoolData而不走SWR dedupe，账户RPC重复并可能带来额外staking读取/响应交错。

**实际补证：** 真实controller、真实单例LiquidityOperations及submission持久化；wallet/selector、quote、池refetch与SWR mutate边界受控。使用有效owner与配置mint，合法seeded无signature的prepare记录；mount后调用一次onAcknowledgePreparation。pending清除、runtime idle和输入清空均通过，同一动作的pool refetch=2、mutate=2，期望单次刷新断言失败。该用例只验证已有prepare记录的确认动作，不替代已延期的实际sender多步部分成功组合；未签名/广播，也未证明旧余额覆盖新值（floor仍必须保护）。

**最小简化：** 保留runtime作为清pending及owner-scoped刷新责任方，删除controller额外的`void refresh()`；controller保留SOL→WSOL选择、金额和本地review/error重置。runtime仍应捕获刷新失败并提供现有反馈；不要将刷新迁回页面或以删除恢复跟踪作为简化。关闭时验证有效确认只刷新一次、无效/过期request不重复刷新、错误可见、身份隔离与卸载后行为。

<a id="r022"></a>

## R022 — Solana Pools未提交输入未接入既有自动更新刷新保护

**状态：已闭合（本轮P2复核；见[逐项评估](#p2-verification-20261203)）。级别：P2。类别：已证实的输入生命周期接缝缺陷；实际浏览器重载未执行。**

**位置、归属与可达条件：** 新增`SolanaLiquidityBox.tsx:13–28`用controller/form替代EVM `GmSwapBox`入口，却未接续后者44行的`useBlockAutoReload(hasPendingInput)`。共享`selectPoolsDetailsHasPendingInput`已从同一first/second/LP输入计算资格，通用`lib/pwa/blockAutoReload.ts`已提供计数及清理。Solana的金额来自`useGmsolPoolsDetailsState`中的useState，刷新会清空。应用有新build且在线、允许记录重载、未曾重载该build，用户已操作后将标签隐藏至少5分钟时，`getAppUpdateAction`可返回reload，`useAppUpdateBanner`会调用reloadFromNetwork。此时即使输入金额非零也没有blocker。属于116新入口漏接共享生命周期，不要求修改#3337。

**证据与反证：** 真实controller输出有效的Pay="1"、idle、busy=false、canReview=true，配合真实`useIsAutoReloadBlocked`及`getAppUpdateAction`，结果为false/reload，期望true/offer的两项soft断言失败。钱包、selectors、报价、prepare/submit及数据源受控，没有真实重载或钱包操作。正向对照在同一树挂载现有`useBlockAutoReload(true)`后得到true/offer，卸载恢复false/reload。完整Solana box/page、浏览器隐藏计时和reloadFromNetwork未动态执行，丢失金额的后果由真实useState及更新消费者源码确认。

**不能扩大的结论：** 实际Modal已在可见时注册刷新保护，故不能写成review弹窗也无保护；本反例限定未提交且无可见Modal的输入阶段，不证明广播后重复支付或pending丢失。交易持久化和页面输入生命周期是不同责任，不能用durable pending代替此保护。

**最小修正与关闭证据：** 在Solana box现有入口组合`selectPoolsDetailsHasPendingInput`与`useBlockAutoReload`，沿用共享金额判定和卸载清理，不新增自有timer/storage/window监听。验证空输入→有效first/second/LP输入→清空、pool/网络切换及卸载的最终blocker/update决策；与已有Modal阻断计数共存。保留交易runtime卸载后跟踪及pending恢复，不将生命周期保护误实现为取消已广播交易。

<a id="r023"></a>

## R023 — 表单保留仅验证mock回调转发的重复用例

**状态：已闭合（本轮P3复核；见[逐项评估](#p3-verification-20261203)）。级别：P3。类别：明确测试准入不符合/可精简，不单独阻断人工review。**

**位置与具体删减：** `PoolLiquidityForm.spec.tsx:71–79`的`requires the confirmation button separately from the form button TRD-116`使用mock Button（直接渲染onClick）和mock Modal（按传入isVisible返回children），手填stage=review，再仅断言onReview/onConfirm两个mock的调用次数。它覆盖静态回调转发，未触及controller的准备、签名或确认资格；与共享testing policy的“mock asserting a mock”和trivial forwarding排除项相符。当前没有该用例修复过已发布生产故障的证据，不能援引生产回归例外。#3193 Divhead对仅复述实现的spec裁剪意见在此有具体落点。

**最小简化与保护：** 删除这一个it，移除仅服务它的fireEvent、回调返回值及独立mock设置；保留同文件的真实formatAmount小额output/minimum/1 atom fee及unknown minimum渲染回归。`GmsolLiquidityController.spec.tsx:164`已实际执行review→prepare完成→显式confirm，并检查review前不submit、不请求钱包；后续金额/connector改变废弃review、失败重试等用例具有真实状态转换，不能一并删除。本轮原表单3项及controller8项通过，判定来自源码和准入规则，而不是“当前测试失败”。正式删除未实施，关闭时复验保留的金额渲染及controller行为即可，不增加替代的mock按钮spec。

<a id="r024"></a>

## R024 — 流动性交易解码与钱包校验复制订单交易层，且字面量偏离已具名策略

**状态：已闭合（本轮P3复核；见[逐项评估](#p3-verification-20261203)）。级别：P3。类别：有证据的重复策略/可删减，非资金缺陷。**

**位置与重复内容：** `validateLiquidityTransactions.ts:45–77`的`requireLiquidity`与`decodeLiquidityTransaction`，逐项对应#3337基线`transactions/validateTransaction.ts:61–107`的`requireGmsol`与`decodeGmsolTransaction`：长度上限、decode→re-encode canonical比较、v0、单一可写签名者且为owner、blockhash，两者相同；唯一差异是Pools一律拒绝LUT。`validateLiquidityWalletTransaction.ts:1–24`与基线`validateWalletTransaction.ts:1–24`逐行同构，只是换了解码函数。`validateLiquidityTransactions.ts:309–370`的ComputeBudget/ATA/System transfer/SyncNative分支，在基线`validateTransaction.ts:283–345`也有一份。

**偏离已具名策略：** 第349行优先费上限写成字面量`1_000_000n`，基线`solReserve.ts:12`已有`GMSOL_MAX_COMPUTE_UNIT_PRICE_MICRO_LAMPORTS`，订单最大网络费预算也由它推出。若订单侧调整上限，Pools会静默保留旧值。第333行按位置解构ATA create账户，未用`lib/solana/instructions.ts:7`的`SOLANA_ATA_CREATE_ACCOUNTS`具名索引。第86–93行为五种kind各写一个相同的`200_000n`，而订单侧对同类固定keeper费只用一个带来源注释的`GMSOL_EXECUTION_LAMPORTS`。

**实际补证：** 开发v3（tree与PR相同）临时探针用真实固定WASM生成deposit（native SOL，含prepare/ATA/wrap）、withdrawal、shift三类交易。`decodeGmsolTransaction(bytes, {...plan, lookupTables: {}, lastValidBlockHeight: 0n})`与`decodeLiquidityTransaction`的`compiled`和`message.instructions`深度相等。换blockhash、带白名单LUT两种变异两侧均拒绝；签名后两侧wallet validator返回相同交易。3类×4项共12条一致。尾随1字节的变异两侧**都接受**：这是继承自#3337 canonical检查的同一边界，作为范围外观察记在第十一轮，不计入116。探针仅覆盖这三类与所列变异，未运行glvDeposit/glvWithdrawal或改动后的完整prepare/send。

**最小简化：** 交易解码改用`decodeGmsolTransaction`，传空lookupTables即保持“拒绝任何LUT”的语义；删除`validateLiquidityWalletTransaction.ts`，sender直接调用`validateGmsolWalletTransaction`；以`requireGmsol`替代`requireLiquidity`。优先费上限导入既有常量；ATA账户按具名索引读取；五个200_000n收敛为一个带固定SDK版本注释的`GMSOL_LIQUIDITY_EXECUTION_LAMPORTS`。ComputeBudget/System/SyncNative分支可在两处validator之间抽一个只做逐指令判定的小helper；如抽取成本高，至少共享常量与判定条件，不建通用validator框架。保留Pools独有的请求账户期望、金额/最小值字段校验和spend汇总。订单分支多了units>0及limit/price各至多一次的检查，复用后会让Pools更严格，属于可接受收紧，需复验SDK产出仍通过。

**关闭证据：** 五类真实SDK交易经新调用链validate/prepare/send通过；LUT、签名者、blockhash、canonical、未知program、超限优先费、错误ATA程序等反例仍拒绝；sender签名前后模拟和wallet assertion测试不变。

**用户追问原文件大量删除（2026-12-03，`61428163e4`）：** `transactions/validateWalletTransaction.ts` 从224行缩至23行，是将钱包消息／Lighthouse通用策略迁到 `lib/solana/validateWalletMessage.ts`，订单及Pools sender共同消费，不是删除保护。与继承祖先`58669046a4`直接文本对照：Lighthouse常量／CompactU64／assertion解析／权限／LUT／canonical helpers仅替换reader和assert函数名后完全一致；主指令比较仅适配messageBytes入参及返回包装后完全一致。原wrapper仍对original和signed调用decodeGmsolTransaction，保留协议decoder和公开调用入口；Pools传自己的plan并独立校验请求ABI／金额等。当前delivery重跑原订单wallet mutation和Pools sender两个正式文件29项通过，未签名广播真实交易。迁移扩大了#3337文件的可见diff，但修改目的属于116复用边界；review时应成对查看旧文件与新增lib文件。

<a id="r025"></a>

## R025 — store指令解码器按ABI表复制一份，reader迁移后保留两处别名转发

**状态：已闭合（本轮P3复核；见[逐项评估](#p3-verification-20261203)）。级别：P3。类别：有证据的重复实现/无消费者转发层。**

**位置：** `decodeLiquidityInstruction.ts:8–17`与基线`transactions/decodeInstruction.ts:57–69`的`decodeGmsolInstruction`算法相同：读8字节discriminator、在ABI表中查名、账户数严格相等、返回`{name, reader, accounts}`。唯一区别是ABI表：`orderAbi.json`与`liquidityAbi.json`为同一固定store IDL子集的同格式数据，其中`prepare_user`在两份里完全相同。116把reader从`decodeInstruction.ts`迁到`lib/solana/instructionReader.ts`，迁移方向正确，但又在`decodeInstruction.ts:6,13`以`GmsolInstructionReader`、在`decodeLiquidityInstruction.ts:1,5`以`LiquidityInstructionReader`各重导出一次别名。实际消费者只有validateTransaction、trackLiquidityRequest、send/validate liquidity，均可直接导入`SolanaInstructionReader`。architecture规范明确不为迁移保留转发层。

**维护后果：** store程序升级IDL时，`prepare_user`的discriminator/账户顺序要在两份JSON中同步；解码规则（如账户数严格相等、未知指令报错文案）在两个函数里分别演进。三个名字指向同一个类，阅读者需要追两跳才能确认是否同一实现。

**最小简化：** 让`decodeGmsolInstruction`接收ABI表参数（默认orderAbi），Pools传liquidityAbi；或把liquidity条目合入同一store ABI子集文件，由一个解码函数服务两类调用。删除两个别名导出，调用方直接导入`SolanaInstructionReader`。保留“仅支持已审ABI子集、账户数不匹配即拒绝”的严格语义，不改成按IDL动态解析。若合并ABI文件，订单validator必须继续拒绝liquidity指令（它按名字白名单分支，需复核`else`路径）。

**关闭证据：** 订单与Pools现有解码/validator测试在新入口下全通过；补一条订单validator收到create_deposit仍拒绝的断言（若合并ABI）。

<a id="r026"></a>

## R026 — 同一plan的逐交易事实由validator、prepare、sender三处各自重解码推导

**状态：已闭合（本轮P3复核；见[逐项评估](#p3-verification-20261203)）。级别：P3。类别：有证据的重复推导/结构简化，未证明当前计算错误。**

**位置与重复：** `validateGmsolLiquidityPlan`（`validateLiquidityTransactions.ts:279–383`）已逐指令遍历全部交易，识别请求指令、prepare_user、ATA创建及System transfer，但把交易展平后只返回汇总值，丢掉了“哪笔交易”的信息。prepare随后在`prepareLiquidityTransactions.ts:128`重新解码每笔交易，在136–147行重解码store指令找资金账户首次使用的交易，在191–203行用`DataView.getBigUint64(4)`再读transfer金额并归属执行费。sender在`sendLiquidityTransactions.ts:110–125`第三次解码store指令判断`createsRequest`，又用另一个reader读transfer金额得出`ownWrapLamports`。同一个System transfer金额因此有三种读取写法，同一个“这笔交易是否创建请求”有两套判定（prepare按账户含request，sender按非prepare_user的store指令）。

**维护后果：** 新增一种前置指令（如SDK改为在独立交易创建escrow ATA）时，需要同步validator白名单、prepare首用定位与费用归属、sender的createsRequest与ownWrap四处；任一处遗漏都会让预算或pending记录与validator的结论分叉，而各自测试仍可能通过。

**最小简化：** validator按交易下标返回已经验证过的事实，例如`transactions: { createsRequest, wrapLamports, preparedUser, createdTokenAccounts }[]`，并保留现有汇总字段。prepare用它分配rent/执行费/包裹金额，sender用它写`kind`和`ownWrapLamports`。sender重建blockhash后仍须重新decode并校验签名前后字节（安全边界不变），但事实按下标沿用：重建只替换lifetimeToken，指令不变，现有“refreshes reviewed lifetimes without changing ... instructions”用例正是这一不变式的保护。不要为此建通用plan对象或class。

**关闭证据：** 五类真实SDK plan的`transactionCosts`、`rentLamports`、`wrapLamports`、pending `kind/ownWrapLamports`与改动前逐项相等（差分对照）；多交易组（含prepare_user独立交易）覆盖首用定位。

<a id="r027"></a>

## R027 — Pools重写主网校验、RPC超时、签名状态及空ATA判定等lib/solana既有原语

**状态：已闭合（本轮P3复核；见[逐项评估](#p3-verification-20261203)）。级别：P3。类别：有证据的重复策略。与R019（rent/fee读取）分开，不重复其内容。**

**位置与已有owner：**

- 主网genesis：`lib/solana/rpc.ts:19`已有私有`MAINNET_GENESIS_HASH`，`SolanaRpcTracker.assertMainnet`（93–97）在探活拿到genesis后统一断言。Pools在`prepareLiquidityTransactions.ts:37,50–54`另定义`MAINNET_GENESIS`并主动取genesis，在`sendLiquidityTransactions.ts:85–88`再写一次字面量并再取一次，两处超时分别为20_000与`SOLANA_RPC_TIMEOUT_MS`。订单sender不做这一步。同一“只在主网操作”策略因此有三份实现、两种强度。
- 超时：`lib/solana/constants.ts:1`已有`SOLANA_RPC_TIMEOUT_MS = 20_000`，Pools只在send用了一次；prepare（6处）、`liquiditySubmission.ts:108`、`trackLiquidityRequest.ts:54`共8处写裸`AbortSignal.timeout(20_000)`，`fetchPoolHoldings.ts:27`另有一个15_000的局部TIMEOUT。
- 签名状态：`liquiditySubmission.ts:116–117`直接调用`getSignatureStatuses`，未用基线`lib/solana/transactionExpiry.ts:6`的`fetchSolanaSignatureStatus`；订单`reconcileGmsolSubmission`使用后者。
- 空ATA：`fetchPoolHoldings.ts:116–118`的“账户缺失或system-owned空数据视为0，否则decode”与`lib/solana/balances.ts:96–100`为同一表达式。

**维护后果：** 主网判定、RPC超时和“空ATA算0”是Solana读取层策略；调整其中任一项（如超时改为可配置、Token-2022空账户判定扩展）时，Pools副本会静默保留旧行为。

**最小简化：** 超时统一用`SOLANA_RPC_TIMEOUT_MS`（或复用已有`createRpcRequestOptions`式helper）；reconcile改用`fetchSolanaSignatureStatus`；在`balances.ts`导出一个“账户→余额（空即0）”的小函数供两处共用。主网校验需先由Kenny决定策略：(a) 若Pools需要“探活前也fail-closed”，在`SolanaRpcTracker`上提供一个取genesis并断言的方法，Pools调用一次，常量不再复制；(b) 若tracker现有保证足够，删除Pools两次自取。**待决策点：** 是否让订单sender也采用同一更严策略不属于116范围，只需不再新增副本。

**关闭证据：** 改动后Pools prepare/send/reconcile/holdings既有测试通过；genesis不符时prepare与send仍拒绝（若选a）；超时值与订单一致。

**用户追问genesis常量（2026-12-03，`61428163e4`）：** `lib/solana/mainnet.ts` 的 `SOLANA_MAINNET_GENESIS_HASH` 是主网固定网络身份，不是随区块变化的latest blockhash；本轮对官方 `https://api.mainnet-beta.solana.com` 只读调用 `getGenesisHash`，返回与常量完整一致的`5eykt4UsFv8P8NJdTREpY1vzqKqZKvdpKuc147dw2N9d`。继承#3337祖先`58669046a4`的rpc.ts已存在相同私有常量，本次将其集中共享给tracker及Pools主动prepare/send校验，未新增第二套网络身份。固定预期值合理；若从待校验RPC自身获取预期值会失去网络判别作用。它能拒绝误配到其他cluster的RPC，不能证明RPC诚实或所有响应正确。未来支持devnet须连同部署和资产配置显式扩展，不应单独放宽此检查。本轮复用紧邻追问中刚完成的Pools sender测试（含wrong-network拒绝），未重复运行、签名或广播。

<a id="r028"></a>

## R028 — pending记录的失败降级与prepare累加分散在sender与runtime多处且形状不一致

**状态：已闭合（本轮P3复核；见[逐项评估](#p3-verification-20261203)）。级别：P3。类别：有证据的状态转换归属问题；未发现当前错误后果。**

**位置：** “请求失败/过期后，有已确认前置签名则降级为无签名prepare记录，否则清除”这一转换在`sendLiquidityTransactions.ts:206–215`（preflight失败）、243–252（链上失败/过期）及`liquidityOperations.ts:129–141`（恢复时）共写三遍。“prepare交易确认后把ownWrap并入wrapped、签名并入confirmedSignatures”在sender 262–272与runtime 149–157各写一遍。三处prepare记录对象字面量逐字重复。写法也不一致：runtime用`...result`展开，保留了失败交易的`ownWrapLamports`；sender版本不带该字段。当前只有带签名的prepare记录才读取`ownWrapLamports`（runtime 154；controller 462只读`wrappedLamports`），因此残留字段暂无消费者，不构成缺陷。

**附带冗余：** 记录同时保存顶层`owner/request`与`identity.owner/request`，`liquiditySubmission.ts:48–50`再校验二者相等。

**维护后果：** 这些转换决定防重复支付与已包裹SOL的恢复显示。新增字段（如R014续查需要的进度游标）或修正降级规则时，要在三个位置同步，且sender与runtime已经出现形状分歧。

**最小简化：** 在`liquiditySubmission.ts`（durable记录owner）提供两个纯转换，例如`settleFailedGmsolLiquiditySubmission(record)`（返回降级记录或清除）与`addConfirmedGmsolPreparation(record, signature, ownWrap)`。sender与runtime只调用它们，不再各自拼对象。identity去掉与顶层重复的owner/request（读取旧记录时兼容一次即可），或保留并注明原因。不要因此引入通用状态机或Storage类（Storage吞异常的限制见第九轮）。

**关闭证据：** 失败/过期/preflight拒绝×有无前置签名的组合，经sender与runtime两条路径得到相同的持久化记录；旧格式记录仍可读取；防重复与恢复测试不变。此处不替代已延期的实际多步sender恢复组合。

<a id="r029"></a>

## R029 — 刷新路径以字面量匹配SWR key（含不存在的key），holdings读取闭包与key重复构造

**状态：已闭合（本轮P3复核；见[逐项评估](#p3-verification-20261203)）。级别：P3。类别：有证据的死代码/重复构造。**

**位置与证据：** `GmsolLiquidityController.tsx:278–287`的`refresh`用`mutate(key => Array.isArray(key) && key.includes(wallet.address) && ["solanaBalances","gmsolTokensData"].includes(String(key[0])))`过滤。全仓搜索中`"gmsolTokensData"`只出现在这一行，没有任何SWR key使用它，这半个条件永远不匹配。`"solanaBalances"`已有owner导出的`getSolanaBalancesKey`（`useGmsolWalletBalances.ts:10`），#3337订单提交后正是用`mutate(getSolanaBalancesKey(SOLANA_NETWORK_ID, owner))`精确刷新（`GmsolOrderTxnSenderProvider.tsx:161`）。

同一刷新链的`useGmsolPoolData.ts`中，holdings读取闭包（`poolHoldingsSlotTracker.read` + `fetchGmsolPoolHoldings` + GM/GLV token列表构造）在SWR fetcher（47–63）与`refetch`（129–154）里逐字写了两遍，`["gmsolPoolAccounts", ...scope]`与`["gmsolPoolHoldings", ...scope, owner]`两个key也各构造两次。

**维护后果：** 字面量key在owner改名时静默失效，不报错也不刷新；不存在的key让读者误以为提交后会刷新token数据。holdings的token列表若只改其中一处（如新增LP类型），SWR首读与提交后刷新会读不同的集合，floor/isCurrent判断随之混乱。

**最小简化：** controller改为`mutate(getSolanaBalancesKey(networkId, wallet.address))`，删除不存在的key；如确有需要刷新的token数据，导入其owner的key工厂。`useGmsolPoolData`内提取`getAccountsKey/getHoldingsKey`与`readHoldings(owner, glvs)`各一次，fetcher与refetch共用。不改变现有floor、keepPreviousData及owner绑定语义。

**关闭证据：** 提交/确认后钱包余额确实触发一次重取（现有controller/runtime测试可改为断言精确key）；holdings首读与refetch请求同一token集合。

<a id="r030"></a>

## R030 — 错误文案按英文message字符串匹配，未复用订单的类型化错误分类

**状态：已闭合（本轮P3复核；见[逐项评估](#p3-verification-20261203)）。级别：P3。类别：有证据的重复策略/反馈偏差。**

**位置：** `liquidityErrorMessage.ts:6–30`用`switch (error.message)`对英文字面量分支，这些字面量分散在validate/prepare/send的throw点。throw文案一改，switch就静默落到通用提示；同一含义已经出现“两种文案映射到同一提示”的补丁式分支（9–15、20–21行）。#3337基线对同类结果使用类型化错误与`parseError`：`classifyOrderFailure.ts:15–54`以`GmsolInsufficientSolError`、`GmsolSubmissionExpiredError`、`SolanaWalletPromptTimeoutError`及`parseError().isUserRejectedError`分类。gmx-interface编码规范“Creating Custom Error Checkers”也推荐这种方式。

**已验证的反馈偏差：** 临时探针中，`getGmsolLiquidityErrorMessage(new SolanaWalletPromptTimeoutError())`返回通用文案“Pool transaction could not be completed…”并打console.error；Pools sender确实经`withSolanaWalletPromptTimeout`产生该错误（`sendLiquidityTransactions.ts:157`），订单侧对同一错误给出walletTimeout专门反馈。拒签只认两种精确字面量，不同钱包的其他拒签表述（`parseError`覆盖的模式）也会落到通用文案；此点为源码推理，未逐钱包实测。

**最小简化：** 余额不足、过期、钱包变更等Pools专属失败改为抛出小型错误类（或复用订单已有的`GmsolInsufficientSolError`/`GmsolSubmissionExpiredError`，语义相同时），映射函数按`instanceof`加`parseError().isUserRejectedError`分类，并补上`SolanaWalletPromptTimeoutError`。不要套用订单的`GmsolTransactionError`多签名聚合结构，Pools的部分成功状态由durable记录表达。

**关闭证据：** 拒签（含非Phantom文案）、钱包超时、SOL不足、过期、钱包切换分别得到对应文案；未知错误仍走通用提示并记录。

<a id="r031"></a>

## R031 — Solana专属表单契约放在EVM synthetics领域，stage联合类型双份维护

**状态：已闭合（本轮P3复核；见[逐项评估](#p3-verification-20261203)）。级别：P3。类别：归属/类型重复。**

**位置：** 新增`domain/synthetics/markets/poolLiquidityForm.ts`定义`PoolLiquidityFormState`与render-prop类型（引入`ReactNode`）。它包含`receiveNativeSol`、`recoveryWrappedLamports`、按lamports的`funding`等Solana专属字段，实际消费者只有Solana的`GmsolLiquidityController`和`PoolLiquidityForm`；EVM的GmSwapBox不使用它。第38–49行的`stage`联合与`liquidityOperations.ts:23–32`的`Stage`重复了九个值，form只多`preparing`和`review`。

**维护后果：** 新增一个runtime阶段（如R014续查的“仍在查历史”）需同时改两处union，漏改时controller透传会出现类型断言或静默落入idle分支。放在EVM synthetics目录也让读者误以为这是EVM/Solana共享契约。

**最小简化：** 契约移到`domain/gmsol/pools`（组件以type-only导入，不影响lazy边界），`stage: LiquidityOperation["stage"] | "preparing" | "review"`由runtime类型推出。字段与行为不变。若确实计划让EVM复用这个表单，再说明消费者并保留在共享位置；当前没有这样的消费者。

<a id="r032"></a>

## R032 — Pools Providers以render-prop回传仅依赖配置的静态函数

**状态：已评估跳过（保留现状，非误判撤回；见[逐项评估](#p3-verification-20261203)）。级别：P3。类别：可选简化。**

**位置：** `GmsolPoolsProviders.tsx:7–17`把`children`定义为`(isPoolAddress) => ReactNode`，唯一用途是把静态函数`isGmsolPoolAddress`回传给`SolanaPools.tsx:19–26`。该函数只依赖`config/gmsol`的GMSOL_MARKETS/GLVS（`useGmsolPoolsDetailsState.ts:16–22`），而`SolanaPools`本身已在`MainRoutes.tsx:140`被lazy加载，所以render-prop并不承担拆包作用。

**最小简化：** 把`isGmsolPoolAddress`放到配置邻近的轻模块（或config/gmsol），`SolanaPools`直接传给`PoolsDetailsContent`；Providers的`children`恢复为普通`ReactNode`。lazy加载GmsolSyntheticsStateProvider的边界保持不变。收益较小，可在触及该文件时顺手完成。

<a id="r033"></a>

## R033 — 已有具名常量/工具时仍内联explorer、LP精度、U64上限与账户尺寸

**状态：已闭合（本轮P3复核；见[逐项评估](#p3-verification-20261203)）。级别：P3。类别：明确规范尾项/可删减；未发现当前数值错误。**

**逐项位置与已有owner：**

- Explorer：`PoolLiquidityForm.tsx:196`、`composeMarketTokens.ts:49`、`composeGlvs.ts:54`硬编码`https://solscan.io/`；`getExplorerUrl(SOLANA_NETWORK_ID)`（sdk configs chains 398–401）已返回该地址，#3337的`SolanaOrderStatusNotification.tsx:78`即以此拼tx链接。
- LP精度：`marketTokenPricing.ts:7`已有`GMSOL_POOL_TOKEN_DECIMALS = 9`，且`getPoolSellable.ts`已从该文件导入，但第20、43、47行仍写`10n ** 9n`；`getGlvMintable.ts:9`另定义`LP_UNIT = 10n ** 9n`并在15、21行写`decimals !== 9`；`fetchGlvAccounts.ts:29`再写一次`!== 9`。`fetchGlvPriceSnapshots.ts:76`的`* 10n ** 19n`同时包含USD20→USD30与原子→整LP两次换算，可写成`gmsolUsdToAppUsd(price) * 10n ** BigInt(GMSOL_POOL_TOKEN_DECIMALS)`，让单位转换可读。
- U64上限：`simulateLiquidity.ts:47`自定义`U64_MAX`，`sdk/utils/gmsol/units.ts:35`已导出同名常量。
- Token账户尺寸：`prepareLiquidityTransactions.ts:34`的`token: 165`与`lib/solana/balances.ts:22`的`TOKEN_ACCOUNT_SIZE`相同（订单`solReserve`已导入后者）；token2022的170无现成常量，保留。

**最小简化：** 逐项改用既有常量/工具；每处单位语义需逐一核对（尤其GLV与GM都是9位精度的前提要写在一个地方），不机械全局替换。`GMSOL_LIQUIDITY_ACCOUNT_SIZES`的请求账户尺寸保持Pools自有（第九轮已说明不能套订单尺寸）。

<a id="r034"></a>

## R034 — controller内联输入构建、输出/费用映射等纯推导，清空输入重复四处

**状态：用户后续确认的三项局部优化已实施，见[实施与复审](#controller-local-optimization-20261203)；原广泛 input 抽取及清理合并仍评估跳过，非误判撤回。级别：P3。类别：可测试性/可选简化，不单独阻断review。** 下方保留发现时的位置和原建议，当前取舍不再等同于全部保留现状。

**位置：** `GmsolLiquidityController.tsx`（516行）在一个组件内完成：钱包余额并入tokens（66–77）、`GmsolLiquidityInput`构建（182–243，含slippage合法性、shift/withdrawal/deposit分支与`getGmsolDepositAmounts`）、按quote kind映射`outputs`（351–383，含同币池合并与native SOL替换）、`fees`（404–411）及`balanceError`（384–393）。这些都是纯函数性质的推导，目前只能经过带selector/wallet/SWR mock的controller渲染测试覆盖。同目录已有纯模块`liquidityFormAmounts.ts`（`getGmsolDepositAmounts`），正是这类推导的现成归属。另外三连`setFirstValue("") / setSecondValue("") / setLpValue("")`在100、296、430、506行重复四次，`setPayTokenAddress`和`onModeChange`又各有两连版本。

**为何值得做：** R011–R013、R018的修复都落在input构建与资格判断上（零输出、cap、disabled、换币单位）。抽成纯函数后可用独立预期逐边界测试，不必每次搭整套controller mock；也让人工review能单独读懂“输入→请求参数”的映射。依据#3337复盘中Divhead把失败判定抽为可独立验证纯函数（09060d8）的取舍。

**最小简化：** 在`liquidityFormAmounts.ts`增加`getGmsolLiquidityInput(...)`和`getGmsolLiquidityOutputs(quote, tokens)`（fees可并入），controller只组合；局部`clearInputs()`替代四处三连setter。不拆新hook、不建通用表单框架，intent/session/review等生命周期仍留在controller。若与R011–R013/R018的修复同批进行，先抽取再修复，便于在差分测试里分开“结构不变”与“行为修正”。

<a id="r035"></a>

## R035 — Pools滑点读写全局交易Allowed slippage，偏离EVM LP固定策略

**最新处理：** 见[开放项逐项评估](#open-verification-20261203)，本轮已处理；下方发现及旧状态保留为历史。

**状态：待统一处理（第十三轮，head `3c6870f8c8`）。级别：P2。类别：已证实的跨功能副作用与策略偏离。**

**位置：** [controller:206](https://github.com/gmx-io/gmx-interface/blob/3c6870f8c8d044510b987b943bbff44b05035064/src/domain/gmsol/pools/GmsolLiquidityController.tsx#L206)以 `settings.savedAllowedSlippage` 作为LP min-output滑点，[controller:457](https://github.com/gmx-io/gmx-interface/blob/3c6870f8c8d044510b987b943bbff44b05035064/src/domain/gmsol/pools/GmsolLiquidityController.tsx#L457)把表单下拉的 `onSlippageChange` 直接接到 `settings.setSavedAllowedSlippage`。Solana选中时 `useChainId().chainId` 返回 `INITIAL_CHAIN_ID`（Arbitrum），因此写入的正是 TradeBox `AllowedSlippageRow`/`SwapSlippageField` 读取的同一 `getAllowedSlippageKey(chainId)` 设置。

**失败序列：** 用户在Solana Pools把滑点改成2% → 回到Trade页面，交易滑点被静默改为2%（EVM与Solana交易共用该key）；反向亦然，用户在交易里设0.3%会让LP min-output按0.3%计算。EVM LP不读这个设置：[lpMinOutput.ts:7](https://github.com/gmx-io/gmx-interface/blob/3c6870f8c8d044510b987b943bbff44b05035064/src/domain/synthetics/markets/lpMinOutput.ts#L7) `getLpDepositSlippageAmount` 固定为 `DEFAULT_SLIPPAGE_AMOUNT`（跨链另用常量），EVM GM表单也无滑点UI。另[PoolLiquidityForm:36-38](https://github.com/gmx-io/gmx-interface/blob/3c6870f8c8d044510b987b943bbff44b05035064/src/components/GmSwap/GmSwapBox/PoolLiquidityForm.tsx#L36-L38)把当前值追加在 `[25,50,100,200]` 之后，不排序，当前值为30时显示为 0.25/0.5/1/2/0.3。

**预期修复：** 优先复用 `getLpDepositSlippageAmount`（与EVM一致，删除下拉）；若产品确需可调，用Pools局部状态，不写交易设置。需产品确认是否保留滑点UI；不能以“Solana没有独立chainId”作为共享交易设置的理由。

<a id="r036"></a>

## R036 — solanaTrading关闭时Pools仍可review/prepare，确认后落通用错误

**最新处理：** 见[开放项逐项评估](#open-verification-20261203)，本轮已处理；下方发现及旧状态保留为历史。

**状态：待统一处理。级别：P3。类别：动作资格前置与反馈不准确；发送端保护本身有效。**

**证据：** controller中没有 `useSolanaTradingEnabled`；[sendLiquidityTransactions.ts:90](https://github.com/gmx-io/gmx-interface/blob/3c6870f8c8d044510b987b943bbff44b05035064/src/domain/gmsol/pools/sendLiquidityTransactions.ts#L90)与:158在prepare/发送前 `requireLiquidity(await fetchSolanaTradingEnabled(), "Solana trading is disabled")`，所以kill switch关闭时不会签名广播（已保护，不报为资金风险）。但 `requireLiquidity` 抛普通Error，第十三轮scratch证实 `getGmsolLiquidityErrorMessage` 将其映射为通用“Pool transaction could not be completed. Check your wallet and pool data before trying again.”。订单流在[GmsolOrderTxnSenderProvider.tsx:173](https://github.com/gmx-io/gmx-interface/blob/3c6870f8c8d044510b987b943bbff44b05035064/src/domain/gmsol/orderActions/GmsolOrderTxnSenderProvider.tsx#L173)/186前置显示“Solana trading is unavailable”。

**失败序列：** flag关闭 → Pools仍可填写、review、点确认并发起RPC prepare → 收到让用户检查钱包/池数据的错误，原因不可操作。Solana规范要求发送端复核flag（已满足），也要求PR写明flag on/off行为（见R043）。

**预期修复：** 复用 `useSolanaTradingEnabled` 作为review readiness，与订单同文案；发送端保留 `requireLiquidity` 并给类型化错误/分类映射，沿用R030的code分类，不做message子串匹配。

<a id="r037"></a>

## R037 — 无pending记录的拒签/失败错误按owner全局保留，换池/换输入仍显示

**最新处理：** 见[开放项逐项评估](#open-verification-20261203)，本轮已处理；下方发现及旧状态保留为历史。

**状态：待统一处理。级别：P3。类别：已证实的过期反馈。**

**证据：** [liquidityOperations.ts:250-257](https://github.com/gmx-io/gmx-interface/blob/3c6870f8c8d044510b987b943bbff44b05035064/src/domain/gmsol/pools/liquidityOperations.ts#L250-L257)在没有pending记录的失败（拒签、prepare失败等）时写 `{stage:"failed", error}`，只在下次submit（:226）或acknowledge清除；[controller:316-317](https://github.com/gmx-io/gmx-interface/blob/3c6870f8c8d044510b987b943bbff44b05035064/src/domain/gmsol/pools/GmsolLiquidityController.tsx#L316-L317)只通过 `isUnrelatedTerminal` 把completed/cancelled终态限定在当前pool/intent，`failed`+`error`不受限定。

**第十三轮实际执行：** 真实 `LiquidityOperations` + sender reject `{code:4001}` 后状态为 `failed/busy=false/"Transaction cancelled in wallet."`，等待后仍保留；controller harness中在A池拒签后切到另一个 `GMSOL_MARKETS` 池，前置断言（字段已换为新池short token）通过，`state.error`仍为“Transaction cancelled in wallet.”（soft断言失败）。

**影响：** 用户在B池或修改输入后看到A池的拒签/失败文案，误以为当前请求失败。属反馈准确性问题；本轮未单独核对该残留错误对review按钮的影响，不据此扩大级别。

**预期修复：** 与 `isUnrelatedTerminal` 同一规则：记录失败对应intent/pool，非当前intent不显示；或在intent变化时acknowledge。保留同一池同一输入下的错误显示（现有用例意图）。

<a id="r038"></a>

## R038 — Shift在切到GLV或深链时保持选中，缺EVM同款回退

**最新处理：** 见[开放项逐项评估](#open-verification-20261203)，本轮已处理；下方发现及旧状态保留为历史。

**状态：待统一处理。级别：P3。类别：已证实的EVM一致性缺口。**

**证据：** [useGmsolPoolsDetailsState.ts:60](https://github.com/gmx-io/gmx-interface/blob/3c6870f8c8d044510b987b943bbff44b05035064/src/domain/gmsol/pools/useGmsolPoolsDetailsState.ts#L60)在pool变化时重置金额/代币，但不重置 `operation`/`mode`；该hook挂在 `GmsolSyntheticsStateProvider`（pageType pools）下，覆盖 `/pools` 与 `/pools/details`，状态跨导航保留。EVM [GmSwapBox.tsx:57](https://github.com/gmx-io/gmx-interface/blob/3c6870f8c8d044510b987b943bbff44b05035064/src/components/GmSwap/GmSwapBox/GmSwapBox.tsx#L57) `fallbackUnavailableOperation` 会把无法Shift的池回退到Deposit；`SolanaLiquidityBox` 复用 `GmSwapBoxHeader` 但没有该回退。

**第十三轮实际执行：** 真实hook + memory history：GM池setOperation(Shift) → /pools → GLV details，前置（地址为GLV、输入清空）通过，operation仍为Shift（soft断言失败）；controller harness在GLV+Shift下得到 `isGlv=true`、字段["GLV"]、错误“No compatible GM pools are available for this shift.”、`canReview=false`。`?operation=Shift` 深链到GLV同理。

**影响：** GLV页面出现无header选中项的Shift表单和错误，需手动切回；不会构造错误交易。

**预期修复：** 复用EVM回退逻辑（抽出共享判断或在Solana box/state hook中按同条件回退），不另写一套规则。

<a id="r039"></a>

## R039 — 持仓快照每5秒两次getProgramAccounts，生产RPC许可与成本未核实

**状态：待补证。级别：P2风险。类别：RPC负载/证据缺口，未证实当前失败。**

**证据：** [fetchPoolHoldings.ts:52-55](https://github.com/gmx-io/gmx-interface/blob/3c6870f8c8d044510b987b943bbff44b05035064/src/domain/gmsol/pools/fetchPoolHoldings.ts#L52-L55) `discover` 以discriminator+owner memcmp调用 `getProgramAccounts`，每个快照在:78和:110各调用一次（并发变化重试时更多），再加getMultipleAccounts；[useGmsolPoolData.ts:77](https://github.com/gmx-io/gmx-interface/blob/3c6870f8c8d044510b987b943bbff44b05035064/src/domain/gmsol/pools/useGmsolPoolData.ts#L77)按 `FREQUENT_UPDATE_INTERVAL`（5s）轮询。这是应用内唯一的getProgramAccounts调用；本地知识[验收基础设施历史](agent-acceptance-infrastructure-history.md)未记录生产RPC代理对该方法的允许/限流验证。

**人工review可能追问：** 每个连接钱包每分钟约24次程序扫描，在付费RPC或代理allowlist下是否被拒、计费是否可接受；失败时R001已保证不丢失已知身份，但会持续报错/重试。

**需补证据/取舍：** 对生产RPC代理执行一次只读方法许可与延迟核验；如有成本约束，降低discover频率（例如仅在初次、交易确认后或较长间隔重新发现，期间只读已知账户）。未取得证据前不改成已证实缺陷。

<a id="r040"></a>

## R040 — LP program id与WSOL mint定义在domain，未归属config/gmsol

**最新处理：** 见[开放项逐项评估](#open-verification-20261203)，本轮已处理；下方发现及旧状态保留为历史。

**状态：待统一处理。级别：P3。类别：明确规范不符合（Solana规范：program id与token放 `src/config/gmsol`）。**

**证据：** [stakingAccounts.ts:9-10](https://github.com/gmx-io/gmx-interface/blob/3c6870f8c8d044510b987b943bbff44b05035064/src/domain/gmsol/pools/stakingAccounts.ts#L9-L10) 定义 `GMSOL_LP_PROGRAM_ID`，且 `GMSOL_LP_POSITION_FILTER` 是 `POSITION_DISCRIMINATOR` 的base58副本；[liquidityAddresses.ts:13](https://github.com/gmx-io/gmx-interface/blob/3c6870f8c8d044510b987b943bbff44b05035064/src/domain/gmsol/pools/liquidityAddresses.ts#L13) 字面量 `WRAPPED_SOL_MINT` 与 `config/gmsol/tokens.ts` 的WSOL mint重复。与[第九轮](#第九轮维护性架构复用与局部精简)未编号的ASSOCIATED/COMPUTE别名建议不同，本项针对规范归属，不重复那条。

**预期修复：** program id移入 `config/gmsol/program.ts`，WSOL引用现有token配置，filter从discriminator派生；staking身份校验（PDA、vault owner、principal）本身经核对正确，不需改。

<a id="r041"></a>

## R041 — submissionGate新增两个无消费者导出

**最新处理：** 见[开放项逐项评估](#open-verification-20261203)，本轮已处理；下方发现及旧状态保留为历史。

**状态：待统一处理。级别：P3。类别：死代码/可删减。**

[submissionGate.ts:43-44](https://github.com/gmx-io/gmx-interface/blob/3c6870f8c8d044510b987b943bbff44b05035064/src/lib/solana/submissionGate.ts#L43-L44) `subscribeToSolanaSubmission`、`getIsSolanaSubmitting` 在整个src（含测试）无引用，消费者都直接用 `solanaSubmissionGate`。删除两行即可；不涉及gate语义。

<a id="r042"></a>

## R042 — PoolsTimeRange与SolanaLiquidityBox两份spec不满足测试准入

**最新处理：** 见[开放项逐项评估](#open-verification-20261203)，本轮已处理；下方发现及旧状态保留为历史。

**状态：待统一处理。级别：P3。类别：明确测试准入不符合/可精简；与R023（form回调转发）根因和文件不同。**

**证据：** `src/pages/Pools/__tests__/PoolsTimeRange.spec.tsx`：12个mock、1个用例，通过mock的 `GmList` 验证EVM页面把时间范围传下去，属于mock-asserting-mock/接线检查；`src/components/GmSwap/GmSwapBox/__tests__/SolanaLiquidityBox.spec.tsx`：6个mock、1个用例，只验证一个blocker hook被接线。对应的R022是review阶段发现、未进生产的缺陷，不适用“生产回归”例外。

**预期修复：** 删除两份spec；若R022的保护需要测试，应在controller/state层以真实生命周期断言未提交输入被保护，而不是断言mock被调用。测试行数预算当前满足（测试4446/源码5792），删除不是因为超预算。

<a id="r043"></a>

## R043 — PR正文含内部过程、相对R013/R015过期，缺flag与共享/sdk变更说明

**最新处理：** 见[开放项逐项评估](#open-verification-20261203)，本轮已处理；下方发现及旧状态保留为历史。

**状态：待统一处理（发布需用户授权）。级别：P3。类别：交付表达与Solana PR清单。**

**证据：** [#3407](https://github.com/gmx-io/gmx-interface/pull/3407)正文使用“P2 review repairs”“Fourteen confirmed P2 findings”“nineteen P3 items”等内部标签，并列出commit/tree/GPG细节，违反[PR表达规范](linear-development-workflow.md#commit分支与-pr-表达规范)“不复述排障时间线”；把R013、R015描述为已修复，与第十二轮重开不符。Solana规范要求的内容缺失：`solanaTrading` 发送端复核及flag on/off行为（见R036）；共享组件变更；`sdk/src/utils/tokens/types.ts:147` 给 `TokenAsyncData` 新增 `stakedBalance`；EVM可见变化 `GmTokensTotalBalanceInfo` 在 `isMultichainBalancesLoading` 且余额0n时由“-”改为加载态。

**预期修复：** 正文按需求能力/用户可见行为/flag开关/共享与sdk影响/验证范围重写，删去内部轮次；修复R013/R015后再写已修复。更新PR正文需用户明确授权。

<a id="r044"></a>

## R044 — Solana LP表单缺价格影响、USD值及高影响/高费用确认

**当前状态（2026-12-07接续核验）：共享表单与协议显示适配已实施并进入原Draft #3407（当前head `55e234c241`），包括signed price impact修复；最终统一验证与review仍未完成，未关闭。级别：P2风险。类别：EVM产品一致性。**

实施使用共享主卡片、BuyInputSection、PoolSelector／Pool行、InfoRows／GmFees与warning；按同报价market快照适配正向impact cap、USD单位与真实成本时点，保留交易流程。初次实施仅格式化与Vite开发模块转换；后续已提交并转入PR，但未运行该切片的测试／类型／lint／build或浏览器验收。最新交付与恢复顺序见[接续核验](issues/TRD-116.md#接续核验2026-12-07优先于下方历史状态)，原切片见[实施记录](issues/TRD-116.md#detail-交易表单共享组件实施待统一验证2026-12-04)。下文为原发现与核实的历史证据。

**2026-12-04定向源码核实修正：** 下文“EVM要求确认”不是当前Pools提交路径事实。官方release `265d902475`的useGmWarningState→GmSwapWarningsRow只显示高影响／高网络费warning，useGmSwapSubmitState→useLpTransactions未接强制风险勾选。固定协议`7fe4008292ff`与旧前端最新`ede41879`共同支持：无额外swap paths的GM／GLV取出impact为0；Shift的impact仅来自目标存入报告，费用合计存取两报告；已有GM买GLV无deposit report是合法零费用／impact路径。因此不应继续把这些项目统称待产品设计或缺SDK。基础对齐与现有warning可实施；仍需局部适配的是DepositReport原始正impact与实际cap后奖励的区别、费用／成本符号与同快照。完整来源、矩阵和未测试边界见[两项目核实](issues/TRD-116.md#两项目交易表单口径核实2026-12-04)。本段核实时未实施；现已按上方记录本地实施、仍未关闭，下文调查按历史版本保留，不作为新的产品审批门禁。

**证据：** [simulateLiquidity.ts:39](https://github.com/gmx-io/gmx-interface/blob/3c6870f8c8d044510b987b943bbff44b05035064/src/domain/gmsol/pools/simulateLiquidity.ts#L39)等处quote携带 `priceImpactUsd20`（GM存入取自报告[decodeLiquidityReport.ts:38-41](https://github.com/gmx-io/gmx-interface/blob/3c6870f8c8d044510b987b943bbff44b05035064/src/domain/gmsol/pools/decodeLiquidityReport.ts#L38-L41)，GLV存入0n，取出undefined），controller与 `PoolLiquidityForm` 均不消费；表单无USD值、无价格影响行，review弹窗“Pay {symbol}”显示原始字符串。EVM GM表单显示USD、`GmFees` 价格影响，并由 `useGmWarningState` 在价格影响≥`HIGH_PRICE_IMPACT_BPS`（sdk/src/configs/factors.ts:4，80bps）或高执行费时要求确认。

**影响：** 单边大额GM存入可能有显著负价格影响，用户在review前后都看不到，也无确认门槛；min-output只按滑点保护相对报价的偏移，不防止报价本身的不利影响。

**与既有记录的关系：** 第十轮曾作为未编号可选建议提出“未读取priceImpact可删”，与本项方向相反；本项以EVM一致性为依据，需要产品决定展示/确认，或明确Solana首版不展示并删除无消费者字段。人工reviewer也可能追问Solana规范“Never copy GMX components for Solana”与独立 `PoolLiquidityForm` 的关系：该表单由UI交付路径产生时，需在PR说明复用边界及为何不能复用EVM表单。

**补证：** 未执行真实WASM大额单边存入的影响bps计算；决策前如需量化，可沿 `composeGlvs.wasm.spec.ts` 固定fixture计算 `priceImpactUsd20` 与存入USD之比。

<a id="r045"></a>

## R045 — 广播后切换钱包／网络资格失效仍自动重发同签名交易

**状态：已闭合（2026-12-03，交付 `8fffab9833`，组合 head `967f2d97c9`）。级别：P2。类别：已证实的交易生命周期缺陷。原缺陷版本：`4aadde8281b2467ebf9b30a211d74d951fd74a1b`。**

**修复及关闭证据：** 原开发提交 `0e5173ed68`，精确签名转入交付 `8fffab9833`。runtime 将发送 session identity 与 `isIntentCurrent` 分开传入 sender；签名前／首次广播前仍同时检查两者，confirmation 的 `shouldResend` 检查网络开关、原 session 和原 durable pending 身份。钱包／网络／flag 失效后不再重发，但继续只读确认并保留 pending；同会话输入意图变化不取消已签交易的正常重发。正式真实 sender/runtime 回归覆盖五类转换，本地真实签名、发送 bytes、旧／新 owner pending 与晚确认均核对；另定向覆盖断连、同地址换连接器及离开网络再返回。原代码三处发送次数断言失败，修复后通过。完整版本、测试及受控 RPC 边界见[修复复审记录](#r045-r046-repair-20261203)。以下原始调查按对应版本保留。

**位置与根因：** [sendLiquidityTransactions.ts:199](https://github.com/gmx-io/gmx-interface/blob/4aadde8281b2467ebf9b30a211d74d951fd74a1b/src/domain/gmsol/pools/sendLiquidityTransactions.ts#L199) 传给 confirmation 的 `shouldResend` 只核对 durable pending 的 request/signature，未继续核对 `getIsSolanaNetworkEnabled()` 或发送会话。首次签名／广播前已有 `assertSession`，但这些检查不覆盖等待期间的定时器。共享 [sendSignedTransaction.ts:75](https://github.com/gmx-io/gmx-interface/blob/4aadde8281b2467ebf9b30a211d74d951fd74a1b/src/lib/solana/sendSignedTransaction.ts#L75) 每两秒读取该 predicate，为 true 时主动重新发送相同 bytes。

**最小失败序列与实证：** 合法池计划经真实 SDK/WASM 构建、validator、模拟和真实本地密钥签名，第一次 RPC 发送抛 transport timeout，状态查询持续 null；随后仅关闭 Solana network flag，或令发送 session 失效。推进五秒，两种情况及健康对照都从首次一次发送变为三次，bytes 相同。独立再用真实 `LiquidityOperations` 和 `solanaActiveSession.publishWallet` 将 owner A 切到 B：session 确实变化，但 A 的发送仍增至三次。三项“失效后不再主动发送”的目标断言失败；健康对照仍重发、durable signature 保留及最终 pending 对照均通过。

**实际影响与边界：** 用户离开发送 owner/network 或关闭网络开关后，前端仍主动向原 RPC 广播已签交易；首次发送结果未知时，这些后续发送可能成为实际被节点接收的发送。没有证明重复扣款：同 bytes／同签名不能据此推断重复执行，也不能保证停止重发会撤销此前广播。重发停止、只读确认继续、unknown pending 保留是三个独立契约。

**归因与去重：** 这是 116 新增 caller 的资格遗漏。当前继承版本的订单调用 [sendOrderTransactions.ts:592](https://github.com/gmx-io/gmx-interface/blob/4aadde8281b2467ebf9b30a211d74d951fd74a1b/src/domain/gmsol/transactions/sendOrderTransactions.ts#L592) 已将 network flag 和当前 owner 纳入 `shouldResend`；#3337 的 processed/unknown 重发经验也要求保留 owner/network 边界。共享 transport 只执行 caller 策略，不把它记为 #3337 缺陷。R036 是 review／confirm 前置及错误分类，本项发生在广播后，不重复原问题。

**最小修正方向与关闭证据：** 在现有重发 predicate 中同时保留 pending 身份检查，并核对当前网络开关／owner／有效发送会话；不要新建另一套全局 session，不以页面卸载等同交易取消。失效后停止主动重发，仍保留 pending 和只读确认／恢复，不清记录或标为 cancelled。以健康→首次广播未知→切钱包／离开 Solana／关闭开关的实际 sender+runtime 回归验证发送计数不再增长；另证健康重发继续、晚确认可对账且 pending 不因切换丢失。连接器同 owner 换会话的策略若不同须明确，而非通过放宽 owner/network 保护解决。

**实施条件核对（2026-12-03）：具备，可局部实施。** 原开发线 `53b1f43bdc` 与 delivery `4aadde8281` 均 clean、完整 tree同为 `1a225e7373`。所需 active session、network flag、durable pending 和 confirmation入口均已存在，无需 SDK／协议／API升级。一个实现注意点是当前 runtime传入的 `isCurrentSession` 同时包含 session相等和 `isIntentCurrent()`；不能直接将其整体复制到重发predicate，否则输入／报价变化也会停止已签原交易的重发。应在现有 runtime→sender契约里区分发送会话资格与签名前意图资格：重发消费会话／网络及pending身份，签名前继续检查两者；沿既有session identity处理owner/connector/network离开并保留只读确认。关闭证据补切换失效、同会话输入／报价变化、健康重发、pending保留和晚确认对账。该取舍可复用现有session契约，无需新增产品取消语义。

**证据边界：** 两项 scratch 测试共三个目标 soft 断言失败。真实 signer、SDK/WASM、sender、transport loop、durable storage 与第二例 runtime/session 参与；RPC、flag getter、计时和 status 受控，未连接真实钱包、RPC 或广播。日志 `/tmp/trd116-r15-resend-runtime.log`，辅助源码备份至本机 `/tmp/trd116-round15-probes/`，不将临时文件作为仓库永久回归或可移植证据。

**真实性／影响复核（2026-12-03，用户追问）：** 当前 PR head 仍为 `4aadde8281`。另加两项按“现有行为”断言的受控验证，首次 RPC 正常返回原签名（不注入 timeout）、确认仍 pending；随后真实 publish 第二个本地密钥的 wallet session，或真实 `setIsSolanaNetworkSelected(false)` 离开 Solana。两例均确认原 session 失效、五秒发送三次、全部 wire 相同、A 的 pending 保留且 B 无请求。说明该行为不依赖首次异常或人为替换 session predicate；生产 wallet publisher 和 networkChange 也会更新同一个 active session，但没有取消 sender 的等待 loop。源码还限定重发到 confirmed／failed／expired／约90秒超时，不是永久后台重发。

**影响判断：保留 P2、建议修复，但限定为发送生命周期／既有 owner-network 策略不一致。** 确认很快、切换时已结束则无此影响；只有仍等待确认时发生。原交易仍由 A 已签名授权，内容和金额不变，不会向 B 扣款，也不证明重复支付。首次是否被节点接受未知时，后续重发可能促成原交易落链，这是实际金融副作用的条件性风险，不是已发生的线上损失。停止重发仍不能承诺取消已广播交易。`solanaNetwork` 是本地网络功能 flag，不能将本验证扩大为 keeper `solanaTrading` 紧急开关的实测。两例通过表示复现现有错误行为，非修复通过；日志 `/tmp/trd116-verify-r045.log`，未真实广播。

<a id="r046"></a>

## R046 — 市场覆盖部分缺失时将健康子集的和显示为完整总 TVL

**状态：已闭合（2026-12-03，交付及组合 head `967f2d97c9`）。级别：P2。类别：已证实的数据完整性与展示缺陷。原缺陷版本：`4aadde8281b2467ebf9b30a211d74d951fd74a1b`。**

**修复及关闭证据：** 原开发提交 `bdaa16f6d9`，精确签名转入交付 `967f2d97c9`。仅在 Solana TVL 聚合 owner 增加 `!marketsError`，coverage/request/stale 期间返回 undefined 并复用未知展示；保留逐市场估值错误与 disabled 排除，不以包含钱包错误的 `base.error` 阻断公共总额。正式真实 pool hook/WASM/provider/context 验证完整 1000→缺 900 市场时未知→恢复 1000，并覆盖 request/stale、disabled 排除、无关 wallet 错误；每步健康池 LP 价格仍有效、marketErrors 为空。补充真实页面 TVL 与真实 merge/coverage/market composer 的组合验证通过。原代码三处总额断言失败，修复后通过。完整版本、测试及受控数据边界见[修复复审记录](#r045-r046-repair-20261203)。以下原始调查按对应版本保留。

**位置与根因：** [GmsolPoolsDataProvider.tsx:70](https://github.com/gmx-io/gmx-interface/blob/4aadde8281b2467ebf9b30a211d74d951fd74a1b/src/domain/gmsol/pools/GmsolPoolsDataProvider.tsx#L70) 只要求存在 markets、deposit tokens 且 `marketErrors` 为空，随后对当前可见 markets 求和。它虽接收 `marketsError` 并展示通用错误，却未用来源 coverage 判定总额是否完整。API config 列出 A/B、values 只含 A 时，真实 `mergeMarketsConfigValues` 跳过 B，`getGmsolMarketValuesGaps` 允许健康 A 继续可用并报告 B 缺失；B 不参与 pool compose，也不会生成 `marketErrors[B]`。因此这些条件不能证明全集完整。真实 [PoolsTvl:114](https://github.com/gmx-io/gmx-interface/blob/4aadde8281b2467ebf9b30a211d74d951fd74a1b/src/pages/Pools/Pools.tsx#L114) 直接将该值标为 “TVL in vaults and pools”。

**最小失败序列与实证：** 使用两个真实配置 mint，真实 API merge/coverage 前置断言确认“只缺 B、整体不 stale”可达；在 selector 数据边界提供合法 USD30 估值 A=$100、B=$900。真实 `GmsolPoolsDataProvider`→`PoolsDataContext`→`PoolsContent/PoolsTvl/UsdValue` 在完整状态给 $1,000；去掉 B、保留 A 并携带 coverage error 后，context 仍给 $100，真实主页面 DOM 是 `Pool data is unavailable. Please try again.$ 100TVL in vaults and pools`；恢复 B 后回到 $1,000。未知总额、最终 context probe 及真实 DOM 三个目标断言失败，健康、coverage 和恢复对照通过。React18 createRoot 最终重验结果一致。

**实际影响与去重：** 公共总 TVL 因单市场缺项骤降却仍使用完整总额标签，通用错误提示没有说明这是 subtotal；用户无法区分真实资金流出和数据丢失。它不证明资金损失或错误交易。R001 保护的是用户持仓身份／用户 GM 总持仓，本项是另一数据全集的公共 TVL 聚合；最新 R001 修复未改此聚合，保持已闭合。#3337 按市场局部降级本身是有效契约，不能为修总额而将其整体封禁。

**最小修正方向与关闭证据：** 复用已有市场覆盖／可估值完整性，在无法证明总额完整时给 unknown；如产品明确需要 subtotal，须明确标识范围。健康市场局部展示和交易可用性应保留，勿引入新缓存、补零或替代数据。以完整 1000→仅缺 900 市场→恢复 1000 验证最终总额 unknown／明确 partial，健康池仍可用；另核对合法 disabled 排除、价格缺项、首次加载及 EVM 既有行为，不机械把所有局部错误扩成全页阻断。

**实施条件核对（2026-12-03）：具备，可局部实施。** 现有 `marketsError` 已传到TVL聚合owner，coverage/request/stale的来源契约明确；在来源不能证明完整时保持总额undefined，可直接复用 `UsdValue` 的未知展示，不需要设计新subtotal文案或等待产品决定。只收紧Solana provider的总额资格，不用混合的 `base.error`（含wallet余额错误）无条件隐藏公共TVL；健康池局部数据／交易及EVM provider保持既有契约。定向补完整→缺项／缺价→恢复、合法disabled排除、无关余额错误及EVM对照即可证明本修复，不依赖真实钱包或生产RPC负载。

**证据边界：** 一项 scratch 的三个目标 soft 断言失败；真实 merge/coverage、React18 provider/context 和页面 TVL 渲染参与。selectors、wallet/timeRange 以及无关列表/布局受控，USD30 金额为独立手算 fixture；未在该探针运行真实 API 网络请求、全部 markets compose、RPC、余额或交易，也不冒称浏览器验收。源码追踪补足 coverage 进入 selector 的可达性。最终日志 `/tmp/trd116-r15-tvl-react18-final.log`，辅助源码备份位置同上。

**真实性／影响复核（2026-12-03，用户追问）：** 补充接入真实 `useGmsolPoolData`／SWR／固定 WASM GM估值及真实 `composeGmsolMarkets`，不再只手工提供空 pool context。以完整捕获 API 行的字段形状构造两份真实配置 market（估值金额100/900为受控fixture），经过真实 merge/coverage 和 composer传至 selector边界；RPC账户源按实际请求地址过滤返回固定账户fixture。健康 A 有有效 LP 价格、`marketErrors` 为空时，缺B后 provider/context/真实页面仍显示 $100 总 TVL，完整和恢复均 $1,000，证明 pool hook 的加载／估值 guard 不会持续拦住该状态。wallet未连接，说明本公共总额问题不以用户持仓或交易为前提。该一项按现有行为断言的测试通过；一次探索运行因harness原地裁剪复用账户对象导致恢复期缺B，已改复制及等待恢复后重验，不计业务缺陷。日志 `/tmp/trd116-verify-r046-final.log`；辅助测试备份至 `/tmp/trd116-verification-probes/` 后删除。

**影响判断：保留 P2、建议修复。** 部分缺项／缺价导致数值低估且完整总额标签不变，是可见的金融数据准确性问题；正常全覆盖时不触发，全部失效／加载中的unknown保护也不能反证部分缺项路径。现有通用banner已提示失败，故不能称为无任何警告；它没有交代部分和的含义。未证实或声称该值参与min-output／签名金额，也未证明线上实际已发生此次缺项。最小修复仍只处理总额完整性，不扩大全页／健康池的禁用范围。

<a id="r047"></a>

## R047 — 已成功创建的请求因后续签名历史为空被判过期并清除恢复记录

**状态：已修复并定向复审通过（2026-12-03，交付 `1de27868d6`）；级别 P2，原缺陷已证实。** 修复、旧记录／存储失败兼容、recent-cache依据、验证及剩余限制统一见[修复复审](#r047-授权修复与定向复审2026-12-03)。以下保留修复前证据。 2026-12-03 第十七轮在 #3407 `df6090a825dc5aad7f9bdf5055a83e6050e4851e` 复现；AC4 最终结果／执行后刷新、AC5 pending／失败恢复直接相关。触发条件是成功创建后再次查询签名历史得到空结果，不是普通的 RPC 抛错；本轮未证明生产 endpoint 出现该组合的频率。

**位置／归因：** [sender 成功返回](https://github.com/gmx-io/gmx-interface/blob/df6090a825dc5aad7f9bdf5055a83e6050e4851e/src/domain/gmsol/pools/sendLiquidityTransactions.ts#L231)把当前签名加入局部 `confirmedSignatures` 后直接返回，但 durable record 仍是发送前的 request，没有当前请求已成功的状态／slot。[reconcile](https://github.com/gmx-io/gmx-interface/blob/df6090a825dc5aad7f9bdf5055a83e6050e4851e/src/domain/gmsol/pools/liquiditySubmission.ts#L128)每次重查 creation signature，空结果加 finalized expiry 判断就返回 expired；[runtime check](https://github.com/gmx-io/gmx-interface/blob/df6090a825dc5aad7f9bdf5055a83e6050e4851e/src/domain/gmsol/pools/liquidityOperations.ts#L141)先处理 expired，后面才可能查 keeper。单 request 的 durable `confirmedSignatures` 为空，因而清记录、stage=failed、报 `Pool transaction expired before it landed`，从未进入有可信 terminal event 的 tracker。共享 expiry helper 继承自 #3337；本项针对 **TRD-116 将其用于长期 keeper pending、没有保留已知创建事实并在核验终态前清记录的接续**，不把前置 helper 自身重报为本 PR 缺陷。

**最小失败序列（真实 sender 串联，不只 seeded pending）：**

1. 固定 SDK/WASM 0.11.0-beta.1 构建并验证 native SOL GM deposit，生成本地一次性合成 keypair，实际签名并走生产 sender／LiquidityOperations.submit；transport 受控返回 creation signature finalized／err=null／slot=200。先断言 runtime 达到 executionPending，durable request 可读。旧 lastValidBlockHeight=150。
2. 给同一 request 提供合法 Removed completed 事件：正确 store program、event authority、store/request/market/owner，keeper slot=242，成功 transaction；单独调用生产 tracker 确认解码 completed 和 keeper signature，证明终态并非不存在／身份不匹配。
3. 后续 creation signature 的两次历史读取均返回 null，finalized epoch height=151、absoluteSlot=200，状态读取 context.slot=200。当前实现误判 expired，跳过 tracker。对照输入既满足已有 expiry helper 的两个读取／slot 条件，又与步骤1、2已知的成功事实冲突。
4. 分别在同一 runtime，以及真实 submit 后重新创建 runtime／restore 再 check，两例均得到 failed、错误的“未上链过期”、无 keeper signature、history 查询数0、durable pending 已清。恢复路径失去已存在的请求及终态证据。

**对照与反证：** 同一合法事件、创建签名历史仍可查时，runtime 正常 completed、keeper 链接信息正确、清 pending；历史为空但尚未过期时，当前代码进入 confirming 并保留 pending。选择初始 **finalized** 排除“confirmed 后合法 fork 回滚”解释；没有依赖第一次无状态、低于 finalized slot 的旧节点、无效事件或缺失创建签名来制造失败。正式 suite 中“从未确认的模糊广播有足够过期证据后可恢复”继续通过，修复不能简单删除全部 expiry 判断。

**影响及证据边界：** 已完成的动作显示成未上链失败，完成回执／终态 slot 刷新路径未走，恢复记录和 Check status 入口丢失。controller 消费 `submission`、`error`、`terminalSignature`，form 对应显示错误、交易链接及检查按钮；这些 UI 后果本轮为源码追踪，未运行浏览器。源码还表明 `!submission` 解除这层 review 阻断，但其他余额／报价资格仍独立生效；不声称本轮动态证明了重复创建、自动广播、重复扣款、资产丢失或真实 RPC 存储故障。多步先前 prepare 非空时会降级 prepared 的相邻分支同样可疑，未动态扩展为已测动作全集。

**去重：** R014 是可信事件位于后续页而查不到，本项连第一页都不查；R017 是协议执行后可能未关闭、没有 Removed，本项明确存在可验证 Removed；R010 是已识别终态后链接丢失，本项未识别终态。R028 的 prepare 累加／失败降级已修，本项丢失的是 **当前 request 自身的已知确认事实**，不能用前序签名或余额 floor 替代。以上旧编号不重开。

**最小修正／关闭条件：** 在现有 durable owner 内保留当前请求已成功创建的事实及其 slot／确认语义，恢复和对账不能仅凭后来的空历史把它解释为从未上链。可信 keeper terminal 可独立确立结果；拿不到终态时保留可恢复的未知状态，明确区分初次广播未知、已确认创建、finalized、真正失败／过期及可能的 reorg，不默认将 confirmed 视为永不回滚。补正式回归：实际 sender finalized→历史空＋旧 lifetime 结束→live/reload；已存在完成／取消事件正确消费、无终态保留请求；从未确认的真实过期仍能恢复；前序 prepare/wrap 不回滚、不把当前 request 重解释成仅准备。沿原开发线修复并精确转入既有 delivery，保持 storage 失败阻断、owner/network/session 与既有分页／可信身份保护。

**实际验证：** 一份临时 probe 4 个用例，健康与未过期两项通过，live／restore 两项在10处目标 soft 断言失败；最终日志 `/tmp/trd116-round17-confirmed-recovery-final.log`，临时源码备份 `/tmp/trd116-round17-probes/confirmedRequestRecovery.scratch.spec.ts` 后精确移除。真实 SDK/WASM、验证器、本地签名字节、sender、durable storage、runtime 与 tracker 参与，RPC／计时／flag 为受控边界；不是真实钱包／链上广播／线上发生证明。早期“未过期应保持 executionPending”的测试预期已按现有合法 confirming 行为纠正，不将它列成另一缺陷；早期 blanket reload-not-idle 断言已移除，避免与正常完成后可清记录相矛盾。

**真实性与实际影响补核（2026-12-03，用户追问）：保留P2、建议修复；已证实代码故障，不称线上已发生。** 为排除“null history是随意mock出来的不可能响应”，独立核对已安装`@solana/rpc-api`的getSignatureStatuses契约：searchTransactionHistory=true会查local block storage，再查“if available”的archival storage，不保证全部旧历史存在。进一步读取[Agave固定源码812c7f9的get_signature_statuses](https://github.com/anza-xyz/agave/blob/812c7f9c76916aff194cb89b235f6301c3a4b204/rpc/src/rpc.rs#L1598)：recent cache未找到后查rooted blockstore；本地未找到且无bigtable返回None；有bigtable时查询结果`.await.ok()`也会把归档错误变成None，而response context可继续使用当前bank.slot。因此，两次null加较新的context.slot不能证明旧交易从未成功。此为真实RPC实现允许的响应路径，不代表GMX代理当前部署相同Agave版本或已经触发归档故障；关闭transaction history通常会报错，普通RPC抛错也不是本项触发。

补充probe将后续context推进为10001、finalized absoluteSlot=10000／height=9000，keeper事件slot=9998，创建仍为此前finalized slot200；排除事件slot晚于受控当前读取slot的时序疑问，并模拟创建历史已超出recent cache。live/restore仍在10处目标断言失败，健康／未过期两项对照通过，最终4项中2失败2通过，10.04秒；日志`/tmp/trd116-r047-authenticity-controls.log`。真实SDK/WASM／本地合成签名／sender／storage／runtime／tracker参与、RPC受控，临时文件备份`/tmp/trd116-r047-authenticity-probes/`后移除，业务HEAD/tree未变且clean。未对生产RPC注入故障或新增资金交易。

实际影响严格限定：错误报“未上链过期”、丢失请求恢复记录／检查入口和keeper回执，未消费terminal slot。**expired分支仍会调用普通余额refresh，不能称余额必定不刷新或永久陈旧。** 正常创建与keeper通常很快完成，且签名历史始终可查时不触发；更相关的是页面关闭／切网暂停后长期恢复、RPC历史不完整或归档失败。即使keeper也查不到，抹掉已知成功创建仍是错误；可信keeper可查的probe证明该前置分支还会阻断独立终态证据。允许用户再次review只代表pending这一层阻断解除，余额／报价等其他限制仍在，没有证明自动重试、重复执行或资产损失。生产触发频率未核实，按**有条件的恢复与状态准确性缺陷**处理，不升P1、不宣称每笔交易都会受影响。

**实施条件核验（2026-12-03）：具备局部修复与定向验证条件。** 原开发`solana-pools-v3-trd-116`/`eeff632a6e`与delivery`codex/solana-pools-release-trd-116`/`df6090a825`提交tree同为`1851e402d5`，远端#3407仍该head／OPEN Draft；delivery clean。开发保留此前8个无关格式差异，本轮逐文件核对，不涉及本项pool源码／测试，实施须原样保留并精确暂存，不能为了clean而提交或撤回。SDK/WASM、依赖、既有sender/tracker/controller suites及真实性probe均可用；无需升级SDK／后端／#3337或等待R017/R039/R044，生产RPC触发频率不影响本地失败序列的修复条件。

修正可限定在现有submission持久化／sender成功保存／runtime对账和相应测试；保留当前request的成功事实及slot，区分confirmed与finalized／reorg，不靠后来null覆盖成功，可信keeper终态可独立对账。**旧pending无新增字段时不能虚构已确认，已被旧代码删除的记录也无法凭空恢复**；兼容路径须先利用可信终态或请求证据，证据不足保留未知，并让新记录中从未确认的真正过期仍有退出路径。这是实施需覆盖的契约边界，不需新增外部服务。验证至少包括live/reload、完成/取消/无终态、旧记录、确认后存储失败、真实过期和前序prepare/wrap保护，按相关suite执行，不默认全量。先原开发实现与验收，再签名精确转同delivery复验更新同Draft；release22冲突及最终组合仍独立未闭合，不将局部修复完成当可合并。本次仅判断实施条件，未改业务。

## 独立保留的既有事项

多步 prepare 部分成功后的失败／存储失败／重建 runtime 已在后续[P3处理切片](#p3-verification-20261203)补入实际 sender 的受控组合证据；早期“延期”记录仅属历史，不能继续列为当前未执行项。真实浏览器、钱包、广播和 keeper 组合仍未验；R017“已执行未关闭”是另一条独立恢复边界。#3337 前置及 release 冲突／最终组合继续在 issue 交付记录维护。

## Review 轮次

| 轮次 | 日期 | 审查版本与范围 | 新增/更新 | 结果 |
| --- | --- | --- | --- | --- |
| 1 | 2026-12-02 | #3407 `b55e15ba10`，相对#3337 `58669046a4`的116增量 | 新增R001–R004 | 需修改；四项尚未修复 |
| 2 | 2026-12-02 | 同一head/tree；再次核验需求、PR、评论、协议及真实消费者 | 新增R005–R008；R003追加VI同根证据 | 需修改；合计八项待统一处理 |
| 3 | 2026-12-02 | 同一head/tree；沿估值账户、终态回执和GM→GLV原子输出追到消费者 | 新增R009–R011；R001补充GM来源失败 | 需修改；合计十一项待统一处理 |
| 4 | 2026-12-02至03 | 同一head/tree；GLV成员正cap、disabled GM资格及共享消费者 | 新增R012–R013；与R002/R006/R011逐项区分根因 | 需修改；合计十三项待统一处理 |
| 5 | 2026-12-03 | 同一head/tree；终态历史完整性、按动作消费余额及取出dust | 新增R014–R015；R011补GM/GLV取出双零输出 | 需修改；合计十五项待统一处理 |
| 6 | 2026-12-03 | 同一head/tree；价格保留快照、来源错误及review后最终资格 | 新增R016；与R005/R009/R015区分根因 | 需修改；合计十六项待统一处理 |
| 7 | 2026-12-03 | 同一head/tree；请求执行/关闭边界与重载后的最终操作状态 | 新增R017恢复证据缺口；未新增独立已证实业务缺陷 | 需修改；十六项待统一处理，另有一项待补证/待决策 |
| 8 | 2026-12-03 | 同一head/tree；自动fallback、有效支付mint及原单位输入 | 新增R018；旧review失效、恢复和显式切币对照通过 | 需修改；十七项待统一处理，另有R017待补证/待决策 |
| 9 | 2026-12-03 | 同一head/tree；维护性、架构复用与局部精简 | 新增R019–R021；PDA旧建议补证 | 需修改；二十项待统一处理，另有R017待补证/待决策 |
| 10 | 2026-12-03 | 同一head/tree；计算依赖、自动更新生命周期及测试准入 | R020补VI推导/临时候选对照；新增R022–R023 | 需修改；二十二项待统一处理，另有R017待补证/待决策 |
| 11 | 2026-12-03 | `b55e15ba10`；逐层对照已有交易/lib owner | 新增R024–R034；其后P2/P3修复历史见上方评估表 | 历史需修改 |
| 12 | 2026-12-03 | `3c6870f8c8`；P2/P3修复后T3反证、需求/协议/最终消费者 | 重开R013、R015；未新增编号 | 需修改；两项P2，另R017待补证/待决策及release组合未验证 |
| 13 | 2026-12-03 | `3c6870f8c8`；共享设置、flag、状态作用域、EVM一致性、RPC负载、规范/测试/PR表达 | 新增R035–R044 | 需修改；R013/R015仍重开，R035 P2，R039/R044待补证/待决策 |
| 14 | 2026-12-03 | #3407 `a09acffd0d`；排除祖先`58669046a4` | R001重开：API部分缺项/过期的GM身份接缝；无新编号 | 需修改；正式22文件153项通过，两个新反例失败；R017/R039/R044及release组合仍未闭合 |
| 15 | 2026-12-03 | #3407 `4aadde8281`；排除祖先`58669046a4` | 新增 R045 重发资格、R046 公共总 TVL 完整性；R001 保持已闭合 | 需修改；正式21文件148项通过，三项新探针六个目标断言失败；R017/R039/R044及release组合仍未闭合 |
| 16 | 2026-12-03 | #3407 `967f2d97c9`／tree `dfd082fbc9`；排除祖先`58669046a4` | 重开R015（LP来源反向依赖）与R008（GLV CAP分支）；无新编号 | 需修改；正式21文件150项通过，两项反例共四处目标失败；R001/R045/R046保护保留，release22冲突及R017/R039/R044未闭合 |
| 17 | 2026-12-03 | #3407 `df6090a825`／tree `1851e402d5`；排除祖先`58669046a4` | 新增R047：已finalized创建因后续空历史被清除；live及restore反例，健康／未过期对照 | 需修改；正式26文件281项通过，R015/R008修复保留；release22冲突及R017/R039/R044未闭合 |

2026-12-02：按用户要求将四项问题迁入本持续清单，后续多轮review继续在此累积，最终统一处理。此次只整理文档，未重新review源码、执行新业务测试或实施修复。

### 第二轮：最大深度只读审查的实际范围与证据

本轮按用户要求创建并执行review目标，使用gmx-pr-self-review及现行interface-review、architecture、Solana、tests规范。审查级别T3。目标仍为PR head b55e15ba108161e1a31ca815e5c66ea77a7e0305，排除#3337 head 58669046a411351e06c2c25af3d25a6490408553所属实现；二者相对差异112文件、11,512新增/385删除（含locale/fixture），23条增量commit本机签名均G。运行目录开发v3 head 53a1fab593af8db7b1c59e4eb5c9875186677d42与PR完整tree均为65de68e0e7d588373d25667cee197e888d2a9fd2。review问题落在116新增入口/消费者；继承的共享代码只沿这些入口核查适用语义，不把#3337基础能力重审一遍。

**需求核对：** 实时TRD-116正文updatedAt为2026-12-02T02:40:12.691Z，唯一评论仍为拆分子issue说明。当前池数据、估值/供给/组成/容量、wallet与经验证staking（含staking-only与多个账户）、配置GM及两类GLV、真实SQD GLV历史、共享桌面/移动页面和EVM保持是本次范围。历史APY/performance/GM history/fee earnings已分到TRD-269，Earn相关验收沿用既有延期决定；Shift已进入当前实现，不重提旧“缺Shift”问题。未修改Linear。

**版本与交付边界：** 开始/结束#3407和#3337的head未变；#3407仍OPEN Draft、CONFLICTING/DIRTY，无正式review及inline review comments，仅两个Cloudflare Pages检查SUCCESS。当前官方release经GitHub branch API及git ls-remote交叉核验为6d6adcab20f0ab5cd19754ed74c59623ef8bded7；PR API的base.sha/baseRefOid返回ad09005b59c15c6ad53b4aedfb195da14fa9a3d4，#3337返回5342ad8e1d564813f78a143d93c1a8d73c01cba4，不能把这些PR字段称为当前release tip。以实际远端release为集成目标；第一轮同head/release下的冲突核验继续有效，未merge、解决冲突或验证release组合。最新Pages目标为[app](https://022f312e.gmx-interface.pages.dev)/[home](https://c8717086.gmx-interface-home.pages.dev)，本轮未做预览浏览器/钱包验收。

协议定义按本任务固定SDK/Rust版本7fe4008292ffc09061f3a733ad9b5cd2e6235fa8核对；协议仓库本地固定checkout仍29d74d9942619182500a4fedec3ada52f418f2a2、clean，官方HEAD只读核实为d43f8af9a8f8770c6321309cd279d389b377650f，与前轮观察相同。本轮没有更新依赖、checkout或主项目gitlink。

**经验应用账本：** 复用/定向重读RL-01～07、#3337两轮失败/重构复盘及#3193/#3201的既有review反馈。不是以“读过”作为通过依据。

| 经验/规范 | 当前触发路径 | 最终消费者或外部效果 | 证据与结论 |
| --- | --- | --- | --- |
| RL-02、#3193 Divhead/Sulliven：失败、缺估值或disabled不等于资产消失 | 原始身份/已知mint→compose→正常筛选及后备筛选 | GM/GLV逐资产身份、wallet/staked展示 | **已证伪/需修改**：R001源失败；本轮R006仅切disabled即正常行与后备行同时消失 |
| RL-02/04：确认floor须抵达每个可花费读取入口 | keeper/confirmed→持久floor→LP读取；另一支付余额入口→普通RPC/SWR | LP余额与支付Balance/Max、error及canReview | **LP定向样本已保护，整链需修改**：保留前轮迟到/重挂载/storage/owner/RPC保护证据；本轮R005真实RPC读取链接受slot100低于floor300，字段150且canReview true |
| RL-02/06：同名字段、单个适配入口不等于所有协议消费者一致 | Solana零cap、成员gmBalance及价格端点→共享composition | GLV TVL/CAP、backing百分比、GM CAP与Buyable | **已证伪/需修改**：R002零sentinel；R007独立82/18实际50/50；R008同页mid/max政策不一致，限定为P3展示问题 |
| RL-03/04/05：用途资格、会话身份与交易意图分别验证 | wallet+staking总额与wallet-only支付；owner/connector/session、共享gate、显式确认、签名message | 总Balance、可花费额、签名前计划与两个入口互斥 | **已保护（既有定向样本）**：复用同tree的controller/selector/shared sender及wallet变异测试；静态核对原始plan和冻结review身份。未外推跨tab、所有钱包或线上所有路径 |
| RL-04/05：多个prepare步骤的事实须由实际sender恢复 | 第一步已确认→后一步拒签/失败/存储失败→重载 | 已确认资金、pending、重试与防重复支付 | **未闭合**：用户已明确延期的组合证据，未执行该场景；seeded恢复与单独失败测试不能代替它 |

结构单独核对状态owner/生命周期、单向层次、ABI数字、helper复用、测试独立预期与继承组件接缝。R003补充VI解码尾项，R004仍为明确规范问题；没有把“private字段”、必要订阅绑定、操作卸载后继续跟踪或新增class数量当作缺陷。GLV零cap、Shift removal字段按固定Rust核对，未把不存在的toMarket字段强加给事件。没有为简化重复helper建议放弃Token-2022或生命周期保护。

**实际验证：** 前轮同tree的20文件218项定向通过继续作为受限证据复用，不称为本轮重新运行。第二轮新增三个临时探针文件共四个用例，使用命令级NODE_OPTIONS=--max-old-space-size=8192及项目Yarn/Vitest执行；最终全部到达目标业务断言并失败（3文件/4失败，约9.74秒），用于证明R005–R008，不是通过的回归suite。

| 探针 | 真实消费者与受控边界 | 最终观测 |
| --- | --- | --- |
| collateralFreshness.review.scratch.spec.tsx | 真实ATA/Token账户解码、RPC批读取、余额hook/SWR、controller；getRpc传输响应、钱包/报价/LP上下文受控 | slot200/100→floor300→slot100/150；请求无minContextSlot；字段150、canReview true、无error |
| disabledHolding.review.scratch.spec.tsx | 真实useFilterSortPools、GmsolPoolsDataProvider及UnavailablePoolHoldings；selector/read model受控 | priced wallet12/staked34 GM从enabled切disabled；mint消失、fallback数量0 |
| compositionReaders.review.scratch.spec.tsx（两个用例） | 真实useCompositionData/CompositionTable及金融helper，合法受控市场模型 | 持仓9:1的backing实际50/50而非82/18；GM CAP实际80而非同页max政策120 |

composition探针最初遭遇Vitest export-star循环导致getPoolUsdWithoutPnl/isMarketInfo未初始化，属于harness失败，未计入发现。最终harness仅在barrel出口延迟委托真实SDK/utility函数，没有mock计算结果，之后才达到上表业务断言。首次错误使用pnpm被项目packageManager拒绝，改用项目固定Yarn；该工具错误不算业务失败。

最终探针源码保存在本机/tmp/trd116-round2-probes/，日志/tmp/trd116-round2-final-probes.log；三份临时文件已从开发目录移除，源码tree未变、业务工作区clean。上述每项均保存了输入、独立预期、失败路径和mock边界，可据此重建，不依赖临时文件永久存在。本轮未新增永久业务测试、运行全量suite、重新build、签名/广播或部署；纯文档收尾仅检查本次链接与diff。

**收敛判断：** 当前已有能在真实消费者失败的反例，应先处理R001–R008再复审，不适合给APPROVE。最高优先顺序为支付余额新鲜度、资产身份完整性、协议/组合展示，再处理规范尾项及P3口径一致性。新一轮修复必须保留本轮未失败的LP floor、staking/wallet分离、会话/签名/恢复保护，按各条关闭证据核对组合。外部集成冲突、延期的多步恢复与本轮未执行的真实页面/钱包仍是独立边界；深度review不能承诺人工review零新增问题。

### 第三轮：估值新鲜度、终态回执与原子输出边界

2026-12-02继续执行用户要求的深度review目标。审查级别T3，使用gmx-pr-self-review及已加载的interface-review、Solana、architecture、tests规范。PR #3407 head仍为`b55e15ba108161e1a31ca815e5c66ea77a7e0305`，排除#3337 head `58669046a411351e06c2c25af3d25a6490408553`；开发v3 head `53a1fab593af8db7b1c59e4eb5c9875186677d42`与PR完整tree同为`65de68e0e7d588373d25667cee197e888d2a9fd2`。沿用已核实的112文件/23条增量commit范围及签名证据，不重审#3337所属实现。

**实时需求与归因：** 重新读取TRD-116正文、关系和评论，updatedAt仍为2026-12-02T02:40:12.691Z，七条AC及唯一拆分评论未变。按AC核对配置GM、WSOL-USDC/USDC-USDC GLV，当前估值/TVL/supply/composition/capacity/rebalance，wallet+multiple staking（staking-only、不重计、spendable分离），存取/预览/fees/SOL/rent/终态刷新，网络/钱包/pending/失败，真实SQD GLV Price历史及导航/EVM保持。历史APY/performance、GM history/earned fees属TRD-269；Earn验收、多步prepare组合验证沿既有延期；Shift已有明确授权与真实样本证据，未重提缺Shift。新增R009/R011分别命中当前估值新鲜度和存入预览/原子输出/费用边界；R010限定为终态回执反馈。已有R001补入GM账户源失败，未重复编号。

**本轮经验应用账本：** 复用前两轮RL-01～07、#3337系统与重构复盘，并回读#3193 Divhead缺价丢资产、失败刷新变空的原评论；#3201无区分力guard测试和共享setter回归按已有取证应用。#3337正式reviews为空，来源是直接提交与复盘，未称其有正式人工review意见。

| 经验/规范 | 当前触发路径 | 最终消费者或外部效果 | 证据与结论 |
| --- | --- | --- | --- |
| RL-02/04：floor须覆盖每个事实来源，墙钟fresh不等于链上fresh | 确认/keeper→持久holdings floor；估值Market/Mint/GLV/VI另经普通RPC→SWR→compose | GM供给/价格、由其派生的估值及quote资格 | **已证伪/需修改**：R009真实RPC解码/WASM/hook接受低slot并标fresh；不能以LP数量已追上关闭估值契约 |
| RL-02、#3193：撤销估值不能抹掉已知资产身份 | 仅pool accounts源失败→current撤销→空compose→progressive丢失 | GM逐资产身份及依赖它的后备数据 | **已证伪/需修改**：R001补证到最终hook，GM后备页面链路静态确认；未冒充本轮渲染实测 |
| RL-04/05：外部事实、阶段及回执分别保留 | 创建签名A→身份匹配keeper签名B→清pending→terminalSignature | 表单终态唯一交易链接 | **已证伪/需修改**：R010完成/取消两类真实tracker/runtime探针均保留A；终态事实本身正确，限定反馈P3 |
| RL-03/06：正数输入不保证原生输出/最小接收为正 | 1atom GM→真实WASM GLV quote→unsigned build/validate；该quote形状→controller | 零输出、min0、付费计划及canReview | **已证伪/需修改**：R011两段证据；固定Rust的0≥0校验反证“协议必会拒绝”，未签名/广播 |
| RL-01/04：简化不应破坏持久化与生命周期 | fail-closed submission/floor保存→恢复；共享wallet validator/gate/session→两个sender | 防重复、owner/connector失效及提交互斥 | **已保护（既有定向样本与源码核对）**：通用Storage吞异常，不能机械替换；共享钱包验证抽取未确认新增安全缺陷，不以删行/类数评价结构 |
| RL-04/05：实际多步部分成功不能由seeded pending代替 | 首笔prepare确认→后步失败/拒签/存储失败→重载恢复 | 已确认资金、恢复及防重复支付 | **未闭合**：用户明确延期，本轮未执行；现有单项测试不替代组合 |

**转换及读取方矩阵：** 本轮只补受影响接缝，不将所有未动态验证状态写成通过。

| 来源/转换 | 最终读取方 | 证据状态 |
| --- | --- | --- |
| holdings已追上执行floor，估值账户却由slot200回到100 | useGmsolPoolData的GM supply/price/isStale/error | 动态失败R009；GLV/VI同入口静态追踪，待修复后分别闭合 |
| 已知GM成功→pool accounts源reject | progressive持仓身份、marketError | 动态失败补R001；恢复/owner切换/最终后备渲染为修复关闭条件 |
| 创建确认→keeper completed/cancelled→pending清除 | runtime terminalSignature→controller→View transaction | runtime两类动态失败R010；UI链接源码确认 |
| GM-as-pay 1atom→零GLV输出与min0 | 真实unsigned spend/fee参数及controller review资格 | 两段动态失败R011；未实签/广播，也未用mock金额替代WASM计算 |
| owner/RPC/connector切换、卸载/重挂载、恢复 | LP floor、共享gate、session及两个入口 | 复用同tree既有受限测试和前轮消费者证据；不外推至估值/支付余额的未闭合契约 |

反证排除：Shift入口按getMarketPoolName抵押组与固定mint匹配追踪，未将其误判为EVM配置导致无入口；固定Rust的GLV MaxAfterDeposit估值核对未确认新的cap定价错误；getPoolSellable的SDK约束、同抵押输入、wallet/staked用途分离、review冻结及签名前后模拟未确认新的独立缺陷。通用Storage会吞写入异常，拒绝将其作为pending/floor持久化的机械简化。尚未实测的共享time-range跨日候选未定性、未编号；低置信候选不以数量计入已证实发现。

**实际执行与限制：** 本轮四个临时探针文件、六项用例均到达目标业务断言并失败：poolValuation两项（R009/补R001）、terminalReceipt两项（R010完成/取消）、zeroOutput一项及zeroOutputController一项（R011）。命令使用项目Yarn/Vitest及命令级NODE_OPTIONS=--max-old-space-size=8192；三次运行约8.52/0.99/8.43秒，退出码均1。React18 legacy render及Browserslist提示不是失败归因；没有导入/setup失败计入发现。前轮同tree的20文件218项通过仅复用其原范围，不是本轮重新通过，也不足以覆盖这六个反例。

临时源码备份为本机`/tmp/trd116-round3-probes/`，日志为`/tmp/trd116-round3-{probes,zero-output,zero-controller}.log`；精确移除四个临时业务文件后，v3 clean且HEAD/tree未变。各条已保存可重建输入、触发、独立预期与边界，不依赖/tmp永久存在。无永久业务测试/实现改动，无全量测试、types/lint/build重跑、浏览器、钱包、广播或部署；文档收尾只检查链接和diff。

收尾回读#3407/#3337 head均未变；#3407仍Draft、CONFLICTING/DIRTY，无正式review及inline comments，仅两项Pages SUCCESS。官方release branch API仍为`6d6adcab20f0ab5cd19754ed74c59623ef8bded7`，不以PR旧base字段冒充它。前轮同head/release的冲突观察复用，未合并/解决或验证release组合。协议远端HEAD只读核对为`d43f8af9a8f8770c6321309cd279d389b377650f`，固定checkout `29d74d9942619182500a4fedec3ada52f418f2a2`不动；实际语义判断使用vendor SDK对应固定Rust `7fe4008292ffc09061f3a733ad9b5cd2e6235fa8`，没有更新gitlink/依赖。

**当前就绪判断：需修改（NEEDS CHANGES）。** 三轮累计十一项待统一处理，优先修估值/支付余额新鲜度、资产身份及零输出动作边界，再复审协议/组合展示、规范及P3反馈。个人知识已接续，但不等于PR修复、需求验收或release组合通过；延期的实际sender多步恢复与真实页面/钱包范围仍明确保留。当前目标完成指完成本次有证据、去重、可恢复的审查，不承诺人工review零新增问题。

### 第四轮：GLV成员容量与disabled市场动作资格

2026-12-02继续执行用户要求的深度review目标，2026-12-03完成收尾；接续gmx-pr-self-review及现行interface-review/Solana/architecture/tests规范，T3。PR #3407 head仍为b55e15ba108161e1a31ca815e5c66ea77a7e0305，排除祖先#3337 head 58669046a411351e06c2c25af3d25a6490408553；开发v3 head 53a1fab593af8db7b1c59e4eb5c9875186677d42与PR完整tree均为65de68e0e7d588373d25667cee197e888d2a9fd2。沿用已核实的112文件/23commit增量及签名证据，不重审3337实现。

本轮实时读取TRD-116正文、关系与评论，updatedAt仍为2026-12-02T02:40:12.691Z，七条AC及唯一拆分评论未变。新增R012命中当前capacity/有效preview/费用要求，R013命中网络/池状态变化后的动作资格；R001–R011全部去重后保留。配置GM及两种GLV、当前估值/供给/composition/rebalance、wallet+多staking及staking-only、spendable分离、存取/fees/SOL/rent/结果刷新、GLV真实SQD history、导航与EVM保持按前三轮证据及本轮接缝读取核对。TRD-269历史收益范围、Earn验收与用户延期的实际多步sender组合验证不擅自扩回本轮；Shift不重提为缺功能。没有新需求变化或业务修复。

**经验应用账本：** 接续RL-01～07、#3337系统/独立重构复盘与#3193/#3201已取证人工意见，将“真实WASM不等于完整协议资格”追到最终按钮与固定程序阶段。

| 经验/规范 | 当前触发路径 | 最终消费者或外部效果 | 证据与结论 |
| --- | --- | --- | --- |
| RL-03/06：SDK模型成功不替代keeper post-state规则 | 满/超正cap→真实GLV模拟→unsigned plan及真实quote hook/controller | 正输出、付费请求参数、canReview | **已证伪/需修改**：R012，amount/value两个独立协议guard均缺失；GM-as-pay及底层collateral均复现，创建模拟不覆盖keeper校验 |
| RL-03、#3193：能持有与能存入是不同资格 | 原始Market关闭Enabled且读模型disabled→真实模拟→controller | 存入预览和review按钮 | **已证伪/需修改**：R013，enabled对照通过、disabled仍可review；固定程序在创建时拒绝，影响不扩为keeper费用损失 |
| RL-02/06：同名容量/价格字段须对照原生定义 | GLV getMintable估值模式→固定MaxAfterDeposit与零cap规则 | 容量headline及本次动作资格 | **已保护（源码限定）/缺口已分开**：固定Rust定价模式与当前owner一致，未另报cap定价问题；展示已有计算不关闭R012，零sentinel显示仍归R002 |
| RL-01/07、#3201：共享接入须查真实消费者和默认行为 | usePoolsData→EVM/Solana providers→GM/GLV list/detail；容量显式opt-in | EVM/Pools/Earn页面入口、共享渲染 | **已保护（源码及既有定向证据限定）**：真实调用均有provider，未确认新增缺provider崩溃；沿用同tree共享selector/容量测试，不称本轮浏览器或完整EVM QA通过 |
| RL-04/05：多步事实须由实际sender恢复 | prepare首笔成功→后步失败/拒签/storage失败→重载 | 确认资金、恢复及防重复支付 | **未闭合**：用户明确延期，本轮未执行，未用seeded pending/本次quote探针替代 |

**转换与反证矩阵：**

| 来源/转换 | 最终读取方 | 本轮证据与边界 |
| --- | --- | --- |
| GLV成员amount cap=当前余额→再存1GM | simulator→build/validator；真实quote→controller | 两条实际链均未拒绝；正输出与canReview true，R012；未广播 |
| 仅value cap=1 USD20且amount cap关闭→再存1GM | simulator→build/validator | 动态失败R012；同render controller仅amount case实测，不冒充value case也实测 |
| GLV成员amount cap已满→1USDC先mint GM再入GLV | simulator最终GLV quote | 动态失败R012；存后成员余额应受限，本样本未运行controller/unsigned plan |
| enabled→disabled（原始flags与读模型一致） | 真实quote hook/controller | enabled通过、disabled动作断言失败R013；实际同页rerender/既有review再失效待修复闭合 |
| 共享provider、lazy gate、navigation、SQD history | EVM/Solana列表/详情与Price图 | 源码反证未确认新增独立缺陷；不是本轮真实页面/部署验证 |

本轮继续追共享GmList/GlvList/PoolsDetailsHeader的所有调用及provider覆盖，未确认遗漏provider；Earn无额外GmList孤立调用。导航链接仅带market，未确认误切EVM链；RPC/WASM lazy gate保留。SQD历史的分页、USD20/raw LP到USD30 whole LP精度、timestamp和去重规则未确认新缺陷，不按本地源码推定线上processor部署。GLV固定MaxAfterDeposit定价已反证早期候选；相同long/short抵押的既有side展示未证明重复估值。不因用户要求深度而将无证据候选编号。

**实际执行：** 两个临时scratch文件，四次项目Yarn/Vitest定向运行，命令级NODE_OPTIONS=--max-old-space-size=8192；共六个实际执行的不同用例，五个在预期业务断言失败，一个enabled对照通过。分别为GLV amount/value cap两项（9.43秒）、满cap真实quote→controller一项（8.68秒）、disabled/enable对照两项（8.91秒）、collateral满cap一项（8.05秒）。按名称过滤的其余skip不算通过；React18 legacy render/Browserslist提示不算失败根因。没有setup/import失败冒充发现。前轮同tree的20文件218项通过仅复用其原适用范围，不是本轮重新通过，也不能覆盖本轮反例。

临时源码副本保存在本机/tmp/trd116-round4-probes/，日志为/tmp/trd116-round4-{cap,controller,disabled,collateral}-probe.log。问题正文已保留重建输入、独立预期、固定版本和各链验证范围，不依赖/tmp永久存在。收尾精确移除本任务scratch后v3恢复clean，HEAD/tree未变；无永久业务实现/测试改动，无全量、types/lint/build重跑，无浏览器/钱包/广播/部署。文档diff检查通过；agent:docs-check在本次三文件检查125个local links后返回failed，30条诊断均为该工具不支持既有显式HTML锚点（17条missing-heading-anchor、13条unsupported-link-syntax）。逐条补充核对对应目标锚点存在且唯一，全部通过；没有修改检查器或将标准检查器结果称为passed。

收尾#3407/#3337 head均未变；#3407仍Draft、CONFLICTING/DIRTY，正式reviews及inline comments均为空，仅两项Pages SUCCESS。官方release经git ls-remote仍为6d6adcab20f0ab5cd19754ed74c59623ef8bded7，PR baseRefOid另为ad09005b59c15c6ad53b4aedfb195da14fa9a3d4，不混同。沿用同head/release已知冲突，未merge/解决或验证release组合。参考仓远端仅只读核验，gmx-solana HEAD仍d43f8af9a8f8770c6321309cd279d389b377650f；协议判断使用vendor对应固定Rust 7fe4008292ffc09061f3a733ad9b5cd2e6235fa8，不移动checkout/gitlink。实际sender多步恢复、真实页面/钱包和release组合继续独立未闭合。

**当前结论仍为需修改（NEEDS CHANGES），累计十三项待统一处理。** 本轮目标完成指完成现有授权和环境下有证据、去重、可接续的深度审查及沉淀，不等于业务修复、需求验收或合入批准，不承诺人工review零新增。


### 第五轮：终态历史窗口与按动作划分的数据依赖

**对象和更新边界：** 本轮目标为最大程度的可执行只读深度review，级别T3。PR #3407 head仍b55e15ba108161e1a31ca815e5c66ea77a7e0305，开发v3 53a1fab593af8db7b1c59e4eb5c9875186677d42，完整tree同为65de68e0e7d588373d25667cee197e888d2a9fd2。实际已集成#3337祖先仍58669046a411351e06c2c25af3d25a6490408553；最新#3337 head已变为a54b8489ff847b43c615b7eb63c088bc9b241d74，merge-base仍为上述祖先，不能用最新#3337直接相减错误归属116范围。review沿实际祖先增量及必要继承消费者开展，不将#3337自身实现重列为本任务finding。

实时TRD-116正文updatedAt仍2026-12-02T02:40:12.691Z，唯一评论仍拆分说明；七条AC及TRD-269/Earn延期范围未变。协议依据仍固定SDK/Rust 7fe4008292ffc09061f3a733ad9b5cd2e6235fa8、vendor SDK 0.11.0-beta.1及其真实WASM。协议参考checkout保持29d74d994...且clean，官方main只读核对仍d43f8af9a8f8770c6321309cd279d389b377650f；未移动checkout、更新依赖或gitlink，不按远端main推定部署行为。

**需求与消费者覆盖：** AC1/3追踪列表/直达详情、GM/GLV/verified staking、总额与wallet-only支出、共享筛选/后备身份；已有R001/R006保持未闭合。AC2/4沿解码/供给/价格/VI→composition/capacity→quote→确认→unsigned build/validate→prepare→sender→keeper事件→刷新/回执，继续按协议区分SDK、创建及keeper阶段；R002/R007–R013保持，R011扩到withdrawal。AC5重点验证来源失败隔离和终态恢复，新R014/R015。AC6真实SQD GLV历史的精度/时间/缺失及AC7导航/EVM共享接缝已作源码消费者核对，未新增证实缺陷；本轮没有重新做历史端到端、浏览器桌面/移动或EVM运行验收，不能称全AC通过。Shift已由用户纳入并有历史验收，不重复提出缺功能。

**经验应用与反证账本：** 实时复读#3193 Divhead关于缺价丢持仓、请求失败不能显示空/零、错误影响范围、freshness及Sulliven关于状态owner的评论，复核#3201“去掉条件仍绿”的无区分力测试意见，并结合3337失败/独立重构复盘。结论取决于当前失败序列而非引用数量。

| 经验/规范 | 当前触发路径 | 最终消费者或外部效果 | 证据与结论 |
| --- | --- | --- | --- |
| RL-04：未知广播先对账，恢复必须有完整事实 | 确认创建→durable identity→地址历史→可信CPI→清pending/floor | owner操作状态、重载及下次操作 | **已证伪/需修改**：R014有可信终态却因20条窗口读不到；首页对照完成，两次检查无分页仍pending |
| RL-02/03、#3193：错误只阻断实际依赖 | 普通余额RPC失败→全局quoteReady→withdrawal按钮/error | LP退出入口可用性及可见原因 | **已证伪/需修改**：R015成功→失败→恢复，LP100/正quote仍静默禁用；恢复正常 |
| RL-06：正输入、quote存在不保证有效原生输出 | 1atom GM/GLV→WASM→quote→unsigned参数，独立controller | 双零minimum/输出与review资格、执行费 | **已证伪/需修改**：补R011，两个真实build/validator通过，GM controller仍canReview；未实签/广播 |
| RL-02/04：刷新调用不证明每路数据fresh | 执行floor→holdings与支付/估值独立读取→最终资格 | 金额、估值、Max及quote | **部分已保护、整链需修改**：受限复用同tree既有holdings保护；R005/R009仍未修，不因本轮正常对照撤销 |
| RL-04/05：实际sender多步部分成功恢复 | 首笔prepare确认→后续失败/存储失败→重载 | 防重复支付及已确认资金事实 | **未闭合，按用户决定延期**：本轮没有执行；seeded submission仅证明终态历史查询，不替代该组合 |

**转换矩阵与结构判断：**

| 路径/转换 | 实际证据 | 判断边界 |
| --- | --- | --- |
| keeper在首页→相同事件被20条较新失败记录覆盖→重复check | 真实runtime/persistence/reconcile/事件解码，RPC受控 | 前者通过，后者两次未推进；重载仍同窗口为源码结论，非多步sender恢复实测 |
| funded LP/正quote→仅普通余额RPC失败→恢复 | 真实余额读取/SWR/controller，LP及quote受控 | 失败期间error undefined/canReview false；恢复通过；未串联prepare/submit |
| 正1atom GM或GLV取出→两侧均0→unsigned plan | 真实WASM/build/validator | 两例0/min0、支出1atom/200000lamports；未推断keeper一定执行 |
| 已证实双零quote形状→GM withdrawal controller | 真实controller、来源/quote边界受控 | 最终canReview true；非同render真实WASM，未动态覆盖GLV controller |
| class/私有字段/持久化失败策略/共享EVM边界 | owner、依赖方向、error及真实消费者源码核对 | 必要class、字段私有、fail-closed storage不等于品味缺陷；R003/R004明确规范尾项继续保留，不提出无证据重构 |

**验证统计与排除：** 最终临时探针3文件6用例，1个正常对照通过、5个目标业务断言失败：历史窗口1、余额源错误1、双零取出WASM/build2、独立controller1。命令为开发v3下NODE_OPTIONS=--max-old-space-size=8192 yarn vitest run --project isolated，精确选择historyWindow.review.scratch.spec.ts、collateralAvailability.review.scratch.spec.tsx、protocolEdges.review.scratch.spec.ts；日志/tmp/trd116-round5-probes-final.log。失败是缺陷反例证据，不是通过的回归suite。前轮同tree20文件218项通过仅受限复用，没有本轮重跑。早期“零supply首次GLV存入”探索在真实compose阶段报错，未证成可达review链，因此未登记finding、未计入最终6项；最终移除该探索后重跑。没有全量测试、类型/lint/build、浏览器、钱包或链上验收；无需为纯知识改动扩大业务检查。

**最新集成状态：** release从前轮6d6adcab20更新为131547ea9d7db3b6c58b00878216b42c1fe370dd，本轮fetch并用GitHub branch API确认；merge-tree只读核验仍有12个文件内容冲突（包括GmListItem、订单编辑/状态通知、TradeBox及selectors），输出/tmp/trd116-round5-merge-tree.txt。未merge、解决冲突或验证release最终组合，不把这批含3337的集成冲突算为116新增问题。收尾3407仍OPEN Draft、head未变、无正式review/inline评论、两项Pages SUCCESS；API本次mergeable/mergeStateStatus返回UNKNOWN，实际冲突证据以当前merge-tree为准，不写成API仍CONFLICTING。#3337保持OPEN且head未再变。未改PR正文/状态、发外部评论或修改Linear。

**审查现场与文档核验：** 三个临时探针已备份到/tmp/trd116-round5-probes后精确删除，开发v3 status为空、HEAD/tree保持上述版本。仅主知识工作区三个文档有本任务改动。agent:docs-check检查本次三个文件，支持语法的本地链接已覆盖；报告的36项诊断全部来自现有及沿用的显式HTML rNNN锚点（工具不支持HTML），已逐项核对引用目标与唯一id存在，无其他诊断，不能把工具原始failed报告称为全绿。git diff --check通过；外链可达性未验证。未为适配检查器改写原锚点系统或业务测试。

结论仍**需修改（NEEDS CHANGES）**：本轮新增R014/R015，R011同根扩展，累计十五项待统一处理。关闭条件在各条正文，不以数量/CI绿替代修复复审。用户延期项、3337前置、release组合及本轮未做的页面/钱包证据分别保留；本轮目标完成仅指审查及沉淀完成。


### 第六轮：保留价格快照与最终交易资格

**目标、版本与归属：** 按本轮用户要求创建并执行最大实际深度review目标，使用gmx-pr-self-review及interface-review、Solana、architecture、tests规范，级别T3；只读业务，不实施统一修复。#3407 head为b55e15ba108161e1a31ca815e5c66ea77a7e0305，开发v3 head为53a1fab593af8db7b1c59e4eb5c9875186677d42，完整tree相同：65de68e0e7d588373d25667cee197e888d2a9fd2。排除实际已集成#3337祖先58669046a411351e06c2c25af3d25a6490408553，沿其到PR head的112文件增量核查；最新#3337仍a54b8489ff847b43c615b7eb63c088bc9b241d74，不能直接用它相减归属。沿共享基础追必要契约，但finding落在116新增消费者。23条增量commit签名沿用前轮同版本证据，本轮没有重新逐条验签。

实时TRD-116及评论已回读，正文updatedAt仍2026-12-02T02:40:12.691Z，唯一评论仍拆分说明。按七条AC核对：AC1/3的GM/GLV列表/直达详情、wallet与verified staking及wallet-only支付；AC2/4的估值/composition/capacity、真实quote、review、资金预算、prepare/build/validate/send、keeper及刷新；AC5的wallet/network/pending/来源失败与恢复；AC6的SQD GLV历史精度/时间/缺失；AC7的Pools/Earn导航和EVM共享默认行为。TRD-269和Earn既有延期边界不变，Shift已纳入实现，不重提缺Shift。没有将全部AC标为验收通过。

**三次独立审查切面：** 第一遍从需求和现有R001–R015反查真实入口、最终展示和交易动作，区分已知问题、当前新消费者及未证成候选。第二遍独立沿交易与状态转换检查quote→冻结review→prepare→sender guard→终态、数据失败→保留快照→恢复，并按固定Rust核对SDK/创建/keeper责任；R016在此形成反例。第三遍单独检查状态owner、实例/会话生命周期、单向依赖、共享helper、ABI具名化、测试独立预期及EVM默认行为；R003/R004仍为已有尾项，没有将必要class、私有字段或fail-closed持久化误列为品味缺陷。复读3337失败/重构复盘及RL-01～07相关经验，并实时重读#3193 Divhead关于价格缺失、保留快照、错误范围/恢复的意见和#3201“删去目标条件测试仍绿”的意见，要求反例到达最终动作而非仅观察上游error。

**高风险invariant与经验应用账本：**

| invariant / 历史经验 | 本轮追踪到的最终消费者 | 证据与结论 |
| --- | --- | --- |
| RL-02/03：保留显示价格不赋予交易资格；关键来源失败必须阻断对应动作 | token hook error→provider→pool/quote→controller canReview→onConfirm→submit predicate | **已证伪，R016**：真实hook明确request错误，正quote仍保留且三处最终动作判断未撤销；恢复通过 |
| RL-02/04：数量、估值、支付来源各自满足新鲜度，未知不冒充零或可花费 | holdings floor、pool估值、Balance/Max及quoteReady | **需修改，既有R005/R009保留**；本轮pool/价格hook定向suite正常样本通过不消除旧反例，也不把oracle错误再编号为slot问题 |
| RL-03/04：展示总持仓与wallet-only支出、会话/意图及冻结minimum分开 | 总额/withdrawal字段、review identity、sender gate及签名validator | **源码和受限定向证据支持既有保护**；冻结报价本身不是缺陷，不因普通价格tick要求自动改写minimum；R015按动作错误范围仍保留 |
| RL-04/05：终态必须来自可信请求事件，未知广播/部分成功不能当失败重提 | CPI tracker→durable submission→owner pending/floor/链接 | **既有R010/R014及延期证据缺口分开保留**；固定ShiftRemoved仅一个market_token，不能要求并不存在的toMarket字段；本轮未补实际多步sender恢复 |
| RL-01/06、项目品味：协议适配和共享消费者保持原生含义，结构简化保留保护 | GM/GLV容量/组成、ABI decoder、共享表单/EVM默认值 | **未新增独立结构finding**；既有R002/R003/R004/R007/R008/R011–R013未关闭；不能机械改用吞storage错误的工具或引入通用框架 |

**反例的实际范围：** R016使用真实useGmsolTokensData/SWR、useGmsolPoolData、实际Market解码/WASM估值、useGmsolLiquidityQuote/WASM模拟和controller，边界及固定输入见问题正文。健康→进入review→仅价格刷新reject→grace内检查→onConfirm及predicate→来源恢复在同一个用例执行。生产provider/error传播和最终表单按钮由源码核对，未冒称完整页面render；prepare及submit受控，没有触发钱包签名或广播。与R015相比，本条是必需价格源失败却未阻断，R015是非支出来源错误被无条件放大，两者修复必须同时保留。

**实际验证：** 在开发v3执行NODE_OPTIONS=--max-old-space-size=8192 yarn vitest run --project isolated，精确选择oracleAvailability.review.scratch.spec.tsx、GmsolLiquidityController.spec.tsx、useGmsolPoolData.spec.tsx、tokens目录useGmsolTokensData.spec.tsx。最终4文件：3个既有suite通过、1个scratch失败；共13项通过、1项失败，用时9.78秒。该失败用例内三项soft断言在目标业务结果失败（canReview、submit调用及predicate），不是三个失败用例；健康/正输出和来源恢复断言通过。最初harness时序未就绪不作为发现，最终版等待真实quote并核对固定atom输出、有效owner、真实isGlvInfo及pool hook后才记录反例。最终日志/tmp/trd116-round6-final-checks.log，探针备份/tmp/trd116-round6-probes/；重建所需输入/边界/预期已落正文，不依赖临时文件长期保留。前轮20文件218项通过只按原范围复用，不称本轮重跑。

**收尾与未覆盖边界：** 本轮临时探针已精确删除，开发v3 clean、HEAD/tree未变；只有主知识工作区三份文档改动。没有全量、types/lint/build、浏览器/桌面移动、真实钱包、签名/广播或部署。协议判断仍使用固定Rust/SDK 7fe4008292ffc09061f3a733ad9b5cd2e6235fa8和vendor 0.11.0-beta.1；参考checkout不移动，官方main只读核对仍d43f8af9a8f8770c6321309cd279d389b377650f。收尾#3407/#3337 head未变，3407仍OPEN Draft、CONFLICTING/DIRTY、无正式review，inline评论查询为空，仅两个Pages检查SUCCESS。当前release远端仍131547ea9d7db3b6c58b00878216b42c1fe370dd，与第五轮只读merge-tree输入相同，复用其12文件冲突证据；未合并、修冲突或验证release最终组合。未改PR/Linear或发外部消息。

实际sender多步prepare部分成功后的失败/重载恢复仍按用户决定延期，尚未确认缺陷；不能由本轮受控prepare/submit替代。源码候选未取得可达反例则不登记，深度review不以问题数量或无边界继续搜索代替证据。当前累计十六项待统一处理，结论仍**需修改（NEEDS CHANGES）**；本轮目标完成指审查和沉淀完成，不等于业务修复、需求验收或人工review不会再有新意见。

**本轮文档检查：** agent:docs-check精确选择本次三文件，检查133个本地链接，原始结果failed：23条missing-heading-anchor和16条unsupported-link-syntax均指向沿用的显式HTML rNNN锚点。已逐条核对诊断所在行、引用目标和唯一id，全部存在，无其他诊断；工具不支持该语法，不把原报告称为passed。git diff --check通过，外链可达性未验证。未修改检查器或既有锚点结构。


### 第七轮：请求执行与关闭之间的恢复证据

**目标、版本与范围：** 接续用户要求的最大可执行深度只读review，使用gmx-pr-self-review和适用的interface-review、Solana、architecture、tests规范，风险级别T3。#3407仍为b55e15ba108161e1a31ca815e5c66ea77a7e0305，开发v3仍为53a1fab593af8db7b1c59e4eb5c9875186677d42，两者完整tree均为65de68e0e7d588373d25667cee197e888d2a9fd2；按已集成#3337祖先58669046a411351e06c2c25af3d25a6490408553至3407的112文件、23条commit增量排除前置归属。最新#3337仍a54b8489ff847b43c615b7eb63c088bc9b241d74，不能直接用最新head相减。签名沿用同版本历史证据，本轮没有重新逐提交验签；无业务修复或永久测试修改。

实时Linear正文/关系及唯一评论已核对，updatedAt仍2026-12-02T02:40:12.691Z，拆分说明和七条AC未变。AC1/3沿列表/详情、wallet及多staking余额、总额和wallet-only支出；AC2/4沿估值/容量/composition、quote及费用预算、prepare/build/validate/send、keeper、结果和刷新；AC5沿钱包/网络/来源失败、pending、拒签/失败及重载；AC6核SQD GLV历史精度/时间/缺失；AC7核共享Pools/Earn导航与EVM默认。TRD-269历史APY/fee与Earn既有延期不变，Shift已经纳入实现和历史验收，不重报缺Shift。源码核对不等于全AC运行验收。

**审查切面与反证：** 先按需求和R001–R016反查最终消费者，再逐段核对quote/固定WASM/unsigned build/validator、资金预算、prepare/send/runtime/persistence/tracker、slot来源及共享provider/list/detail/form/history。另作结构扫描：状态owner/实例范围、依赖方向、错误和生命周期、ABI常量与固定版本、公共helper复用、测试独立预期及EVM继承边界。既有R003/R004仍为明确规范尾项；必要class、private字段、保守拒绝未知或存储失败不自动构成品味缺陷。其他候选同根则归原条目，无独立可达证据不新增编号。

实时复读#3193的30条inline评论、#3201的18条inline评论，重点应用Divhead缺价丢持仓、来源错误范围、pending owner/回调生命周期及release组合类型，Sulliven的修复取舍，以及#3201真实消费者、setter保留旧意图和无区分力测试意见。接续RL-01～07、3337失败/独立重构复盘和11月24日终态账户关闭经验；没有将历史评论本身当作当前缺陷证据。

| 经验/规范 | 当前触发路径 | 最终消费者或外部效果 | 证据与结论 |
| --- | --- | --- | --- |
| 终态不等于关闭；RL-04 pending恢复必须沿真实协议事实 | execute设置terminal→escrow→独立close→Removed→runtime/floor | 重载后等待说明、到账资格及能否再次操作 | **未闭合，R017**：固定协议允许close skip；当前无Removed两次重建均executionPending，但实际keeper保证及合法链上组合未核实 |
| RL-04未知保护、可信事件及身份不能因便利削弱 | 保存owner/request identity→成功交易可信CPI→终态 | pending清理、完成/取消及刷新 | **受限定向证据已保护**：R017两例补可信Removed后均正确结束并refresh；没有事件时保留pending；R014窗口缺陷仍未修 |
| RL-02每路来源各自满足freshness；显示快照不赋予操作资格 | 执行floor→LP数量/支付余额/估值及oracle error→quote/controller | Balance/Max、估值及review/confirm/predicate | **需修改**：沿用同tree R005/R009/R016反例，现有suite本轮通过不能消除这些业务反例 |
| RL-03/#3193资产身份独立于估值；失败只阻断实际依赖 | GM/GLV账户/价格失败→progressive/fallback→按动作guard | 已知资产、降级展示及LP退出可用性 | **需修改**：R001/R006/R015保持；本轮静态追踪未新增独立根因 |
| RL-05/06真实外部效果与测试期望分开 | header形状、seeded pending→runtime；实际多步sender另一路 | 终态恢复和重复支付保护 | **证据边界明确、组合未闭合**：header未被读取且非程序生成；不能当真实Completed解码、keeper执行或多步prepare验收 |

**转换与验证边界：**

| 转换/读取方 | 本轮实际结果 | 不可扩大的结论 |
| --- | --- | --- |
| 创建confirmed、无Removed→restore/check→新runtime再次restore/check | state1/2各两次executionPending、error undefined、pending true；account读取0、refresh0 | 证明当前Removed依赖，不证明真实keeper永久不恢复或协议状态被实际解码 |
| 上述pending→加入可信Removed→check | completed/cancelled分别正确，pending清除、refresh一次 | 正常事件恢复有效；不能覆盖R014历史分页或关闭前结算恢复 |
| 固定execute/close/token代码→SDK创建时ATA准备 | 协议独立步骤和skip分支已核实，SDK正常准备ATA | 未执行真实close skip；需查创建后ATA变化与部署keeper策略，不能说常规首次取出必然卡住 |
| 来源失败/slot迟到/容量和零输出→最终展示或按钮 | 复用此前同tree有效反例并重读消费者 | 未将本轮未重跑部分称为新动态通过，R001–R016全部保留原状态 |
| 实际sender多步prepare首笔确认→后续失败/存储失败→重载 | 本轮未运行，按用户决定继续延期 | seeded pending与单笔请求终态查询不替代多步组合 |

**实际执行：** 开发v3下命令级NODE_OPTIONS=--max-old-space-size=8192 yarn vitest run --project isolated，精确选择unclosedRequest.review.scratch.spec.ts、trackLiquidityRequest.spec.ts、sendLiquidityTransactions.spec.ts、GmsolLiquidityController.spec.tsx、glvPriceSnapshots.spec.ts。5文件共32项：4个既有suite的30项通过，1个scratch的2项失败，用时10.14秒；每个反例为两次runtime各stage/error两项soft断言失败，共8个soft失败点，不是8个失败用例。可信Removed正向对照均通过。两项失败是探索性恢复期望与当前行为的差异，不宣称已确认线上缺陷；未把Browserslist提示或harness错误当发现。日志/tmp/trd116-round7-lifecycle-probes.log，scratch备份/tmp/trd116-round7-probes/；问题正文保留可重建输入、固定源码和限制，不依赖/tmp长期保存。前轮20文件218项仅按同tree原范围复用，不称本轮重跑或全量通过。

**集成与收尾边界：** 收尾实时确认3407/3337 head未变，3407仍OPEN Draft、CONFLICTING/DIRTY、无正式review；本阶段inline评论为空，只有两个Pages SUCCESS。官方release仍131547ea9d7db3b6c58b00878216b42c1fe370dd，与第五轮merge-tree输入相同，复用12文件冲突证据；没有合并、解冲突或验证release最终组合。固定协议/SDK仍7fe4008292ffc09061f3a733ad9b5cd2e6235fa8/vendor 0.11.0-beta.1，官方main只读核对仍d43f8af9a8f8770c6321309cd279d389b377650f；参考checkout不移动、无依赖/gitlink变化。

本轮scratch已备份后精确删除，开发v3 status为空，HEAD/tree未变。未运行全量、types/lint/build、浏览器/桌面移动、真实钱包、签名/广播、keeper或部署验证；未改PR/Linear、外部评论或业务文件。当前结论仍**需修改（NEEDS CHANGES）**：十六项既有问题待统一处理，新增一项待补证/待决策恢复缺口R017，没有新增独立已证实业务缺陷。人工review仍可能发现新问题；本轮目标完成只表示当前授权及环境下的深度审查、去重、记录和知识收尾完成。

**本轮文档检查：** agent:docs-check精确选择三份更新文档，检查137个本地链接；原始结果failed，43项诊断为26条missing-heading-anchor、17条unsupported-link-syntax，全部来自沿用的显式HTML rNNN锚点。逐条核对诊断行、引用目标及唯一id均存在，无其他诊断；不能把原工具报告称为passed。git diff --check通过，外链可达性未验证；未修改检查器或既有锚点系统。

### 第八轮：自动支付币回退与输入意图

**目标与来源身份：** 接续最大实际深度review目标，应用gmx-pr-self-review及现行interface-review、architecture、Solana、tests规范，T3。#3407 head仍b55e15ba108161e1a31ca815e5c66ea77a7e0305；开发v3 head仍53a1fab593af8db7b1c59e4eb5c9875186677d42，两者tree同为65de68e0e7d588373d25667cee197e888d2a9fd2。继续按实际已集成#3337祖先58669046a411351e06c2c25af3d25a6490408553之后的112文件、23条commit审归属；最新#3337 a54b8489ff847b43c615b7eb63c088bc9b241d74不直接作为相减基线。本轮没有重做历史逐提交验签或重建依赖。

实时TRD-116正文/关系与唯一评论已核对，updatedAt仍2026-12-02T02:40:12.691Z。按七条AC核列表/直达详情与存取、估值/composition/容量、wallet及多staking和wallet-only支出、费用/接收与刷新、钱包/网络/来源失败与恢复、真实SQD历史、共享Pools/Earn与EVM；TRD-269指标拆分及Earn既有延期保持，Shift已实现，不重报旧范围。需求对照指向源码及有区分力反例，不称全AC运行验收。

**三遍审查及反证：** 第一遍从AC与R001–R017清单反查真实消费者，沿pool/GLV账户、余额、价格、slot、quote、prepare/build/validator、sender/runtime/tracker、列表/details/form/history和共享EVM边界核对，避免既有问题改名重报。第二遍作结构/品味扫描：状态owner/实例、单向分层、共享策略、ABI数字与固定版本、private methods、错误/本地化、测试归属及独立预期；R003/R004继续保留，未凭class数量、必要持久化或wrapper外观另报主观问题。第三遍以#3201 setter意见、#3193来源及pending生命周期意见和#3337换币/终态复盘构造状态转换，得到R018真实报价/输入反例，并验证旧review保护与显式切币。取消reason已属R010，不另编号；GLV首次特殊receiver限制、聚合sellable与单成员容量差异、Shift符号分组等候选未证成当前配置的独立可达错误，不以猜测新增finding。

**本轮经验应用账本：**

| 经验/规范 | 当前触发路径 | 最终消费者或外部效果 | 证据与结论 |
| --- | --- | --- | --- |
| RL-04、#3201：初始化fallback与已有输入失效分开，setter保留原意图 | GLV成员isDepositAllowed变化→market/options fallback→firstValue | 新支付币字段、真实quote和新review的prepare参数 | **已证伪/需修改**：R018中1 GM自动成为1 USDC；显式setter清空，自动路径不清空 |
| RL-06：同为数字/字符串不等于单位相同 | 9 decimals GM→6 decimals USDC，以新decimals重新parse旧字符串 | short_pay_amount=1,000,000atom及GLV输出 | **已证伪/需修改**：真实WASM输出由665,642,496变775,094,849atom，不是测试helper自洽或美元换算 |
| RL-04/05：有效意图变化必须撤销旧review，测试核最终动作 | 相同owner/输入、有效market及mint变化→intent重算 | stage、旧确认、prepare/submit | **定向已保护**：旧review回idle且确认不submit；新onReview才收到新quote，不能报告旧review静默签名 |
| RL-02/03、#3193：每路来源按实际依赖影响展示与资格 | 价格/余额/池账户失败及迟到→共享pool与form读取 | 已知资产、可用余额、quote/confirm | **既有问题仍需修改**：R001/R005/R009/R015/R016同tree证据受限复用；本轮既有suite通过不消除反例 |
| RL-04/05：多步部分成功、结算和终态事件是不同事实 | 实际sender恢复、已执行未关闭、Removed历史完整性 | 防重复、等待/到账与下一次操作 | **未闭合并分别登记**：用户延期组合继续不执行；R017待补证/待决策，R014分页缺陷不由本轮输入测试关闭 |

**转换证据：** R018同一用例依次覆盖合法GM输入→review→仅GLV成员资格刷新→旧review废弃/确认不提交→新quote及新review→原资格恢复→显式切USDC清空。成员恢复会把保留的"1"再次解释回GM；显式切币canReview=false，正常对照通过。探针使用真实React输入状态、controller、SWR、固定Market/GLV解码与WASM报价；provider/selector、余额/VI来源、prepare/funding与submit边界受控，生产fallback及表单消费者另作源码核对。未把prepare参数观测写成实际sender或链上支出。

**实际运行及失败分类：** 开发v3使用命令级NODE_OPTIONS=--max-old-space-size=8192 yarn vitest run --project isolated，先精确选择payFallback.review.scratch.spec.tsx与六个既有suite：GmsolLiquidityController.spec.tsx、composeGlvs.wasm.spec.ts、useGmsolPoolData.spec.tsx、trackLiquidityRequest.spec.ts、PoolLiquidityForm.spec.tsx、selectMultichainMarketTokenBalances.spec.ts。六个既有文件41项通过；同次scratch在将collateral-only的缺省market_token_amount误期望为0n处失败，这次harness断言不计入业务发现。修正为缺省按0比较后只重跑scratch，最终1文件1用例失败、9.17秒，恰有金额清空/canReview两项soft业务断言失败；新review真实参数、旧确认不submit、成员恢复和显式切币对照均通过。未重复运行已通过的41项，也未把一例两个soft失败算成两例。日志/tmp/trd116-round8-final-tests.log及/tmp/trd116-round8-final-probe.log，探针备份/tmp/trd116-round8-probes/；正文保留可重建输入/位点/预期，不依赖/tmp长期保存。此前20文件218项仅按同tree原范围复用，不冒称本轮重跑。

**版本收尾及未闭合：** 收尾#3407/#3337 head与需求未变；3407仍OPEN Draft、CONFLICTING/DIRTY，正式review与inline评论均空，仅两个Pages SUCCESS。本轮只读merge-tree以官方release 131547ea9d7db3b6c58b00878216b42c1fe370dd及3407 head预演，仍有12文件冲突，保留/tmp/trd116-round8-merge-tree.txt；未合并、解冲突或验证release最终组合。固定协议/SDK为7fe4008292ffc09061f3a733ad9b5cd2e6235fa8、vendor 0.11.0-beta.1，官方main只读核对仍d43f8af9a8f8770c6321309cd279d389b377650f；参考checkout未移动，无gitlink/依赖改变。

临时probe备份后精确删除，开发v3恢复clean、HEAD/tree未变；仅个人基础三份知识文档更新。没有全量、types/lint/build、浏览器/桌面移动、真实钱包、签名/广播、keeper或部署验证，未改业务、PR/Linear或发外部评论。当前累计十七项待统一处理，另有R017恢复证据缺口，结论仍**需修改（NEEDS CHANGES）**。本轮已推进到当前授权与环境下可执行的具体反例和反证，深度review不保证人工review不会发现新问题；目标完成不代表业务修复、需求验收或可合入。

**本轮文档检查：** agent:docs-check精确选择三份文档，检查140个本地链接；原报告failed，47项诊断为29条missing-heading-anchor、18条unsupported-link-syntax。逐项核对诊断行、目标文件及唯一显式HTML rNNN id，全部存在且无其他诊断，属于检查器沿用的语法支持边界；没有改锚点或检查器，也不将原报告写成passed。git diff --check通过；外链可达性未验证。


### 第九轮：维护性、架构复用与局部精简

2026-12-03。本轮按用户指定重点执行T3只读review目标，使用gmx-pr-self-review及frontend interface-review/architecture/Solana/tests，逐路径核对当前规范、RL-01/04/05、两次#3337失败/重构复盘与历史人工意见。当前#3407仍b55e15ba108161e1a31ca815e5c66ea77a7e0305，实际已继承的#3337祖先58669046a411351e06c2c25af3d25a6490408553是排除基线；开发v3 53a1fab593与PR完整tree仍65de68e0e7d588373d25667cee197e888d2a9fd2、clean。增量112文件/23条commit，本机签名均G。最新#3337 a54b8489ff与release131547ea9d只作为未来集成目标，不把它们的新增缺陷或差异计入116。

**需求与判断：** 实时TRD-116 updatedAt仍2026-12-02T02:40:12.691Z、唯一拆分评论未变；七条AC要求复用GMX列表/详情、当前估值/容量、wallet+staking与spendable分离、存取费用和失败/恢复、GLV真实价格历史、导航及EVM保持。TRD-269历史指标和既有Earn/实际多步prepare延期不扩大。新增R019–R021均为P3维护/简化问题，原R001–R018不重新提出；整PR仍需修改，不能把维护意见升级为三项新业务缺陷。

**本轮最小结构判断与反证：**

- 保留共享Pools列表/详情、PoolsDataContext和Solana适配层：它们真实隔离EVM专属请求，复用展示与状态consumer；“新增provider/单消费者”本身不足以判多余。controller和form的独立边界服务不同交易语义，不能强行把Solana请求塞进EVM allowance/bridge流程。
- 保留共享session/submission gate、通用wallet message validator及传输结果→协议pending/keeper的分工。LiquidityOperations持有卸载后仍须继续的操作；controller负责本地review意图。不能只因stage名字相似就合并生命周期。
- 原issue已提出的`liquidityAddresses.ts`重复PDA/常量别名接续为**同一非阻塞建议**，不编号：真实七种PDA seed（含nonce/market/event authority）及Classic Token、Token-2022 ATA对照现有owner通过。可复用getGmsolPda/直接getSolanaAssociatedTokenAddress及中央program常量；不得改用只支持Classic Token的getGmsolAta。没有实现删除或声称已验证删除后的组合。
- `useGmsolPoolsDetailsState.ts:40–51`为兼容完整PoolsDetailsState持有focusedInput、secondTokenAddress、GLV-manual/pinned、transit、conversionRoute和paySource等额外state。沿当前Solana header/controller/detail/composition读取，没有找到其中transit/route等setter的实际动作；EVM box才是主要consumer。可在后续触及契约时只保留Solana实际可变字段、用明确固定值适配不支持项，避免为接口形状假造功能；**可选精简，不新增阻断项**。不为此立即改全局PoolsDetailsState或移除有效selectedMarket/amount状态。
- 通用Storage吞读写异常，不能代替fail-closed pending/floor存储；必要重复检查（prepare/发送/签名后模拟、外部decoder及wallet message校验）不是冗余。EVM的getPoolTokenMinOutput使用向上舍入而本Solanaquote向下，不能因同名语义机械替换；R011仍按自身输出约束处理。lazy路由/控制器/历史读取服务Solana加载边界，没有新增无证据的动态import问题。

**经验应用账本：**

| 经验/规范 | 当前触发路径 | 最终消费者或外部效果 | 证据与结论 |
| --- | --- | --- | --- |
| RL-01与#3193 Divhead：删除复制策略和无消费者机制 | 成本读取、自建地址包装、EVM-only表单state | prepare预算与adapter调用负担 | **维护需修改/建议接续**：R019公共契约对照通过；PDA/ATA原建议补证不重复；状态收窄仅可选 |
| architecture最小设计/计算与生命周期分开 | 上层输入render→新pools对象→整块memo | detail capacity与WASM生命周期 | **维护需修改**：R020真实WASM重算2次、值/来源不变；仅缩窄依赖，不共享可变simulator |
| RL-04明确副作用owner | prepare确认→runtime refresh及controller refresh | 清pending、输入重置、账户/余额刷新 | **维护需修改**：R021实际两次调用；pending清除/idle/输入对照通过；未替代sender恢复组合 |
| RL-02/04/05新事实须到最终消费者 | 确认floor→持久化/read→共享余额；session/gate→review/submit | spendable、错误、owner隔离及双入口资格 | **局部已保护/既有缺陷仍开放**：本轮相关既有65项通过；R005/R009/R016反例不因绿色suite闭合，Storage降级被反证 |
| RL-07最终组合独立验证 | 最新release/3337→merge-tree及API消费者 | Pools发送/恢复、共享页面与EVM | **未闭合**：release12文件冲突；最新3337组合3文件冲突且传输API变化，未集成或运行最终组合 |

历史原评本轮重读#3193总评5789044554及inline4483646291/6300/6320/6332：已有owner优先、无人调用的slot机制不先建、生产fixture模式删除、复用现有mapper。这里只应用到116新增路径，不重新归因3337或把原评论抄成新finding。

**转换与读取方核对：**

| value/readers | 转换 | 最终显示/状态/未签名结果 | 证据等级 |
| --- | --- | --- | --- |
| capacity→PoolsData→About | 仅输入状态两次更新，账户/价格不变 | sellable值不变、error无，真实WASM执行两次 | **verified**：R020同构provider探针；非完整页面或GLV耗时 |
| preparation→runtime/controller | seeded prepared→一次ack | pending清除、idle、金额清空；refetch/mutate各两次 | **verified**：R021；实际sender多步链仍延期 |
| cost/address primitives→五种quote/plan | fee unknown→5000、各size及token program | unsigned validator通过；公共fee/rent与PDA/ATA对照通过 | **verified（边界对照）**：未修改prepare后跑集成 |
| wallet/staking与session→selector/controller | 来源失败/owner变化/重叠提交 | 本轮相关既有suite通过；此前发现仍按反例保留 | **verified（原suite范围）**：不代表全部AC或链上 |
| latest3337→Pools sender | broadcast/confirmation接口变化 | 新接口要求abortSignal、fetchTradingEnabled，Pools调用需适配 | **reasoned**：源码契约及merge-tree；不另计116 defect |
| 桌面/移动、真实钱包、keeper、已执行未关闭 | 真实交互/恢复 | 本轮未执行；R017及延期证据独立保留 | **not checked** |

**实际执行：** 命令级NODE_OPTIONS=--max-old-space-size=8192，开发v3执行Vitest isolated精确八文件：六个既有suite（controller、poolData、真实GLV WASM、tracker、multichain selector、shared order hook）共65项通过；两份scratch各1项在预期的重复计算/重复刷新断言失败，合计8文件67用例、12.58秒。另单独公共primitive scratch 1文件1项通过、1.31秒。不是全套结果；未写业务修复或永久测试。容量用spy委托真实WASM，ack测试真实runtime但刷新来源受控；primitive对照真实SDK构造与codec，RPC成本来源受控。日志/tmp/trd116-round9-{focused,primitives}.log；三个probe备份/tmp/trd116-round9-probes后精确删除，v3 clean、HEAD/tree未变。正文保留可重建序列，不依赖/tmp长期保存。

**集成与收尾：** 开始/结束3407、3337、release head均未变化。3407 OPEN Draft/CONFLICTING、正式review与inline均空，仅两个Pages SUCCESS。本轮merge-tree复核release组合仍12文件冲突；与最新3337组合冲突在GmListItem、GmsolSyntheticsStateProvider、sendSignedTransaction三文件。最新前置的broadcast新增必需abortSignal，confirmation新增fetchTradingEnabled，networkCosts改用slot-scoped fee cache；未来承接时适配116调用并复验，不能声称当前65项证明新接口组合可用。本轮只读预演，没有merge/解冲突、改依赖/子仓库或业务提交；没有全量、types/lint/build、浏览器/钱包、签名/广播、keeper、部署或外部评论。原23commit签名及增量diff检查通过；知识文档另按链接/diff检查后签名推送个人基础。

**本轮文档检查：** agent:docs-check精确选择三份文档，检查145个本地链接；原报告failed，53项诊断为32条missing-heading-anchor、21条unsupported-link-syntax。逐项核对诊断行、目标文件及唯一显式HTML rNNN id，全部存在；新增6项也是R019–R021的HTML锚点及对应链接，属于既有检查器的语法支持边界。没有修改检查器或历史锚点，也不将原报告写成passed；git diff --check通过，外链可达性未验证。

### 第十轮：计算依赖与既有生命周期复用

2026-12-03。按本轮用户指定的可维护性、简洁和架构复用重点，创建并执行T3深度review目标。业务保持只读，继续积累问题。#3407 head为`b55e15ba108161e1a31ca815e5c66ea77a7e0305`；按实际已集成#3337祖先`58669046a411351e06c2c25af3d25a6490408553`之后的112文件、23commit审归属。开发v3 head为`53a1fab593af8db7b1c59e4eb5c9875186677d42`，完整tree与PR仍同为`65de68e0e7d588373d25667cee197e888d2a9fd2`。开工前两个目录均clean；知识入口读取个人基础最新问题表、RL和失败复盘。

**需求与去重：** 实时TRD-116正文、关系、唯一评论未变，updatedAt仍2026-12-02T02:40:12.691Z。对照七条AC检查共享列表/details/navigation、当前估值/composition/capacity、wallet+staking与spendable分离、quote/unsigned request/fee/rent、网络/钱包/错误/pending/恢复、真实GLV历史及EVM保持；TRD-269、Earn和实际sender多步prepare组合延期保持原边界。先对照R001–R021，未重报已有slot/价格/容量/disabled/fallback/终态问题。新增R022为输入生命周期接缝，R023为测试准入尾项；VI依赖补入R020，明确它和capacity是两个修正位点。

**维护性判断与可执行的删减：**

- R019已有公共fee/rent owner、R021已有runtime刷新owner，仍是改动窄、收益明确的删减，不重新编号。R020可在现有provider/hook内收窄计算依赖；金额仍必须改变真实quote，账户/GLV成员/市场变化仍必须更新身份。临时候选只提供有限对照，不建设新cache或共享可变simulator。
- R022组合已有输入selector与自动刷新blocker；durable交易恢复不替代未提交输入保护。实际Modal可见时已有blocker，已作为反证保留。R023只删具体mock转发it，真实controller状态保护及小额/unknown渲染须保留。
- 可选、未编号：本地unknown→Uint8Array复制及prepare/sender中的相同cast可接已有`lib/solana/bytes.ts`的`copySolanaBytes`，主体实现相同，主要减少重复断言；未替换验证。`QuoteDetails`的零填充输出、无人读取的quote层priceImpact传播可在触及时收窄至各kind真实字段，不要求新泛型框架或删除协议report解码。四份Pools spec复制WASM初始化，可共享纯初始化部分；现有交易测试helper还生成钱包，不能为复用直接引入无关副作用。这些仅为可选整理，不新增阻断。
- 保留controller/form和runtime的职责、共享PoolsData、session token、wallet validator、严格pending/floor存储、准备及签名前后的独立校验/模拟。sender activeOwners与共享gate不能机械合并：gate在session切换时释放，旧sender仍可能未退出；删除局部锁需另证同owner切回的竞争。Storage吞异常、Classic-only ATA和不同舍入minimum继续作为错误复用的反例；少代码不能作为撤销这些保护的依据。

**经验应用账本：**

| 经验/规范 | 当前触发路径 | 最终消费者或外部效果 | 证据与结论 |
| --- | --- | --- | --- |
| architecture最小设计、RL-01计算归属 | amount→input→VI身份memo；accounts/GLV→同一memo | 地址集合、真实WASM quote/params | **维护需修改**：原实现2次重解析；候选零次且quote更新，来源引用变化仍重算；补入R020 |
| RL-04入口生命周期、已有GMX owner优先 | Solana box输入→blocker缺席→自动更新决策 | 未提交金额与reload/offer | **已证伪/需修改**：R022最终false/reload；现有blocker对照true/offer，实际浏览器重载未执行 |
| RL-05及#3193人工意见：测试要能暴露错误 | mock Button/Modal→手填review→mock回调 | 静态点击转发，未到准备/签名资格 | **准入需修改**：R023只删具体it；controller和金额渲染本轮通过，不能扩大删除范围 |
| RL-02/04新事实到最终消费者、部分成功分阶段 | floor/来源失败→holdings/quote/review；sender→pending/keeper | 可花费金额、资格与重复支付保护 | **既有缺陷仍开放/证据受限复用**：同tree保留R001/R005/R009/R015/R016；相邻suite通过不关闭它们，实际多步组合仍延期 |
| RL-01/07必要边界与最终组合 | gate/session、wallet校验/双模拟→sender；release/新前置→集成 | 钱包竞争、安全字节及生产组合 | **局部保护/组合未闭合**：真实wallet validator/send suite通过，未删防线；release仍12文件冲突，不能把head验证写成组合通过 |

历史意见本轮实际重读#3193总评5789044554及#3201 inline4483355226，结合本地两次#3337失败/独立重构复盘，分别作用到复制策略、低价值测试、输入语义、共享owner和必要校验边界；不把#3337已有实现重新归因到116。

**实际验证：** Node22.17.0、Yarn4.12.0；全部运行命令级`NODE_OPTIONS=--max-old-space-size=8192`。vendor与node_modules WASM摘要均匹配配置`e82184caacc60828f024743f88a0a92d97b9d3d55db6839e0d3fab8a9b46c840`，依赖/子仓库未改变。

| 批次 | 精确有效范围 | 结果与限制 |
| --- | --- | --- |
| isolated输入生命周期 | controller、PoolLiquidityForm、autoReload scratch，3文件13例 | 11项既有通过，1项scratch正常blocker对照通过，1项反例在2个soft业务断言失败；真实controller/blocker/决策，source边界受控 |
| isolated报价依赖 | composeGlvs真实WASM、sendLiquidityTransactions、订单validateWalletTransaction及quoteDependencies scratch，4文件39例 | 38项既有通过，1项scratch在VI推导2而非0次处失败；真实quote输出/params及error对照通过，未证明RPC重复或延迟 |
| shared更新决策 | `src/lib/pwa/appUpdateDecision.spec.ts`，1文件9例 | 9项通过；isolated因shared-worker标记收集0例，随后按实际配置只跑此文件，不将零收集称通过 |
| isolated临时候选 | quoteDependenciesCandidate scratch，1文件1例 | 金额更新零次VI推导、quote更新，poolAccounts/glvAccounts引用变化各一次；仅临时副本，不是正式修复或全矩阵 |

第一批命令误含不存在的`src/lib/pwa/__tests__/appUpdateDecision.spec.ts`，实际只执行表中3文件；定位真实路径及shared标记后独立执行9项。四次有效运行分别9.00s、10.29s、0.365s、8.78s，不合称一次全套。共58项既有定向测试通过，另2项scratch对照通过、2项反例失败。React18旧render及Browserslist提示不当作业务发现。日志`/tmp/trd116-round10-{reload,quote,update-decision-shared,quote-candidate}.log`；scratch及候选备份`/tmp/trd116-round10-probes/`后精确移除，永久记录保留可重建序列，不依赖临时目录长期存在。

**转换和未闭合：** idle输入→新build+隐藏五分钟只验证真实blocker/决策，未实际reload；已有blocker挂载/卸载对照通过，可见Modal由源码确认保护。报价1→2→3 USDC验证真实GLV WASM及params；候选只验证金额和账户/GLV来源引用变化，未动态覆盖全部shift目标、成员内容、无输入、错误/slot或完整页面。实际sender多步首笔成功后拒签/失败/存储失败/重载继续延期。其他来源/slot/fallback既有反例按同tree受限复用，不称本轮重跑。

**版本和集成：** 收尾3407/3337 head未变，3337最新仍`a54b8489ff847b43c615b7eb63c088bc9b241d74`，不直接作为相减基线。PR元数据base.sha/baseRefOid为`ad09005b59c15c6ad53b4aedfb195da14fa9a3d4`；分支API与git ls-remote共同确认官方release仍`131547ea9d7db3b6c58b00878216b42c1fe370dd`，不能据PR payload断言本轮release又前进。以实际branch head只读merge-tree仍12文件冲突，日志`/tmp/trd116-round10-merge-tree.txt`；未合并、解冲突或验证最终组合。3407仍OPEN Draft/CONFLICTING，review/inline均0，只有app/home两项Pages SUCCESS。未重新逐提交验签，同一23commit沿用前轮证据；知识提交另显式签名核验。

开发v3最终clean、HEAD/tree未变。未全量、types/lint/build、浏览器/桌面移动、真实钱包、签名/广播、keeper、部署或外部评论；结论仍**需修改（NEEDS CHANGES）**。本轮目标完成只指审查、反证、去重和个人知识收尾，不代表统一修复、完整AC验收或可合入。

**本轮文档检查：** agent:docs-check精确选择三份文档，检查150个本地链接；原报告failed，59项诊断为36条missing-heading-anchor、23条unsupported-link-syntax。逐条按诊断行核对，全部对应已存在且唯一的显式HTML rNNN锚点或指向该锚点的链接，属于沿用的语法支持边界；未改检查器或既有锚点，不将原报告写成passed。23个问题id唯一、下一项R024；其余支持语法的链接无诊断，git diff --check通过，外链可达性未验证。

### 第十一轮：与已有交易层和lib原语逐层对照

2026-12-03。按用户指定，以代码可维护性、简洁优雅、架构合理性及复用已有流程为核心，执行T3只读深度review。前两轮已覆盖成本读取、memo依赖、双刷新、自动重载blocker和mock用例，本轮换了切入方式：把116新增的每一层（交易解码/校验、指令解码、逐交易事实、RPC原语、pending转换、刷新key、错误分类、契约放置、常量）与#3337及lib/solana中同职责的现有实现逐一对照。业务代码只读，问题积累待统一处理。

**对象与版本：** #3407 head `b55e15ba108161e1a31ca815e5c66ea77a7e0305`，OPEN Draft/CONFLICTING，正式review与inline评论均为0，updatedAt 2026-12-02T13:59:35Z。排除基线仍为实际继承的#3337祖先`58669046a411351e06c2c25af3d25a6490408553`（112文件增量）；#3337最新`a54b8489ff847b43c615b7eb63c088bc9b241d74`、release `131547ea9d7db3b6c58b00878216b42c1fe370dd`均与第十轮相同。PR worktree与开发v3 tree同为`65de68e0e7d588373d25667cee197e888d2a9fd2`，开始与结束均clean。本轮未重新查询Linear，沿用第十轮当日核对的需求与评论（updatedAt 2026-12-02T02:40:12.691Z）；本轮只做结构判断，不改变AC结论。

**规范与经验来源：** gmx-pr-self-review、frontend@gmx-kits 0.1.0的architecture（KISS、owner优先、删除测试、不建转发层）、interface-review rubric（Quality行）、code-guidelines（命名、具名常量、Custom Error Checkers）；RL-01至RL-05；#3337独立重构复盘（09060d8纯函数抽取、类型化错误分类）。#3193 Divhead总评及#3201 inline沿用第九、十轮的重读结果，本轮未重新拉取评论。

**新增与去重：** 新增R024–R034共十一项，均为P3，没有新的资金或AC缺陷，也不单独阻断人工review。R003补`lib/solana/mints.ts`的裸偏移（同根），R014补“复用订单历史读取的分页/下界语义”的修正方向（同根）。第九轮未编号的PDA包装建议补两个位点：`fetchPoolAccounts.ts:12–21`的market PDA与`fetchGlvAccounts.ts:18–24`的glv PDA也各自内联推导，接续原建议，不另编号。R019（rent/fee）、R020（memo）、R021（双刷新）的内容未在新条目里重复。

**考虑后不报告（反证与理由）：**

- `PoolHoldingsSlotTracker`与已有`api/GmsolAccountSlotTracker`：前者面向RPC、使用bigint、floor持久化可跨重载；后者面向API、使用number、只在内存、带索引追赶窗口。差异实质，不建议合并，R004（private方法）保持原样。
- `fetchPoolHoldings`自写100条分批：`SolanaRpcTracker.fetchAccounts`不支持`minContextSlot`，也不返回`context.slot`，而slot区间正是该读取的核心，属必要差异。
- `GMSOL_MARKETS.find(...)`在Pools出现多次：#3337订单链路同样如此，是全仓惯例，不归因116。
- 历史价格hook内动态import：第九轮已作为Solana加载边界接受，不重提。
- `error instanceof Error ? … : new Error(String(…))`在Pools内联7份：仓库没有公开helper（`useSWRWithFreshness`内为私有），只作可选整理；`useGmsolPoolData.ts`同文件已有`asError`，至少应在本文件内统一使用。
- `stakingAccounts.ts`以具名布局常量和discriminator解码，结构清楚，可作为R003修复的参照写法。
- controller与form的分离、LiquidityOperations runtime、共享session gate、严格pending/floor存储，以及签名前后的独立模拟：沿用第九、十轮判断，作为必要边界保留。

**经验应用账本：**

| 经验/规范 | 当前触发路径 | 最终消费者或外部效果 | 证据与结论 |
| --- | --- | --- | --- |
| RL-01、architecture“已有owner优先、不建转发层”，#3193复制mapper意见 | liquidity交易解码、钱包校验、store指令解码、reader别名、预算常量 | 签名前字节校验、优先费上限、keeper费 | **需修改**：R024真实SDK三类交易12项差分一致（解码输出、两种变异拒绝、钱包validator），可直接替换；R025、R033为源码确认 |
| architecture“单一事实来源/重复策略” | validator→prepare→sender逐交易事实；主网/超时/签名状态/空ATA | transactionCosts、pending kind与ownWrap；RPC读取行为 | **维护需修改**：R026三处推导、R027三份主网策略，均为源码确认，未做改动后差分 |
| RL-04 状态转换与副作用单一owner | sender与runtime的失败降级、prepare累加 | durable pending、已包裹SOL恢复提示 | **维护需修改**：R028形状分歧经源码确认；残留字段当前无读取方，不升级为缺陷 |
| RL-05、code-guidelines Custom Error Checkers | 钱包签名超时→错误映射→form error | 用户可见原因 | **已证伪**：R030探针得到通用文案，订单侧对同一错误给出专门反馈 |
| RL-02/04 新事实须到最终消费者（刷新） | 确认→controller refresh→SWR key匹配；holdings fetcher与refetch | 钱包余额与LP持仓刷新 | **部分保护/需修改**：`solanaBalances`前缀能匹配真实key，`gmsolTokensData`为死条件；两处holdings闭包当前一致但重复（R029），未动态执行 |

**实际执行：** 在开发v3以命令级`NODE_OPTIONS=--max-old-space-size=8192`、Node 22.17.0，用Vitest isolated运行一个临时文件`round11Reuse.probe.spec.ts`（真实固定WASM，不mock RPC）。第一次因探针自身import路径错误失败，结果作废。第二次：解码器用例在“尾随字节必须被拒绝”的预设断言处失败（见下文范围外观察），钱包超时用例按预期在soft断言处失败（R030反例）。第三次只跑解码器用例，改为记录后通过：deposit/withdrawal/shift×（trailingByte、otherBlockhash、allowedLookupTable、walletValidator）共12项，两侧结论全部一致。报告`/tmp/trd116-round11-decoder-report.json`，日志`/tmp/trd116-round11-probe.log`，探针备份在`/tmp/trd116-round11-probes/`后已从v3精确删除；v3最终clean，HEAD `53a1fab593`与tree不变。未运行既有suite、全量、types/lint/build、浏览器、钱包、签名/广播或keeper，也没有修改业务代码。

**范围外观察（不计入116，不编号）：** 在交易字节末尾追加1字节，`decodeLiquidityTransaction`与#3337的`decodeGmsolTransaction`都接受。kit的transaction decoder会把剩余字节并入`messageBytes`，re-encode后与输入相同，canonical比较因此通过；compiled message decoder也不检查尾部。116的解码器只是复制了这一边界。生产plan来自自家SDK构建，不会出现这种字节；钱包validator的`isCanonicalMessage`能否拦截此变异未验证。是否需要处理归#3337解码器owner判断，本轮未对外发送。

**未闭合：** R024–R034的简化均未实施，删减后的组合也未验证。R026、R027的改动前后差分、R030的多钱包拒签文案、实际sender多步部分成功恢复（用户延期）均未执行。release组合冲突状态沿用第十轮（12文件），本轮未重跑merge-tree。结论仍为**需修改（NEEDS CHANGES）**。本轮完成只指审查、反证、去重和个人知识记录。

**本轮文档检查：** `agent:docs-check`显式选择三份文档，原报告failed，共81项诊断：47条missing-heading-anchor、34条unsupported-link-syntax。比第十轮多22项，正好对应R024–R034新增的11个显式HTML锚点及11条指向它们的链接。脚本逐条按诊断行核对，81项全部落在`rNNN`锚点或其链接上，没有无法解释的诊断。指向第十一轮标题的三处链接无诊断。34个问题id唯一，下一项R035。未修改检查器或既有锚点，不把原报告写成passed；`git diff --check`通过，外链可达性未验证。

### 第十二轮：修复后按真实支付来源和协议动作反证

2026-12-03。按用户指定创建深度review目标，执行gmx-pr-self-review及现行frontend@gmx-kits interface-review、architecture、Solana、tests规范，风险级别T3。围绕需求、既有修复的相邻消费者与人工review最可能追问的事实进行五遍核查：资金/单位、完整交易及部分成功、正反资格、数据含义/身份新鲜度、共享展示。**结论：需修改。重开R013、R015；无新增独立根因，下一项仍R035。** 本轮只读业务代码，未自动修复。

**真实版本和排除边界：** 实际运行目录为`/Users/kenny/.codex/worktrees/trd-116-draft/gmx-interface`，PR head `3c6870f8c8d044510b987b943bbff44b05035064`，完整tree `33957a67aceca21c591dd37fd2e0d0a14023e809`，与原开发v3 head `b898548e5d3dbc5eeb206893c71b0df25cf7d926`的tree相同。排除实际继承的#3337祖先 `58669046a411351e06c2c25af3d25a6490408553`，116增量为126文件、13,148新增/429删除；不以最新#3337整支相减。收尾git ls-remote确认3407 head未变，#3337最新仍`a54b8489ff847b43c615b7eb63c088bc9b241d74`、release仍`131547ea9d7db3b6c58b00878216b42c1fe370dd`。27条增量commit本机签名逐条为G。本轮未更新子仓库、依赖或SDK，vendor/node_modules WASM实测SHA256均为`e82184caacc60828f024743f88a0a92d97b9d3d55db6839e0d3fab8a9b46c840`；协议结论均查固定`7fe4008292ffc09061f3a733ad9b5cd2e6235fa8`，没有拿本地另一版本代替。

**对照需求的review map：** 实时读取TRD-116正文、关系与评论；updatedAt仍为2026-12-02T02:40:12.691Z，七条AC和唯一拆分评论未变。以下是实际代码/证据覆盖，不是AC验收声明。

| 需求 | 本轮核对的最终消费者 | 证据与边界 |
| --- | --- | --- |
| AC1 Pools/GM/GLV入口、存取、桌面移动 | Pools/PoolsDetails、GM/GLV列表与Solana box/controller/form、direct details与Shift | 源码及form/controller suite；R013/R015仍需修改；未执行真实桌面/移动浏览器 |
| AC2 估值/TVL/supply/composition/capacity/rebalance | RPC Market/Mint/GLV→composeMarketTokens/composeGlvs→列表与composition | 真实固定WASM、composition和pool hook suite通过；API值与RPC快照并非同一slot，未据正常异步更新推断新缺陷 |
| AC3 wallet+staking、多持仓、不重计、spendable分离 | fetchPoolHoldings/stakingAccounts→progressive/valued tokens→共享totals与pay field | staking/slot/pool hook suite及现有源码保护；非ATA任意账户扫描不在承诺范围，不重报缺失 |
| AC4 preview/fee/SOL/rent/received/final/refresh | input→quote→build/validate→prepare→sender→runtime→终态/刷新 | WASM费用/余额保护与sender suite通过；disabled Shift原始资格反例失败；真实钱包/广播/keeper未执行 |
| AC5 网络/钱包/pending/reject/fail | session/gate、floor/accountSnapshot→每路balances/holdings/quote→canReview/onConfirm | 追踪源身份、slot、晚结果、错误/恢复及最终按钮；R015为实际支付来源反例，R017仍未闭合 |
| AC6 真实GLV价格历史 | SQD pagination/精度/timestamp→history hook→SolanaPoolGraphs | 历史suite通过、源码追到最终图表；未做本轮线上SQD或浏览器验收 |
| AC7 Pools/Earn导航、EVM保持 | 公共selector/list/detail/header及Solana条件分支 | 共享diff与既有EVM默认策略源码核对；Earn相关本cycle已明确延期，历史APY/GM history/earnings归TRD-269，不误报本PR缺失 |

**历史经验确实改变了判断：** 实际重读#3193 Divhead总评[5789044554](https://github.com/gmx-io/gmx-interface/pull/3193#pullrequestreview-5789044554)和#3201输入语义inline[4483355226](https://github.com/gmx-io/gmx-interface/pull/3201#discussion_r4483355226)，结合两次#3337失败复盘/独立重构取舍、RL-01至RL-05及既有资金单位保护。没有把“已读”作为通过证据：source error作用域促使对GM-as-pay重新反证，真实SDK不覆盖全部资格促使逐个查固定协议动作；owner优先与删减意见用于确认P3复用修复而非强拆controller。

| 经验/规范 | 当前触发路径 | 最终消费者或外部效果 | 证据与结论 |
| --- | --- | --- | --- |
| RL-02/03，来源错误只影响真实消费者 | GM→GLV、独立GM余额→普通collateral余额error→quoteReady/error | 有100GM仍不能review或进入prepare | **已证伪/需修改：R015**；失败/恢复/超额输入对照执行，不能只按Deposit分类来源依赖 |
| RL-03/05，模型成功不证明协议资格 | API两池enabled、RPC源或目标disabled→真实Shift模型→unsigned build/validate | 正输出/有效未签名计划，协议create会拒绝 | **已证伪/需修改：R013**；两种原始账户反例和恢复执行；controller独立边界对照通过，非全链同render |
| RL-02/04，确认事实沿身份/floor到每路读取 | 确认/keeper slot→持久floor→snapshot/holdings/payment/VI→pool/quote→button | 避免旧数量、旧供给/价格和支付余额恢复资格 | **局部已保护**；pool hook、slot tracker、wallet balances相关正式suite本轮通过；不冒充本轮重跑全部历史反例 |
| RL-04/05，多步部分成功与恢复不能只测helper | actual sender首prepare确认→后续失败/存储失败→durable pending/runtime恢复 | 保留已发生事实、不重复wrap/支付、显示可核查终态 | **受控层已保护/真实执行未闭合**；sender正式suite本轮通过，复用同tree P3实际sender组合证据；R017执行/close责任仍待决策 |
| RL-01/07，复用owner与最终组合保护 | 交易解码/钱包校验/RPC/lib owner、保留必要gate/严格存储/两次模拟→release合入 | 维护单一策略来源与钱包安全；EVM/生产组合 | **局部已保护/集成未闭合**；源码及WASM/sender相关回归，27签名G；最新release仍12文件冲突，不能称最终组合通过 |

**状态链和转换：** 沿`外部确认事实→owner/RPC scoped floor→每路snapshot/read→迟到/错误撤销资格→最终hook/controller字段/按钮`核对账户估值、wallet/staking、支付币、VI与价格来源；已有旧slot/晚结果拒绝保护以相关suite及同tree既有反例受限复用。新增实际执行GM-as-pay健康→无关源失败→超额输入仍拒绝→来源恢复可review/prepare，以及Shift enabled→分别源/目标disabled→恢复、quote error使controller不可review。sender的拒签/过期/preflight/存储失败、签名后确认/重复提交已有正式用例本轮执行；实际部分prepare确认后的恢复证据沿用同tree P3记录，不包装成新跑浏览器或keeper。

**考虑后不新增finding：**

- 新鲜RPC池账户与API composition值有异步更新差异，当前只证明来源不同，尚未证明超出既有freshness契约或存在可复现新错误；不以缺少统一slot猜测业务bug。
- 同wallet session内路由卸载/重挂载继续已提交sender属于既有恢复契约；不能机械加入unmount取消。shared gate与sender active-owner锁保护不同生命周期，不应因外观相似删除。
- strict pending/floor localStorage必须暴露失败；通用Storage吞异常不适用。双模拟、钱包签名字节复核、空LUT/独立指令白名单仍是必要边界。
- GLV首次存入locked receiver未证明当前可达：固定fixture已有非零supply，不能把潜在新配置当本PR当前缺陷。rebalance=0显示和尾随字节解码观察已有范围/证据限制，不重复列入116。
- R032/R034的有据跳过保留；不以本轮发现新边界作为广泛抽hooks/helpers的理由。无新增可靠维护问题，不为数量重复提出已修复或低收益偏好。

**本轮实际验证（Node22.17.0、Yarn4.12.0，均命令级8GiB）：**

| 批次 | 精确范围 | 结果 |
| --- | --- | --- |
| 正式定向回归，isolated | controller、composeGlvs真实WASM、useGmsolPoolData、slot tracker、sender、request tracker、staking、GLV history、composition、amount mapping、wallet balances、Solana box、form，共13文件 | **75项通过**，12.28s；不含新scratch反例，不是全量，也不替代现有27文件381项历史记录 |
| controller scratch | 原10项controller用例副本，另GM-as-pay失败/恢复/超额输入1项、Shift quote error消费对照1项 | **11通过、1失败**，8.81s；唯一失败用例在error/canReview两项soft业务断言失败，其余恢复/prepare/超额输入断言执行通过；重复的10项不作为新增覆盖计数 |
| Shift真实WASM scratch，仅test name选择 | 源disabled、目标disabled两种；含正常/恢复及真实SDK build/validate/tokenSpends | **2项目标反例失败**，1.04s；仅在应拒绝disabled的业务断言失败，其余断言通过；原suite副本14项skipped不算通过 |

日志在本机`/tmp/trd116-round12-{regression,controller,shift}.log`；两份scratch备份到`/tmp/trd116-round12-probes/`后从PR目录精确删除。上文保留来源、输入、变化和独立预期，可据现有正式harness重建，不依赖临时目录永久存在。无全量、重新types/lint/build、真实浏览器/钱包、链上签名/广播、keeper或部署；旧同tree的types/lint/Lingui/build结果只作为既有证据复用。React18旧render/Browserslist提示不算业务问题。

**PR与集成边界：** 收尾3407仍OPEN Draft/CONFLICTING，正式review/inline均0，无人工issue评论（只有两条Pages机器人评论），只有app/home两项Pages SUCCESS，不能当成全CI或功能验收。PR元数据baseRefOid仍`ad09005b59c15c6ad53b4aedfb195da14fa9a3d4`；实际branch head由ls-remote确认，不能用旧payload断言release版本。只读merge-tree `release 131547ea9d`与当前head仍12个内容冲突：GmListItem、OrderEditor、AddTPSLModal、PositionSeller、OrderStatusNotification、DynamicLines、AdvancedDisplayRows、useTradeButtonState、orderEditorSelectors、useOrderEditorState源码/测试、useCloseSizeInput。未合并、解冲突或改变PR状态；最终组合未验证。R017已有协议证据而缺keeper保证/恢复责任决策，保持待补证，不能改成已证实永久卡单或直接清pending。

**收敛与边界：** 本轮目标完成指尽当前授权完成需求对照、反证、去重及知识交付。两处同根遗漏均记录在原编号，业务修复需后续明确指令；未对GitHub/Linear发送评论。审查不承诺后续人工review零新增问题，需求验收和合入仍受上述独立缺口约束。

**本轮文档检查：** `agent:docs-check`仅选择本轮三份文档，检查201条本地链接，原报告failed：86条missing-heading-anchor、36条unsupported-link-syntax。逐条按诊断行核对，122条全部对应已存在且唯一的显式HTML锚点或其链接（含既有P2/P3锚点），无未解释诊断；指向第十二轮标题的新增链接无诊断。34个R编号唯一、下一项R035。保留检查器原结果与既有锚点，不称脚本passed；`git diff --check`通过，外链可达性未验证。两个业务checkout最终clean、HEAD/tree未变，个人基础只提交本轮三份知识文档。

### 第十三轮：跨功能设置、动作资格前置、状态作用域与交付表达

2026-12-03。按用户要求以gmx-pr-self-review对照TRD-116需求做最大深度只读review，排除#3337部分；在第十二轮已覆盖的资金/资格/新鲜度之外，侧重人工reviewer常见追问：共享设置与EVM策略、flag开关、跨池/跨页面状态作用域、EVM交互一致性、RPC负载、规范归属、测试准入和PR表达。**结论：需修改。新增R035–R044（R035为P2，R039/R044为P2风险待补证/待决策，其余P3）；R013、R015仍为重开状态，未修复，下一项R045。** 只读业务代码，未自动修复，未对GitHub/Linear发言。

**版本：** 运行目录 `/Users/kenny/.codex/worktrees/trd-116-draft/gmx-interface`；收尾 `git ls-remote` 确认 `refs/pull/3407/head` 仍为 `3c6870f8c8d044510b987b943bbff44b05035064`，tree `33957a67aceca21c591dd37fd2e0d0a14023e809`，release仍 `131547ea9d7db3b6c58b00878216b42c1fe370dd`；增量边界沿用第十二轮（排除祖先 `58669046a4`）。

| 经验/规范 | 当前触发路径 | 最终消费者 | 结论 |
| --- | --- | --- | --- |
| 共享状态不跨功能写入；EVM同类策略优先复用 | Pools滑点下拉→`setSavedAllowedSlippage`→Arbitrum key | TradeBox交易滑点 | **R035** |
| Solana规范：发送端复核solanaTrading且PR说明flag行为；订单readiness先例 | flag off→Pools review/prepare→sender `requireLiquidity` | 用户看到的错误文案 | 发送保护有效；前置与文案 **R036**；PR缺说明并入R043 |
| 终态/错误按intent限定（P2修复的`isUnrelatedTerminal`） | 拒签无pending→owner级failed→换池 | 表单错误 | **R037** |
| 共享header需同时复用EVM回退 | Provider跨`/pools`与details保留operation | GLV页面表单 | **R038** |
| 新RPC方法需验证代理许可/成本 | 5s轮询→两次getProgramAccounts | 生产RPC | **R039** 待补证 |
| Solana规范：program id/token归config/gmsol | domain常量与WSOL字面量 | 维护来源 | **R040** |
| 删减无消费者代码 | submissionGate导出 | 无 | **R041** |
| 测试准入：不保留mock-asserting-mock/接线检查 | 两份单用例多mock spec | CI | **R042**（与R023区分） |
| PR表达规范、Solana PR清单 | #3407正文 | reviewer | **R043** |
| EVM产品一致性 | quote `priceImpactUsd20`→无消费者 | 用户确认门槛 | **R044** 待决策 |

**考虑后排除：** EvmPoolsDataProvider不设error，不构成新的错误路径；EVM列表原本即经GmList调用`useUserEarnings`；`convertPoolsTimeRangeToPeriod`按天稳定，SWR key不抖动；EVM MarketGraphs当前价同用`minPrice`；EVM TVL同用`poolValueMax`并排除disabled市场；markets/utils保留EVM默认`midPrice`；`lib/solana`无对domain的反向依赖；form“preparing”文案仅在busy时使用，不会残留；staking PDA/vault owner/principal身份校验正确。ASSOCIATED/COMPUTE别名已在第九轮记录，不重复。命名类可选项（共享文件中的`depositCapacityPrice`、`samePositions`，5个位置参数的`field()`）只作nit，不编号。

**本轮实际验证（Node22.17.0、Yarn4.12.0，命令级8GiB，vitest isolated）：**

| 批次 | 范围 | 结果 |
| --- | --- | --- |
| runtime scratch | 真实`LiquidityOperations`+sender拒签；`requireLiquidity(false)`错误映射 | 拒签后failed错误持续保留（通过）；kill switch映射为通用文案（soft断言失败，证实R036） |
| controller scratch（复制正式harness） | A池拒签→切B池；GLV+Shift且真实无输入时quote为undefined | 切池后error仍在（soft失败，证实R037）；GLV+Shift呈错误且不可review（通过，作为R038消费者证据） |
| state hook scratch | 真实`useGmsolPoolsDetailsState`+memory history，GM Shift→/pools→GLV | 前置通过、operation仍Shift（soft失败，证实R038） |

首次运行中有两处harness错误（截取副本漏掉`afterEach`闭合、本版本无`renderHook`）以及mock quote恒返回导致的假`canReview=true`，均修正harness后重跑，不计为业务发现。日志 `/tmp/trd116-round13-{scratch1,poolscope,sticky,sticky2}.log`；三份scratch备份至 `/tmp/trd116-round13-probes/` 后从PR目录精确删除，checkout clean、HEAD/tree未变。R035、R039–R044为源码/配置/PR正文证据，未运行时复现；R044未量化真实价格影响。无全量测试、types/lint/build、浏览器、钱包、签名/广播或RPC负载实测。

**边界：** 不承诺人工review零新增；R017、release 12文件冲突与最终组合仍按第十二轮边界。R035（产品是否保留滑点UI）、R044（展示/确认策略）、R039（生产RPC）需要用户/产品或环境证据，修复需后续明确指令。


<a id="round14-20261203"></a>

### 第十四轮：修复后反证API身份接缝与全链消费者（2026-12-03）

**结论：需修改。** 用户要求创建并执行最大可行深度review目标；本轮按T3完成只读业务审查、反证、去重及知识收尾，未修业务。重开R001一项P2；没有新的独立编号，下一项R045。R017/R039/R044保持原补证／决策状态；R032/R034仍为已评估跳过的可选建议，不以“更多发现”为由重报。

**对象与归因：** 真实delivery目录head `a09acffd0d344d72fc466c88e066e6a3c365cfc0`，完整tree `20bc05d53f3401462602b878b3016a76d47ec300`；排除实际继承#3337祖先 `58669046a411351e06c2c25af3d25a6490408553`，不拿最新#3337 `a54b8489ff847b43c615b7eb63c088bc9b241d74`直接相减。固定SDK/WASM为0.11.0-beta.1、协议来源`7fe4008292ff`；官方协议main已前进至`d43f8af9a8`，本轮不移动参考checkout／gitlink，也不把最新main当运行版本。收尾实时GitHub仍同head、OPEN Draft、CONFLICTING、无review/inline，只有两条Pages bot评论及两个Pages SUCCESS；28个116增量commit本地签名验证均G。release实时`131547ea9d7db3b6c58b00878216b42c1fe370dd`，本轮merge-tree再次确认12文件内容冲突，没有解冲突或运行最终组合。

**需求及范围：** 实时读取TRD-116正文、关系和唯一拆分评论，updatedAt仍`2026-12-02T02:40:12.691Z`。对照七条AC，TRD-269历史APY/performance/GM history/earnings及既有Earn cycle验收延期不擅自扩回116；Shift已有实现与用户授权，不重提缺Shift。已知非ATA钱包代币不在AC承诺范围。#3337原始API缺项策略和最新传输变化仅作依赖边界；本轮R001针对116持仓消费者。

| AC | 本轮追踪到的最终消费者与结论 |
| --- | --- |
| 1 supported GM/GLV列表、详情及存取 | SolanaPools路由／lazy Providers→共享列表与详情→实际controller；R001影响列表资产可发现性。深链地址识别不依赖估值；没有冒称页面验收 |
| 2 当前估值／composition／capacity／rebalance | Market/Mint/GLV/VI→固定WASM→compose／capacity→共享图表；零cap、实际vault份额、maxPrice及post-state guard保留，定向WASM/composition回归通过 |
| 3 wallet+verified staking、total与spendable | ATAs+多position PDA/controller/vault/principal验证→progressive／selector／fallback／LP输入；R001新增反例失败，余额不把staking作为支出保护保留 |
| 4 preview／fee／SOL rent／结果刷新 | quote→冻结review→prepare预算→validator→sender两次模拟／签名消息→durable submission→keeper事件／floor→最终hook与form；原子输出、费用owner、双签名回执等回归通过，R017仍未闭合 |
| 5 钱包／网络／pending／拒签／失败 | activeSession+submissionGate→controller predicate→sender／runtime／storage；现有owner切换、迟到slot、刷新失败和恢复覆盖通过；API身份转换暴露R001，多步controller接缝的探索未形成可靠当前缺陷 |
| 6 真实SQD GLV价格历史 | SQD GraphQL字段→分页／事件时间／USD20原子LP换算→SWR mint/range key→SolanaPoolGraphs→共享GraphChart；正式历史3项通过，本轮无线上SQD或浏览器验收 |
| 7 Pools/Earn入口与EVM保持 | header／SideNav／routes、共享provider/selector/form/图表改动→EVM默认策略；定向selector/capacity/filter回归通过，Earn延期及release组合缺口保持 |

**审查切面与实际经验应用：** 从AC/旧R001–R044反查真实消费者；再依次核对除法与量化、交易完整性、双向guard、值语义、多处显示。沿每条异步来源检查事实产生、身份/floor保存、请求参数、结果接受、hook/selector/button与用户可见值；另作结构扫描，检查owner/实例范围、单向依赖、公共helper、ABI固定版本、错误、本地化、测试准入及lazy边界。重读#3201 setter意见[4483355226](https://github.com/gmx-io/gmx-interface/pull/3201#discussion_r4483355226)、#3193 Divhead总评[5789044554](https://github.com/gmx-io/gmx-interface/pull/3193#pullrequestreview-5789044554)，结合#3337两次失败/重构复盘及RL-01～07：它们使本轮继续从身份全集与最终DOM反证已关闭R001，而非仅看known Set；也使受控拆分sender、测试setup失败和可选代码风格没有被算成新缺陷。

| 经验／规范 | 当前触发链 | 最终消费者／外部效果 | 证据与结论 |
| --- | --- | --- | --- |
| RL-02／#3193：身份独立于可估值集合 | partial values／raw过期→addresses／balanceTokens→progressive→provider filter | 已知GM及后备DOM；完整total资格 | **已证伪／需修改**：R001两例四个目标断言失败；total后果只作源码推理 |
| RL-02/04：确认事实与普通poll水位分离 | keeper／confirm slot→durable floor→余额/账户/VI读前读后→最终hook／review | 不展示/使用低slot旧余额与估值、owner/RPC隔离 | **已保护（定向受控范围）**：正式slot/accountSnapshot/wallet/pool/controller回归通过，未扩为真实RPC/页面验收 |
| RL-06：单位、计算顺序与协议原生有效输出 | USD30↔USD20、LP9、WASM quote→minimum／cap→unsigned validator | 正输入不会以零输出获资格；composition/capacity同义 | **已保护（固定版本样本范围）**：pricing/glv/composition/amount正式回归；R044展示策略仍独立待决策 |
| RL-01/04/05：部分成功、签名和恢复不能由接线测试代替 | SDK bytes→validator→双模拟／签名消息→durable pending→新runtime | 已确认wrap不重计、ack前不能重复请求；真实钱包消息不被任意接受 | **已保护／边界保留**：正式sender含真实签名受控多步故障组合通过；controller真实继续predicate与自然多tx可达性未被本轮证实，不合并为端到端通过；R017仍未闭合 |
| RL-07：最终组合独立验证，风格建议须有消费者收益 | 116共享修改→最新release／3337→最终运行 | EVM/Pools组合兼容、可审查维护 | **未闭合**：release12文件冲突、未集成最新3337；现有复用及R032/R034取舍保留，不因class/helper数量增报nit |

**实际执行（目标checkout，Node22.17.0／Yarn4.12.0／Vitest isolated，命令级8GiB）：** 正式定向22文件153项全部通过，约17秒。范围为pool hook/controller/slot/sender/tracker/staking/amount/GLV及GM真实WASM/composition/history、wallet balances、原始market coverage、shared accountSnapshot/RPC、订单消费者、multichain selector、EVM deposit capacity、form/Box及列表filter。不是全仓测试；没有改业务，因此没有重复运行相同tree此前已通过的types/lint/build。

新增API身份scratch最终2例均失败，四个目标soft断言分别为progressive身份undefined和实际后备DOM无mint；健康池、known仍保存、上游真实merge/coverage及恢复对照通过。最终用React18 createRoot重验，避免以legacy调度解释结果；没有把mock transport扩大为线上故障，也没有动态重跑上游grace计时器。日志`/tmp/trd116-round14-api-final.log`；正式集合`/tmp/trd116-round14-formal.log`。

**反证后未计为新缺陷的候选：** 多步prepare确认会抬floor、旧quote暂失资格，而controller继续predicate依赖ready，源码上值得关注；人工拆分真实SDK计划后，legacy render可中断，createRoot下会随act/网络await调度变化，本轮最终受控运行单笔和拆分均通过（`/tmp/trd116-round14-self-floor10.log`）。按63个配置GM、两GLV相关builder形状扫描378组，均一笔、wire796～1094字节、未报错；含不合法GLV成员组合，仅证明序列化尺寸，不证明378条可执行产品路径，也未穷尽全部金额/钱包指令变体，未扫描Shift。因此既不能报告“当前必定自中断”，也不能证明所有多步真实交互通过。早期harness预算长度、owner复用floor及act等待错误不计业务发现；缺可靠可达反例不新增R045，保留组合验证边界。

**仍需独立处理的事项：** R001应修复并以新增关闭条件复审；R017要keeper执行后关闭保证/owner-close责任证据与决定；R039要实际生产RPC方法许可/成本及必要频率证据；R044要产品确认USD/priceImpact与高影响确认策略。前轮终端RPC403不证明浏览器方法被禁。release冲突及最终组合、真实页面/钱包/广播/keeper均未验收，Pages成功不能补足。两份scratch备份至本机`/tmp/trd116-round14-probes/`后精确移除，目标HEAD/tree及clean现场复核；个人基础只更新本轮审查知识，无Linear/GitHub评论或业务推送。


**文档检查边界：** `agent:docs-check`本轮三文件检查未通过：只报告`missing-heading-anchor`与`unsupported-link-syntax`，该检查器不支持本清单既有的HTML显式锚点。用提交前HEAD内容在临时快照运行同一检查器，基线同样失败（161项诊断），不能将本轮结果写为自动链接检查通过。人工核对本轮引用的R001、round14及三张评估表HTML ID各唯一且存在，相关文件存在；`git diff --check`通过。不为review文档改动顺带修改检查器或整份历史锚点体系。


<a id="r001-repair-20261203"></a>

## R001 API 身份接缝修复与复审（2026-12-03）

用户明确授权实施 R001；在原开发线修复后只精确转入同一 delivery，不重建历史、不升级 #3337、不处理其他开放项。开发签名提交 `53b1f43bdcb4046ff9b2a9ab6f14d9d83411d5a2`，交付签名提交 `4aadde8281b2467ebf9b30a211d74d951fd74a1b`，完整 tree 均 `1a225e737330a4c357c06734aa9682c3e0738468`。范围只有 pool data hook、既有 hook regression 与 GmList 三文件（94 行新增／17 行删除）；排除 #3337 的固定继承祖先 `58669046a4`，未改变其 coverage/grace 语义。

**实现与行为：**

- `useGmsolPoolData` 从已核验的 `GMSOL_MARKETS`／`GMSOL_GLVS` 建立稳定持仓 mint 集合；holdings key 只按 network／RPC／owner 分隔，不再按当前 API 市场集合切换。API 缺一项或 raw 整体不可用，仍读取并刷新 wallet／verified staking，首次无 API 快照也能发现持仓；不新增身份缓存或第二条 staking 查询。
- pool/GLV 估值账户仍依赖当前 raw 集合；无估值身份仅进入 progressive／UnavailablePoolHoldings，不能冒充 priced deposit/withdrawal token。空 raw 列表不发起空地址账户请求，refetch 在没有估值地址时继续刷新 holdings。
- GmList 总额仍拒绝 wallet/staked 未知或非零持仓缺价；只有 wallet 与 staked 都已核验为零的缺价身份不阻断其他已知总额。EVM 分支不受此 guard 影响，不将部分持仓总额伪装为完整总额。
- 既有 owner／RPC scope、迟到结果与 execution floor 接受规则不变。静态全集在 API 缺项时保留原先被缩小的 ATA 读取范围，最大为 63 GM＋2 GLV；仍复用既有按需分批读取和同一 holdings 快照。两次 GPA 的发现频率未改，不把本次修复视为 R039 的生产许可／成本证据。

**永久回归及反证：** 在现有 `useGmsolPoolData.spec.tsx` 追加一个用例，真实 hook／固定 WASM／provider／UnavailablePoolHoldings 参与，mock 只按输入 tokens 返回余额，避免全 mint fixture 掩盖发现范围错误。覆盖冷启动 raw undefined→完整、目标 GM API 缺项→恢复、整份 raw 失效→恢复，并在失效期间减少 wallet 数量后主动 refetch；断言 wallet/staked、后备 mint DOM、无陈旧价格／priced token、健康池估值与恢复后最新余额。修复前热路径反例失败（partial 与 expired 各自身份／DOM／刷新断言），修复后整份 hook suite 七项通过；冷启动分支在修复后补入，并随正式集合复验。

| 经验／规范 | 当前触发路径 | 最终消费者／外部效果 | 证据与结论 |
| --- | --- | --- | --- |
| RL-02／#3193：身份独立于估值集合 | static mint→holdings→progressive→provider | 实际不可估值持仓 DOM | **已保护**：永久回归覆盖首次无 raw、partial、expired、持续刷新和恢复；原实现热路径反例失败 |
| RL-02/04：scope 与已确认 floor 不随普通 API 变化丢失 | owner/RPC key→tracker read 前后→hook 接受 | 当前余额及可支出数量 | **已保护（受控范围）**：原 owner／RPC／低 slot／旧请求迟到 hook、wallet、tracker suites 在最终 tree 通过；不扩为真实 RPC 验收 |
| RL-02：unknown 与零、部分与完整分别表达 | progressive 数量／价格→GmList memo→真实 getTotalGmInfo | 总额 header props | **已保护**：临时渲染真实 GmList／总额 getter，非零缺价、wallet/staked 未知均给 undefined；双零缺价仍返回独立样本 total=5、USD=50；EVM 对照保留 |
| RL-01/06：保留身份不能扩大交易资格 | 缺 raw→priced LP 撤销→controller 输入／WASM 报价→review/confirm | canReview 与 submit | **已保护（定向边界）**：React18 createRoot 的真实 pool hook/controller＋固定 WASM simulate 探针，partial／expired 下保留数量但 canReview=false，已打开 review 的旧 confirm 不 submit；partial 下健康池及恢复重新可 review。报价 hook 使用调用真实 WASM 的适配替身，未验证 VI/SWR 传输完整链、真实 prepare 或钱包 |
| RL-07／最小交付：范围和最终组合分别核验 | 三文件修复→精确 cherry-pick→同 Draft PR | 实际交付 tree | **本次 delta 已保护，整体未闭合**：两目录 tree 相同并各自完成必要检查；release 12 文件冲突与 R017/R039/R044 仍保留 |

**实际验证：** 开发与交付实目录分别执行 10 文件／75 项定向测试，包含 pool hook/controller/slot tracker、真实 GM/GLV WASM pricing、composition、staking、wallet balances、multichain selector 和 GmList filter；两处 app TypeScript、三文件 ESLint 零 warnings、Prettier 与 diff 检查通过。开发生产 `build-app` 通过（约 1 分 26 秒），两目录最终源码 tree／lockfile／配置／固定 WASM 相同，交付复用构建结果，不称交付目录另作构建。既有第三方 annotation、locale import、Sass、Browserslist 与大 chunk 提示保留。没有新文案，不重新提取本地化。

两项临时消费者检查通过后备份到 `/tmp/trd116-r001-probes/` 并从业务目录精确删除。总额探针 mock 其他 UI／selectors，实际消费 GmList memo 和通用 getter；controller 探针 mock ordinary balances、prepare／runtime 边界，报价按真实输入调用固定 WASM，不能当作完整 quote hook 或资金流程验收。早期完整 quote hook 探针未建立健康基线，未用于闭合结论；harness 初始化／fixture 形状错误与其失败均不当作产品新发现。正式测试日志 `/tmp/trd116-r001-{formal,delivery-tests}.log`，消费者 `/tmp/trd116-r001-consumers-final.log`，构建 `/tmp/trd116-r001-build.log`。

**交付与剩余边界：** 开发推送 my-gmx，交付推送 origin，更新同一 Draft #3407 的当前行为与验证正文。116 增量 29 个 commit 本地 GPG 验证均 G。R001 改为已闭合，不新编号；当前整体结论为**关键证据不足**：R017 要 keeper/owner 恢复证据和责任决定，R039 要生产 RPC 许可／负载证据，R044 要 USD/price impact／高影响确认产品策略；release 冲突解决后的最终组合、真实页面／钱包／广播／keeper 均未验收。未跑全量、未部署、未改 Linear 或发布评论。

**本次文档检查边界：** 三文件 `agent:docs-check` 仍不通过，共 164 项，只有既有 `missing-heading-anchor`／`unsupported-link-syntax` 类别；相比第十四轮 HEAD 基线 161 项，新增三条都是对本次 HTML 显式 repair anchor 的引用。人工核对新 anchor 与 R001 ID 各唯一、目标文件及引用存在，`git diff --check` 通过；未把自动检查写为通过，也未改检查器。


<a id="round15-20261203"></a>

## 第十五轮：广播后资格与公共总额完整性的深度 Review（2026-12-03）

**结论：需修改（NEEDS CHANGES）。** 用户要求创建并执行最大可行深度 review 目标；本轮单 Agent 使用 gmx-pr-self-review 及现行 interface-review、architecture、Solana、tests 规范，对照需求、历史人工 review 和失败复盘完成只读业务审查、反证、去重及知识交付。新增两项已证实 P2：[R045](#r045)、[R046](#r046)。R001 API 身份修复仍有效，未重开；R017/R039/R044 保持待补证／决策，R032/R034 保持可选取舍，不为增加数量重报。

**审查对象：** 实际测试目录 `/Users/kenny/.codex/worktrees/trd-116-draft/gmx-interface`，delivery head `4aadde8281b2467ebf9b30a211d74d951fd74a1b`，tree `1a225e737330a4c357c06734aa9682c3e0738468`。排除实际继承 #3337 祖先 `58669046a411351e06c2c25af3d25a6490408553`，增量 128 文件／29 commit，本轮本地签名状态全部 G；不拿最新 #3337 head `a54b8489ff847b43c615b7eb63c088bc9b241d74` 直接相减。固定 SDK/WASM 0.11.0-beta.1，独立协议定义核对 `7fe4008292ffc09061f3a733ad9b5cd2e6235fa8`。参考 checkout `29d74d9942` 与官方 main `d43f8af9a8` 已区分，未移动 checkout/gitlink 或升级前置。

**来源与最终状态：** 本轮实时读取 TRD-116 七条 AC、关系和唯一拆分评论，updatedAt 仍 `2026-12-02T02:40:12.691Z`；TRD-269 已拆历史指标、Earn cycle 延期、Shift 已获授权及非 ATA 未承诺范围均未擅自改变。重新读取 #3193/#3201 原始 inline 意见，重点沿来源失败不得伪装零／空、缺价不丢身份、局部错误范围、真实消费者、setter 不破坏 EVM 和无区分力测试应用。#3337 的直接修复与系统复盘用于核对 owner/network、processed/unknown 和 floor，不冒称该 PR 有正式人工 review。收尾 #3407 head 未变、OPEN Draft／CONFLICTING，正式 review/inline 均 0，仅两条 Pages bot 评论和两项 Pages SUCCESS；#3337 head 未变且 OPEN。PR payload base `ad09005b59` 与官方 release `131547ea9d7db3b6c58b00878216b42c1fe370dd` 不混同；本轮只读 merge-tree 对真实 release 确认 12 文件内容冲突，未解冲突／未验最终组合。

| AC | 本轮真实消费者、检查与结论 |
| --- | --- |
| 1 GM/GLV 列表／详情／支持存取 | SolanaPools、PoolsDetails 和 provider 路由→共享列表／详情→controller；稳定 63 GM+2 GLV 身份和 API 缺项后持仓保护保留；未增加新产品或旧前端行为 |
| 2 当前估值／TVL／供给／组成／容量／rebalance | 固定 Rust/WASM→pricing/compose→provider/context→总额与详情字段；单位、GLV权重、cap及disabled保护定向通过，公共总额发现 R046；未证实新的同币抵押 cap 缺陷，不将推测编号 |
| 3 wallet+多 verified staking、staking-only、不双计、spendable独立 | RPC decode／verified identity→holdings／floor→progressive及余额 selector／GmList total；正式 staking、slot、pool hook 与 multichain 回归通过；R001 最新修复保留 |
| 4 报价／费用／SOL-rent／received-final／执行后刷新 | controller→quote／WASM→prepare／validator／双模拟／sender→durable runtime／keeper tracker→refresh；真实签名受控正式回归通过，R017 keeper执行后close责任仍未闭合，R044 展示／确认策略待决策 |
| 5 wallet/network/pending/reject/failure、无旧余额或错误动作 | active session／gate→controller／sender／确认与重发→pending恢复及最终错误；首次发送前资格有保护，广播后重发发现 R045；floor／失败来源／恢复的定向保护保留 |
| 6 真实 SQD GLV history | GraphQL→分页、时间／USD20-LP9转换→range/mint key→SolanaPoolGraphs／共享图；正式 history 回归通过，本轮未做线上 SQD 或浏览器验收 |
| 7 Pools／相关 Earn 导航及 EVM | routes／header／Pools 页面→共享 provider/selectors/form/capacity/filter；EVM 对照相关回归通过，Earn 延期与 release 最终组合继续独立说明 |

**五遍扫查与结构核对：** 已沿当前增量及其真实上下文检查除法／零值／原子单位、完整交易和部分成功恢复、双向 guard、zero/unknown/partial/stale 的值语义、同值多处展示；另核对状态 owner／实例、单向依赖、已有 helper、固定 ABI、错误／本地化、测试准入和 EVM 默认策略。审查没有按类/helper 数量提出纯偏好，也没有为简化撤销 durable storage、共享锁、双模拟或签名消息校验。两条新结论分别来自交易 guard 的后续副作用入口及数据完整性在最终聚合消费者处丢失；它们是经验应用后的反例，不是仅重读规范。

| 经验／规范 | 当前触发路径 | 最终消费者／外部效果 | 证据与结论 |
| --- | --- | --- | --- |
| RL-04／#3337：未知广播保留，但主动重发受 owner/network 约束 | 首次发送 timeout→切 wallet/session 或关闭网络 flag→shouldResend timer | 原 RPC 后续 sendTransaction，durable pending 仍保留 | **已证伪／需修改：R045**。真实 sender+runtime 的两项探针三处目标失败；健康重发及 pending 保留对照通过 |
| RL-02／#3193：局部可用不等于全集完整 | config/values 部分缺项→merge/coverage→健康市场集合→TVL reduce | 真实 Pools 页面将 $100 标为总 TVL，完整对照 $1,000 | **已证伪／需修改：R046**。真实 provider/context/TVL 三处目标失败，merge可达性和恢复对照通过 |
| RL-02/04：身份／floor 必须到每个最终读取入口 | keeper/confirm slot→持久化 floor→wallet、LP、估值、VI→hook／review | 不接受迟到低slot数据、不因估值集合失效抹掉资产身份 | **已保护（受控定向范围）**。正式 snapshot/wallet/pool/slot/controller 回归通过；R001静态身份、非零缺价未知总额保护源码仍在，不冒称真实RPC验收 |
| RL-01/05/06：资金语义与有区分力测试 | USD30↔USD20、LP9→WASM/validator→真实签名／sender；prepare部分确认后故障 | min-output、SOL/rent、重复支付保护及 pending恢复 | **已保护／边界保留**。正式金额、pricing/GLV、sender/tracker用例通过；R017未由正常终态测试解除，R044也未由滑点保护解除 |
| RL-07／最终组合和发布身份 | 116共享接缝→最新release／3337→最终应用 | EVM/Solana 组合兼容及部署有效性 | **未闭合**。release12文件冲突、最新3337尚未集成、只有Pages成功；没有以当前局部全绿推为可合并 |

**实际执行与证据质量：** 目标 checkout，Node 22.17.0／Yarn 4.12.0／Vitest 4.1.11 isolated，命令级 `NODE_OPTIONS=--max-old-space-size=8192`。正式定向 **21 文件／148 项全部通过，15.66 秒**：pool controller/hook/slot/sender/tracker/staking/amount/GM与GLV真实WASM/composition/history、wallet balances、accountSnapshot/RPC、订单消费者、multichain selector、EVM capacity、form/Box及列表 filter。清单 `/tmp/trd116-r15-formal-files.txt`，日志 `/tmp/trd116-r15-formal.log`。非全仓测试；本轮没有业务改动，同 tree 已有 types/lint/build 结果只按源码／依赖／配置不变复用，不称本轮重跑或全量通过。

新增三项 scratch 测试全部在目标断言失败：R045 两项／三处失败，R046 一项／三处失败。前者含真实本地签名与真实 runtime/session，后者含真实 merge/coverage 和 React18 provider/context/页面 TVL；各自输入／transport mock边界见正文。健康、恢复及 pending 保留对照通过；不把发送计数等同重复执行，也不把合成 USD30 fixture 等同线上资金流出。早期 React legacy／act 环境警告已在最终 React18 配置重验时排除；没有降低断言。辅助源码备份至 `/tmp/trd116-round15-probes/` 后精确删除，目标 HEAD/tree未变且工作区 clean；不提交 scratch，不把临时日志当永久仓库依赖。

**剩余边界：** 本轮没有全量测试、重复构建、真实浏览器、真实钱包签名／链上广播、真实 keeper、部署或 RPC 负载实测。R017 要执行后关闭保证／owner恢复职责；R039 要生产 RPC 许可、负载成本及合理发现频率（旧终端403不能推成浏览器方法被禁）；R044 要 USD／priceImpact／高影响确认策略。没有修业务、更新 PR 正文／状态、修改 Linear 或发布外部评论。本轮目标完成只表示 review 与知识交付完成，不代表 AC 验收、修复完成、零潜在人审问题或合并批准。


**本轮文档检查：** 三文件 `agent:docs-check` 未通过，共 173 项，类别为 `missing-heading-anchor`／`unsupported-link-syntax`；现有检查器不支持本表 HTML 显式锚点。逐一核对本轮新增本地链接及 R045/R046/round15 id 唯一且目标存在，`git diff --check` 通过。保留工具失败事实，没有改检查器或将其写成全绿。


<a id="round16-20261203"></a>

## 第十六轮：共享资格的反向依赖与遗漏分支深度 Review（2026-12-03）

用户要求创建目标、按 gmx-pr-self-review 尽可能提前发现人工 review 问题，参考失败复盘、项目品味和历史评论，并在本表去重。**结论：需修改（NEEDS CHANGES）。重开 R015 P2、R008 P3；没有新独立编号，下一项仍 R047。** 本轮只读业务，不修复、不评论、不更新 PR/Linear 状态。最大深度落实为风险路径追踪、相邻消费者和能失败的反证，不以新增数量或测试全绿声称没有遗漏。

**目标身份／来源：** 实际审查与测试目录 `/Users/kenny/.codex/worktrees/trd-116-draft/gmx-interface`，`codex/solana-pools-release-trd-116`，head `967f2d97c9ca7ffd417944fb895d3a814935dee5`、tree `dfd082fbc9abc106dbe51cb35df498a5622a0abe`。排除 #3337 实际继承祖先 `58669046a411351e06c2c25af3d25a6490408553`，审查116增量及被其改变用途的共享消费者；不把最新3337 head直接当diff base。原开发 `bdaa16f6d9` 为同tree，未在另一处独立实现。实时 TRD-116 正文、关系、唯一拆分评论未变，updatedAt仍 `2026-12-02T02:40:12.691Z`。SDK/WASM 0.11.0-beta.1、协议 `7fe4008292ffc09061f3a733ad9b5cd2e6235fa8`固定；参考源码按该 SHA 读取，官方远端HEAD `d43f8af9a8f8770c6321309cd279d389b377650f`并不等于本任务SDK版本，未移动gitlink。

### 需求与最终消费者

| AC／边界 | 实际追踪 | 当前证据与结论 |
| --- | --- | --- |
| AC1 Pools/GM/GLV 浏览详情、桌面移动、存取入口 | routes/list/details→provider/selectors→共享form/controller | 源码及正式form/list suites；R015阻断正常存入；本轮未用真实浏览器验桌面／移动 |
| AC2 当前价格、TVL/supply/composition/capacity/rebalance | 原始账户→固定WASM→GM/GLV组合→详情CAP/Buyable及公共TVL | R008 GLV分支反例；R046完整总额保护仍在、所属正式suite通过；不把合成价格当线上行情 |
| AC3 wallet+verified staking、多position、staking-only、不双计、wallet spendable独立 | fetch/decode holdings→slot/freshness→progressive/完整字段→列表及支付资格 | 正式staking/holdings/controller及共享selector覆盖；R001身份修复保留；R015补出反向来源错误 |
| AC4 存取／已授权Shift、quote/fee/SOL-rent、最终结果与刷新 | form→simulate/build/validate/prepare→sender/runtime→keeper history→refresh | 正式交易／decoder suites通过；结构和单位按固定协议定向核对，未广播或验真实keeper |
| AC5 owner/network/失败/pending/恢复 | active session/gate/durable pending/floor→各读取→canReview/onConfirm | R045保护保留且正式sender/runtime相关回归通过；R015已有review后失败反例；R017独立未闭合 |
| AC6 真实SQD GLV price history | query→snapshot decode/range/failure→SolanaPoolGraphs | 源码与既有snapshot正式suite；未把SDK当前价伪造历史，未运行当前真实SQD/页面验收 |
| AC7 导航／共享EVM保持 | 双provider、共享composition参数默认、EVM余额/容量和订单transport | 共享selector、EVM depositCapacity和订单hook正式回归通过；最终release冲突组合尚未验 |

TRD-269 historical APY/performance/GM history/fees/earnings 与 Earn 本 cycle 延期保持，不重提为本 PR 必须实现项；不扩为 arbitrary non-ATA discovery。Shift已获授权，未将其当范围问题。多步实际sender部分成功恢复按后续已有受控证据接续，不重报早期延期摘要。

### 经验／品味审查账本

| 经验／规范 | 当前触发路径 | 最终消费者／外部效果 | 证据与结论 |
| --- | --- | --- | --- |
| RL-02/03／#3193：错误只影响真实依赖，身份／数量／估值分开 | holdings成功→仅其刷新失败→混合isStale→quoteReady→confirm | USDC余额100、正输出仍在却静默禁确认 | **已证伪／需修改：R015**。真实hook/WASM/quote/controller串联；恢复及必要支付／估值失败对照通过 |
| RL-01/06/07：复用参数须检查所有分支，默认政策有真实消费者 | Solana maxPrice opt-in→GM／GLV branch→CAP helper→CompositionTable | GLV TVL/CAP与Buyable政策一致性，EVM默认保留 | **已证伪／需修改：R008**。两处目标失败；equal-price/EVM换算对照通过；原GM修复保留 |
| RL-02/04：新事实必须经身份/floor到最终消费，旧快照不赋交易资格 | keeper/confirmed floor→tracker→支付／LP／Market-Mint-GLV／VI→hook／review | 余额及估值不接受低slot/晚结果；unknown与零分开 | **已保护（定向受控范围）**。正式snapshot/wallet/pool/tracker/controller回归；R001与R046修复源码保留，不冒称本轮重跑全部历史反例 |
| RL-04/05：会话、输入意图、已广播事实分开，严格存储及多步恢复不可删 | sender双模拟／签名校验→runtime durable记录→shouldResend／keeper→refresh | 防重复支付、会话失效停止主动发送，晚确认继续恢复 | **局部已保护**。sender/tracker/controller正式回归通过，R045 guard仍在；真实钱包/keeper及R017未闭合；未将seeded记录当真实sender组合 |
| RL-06/07／Sulliven/Rainer/Kenny/Divhead历史取舍：简化要保留安全边界、最终组合另验 | protocol ABI/单位／owner／共享原语→最小116差异→release | 维护责任清楚、EVM兼容及真实交付身份 | **未新增独立结构问题／组合未闭合**。保留R032/R034有证据跳过、strict storage、双模拟及冻结minimum，不为helper/class数提偏好；release22冲突未解 |

历史评论采用当前 RL 与已保存原讨论证据链（含 #3193 数据完整性、#3201 共享setter/EVM、#3138 timeout/kill-switch取舍），没有冒称本轮在线重读所有旧PR。它们改变了具体检查：从单方向“无关collateral错误”扩成反向来源矩阵，从“传了参数”追到GLV实际分支，从局部绿色转向最终组合边界。

### 状态转换与读取方

| 转换／读者 | 本轮核对与结果 | 边界 |
| --- | --- | --- |
| 健康→已有review→仅LP/staking来源失败→确认→恢复 | USDC/quote正常，最终canReview错误false且error未显示；onConfirm不submit；恢复true，R015 | 真实hook/报价/controller，transport与prepare/submit边界受控 |
| 必要支付余额失败／估值源失败 | 均禁止review；支付未知有明确错误，对照通过 | 不能由R015推出删除全局估值freshness或资金预算 |
| GLV价差／接近数量cap；min=max／EVM对照 | 真实CAP数值与表格目标失败，对照通过，R008 | read model为受控合法输入，非当前链上CAP／行情 |
| 新确认floor后旧/失败结果、owner/RPC切换、卸载重挂载 | 沿保存→读前携带→读后接受→最终字段/按钮核对，相关正式suite通过 | 动态运行范围以所列suite为准，未本轮重新执行全部历史scratch |
| 钱包/network/flag失效、已广播／部分prepare恢复 | 检查R045资格及runtime事实分离，正式sender等通过；既有真实sender受控组合记录沿用 | 未签名/广播或验证真实浏览器reload；R017不由相邻测试关闭 |
| 共享Solana/EVM入口／移动／最终release组合 | EVM相关定向回归通过，结构默认值核对 | 实际桌面/移动浏览器及22冲突解决后的运行 **not checked** |

### 实际验证、反证及收敛边界

在上述 delivery 目录执行 `NODE_OPTIONS=--max-old-space-size=8192 yarn vitest run --project isolated`：`src/domain/gmsol/pools/__tests__`、wallet balance、accountSnapshot/rpc、共享multichain selector、EVM depositCapacity、订单hook、PoolLiquidityForm/SolanaLiquidityBox及GmList filter/sort，**21文件／150项全部通过，14.61秒**。日志 `/tmp/trd116-round16-formal.log`。这是本轮实跑结果，不是旧目录结果或全仓测试。

两份新 scratch 各一用例在当前实现失败，共四处目标soft断言：R008 CAP bigint及最终DOM，R015最终canReview及已有review的submit资格。最终各自日志 `/tmp/trd116-round16-cap-final.log`、`/tmp/trd116-round16-holdings-final.log`；健康/来源恢复/equal-price/EVM以及必要支付/估值失败对照均执行通过。早期cap格式预期和wallet harness缺signer导致的初始化失败已纠正，不算业务证据；最终版核对独立预期及正常对照；R015先达到健康可review状态，再改变目标来源条件。scratch精确备份到 `/tmp/trd116-round16-probes/` 后删除，不提交业务测试，不把临时路径当永久可移植依赖；正文保留输入/触发/预期足以接续。

**未新增／未误报候选：** 价格tick不自动使冻结review minimum错误；取消reason已有R010记录，不再编号；GLV首存特殊receiver／aggregate sellable／成员容量需有当前配置可达性，不以猜测升级；R032/R034结构取舍继续保留，不重复报class/helper/controller体积；R045/R046已修复不因旧反例重新列开放。本轮无业务更改，不机械重复全量、app types/lint/build；上一修复切片相同生产tree/锁/配置/WASM的static/build仅按原边界复用，不称本轮新跑。

**收尾在线核对：** #3407仍 OPEN/Draft、head仍967，reviews与inline均为空；当前rollup两项 Cloudflare Pages SUCCESS。没有核验这些部署的实际app/WASM和完整交互，不把旧bot预览链接或CI成功等同当前页面验收。#3337仍OPEN/head `a54b8489ff847b43c615b7eb63c088bc9b241d74`，本线仍只继承586。官方release仍 `af5e06dca76610408fcc06944901df1224a23f6e`；只读 `merge-tree --write-tree` 确认22个内容冲突，含10 locales（日志 `/tmp/trd116-round16-merge.txt`），没有解冲突或验证组合。116增量31个commit本地签名均G。R017执行后未关闭、R039生产RPC许可/成本/频率、R044 USD/priceImpact/高影响确认策略仍待补证或决策。

本轮审查目标的完成指范围内深挖、反证、去重及知识交付完成，不代表业务修复、需求验收、可合并或人工review零遗漏。后续实施仍回原开发线，精确转既有delivery，不在playground或个人基础修业务；保留现有提交拆分与签名，不为review重建历史。

**本轮文档检查：** `git diff --check` 通过，定向核对新增11条本地链接目标、显式anchor唯一性及轮次表连续性通过。本轮未重跑已知不支持本表HTML锚点的全表`agent:docs-check`；此前该工具失败不改写为通过。仅精确提交本轮三份知识文档，不带入业务代码。


<a id="round17-20261203"></a>

## 第十七轮：已知交易事实、恢复与最终消费者的深度 Review（2026-12-03）

**结论：需修改（NEEDS CHANGES）。新增 R047（P2），未修业务。** 用户要求创建并执行最大可行深度 review 目标；单 Agent 使用 gmx-pr-self-review、现行 interface-review／architecture／Solana／tests 规范，结合相关失败复盘、项目品味与原始人工 review 意见，对照需求进行反证和去重。没有为扩大数量新增纯偏好或重新报已关闭项；范围内可独立执行的源码追踪、受控反例和定向回归已完成，真实外部条件仍如实留缺口。

**版本和范围：** 审查／测试目录为既有 delivery `/Users/kenny/.codex/worktrees/trd-116-draft/gmx-interface`，head `df6090a825dc5aad7f9bdf5055a83e6050e4851e`，tree `1851e402d5421eb8af85956c97fdccc511acc937`；结束时未变且 clean。排除实际继承 #3337 祖先 `58669046a411351e06c2c25af3d25a6490408553`，116增量130文件／33条commit，本地验签全部 G。最新3337 head `a54b8489ff847b43c615b7eb63c088bc9b241d74` 仍OPEN且未集成，不用其当前head做相减。SDK/WASM 0.11.0-beta.1与协议 `7fe4008292ffc09061f3a733ad9b5cd2e6235fa8` 固定；独立读取该版本Rust定义，参考checkout／官方main分别为29d74／d43f8，未升级gitlink。

**需求／参考源：** 本轮实时核对TRD-116七条AC、关系及唯一拆分评论，updatedAt仍`2026-12-02T02:40:12.691Z`；TRD-269历史指标、Earn本cycle延期、Shift已授权、非ATA发现不承诺均按既有决定接续。SQD官方main自66f3998推进到`554923b113f1209f4e9a9d4c2df4a96222d1b3bb`，只fetch remote ref并审相关schema／GLV processor差异；本地checkout与主项目gitlink未动。新差异未改变本PR所读GLV hourly history字段／原始精度定义，不代表线上部署已同步。尝试在线读取Solana签名状态文档遇429，备用raw路径404，未将其当作成功的外部证明；R047来自合法受控故障及可信终态的直接生产路径反例，未推断生产RPC发生率。

**需求到消费者：**

| AC／高风险路径 | 最终读取方与本轮证据 | 判断／边界 |
| --- | --- | --- |
| AC1 GM/GLV列表、详情、存取、桌面移动 | routes／providers→GmList、UnavailablePoolHoldings、PoolsDetails→form/controller；源码和list/form正式用例 | 支持身份、disabled持仓及fallback已保护；未重新做桌面移动浏览器验收 |
| AC2 当前价格、composition、capacity、rebalance | RPC账户／VI→固定WASM→GM/GLV compose→共享CAP／TVL／详情 | 独立固定协议核对maxAfterDeposit；真实WASM／composition回归通过，R008/R046修复保留；不以SDK自洽代替当前链上全部市场验证 |
| AC3 钱包／多staking／staking-only／spendable | verified stake decode→holdings floor／身份→provider、余额selector、列表与支付字段 | staking/holdings/wallet/multichain正式回归；R001身份与R015按实际来源隔离保留 |
| AC4 报价、费用、SOL-rent、received/final、刷新 | simulate/build/validate/prepare→sender双模拟／wallet消息验证→durable runtime→keeper／floor | R047反例；报价金额／真实签名／已有部分prepare失败恢复回归通过；真实keeper／R017独立未闭合 |
| AC5 钱包／网络／拒签／失败／pending恢复 | session/shared gate→首次广播／重发→reconcile／restore→controller error/signature/检查入口 | R045新会话guard保留；R047暴露旧成功事实丢失；本轮UI后果为源码追踪，runtime／storage为动态证据 |
| AC6 真实SQD GLV Price | GraphQL分页／身份／时间／LP9-USD20→USD30→SWR range/mint key→SolanaPoolGraphs | 正式history回归和参考schema检查；本轮未实际请求线上SQD／浏览器图表 |
| AC7 Pools导航及共享EVM | network routes、双provider、composition默认值、LP余额／form分派与订单transport | 相关共享EVM／订单消费者回归通过；Earn延期保留，最终release组合未验 |

**经验／规范应用账本：**

| 经验／规范 | 当前触发路径 | 最终消费者／外部效果 | 证据与结论 |
| --- | --- | --- | --- |
| RL-04／#3337：已发生资金事实、模糊广播与keeper终态分开 | 已finalized submit→durable缺当前成功事实→后续空history→expired | runtime错误／清pending，controller丢失终态及恢复入口 | **已证伪／需修改：R047**。实际sender串联、可信事件独立解码、live/restore两项失败；健康和未过期对照通过 |
| RL-02/04：floor须贯通所有读取方，旧结果不能获得资格 | creation/keeper slot→持久化tracker→wallet/LP/估值/VI→provider/controller | 余额、估值、review及confirm | **已保护（定向受控范围）**。正式snapshot/rpc/wallet/pool/tracker/controller回归；未把单次minContextSlot或旧历史通过当所有来源完整证明 |
| #3193完整性与局部失败：身份、数量、估值不可互相抹除 | API coverage／LP来源失败→稳定身份／marketError／实际支付字段 | GmList总额、公共TVL及LP/USDC操作资格 | **已保护（当前修复范围）**。R001/R015/R046源码保护及相关正式suite通过，未重开；未知不假装0／完整子集 |
| RL-01/06／#3201：共享分支与原生单位必须到实际消费者 | maxPrice opt-in→GM/GLV分派／CAP helper；LP9、USD20→USD30 | CompositionTable、min-output／签名金额及EVM默认 | **已保护（定向范围）**。GM/GLV固定WASM、composition及shared GLV CAP回归；R008修复保留，不删除冻结review minimum／双模拟／严格存储 |
| RL-05/07：测试须能失败，最终组合单独核验 | 正式当前head回归＋反例→真实release merge-tree | 局部就绪与整体可合入 | **局部已保护／组合未闭合**。26文件281项通过不覆盖R047；反例在目标断言失败；release22冲突且没有最终组合runtime证据 |

本轮在线重读 #3193 的缺价持仓、pending归属、旧poller回调和刷新错误态原始评论，以及 #3201 的setter保持旧状态、guard无区分力测试和EVM identity回归评论；检索入口及原链接见[RL-02](review-lessons.md#rl-02-数据含义与完整性)、[RL-04](review-lessons.md#rl-04-入口与状态生命周期)、[RL-05](review-lessons.md#rl-05-验证必须能区分错误)、[RL-07](review-lessons.md#rl-07-最终取舍与修复闭合)。这些意见用于检查每个状态的最终读者、对照条件和错误归因；未冒称#3407已有人工review，也不将继承代码重复计错。

**转换与反向扫查：** 健康→已成功创建→后续history缺失→高度过期→check／restore是新增动态反例；健康终态／未过期未知是对照。价格tick与freeze intent、支付币fallback和同mint更新、LP来源与collateral来源双向隔离、owner/network/connector切换、卸载/重挂载、多步prepare部分成功、slot后旧/失败结果沿生产读取方及相关正式用例接续。未本轮重跑所有历史scratch，未把mock调用次数单独当资金结果。结构另查owner／实例、单向依赖、ABI与固定版本、类型/常量归属、错误本地化、共享原语、测试准入；没有新证据重开R032/R034可选取舍或提出按文件体积拆分。GLV首存receiver、aggregate sellable、时间范围跨日等历史候选仍无新增可达反证，不增编号。

**实际运行：** Node22.17.0／Yarn4.12.0／Vitest4.1.11，delivery原目录；isolated定向25文件280项通过（15.71秒），覆盖全部pool suites及wallet/snapshot/rpc/expiry/balances、multichain、EVM depositCapacity、订单wallet validation／sender／hook、表单和列表。所传26条文件中`glv.spec.ts`按项目配置属于shared，isolated未运行；随后按配置用`NODE_OPTIONS=--max-old-space-size=8192 yarn vitest run --project shared src/domain/synthetics/markets/glv.spec.ts`补跑1文件1项通过（7.52秒）。合计 **26文件／281项**；不把首轮过滤项计作通过。清单 `/tmp/trd116-round17-formal-files.txt`，日志 `/tmp/trd116-round17-formal.log`、`/tmp/trd116-round17-shared-glv.log`。R047 scratch四项中两项通过／两项10处目标断言失败，范围见原条。scratch备份后精确移除，业务源码、head/tree未变；无全量测试或业务改动，因此不机械重跑已在相同tree／锁／配置／WASM通过的app types、lint和build，也不称本轮新跑这些检查。

**收尾／reviewer优先路径：** #3407仍OPEN Draft、head未变、CONFLICTING，reviews和inline均0；rollup只有两项Pages SUCCESS，未核验当前预览app/WASM或完整交互。PR正文版本准确记录已有修复及已知外部限制，本轮新R047留在本表，未擅自修改PR。实际官方release仍`af5e06dca76610408fcc06944901df1224a23f6e`，只读merge-tree再次确认22个内容冲突（10 locales），日志`/tmp/trd116-round17-merge.txt`；未解决／未验证组合。人工优先看sender→durable→reconcile→keeper这一跨阶段接缝，其次看R017的执行与关闭责任、R039生产RPC许可/成本/频率、R044 USD/priceImpact/高影响确认产品策略；然后核对最终release与最新3337组合的共享/EVM消费者。130文件增量的局部覆盖不能替代这些接缝的最终验收。

本轮没有真实浏览器、真实钱包签名、链上广播、真实keeper、部署、全量测试或外部评论／Linear写入；本地合成keypair签名只供受控sender证据。当前review目标完成表示范围内审查、反证、去重及知识交付完成，不是业务已修、零潜在人审问题、可转Ready或可合并。后续修复继续原开发线精确转既有delivery，保留commit拆分／签名和所有既有保护。

**本轮文档检查：** 三文件`agent:docs-check`未通过，共190项诊断（134 missing-heading-anchor／56 unsupported-link-syntax），仍因检查器不支持本表现有HTML显式锚点；日志`/tmp/trd116-round17-docs-check.json`。定向核对本轮新增10条本地链接目标／锚点、R047和round17显式id唯一性及两表条目唯一性通过，`git diff --check`通过；未改检查器或把全表检查写成通过。

<a id="r048"></a>

## R048 — Pools 支付余额同时由 provider 和 controller 独立读取、合并及刷新

**状态：已闭合（交付 `17786d9a38`，见[优化实施记录](#r048-与-r020-优化实施与定向复审2026-12-03)）。P3，有证据的维护／复用问题。** 未发现因此绕过资金检查或错误广播，不将它升级为交易安全缺陷。以下原问题及替代探针固定为实施前 `1de27868d6763d65bbf5b745fc1c2c1ed550eb38`；授权修复后由 provider 在 Pools 分支持有 qualified 余额，controller 直接消费共享 tokens 并只调用 context 暴露的刷新，不再另读／覆盖或刷新双 key。

**位置、归属与实际消费者：** [GmsolSyntheticsStateProvider.tsx:114](https://github.com/gmx-io/gmx-interface/blob/1de27868d6763d65bbf5b745fc1c2c1ed550eb38/src/domain/gmsol/GmsolSyntheticsStateProvider.tsx#L114) 已调用 `useGmsolWalletBalances(owner)`，经 `useGmsolTokensData` 将 balance／walletBalance 并入共享 tokens。116 新增的 [GmsolLiquidityController.tsx:68](https://github.com/gmx-io/gmx-interface/blob/1de27868d6763d65bbf5b745fc1c2c1ed550eb38/src/domain/gmsol/pools/GmsolLiquidityController.tsx#L68) 又调用同一 hook 的 qualified 模式并逐 token 覆盖 walletBalance；[同文件:378](https://github.com/gmx-io/gmx-interface/blob/1de27868d6763d65bbf5b745fc1c2c1ed550eb38/src/domain/gmsol/pools/GmsolLiquidityController.tsx#L378) 同时刷新 qualified mutate 和普通余额 key。两条 key 分别为 `[solanaBalances, networkId, owner]` 与再加 RPC／qualified，读取同一配置 collateral mint 集合，SWR 不会合并。上层普通读取是继承代码，本项归于116为新消费者建立第二路 owner 及刷新，不重报 #3337 本身。

**维护后果与受控证据：** 以后修改执行 floor、RPC 身份、错误撤销或余额合并规则，要同时理解 provider／token hook、controller 和双 key 刷新；共享 token 的 balance 与 controller 覆盖后的 walletBalance 还可能来自不同快照。拓扑探针在同一 SWR provider 下挂真实普通／qualified hook（与生产两处调用同构），只替换余额来源：稳定后一次显式刷新确实读取2次，一次带 readOptions、另一次不带。floor从100升至300、RPC仍返回slot200／数量150时，qualified消费者撤销余额并有error，普通消费者仍150；这证明两个可用性表面不同，**不证明当前controller使用旧余额签名**。当前实际 fields／Max／readiness 仍消费 qualified walletBalance，后续 prepare／simulation 另有检查。

**更小的归属方案：** 在现有 provider 的 Pools 分支对既有钱包余额读取应用确认 floor／订阅，继续由现有 token hook 合并 balance／walletBalance；通过既有 Pools context 暴露该读取的刷新能力。controller 直接消费 selector 的 token，删除第二次 hook、整表覆盖和普通／qualified 双 key 刷新。Trade 分支仍沿用原默认；LP／staking discovery 继续独立，因为资产集合和可用性契约不同。无需新增通用余额服务、缓存或全仓 token 重构；不能只删除 qualified 读取，把普通快照当作 fresh。

**替代已验证到哪一步：** 同一探针对照仅挂一套 qualified hook：一次刷新读取1次；低于floor时两消费者均未知，追上slot300后恢复90；手动刷新失败撤销data，恢复后重新90。真实 hook、SWR、snapshot tracker参与，数据来源受控；这是单一 owner 契约可用的证明，尚未实际修改／完整渲染生产 provider→token hook→controller，也未验证重构后的卸载回调或钱包／RPC切换全组合。正式修复须补这些接缝，并保持R005/R009/R015、原owner刷新绑定、GM-as-pay独立支付源、严格pending和交易页默认行为。该项与R029的key死条件／holdings闭包重复、R021的ack重复触发、R034的纯函数拆分不同，不借旧编号重复报已修复问题。

## R049 — 旧回执缺失时历史游标饿死后来新增的keeper终态

**状态：已闭合（交付 `7d0c942dd4`，见[修复复审](#r049-修复与定向复审2026-12-03)）。原为 P2，已证实的恢复与反馈缺陷；不是资金损失或重复执行证据。** 固定对象为 #3407 `72ccf962a5`。与R014历史20条窗口同处tracker但失败条件不同：现有有界分页与逐条进度已经有效；本项是保存进度后不再看新head。R047保留确认事实和独立keeper对账仍有效，但不能确保tracker会读取新事件。

**位置：** [trackLiquidityRequest.ts:79](https://github.com/gmx-io/gmx-interface/blob/72ccf962a51d8c1400a7cb07085f02424f938ceb/src/domain/gmsol/pools/trackLiquidityRequest.ts#L79)从缓存before开始；93–95行对失败尝试也推进cursor；[104行](https://github.com/gmx-io/gmx-interface/blob/72ccf962a51d8c1400a7cb07085f02424f938ceb/src/domain/gmsol/pools/trackLiquidityRequest.ts#L104)遇旧交易详情null直接返回，未回到head或释放游标；即便92行已遇创建边界，也尚未运行135行的重置。runtime每5秒或手动Check status继续同一函数，缺失详情持续存在就看不到游标之前后来新增的事件。

**最小合法时序：**

1. 请求创建已确认且pending保留`confirmedRequestSlot=100`；地址历史为较新的失败keeper尝试F，以及较旧创建C。
2. 第一次check跳过F并记cursor=F；C在签名历史可见，`getTransaction(C)`却为null。返回historyComplete=false，继续保留pending，符合未知保护。
3. keeper后来成功完成或取消并关闭请求，可信Removed交易K出现在head，历史成为`[K,F,C]`，K详情和program／authority／identity均有效。
4. 后续每次仍请求`before=F`，只取C，持续在null返回。K完全未被消费；两种终态均保持executionPending、durable pending仍在、终态refresh为0。controller:509因submission仍存在禁止新review，516的Check status沿同一受阻路径；该UI后果为源码推理。

**受控验证与反证：** 在实际delivery运行真实事件codec/PDA、tracker、`LiquidityOperations`、submission与localStorage，替换RPC来源和时钟。完成／取消×旧详情持续缺失／健康共4项；缺失两例在最终runtime／pending／refresh对象断言失败，健康两例通过。两失败case先保留失败时观测，再恢复C详情并check两次，均进入正确终态、清pending、refresh一次，证明是被旧receipt阻塞而非事件身份或测试初始化错误。原tracker/controller正式两文件26项通过，完整相关16文件126项通过；现有missing-receipt测试只恢复原有旧事件，未覆盖缺口期间新head出现的组合。

**影响边界：** 在当前JS模块存活期间可持续卡住，普通页面卸载／重挂和Check status不能清除模块cursor；完整浏览器重载会重新从head开始，有机会读到K。若旧receipt恢复，也能回到head。不声称所有请求必然卡住、线上频率已知或刷新后的普通余额必然陈旧；本轮没有真实RPC／keeper操作，终态刷新缺失与普通5秒轮询分开。潜在影响是误导等待状态、缺失完成／取消反馈和阻断同owner后续Pools review。

**最小修正／关闭证据：** 在现有tracker内让新head观察与有界旧历史续查都能前进，例如每次先检查新head再继续旧cursor；保留每次时间／条数上限和逐条进度、可信终态校验、缺失receipt的未知语义，不仅增加页数、每次无条件丢进度或直接清pending。修复后同一最小序列须在C持续缺失时消费K并正确完成／取消、清pending及刷新；同时保留520条历史／超时续查、缺详情后恢复、无终态不误清、跨请求身份及floor持久化失败保护。原预测轮未获业务修复指令；后续已授权实施，实际方案与证据见本文件顶部修复复审。

<a id="round18-20261203"></a>

## 第十八轮：维护性、架构复用与局部精简（2026-12-03）

**结论：整 PR 仍关键证据不足（BLOCKED）；新增一项 P3 维护问题 R048，R020 补充可选优化，不作为独立阻断项。** 用户明确本轮以简洁一致的品味、重复职责及更少代码为重点；使用 gmx-pr-self-review，结合现行 interface-review／architecture／Solana／testing 规范与个人基础最新 RL。业务只读，临时原型／scratch验后移除；不因“自检”自动修复。

**对象与需求：** delivery `1de27868d6`，tree `e250ffda1733d4b2e3db9bd052618fc113c72688`，开始／结束均相同且最终 clean。线上核对 TRD-116 正文／关系／唯一评论，需求未变；历史指标仍属TRD-269，Earn验收沿用本周期已记录延期。与当前 #3337 `a54b8489ff` 的 merge-base 恰为实际继承 `58669046a4`；以该祖先到head的133文件／35commit增量定位116，而非减掉最新3337。35条commit本地验签均G。当前release仍 `af5e06dca7`，只读merge-tree仍22处内容冲突（10 locales），未处理／验证组合；不把继承的订单冲突算116新增发现。

**架构判断：** 共享Pools列表／详情／header／composition、GraphChart、操作回退及PWA保护已有真实复用；链传输与消息校验在lib，协议ABI／金额／请求恢复在domain，单一owner pending不随视图销毁，方向合理。重点对照生产余额→共享tokens→估值／controller、quote→builder／validator→prepare／sender→durable runtime／keeper，及最终持仓selector／form消费者。剩余较明显的重复owner是R048；局部收敛比新增服务、重写provider或拆散controller更合适。

| 经验／规范 | 当前触发路径 | 最终消费者／外部效果 | 本轮证据与结论 |
| --- | --- | --- | --- |
| RL-01／#3193总评：优先复用已有owner，删除有证据的重复机制 | provider普通余额→token hook；controller qualified余额→覆盖／双刷新 | 同owner两套余额与不同可用性表面 | R048：拓扑探针2次读，对照单owner1次；建议收敛。未证明当前错误支出 |
| RL-01／R020：纯估值不应随无关持仓变化重复执行 | holdings tick→composed memo→GM／GLV WASM | 新wallet数量与相同LP价格／供给 | 原型9项通过，余额变更两composer零次再执行；尚无净删行／页面性能收益，保留可选 |
| RL-02/03/04：floor、来源错误与用途须到最终资格 | pool execution floor→qualified hook→fields／Max／review／confirm | 低slot／失败撤销可用性；LP与collateral故障独立 | wallet、snapshot、pool hook、controller正式回归及单owner对照通过；不能删除floor或用LP源错误全局禁用 |
| RL-04/05：已发生事实、未知与终态分开 | 双模拟／签名→durable submission→restore／keeper | wrap不重复、确认不被null历史抹除、pending可继续恢复 | 正式sender／tracker／expiry回归通过，R045/R047保护保留；R017实际keeper责任未闭合 |
| RL-05/07：反证与最终组合独立，不能按行数判品味 | 旧／替代拓扑和WASM计数→共享／EVM回归→release | 可落地精简与整体就绪分开 | 正式16文件117项通过；release22冲突和R039/R044证据／决策仍开放，维持BLOCKED |

在线重读 [#3193原始总评](https://github.com/gmx-io/gmx-interface/pull/3193#pullrequestreview-5789044554) 的mapper／无消费者机制／复述实现测试裁剪意见，以及 #3201 的[保留旧setter状态](https://github.com/gmx-io/gmx-interface/pull/3201#discussion_r4483355226)、[无区分力guard测试](https://github.com/gmx-io/gmx-interface/pull/3201#discussion_r4483355273)、[EVM identity回归](https://github.com/gmx-io/gmx-interface/pull/3201#discussion_r4519631690)。前者改变本轮对“再建一套余额读取”的判断；后者要求精简仍保护旧输入、真实失败与EVM默认，不以源码更短或删除测试作为完成证据。

| TRD-116 AC | 本轮对应证据／边界 |
| --- | --- |
| 1 浏览、直达、GM／GLV存取 | 共享路由／页面与表单消费者源码追踪；既有controller及真实WASM回归通过；无新浏览器／真实交易验收 |
| 2 当前估值／composition／capacity／rebalance | 真实WASM、composition及EVM depositCapacity／GLV helper回归；R020原型隔离余额与估值，不改变价格政策 |
| 3 wallet＋staking且不可混作spendable | 真实pool hook与multichain selector回归；R048拓扑对照仅collateral，不把它当staking discovery全链复验 |
| 4 预览、费用、SOL/rent、到账与刷新 | sender／WASM／controller正式回归；严格预算、双模拟及冻结minimum保留；R044产品展示策略仍待定 |
| 5 身份切换、pending、拒签／失败 | pool hook／controller／sender／tracker／expiry回归；R045/R047保护保留，未证明owner-close／真实keeper组合 |
| 6 GLV真实历史 | 查询分页、单位／timestamp／missing处理源码检查，沿用同tree历史证据；本轮未重跑history suite或查线上SQD |
| 7 Pools／Earn入口与EVM兼容 | 路由／导航源码，EVM capacity、GLV、共享selector及订单hook回归通过；Earn已记录延期；最终release组合未验证 |

**状态与读取方：** 初载、同owner余额变更、低slot、手动刷新失败／恢复由本轮scratch和正式hook覆盖；钱包切换、重挂载、旧快照迟到、intent/review及pending恢复沿用目标正式suite的已有场景。R048建议若落地，必须重验实际provider／token／controller组合，当前单owner拓扑不是该重构验收。quote和min-output保持原实现；原型只比较估值／当前数量，不进行新签名或未签名交易重建。

**验证及可复现落点：** 目标目录Node22.17.0／Yarn4.12.0／Vitest4.1.11，命令级8GiB。正式16文件117项通过：首组7正式文件60项（同批另1个scratch），次组7文件51项，最后共享selector／GLV helper2文件6项。次组首次误写selector旧路径，runner只收集7文件；已按真实`__tests__`路径补跑，不把未收集项算通过。scratch为余额拓扑1项、原估值行为1项、替代hook9项（含原有8项复用，不算新增覆盖）。日志 `/tmp/trd116-taste-review-tests.log`、`/tmp/trd116-taste-compat-tests.log`、`/tmp/trd116-taste-selector-glv-tests.log`、`/tmp/trd116-taste-valuation-probe.log`、`/tmp/trd116-taste-valuation-alternative.log`；4个临时源码／probe备份 `/tmp/trd116-taste-review-probes/` 后精确移除。原型未运行正式types／lint／build，不宣称可直接交付；生产源码无变更，复用R047切片同tree已记录静态／构建结果，不重复构建或跑全量。

**排除／保留取舍：** R032的render-prop保持lazy配置边界，R034不为controller体积抽空转发层；严格storage不换成吞异常Storage；validator与simulation、签名前后校验、准备与keeper状态有不同安全职责，不能机械去重。不同program的PDA、Token-2022、tracker的普通watermark／execution floor保持区别。Solana表单的中性EVM兼容字段、holdings无人消费的派生balance、ABI细小重复仅作为可选后续观察，不堆砌新编号或为本轮拆公共类型；未发现足以推翻现有布局／lazy策略的新增证据。

**收尾边界：** #3407仍OPEN Draft、head未变、无正式人工review或inline意见，两项Pages SUCCESS；未核验当前预览完整交互，不等同需求验收。R017/R039/R044及最终release组合继续开放。没有业务修复、全量、新浏览器／真实钱包／签名广播／keeper／部署，也未改Linear或发布review评论。个人基础仅维护问题表／issue／RL，按签名提交、推my-gmx收尾。

**文档检查：** 三文档定向`agent:docs-check`返回200项诊断（142 missing-heading-anchor／58 unsupported-link-syntax），含新增显式HTML锚点的既有工具不支持情况；不能称全篇通过。已另核对变更行10条本地链接的文件／标题或显式id目标及新增id唯一性，diff检查通过。保留现有HTML锚点惯例，不为消除工具诊断改检查器或批量重写历史链接。

## R048 与 R020 优化实施与定向复审（2026-12-03）

**结论：R048 已闭合，R020 估值／持仓可选优化已实施；本次 delta 定向复审通过，整 PR 仍关键证据不足。** 用户明确授权按前述建议实施，沿原 development 修复、验收，再精确转入既有 delivery；未升级 #3337、解决 release 冲突或扩展其他开放项。实时 TRD-116 正文、关系和唯一评论无变化，验收仍区分当前估值／持仓与 TRD-269 历史指标，Earn 延期沿用既有决定。

**R048 的职责与生命周期：** `GmsolSyntheticsStateProvider` 只在 Pools 分支订阅 execution floor，并让既有钱包 hook 的同一读取受最低 slot 约束；原 `useGmsolTokensData` 统一合并 `balance`／`walletBalance`。现有 Pools context 提供刷新，controller 删除第二次 hook、整表余额覆盖与普通／qualified 双 key 刷新。LP／staking 的来源和故障作用域保持独立，GM-as-pay、Trade 默认读取、签名前后模拟和 pending 状态机不变。

刷新不能直接保存 SWR bound `mutate`：已核对安装实现，它用 `keyRef.current`，钱包切换后会取新 key；卸载的 hook 也不能仅依靠 revalidator 重新读取。因此在原余额 hook 内复用同一个 fetcher，提供捕获原 owner／key／floor callback 的 `refetch`，主动读取并通过同一 SWR cache 的 `mutate(key, promise, { revalidate: false })` 发布。已销毁整个 cache provider 不属于其存续契约；测试明确保留 app cache、只卸载页面。RPC 已变化时，旧刷新拒绝把当前节点结果标成旧 scope；不另建服务、cache 或 tracker。

**R020 的精简与范围：** composer 只负责身份、供给和估值，移除其余额参数及重复字段；hook 在轻量 memo 中复用现有 `mapValues` 和一个本地数量合并函数，统一给 deposit、withdrawal、progressive 和 GLV info 附加 wallet／staked 数量。GLV 后备身份／供给复用配置身份，不再额外维护一套完整 token 拼装；有效 supply 可在当前账户已知时附到后备身份，缺价仍无价格／估值或可支出资格。三个生产文件净减少11行，没有全局 simulator cache，也没有承诺用户可感知的耗时收益。全局 collateral `tokensData` 仍含余额，本次仅证明 LP holdings 单独变化不重做估值，不宣称所有钱包更新均不触发计算。

**提交与恢复：** development `19925723c6` → `01b52c3434`（R048）→ `e18c399b14`（R020）；delivery `1de27868d6` → `456160c24b` → `17786d9a386bae7ac82738683d746afd704774e9`。按原顺序、信息独立签名转移，两对 tree 分别为 `2e6d1e3dedb566bf3b186838667cbc3c098eb7c9`、`d5d83713b8fa2835f85e4ed574632e6469c3ec05`。四个新提交均验签 G，116 相对继承祖先的37个提交均为 G；原开发8处无关格式改动逐文件 SHA256 原样保留，未进业务提交，delivery clean。回退或接续时按两条提交分别处理，不重新建立另一条修复线。

| 经验／规范 | 当前触发路径 | 最终消费者／外部效果 | 证据与结论 |
| --- | --- | --- | --- |
| RL-01／#3193：一个现有 owner 承接同一责任 | provider qualified read → 原 token hook → shared selector → controller | 支付余额、Max、review 资格与刷新 | 已保护：真实组合一次显式刷新一次 collateral 读取，controller 消费同一个共享 token；未以普通快照替换 qualified 保护 |
| RL-02/04：新事实后旧结果迟到仍须撤销资格 | requireSlot 300 → 在途 slot200 返回 → slot300 恢复 | balance／walletBalance 未知，Max 撤销、canReview=false，然后恢复 | 已保护：真实 tracker／wallet hook／provider／token／controller，受控延迟；扩展组合接入真实 pool hook 与固定 WASM，重新刷新估值和支付余额后恢复 |
| RL-03/04：身份和生命周期绑定实际读取 | 原 A 刷新 → 切 B／卸载／切 RPC → 旧回调 | B 的数量不被刷新 A 改写，旧 RPC scope 不消费新节点读数 | 已保护：新增永久 hook 回归验证切钱包与卸载／重挂载的独立数量；scratch 验真实 provider context／controller retained refresher 与 RPC 变化。cache 必须仍存续 |
| RL-01/05：精简后仍消费实际新输入 | holdings 单独更新／price 更新／supply 更新 → composer → 四类数量输出 | 数量更新而估值不重做；估值输入变化仍重新计算 | 已保护：旧版余额反例在 GM composer 重执行2次处失败，新版两 composer 均0；真实 WASM 价格／供给更新对照通过，既有 hook 回归补四类 GLV 数量的独立预期 |
| RL-04/07：用途隔离与最终组合分别证明 | collateral／LP discovery 故障 → 实际 fields／pending → 两目录与 release | USDC 存入不被无关 staking 错误阻断，GM-as-pay 仍检查实际 GM；不误判整体就绪 | 已保护／组合未闭合：controller、sender、tracker、共享 selector、EVM helper 与订单 provider 正式回归通过；R017／R039／R044及 release22冲突继续开放 |

**正式验证：** development 和实际 clean delivery 各12文件／109项通过，覆盖 wallet hook、token hook、pool hook、controller、真实 GLV/WASM、holdings slot tracker、liquidity sender／keeper tracker、order provider、account snapshot、共享 holdings selector 和 EVM GLV helper。两处 app TypeScript、修改文件零 warning ESLint、Prettier 和 diff 检查通过。未主动运行全量；没有新 SDK 代码、用户文案或 locale 改动。生产 app build 两处分别通过（开发89秒／交付64秒）；均命令级8GiB、Node22.17.0／Yarn4.12.0／Vitest4.1.11。保留现有依赖 annotation、locale import、Sass／Browserslist／large-chunk warnings，不将其写成新增缺陷。

**临时证据边界：** 两项估值探针分别验证持仓单独变化及价格／供给变化；provider 支付组合验证一次读取、失败撤销、slot迟到、owner／RPC 切换、卸载与 Trade 默认。进一步组合实际 provider、wallet／pool hooks、token hook、固定 WASM 和 controller，通过 floor 失效／刷新恢复；市场元数据 selector、API/RPC 数据、quote 与其他交易页状态受控，不是完整真实页面、线上 RPC、真实钱包或 keeper 验收。四项 scratch case 通过后，三个临时 spec 备份到 `/tmp/trd116-optimization-probes/` 并移除；没有把其复制的既有8项当作新增覆盖。日志为 `/tmp/trd116-optimization-final-tests-{dev,delivery}.log`、`/tmp/trd116-r048-integration.log`、`/tmp/trd116-optimization-full-integration.log`、`/tmp/trd116-r020-{before,seams}.log`，均仅本机可用。

**整体边界：** 最新 release 仍 `af5e06dca7`；对最终 delivery 只读 `merge-tree` 有22个内容冲突（10个 locales），未解决或验证组合，日志 `/tmp/trd116-optimization-merge.txt`。#3337 仍 OPEN，当前 head `a54b8489ff` 未集成，实际继承祖先仍 `58669046a4`；本轮只处理116新增消费者。未运行真实浏览器、真实钱包签名、广播、keeper、部署，未修改 Linear 或发布 review 评论。局部优化通过不解除 R017／R039／R044，也不代表可转 Ready／可合并。

**交付收尾：** development 已推 `my-gmx/solana-pools-v3-trd-116`，delivery 已推 `origin/codex/solana-pools-release-trd-116`，同一 Draft #3407 head 已核对为 `17786d9a38`，正文已更新本次行为、实际验证与限制。最后一次观察 reviews=0、该新 head 的 checks 尚未列出；没有把旧 head 的 Pages SUCCESS 或新预览当作当前功能验收。任务 development／delivery binding 和 note 已接续，不新增 PR 或重写历史。

**文档检查：** 本次三文档检查仍200项既有诊断（142 missing-heading-anchor／58 unsupported-link-syntax）。新增实施标题及指向它的链接无诊断；变更行中原 R048 表格链接仍因显式 HTML anchor 被工具标记，已核对 `id="r048"` 唯一且目标存在。没有新增同类显式锚点或改检查器；定向链接／编号／diff检查通过，不宣称全篇绿色。


<a id="round19-20261203"></a>

## 第十九轮：优化后的维护性、复用与最小设计深度 Review（2026-12-03）

**结论：本轮没有新增必须修改的问题，也没有证据要求重新拆分整体架构；整 PR 仍为关键证据不足（BLOCKED）。** 用户指定使用 gmx-pr-self-review，重点审维护性、简洁性、架构与已有流程复用；已创建并执行对应目标。R001–R048和既有跳过项用于去重，下一新编号保持R049。没有把已修复问题或开放证据缺口改名重报，也没有将可选品味升级为合并阻断。

**对象与来源：** 实际审查目录为既有delivery，HEAD `17786d9a386bae7ac82738683d746afd704774e9`、tree `d5d83713b8fa2835f85e4ed574632e6469c3ec05`；开始和结束均clean，业务内容未改。排除实际继承的#3337祖先 `58669046a411351e06c2c25af3d25a6490408553`，不把最新#3337 `a54b8489ff`未集成部分当116实现。116增量37条commit本地验签全部G。实时Linear正文／关系／唯一评论未变，updatedAt仍 `2026-12-02T02:40:12.691Z`，七条AC、TRD-269拆分及Earn既有延期边界沿用。

PR接口返回base `ad09005b59`；独立fetch和`ls-remote origin refs/heads/release`确认实际release分支为 `af5e06dca76610408fcc06944901df1224a23f6e`。本轮集成预演明确使用后者：`merge-tree --write-tree HEAD origin/release`仍22处内容冲突，含10个locales；未修改worktree、解冲突或验证最终组合，不把旧PR字段或Pages成功当作最新release集成证据。#3407保持Draft／CONFLICTING，无正式review或inline意见，当前head上的两项Pages状态SUCCESS，未核验其完整交互或生产部署。

**本轮实际应用的品味来源：** 重读[#3193原始总评](https://github.com/gmx-io/gmx-interface/pull/3193#pullrequestreview-5789044554)关于复制mapper、无消费者机制和复述实现测试的裁剪；同时复核#3201的[setter保留旧状态](https://github.com/gmx-io/gmx-interface/pull/3201#discussion_r4483355226)、[无区分力null-key测试](https://github.com/gmx-io/gmx-interface/pull/3201#discussion_r4483355273)、[EVM identity回归](https://github.com/gmx-io/gmx-interface/pull/3201#discussion_r4519631690)。本次没有再建议建设通用交易框架、按controller行数拆helper，或删掉有效生命周期测试；这些来源要求先证明总维护面减少和旧消费者保护，而不是只数删行。

| 经验／规范 | 当前触发路径 | 最终消费者／外部效果 | 证据与结论 |
| --- | --- | --- | --- |
| RL-01／architecture：单一owner、真实复用 | provider qualified余额→token merger→controller；估值→后置数量合并 | fields／Max／review／confirm，四类GM/GLV余额 | 已保护：R048第二路读取已删除；当前wallet、pool hook和controller正式回归通过。没有重新把LP/staking与collateral源合并 |
| RL-02/03：集合相同不等于错误作用域可以丢失 | quote所需市场→VI地址筛选／coverage守卫 | 当前quote、error、isLoading及min-output params | 已保护／可选：最终Set副本54组对照通过；账户缺失／解码失败时仍保留requiredMarkets。只支持小整理，不证明完整页面性能 |
| RL-04/05：异步事实和身份约束不能靠删层消除 | sender→strict pending→restore／keeper→execution floor→读取 | 部分准备事实、防重复、旧结果撤销与终态反馈 | 已保护／部分未闭合：sender、tracker、floor、wallet正式回归通过；R045/R047不重开，R017真实keeper恢复责任仍未闭合 |
| RL-06/07：共享口径要到达全部分支 | GM/GLV价格、capacity／composition、wallet＋staking汇总 | CAP／Buyable、份额估值、余额与spendable | 已保护：真实WASM／composition、EVM capacity／GLV helper、共享selector通过。价格政策／单位／零cap区别保留，不按相似公式硬合并 |
| RL-05/07：目标身份与集成证据分别成立 | 实际head／锁／WASM→定向测试→release预演 | 本轮维护性结论与整体就绪 | 局部已保护／组合未闭合：正式16文件126项；scratch1项含54组；release22冲突及R017/R039/R044仍开放 |

**经过对照的唯一小型精简：** `useGmsolLiquidityQuote.ts:33–72`对主市场、可选Shift目标和GLV成员维护两份集合表达式。临时同目录副本在现有memo返回一份`Set<string>`，由VI筛选与价格覆盖守卫共同消费；身份memo仍只依赖accounts／market／GLV／target／glvAccounts，报价仍依赖完整input。不改sender、builder、floor、请求key或刷新策略，不新增抽象。格式化后原113行、副本109行，净少4行；维护收益是未来扩展依赖市场时少维护一份策略，不是已测性能提升。归入R020可选后续，未实施业务修改，不新编号。

对照使用真实quote hooks、各自独立的SWR cache和snapshot tracker、固定SDK/WASM及捕获账户；仅控制pool context／selector／wallet和VI读取边界。6类输入（空、GM存入／取出、GLV存入／取出、兼容GM Shift）×9种来源条件（健康、主市场缺价、无关缺价、VI失败、账户加载、GLV缺失、GLV成员缺价、Shift目标缺价、账户解码失败）共54组，完整比较quote含params／minimum、error和isLoading，5条健康非空路径均产生真实quote。不是54个独立永久测试，也没有构造新的链上请求或钱包签名。早期harness把两个模块的独立tracker放进同一SWR key，使一个fetcher被dedupe而另一tracker未初始化；改为独立cache后比较，未把该测试隔离错误报成生产缺陷。最终保留Set的副本复验通过，避免用数组includes替代原先Set筛选而混入无必要的计算复杂度变化。

**评估后保留的结构：**

- R032 render-prop将Solana配置函数穿过现有lazy边界，删除它需要调整共享路由契约；没有证据支持本轮为一层转发增加全局配置接口。
- R034 controller纯推导可按动作阅读，但抽成多个只回传对象的helper不会自动减少维护面；输入清理分别对应operation、支付币、市场、成功和准备资金ack，不能机械合并成会漏清或多清的统一effect。
- 独立simulator避免simulate调用累积可变余额；逐GLV compose保留来源失败隔离。WASM价格、容量和quote虽读取同类账户，各自的调用／单位／可变状态契约不同，不建议引入全局simulator cache或统一成EVM公式。
- strict storage保护pending与持久化floor，通用吞异常Storage不能替代；preview、plan validator、签名前模拟、钱包返回检查和签后模拟各保护不同边界。共享wallet校验、解码、费用／rent、mainnet、RPC／expiry原语已复用，不因还有多个步骤就判断重复。
- sender的owner锁、runtime busy、共享wallet gate与durable pending分别约束调用重入、同owner运行态、跨交易入口提示框和广播后重复请求；当前范围未证明删除其中一个仍覆盖全部直接入口。未将防御性检查作为无消费者代码删除。
- holdings的派生balance、几个兼容字段、局部断言和小常量别名已在历史轮次列作观察，当前无新增影响证据，不另编号、不顺带扩大类型或公共模块重构。

| 值／读取方 | 状态转换 | 本轮证据及边界 |
| --- | --- | --- |
| quote／price guard／VI | 空→就绪、主／成员／目标缺价、无关缺价、加载／RPC／解码失败 | scratch比较完整quote params／错误／loading；各动作min-output由真实WASM生成。未验证最终副本的真实页面或生产RPC |
| wallet／staking／shared totals | 读取失败／恢复、owner切换、已知floor后迟到快照、卸载后refresh | 当前正式wallet／holdings／snapshot／pool／selector suites通过，真实provider全组合沿用同head上R048实施证据，不冒充本轮重跑 |
| controller／pending／keeper | review后来源或意图失效、拒签、部分prepare、未知／成功事实、trusted terminal | 当前正式controller／sender／tracker suites通过；没有新浏览器、真实签名、广播或keeper执行，R017保留 |
| 共享／EVM调用方 | 路由／链切换、capacity／GLV默认价格政策、订单sender兼容 | 当前MainRoutes、depositCapacity、GLV helper、订单hook、共享selector通过；最新release冲突组合未验证 |

| TRD-116 AC | 本轮判断 |
| --- | --- |
| 1 浏览／直达／支持存取 | 路由和controller／真实WASM回归通过；最终用户存取不因离线通过而验收 |
| 2 当前估值／composition／capacity／rebalance | 正式WASM、composition、capacity／GLV回归通过；未修改现行公式或声明新性能收益 |
| 3 wallet＋staking、不双计且不混作spendable | holdings／pool／selector回归通过；controller继续消费walletBalance |
| 4 预览／fee／SOL/rent／收到资产及刷新 | sender／WASM／controller证据保留；R044展示和确认策略、真实到账仍未闭合 |
| 5 身份／pending／拒签／失败 | 当前生命周期相关suite通过；R017 owner-close／keeper恢复仍待补证 |
| 6 GLV真实历史 | 本轮glvPriceSnapshots正式suite通过，源码分页／时间／精度／missing处理复核；未重新请求线上SQD |
| 7 导航与EVM兼容 | 路由与共享／EVM相关suite通过；Earn沿用延期边界，release最终组合未验证 |

**验证与恢复：** 正式isolated先11文件80项，再兼容3文件40项，再共享GLV1文件1项和isolated selector1文件5项，合计16文件126项。shared命令只收集GLV文件，selector随后按真实isolated归属补跑，没有把未收集项算通过。scratch为1个it内54组；早期数组副本app TypeScript通过，最终Set副本定向ESLint零warning、格式和对照通过，未另做副本build。生产源码未变，现有同head的两目录types／lint／build证据仍有效；本轮没有重复构建或执行全量。

本机证据目录`/tmp/trd116-review-20261203/`保存focused、compat-isolated、compat-shared、selector、quote-set-alternative、prototype-types／lint、release-merge日志及两个临时副本；它是本机审查辅助，不是永久可移植依赖。两个临时源码已精确移除，delivery恢复clean，HEAD/tree未变。知识只接续个人基础的本表和issue，未新增通用规则、业务提交、PR评论、Linear写入、reviewer请求或部署；按现有授权签名提交并推my-gmx。保持Draft和BLOCKED，不将没有新finding解释为需求验收或可合并。


<a id="quote-scope-optimization-20261203"></a>

## R020 所需市场集合精简实施与定向复审（2026-12-03）

用户明确要求实施前述可选优化。**该项已完成，本次delta定向复审通过，整PR仍关键证据不足。** 不重开原R020、不新编号。生产仅修改`useGmsolLiquidityQuote.ts`：在原VI memo内推导一次主市场／Shift目标／GLV成员的Set，同时提供给账户筛选和price coverage守卫。缺accounts／market和VI解码异常仍返回requiredMarkets；保留原有身份依赖、报价memo、inventory key、floor及错误优先级，无新helper／cache／公共接口／产品文案。格式化后17增21删，113→109行；减少重复策略，无页面性能提升结论。

**版本和现场：** development `e18c399b14`→签名提交`0dae8669b8fa032be593b39a6e8c0eee48e30146`；原顺序精确签名cherry-pick至delivery `17786d9a38`→`61428163e46585c067e6f3404bbc56a5abf5b11f`。两个新commit验签有效，最终完整tree同为`4c7bb6bb823b43eafb9da7765e18896588836b82`，116相对固定#3337祖先之后38条commit本地验签全部G。开发8个既有无关dirty文件逐文件SHA256核对未变，未暂存或带入delivery；交付最终clean。SDK/WASM、依赖锁、Vite及类型配置相同且未改，不升级#3337。

| 经验／规范 | 当前触发路径 | 最终消费者／外部效果 | 证据和结论 |
| --- | --- | --- | --- |
| RL-01：收敛实际重复策略、避免转发抽象 | 一份requiredMarkets→VI筛选与price coverage | 查询范围和报价资格 | 已保护：两个消费者同源，不新增module/helper；只减少本hook维护面 |
| RL-02/03：局部来源失败保持正确作用域 | 缺accounts／解码失败／主与成员与目标缺价 | error／quote／loading，controller ready与confirm | 已保护：两目录实际新hook对照旧hook各54组一致，成员／目标及无关缺价区别保留；controller源码仍以preview.error限制资格 |
| RL-04/05/07：不撤销生命周期边界，验证真实交付 | 原身份memo／floor→quote→controller；开发→交付 | min-output params、加载／错误与历史保护 | 已保护：两目录正式3文件37项＋scratch1项54组通过，tree相同；整体release组合与真实链上验收未闭合 |

**验证：** development和delivery分别执行4个Vitest文件38项（3个正式文件37项：controller、pool data、真实GLV/WASM；另1个scratch内54组新旧对照）。scratch直接比较修改后的生产hook与临时保存的旧hook，使用独立SWR cache和固定WASM；5条健康非空路径生成真实报价，覆盖6类输入×9种来源条件，完整比较quote params/minimum、错误和loading。两目录`yarn tscheck`（app＋landing）、目标文件ESLint零warning、Prettier和diff检查通过。scratch及旧hook副本均备份到本机`/tmp/trd116-quote-opt-20261203/`并精确移除，不提交永久测试或新fixture；该局部整理不新增行为，复用既有正式保护，避免给4行净精简增加长期测试体积。

本轮没有全量测试、新production build、浏览器／真实钱包／签名广播／keeper／部署验收。没有导入、依赖、静态资源或构建配置变更，旧build仅属历史证据，不称新head构建通过。刷新TRD-116后正文／关系仍不变；#3337最新head仍`a54b8489ff`、本线固定继承`58669046a4`。实际release `af5e06dca7`的最终delivery只读merge-tree仍22内容冲突，未解冲突或验证组合；R017／R039／R044保持开放，与本局部优化分开判断。development推my-gmx、delivery快进推origin并更新同Draft #3407；任务binding／note和个人基础知识接续，不改Linear、不发review评论／请求或转Ready。

## Controller Local Optimization 20261203

**结论：用户确认的三项局部优化已实施，新旧行为定向对照通过；本次 delta 无新增必须修改的问题，整 PR 仍关键证据不足。** 接续 R034，不另建 finding。只改 `GmsolLiquidityController.tsx` 和已有 `liquidityFormAmounts.ts`，不引入新文件、hook、状态或公共表单框架。

1. 输出／费用映射归入现有金额模块的 `getGmsolLiquidityQuoteAmounts`，显式处理五种 quote kind，复用 native token 配置。保留缺 LP 时费用仍可展示、同 mint 合并、未知 minimum 不当作零、SOL 接收选择及缺目标的原行为；原 `getGmsolDepositAmounts` 不变。
2. review、close、confirm 和准备恢复 ack 在 controller 内使用局部具名 handler。保留所有原 guard、intent/session 快照、迟到结果保护、提交调用、输入清理和 callback 可用条件；ack 的局部 guard 只约束其原可用条件。没有 `useCallback` 或依赖变化。
3. 按原表达式先推导 `displayError`／`displayStage`，最终 form state 只组装字段；错误优先级、终态／review 取舍不变。输入 builder、各处清理 effect、quote 来源和 sender／pending 生命周期均保留。

controller 547→519行，金额模块32→112行；两个生产文件164增112删，**净增52行**。收益是消除 controller 内嵌的长映射与回调、明确纯推导归属，不是总代码缩减或性能改进。输入抽取及清理合并会扩大生命周期参数与维护面，仍不实施。已有 #3193 对无消费者 mapper／包装及复述实现测试的裁剪，不应被解释为所有纯函数都不得抽取；本次已有模块与真实 form 消费者，不新增框架或永久测试体积。

| 经验／规范 | 当前触发路径 | 最终消费者／外部效果 | 证据与结论 |
| --- | --- | --- | --- |
| RL-01／architecture：现有 owner 与最小充分拆分 | quote→已有金额模块→form outputs／fees | review 收到资产、minimum 和费用展示 | 已保护：9,000组旧表达式对照，另用独立18／8／5数量锚点；缺 LP 仍保留费用，未知 minimum 不清零。无新模块或运行时反向依赖 |
| RL-04/05：异步身份、部分准备事实和状态清理分别保护 | review prepare→intent/session/mounted→prepared；pending ack→清理 | 迟到结果不可恢复旧 review、不得丢准备资金身份或误发交易 | 已保护：12组迟到成功／失败和8组有／无签名、native／non-native ack对照；96组完整 form 状态对照。原 controller 14项回放与当前均通过，未合并清理 effect |
| RL-05/07：旧行为对照不等于全部验收，验证实际交付身份 | 原开发签名提交→精确 delivery→类型／构建 | 同Draft代码与局部结论，release组合另计 | 局部已保护：两边同tree、正式46项与临时19项；目标目录分别检查。R017／R039／R044和release22冲突仍未闭合 |

**版本：** 开发 `78c99753bfc981e0c57ddcdb56c742a2d2325e41` 精确签名 cherry-pick 为交付 `72ccf962a51d8c1400a7cb07085f02424f938ceb`，完整 tree 均为 `39c0892e52116827db5d07c42685b6b14e0b3773`。两条新提交及固定前置之后39条116增量提交验签全 G；开发8个既有无关 dirty 文件 SHA256 未变，不混入本次提交。临时源码归档后移除，delivery clean。

**验证：** 两目录各4个正式文件46项（controller14、金额4、固定真实GLV/WASM15、sender13），另3个临时文件19项：原controller回放14、映射对照2、完整controller对照3。临时探针覆盖9,000组输出／费用、96组完整表单状态、12组异步迟到、8组准备恢复确认；既比较旧实现，也保留独立金额锚点。开发首次组合为64项，追加ack对照后重跑该scratch3项；交付最终一次7文件65项全通过，不把探针组合数写成it数量。机械对照确认handler前缀／review-close-confirm主体／展示错误与阶段表达式未改变。临时fixture在首次交付types中有类型错误，归档并移除后针对正式源码重验，不以Vitest通过替代tscheck。两目录app/landing类型、两文件ESLint零warning、Prettier和diff通过，生产app分别构建成功；既有依赖注解、locale import、Sass／Browserslist／chunk警告仍存在。证据与临时源码留本机 `/tmp/trd116-controller-opt-20261203/`，不提交重复测试或原实现副本。

**范围边界：** TRD-116已刷新，正文／关系无变化；固定继承#3337 `58669046a4`不变，开放上游最新仍`a54b8489ff`。实际release更新为`23cc1c4048be293e896cdf34e21b0cf6fc816525`，最终head只读merge-tree仍22内容冲突，未解冲突或验证组合。R017／R039／R044继续开放，无全量测试、新浏览器／真实钱包签名、广播、keeper或部署验收。开发推my-gmx、交付推origin并更新同Draft #3407；个人基础只记录知识，不转Ready、不请求reviewer、不改Linear或发送外部评论。

**收尾核对：** 远端Draft head已确认`72ccf962a5`，最后观察Pages检查仍IN_PROGRESS，不声称CI绿色。development／delivery binding与note接续。两份知识文档链接检查有179项既有语法／锚点诊断（119 missing-heading-anchor／60 unsupported-link-syntax），本次新增或修改行无诊断，新标题唯一且目标链接有效；diff检查通过，不称全篇链接检查通过。个人基础单独签名提交并推my-gmx，不将这些记录混入业务PR。
