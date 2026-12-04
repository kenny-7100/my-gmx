# TRD-158 / PR #3424 深度自检问题记录

结论：**需修改（NEEDS CHANGES）**。R001是本单账户成本AC尚未闭合的边界，R008是新增不足错误在最终诊断消费者丢证据。本轮没有证实本增量造成资金丢失、重复广播或重复包装；这不是安全证明或整单验收完成。

## 对象与范围

- 审查日期：2026-12-04；风险 T3（签名前资金预算、发送失败归因及持久化恢复）。
- PR：[#3424](https://github.com/gmx-io/gmx-interface/pull/3424)，head `9515816dec78a6d36bc3f1bb17016d8ce437ae8a`。
- 基线：[#3337](https://github.com/gmx-io/gmx-interface/pull/3337) 来源分支 `solana-trading-integration-trd-72` / `5ef58eead94b8085306e42351d03b7ebbfc8da1a`。只将增量引入或改变的行为归入本 PR；继承代码只追真实消费者和依赖，不重复登记 #3337 独有问题。
- 需求：TRD-158，Linear updatedAt `2026-12-03T14:54:00.592Z`；本轮重新读取正文与全部两条评论。五项残余范围为指定文案、发送后及 pending 的可信 SOL 归因、准备与 WSOL 恢复同时反馈、实际账户/费用边界、相关回归与组合矩阵。
- GitHub #3424 当次无人工 review / 行内评论；已有三条本地业务提交和历史验收记录仍作为已处理问题的去重依据，不把已修 bigint 问题重新报成开放问题。
- 本轮只读审查、离线受控探针及文档记录；不自动修业务，不发布 PR/Linear 评论，不改变 PR 状态，不操作真实钱包。

## 问题表及去重规则

每个根因一个稳定编号；补充边界、反证或修复复验更新原行，禁止换说法重复编号。状态：待验证 / 已证实 / 已反证 / 基线继承排除 / 证据缺口 / 已修复。功能、安全、规范、维护建议及验证缺口分开，不把偏好升级为 bug。

| ID | 优先级/类别 | 状态 | 根因、触发与用户影响 | 位置/证据 | 最小建议及去重说明 |
| --- | --- | --- | --- | --- | --- |
| R001 | P2 / 需求残余、费用边界 | 已证实 | 后续要初始化的空 System-owned ATA 若已转入 lamports，ATA 程序只补 rent 差额；新 helper 仅区分完整初始化/未初始化，仍硬留完整 rent。合法原子三单计划模拟后余额 49,459,640，真实剩余需要同值，却因按 50,109,880 预留而首签前报不足。 | `accountPreparationCosts.ts:45`；合法 WASM 计划的首签探针失败，已初始化同地址对照可到签名。关联 #3195 历史仅用于挑边界，不重复报告其余额解码问题。 | 对可安全初始化的空 System 账户计算已资助 lamports 的 rent credit，上限为对应 rent，未知/无效不抵扣；保留 keeper、wrap 及钱包下限。它是 #3337 已有上界模型在本 PR“实际所需账户成本”AC中的未闭合残余，不称本 PR 新引入资金损失。 |
| R002 | P3 / advisory Max 一致性 | 已证实、非阻断建议 | 新 prepared-wallet 读取丢 slot，较旧“账户缺失”响应可覆盖较新“已存在”：1 SOL 样本 Max 976,555,560→972,477,000 lamports。 | `preparedWalletAccounts.ts:19`、provider SWR；真实 fetcher/Provider/SWR/Max 函数受控探针，200→100响应。 | Max 明确允许缓存保守，sender仍模拟，因此不作为签名安全或需求阻断。若收敛一致性，应在原读取 owner 保留scope/slot并按确认floor读取，不建设独立全局缓存；不可把普通 poll 提升为全来源floor。 |
| R003 | 排除 / 错误归因假设 | 受支持链路未证实，排除正式 finding | 任意日志可构造“顶层捕获 System CPI 不足后因另一原因失败”，但固定协议支持的 prepare/create/close 路径对应 System transfer/ATA CPI 用 `?` 传播；找到的 catch 在 keeper execute，非本 sender 签名动作。 | `transactionFailure.ts:24`；固定 `7fe40082` 的 user/order/execution_fee/token 读取。 | 不用不可达日志报当前 bug；保留程序边界日志测试及 future-helper 消费边界。 |
| R004 | 排除 / owner 切换假设 | 已反证 | 怀疑 prepared-wallet SWR 跨 owner 保留旧数据；实际本项目 `SWRConfigProp` 没启用 keepPreviousData，key 已含 owner。 | `src/App/swrConfig.tsx`、provider:188。 | 不把旧 GMTrade 的 keepPreviousData 教训机械套到此项目；仍单独检查同 owner 的 slot 问题 R002。 |
| R005 | P3 / 维护、数据owner重复 | 已证实、非阻断建议（第二轮修订根因与建议） | prepared-wallet 每次轮询独立派生/读取45个Classic mint ATA，加user共46账户，实际可用抵押mint仅7个。**第二轮补充：** 既有 `fetchSolanaBalances`（`useGmsolWalletBalances`，同owner、同`GMSOL_TOKENS`、同ATA派生）已在同一全局`refreshInterval`下读取这些ATA，只是把“缺失”折叠为`0n`；新SWR对同批账户形成第二套请求、快照、错误与刷新责任，key还以内联字面量出现在query、`onConfirmed` mutate与测试三处，旁边已有`getSolanaBalancesKey`工厂模式。 | `preparedWalletAccounts.ts:12`；`lib/solana/balances.ts:66-101`；Provider `:166`、`:189`；静态配置枚举45/7。 | 优先在现有余额owner保留“ATA已初始化”事实（或在同一读取里附带user PDA），由Max消费，删除第二次全量ATA轮询；不能改变余额“缺失=0”的展示语义。若坚持独立读取，至少收窄到抵押mint并提key工厂。依据RL-01“共享hook不等于单一数据owner”及“SWR刷新key逐层对照”。不套用到#3195“钱包资产列表应读全部币”。 |
| R006 | P3 / 明确测试规范、质量 | 已证实，待精简 | 功能增量新增475行测试、296行TS生产代码，约1.60倍；整单不是可豁免预算的纯math/codec模块。存在可合并案例及未满足volume门槛的单纯透传检查。 | numstat；`preparedWalletAccounts.spec.ts`、classifier和sender新增cases，具体命名见下文。 | 精简组织、移出不准入案例，不按比率删除gated资金保护。本轮未证明所有475行必要，也未形成可无损删除全部179行的补丁。 |
| R007 | P3 / 明确编码规范 | 已证实 | 新增 `getGmsolRemainingSolCosts(costs, currentIndex, minContextSlot)`、`fetchSolanaTransactionFailure(rpc, signature, error)` 使用三个位置参数，未遵循3+参数采用object的现行规范。 | `accountPreparationCosts.ts:19`、`transactionFailure.ts:45`；code-guidelines “Object Parameters for 3+ Arguments”。 | 局部改object参数及既有调用；不用扩展为全仓库重构或偏好争议。 |
| R008 | P2 / 诊断AC、真实消费者 | 已证实，需修改 | 新typed不足错误保存原始error/logs，但classifier只取顶层message；遥测parseError最多depth1且不读transactionFailure。外层transaction wrapper→不足错误→原始RPC错误多一层后，最终调试/遥测丢掉原始preflight原因和System transfer证据。 | `errors.ts:7` → classifier:33、`Metrics.pushError:258` / `sendTxnErrorMetric:1039`；真实sender与生产parser/metrics探针。 | 在现有Solana错误边界把有界、可序列化诊断接入ErrorLike.data等已被消费的契约；保留用户主文案，不全局扩大EVM parser深度，不只留无人读取字段。**第二轮补充边界：** 签名前剩余预算拒绝`sendOrderTransactions.ts:499`仍`new GmsolInsufficientSolError()`无参，postWallet/reserve数值完全不进入任何诊断；同一修复应一并携带有界数值，不另开编号。 |
| R009 | 排除 / 冗余读取假设 | 未证实为独立功能问题 | helper读取later preparations，即使部分已由current准备；固定WASM普通单动作样本均单交易，真实附带单两步需要读独有escrow，未发现可独立报告的常见无谓阻断。 | 纯/双币种×5 kinds×有/无LUT实际plan形状探针。 | 不把人为重复ATA用例推广成当前builder普遍冗余；数据范围建议归R005。 |
| R010 | 验证边界 | 明确保留，不算缺陷 | 本轮未重新实链制造余额竞态、精确lamport耗尽、failed-chain signed-pending整页重载或穷举市场/钱包；release重定向及必需CI未发生。 | 仅离线review；既有真实样本与四场景用户反馈见issue。 | 受控故障/存储恢复不等于真实网络/keeper/整页恢复；不得关闭全部AC或称release就绪。 |

| R011 | P3 / 明确规范、已具名常量 | 已证实 | `isSolanaInsufficientFunds`用字面量`"11111111111111111111111111111111"`判断System program，测试也另写一份；同目录`lib/solana/balances.ts`已从`config/gmsol/program`导入`SOLANA_SYSTEM_PROGRAM_ID`，依赖方向已有先例。 | `transactionFailure.ts:31`、`__tests__/transactionFailure.spec.ts:5`、`balances.ts:14`。 | 改用现有具名常量，测试同源导入；不新建常量文件。依据RL-01“已具名的上限没有被写成字面量”。 |
| R012 | P3 / 复用、归因韧性 | 重复调用已证实；瞬时null影响PLAUSIBLE | `fetchSolanaTransactionFailure`手写`getTransaction`(json/confirmed/v0)，与`lib/solana/rpc.ts`现有`fetchSolanaTransaction`参数逐项重复，却不复用其403→`SolanaRpcForbiddenError`区分；catch全吞，null回执单次即返回。确认状态后立即读历史在负载均衡节点上可能暂时null，则真实落链System转账不足只显示通用失败，且无遥测可区分“无日志”与“非SOL”。 | `transactionFailure.ts:55-71`、`rpc.ts:142-158`；`sendSignedTransaction.ts:696-699`、`pendingSubmission.ts:124-127`两消费者；sender测试默认`getTransaction: respond(null)`只证明verdict保留。**反证：** 2026-12-04只读探测`rpc.gmx.io/solana/{fallback,dev}`的`getTransaction`均HTTP200并返回本PR真实签名回执，旧3337“代理403”经验当前不成立，不升级为生产必然失败。 | 复用`fetchSolanaTransaction`（或在其上加有界短重试），保留“failed verdict不因日志缺失回退unknown”；不新增全局重试框架。是否值得补短重试由Kenny取舍；只做复用即可消除重复。 |
| R013 | P3 / 状态建模、维护 | 已证实、非阻断建议 | 同一事实双写：`failure`枚举含`"insufficientSol"`，又新增可选`insufficientSol?: boolean`；UI用`insufficientSol && failure !== "insufficientSol"`互斥渲染，store在unknown分支须同时手动清两处（`failure=undefined`与`insufficientSol=false`）。该字段是类型中唯一`?:`，与其余显式`| undefined`字段风格不一致，初始状态构造处不赋值。 | `types.ts:14-15`、`classifyOrderFailure.ts:32,54`、`GmsolOrderNotificationStore.tsx:233-235`、`SolanaOrderStatusNotification.tsx:109,142`。 | 二选一保留单一来源：推荐保留必填`insufficientSol: boolean`、删除枚举成员，UI对其独立渲染一行，`prepared`/`paySetToWsol`语义不变；须保留unknown清零与准备+不足同时显示的现有回归。品味/维护建议，不称bug。 |
| R014 | P3 / PR表达规范 | 已证实 | PR正文约1,170词，包含个人环境（Kenny Chrome、Phantom、`localhost:3028`）、排障时间线（fixture精度首轮错误、早先重试过期、钱包余额快照），并列391/142/240/103/28多组重叠计数，reviewer难找出本PR新增行为与必需证据。 | PR #3424 body；本地[PR表达规范](linear-development-workflow.md#commit分支与-pr-表达规范)“不写个人环境”“不复述排障时间线”“Validation只列实际命令与结果”。 | 压缩为问题→行为→依赖、一组定向测试命令与结果、关键覆盖缺口；实链签名与矩阵细节留在issue记录。修改PR正文需Kenny交付指令，本轮不改。 |

两个P2需求/功能发现，三个P3明确规范项（R007、R011、R014），五个P3非阻断建议/维护项（R002、R005、R006、R012、R013），三个排除项及一项验证边界。它们不是“十四个bug”。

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

只读深度review完成，**当前不适合标记人工review就绪**。先处理R001/R008，再精简R006并对齐R007/R011，收短PR正文R014；R002/R005/R012/R013为非阻断维护建议，其中R005修订后建议复用既有余额owner而非仅收窄mint。

### 第二轮补充（2026-12-04，同一head）

同一head `9515816dec`、base `5ef58eead9`复核，PR仍Draft，0 review / 0 行内评论，仅两条Pages机器人评论。逐行复读36文件生产diff，逐个反证候选：

- **已反证、未登记：** 准备钱包账户加载中时reserve为`undefined`会否让Max按零预留——`getMaxAvailableTokenAmount`对同源fee未定义返回`isFeeLoading`，不放行；`isPure ? 1 : 2`的每单escrow假设——validator固定`swapPathLength: 0n`，pay只能是pool mint，无第三个mint；本地化——10个catalog仅替换msgid，zh/de译文存在；旧文案无残留生产引用。
- **新登记：** R011–R014；R005修订根因（与既有余额读取重复）及R008补充边界（预算拒绝无参）。
- **验证边界：** 本轮仅源码追踪与一次只读RPC探测（`getTransaction`两路HTTP200），没有新增测试运行、钱包操作或业务修改；R012瞬时null与R013替代方案未做探针，故分别标PLAUSIBLE和建议。修复后沿原编号补证，保留unknown、WSOL、钱包rent floor及EVM反例，不重审3337整个diff。审查目标完成不意味着产品修复完成。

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
