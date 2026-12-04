# TRD-158 / PR #3424 深度自检问题记录

历史审查结论（修复前 head `9515816dec`）：**需修改（NEEDS CHANGES）**。R001是本单账户成本AC尚未闭合的边界，R008是新增不足错误在最终诊断消费者丢证据。本轮没有证实本增量造成资金丢失、重复广播或重复包装；这不是安全证明或整单验收完成。

## 逐项决策与修复（2026-12-04）

用户授权按真实性、实际影响、PR范围、实施条件和收益逐项取舍，优先正确性、简明结构和审查可读性。本节为当前执行结果入口，下方四轮review保留原版本证据；候选通过不再冒充正式修复。原开发线为`solana-sol-sufficiency-trd-158`，修复前head `9515816dec`；实时Linear正文/两评论及PR head/base未变化。普通单Agent执行，没有上游合并、Linear修改或真实钱包操作。

| ID | 核验：真实性、影响与范围 | 决策及收益 |
| --- | --- | --- |
| R001 | 成立；合法空System ATA的预资助未抵rent，足额动作误拦；虽为继承上界，本单AC明确要求实际成本。 | 修复：只对后续未准备、空数据/space0、不可执行的System ATA抵扣现有lamports，最多抵其rent；每地址一次。保留keeper/wrap/钱包floor。 |
| R002 | 成立；旧快照会令Max变保守，最终逐签模拟仍权威；新Max路径范围内，非安全阻断。 | 跳过slot单调改造：完整解决需通用账户读取保留context并按来源维护floor，超出局部收益。R005消除重复快照，但不声称解决RPC旧slot响应。 |
| R003 | 当前固定协议支持路径未证可达；构造任意日志不足以证明当前bug。 | 跳过，保留程序调用栈归因与反例。 |
| R004 | 已反证；owner key隔离且无keepPreviousData。 | 跳过，不添加重复owner防护。 |
| R005 | 成立；新增轮询与余额读取同批ATA，重复请求和状态责任；属本PR。 | 优化：余额读取同时返回初始化事实，既有hook单一SWR投影给余额/Max；保留全部配置币与缺失=0。user PDA单独domain读取/key工厂，不让其失败撤销余额。 |
| R006 | 成立的是简单透传用例和重复arrange/assert；比例不能证明资金测试冗余，属本PR测试增量。 | 局部优化：随R005移除prepared-wallet suite；成本案例表驱动；分类原因并入既有表；R008扩展既有阶段矩阵。保留资金/unknown/恢复/decoder保护，不按行数机械裁剪。最终增量593行测试/420行TS生产代码，仍超预算；继续压缩的收益不足，保留此质量偏离，不称规范全通过。 |
| R007 | 成立；两处新增3位置参数不符合现行规范，属本PR。 | 修复为对象参数；日志读取保留已知fee/rent短路，避免为结构整理增加失败等待。 |
| R008 | 成立；原始错误存在却未进入debug/metrics；预算拒绝无数值，属于本单诊断AC。 | 修复：不足错误在ErrorLike.data放有界bigint/cycle安全诊断；显式保留Error的message/cause，classifier调试消费同份数据。全局parser/EVM不改。 |
| R009 | 未证实为当前builder独立无谓阻断；later独有escrow确实需要读。 | 跳过；保留签名前fresh/floor读取，不用缓存替代。 |
| R010 | 是真实验证边界，非实现bug。 | 保留：不以离线验证冒充实链余额竞态、精确耗尽或failed-chain整页恢复；release依赖/CI仍单列。 |
| R011 | 成立；重复已有System ID字面量，属本PR。 | 改用现有具名常量，生产与测试同源。 |
| R012 | 重复RPC调用和接口冗余成立；实网瞬时null频率未证实，旧403不可沿用。 | 部分优化：已有helper增加可选caller RPC，默认行为不变；日志读取只返回logs；调用方组装failure；abort统一。保留fee/rent短路，不新增重试或诊断框架。 |
| R013 | 双写成立，未证当前功能bug；本PR新增状态，维护收益明确。 | 删除重复枚举，insufficientSol必填boolean；准备效果与不足原因各自展示，unknown仍清零。 |
| R014 | 成立；正文混入环境/排障过程、重叠计数，属本PR交付质量。 | 按本次修复授权精简同一Draft PR正文，保留依赖、真实定向验证和覆盖边界；不发评论/改状态。 |
| R015 | 重复max推导成立；新增重复在本PR。 | 一次bigMath.max供读取floor与返回值共用，低成本且语义更直接。 |
| R016 | 三处成本规则成立，属本PR新增反向扣减及必要validator契约。 | 单一每项准备成本函数、判别联合、局部prepare；新增准备种类不再同步加/减策略。 |
| R017 | 双字段、死fallback和错误手写成立，属本PR改动路径。 | 以failure存在表达失败，复用既有错误工厂；无准备时仍不误判prepared。 |
| R018 | 借rent表达其他数据就绪、无效默认/单调用包装成立，属本PR。 | 明确rent/token事实/user各自就绪和错误，删除包装及hasUser默认；未知market保留两mint上界。 |
| R019 | 成立；源码文档混入阶段性交付/矩阵且重复，属本PR。 | README保留长期不变量，删除工单和验收矩阵；既有个人issue保留验收证据，PR保持简短。 |

当前业务修复为签名提交 `fc20bccffba9b86882da41e93bc64e2ef1c0b8b6`，在原开发线追加，保留原三条提交及顺序。12项完成修复/优化，R006/R012两项部分优化，R002/R003/R004/R009四项跳过，R010作为验证边界保留。R002接受保守Max，R012不新增无实网频率证据的重试；跳过不是判定这些现象绝不存在。

最终组合复审按职责、交易完整性、双向guard、值与单位、多处显示五个方向核对：准备成本加/减同源；ATA抵扣仅后续尚未准备且合法空System账户、去重并封顶；fresh/minContextSlot与逐签模拟保留；失败诊断取不到仍为已确认失败；unknown不显示确定不足；准备/WSOL事实与失败原因同时存在；余额读取保留全部配置币、缺失=0及owner隔离；user查询失败不撤销余额；共享EVM Max/全局parser/SDK生产逻辑不改。复查删掉的字段/helper无残余消费者，最终业务目录干净。

验证结果：

- **14文件445/445定向Vitest通过**。真实固定WASM/本地签名的sender回归覆盖预资助escrow：完整剩余预算50,109,880 lamports，预资助650,240，实际需49,459,640；exact到达首签回调、少1 lamport首签前阻断、均不广播。成本表另核封顶、重复地址、已准备、不可执行/空数据资格与失败不归零。
- R008扩展既有simulation/preflight/confirmation阶段矩阵，实际parser与debug消费到System transfer日志及原始错误。预算拒绝携带两个bigint数值；独立生产Metrics.pushError sink探针1/1通过，bigint/循环/超长诊断有界（8192字符）。只保证诊断字符串有界，不把截断字符串声明为可解析JSON。
- 实际余额fetcher/hook/Provider/Max整合探针1/1通过：同快照仅一次全配置ATA批读、零余额已初始化与缺失区分、user与balance错误各按用途降级并恢复。
- 原缺陷反证：临时恢复原sender/cost实现使R001在目标exact断言失败；恢复原errors实现使R008三阶段诊断断言失败；均恢复正式字节后再检查。不用仅mock调用证明修复。
- `NODE_OPTIONS=--max-old-space-size=8192 yarn build-sdk`、`yarn tscheck`（主项目与landing）、生产`yarn build`通过；生产构建有既有大chunk提示。最终精确TS文件Prettier/ESLint零warning，`git diff --check`通过。证据在业务目录忽略路径`.local/trd158-review/repair-*`；scratch不进入提交。未跑全仓测试、未重做实链/浏览器验收。

**R006保留的质量偏离：** 相对`5ef58eead9`，TS新增593行测试/420行生产代码，约1.41倍（修复前475/296约1.60倍；只计新增，不拿locale或README充生产预算）。已删除40行prepared-wallet suite，成本与分类合表，回归复用原fixture/stage矩阵；本次为真实资金边界、错误出口、初始化事实迁移增加必要覆盖及类型fixture适配。上游feature预算仍未达标，不能以比例下降说已满足规范；继续裁掉资金、decoder、unknown/持久化恢复保护收益不足，本轮明确跳过。**融合复审仍为需修改（NEEDS CHANGES，仅剩R006预算质量偏离）；R001/R008功能阻断已修复。** 这是用户逐项取舍要求下的有限收尾，不等于关闭全部历史问题或release可合入。

本次findings/issue的16个本地链接检查通过；经验文档29个既有失效锚点逐行核对未改，无新增链接诊断，`git diff --check`通过。

R014已将同一Draft PR正文压缩为问题/行为、依赖、当前验证与边界，删掉个人路径、钱包操作时间线、重复计数和已移除README矩阵引用。业务推送origin、个人知识独立推送my-gmx；不修改Linear、不评论、不转Ready、不请求reviewer、不合并。#3337仍open，release重定向、组合复验及对应CI继续待前置收敛。

## 对象与范围

- 审查日期：2026-12-04；风险 T3（签名前资金预算、发送失败归因及持久化恢复）。
- PR：[#3424](https://github.com/gmx-io/gmx-interface/pull/3424)，head `9515816dec78a6d36bc3f1bb17016d8ce437ae8a`。
- 基线：[#3337](https://github.com/gmx-io/gmx-interface/pull/3337) 来源分支 `solana-trading-integration-trd-72` / `5ef58eead94b8085306e42351d03b7ebbfc8da1a`。只将增量引入或改变的行为归入本 PR；继承代码只追真实消费者和依赖，不重复登记 #3337 独有问题。
- 需求：TRD-158，Linear updatedAt `2026-12-03T14:54:00.592Z`；本轮重新读取正文与全部两条评论。五项残余范围为指定文案、发送后及 pending 的可信 SOL 归因、准备与 WSOL 恢复同时反馈、实际账户/费用边界、相关回归与组合矩阵。
- GitHub #3424 当次无人工 review / 行内评论；已有三条本地业务提交和历史验收记录仍作为已处理问题的去重依据，不把已修 bigint 问题重新报成开放问题。
- 本轮只读审查、离线受控探针及文档记录；不自动修业务，不发布 PR/Linear 评论，不改变 PR 状态，不操作真实钱包。

## 问题表及去重规则

以下是修复前 `9515816dec` 的历史问题表；当前决定、修复及残余以本文开头“逐项决策与修复”为准。

每个根因一个稳定编号；补充边界、反证或修复复验更新原行，禁止换说法重复编号。状态：待验证 / 已证实 / 已反证 / 基线继承排除 / 证据缺口 / 已修复。功能、安全、规范、维护建议及验证缺口分开，不把偏好升级为 bug。

| ID | 优先级/类别 | 状态 | 根因、触发与用户影响 | 位置/证据 | 最小建议及去重说明 |
| --- | --- | --- | --- | --- | --- |
| R001 | P2 / 需求残余、费用边界 | 已证实 | 后续要初始化的空 System-owned ATA 若已转入 lamports，ATA 程序只补 rent 差额；新 helper 仅区分完整初始化/未初始化，仍硬留完整 rent。合法原子三单计划模拟后余额 49,459,640，真实剩余需要同值，却因按 50,109,880 预留而首签前报不足。 | `accountPreparationCosts.ts:45`；合法 WASM 计划的首签探针失败，已初始化同地址对照可到签名。关联 #3195 历史仅用于挑边界，不重复报告其余额解码问题。 | 对可安全初始化的空 System 账户计算已资助 lamports 的 rent credit，上限为对应 rent，未知/无效不抵扣；保留 keeper、wrap 及钱包下限。它是 #3337 已有上界模型在本 PR“实际所需账户成本”AC中的未闭合残余，不称本 PR 新引入资金损失。 |
| R002 | P3 / advisory Max 一致性 | 已证实、非阻断建议 | 新 prepared-wallet 读取丢 slot，较旧“账户缺失”响应可覆盖较新“已存在”：1 SOL 样本 Max 976,555,560→972,477,000 lamports。 | `preparedWalletAccounts.ts:19`、provider SWR；真实 fetcher/Provider/SWR/Max 函数受控探针，200→100响应。 | Max 明确允许缓存保守，sender仍模拟，因此不作为签名安全或需求阻断。若收敛一致性，应在原读取 owner 保留scope/slot并按确认floor读取，不建设独立全局缓存；不可把普通 poll 提升为全来源floor。 |
| R003 | 排除 / 错误归因假设 | 受支持链路未证实，排除正式 finding | 任意日志可构造“顶层捕获 System CPI 不足后因另一原因失败”，但固定协议支持的 prepare/create/close 路径对应 System transfer/ATA CPI 用 `?` 传播；找到的 catch 在 keeper execute，非本 sender 签名动作。 | `transactionFailure.ts:24`；固定 `7fe40082` 的 user/order/execution_fee/token 读取。 | 不用不可达日志报当前 bug；保留程序边界日志测试及 future-helper 消费边界。 |
| R004 | 排除 / owner 切换假设 | 已反证 | 怀疑 prepared-wallet SWR 跨 owner 保留旧数据；实际本项目 `SWRConfigProp` 没启用 keepPreviousData，key 已含 owner。 | `src/App/swrConfig.tsx`、provider:188。 | 不把旧 GMTrade 的 keepPreviousData 教训机械套到此项目；仍单独检查同 owner 的 slot 问题 R002。 |
| R005 | P3 / 维护、数据owner重复 | 已证实、非阻断建议（第三轮已做余额事实差分） | prepared-wallet 每次轮询独立派生/读取45个Classic mint ATA，加user共46账户，实际可用抵押mint仅7个。**第二轮补充：** 既有 `fetchSolanaBalances`（`useGmsolWalletBalances`，同owner、同`GMSOL_TOKENS`、同ATA派生）已在同一全局`refreshInterval`下读取这些ATA，只是把“缺失”折叠为`0n`；新SWR对同批账户形成第二套请求、快照、错误与刷新责任，key还以内联字面量出现在query、`onConfirmed` mutate与测试三处，旁边已有`getSolanaBalancesKey`工厂模式。 | `preparedWalletAccounts.ts:12`；`lib/solana/balances.ts:66-101`；Provider `:166`、`:189`；静态配置枚举45/7。 | 优先在现有余额owner保留“ATA已初始化”事实，由Max消费，删除第二次全量ATA轮询；user PDA仍属domain协议读取，不让generic balances依赖GMSOL布局，不因user查询失败撤销无关余额。不能改变余额“缺失=0”的展示语义。若坚持独立读取，至少收窄到抵押mint并提key工厂。依据RL-01“共享hook不等于单一数据owner”及“SWR刷新key逐层对照”。不套用到#3195“钱包资产列表应读全部币”。 |
| R006 | P3 / 明确测试规范、质量 | 已证实，待精简（第三轮表驱动候选已运行） | 功能增量新增475行测试、296行TS生产代码，约1.60倍；整单不是可豁免预算的纯math/codec模块。存在可合并案例及未满足volume门槛的单纯透传检查。 | numstat；`preparedWalletAccounts.spec.ts`、classifier和sender新增cases，具体命名见下文。 | 精简组织、移出不准入案例，不按比率删除gated资金保护。未证明所有475行必要，也未形成可无损删除全部179行的补丁；第三轮仅证实account costs可由76行/5个it整理为65行/2个it，保留原六组输入及结果断言。 |
| R007 | P3 / 明确编码规范 | 已证实 | 新增 `getGmsolRemainingSolCosts(costs, currentIndex, minContextSlot)`、`fetchSolanaTransactionFailure(rpc, signature, error)` 使用三个位置参数，未遵循3+参数采用object的现行规范。 | `accountPreparationCosts.ts:19`、`transactionFailure.ts:45`；code-guidelines “Object Parameters for 3+ Arguments”。 | 局部改object参数及既有调用；不用扩展为全仓库重构或偏好争议。 |
| R008 | P2 / 诊断AC、真实消费者 | 已证实，需修改 | 新typed不足错误保存原始error/logs，但classifier只取顶层message；遥测parseError最多depth1且不读transactionFailure。外层transaction wrapper→不足错误→原始RPC错误多一层后，最终调试/遥测丢掉原始preflight原因和System transfer证据。 | `errors.ts:7` → classifier:33、`Metrics.pushError:258` / `sendTxnErrorMetric:1039`；真实sender与生产parser/metrics探针。 | 在现有Solana错误边界把有界、可序列化诊断接入ErrorLike.data等已被消费的契约；保留用户主文案，不全局扩大EVM parser深度，不只留无人读取字段。**第二轮补充边界：** 签名前剩余预算拒绝`sendOrderTransactions.ts:190`仍`new GmsolInsufficientSolError()`无参，postWallet/reserve数值完全不进入任何诊断；同一修复应一并携带有界数值，不另开编号。 |
| R009 | 排除 / 冗余读取假设 | 未证实为独立功能问题 | helper读取later preparations，即使部分已由current准备；固定WASM普通单动作样本均单交易，真实附带单两步需要读独有escrow，未发现可独立报告的常见无谓阻断。 | 纯/双币种×5 kinds×有/无LUT实际plan形状探针。 | 不把人为重复ATA用例推广成当前builder普遍冗余；数据范围建议归R005。 |
| R010 | 验证边界 | 明确保留，不算缺陷 | 本轮未重新实链制造余额竞态、精确lamport耗尽、failed-chain signed-pending整页重载或穷举市场/钱包；release重定向及必需CI未发生。 | 仅离线review；既有真实样本与四场景用户反馈见issue。 | 受控故障/存储恢复不等于真实网络/keeper/整页恢复；不得关闭全部AC或称release就绪。 |

| R011 | P3 / 明确规范、已具名常量 | 已证实 | `isSolanaInsufficientFunds`用字面量`"11111111111111111111111111111111"`判断System program，测试也另写一份；同目录`lib/solana/balances.ts`已从`config/gmsol/program`导入`SOLANA_SYSTEM_PROGRAM_ID`，依赖方向已有先例。 | `transactionFailure.ts:31`、`__tests__/transactionFailure.spec.ts:5`、`balances.ts:14`。 | 改用现有具名常量，测试同源导入；不新建常量文件。依据RL-01“已具名的上限没有被写成字面量”。 |
| R012 | P3 / 复用、归因韧性 | 重复调用已证实；瞬时null影响PLAUSIBLE | `fetchSolanaTransactionFailure`手写`getTransaction`(json/confirmed/v0)，与`lib/solana/rpc.ts`现有`fetchSolanaTransaction`参数逐项重复，却不复用其403→`SolanaRpcForbiddenError`区分；catch全吞，null回执单次即返回。确认状态后立即读历史在负载均衡节点上可能暂时null，则真实落链System转账不足只显示通用失败，且无遥测可区分“无日志”与“非SOL”。 | `transactionFailure.ts:47-64`、`rpc.ts:142-158`；`sendSignedTransaction.ts:166-168`、`pendingSubmission.ts:124-127`两消费者；sender测试默认`getTransaction: respond(null)`只证明verdict保留。**反证：** 2026-12-04只读探测`rpc.gmx.io/solana/{fallback,dev}`的`getTransaction`均HTTP200并返回本PR真实签名回执，旧3337“代理403”经验当前不成立，不升级为生产必然失败。 | 复用前须保持RPC身份：当前`fetchSolanaTransaction`固定取全局RPC，新函数用caller RPC。可给已有helper加默认全局RPC的显式参数，保留signal/timeout及403契约后再复用；catch仍须保留failed verdict。是否补短重试另作取舍，当前未证实实网null频率，不新增全局重试框架。**第四轮补充（同一根因的接口形状）：** `fetchSolanaTransactionFailure`把入参`error`原样回传，并在lib读取内嵌入“已是fee/rent不足就跳过”的归因短路；`waitForSolanaConfirmation`先构造`logs: null`占位再整体覆盖，并在try内外各调一次`lifetime.abort()`。复用已有helper时可一并收敛为只返回logs的读取（参数降为两个，同时消除R007中transactionFailure那一半），由调用方组装`{error, logs}`；abort移到try/finally之后统一处理，保留“resend停止后再读日志”的顺序。不另开编号。 |
| R013 | P3 / 状态建模、维护 | 已证实、非阻断建议（第三轮120组合差分通过） | 同一事实双写：`failure`枚举含`"insufficientSol"`，又新增可选`insufficientSol?: boolean`；UI用`insufficientSol && failure !== "insufficientSol"`互斥渲染，store在unknown分支须同时手动清两处（`failure=undefined`与`insufficientSol=false`）。该字段是类型中唯一`?:`，与其余显式`| undefined`字段风格不一致，初始状态构造处不赋值。 | `types.ts:14-15`、`classifyOrderFailure.ts:32,54`、`GmsolOrderNotificationStore.tsx:233-235`、`SolanaOrderStatusNotification.tsx:109,142`。 | 二选一保留单一来源：推荐保留必填`insufficientSol: boolean`、删除枚举成员，UI对其独立渲染一行，`prepared`/`paySetToWsol`语义不变；须保留unknown清零与准备+不足同时显示的现有回归。品味/维护建议，不称bug；第三轮真实classifier、通知DOM与wrapped recovery差分120组合一致，尚非已落地修复。 |
| R014 | P3 / PR表达规范 | 已证实 | PR正文约1,170词，包含个人环境（Kenny Chrome、Phantom、`localhost:3028`）、排障时间线（fixture精度首轮错误、早先重试过期、钱包余额快照），并列391/142/240/103/28多组重叠计数，reviewer难找出本PR新增行为与必需证据。 | PR #3424 body；本地[PR表达规范](linear-development-workflow.md#commit分支与-pr-表达规范)“不写个人环境”“不复述排障时间线”“Validation只列实际命令与结果”。 | 压缩为问题→行为→依赖、一组定向测试命令与结果、关键覆盖缺口；实链签名与矩阵细节留在issue记录。修改PR正文需Kenny交付指令，本轮不改。 |
| R015 | P3 / 维护、冗余派生 | 已证实，第四轮候选通过 | 同一函数内两次手写“simulation slot与floor取较大值”：新增的later读取floor与原返回值`minContextSlot`是同一个值，但用两种不同三元表达式各写一次；同文件已经可用`bigMath.max`。 | `sendOrderTransactions.ts:185`与`:193`（后者为继承行，前者为本PR新增重复）。 | 提取`const simulatedSlot = bigMath.max(simulation.context.slot, minContextSlot ?? 0n)`，供后续预算与返回值共用。行为不变，floor语义仍由RL-02保护。 |
| R016 | P3 / 架构、单一成本owner | 已证实，第四轮候选通过 | 准备账户成本“先加后减”分散在三处：validator对ATA/user/position分别手写`createdAccounts++`/position-cut循环累加，同时并行push一份`preparations`；`accountPreparationCosts`再按kind分支反向扣减，并重新调用`getGmsolPositionPreparationCost`。position的`isPureMarket`在validator中重复计算两次，类型以可选`isPureMarket?: boolean`表达，扣减时只能写`=== true`兜底。新增一种准备账户需同步三处。 | `validateTransaction.ts:359-360,391-392,402-413`；`accountPreparationCosts.ts:57-65`；`solReserve.ts:38-42`。 | 在`solReserve`以`getGmsolAccountPreparationCost(item)`作为单一成本来源，类型改为判别联合（仅position带必填`isPureMarket`）；validator用局部`prepare(item)`同时记录准备事实并按该成本累加，剩余预算按同一函数无分支扣减。不新建registry或class，`transactionCosts`的唯一消费者（sender签名前检查）不变。与R001正交：rent credit仍应在读取账户后计算。 |
| R017 | P3 / 状态建模、重复构造 | 已证实，第四轮候选通过 | 待处理记录核对失败分支重复建模：`reconcileGmsolSubmission`同时返回`failed: boolean`与`failure?: {error, logs}`，二者都由`status.err !== null`决定；`fetchSolanaTransactionFailure`不会抛错，因此`previous.failure ? … : fallback`中的fallback是死分支。无准备时还手写8字段`GmsolTransactionError`，其结果与`createPreparedSubmissionError({confirmedSignatures: []…})`逐字段相同；`hasOnlyPreparationConfirmed`要求已确认签名非空，因此不会被误判为prepared。 | `pendingSubmission.ts:123-127`；`GmsolOrderSubmitter.ts:207-230`；`errors.ts:85-105`。 | 删除`failed`，以`failure`是否存在判断失败；该分支统一调用现有工厂，并沿用下方`prepare`分支已经使用的`preparation?.signatures ?? []`写法。若工厂名“Prepared”在空准备时不够贴切，可另议改名，不影响本建议。两处测试断言从`failed: false`改为`failure: undefined`，属于契约同步，不是放宽断言。 |
| R018 | P3 / 调用方包装、隐式就绪 | 已证实，第四轮候选通过 | Max的就绪判断借用了`rent`：`rent: preparedWallet.data && !preparedWallet.error ? rentData : undefined`把“钱包准备事实未就绪”伪装成租金缺失，下面再三次写`preparedWallet.data?.`。为配合这一写法，`getGmsolIncreaseSolCosts`把`hasUser`设为可选并默认`false`，但唯一生产调用方在默认值生效时结果必被丢弃。另外`getPlanError`的硬拦截移除后，`getIncreaseFeeReserve`只剩一个调用方，已成为无消费者价值的包装；测试中prepared-wallet的fallback也被迫挂在`rentLoaded`标志下。 | `GmsolOrderTxnSenderProvider.tsx:85-90,547-561`；`solReserve.ts:64-90`；`GmsolOrderTxnSenderProvider.spec.tsx:203`。 | 在`getNativeFeeReserve`内一次解析`walletAccounts = error ? undefined : data`，显式要求`rentData && walletAccounts`，并内联单调用包装；`hasUser`改为必填，`isPureMarket`可由mint集合大小得出。`missingWalletTokenAccounts`仍保留“无market时取两个mint上界”的语义，在类型旁注释。R005若采纳，同一位置改为消费余额owner的投影，本条仍适用。 |
| R019 | P3 / 文档归属 | 已证实 | 源码目录`transactions/README.md`新增约20行，包含工单号“TRD-158”、“需与前置交易能力组合部署”的交付状态说明，以及一张手工验收矩阵；同目录及其他gmsol README只描述不变量和契约，没有工单号或验收计划先例。前两段也与步骤2、5的新增句重复描述同一归因规则；另有一处连续空行。 | `src/domain/gmsol/transactions/README.md:44-60`；`git grep TRD- -- '*.md'`在src内仅此一处。 | README只保留一段持久不变量（归因证据边界、Max是建议值而非否决、WSOL不抵gas），删去工单号、部署前提和验收矩阵；矩阵移入PR Validation或issue记录（与R014一起收短）。修改业务README需原开发线实施。 |

两个P2需求/功能发现，三个P3明确规范项（R007、R011、R014），十个P3非阻断建议/维护项（R002、R005、R006、R012、R013，以及第四轮R015–R019），三个排除项及一项验证边界。它们不是“十九个bug”。

## 高风险约束账本

| 经验/规范 | 当前触发路径 | 最终消费者/外部效果 | 可反证证据与结论 |
| --- | --- | --- | --- |
| RL-05/06：可信归因、诊断不抢先失败 | Kit decoder→simulation/preflight/confirmation/pending→classifier | SOL文案、失败链接、重试状态 | **已保护（分类）**：bigint decoder回归当前通过；generic Custom(1)/token/RPC反例保持非SOL。**需修改R008**：最终诊断出口仍丢原始证据，不能因正确分类称全部闭合。 |
| RL-03：已有/已准备不重复计费，未知不当零 | validator preparations→accountPreparationCosts→reserve | 每次签名前正确放行/拒绝 | **需修改R001**；已初始化/重复/current已准备/读失败及exact/-1边界有测试，prefunded部分rent反例仍误拦。 |
| RL-01/03：Max估算与签名预算各司其职 | prepared-wallet→provider→TradeBox/deposit Max；实际simulation | 填入值、可操作性、真实费用 | **已保护（职责）**：provider不再用保守reserve硬veto；逐签模拟、真实message fee、keeper/wrap/wallet floor保留。缓存Max回退归R002；WSOL不作为gas。 |
| RL-04：第一笔已确认不因后续失败丢失 | sender自产checkpoint→storage→新lease→classifier/store/notification | WSOL金额、origin、签名、Pay及防重复 | **已保护（受控组合）**：真实WASM/本地签名首笔确认、第二次广播超时自产记录，新lease不seed恢复confirmed fee failure；保留3,000,000 wrapped/前序及失败签名/origin，不新增签名或wrap。原sender存储写失败矩阵保护无广播；真实整页重载另有边界。 |
| RL-04：unknown不能冒充失败，诊断不改变权威终态 | ambiguous send/status→diagnostics→settle | pending、防重复、toast类别 | **已保护**：明确preflight拒绝才清自己记录；未知反例保留pending；确认失败先停resend，logs不可用仍failed且有signature；pending新await后重新检查session。 |
| RL-02：floor必须传到最终读取与值 | blockhash/confirmed/simulation slot→later accounts；新wallet读→Max | 签名前预算、最终Max | **已保护（sender）**：later读带三者max floor。**需改进（Max）**：fetchSolanaAccounts丢slot，200→100→201最终Max反例R002；不混为一条全局一致性结论。 |
| RL-01/04/07：owner/session清理、EVM及关闭开关保护 | SWR key/lazy provider/notification session→最终UI | owner/network/flag、remount、迟到结果 | **已保护（定向测试/源码）**：key含owner，旧session不可切Pay，注册cleanup不删替代项；EVM sender、共享Max算法、SDK无本PR改动，共享Max57项通过。真实多钱包/EVM页面矩阵未重跑，同地址connector身份等3337边界不重报。 |

## 验证记录与边界

已有主流程实链和用户四场景手测见 [issue 记录](issues/TRD-158.md)。它们不替代本次逐增量 review，也不自动证明极端/异步/账户布局及测试有效性。所有本轮探针记录固定 head、具体输入与结果；临时探针不进入业务 diff。

## 当前结论

第四轮（实现品味）新增R015–R019及R012补充，均为非阻断维护建议，并已有338/338通过的组合候选，详见[第四轮](#第四轮实现品味与精简候选2026-12-04)。

只读深度review完成，**当前不适合标记人工review就绪**。先处理R001/R008，再精简R006并对齐R007/R011，收短PR正文R014；R002/R005/R012/R013为非阻断维护建议，其中R005修订后建议复用既有余额owner而非仅收窄mint。

### 第二轮补充（2026-12-04，同一head）

同一head `9515816dec`、base `5ef58eead9`复核，PR仍Draft，0 review / 0 行内评论，仅两条Pages机器人评论。逐行复读36文件生产diff，逐个反证候选：

- **已反证、未登记：** 准备钱包账户加载中时reserve为`undefined`会否让Max按零预留——`getMaxAvailableTokenAmount`对同源fee未定义返回`isFeeLoading`，不放行；`isPure ? 1 : 2`的每单escrow假设——validator固定`swapPathLength: 0n`，pay只能是pool mint，无第三个mint；本地化——10个catalog仅替换msgid，zh/de译文存在；旧文案无残留生产引用。
- **新登记：** R011–R014；R005修订根因（与既有余额读取重复）及R008补充边界（预算拒绝无参）。
- **验证边界：** 本轮仅源码追踪与一次只读RPC探测（`getTransaction`两路HTTP200），没有新增测试运行、钱包操作或业务修改；R012瞬时null与R013替代方案未做探针，故分别标PLAUSIBLE和建议。修复后沿原编号补证，保留unknown、WSOL、钱包rent floor及EVM反例，不重审3337整个diff。审查目标完成不意味着产品修复完成。

## 第三轮：维护性、架构复用与精简验证（2026-12-04）

本轮按用户要求侧重实现品味，创建专项目标后使用gmx-pr-self-review、interface-review、architecture、Solana及测试规范。线上TRD-158正文、关系与两条评论没有变化；#3424仍为`9515816dec`，真实base/#3337 head仍为`5ef58eead9`，Draft、0人工review/0行内评论、两个Pages成功。逐文件复核36文件增量、相关读取/刷新/通知消费者及三条GPG=G业务提交；不将#3337独有代码重新归入本单。没有新增独立finding，深化R005/R006/R012/R013并修正建议边界。

### 精简方案与可落地边界

| 原编号 / 当前维护点 | 更小的实现与实际消费者 | 本轮证据及限制 |
| --- | --- | --- |
| **R005：同批ATA第二次轮询**。余额owner已读取46个mint的ATA，新prepared-wallet又读其中45个Classic ATA及user，重复请求、快照与刷新责任。 | 在既有余额读取中同时产出`balances`及`initializedTokenMints`，由原余额SWR保存快照；TradeBox/deposit Max通过provider消费投影。保留现有`fetchSolanaBalances`的返回兼容适配，sender的WSOL精确读取继续返回原金额map。user PDA是GMSOL协议信息，可保留一个小的domain查询；不把user布局塞进`lib/solana/balances`，也不让user查询错误抹掉钱包资产。 | 临时余额候选沿用真实Kit解码；现有16个余额/Token-2022/批处理回归通过。额外差分覆盖缺失、空System预资助、已初始化零余额、超安全整数余额、Token-2022、非法owner及RPC失败，1个probe通过；每次仍为原47账户一批。证明可在原读取保留事实，**未实现最终SWR/provider迁移，也未声称全部生产代码净减少多少行**。完整迁移必须保留owner/network gate、错误与unknown、确认刷新和所有配置mint，不能用`balance>0`猜账户存在。 |
| **R013：原因与恢复状态双写**。添加一个SOL原因还要同步枚举、布尔、classifier优先级和UI互斥条件。 | 删除`failure`里的`insufficientSol`及其classifier分支、UI switch分支；由显式必填`insufficientSol:boolean`在一处渲染文案。`prepared/paySetToWsol`继续表达已发生效果，unknown继续清SOL原因。store初始化须加`false`；既有Pick与assertion同步迁移，不另建cause框架。 | 候选使用生产classifier/真实通知DOM/真实`getPreparedWrappedLamports`；5种原因×3种准备状态×4种发送进度×2种Pay结果=120组合，现有/候选DOM逐字相同，签名和wrapped金额一致。SOL失败恰显示一次，unknown不显示；1个probe通过。类型及store最终迁移未实施、未跑candidate项目typecheck；不把runtime差分当成交付完成。 |
| **R006：重复arrange/assert**。账户成本测试分散5个it。 | 预算表保留4组已有/重复/当前模拟已准备/未初始化输入，失败表保留RPC失败和不完整结果；保留独立数值预期，所有预算行核对slot floor。 | 原76行/5个it→格式化后65行/2个it，2/2通过，实际保留六组原输入和相同资金结果。仅证实局部11行可减少；没有为达到总预算删sender资金、真实decoder、pending或DOM双事实保护，也没修R001。 |
| **R012：重复getTransaction参数**。两个传输定义维护同一json/confirmed/v0策略。 | 现有`fetchSolanaTransaction({signature,signal,timeoutMs})`可加可选caller RPC，默认维持所有旧消费者全局RPC，再供failure读取复用。日志获取的catch是“failed不降级unknown”的必要边界。 | 源码核对修正第二轮过于直接的复用建议：当前helper固定全局RPC，新函数明确用传入RPC，直接替换会丢该契约。没有新增重试、403实网故障结论或运行该重构候选。短重试与复用拆开决定，不能靠复用自动解决历史null。 |

### 本轮明确保留的结构

- **签名预算与Max不合并为同一种估算。** Max是允许缓存、允许保守的输入辅助；每签模拟和后续预算负责真实放行。删除已有硬veto符合需求。R005的快照复用不替代签名时fresh read，也不将WSOL当gas。
- **不把`accountPreparationCosts`的直接RPC读取机械替换成`fetchSolanaAccounts`。** 前者携带至少simulation slot的`minContextSlot`并对节点落后有界重试；后者没有对应输入且丢context。继承helper更短不证明契约相同。新helper用局部Map/Set归并一次计划，没有新建跨实例状态，无需为class规范加class或service。
- **不合并三处“账户初始化”成通用注册表。** balances有mint/owner/state/Token-2022解码，Max只需初始化事实，签名预算还要处理当前模拟已准备、重复地址和position-cut费用。可复用事实；不能凭相似的owner/space判断就统一全部资格策略。
- **不删失败日志调用栈。** 裸`Custom(1)`或`logs.some`会混淆token/application错误或其他顶层指令；当前程序边界有价值。R003关于同一顶层catch的假设仍未证当前路径可达，不重复报成bug。
- **通用失败与协议恢复继续分层。** `lib/solana`返回失败证据，domain生成typed原因并保留pending/准备/WSOL事实，UI仅展示。`getGmsolTransactionFailure`虽短，已服务simulation、preflight、confirmation和pending四条真实路径，删除后只会复制协议归因，保留。诊断出口问题仍归R008，不能通过全局扩大EVM parser深度来修。

### 经验如何约束本轮精简

RL-01的单一owner与最小设计用于R005/R013；直接重读Divhead在#3195的[全mint范围评论](https://github.com/gmx-io/gmx-interface/pull/3195#discussion_r4483348370)、[空System账户评论](https://github.com/gmx-io/gmx-interface/pull/3195#discussion_r4492569684)与[测试删减评论](https://github.com/gmx-io/gmx-interface/pull/3195#discussion_r4519643391)。因此候选保留全部配置mint、合法空System零余额与真实解码/生命周期测试；不能为Max需求裁掉钱包资产。RL-02的floor经验使签名读取不强行套无floor helper；RL-04的“效果与原因正交”使R013只删重复枚举而保留prepare/unknown/Pay语义；RL-07要求反证旧建议，因此收窄R012直接替换及R005协议字段下沉的建议。

### 新运行证据与结论

本轮新增四个临时suite，共**20/20 tests通过**：R013差分1、现有余额回归对兼容候选16、额外余额事实差分1、成本表候选2。120/7/6等为probe内部组合数，不能再加到test计数。结果位于业务worktree忽略目录`.local/trd158-review/taste-20261204/`的`results.json`、`wallet-facts.json`、`cost-tables.json`和对应日志/候选，均不进入业务diff。没有触碰tracked业务代码，没有新运行413项原suite、全量测试、构建、浏览器或链上操作；此前同head证据按原边界复用。候选是可审阅的局部反证，**并非已完成业务修复、最终类型检查或全链路迁移**。

文档检查：问题表与issue的全部支持语法链接通过；三个改动文档合并检查发现`review-lessons.md`原有29个失效锚点，逐行与HEAD对比均为本轮未改行，本轮新增链接没有诊断。`git diff --check`通过；不将整篇经验文档称为全绿。

当前仍为**需修改**：R001/R008为既有需求残余；R005/R013有可证实且值得优先采用的简化方向，但不因品味建议自动阻断。R006可先落实已有无损局部整理，R007/R011对齐明确规范。后续修复先保留账本中的资金/恢复/floor/EVM约束，再在原开发线实施并复审最终组合；本轮不修改PR/Linear正文、状态或发布评论。

## 第四轮：实现品味与精简候选（2026-12-04）

用户要求再做一轮以代码可维护性、简洁、架构合理与复用为核心的深度review，排除#3337部分，并以本表去重。开始时重新核对：#3424 head仍为`9515816dec`，base（#3337来源）仍为`5ef58eead9`，merge-base相同，PR仍Draft，0人工review、0行内评论；业务worktree干净。逐行复读36文件中的生产增量，并逐一追踪`transactionCosts`、`getNativeFeeReserve`、`reconcileGmsolSubmission`、`createPreparedSubmissionError`的全部生产消费者。

### 新登记与补充

- **R015–R019**（见问题表）：slot floor重复派生；准备成本先加后减、分三处维护；待处理记录失败分支的双字段与手写错误；Max就绪借用`rent`、单调用包装及可选参数；源码README混入工单号和验收矩阵。
- **R012补充**：日志读取把`error`原样回传、`waitForSolanaConfirmation`的占位与两次abort，归入R012/R007的同一修复，不另开编号。

### 合并候选及运行证据

在`/Volumes/kenny`临时detached worktree中（依赖以APFS克隆复制，用后已删除）实现R015–R018的组合候选，不触碰业务worktree的tracked文件：

| 检查 | 结果 |
| --- | --- |
| 基线（同head、未改动） | 6文件220/220通过，确认临时环境与原结果一致。 |
| 候选`tsc -p tsconfig.json --noEmit` | 通过，无输出。未跑landing项目，也未跑完整`yarn tscheck`。 |
| 候选ESLint `--max-warnings 0`、Prettier | 改动文件通过。 |
| 候选首轮Vitest | 8文件328通过/2失败：恰为断言`failed: false`的两条reconcile用例，正是R017删除的字段，符合预期，不是行为回退。 |
| 契约同步后Vitest | 10文件**338/338**通过：sender、validator、builder、account costs、provider、classifier、notifications、prepared wallet、transactionFailure、order transactions hook。 |

候选的生产代码为7文件+74/−84，净减10行。provider因格式化反而+2行。收益主要在概念和分支减少：去掉position专用扣减分支、可选`isPureMarket`、死fallback、8字段手写错误、重复max表达式及单调用包装。不以行数衡量。R019、R012补充未写候选。候选diff/numstat位于业务worktree忽略目录`.local/trd158-review/taste-r4-20261204/`，不是业务修复，也未进入任何分支。

### 本轮反证、未登记

- **bigint `JSON.stringify` replacer就地书写**：仓库内Metrics、DecodeError、subaccount、sdk/hash等多处均就地书写，sdk/http有私有`bigIntReplacer`但未导出，不存在共享helper。PR写法与仓库惯例一致，不登记。
- **`GMSOL_COMPUTE_UNIT_PRICE_MICRO_LAMPORTS`移入`solReserve`**：builder反向依赖reserve模块看似倒置。但provider同步导入`solReserve`，若常量留在builder，会把WASM builder拉进provider依赖；同文件已有validator常量`GMSOL_MAX_COMPUTE_UNIT_PRICE_MICRO_LAMPORTS`作先例。保留现状。
- **`preparedWalletAccounts`与`accountPreparationCosts`的owner/space判定相同**：若采纳R005，前者整体删除，判定自然消失；不单独为两处提取predicate。这与第三轮“不合并三处初始化成注册表”的结论一致。
- **`getGmsolTransactionFailure`返回Error而名为get…Failure**：属于命名偏好，可在实施R012/R017时顺手改名，不登记为问题。

### 本轮结论

整体结论仍为**需修改**，由既有R001/R008决定。R015–R019是非阻断维护建议，但候选已经证明可以无行为差异地落地。建议在原开发线修R001/R008时一并采纳R016/R017/R018，R015、R019顺手处理。修复后沿原编号复审最终组合，保留账本中资金、floor、恢复、unknown及EVM的保护。本轮没有改业务分支、PR、Linear，也没有浏览器或链上操作。

## R001：独立依据与最小反例

账户是否合法需要保守判断，但合法空System账户的已有lamports仍参与初始化。“还需要初始化”不等于“还需付完整rent”。固定依赖使用的SPL associated-token-account v6实现 [account.rs / 89be2eeb](https://github.com/solana-program/associated-token-account/blob/89be2eebec731b19d90b6249d2270c1173945c5a/program/src/tools/account.rs) 以 `minimum_balance(space).max(1).saturating_sub(existing_lamports)` 补差额。固定gmsol `prepare_position`只在新初始化时支付position-cut预资助；本次对既有position扣除该组费用方向正确，不可连keeper一起盲目削减。

最小受控序列：

1. 固定真实WASM构建合法MarketIncrease+TP+SL、混合mint、两步atomic计划，不修改字节。setup costs为token4/user1/position1/order1，后续为token6/order3；选只出现在后续的一枚escrow ATA。
2. 该ATA为System owner、space0、已有650,240 lamports，尚未初始化。独立rent预期为`(space+128)*5080`，message fee为5,000，keeper为3×300,000。
3. 后续全额上界50,109,880，实际剩余需49,459,640；current成功模拟后的wallet余额恰为后者。sender抛GmsolInsufficientSolError，sign/broadcast均0。
4. 同地址改成已初始化Classic Token165对照，可到首次签名回调，排除计划不合法或无关前置阻断。

原“应放行”探针在目标reserve guard失败，后续“断言当前缺陷+初始化对照”1通过、114跳过。没有真实预资助随机escrow或广播，不称实链复现；nonce地址需在构建后已知，这是可构造的合法账户边界，不称日常普遍发生。

## R008：对象保留不等于诊断保留

真实sender完成合法模拟、本地签名后，RPC抛真实Kit `-32002` preflight错误，携带InstructionError和可信System不足日志。新分类正确显示不足并清匹配pending，缺陷发生在诊断出口：

- `GmsolInsufficientSolError.transactionFailure`和`parentError`在捕获瞬间仍有原始证据。
- classifier给toast的debug仅为`Insufficient SOL for network and keeper fees, rent and wrapping`，没有具体RPC错误或transfer日志。
- `reportHandledRejection`→`Metrics.pushError`和交易指标均调用生产`parseError`；depth0是transaction wrapper，depth1是typed不足，原始RPC error在depth2被截断。transactionFailure不是parser字段。
- 生产metrics事件构造探针只替换最终pushEvent sink，核对事件data中RPC独有marker、InstructionError和System transfer日志均不存在。全局源码检索也未发现新transactionFailure字段的消费者。

这不要求raw logs成为主要文案，也不否定正确归因；缺口是Linear明确要求保留可用诊断证据。最低修正应让现有诊断出口读到有界、bigint安全的证据，且无SOL证据错误仍保持原类；不应全局放宽共享parser深度来影响EVM。

## R006：测试准入与整理边界

采用当前gmx-tests/shared testing policy的volume AND (risk OR impact)门槛。新增475行测试对296行TS生产代码约1.60倍；该feature同时涉及RPC与生命周期，不是整单纯数学/codec预算例外。总量不证明正确，也不能按比率砍资金保护。

| 行为/具体案例 | 判断与最小整理 |
| --- | --- |
| sender bigint RPC decoder回归 | 保留唯一TRD-158生产回归，历史修复前在目标断言失败，当前通过；不能换成普通number mock。 |
| sender simulation/preflight/confirmation × preparation/WSOL/pending | 资金、持久化、跨阶段组合准入；保留状态/签名/金额，优先复用现有fixture与stage表。 |
| `keeps unavailable and incomplete reads out of the estimate`（preparedWalletAccounts） | 仅单次透传RPC reject和length guard，两个简单分支可用scratch验证；真实provider unavailable→recovery及最终Max资格更有跨层价值。 |
| `keeps SOL failure alongside preparation recovery (Pay switched=%s)`、`never labels an ambiguous send as definitively short of SOL` | 语义准入，可并入已有分类表、增加insufficientSol列，减少重复arrange/assert，不删除unknown反例。 |
| accountPreparationCosts五个独立it | 存在/缺失/当前已准备/重复/错误有风险价值，可合并为资金表及读取失败表；现有空System fixture没有lamports，不能作为prefunded正确性的证据。 |
| pinned WASM fee-price与最终双事实通知 | 固定builder契约及UI条件组合各有真实消费者，不是单纯constant镜像/只测文本，保留。 |

本轮未形成无损裁剪补丁，也不把所有475行称冗余。明确规范项不能因为lint绿而忽略，业务测试也不能在只读审查中顺手修改。

## 需求、状态链与消费者核对

| 残余需求 | 真实消费者 | 结论与边界 |
| --- | --- | --- |
| 精确文案及本地化 | SolanaOrderStatusNotification两处路径、10个catalog | 英文精确、中文翻译已核；已有实页证据可复用。 |
| 发送后、确认、pending归因 | 共用sender/confirmation/checkPending→classifier→toast和metrics | 可信归因及unknown保护有证据；最终诊断R008未闭合。 |
| 准备成功+后续不足同时反馈 | createPreparedSubmissionError、独立insufficientSol、origin Pay恢复 | sender阶段矩阵、自产checkpoint、最终通知组合有证据；没有以改枚举优先级覆盖已确认准备。 |
| 账户/费用边界及native Max一致 | create/increase/close/triggers/update/cancel、保证金共同sender；TradeBox与CollateralEditor共同reserve | 主体已实现，R001残余误拦。R002/R005是缓存一致性和读取范围建议。50,000µlamports/CU对应固定builder，UI上界75,000不同于validator安全上界1,405,000，不混用。 |
| 定向回归及组合矩阵 | 当前12suite、合法WASM计划、历史240 controlled动作矩阵、实链和用户手测 | 对应证据成立，不等同全市场实链；R006质量及R010验收边界保留。 |

状态链：账户事实在RPC产生；签名前floor由plan.blockhashSlot/confirmedSlot保存并带到simulation，再把不低于simulation slot的floor传later accounts；读取失败拒绝而非零预算。prepared-wallet只保存owner下的hasUser/tokenMints，未保存slot/floor，较旧响应可回退Max，但不取代最终sender。跨owner key已隔离，离开再回来的旧session由身份失效保护；当前RPC是单一配置endpoint，未宣称未实施的动态RPC切换已经运行通过。

费用/结构扫描另核：准备账户、keeper、wrap、message fee、钱包rent floor分别按真实指令归属；去重前后单位均为lamports。validator、builder及store ABI固定版本未变；新helper局部Set不属于新增跨实例状态，不为class数量提出重构。链基础设施返回诊断、协议层归因及恢复，未引入通用交易框架。EVM/shared Max/SDK生产源码未改；Solana provider保持lazy/feature边界。产品没有新订单种类、limit-entry附带单或独立swap/pools需求。

## 历史review如何影响本轮判断

- [#3195 空System ATA](https://github.com/gmx-io/gmx-interface/pull/3195#discussion_r4492569684)用于选择R001状态，不重复旧balance decoder缺陷。
- [#3195 全配置钱包资产](https://github.com/gmx-io/gmx-interface/pull/3195#discussion_r4483348370)使R005严格限定新Max准备读取，不裁掉balances hook的非抵押mint。
- [#3195 测试裁剪](https://github.com/gmx-io/gmx-interface/pull/3195#discussion_r4519643391)使R006区分状态/文本镜像与资金/decoder/生命周期保护，不按行数删除测试。
- [#3193 旧poller闭包与remount](https://github.com/gmx-io/gmx-interface/pull/3193#discussion_r4477547702)、[错误不能当空](https://github.com/gmx-io/gmx-interface/pull/3193#discussion_r4483646280)：核owner key、session迟到和失败不归零，以最终Max反例发现R002，未止于mutate被调用。
- RL-04及TRD-116多步恢复复盘：实际sender自产checkpoint、新消费者读回，不用手工seed成功冒充组合。RL-05追到parser/metrics出口才发现R008。
- #3337无当前行内review不证明其代码无问题；终态清理、同地址connector身份等其独有边界不重新纳入。#3136重签不得放宽limit的教训落实为预算调整不改intent/price bounds，相关builder/validator测试通过。

## 检查结果、版本与证据文件

结束复核head/base与开始一致；merge-base等于基线。GitHub merge ref `6d70abf56a5fffe47a71bfeb16074e559b70ac17`的tree等于被审head，这是当前堆叠组合，非最新release。增量36文件、821 additions/104 deletions；三条业务commit本地GPG=G，当前PR仍Draft，无人工review或inline，仅两个Pages SUCCESS。标准测试CI的base过滤不包含临时base，未执行不写通过。PR已明确依赖和后续retarget/组合复验，较长验收正文不是新增功能范围。

业务权威目录`/Volumes/kenny/gmx/gmx-interface-trd-158`，tracked源码无改动；WASM实文件SHA-256为`e82184caacc60828f024743f88a0a92d97b9d3d55db6839e0d3fab8a9b46c840`，SDK `0.11.0-beta.1`，源固定`7fe4008292ffc09061f3a733ad9b5cd2e6235fa8`。协议remote已按需核验；没有更新任务固定依赖checkout/gitlink。

| 检查 | 结果与边界 |
| --- | --- |
| 当前head定向Vitest | **12文件413/413通过**：sender114、validator72、builder38、pending hook28、provider45、classifier21、callbacks18、notification6、account costs5、prepared wallet2、transactionFailure7、shared Max57。没有全仓库测试。 |
| 当前改动TS静态质量 | 25文件ESLint 0 warnings、Prettier check、diff --check通过；不覆盖3+参数或测试准入等人工规范。 |
| 本次文档检查 | 问题表/issue的10条本地链接通过，经验文档新增链接通过；全篇另有29个既有锚点错误，逐行对比HEAD确认均非本次引入，未顺带修其他任务记录。 |
| R001 probe | 原期待放行在目标guard失败；断言当前缺陷+初始化对照1通过/114跳过，不是115通过。 |
| R002 probe | React18 createRoot、生产fetcher/Provider/SWR/Max，1通过，断言200→100回退、201恢复；RPC账户源受控，不是实网slot采样。初版没触发第二次读取或未flush不算证据。 |
| R008 probe | 真实sender、Kit preflight及生产parser/metrics事件构造，1通过/115跳过，断言当前证据丢失。首轮前缀误预期、动态import默认5秒超时为harness问题，纠正后才计有效结果。 |
| Plan shapes | 1通过，固定WASM纯/混合market、有/无LUT、5 kinds，用于限制R009推断，不是全部账户状态证明。 |
| 多步存储恢复 | 复用同head `actual-checkpoint-recovery.json` 1通过：sender自产checkpoint、新consumer、无seed。不是浏览器整页live reload。 |
| build/types/catalog | 复用同生产tree历史SDK build、tscheck、catalog compile、Vite build成功；最终9515816仅改测试。依赖、配置、工具及生产源码身份未变，不机械重复大型构建。 |
| CI、真实链与发布 | 两Pages成功≠全部CI或keeper验收；真实余额竞态、failed-chain整页恢复未在本轮补做。3337收敛、retarget release、必要组合复验和CI仍属后续交付。 |

原始本地报告在业务worktree忽略目录`.local/trd158-review/`：`focused-current.json`、`lint.log`、`format.log`、`reserve.log`/`reserve-distribution.log`、`max-freshness-react18.log`、`diagnostic-consumers-confirmed.log`/`diagnostic-metrics-confirmed.log`、`plan-shapes.log`、`evidence-index.json`。历史自产checkpoint报告在`.local/trd158-live/actual-checkpoint-recovery.json`。临时probe不进入业务diff；suite重叠不累加，历史实链与用户四场景主流程反馈不扩大为全部异常验收。

本记录仅个人review证据，不是已发布GitHub review，不改变Linear AC/状态、PR Draft或发布权限。后续复审沿同编号更新：先核问题修复，再核相邻消费者和历史保护，不因两个主发现消失就自动称release就绪。
