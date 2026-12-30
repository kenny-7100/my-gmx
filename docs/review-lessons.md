# Review 经验与开发判断

**USD 显示单位不等于 USD 输入主导（2026-12-29，TRD-464）：** 固定非稳定支付 token 数量和杠杆的 resting limit，触发价变化会改变兑换后的抵押额与美元 Size；不要仅凭 USD Size 变化判输入同步 bug。先核对 margin/size 的主导状态、创建/执行时兑换时机、SDK evaluation price 和实际 `sizeDeltaUsd`，再与同条件 EVM 对照。PRO-4131 已明确以 trigger valuation 避免执行杠杆高于用户所选；关闭该路径虽让 USD 看似稳定，却会回退历史保护。录屏、四场景完整表单复现、分别移除 UI anchor 与金额重估的反事实见 [TRD-464](issues/TRD-464.md#问题-3-深度调查结论2026-12-29优先于下方初步推测)；要求 USD 固定时，须明确支付数量/杠杆的变化优先级，不能只冻结显示。

**分页恢复要覆盖成功返回的部分页，测试不能虚构产品恢复入口（2026-12-21，#3468）：** 页级失败可能被适配器隔离为“健康行 + `isPartial`”，因而没有 SWR error。只轮询首批会长期复用后续部分页，错误重试也不会触发；应沿页缓存、周期刷新和真实 UI 核对恢复。反例先确认来源恢复和首批继续请求，再断言缺失的后页行仍未回来；手调域层 retry 恢复只证明能力存在，不证明用户可达。简化测试自行放一个 Retry 按钮会掩盖生产组件未渲染该按钮。去掉提示是产品取舍，不自动等于允许缓存永久漏行；若需后台恢复，也须避免对永久缺元数据无限加压。沿原 R06/R08/R17 记录，不重复建问题。见 [七提交自审](pr-3468-review-findings.md#七提交增量深度自审2026-12-21)。

**同一错误反馈须分开核验UI与生产恢复（2026-12-22，#3468）：** 主历史请求继承共享SWR无配置次数上限的指数退避；生命周期/签名hook的两次限制不能套用主请求。关闭自动重试的UI探针只能证明没有按钮，不能证明生产无法恢复。用户要求不超过EVM交互时，先比最新release：EVM有行时也无额外Retry；真实TradeHistory须保留生产onErrorRetry，控制后页失败再恢复，检查当前页/行和更早行自动回来，不能仅断言请求次数。既定partial限制不因新review同类词汇重开；若reviewer要求额外显式入口，与用户UX约束的差异先明确，再实施，避免加删循环。见[本轮方案](issues/TRD-89.md#evm-对照与后续页恢复方案2026-12-22)。 本次后续Kenny已明确选择Divhead的显式Retry要求作为局部例外：通过3处渲染条件复用现有错误区和retry，新增真实组件回归闭合，不新增数据层机制。该例外仅适用于本次后页错误展示，不能继续沿用之前“不加按钮”的建议或推广为其他页面权限。

**异步缓存按消费者所需的值检验比较逻辑（2026-12-17，#3468）：** SWR 当前默认比较器 `dequal/lite` 会把不同内容的 `Map` 判为相等。异步补全从空 Map 刷新成含签名的 Map 时，后续请求成功，页面仍可能使用旧值。用相同 key 和成功响应改变一个实际下游字段，断言最终链接更新。普通对象对照可以隔离比较器问题。重试停机另看第一请求是否抛错，避免只增加重试或通过换 key 掩盖值比较。 [R33 证据](pr-3468-review-findings.md#r33-solscan-签名更新被缓存比较器丢弃)

**按用户行为与提交结果精简重复回归（2026-12-15）：** 两层测试同时覆盖同一输入和提交结果时，保留真实界面入口作为主回归，将 hook 用例收敛到它独有的状态清理、重开和显式编辑。删掉重复交互时检查它是否还承担表单初始化。订单数量测试直接运行 hook，需要填入订单已有触发价，才能独立证明仅改数量时更新批次不夹带改价。见 [#3463 测试去重](issues/FESOL-56.md#3463-订单编辑器测试去重2026-12-15)。

**扩展 TradeBox 支付能力要覆盖提交入口（2026-12-15）：** TRD-70 的跨币支付已经能选择支付币、生成报价并构造签前交易，但真实提交仍被旧的 draft guard 拦截。变更允许的支付策略时，沿报价、draft error、`useTradeboxOrderBatch`、按钮和 sender 核对现有拒绝条件，并在真实批次入口断言有效路由生成订单、空路径及零输出仍拒绝。仅测试报价和 WASM builder 会漏掉这层。见 [TRD-70 修复记录](issues/FESOL-19.md#跨币支付灰按钮修复2026-12-15)。 TRD-413再次证明同类边界：旧fixed恰好覆盖仓位，明确Max已生成sentinel计划，但hasSizeChange仍排除gmsol，最终提交被误判未修改。测试须同时断言payload与最终可提交资格，不能仅以部分金额→Max代表覆盖金额→Max。见[综合自审R01](trd-413-review-findings.md#问题记录表)。 本次修复让Solana沿用共享语义尺寸比较；正式回归扩展原Max用例，同时断言plan与最终error，覆盖部分/恰好/超额旧fixed，不新增平行harness。

## 前端安全报告按完整影响链筛选（2026-11-28）

已还原 11 个 Immunefi 编号关联的前端修复，结合公开条款形成[筛选标准](gmx-frontend-security-triage.md)与[案例证据](gmx-frontend-security-cases-2026-11.md)。优先追踪用户意图→表单/异步估算→签名/转账→合约结果的一致性；无攻击者的界面逻辑财务损失也在 GMX 范围内。真实 bug、工程确认、已合并、已上线、赏金接纳/支付分开判断，特别保留 PRO-4596“参数错已复现，但报告交易/损失与重复尚未确认”的反例。候选可利用细节先私下交 Kenny→Zeke/Orion，不进入自动推送的普通 issue/docs。

公开 review 的防回归判断：[#3136 保留用户已选 limits](https://github.com/gmx-io/gmx-interface/pull/3136#discussion_r4666974113)不能在 Re-sign 时换成更宽默认值；[#3209 旧合约撤销历史](https://github.com/gmx-io/gmx-interface/pull/3209#discussion_r4680014558)不能只认新 counter，最终已补旧 action-limit 痕迹；[#3292 quote 刷新](https://github.com/gmx-io/gmx-interface/pull/3292#discussion_r4615490315)按影响交易的语义判断失效，不能用整个对象 identity 取消等价签名。以上为已读讨论及最终修复，不代表本次重跑测试或当前生产复测。

**URL 参数不得直接成为交易触发器（2026-11-28，origin/master 只读审查）：** `src/domain/synthetics/orders/useSetOrdersAutoCancelByQueryParams.ts` 在读取非空 `setOrdersAutoCancel` 后，会等待订单数据和 signer，然后直接调用 `setAutoCancelOrdersTxn`，批量把现有 TP/SL 订单编码为 `autoCancel: true`；它没有页面内显式确认步骤，且在调用后立即删除 URL 参数。当前代码仍需要用户在钱包中批准，尚未证明可无交互广播或必然造成资金损失，因此记录为待验证安全候选，不作已确认赏金漏洞。后续审查 URL/deep link 时，应区分“预填页面状态”和“启动签名/交易”；后者必须有明确用户动作、当前状态复核、订单/费用摘要和错误终态处理。验证应覆盖已连接钱包打开链接、订单刷新/钱包切换、重复渲染及拒签/失败路径。代码基线为 `origin/master` `2aa7dd524088c41eb706de060133b23a8a12ad77`，未启动浏览器、钱包或交易。

**审查目标必须与实际读取的源码版本对应（2026-11-28）：** 本次 master 安全接续中，个人基础的 Permit 检查已包含 PRO-4561 的后续保护，而目标 master 仍有不同的异常处理。跨分支 review 直接读取目标 ref，或先核对相关 blob/diff；当前工作区的防护与测试不能证明目标已修复。已有修复提交属于去重线索，分别核对目标包含、上游合入和生产部署，不重新包装为新发现。接续范围与缺口见[安全审查增量](gmx-frontend-security-triage.md#express--external-swap-接续检查)。

## RPC探活不等于成交证据方法可用（2026-11-24）

3337真实DOGE市价单回执重放正常，线上代理却允许getSlot、拒绝getTransaction/getSignaturesForAddress/getBlock，导致已成交但toast未确认。RPC接入或切代理后，按真实消费者验证每个方法/参数/响应字段及对应路由；mock suite、探活成功、仓位API可读都不能替代。永久method/权限拒绝须与索引延迟分开诊断，不能静默重试到超时，也不以仓位出现代替同一订单成交证据。见[取证与范围](solana-trading-dependencies.md#市价单已成交但通知未确认的线上定位2026-11-24)。

2026-11-25补充：allowlist PR合并不等于Worker已上线。核对合并后push部署job、环境pending approval及线上X-Worker-Version；本例private#5合并后部署仍待审批，线上版本对应11-20成功发布。前端Pages更新不能替代独立Worker部署。见[发布复定位](solana-trading-dependencies.md#allowlist-已合并但发布待审批的复定位2026-11-25)。

**2026-12-01 TRD-116真实持仓读取：** `minContextSlot`防止回退，但负载均衡后的下一个RPC节点可能暂时落后；浏览器实测在快照仅4.7秒旧时返回`Minimum context slot has not been reached`，导致余额闪为不可用。跨批及末次仓位复查复用现有`retryUntilSolanaSlotReached`有界等待，保留同一slot下限；持续落后或其他RPC错误仍失败，不能降slot、归零或无限重试。回归分别断言slot、重试边界与其他错误不重试。见[TRD-116浏览器验收](issues/TRD-116.md#kenny浏览器验收恢复与slot延迟修正2026-12-01)，`de2842fce4`。

**交易版本也是回执消费者契约（2026-12-09，#3337实际页面）：** 同一RPC的签名历史可正常返回finalized，但getTransaction限定version 0会拒绝其报告为version 1的keeper交易（-32015）；只读请求允许1后可取得成功执行/关闭指令。线上decoder还单独限定legacy/0，所以不能只改RPC参数。读取失败被吞为unresolved后，追踪超时与通知自动关闭条件又可能脱节。诊断须从实际订单签名核对RPC参数、receipt版本、事件decoder和通知终态；已有持仓/订单空列表不替代同单事件证据。历史QA原单未绑定，勿推广为所有同类反馈的唯一原因。见[实际页面诊断](issues/FESOL-56.md#3337-问题1实际页面订单追踪诊断2026-12-09)。 后续`fe7e9375f9`在同一Kit transport/transformer补齐只读v1类型，真实创建与执行回执重放闭合到通知终态和execution-slot刷新；decoder保留身份/账户索引/CPI校验并拒绝未来版本2，未知追踪结束按既有时长关闭、不误报或清pending。两新增回归均先证明旧限制失败，见[修复及验证](issues/FESOL-56.md#3337-问题1修复交付2026-12-09)。

**兼容拒绝须保留诊断而非放宽证据（2026-12-09，#3337定向核查）：** RPC非403永久错误、decoder invalid reason会在reader/reducer/watch的通用unknown结果中丢失；通知有界关闭只修复等待体验，不恢复成交识别或错误归因。测试可用同一合法fixture改变版本、方法返回错误，检查具体原因是否到达日志/通知，不能把未来version2反例当作线上已发生问题。构建/签名wire的v0限制与外部keeper回执的v1读取边界分属不同消费者，禁止机械全局放宽版本。QA延迟签名的自动一次重签有零广播及晚到签名保护，UX与资金安全分别判断。见[专项证据](issues/FESOL-56.md#3337同类兼容与状态问题定向核查2026-12-09)。

## 订单终态不等于账户已关闭（2026-11-24）

3337复审核对TRD-78、gmx-api与固定程序：keeper执行成功但关闭失败时，completed/cancelled账户仍可能持有escrow/rent，owner close负责补建ATA并完成归还。update的pending限制不能不加区分地复用于close/cancel；mapper/按钮即使正确拒绝“修改已成交订单”，也须保留协议支持的终态账户清理入口。检查API筛选→compose→操作guard→builder，而非把终态视为可直接从列表丢弃。既有过滤与本次新加守卫分别归因，静态契约证明与真实链上验收区分。见[复审证据](solana-trading-dependencies.md#最新head复审2026-11-24-晚间)。

**Pools适用边界（2026-12-03，TRD-116第七轮）：** 固定协议的withdrawal执行可先设置completed/cancelled，独立close在接收ATA缺失等条件下允许skip且不发Removed。只观察Removed的Pools runtime在无事件时仍executionPending，seeded pending重建及补可信Removed对照已验证；真实keeper是否自动补ATA/重试、合法执行后close失败的组合及线上触发尚未核实，故记为[R017恢复证据缺口](trd-116-review-findings.md#r017)，不能泛化成已证实永久卡单。SDK创建本来会准备ATA，不得推断普通首次取出必然触发。终态header不等于资产已归还，不能直接清pending放开重提；先核实际keeper与恢复责任，再决定owner-close/人工路径。与R014“已有事件被历史窗口漏读”及实际sender多步prepare恢复分别处理，不因继承3337经验重复报告3337缺陷。

## 跨网络共用表单须核对validation消费点（2026-11-24）

#3337审查确认：新增Solana分支虽然已门控allowance/Express/approval，PositionSeller和OrderEditor仍无条件消费只基于wagmi/Privy ethereum会话的多扩展网络冲突错误。独立Solana session不会自动清除EVM会话，因此可错误阻断Solana操作。共享表单迁移须同时追踪button state、validation汇总和submit guard；只改按钮会留下提交阻断。可用真实helper转译及受控双会话输入证明分支，但与真实钱包runtime验收分开记录。见[具体发现及验证边界](solana-trading-dependencies.md#gmx-prompts审查33372026-11-24)。 最新head `3435c1fe75`已在共享helper按Solana网络豁免并保留EVM保护，本轮两例通过；此条继续用于防回归，不再表示当前缺陷未修复。

## 重建签名与GitHub身份关联（2026-11-24）

保留原author，以实际重建者作为committer并使用匹配的签名key。不能照抄他人committer再用自己的key签名。3337三条原Verified提交重建后本地GPG=G、GitHub却unknown_key，说明密码学有效性不等于托管平台身份验证；交付须另核验GitHub verification。父节点变化后原签名不能复制复用。见[调查记录](solana-trading-dependencies.md#重建提交github签名身份问题2026-11-24)。

2026-11-15 启用。本文是个人 Agent 协作的当前经验入口，服务 Kenny/Sulliven/Rainer 的 Solana 前端迁移；优先吸收四位作者 Kenny（`kenny-7100`）、Sulliven（`sulliven2700-lgtm`）、Rainer（`rainer-vivi`）、Divhead（`divhead`）的 PR、讨论、修复和直接提交。相关成员经验按组件与契约关联吸收。详细取证见[历史调查](review-learning-investigation-2026-11-15.md)，具体任务经历留在 [issue 记录](issues/README.md)。

本地经验补充判断条件和反例；通用编码、测试与自审规范仍从 [gmx-prompts 入口](coding-and-self-review.md#查阅入口)读取。这里的项目倾向不等于 reviewer 对所有场景的永久要求，历史源码不等于当前部署，文档记忆也不等于模型持续训练。

## 在工作中使用

1. **开始或恢复开发**：从当前需求、改动组件、调用方和状态 owner 选择下表相关条目；先读个人基础上的当前版本，再核对目标分支实际契约。按需以 `rg -n '关键词' docs/review-lessons.md docs/issues` 检索，无需遍历所有 PR。当前任务已有有效观察直接复用。
2. **选方案与编码**：先找现有接缝及真实消费者。新增或调整 filter、guard、mapper、cache、fallback、Hook 时，使用对应案例追踪入口→请求→转换→状态→UI/交易，确认保护的行为及会使旧实现出错的输入。重要取舍留在 issue；长任务用现有 note 的 `decisions`/`links` 指向条目，不新增表单。
3. **自审与交付**：按上游规范审最终组合 diff，重新检查相关历史修复是否被过滤、迁移或抽取撤销；删去无消费者的机制和无区分力的验证。解决合并冲突时也核对自动合并的共享接口及其真实调用者。TRD-116 的图表签名更新没有文本冲突，由目标目录的类型检查发现并修正。交付目录仍做自身必要检查，旧目录结果不冒充新目标结果。见 [TRD-116](issues/TRD-116.md#release-冲突实施2026-12-17)。
4. **处理 review**：读原评论、上下文、后续回复与直接修复提交，先确定最终要求和原问题全链，再修复、核对相邻调用方和 EVM 行为。在自然切片收尾主动更新对应 issue 与已有经验；可复用判断不必等用户提醒，也不必等 PR 合并才记录，但须保留确认边界。

## 按改动检索

| 改动或疑问 | 当前经验 |
| --- | --- |
| SDK/API、协议/链分层、ABI 常量、重复包装、ctx、fixture、无消费者字段、图标、集成验收、冻结缓存与正式 PR 复用 | [RL-01 共享接缝与删减](#rl-01-共享接缝与删减) |
| 持仓、缺价格、disabled market、coverage、缓存、syncing、SWR、slot、owner、空列表 | [RL-02 数据含义与完整性](#rl-02-数据含义与完整性) |
| 钱包余额、Max、rent、SOL/WSOL、isSynthetic、collateral/pay token、cancel/update、Token-2022、ATA | [RL-03 资格条件属于具体用途](#rl-03-资格条件属于具体用途) |
| 网络开关、Provider、Hook实例、class、状态封装、取消、提交互斥、session、pending、部分成功、origin、promise、轮询、设置入口 | [RL-04 入口与状态生命周期](#rl-04-入口与状态生命周期) |
| guard、旧会话、测试输入、宽泛异常断言、失败顺序、精度来源、构建保护 | [RL-05 验证必须能区分错误](#rl-05-验证必须能区分错误) |
| 价格、PnL、liquidation、sentinel、full-close、显示值回写、BigInt、rounding、SDK/WASM | [RL-06 原生单位与计算顺序](#rl-06-原生单位与计算顺序) |
| review 修复、规范冲突、撤回建议、继承代码、最终 PR | [RL-07 最终取舍与修复闭合](#rl-07-最终取舍与修复闭合) |

## RL-01 共享接缝与删减

**2026-12-21 #3468 维护性对照：** 复用 polling helper 先检查结束条件；已有 `usePolling` 成功即停，不能替代持续刷新，`PauseableInterval` 首次立即执行也不等于延后首轮。统一筛选类型时保留“query可选字段”和“UI已标准化必填字段”的合同差异，优先消除完全相同的选中值声明，不为统一名称放宽类型。候选删行统计不能替代行为对照；实际生产固定批与测试独占的小页能力需分别说明。见[维护性复审](pr-3468-review-findings.md#七提交维护性与架构品味复审2026-12-21)。

**构造子订单时显式传递共用字段（2026-12-15，#3466）：** 主单新增路由等只适用于自己的字段时，展开整笔主单再逐项清空会让每个新增字段都依赖子单手动排除。先对照附带和独立入口，共用已有语义一致的减仓参数构造，并让各入口保留自身资格检查。测试把真实子单 mapper 接到固定 WASM，而手工预制的子单只保护后半段组包。见 [R014 与反证](pr-3466-review-findings.md#第四轮维护性与架构复查2026-12-15)。

**已冻结的改单初值可供输入与请求共用（2026-12-15，#3463）：** 草稿已经按订单和会话保存精确 Size 时，显示值可从该快照派生。只保存手工输入，并确认未编辑与手工清空有不同表示，避免加入第二份精度状态或在清空时恢复默认值。验证真实打开入口、仅改单价时的实际 action、主动输入、清空与重开。不同字段的倍率和图表预置价格继续按各自语义处理。见 [R10 和维护性复审](pr-3463-review-findings.md#维护性与精简复审2026-12-15)。

**构造出的多步用例不证明生产需要多步（2026-12-08，TRD-116/Divhead）：** 手工拆真实 SDK 指令后覆盖部分成功，只证明该构造输入可以恢复；是否保留整套状态机还须核对固定 SDK、真实 caller 选项与输出。当前 Pools 在固定版本及现有单操作范围的 1636 组构建、校验均为单笔，可以显式限制单笔并在超出时于签名前拒绝，再删除新建多笔发送；仍保留单笔内准备指令、资金检查、pending/unknown/keeper 保护，以及已有持久记录的明确恢复。此为已核实的维护负担，不扩大为线上资金缺陷。见[定向核实](issues/TRD-116.md#divhead-问题3定向核实多笔-prepare-可以精简2026-12-08)。

**本地化复用先查参数化消息（2026-12-07，TRD-158）：** 新需求给出固定token英文文案时，先搜索已有占位符消息及其真实消费者和译文；`Insufficient {tokenSymbol} in your wallet for gas.`传SOL即可满足指定英文，无需另维护各语言SOL条目。复用Lingui消息不必新增helper或改动原消费者；提取目录时仅保留本次来源/条目差异，避免夹带既有未同步内容，并检查编译后实际插值。见[158本地化优化](issues/TRD-158.md#sol-提示多语言复用核验2026-12-07)，业务`126f389eda`。

**实施条件须有具体阻碍（2026-12-04，TRD-116 Detail）：** 当前适配器字段未赋值、UI没消费或数据要等准备阶段取得，不足以证明功能无法实施或依赖上游补接口。先区分未接线、协议不适用、尚未核实和真正缺失的前置；沿固定SDK／协议核对后，再限定被阻塞的动作／字段，不把局部未知扩大为整块等待产品或后端。已有GMX布局与规则优先复用；“不具备条件”与“范围已拆出”也须分别有证据。见[116条件核实与判断修正](issues/TRD-116.md#detail-表单差异与实施条件2026-12-04)。

**规范必须作用于实际交付结构（2026-12-01，#3337 独立重构）：** 项目在这轮改动前已要求 class 封装有状态代码、链基础设施不依赖协议策略、测试位于所属 `__tests__`，不能将这些一概归为 reviewer 个人风格。通用广播/重发/确认留 lib 并返回结果，pending/origin/订单恢复留 domain，业务类型不从组件倒流；ABI 数字和费用单位在所属模块具名并保留版本依据。按动作拆 builder、按行为组织测试，复用确有共同消费者的金融规则；不要建设空转发层或通用交易框架。TypeScript 判别联合改善消费约束，但不替代外部 payload/ABI 校验。逐提交依据、规则时序与原判断修正见[独立重构复盘](solana-trading-dependencies.md#独立重构与统一实现的差异2026-12-01)。

**同一索引事件的纯解码可独立于读取策略复用（2026-12-15，TRD-89）：** 同一 `TradeEvent` 供图表标记和个人 Trades 消费时，先对照协议位序和 SDK 单位原语，再用两条生产 mapper 从同一事件断言方向和绝对价格。合法值等价及非法输入的实际分歧分别取证。复用 flags 解码和价格转换时仍按消费者保留时间窗、仓位生命周期、分页和失败展示。见 [PR 3468 R24](pr-3468-review-findings.md#第四轮维护性专项自检)。

**无限页的新鲜度和失败恢复查实际页请求（2026-12-17，TRD-89）：** SWR Infinite 在关闭 `revalidateFirstPage` 后可以复用首批缓存，普通刷新触发不证明重新读取；启用该开关又可能在每次续查时读取首批。用生产 hook 在同 scope 注入新记录，断言最终行变化；在后页失败时同时断言健康首批的请求次数。页外关联异步到达时用 SWR 可逐字段比较的普通对象，避免同一键的 Map 内容变化未传播。见 [#3468 实施记录](pr-3468-review-findings.md#增量问题实施决策)。

**维护性review要给能落地的删减边界（2026-12-03，TRD-116第九轮）：** 先比较真实owner的输入/单位/未知与失败语义，再建议复用。Pools费用/rent读取可承接已有Solana成本入口，PDA/ATA包装可接已有原语，但Token-2022不能套Classic-only helper，Storage吞异常不能替代fail-closed pending/floor，向上/向下舍入的同名minimum也不能机械合并。跨runtime/controller的一个副作用只保留一个owner；memo依赖整个新快照时，输入或周期render仍可能反复构造WASM，先缩窄实际依赖而非共享可变simulator。对照/探针支持局部简化不等于已经修复、量化性能或验证新上游组合。具体来源、已复现的双刷新/重算与最小方案见[第九轮维护性review](trd-116-review-findings.md#第九轮维护性架构复用与局部精简)；此前PDA建议只补证，不重复登记。

**2026-12-04 TRD-158精简补证：** 同一事实复用优先于再次轮询：余额为0不能推导ATA缺失，可在原解码快照保留初始化事实供Max；GMSOL user PDA仍归domain，不能为合并请求让generic balances依赖协议布局。原因与已发生效果正交时，删重复枚举、保留独立原因和准备恢复，比叠加UI互斥条件更直接；120组合真实classifier/DOM/WSOL差分先证明候选可行；后续已在原需求线实施，余额/Max实际hook和错误降级恢复另有组合验证。复用RPC helper还要逐项核对caller RPC与全局RPC、signal/timeout和slot floor，不能只看同名method/相同encoding。见[维护性专项及证据](trd-158-review-findings.md#第三轮维护性架构复用与精简验证2026-12-04)，在R005/R012/R013原编号接续，不重复报问题。

**2026-12-04 TRD-158第四轮补证：** 删除一个消费者（如硬拦截）后，回查它留下的单调用包装、可选参数和默认值是否仍有调用方意义。不要借用另一个输入（如把`rent`置为undefined）表达“数据未就绪”，在消费处一次解析就绪状态即可。成本若在一处累加、在另一处按kind反向扣减，应收敛为单一“每项成本”函数，并用判别联合替代只对某一kind有意义的可选字段。新增字段已能表达事实时（`failure`对象），删除并行布尔（`failed`）；能被现有工厂逐字段等价生成的错误不要手写。以上先在候选上用tsc/lint/338项定向测试证明行为不变；后续原需求线组合修复及445项验证见[逐项修复](trd-158-review-findings.md#逐项决策与修复2026-12-04)，历史候选见[第四轮](trd-158-review-findings.md#第四轮实现品味与精简候选2026-12-04)。

**新网络流水线要与同仓库已有流水线逐层对照（2026-12-03，TRD-116第十一轮）：** 为同一协议新增第二条交易流水线（如Pools对照订单）时，逐层检查已有实现：交易解码与canonical校验、钱包消息校验、store指令解码、预算/费用常量、RPC超时与主网校验、签名状态、pending记录转换、SWR刷新key、错误分类、explorer与精度常量。只看新文件内部是否整洁，会漏掉“同一策略两份副本”的问题；还要确认已具名的上限没有被写成字面量。用小差分探针证明可替换（本轮订单解码器以空LUT替换流动性解码器，真实SDK交易12项一致），再建议删除。同时保留必要差异：slot语义不同的tracker、需要minContextSlot的分批读取、协议不同的事件布局都不应合并。 后续P3复核已用六种实际计划funding逐字段差分及订单/Pools回归落地共享原语；保留空LUT、独立ABI白名单、主动主网检查、严格存储和签名前后校验。render-prop/lazy边界与controller纯推导抽拆则因收益不足跳过，不把源码重复一律升级为必须重构。取舍见[十九项评估](trd-116-review-findings.md#p3-verification-20261203)。见[第十一轮](trd-116-review-findings.md#第十一轮与已有交易层和lib原语逐层对照)。

**共享hook不等于单一数据owner（2026-12-03，TRD-116维护性review）：** 上层provider已经读取余额，下层为floor另开qualified SWR key再逐token覆盖时，同名hook仍是两套请求、快照、错误与刷新责任。先核对是否能在现有provider分支应用所需约束，再通过共享tokens/context供消费者使用；不能只删qualified保护或把不同资产／用途的LP/staking源硬并入。真实hook/SWR拓扑验证2次读与单owner1次读，并检查低slot／失败撤销与恢复；这只支持局部精简可行性，不替代实际provider重构验收。纯估值与余额附加也可分开，但临时原型减少WASM调用、同时增加映射时，尚无净简化或性能证据就保留可选。来源：[R048及第十八轮](trd-116-review-findings.md#round18-20261203)，R020原capacity／VI修复不重开，不按新名称重复报同根问题。

**授权落地后的生命周期补充：** 对 pending 操作需要在页面卸载／切钱包后调用的刷新，SWR bound `mutate` 读取的是当前 `keyRef.current`，保存函数不等于绑定旧 owner；仅 `mutate(key)` 也依赖仍挂载的 revalidator。应在已有余额 owner 复用同一 fetcher，捕获原 key／owner／floor，主动读取并向同一仍存续的 app cache 发布；RPC 改变时不能将当前节点读数标成旧 scope。用原A／当前B的独立数量及卸载重挂载验证，不能只数调用。此次真实provider／token／pool hook／WASM／controller组合通过。估值拆分同时删除composer余额参数和重复GLV后备拼装、统一数量合并后，才获得可保留的净简化；不推广为全局缓存可变simulator或所有钱包更新均免重算。来源：[R048／R020实施](trd-116-review-findings.md#r048-与-r020-优化实施与定向复审2026-12-03)。

**优化和复用的可信边界（2026-11-30，#3337）：** `02a7741`只缓存验证过的frozen LUT，mutable仍重读、返回副本，SDK预加载失败允许正式调用重试；“减少等待”不能成为取消验证、缓存可变链上状态或污染后续错误路径的理由。`c9ff8f5`复用订单标题结构及本地化，`09060d8`把失败判定抽为可独立验证的纯函数：先识别真正共享的业务决策，再决定抽取范围。见[系统复盘](solana-trading-dependencies.md#divhead-交易链路修改的系统复盘2026-11-30)。

**禁用能力不等于完成支持调查（2026-12-02，TRD-116 Shift）：** SDK已有simulate_shift/create_shifts时，前端主动禁用只能证明当前未实现，不能归因为协议不支持或外部阻塞。将某能力延期前，先追真实协议/SDK/页面消费者与AC，区分可开发、缺资源与需要产品选择；需求要求显式支持决定时，不能用禁用文案代替该决定。用户批准实现后，回原需求线补齐报价→请求→keeper→余额；通用经验的“按完整需求评价就绪”已覆盖该原则，此例修正了实际应用遗漏。见[TRD-116](issues/TRD-116.md#shift-补齐实施2026-12-02进行中)。

**按完整需求评价就绪（2026-11-24）：** refining 不能把 TRD-151 的聊天按钮、TRD-110 的 wrap 或 TRD-116 的列表切片当作整条需求 ready。按消费者追踪网络身份与真实能力：Solana provider 保留 EVM `globals.chainId`，共享 Hook 若用该值选 SDK，页面显示 Solana 不代表查询已走 Solana；`isSameAddress` 已支持 base58，避免重复修已解决问题。API merged、生产可请求、历史覆盖完整各自取证；本轮 rates 查询成功但30d只有126小时点。旧项目 SQD rebate 已合并也不证明新框架可直接调用或已部署。具体版本与可复核路径见 [refining 调研](solana-refining-priorities-2026-11-24.md)。

**设计代码的正式成果承接（2026-11-24）：** Unification 的 Pasha 已为 Earn、GT/Stake、Referrals 提供正式 UI PR 与独立 Do not merge Tester。前端先核对并复用已有组件、交互、校验和计算，沿数据 Hook 与确认处理判断剩余范围；UI 类型不等于可用 API，空 Hook 不证明后端未实现，toast 不证明真实交易。产品/体验认可与技术 review、合入、真实功能验收分开报告；正式组合须核对共享路由、菜单、跨页链接和 EVM 消费者。协作方式见[交接入口](agent-collaboration.md#unification-的-ui-与前端协作)，固定版本证据见 [DES-88](issues/DES-88.md)、[DES-89](issues/DES-89.md)、[DES-90](issues/DES-90.md)。不重复实现设计师成果，也不擅自修改其开发线。

**项目倾向：** 新网络优先在既有数据流的正确边界适配。新增类、包装、状态、slot 或字段保留需要具体消费者与不能复用的理由；真实来源可用后撤去临时 fixture。删减的目标是减少维护面，不能只按行数判断，也不授权顺手全面重构。

2026-12-15 在 #3468 应用：共享展示若要求 adapter 填未知的订单阈值，再由行组件隐藏计算结果，先追成交价、委托价和费用的真实消费者，把字段可用性收口到已有 formatter。分页取数从同一份具名请求读取来源与筛选，保留 EVM offset 与 Solana cursor 的独立终页条件。对共享传输复用，先对比 HTTP 200 内的 GraphQL 错误、缺失 data 和超时规则，保留各功能的实体校验与缓存 owner。见 [TRD-89 维护性自检](pr-3468-review-findings.md#第二轮维护性专项自检)。

**证据与应用：** [#3193 总评](https://github.com/gmx-io/gmx-interface/pull/3193#pullrequestreview-5789044554)要求清理 fixture、无人使用的机制及复制 mapper；[Divhead 的 #3197](https://github.com/gmx-io/gmx-interface/pull/3197)把 API 客户端纳入 SDK，[直接提交 4f62a4eacf](https://github.com/gmx-io/gmx-interface/commit/4f62a4eacfc0a18381c218488049de766b93dc58)将 ctx 类改为普通对象，并在真实 EVM 操作边界验证。图标扩展沿用[既有 SVG 命名机制](https://github.com/gmx-io/gmx-interface/pull/3201#discussion_r4483355252)。上述为历史 review/提交证据。

**反例与边界：** “当时无人读取”不是永久禁止。显示阶段删掉的订单 metadata 或 refetch，可能被后续 update/cancel 消费者需要。抽取或删除前检索当前调用方和字段流向，验证共享消费者仍收到所需数据；历史调查对 compose 字段的观察只是待核验线索，不是新增缺陷结论。

**集成验收的正式成果承接（2026-11-18，用户纠正）：** [TRD-136 平仓核查](issues/TRD-84.md#按正式-pr-路径复核2026-11-18)中，MarketDecrease 底层和未签名模拟已可用，但共享 PositionSeller 尚未接通。最初以“底层具备条件”推荐独立补最小接线，遗漏了该能力由 Sulliven 的 TRD-84 承接、可能与未公开工作重复的约束。用户明确优先依赖已有 PR，避免为本地闭环构建随后废弃的路径。今后选方案同时判断技术可行性、已有正式成果的覆盖范围及新增修改的交付归属；复用 builder/Hook 不足以证明没有重复实现。先核对目标 PR 的真实消费者、源码和开发线；集成缺口修回所属需求，验收分支只组合成果。查不到 PR 不等于负责人没有实现，也不自动成为接管或新开开发线的依据。本次按用户“无 PR 则暂时停止”暂停；不将这一条件推广为所有任务必须等待 PR 的规则。

2026-11-19 TRD-136 本轮授权进一步明确：已有 PR 的能力无论 PR 状态均采用最新候选，先合入正式成果，只保留当前候选确实未提供的接缝/资源条件。核对源码和来源 ancestry，不能只看 merged/Done，也不能因合并完成就删除正式候选尚未覆盖的 tokenInfo 接线或切回不可信 LUT；本轮实施与三项剩余支持见 [TRD-136](issues/TRD-136.md)。该授权用于本轮集成，不扩大为任意任务自动合并所有开放 PR。

2026-11-20 接续：release #3325 已提供核验过的冻结 LUT，#3294 已提供正式 Pay tokenInfo，因此本轮撤去空 LUT override 与临时 Pay 接线，改用正式来源；保留尚无正式覆盖的 close receive 接缝。独立重建的交付历史合并上游路径迁移时，还需核对旧 hook/test 是否与 canonical 路径并存，删除失效旧路径并验证开发/交付业务 tree 一致；不能仅以 Git 无冲突判断迁移完成。见[实施证据](solana-trading-dependencies.md#五需求上游接续实施2026-11-20)。

2026-11-23 接续：统一交易PR #3337现已提供close receive helper和tokenInfo，TRD-136/playground接续后删除独立selector分支，保留正式Receive行为并将后续交易来源改为3337。旧PR提交作为3337祖先自然保留；用核心文件blob一致和source ancestry确认替代完成，不能仅改README或为“去掉旧依赖”重写全部历史。见[接续记录](issues/TRD-136.md#改用统一交易pr并更新playground2026-11-23)。

2026-11-23 用户授权的历史清理：PR Commits按祖先SHA判断，不代表相同数量的独立业务改动。#3195旧head与release最终head完整tree一致，旧147祖先仍会重复显示；确认后可将已吸收依赖的parent边界接到正式release版本，保留业务拆分、逐提交tree/message及适用merge，重签受影响提交，并核验最终tree不变。必须备份原head、按旧SHA绑定lease更新，连同实际下游映射；新旧历史普通merge会重新引入冗余祖先。不能将所有其他作者/master改动一并当作squash噪音删除；本次授权不推广为默认历史重写权限。见[清理证据](solana-trading-dependencies.md#已吸收依赖历史清理2026-11-23)。

2026-11-23 第二阶段：代码被release吸收不仅来自squash，也可能来自补签/交付重建或选择性适配。清理应以当前release为代码基础、删除被覆盖后变空的迁移提交；混合文件保留真实消费者适配，例如orderInfo.solana，reader/type结构复用release。业务拆分/message/适用merge保留，中间tree会有意更新为release实现，不能同时宣称逐提交旧tree不变；必须核对最终完整tree和release diff一致，映射/签名/必要适配真实存在。最终与release无差异的文件，不应在剩余PR历史里再次引入旧实现再撤销。未吸收master范围独立保留。见[实施记录](solana-trading-dependencies.md#release已吸收实现与重复适配历史清理2026-11-23)。

2026-11-24 重复补丁去重：相同patch-id出现在不同父链时，不能直接删除副本。可把一份原补丁以独立commit放在各副本父节点的共同祖先后，让分叉共同继承；保留后续演进，仅对尚未有补丁的源快照投影。须核对共享commit本身patch-id不变、最终tree/diff一致，以及来源merge/下游映射；有相同tree的merge不因此自动删除。此为本次授权历史整理，不推广为默认扁平化/squash。见[实施证据](solana-trading-dependencies.md#四交易分支重复补丁共享化2026-11-24)。

**Playground 的实验配置一致性（2026-11-18，用户明确）：** playground 本身允许实验能力，应复现 TRD-136 本地验收路径，不能把“常规生产构建”当作必须保留不同 LUT 配置的理由。可共享本地启动/模拟/预览构建的明确配置入口；公开 API/RPC 与本地服务仍按实际环境区分，不宣称数据源完全相同。配置差异必须随产物验证，既有大小/模拟/签名前保护保留，未签名模拟不代替真实下单。历史上此次通过 `build-playground` 与共享无 LUT 模块修正入口（2026-11-20 已由正式冻结 LUT 配置接替），不把实验选择混入普通 `build-app`。

**Playground RPC 构建覆盖（2026-11-21）：** [TRD-136 环境变量改造](issues/TRD-136.md#playground-alchemy-环境变量配置2026-11-21)中主 bundle 替换通过仍不代表独立 Worker 生效；multicall Worker 单独编译并导入中央 RPC。专用转换须同时覆盖 Worker、保留其原 isolation 插件，并扫描最终 JS 与 source map，不能只检查主 transform 的返回值。前端 key 会进入公开产物；2026-11-21 用户随后明确要求 playground 环境文件随分支提交，现按 tracked `.env.playground.local` 执行，不再沿用此前的 gitignore 方案。缺配置明确阻断，不回退失效 key。 2026-11-22 官方RPC从Alchemy assignment迁移到GMX proxy后，旧transform必须显式失配，不能静默构建成忽略用户配置的产物；在原TRD-136线适配当前共享provider入口，覆盖app/Worker及HTTP/WS、各链、开发/生产用途矩阵，普通app继续走官方proxy。用户要求不查看key时，使用临时假配置验证转换契约，部署仍使用原样保留的用户文件，不读取或输出真实值。


**Solana 共享币种组件接缝（2026-11-18，实际页面复现）：** 集成 [TRD-84 #3293](issues/TRD-84.md) 后，平仓按钮已不再等待 EVM allowance，但接收行仍为空。TokenSelector 未传 tokenInfo 时回查 EVM getToken，未知 Solana mint 会直接返回 null；接收列表仍查 EVM reachable graph。修复应向既有组件传真实 token metadata，selector 只列正式 builder 支持的抵押币及 WSOL 对应 native SOL，保留 EVM 原路由；不要扩容 EVM 静态币种表或伪造 swap route。按钮可用、builder 模拟通过不足以证明表单完整，必须走到币种名称、金额、选择列表这些实际消费者。 后续接入TRD-142时，同类路径在TradeBox/MarginField再次出现，向调用方传真实fromToken；因此检查应覆盖所有由MultichainTokenSelector切换回TokenSelector的可达分支，不能只修当次弹窗。

**Pools 共享页面的网络接缝（2026-11-27，TRD-116 原生页面复现）：** 列表数据 adapter 正确仍可能在 GmAssetDropdown 的 `getIcon(-501, "network")` 崩溃；网络图标使用既有 `getChainIcon(networkId)`，header 的链身份也必须取 networkId，不能继续显示兼容保留的 Arbitrum chainId。`selectTokensData` 只有价格，表单需沿实际 Solana wallet balance hook 组合余额，查询失败保持 unknown。同币抵押池（如 USDC/USDC）不能把一个可见输入同时赋给 long/short 金额。以上静态检查和单测不足以代替桌面/移动页面及真实交易验收，具体版本与边界见 [TRD-116 检查点](issues/TRD-116.md#交易提交与页面接通检查点2026-11-27)。

**复用共享UI/设置时同时核对写入范围与EVM状态回退（2026-12-03，TRD-116第十三轮）：** Solana选中时`useChainId`回落为默认结算链，任何以chainId为key的设置都与EVM交易共享；新功能读写`savedAllowedSlippage`等全局设置前先查EVM同类功能实际用的策略（LP为固定`getLpDepositSlippageAmount`），不要让Pools改动TradeBox。复用`GmSwapBoxHeader`等共享组件时，也要找EVM外层的状态修正（如`fallbackUnavailableOperation`），跨页面Provider保留的operation/error须按当前pool/intent限定。反例与执行证据见[R035](trd-116-review-findings.md#r035)、[R037](trd-116-review-findings.md#r037)、[R038](trd-116-review-findings.md#r038)。

**范围延期后核对生产调用契约（2026-12-17，#3468）。** CSV 撤回后，Solana 成交适配器只剩共享历史 Hook 一个生产入口，固定读取单批并异步补 position 签名；测试还在覆盖的同步签名模式不能证明生产有需要。精简前核对测试与生产默认值、少量调用和上限，并区分 Swap 路线关联所需签名和列表链接补全。每源同上限且按游标降序时，满源最末记录已经给出合并前 N 条的下界，可以用输入边界证明裁剪冗余，再拿稀疏页、终页和继续游标做差分。见[维护性专项](pr-3468-review-findings.md#第六轮维护性专项复审2026-12-17)。

## RL-02 数据含义与完整性

**整体有报价不代表当前图表symbol有价（2026-12-30，TRD-398 / #3528）：** 静态token身份与实时价格解耦后，继续追踪下游symbol初始化的精度消费者。部分ticker过期时tokensData仍非空，不能据此结束当前symbol的等待；真正发布pricescale前按当前symbol重新取价并检查，包含首次检查与异步回调之间失价。重试回调可能再次登记等待时，调用方应先清旧pending再执行，避免清掉新等待。已用真实价格过滤/DataFeed复现默认2位及恢复后不修正；2026-12-30正式修复在发布精度前检查当前symbol，先清旧pending再调用，回归通过；固定预览已验证单币过滤后恢复到5位精度、TradingView临时order line真实拖动回传5位价格；当前无已有订单，应用订单编辑器回填仍未验。见[证据与实施方案](issues/TRD-398.md#quinn-价格精度反馈根因与修复可行性2026-12-30)。

**后置复查返回的新事实要传给最终恢复入口（2026-12-15，#3463）。** 验证过期时可能二次查询同一签名。如果期满复查已读到 confirmed，调用方应基于它结算，且保留 RPC 的 slot 和错误。只返回是否过期会让调用方继续根据第一次的空结果显示 unknown。用 null→confirmed 和 null→null 的对照检查 checkpoint、最终状态按钮和 toast，同时保护 RPC 失败仍保留记录。见 [R13 与补审证据](pr-3463-review-findings.md#最终消费者补审2026-12-15)。

**余额字段已知不代表有可展示明细（2026-12-05，TRD-116）：** 给共享余额单元格增加钱包／质押拆分时，不能仅凭两个字段 defined 就启用 tooltip；两项都是零会让原本普通的短横线占位符多出下划线。按已知的原始 LP 数量决定拆分是否有内容，至少一项大于零才启用；保留仅质押、仅钱包及混合持仓，不能按 USD 阈值隐藏小额持仓，也不把未知读数补零。收益／多链等其他有效 tooltip 条件独立保留，修正范围限定在新增的明细条件。见[定位与本地修复](issues/TRD-116.md#零余额短横线被加-tooltip-下划线2026-12-04)；运行验证按用户要求延后。

**复用同名组件仍须核对目标版本（2026-12-04，TRD-116两张GLV截图）：** 需求分支复用GmListItem／Table，但未包含release的DES-98共享表格更新，仍显示旧版圆角底色、行间距和40px图标；官方版本已使用细分隔线、紧凑行和36px图标。名称重复另属Solana传入name合同错误。先分别核对输入字段和目标release的共享组件源码／历史，再承接正式更新，不为Solana另写CSS仿制。移植 Table 时同时核对 CSS、Sorter／Tooltip 标记和加载占位，保留本任务数据逻辑及目标版本已有业务行为；官方样式同步与需求修正分开提交，便于最终 release 交付识别已上游内容。证据见[截图排查](issues/TRD-116.md#两张-glv-截图的数量与样式差异2026-12-04)。本地修复已提交，测试和完整 review 按用户要求延后，不能把源码对齐当作运行验收。

**共享组件与同名指标仍须核对原站统计口径和完整业务身份（2026-12-04，TRD-116用户验收）：** EVM的GM poolValueMax之和与GMTrade的Store托管代币余额价值都被标为Pools TVL，但来源、范围和含义不同；完整性回归通过也不能证明选对指标。以原页面最终hook和主网余额核对口径，不能直接加GLV估值凑总额。静态GLV名单仅两项也不能证明其余全属未支持RWA，本次漏掉的第三Crypto有完整10成员/API覆盖；逐mint核对最新官方分类、成员和真实价格支持，再说明能力边界。GlvInfo.name 是可选自定义展示名，常规 GLV 留 undefined 让共享 formatter 输出 GLV；token 身份名独立保留，不能把前缀与币对拼好后再次交共享 formatter。证据及历史误判更正见[本次排查](issues/TRD-116.md#pools-tvl六个-glv-与共享显示排查2026-12-04)。第三 Crypto 登记和名称适配已落本地，运行验证仍待统一执行；TVL 继续暂缓。

**同日EVM对照补充：** 保留API覆盖／freshness总额保护，不代表需要让API汇总额额外等待独立RPC/WASM的LP估值。TRD-116顶部加了depositMarketTokensData／marketErrors门禁，API正常时GM账户或SDK失败也会隐藏总额；EVM顶部API路径不依赖这一LP来源。按最终使用字段限定可用性依赖，区分“金额算错”与“独立来源故障导致不展示”，静态链路及本轮63市场实际对账见[前端接线核对](issues/TRD-116.md#对照-gmx-evm-核对前端-tvl-接线2026-12-04)。未运行故障回归，不宣称已修复。

**局部可用不能直接汇总为完整总额（2026-12-03，TRD-116第十五轮）：** API coverage按市场局部降级时，健康市场仍可展示／交易，但对当前集合reduce得到的只是已覆盖子集；逐项错误表为空也可能因为缺失市场根本没有进入compose。沿来源全集→merge/coverage→聚合集合→最终总额标签检查完整性，通用错误banner不能替代unknown／明确partial语义。用完整1000→缺900市场→恢复1000反证真实总额消费者，同时保留健康市场局部可用，不把总额保护扩大为全页封禁。真实merge/coverage及React18 provider/页面TVL反例见[R046](trd-116-review-findings.md#r046)；合成金额与受控selectors不代表线上资金流出。

本次修复已将市场来源 `marketsError` 接入 Solana 公共总 TVL 资格，coverage/request/stale 时总额未知；不使用混合钱包错误的 `base.error`，避免无关个人余额 RPC 故障隐藏公共总额。正式回归同时核对健康池真实 WASM 价格、disabled 排除、无关 wallet 错误及恢复；修复前六目标失败中的三项属于该总额遗漏，修复后通过，见[修复复审](trd-116-review-findings.md#r045-r046-repair-20261203)。沿现有聚合 owner 维护完整性，不新增缓存或把局部降级改成整页封禁。

**保留显示快照不传递交易资格（2026-12-03，TRD-116第六轮）：** 价格hook在短grace保留最后正常tokensData并同时报告request/error时，新消费者只接数据会绕过既有availability契约；池估值isStale=false也不能证明oracle可用。按动作将必需价格源的资格贯通quote、最终error/canReview、既有review的onConfirm及提交期predicate，保留只读快照且局部coverage仅影响相关市场。用健康→已有review→仅价格刷新失败→恢复验证最终动作，不只断言上游error。真实价格/池hook、SWR、WASM及controller反例见[R016](trd-116-review-findings.md#r016)；submit受控，未据此声称已签名/广播或损失。与R015“不必要来源不能扩大阻断”同时应用。

**来源错误按动作消费，阻断原因须到最终用户（2026-12-03，TRD-116第五轮）：** 共用余额hook不代表每种动作都依赖全部余额。withdrawal支出wallet LP且prepare独立核对SOL/LP/fee/rent时，普通collateral读取失败不应无条件撤销其review资格；若确实必须阻断，错误须进入最终error，不能只得到无原因的false。成功→仅该源失败→恢复的真实余额/SWR/controller反例见[R015](trd-116-review-findings.md#r015)。与R005的支付余额freshness同时保留：不能为了恢复可用性删除deposit支付未知或LP过期保护。 **第十二轮修复反证：** 把全局错误收窄为“仅Deposit依赖”仍不充分：GM→GLV同属Deposit，却支出独立holdings里的GM。按实际pay mint/marketTokenAmount及支出owner枚举消费者；用健康→仅无关源失败→恢复与GM不足、普通币支付未知的对照检查最终error/canReview/prepare。该同根遗漏已重开R015，不新增编号。

**持仓数量fresh不证明估值账户fresh（2026-12-02，TRD-116第三轮）：** 将确认/keeper floor接入LP holdings后，还要单独枚举Market/Mint/GLV/VI等估值来源。通用RPC helper丢弃context.slot、SWR按响应墙钟更新freshness时，数量可已追上slot300，估值却接受slot100并改变供给/价格，最终hook仍isStale=false。按来源保留身份/slot与接受资格，验证新事实后旧响应、跨刷新、RPC切换及最终估值/quote，不能只检查holdings floor或一次mutate。账户源失败也须从资产身份全集反证：仅pool accounts error撤销current可能让GM progressive与GLV一样消失，估值撤销不应抹掉已知身份。真实RPC/WASM/hook反例及归因见[R009](trd-116-review-findings.md#r009)和[R001补证](trd-116-review-findings.md#r001)；未据此证明绕过模拟或资金损失。

**带 key 的 SWR 仍可能返回别的范围的数据（2026-12-01，旧 GMTrade #1110）：** 审查新 Hook 时同时检查上层 SWRConfig。`keepPreviousData: true` 会在新 key 缺缓存时返回上一 key 的数据，key 含 duration/owner 本身不能证明返回值归属；请求失败且 loading 结束后，忽略 error 的消费者会将旧范围冒充当前范围。按数据身份局部关闭保留，或显式标记旧身份并阻止误展示；覆盖“旧 key 成功→新 key 失败”的消费者路径。此例仅静态追踪，见 [TRD-226](issues/TRD-226.md#2026-12-01--pr-1110-代码审查)。

**错误范围与最终可见数据（2026-11-30，#3337）：** `89feb19`/`15900be`把缺价格、config/values和账户转换的coverage限定到受影响市场；整体过期/全部缺失仍阻断。按真实消费者决定数据是否关键，fee discount在本路径只高估预览且不参与下单的事实不能扩成通用金融降级。`4cfb0af`/`799ef32`/`fc3d255`区分有界index syncing、RPC节点落后和真正失败，贯通确认slot floor、API host/owner、SWR freshness及在途poll；tracker接受新slot或调用mutate不证明页面可见。验证最终hook数据/error/syncing及实际操作资格，保留旧快照不等于可当新鲜签名依据。见[系统复盘](solana-trading-dependencies.md#divhead-交易链路修改的系统复盘2026-11-30)。

**单次读取的 slot 单调不等于跨刷新新鲜（2026-12-02，TRD-116/#3407）：** 详细重读 #3337 后复审，发现 holdings 虽有批次内 minContextSlot，初始发现却不接已接受快照或 keeper 执行 floor；实际 Hook 在 slot200/wallet100 后接受 slot100/wallet150 且仍 fresh。核查 floor 的生产、持有、传参和最终消费，覆盖普通轮询、主动 mutate、重挂载/恢复；不能以存在 minContextSlot 或 refresh 调用代替端到端保证。上一轮自检遗漏最终余额跨次回退，APPROVE 已撤回；证据和范围见[增量复审](issues/TRD-116.md#读完-3337-详细经验后的增量复审2026-12-02)。 后续修复 `923914b18e` 在清 pending 前持久化 keeper floor，读前/读后及最终 Hook 同时核对，拒绝刷新时另外通知消费者，避免 SWR 保留旧值却不设置 error；SWR 深相等可能保留旧对象，不以对象引用判定新快照。定向消费者反证和恢复/storage 边界见[修复复验](issues/TRD-116.md#余额-slot-下限修复与复验2026-12-02)。

**自审经验必须进入可反证的 review ledger（2026-12-02，TRD-116/#3407）：** 上一轮已读过“refresh/mutate 不等于最终 hook 新鲜”和 ABI 具名常量规范，却没有把它们逐条映射到触发路径、最终消费者和能失败的验证，因此过早给出 APPROVE。后续 T2/T3 自审必须记录最高风险 invariant 的“经验→路径→最终效果→证据/结论”，至少覆盖一个新事实后旧结果迟到的反例、跨实例/恢复边界和实际多步部分成功组合；不能以测试数量、存在 `minContextSlot`、调用 refresh 或单独 seeded 状态替代。结论门要求每条关键 invariant 都有“错误时会失败”的证据，否则只能写关键证据不足。入口已落实在 [gmx-pr-self-review](../.agents/skills/gmx-pr-self-review/SKILL.md)。

**降级还要覆盖身份发现源，而不只覆盖价格源（2026-12-02，TRD-116复审）：** 保留缺价持仓的progressive后备行，不代表RPC账户源失败时仍有资产身份。若失败先变成空列表，再用该列表派生mint查询及progressive全集，正常行和后备行会一起消失；必须沿来源→身份→余额读取→后备展示反证。Solana GLV原始零cap也不能直接交EVM的min(cap)消费者：容量headline已适配，不证明composition的TVL/CAP同义。真实hook/渲染与固定WASM反例见[当前复审](issues/TRD-116.md#当前-head-深度复审2026-12-02排除-3337)；区分合法配置边界和当前部署是否已触发。 **2026-12-03修复后反证：** 静态GLV身份和owner/RPC known Set保护了RPC故障，却不能证明GM身份已与API估值集合解耦。partial values合并会跳过config，raw整体过期会变undefined；若progressive仍只从当前raw枚举，known Set即使保留mint，后备组件先遍历progressive也补不出行。沿“已知身份保存→当前全集枚举→最终DOM”分别断言，并补partial/expired→恢复及完整total资格。真实React18/WASM/后备DOM反例见[R001重开](trd-116-review-findings.md#r001)，属于原invariant的漏边界，不新增重复问题。 **同日修复落实：** 已核验的静态支持 mint 负责 holdings 发现，network/RPC/owner 负责 scope，当前 API 只负责估值；首次无快照也须能发现资产，不能只保留旧 owner 的 known Set。身份全集扩大后，总额应区分“已核验双零且无价”（不影响总额）与“非零缺价／数量未知”（不能给部分总额），再以真实总额消费者和 controller 资格反证，见[R001修复复审](trd-116-review-findings.md#r001-repair-20261203)。

**同页所有余额与组合读取方分别闭合（2026-12-02，TRD-116第二轮）：** LP hook的floor保护不覆盖另一路支付代币SWR；真实RPC返回slot低于已知确认下限时，新controller仍可能显示旧支付余额并允许review。逐一枚举wallet、LP、staking、native与GM-as-pay的读取入口，不以某条余额已fresh代替全表单新鲜。共享组件适配也逐个检查筛选及计算：正常列表排除disabled而后备只接无价格项，会共同丢掉priced持仓；GLV市场图消费gmBalance不代表backing图也按vault权重计算；Buyable已opt-in协议maxPrice不证明composition同步采用。按简单独立样本追到最终字段/图/资格，继承代码的旧行为与新消费者归因分开。证据及边界见[R005–R008与第二轮账本](trd-116-review-findings.md#第二轮最大深度只读审查的实际范围与证据)，不把显示/可review缺口夸大为可广播或资金损失。

**要保护的行为：** 资产仍存在时，缺价格、请求失败或市场禁止新开仓不能被表示为零资产。区分零、空、未知、部分、过期；首次失败和带缓存刷新失败应分别处理。保留缓存需核对 owner、来源和本次列表，不能跨钱包复用或无限沿用过期值。

**运行态与结果展示范围（2026-12-01，TRD-116实际页面）：** owner级签名互斥/pending恢复是必要全局状态，但completed/cancelled提示和终态链接还须按请求所属GM/GLV过滤；否则GM取出后切GLV会误显示GLV已完成。保存已核验的request identity供UI判断，不在换池时清除全局pending，也不解析opaque intent来猜所属池。回归同时核对本池终态可见、其他池终态隐藏、其他池pending仍可查询且阻断重复请求。来源：[TRD-116](issues/TRD-116.md#005-doge-gm取出人工操作后链上与页面核验)，`11db04eba8`。

**相同意图再次操作（2026-12-02，TRD-116真实交互）：** 完成事件用于清空表单时，不能保留未消费的completedIntent并在每次输入变化时匹配；再次输入同样金额会被旧事件立即清空。按owner原子消费已处理的完成指令，保留终态回执与全局pending；回归覆盖完成→清空→相同金额再次输入→新review，而不只测一次完成或改成另一金额。重试新review也不应携带上一次拒签错误，但当前准备/余额/在途错误不能一并隐藏。来源：[TRD-116相同金额](issues/TRD-116.md#相同金额再次输入被旧完成事件清空2026-12-02)及拒签修正`3a5e3933d3`。

**证据与应用：** #3193 的[缺价格隐藏持仓](https://github.com/gmx-io/gmx-interface/pull/3193#discussion_r4466217370)、[刷新错误态](https://github.com/gmx-io/gmx-interface/pull/3193#discussion_r4483646280)、[Sulliven 指出 disabled market 仍有仓位](https://github.com/gmx-io/gmx-interface/pull/3193#discussion_r4490450787)共同支持此判断。调查时静态读取的 snapshot 保留本次 API 仍列出但无法 compose 的旧项、标记 incomplete，缓存按 owner 隔离；这只是当时实现，未重新运行行为验证。

**同步等待与请求失败需分开（2026-11-19，诊断复现）：** [TRD-136 仓位警告闪现](issues/TRD-136.md#开仓后仓位刷新警告闪现定位2026-11-19)中，提高交易确认 slot floor 后、API尚未返回时，账户 Hook 就将 pending 转为 error，导致即使接口成功也短暂显示刷新失败。验收需覆盖“延迟后成功”的在途渲染，而不只验证 await 后终态。修正提示语义时仍须保留 floor、旧快照拒绝、真实失败/超时提示及交易禁用，不能用隐藏警告解除数据保护。随后实施以独立 isSyncing 传递等待状态，主动 mutate 的失败另由 slot tracker 保存并在成功快照后清除；仅删除 pending error 不足以保留失败提示，且不能只改列表而遗漏 TradeBox 的等待保护。实现与接续见[修复记录](issues/TRD-136.md#开仓后同步警告修复交付2026-11-19)。

**有区分力的核验：** 按影响选择“持仓存在但缺一项价格”“已有仓位的市场 disabled”“刷新失败后恢复”“切换 owner”。追踪原始列表、compose、selector、计数、展示与可操作性，不能只断言数组非空。新鲜度/禁止操作策略须按当前契约决定，历史缓存做法不能自动推广。

2026-11-27 TRD-116：SDK/WASM要按固定binding核实所有权和输入契约。MarketGraph必须先插入market再更新token price；虚拟库存参与LP价格影响时须读取正式RPC账户，不能关闭该影响来让preview通过。`insert_glv(model)`借用/复制，调用方free；`CreateGlvWithdrawalsBuilder.build_with_options()`通过`__destroy_into_raw`消耗builder，调用方再free会抛null pointer。估值和预览每次独立模拟器，避免模拟变更累积。历史价格fixture须固定JS Date到参考时间；GLV按poolValue*balance/supply估值，与先截断whole GM price再乘余额的差异须按原子余额推导界限，不能随意放宽容差。详见[TRD-116](issues/TRD-116.md#glv-与流动性预览实施切片2026-11-27)。

**真实消费者反例（2026-11-16）：** [TRD-70 本地联调](issues/FESOL-19.md#trd-136-真实钱包联调发现的余额接线修复2026-11-16)中余额 Hook 成功但共享 TokensData 未合并 balance/walletBalance，TradeBox按未知余额显示不足。核验必须走到共享验证/展示消费者及 loaded flags；合并时按当前 owner/network，未知与错误保留 undefined，合法0保持0，并验证 funded→切换/错误→zero，不能用一次 RPC 成功代替业务接线验收。

**验收保护补充（2026-11-17）：** 同一余额接线修复在本地类型/行为测试通过后，远端零warning lint仍因import顺序及回归用例的JSX临时对象失败。相关修复/接缝除行为验证外须运行既有适用lint；测试文件同样受规则约束，不能以“只改测试”跳过。该次最小清理保留funded→undefined→zero断言及owner/network余额清除语义，不删除测试或放宽规则消除失败。

**隐藏消费者重新启用（2026-11-16）：** [GMTrade #1096 / FESOL-115](issues/FESOL-115.md)恢复 FEES 列时，旧 formatter 将接口 null 显示为 `$0.00`。已有函数也须按新启用场景核对未知、不适用与真实零的显示契约；区分旧逻辑存在与本次首次暴露。移除提现 PDA 聚合则应核实当前接口 owner 已是钱包，不能用旧注释推定回归。

**Solana LP 容量不是 EVM 储备公式的同义字段（2026-11-27）：** TRD-116 对照固定 SDK `7fe4008292ff` 发现，提取上限还受 MaxAfterWithdrawal 正向 trader PnL、储备值向上取整影响；用共享 EVM 可用抵押流动性只能得到部分约束。保持共享页面，在 PoolsData 边界提供协议SDK容量结果；错误/缺数据保持未知，不用旧公式回退。GLV配置的零值也须按协议判定“零cap”还是“无限制”，不能按字段名机械搬运。 TRD-116实现中amount/value零cap独立不限制，禁用组成池不计入容量，每池先clamp再求和以免超限池抵消其他池容量；vault cap估算不能当作含费用/价格影响的执行报价。 GM的USD存入上限也须核对price端点：固定协议按collateral maxPrice校验，Solana展示显式opt-in maxPrice并用适配后的deposit LP价格换算，EVM保留midPrice默认；tooltip与headline使用同一口径。见 [TRD-116 协议核验](issues/TRD-116.md#协议可卖出量与异步确认回归2026-11-27)。

**同地址也可能换了钱包连接器（2026-11-27）：** TRD-116自审发现，地址/网络/金额相同不代表签名会话相同；Phantom与Solflare可暴露同一owner。把明确选中的walletId发布到session，并作为review、异步结果与发送guard的依赖；不要用每render变化的sign函数identity代替业务会话identity。受控测试应覆盖同地址切连接器后旧review失效，以及签名等待期间guard变false。见[TRD-116回归](issues/TRD-116.md#同地址钱包切换保护与共享回归2026-11-27)。

**P2修复后的具体保护（2026-12-03，TRD-116）：** 执行确认floor与各来源普通读取watermark必须分开：前者跨来源约束已发生事实，后者只保证本来源不倒退。把每次holdings轮询slot广播成全来源floor，会让另一读源持续“落后”；重载时也不能用较新的普通poll水位覆盖已持久化的execution floor。Market/Mint、GLV、VI、collateral均保留owner/RPC/来源范围context并在接受结果时重查floor，最终字段与review资格消费同一判断。另核实SWR手动mutate拒绝可能保留旧data且不更新hook error；本轮估值与qualified余额将成功快照/失败作为同一key的显式结果发布，失败撤销可交易资格，独立可核验的持仓身份/数量继续展示。真实hook失败→恢复和late result反例见[十四项P2修复](trd-116-review-findings.md#p2-verification-20261203)，不能只断言mutate被调用或RPC参数正确。

**游标续页复用缓存时保留最新记录的刷新路径（2026-12-17，#3468）。** 调整 SWR Infinite 的 `revalidateFirstPage` 后，普通 refresh/focus 即使运行外层 revalidator，内层也可能直接使用旧首页。用同一账户从无新成交到索引出现一笔成交，断言最终表格出现该记录，再独立验证向后续页不重复读取健康首批。显式 `mutate()` 的整链重读也需和失败游标定向重试区分。真实 Hook/SWR 受控反例及保留条件见[目标复审](pr-3468-review-findings.md#第五轮目标深度复审2026-12-17)。未对生产账户注入故障。

**成交历史的前置查询失败也要进入可重试错误态（2026-12-18，#3468）。** 单仓查询先解析仓位生命周期，再请求该范围的成交。解析失败会阻止成交请求，单看成交查询的 error 会把这条路径当成空结果。错误态应消费本次查询链上当前失败的步骤，重试该步骤并验收恢复后使用原仓位范围。普通历史、带筛选的真实空结果和已有可用数据分别保留其状态。见 [TRD-89](issues/TRD-89.md#3468-首次加载失败空态2026-12-18)。

## RL-03 资格条件属于具体用途

**已资助、已初始化、仍需支付分开判断（2026-12-04，TRD-158深度review）：** 合法空System ATA不能当作已初始化token账户，但关联账户程序只补rent差额；保守预算若只做initialized/absent二分，仍可能错误拒绝足额多步动作。用固定WASM合法计划、独立rent算式和初始化账户对照核验首次签名资格，不把少见可构造状态说成实链普遍故障。钱包资产列表需全mint与Max准备预算只需可用抵押mint属于不同消费者，不能机械共享过滤。后续原需求线已只抵后续未准备、不可执行且空数据/space0的System ATA，按地址一次、封顶rent；exact/少1lamport回归恢复原实现时失败。具体反例及归因见[TRD-158 R001/R005](trd-158-review-findings.md#r001独立依据与最小反例)。

**支付来源与错误scope按真实消费者划界（2026-12-03，TRD-116）：** GM-as-pay的资格取实际LP支付字段余额，不能继承无关collateral源失败；同一readiness须贯通review、confirm回调与sender，已有review后余额变unknown也撤销资格，不能仅禁按钮。owner级pending继续全局阻断，无pending失败绑定opaque intent，已知失败恢复保留经验证pool identity；全局storage/refresh/gate错误清旧失败scope，避免被上一intent隐藏。保留SOL/rent独立预算、严格存储及钱包锁，见[逐项评估R015/R037](trd-116-review-findings.md#open-verification-20261203)。

**同一来源隔离要双向验证（2026-12-03，TRD-116第十六轮）：** 修复“普通collateral错误不阻GM-as-pay”后，还须反证“LP/staking失败不阻普通collateral存入”。混合 `pools.isStale` 即使只在一处定义，也会把无关holdings失败传到review/confirm；最终error不消费balancesError时只剩静默禁用。真实pool hook/WASM/quote/controller的健康→已有review→仅holdings失败→恢复证据见[R015](trd-116-review-findings.md#r015)，必要支付余额／估值失败对照仍阻断。不能通过删除整个stale guard修复，须保持每路来源和实际用途的资格边界。 同日修复将controller估值资格接到独立marketError，实际支付字段继续判断walletBalance；真实holdings读取／WASM／quote／form复验只使LP来源失败，存入与已有确认保持可用，支付未知和估值失败仍阻断，见[修复证据](trd-116-review-findings.md#r015r008-修复与定向复审2026-12-03)。 复核“无提示”须检查表单以外的page/provider：本例详情页已有通用警告，缺的是动作相关原因；不能把局部error undefined写成整页静默。

**GLV正cap修复的精度边界（2026-12-03）：** 成员amount/value cap针对post-deposit持有量；GM-as-pay与新minted GM都计入。value须按固定SDK的post-deposit池价值/供给算到USD20，不能先截断整GM价格再乘余额，也不能无依据“price+1”以保守代替精确判断。独立GM-as-pay样本exact cap通过、cap少1atom拒绝；正常collateral路径仍受同一guard。Model不校验的Market Enabled位在quote入口补齐，API disabled在controller最终资格再次消费，资产后备展示继续保留。此条不代表真实keeper验收，详见[R012/R013修复](trd-116-review-findings.md#p2-verification-20261203)。

**真实SDK报价成功不代表协议动作资格完整（2026-12-03，TRD-116第四轮）：** 固定WASM的GLV model累加余额/计算mint，不校验keeper的成员post-deposit amount/value cap；已有容量headline也不是本次动作guard。满正cap仍可产生正输出、通过unsigned build/validate并在真实quote hook/controller中允许review，见[R012](trd-116-review-findings.md#r012)。原始Market关闭Enabled并同步API disabled后，价格/流动性模型仍可报价，而创建程序会拒绝，见[R013](trd-116-review-findings.md#r013)。第十二轮发现修复把原始Enabled检查只放在Deposit分支，Shift源/目标仍只依赖API标志；API尚未更新而RPC已disabled时，真实WASM/build/validate继续通过，固定协议create却要求两池Enabled，故同根重开R013。必须逐动作核对所用原始账户，覆盖API/RPC更新先后与源/目标两侧。逐项对照SDK模型、创建阶段与keeper阶段，沿同一条链检查最终按钮；不要用创建simulate替代keeper规则，也不要因后续simulate可拒绝就显示已知不可用动作。保留资产身份与禁止存入分开；每条按实际可达阶段限定费用/资金影响，不把模型缺guard外推为已发生损失。

**交易效果、入口与资金预算按用途划界（2026-11-30，#3337）：** `f3db53c`把increase准备position和decrease要求既有position分开，原子创建不保证keeper随后执行顺序，因此limit附TP/SL不能仅靠构建成功放行。`89feb19`让Pay候选/清空行/已有TP-SL只读对应builder能力；`a924bf7`让cancel只依赖所需accounts，不继承update的position-kind限制，并接图表入口。原子拆组、SOL→WSOL及Max须一起核对：本笔模拟后余额覆盖后续network/keeper/rent/wrap，区分保守上限和精确估算，不重复加buffer；准备成功后的资产形态进入恢复与退款判断。操作资格及资源模型不能机械复制到其他操作/协议版本。见[系统复盘](solana-trading-dependencies.md#divhead-交易链路修改的系统复盘2026-11-30)。

**租金接收人与资产所有者分开判断（2026-11-26，自审）：** [TRD-157](issues/TRD-157.md) 旧站修复中，exchange owner 拥有 GT Bank payout，不代表账户 rent 也归 owner。资格判断应覆盖统计金额/count 和实际交易构造；只隐藏按钮或提交前刷新同一缺失筛选均不足。旧 IDL 将新 receiver 暴露为 reserved 时，先核实协议保留布局及零值语义，再用 shipped IDL 的真实 coder 配合固定字节 fixture 验证；未知/解码错误不得默认可领取。共享 builder 的所有调用方一并接续，并保留 owner 的合法收益。此为旧 GMTrade 修复经验，不授权新 GMX 引入旧 SQD/后端；离线验证与真实链上验收分开。

**要保护的行为：** 钱包能持有某 mint，与它可作抵押或 pay token 是不同资格。`isSynthetic` 等标签不能未经消费者语义核对就复用于余额过滤；读取后的展示筛选也需要单独确认。ATA 的合法零余额与损坏数据要区分，不能全部吞成零。

**证据与回归风险：** [#3195 评论](https://github.com/gmx-io/gmx-interface/pull/3195#discussion_r4483348370)明确指出当时 WIF/BONK/PUMP 等真实资产仍能持有，PUMP 涉及 Token-2022；修复 `ae69b848ca` 后有 [11 月 6 日 reviewer 确认](https://github.com/gmx-io/gmx-interface/pull/3195#pullrequestreview-5800286122)。[11 月 9 日提交](https://github.com/gmx-io/gmx-interface/commit/2ad57a5c3bc21ced95528290c976ff757004cd8e)又引入 `!token.isSynthetic`，调查读取的 head `2495be234e` 仍有该过滤。不能推断作者动机，也未在本轮运行余额复现。另见[预充值、system-owned 空 ATA](https://github.com/gmx-io/gmx-interface/pull/3195#discussion_r4492569684)的合法状态判断。

**适用条件与冲突：** 当时上游 Solana Tokens 规范“排除 pay tokens 和 balances”的表述，与具体钱包资产 review 存在语义冲突。遇到相同情形先说明具体视图/消费者和冲突证据，核实当前最终约定；未明确时澄清，不机械复制任一过滤，也不自行改上游规范。历史 token 数量不是长期常量。

**有区分力的核验：** 选当前配置里“能持有但不能作抵押”的真实 mint，沿配置→reader→mapper→钱包列表检查，并按影响覆盖 Token/Token-2022、合法空 ATA 与 malformed 数据。必须确保输入确实到达被测分支。当前条目用于预防与核验，不授权修改 #3195。

**2026-11-17 接续：** 最新 #3190 `9896a85fbc` / #3195 `666fa1669a` 已恢复配置 mint 全量 reader/list；本地交易线接续该正式候选并撤掉旧 GMSOL_BALANCE_TOKENS 过滤，未修改他人原 PR。当前代码已有 WSOL/WGMX 图标，旧“缺图标需回退”不再适用；需以目标版本实际资源核对，不能永久保留历史兼容。

## RL-04 入口与状态生命周期

**展示身份与实时数据资格分开（2026-12-23，TRD-398）：** 价格过期可以阻止交易，但不应顺带销毁仍选中的图表。后台暂停轮询后，Solana tokensData过期导致symbol消失、TVChart卸载widget；修复复用EVM“静态身份+实时价格”的分工，通过已有懒加载chart provider提供Solana metadata和归一化symbol/倍率，实时chartToken仍只来自有效数据。不要为保留图表加第二份缓存、伪造零价格、延长TTL或全局开启后台轮询；同时检查SOL/ETH隔离、WSOL/SOL映射、倍率、未知地址和恢复。选择器回归应断言身份保留且价格仍缺失，生命周期再用真实组件/浏览器确认。见 [TRD-398实施与验证](issues/TRD-398.md#修复实施与交付2026-12-23)。

**全量开关与隐藏入口须覆盖初始化前和恢复后的消费者（2026-12-22，Solana发布准备）：** config/ab.ts 将share改为1已有旧false迁移，但index.html在应用迁移前直接读旧存储，会先按另一网络预取。按实际全量发布语义同步最早消费者，不另建AB迁移框架。相反，隐藏Market graph按钮不使缓存选择失效；在已有owner渲染前统一解析有效页签，菜单、普通内容和Swap共用，避免effect后置校正先挂载坏组件。上游若已把启动读取集中给预取和错误上报共用，冲突解决也应在该 owner 同步全量语义，保留其他实验项的 preview/override 及默认值不持久化契约；不能只改预取或抹掉上游环境限制。2026-12-23 的 #3471/#3476 组合已按此解决，旧 disabled override 的反证命中多余 EVM 请求。真实Chart跨网络/模式回归在原源码按预期失败，12种启动缓存组合通过；代码和验证边界见[发布准备记录](solana-release-ui-availability-2026-12-22.md#三项发布准备的实施与交付2026-12-22)。

**报价缺失时保留非空输入，也要保留主动清空意图（2026-12-22，TRD-429/#3516）：** 在共享报价入口返回 undefined 能阻止错误零值回填，但原输入同步 effect 可能也因此跳过清另一侧。验证“有效→无效→清空 Pay/Size→focus 另一侧→有效”：单纯 focus 旧派生金额会改变计算来源，价格恢复后重新填回已清空金额。不能只断言无效价格下原 Size 保留；沿真实输入 owner 检查主动清空及恢复。修正应留在既有输入 owner，不用伪造零 quote 或新增镜像状态。见 [R001 的受控组件反例和证据边界](pr-3516-review-findings.md#r001-的反例与证据限制)，后续已在现有字段 handler 按联动开关同步清空，未增加状态或改变报价层；Long/Short、USD/token、联动/独立模式真实组件回归通过，移除新增 handler 时联动用例失败。部署复验另记，不扩展为自动提交或资金损失结论。

**无效表单报价不能回写成用户零输入（2026-12-22，TRD-383）：** 路由在假设触发价下触发池PnL上限后，SDK返回零输出可以表示不可执行；共享TradeBox把对应零Size写为空字符串，又让金额校验遮蔽价格错误。先在已有报价入口阻止无效限价报价，并让相同规则驱动字段提示，保留用户输入；不要删除池保护或用旧报价伪装可提交。验证必须覆盖实际Pay→报价→输入同步和无效→有效恢复；单独数学或输入组件均可能不复现。同日固定预览解除版本阻塞后发现，外层`selectTradeboxTradeTypeError`仍将缺报价转成通用计算错误，遮蔽已修正的底层价格提示；回归须断言最终trade-error selector/button，不能用`getIncreaseError`单独通过替代。完整widget测试还要核对seed顺序，后写trade options可能把路由支付换成直接支付。见[TRD-383修复](issues/TRD-383.md#qa-13-修复交付2026-12-22)。

**自动恢复旧交易时保留当前表单意图（2026-12-15，#3463）：** 复用手动状态查询时逐个检查成功或部分成功的消费者。钱包 session 和 origin 一致只证明有资格查原签名。旧准备交易的已确认 wrap 经过通知回调，仍可能在新页面把当前 Pay 从 SOL 改成 WSOL。自动恢复应给出已有资产及签名，手动确认或和当前草稿明确绑定的操作才延续原表单切换。验证要挂起 RPC，随后观察当前表单和零签名、零广播。见 [R08 和当前复审](pr-3463-review-findings.md#release-交付分支深度复审2026-12-15)。

**后台恢复复用通知时检查展示副作用（2026-12-15，#3463）。** 沿终态事件追到 toast store 和共享展示层，挂起旧签名 RPC 后先显示独立通知，再核对结果到达时是否调用全局 dismiss。清掉 checkpoint 的终态通知需要携带原签名，失败、过期和部分成功分别保留各自证据。见 [R14、R15 与补审证据](pr-3463-review-findings.md#最终消费者补审2026-12-15)。

**批次边界会改变失败证据的含义（2026-12-10，#3337）：** 单一计划里已确认签名可代表前序准备。把独立命令批量签名后，前一笔已确认也可能是已完成的撤单，不能交给单计划分类器推导为账户准备。按失败步骤保留证据和按批次保留已完成结果，分别验证通知、签名和后续未发送步骤。并行收集签名时，检查真实模拟调用时序，避免用静态校验后的 `simulated` 事件代替签前 RPC 模拟。[#3337 增量审查](pr-3337-maintainability-review.md)

**未知结果的人工退出绑定真实请求，不能伪装链上失败（2026-12-07，TRD-116/Divhead）：** owner级持久pending可能永久阻断所有Pools；在原runtime提供最小unknown出口，明确explorer与重复操作风险，确认时重查session/request/signature/来源和资格。RPC失败、processed、有效lifetime及已知创建确认不当作掉单证据；expiry第二次读取观察到的确认也必须保留。仅成功删除并读回active记录后停止其poll，不自动重签／重发；普通toast关闭不清pending。其他表单旧review和解除前开始、之后才返回的prepare同样要失效，刷新期间新prepare／confirm须读共享busy；sender自有isIntentCurrent继续表示用户意图／数据资格，不能把其自身busy或新写pending混进去导致发送自我撤销。用户选择简明实现时无需额外archive／多请求框架；内存通知不是持久历史，解除不取消链上交易。真实sender旧反例、删除失败／二次确认／迟到check对照及最终controller消费者证据见[实施记录](issues/TRD-116.md#divhead-unknown-阻断修复2026-12-07当前接续入口)。 同日问题2集成补证：仅Pools caller保护legacy不够，共享boolean helper本身也须缺lifetime返回false，全部order／Pools调用统一object合同并保留abort；旧helper红例精确复现true，组合回归通过。交易开关阻止同签名重发，但不能取消原签名状态查询或丢晚确认；接入真实flag，并以广播后关停table验证，见[固定3337集成](issues/TRD-116.md#divhead-问题2已实施2026-12-07当前接续入口)。

**长期pending不能丢掉当前步骤已知成功的事实（2026-12-03，TRD-116第十七轮）：** 多阶段流程中，sender成功返回与keeper完成之间可能隔很久；durable只保留原始签名／lifetime及前序prepare签名，会让恢复再次把当前请求当从未确认的广播。已finalized创建之后，后续signature history为空且超过旧blockhash lifetime，不应覆盖已知成功或让可验证terminal事件连查询机会都没有。实际sender→storage→live/restore反例与健康／未过期对照见[R047](trd-116-review-findings.md#r047)。修正在现有owner保留当前步骤成功事实／slot，区分broadcast unknown、confirmed、finalized和keeper terminal；confirmed仍可能reorg，不能机械推广为永不回滚。拿不到终态继续可恢复，初次未知广播的真正过期仍应可退出；不以删除expiry、seeded pending或只检查签名查询调用代替串联验证。此问题归本次长期keeper恢复接续，不将继承的共享expiry helper整项算给前置PR；未证明生产RPC频率、自动重复执行或资金损失。 独立RPC依据已补核：Agave历史查询的归档错误可转换为null，response context较新不保证旧签名索引完整；见R047固定源码链接。普通RPC抛错与这种null响应须分开，且错误过期分支仍会普通refresh，不扩大成余额必定不刷新。

修复后补充：只在成功返回后保存确认字段仍不足以覆盖确认写入失败／关页后未观察确认。R047最终在广播前保存slot，并只在最终签名读取仍处于标准recent-status-cache覆盖范围时用null证明非上链；超出范围或旧记录缺少边界时保留未知，可信keeper终态独立对账。恢复链必须同时核对“成功事实如何保存”和“保存失败之后还剩什么证据”，不能用格式版本把无确认字段等同从未成功；recent-cache常量须追到固定协议／RPC定义，不能按墙钟猜测。实际确认写入失败×live／reload×完成／取消／无终态已纳入同一真实sender回归，另检查两次查询跨过cache边界、真过期及异步替换签名。详见[R047修复复审](trd-116-review-findings.md#r047-授权修复与定向复审2026-12-03)，不扩展为所有旧交易都永久pending或所有shared caller都改策略。

**首次广播的guard不覆盖后续重发（2026-12-03，TRD-116第十五轮）：** 签名前和发送前检查owner/network，不能证明confirmation定时器仍检查资格。逐个枚举首次广播、同签名重发和只读对账，caller的shouldResend既保留pending身份，也须接续当前owner/network／会话策略。停止主动重发与保留unknown pending分别验证：切钱包／离开网络后发送计数应停止，仍跟踪晚确认并保留恢复；不能清pending、标取消或宣称已广播可撤销。同签名多次发送不等于重复执行。真实sender/runtime/session与本地签名受控反例见[R045](trd-116-review-findings.md#r045)；共享transport执行caller策略的遗漏不得归成前置PR缺陷。

修复时须先核对 predicate 的完整含义：原 runtime 将 session identity 与输入／报价 intent 混合在 `isCurrentSession` 内，直接复用会让普通改输入也停止已签交易的重发。现已在原 runtime→sender 契约拆开两者：签名前／首次广播前仍检查 intent，广播后的重发只消费原发送 session、网络和 durable 身份。正式及补充回归覆盖失效、同会话改输入、断连、同地址换连接器、网络离开再返回、pending 保留和晚确认；见[修复复审](trd-116-review-findings.md#r045-r046-repair-20261203)。不新建全局 session，也不把停止重发解释为取消已上链请求。

**复用交易入口也须接续页面生命周期（2026-12-03，TRD-116第十轮）：** 新Solana box复用header/输入/Modal，却绕过旧GmSwapBox的未提交金额自动刷新blocker；pending持久化不能保护尚未提交的useState输入。沿实际box→blocker→自动更新决策核验，区分可见Modal已有保护与普通输入阶段。真实controller/决策反例及现成hook正向对照见[R022](trd-116-review-findings.md#r022)；未执行真实浏览器重载，不推断广播丢失或重复支付。

**自动fallback不能重新解释旧币种输入（2026-12-03，TRD-116第八轮）：** 默认值用于初始化，不代表已有选择失效时可直接沿用原数字。GLV成员刷新使有效支付币从GM变USDC，controller按新decimals解析旧firstValue，旧review虽正确废弃，新review却仍可使用被重解释的金额。应在有效mint变化的状态owner处清空/要求重新选择，并同时保留intent失效保护；同mint正常价格/余额tick不应清空。真实React状态与WASM quote反例、显式切币和恢复对照见[R018](trd-116-review-findings.md#r018)，方法对应[#3201旧状态与setter意见](https://github.com/gmx-io/gmx-interface/pull/3201#discussion_r4483355226)。新quote有效不等于保留了用户原始支出意图；不据此声称旧review能签名或自动广播。

**有界历史续查的修复条件（2026-12-03）：** 限制单次条数/时间后，游标须按已成功处理的每条记录推进，不能仅在整页完成后保存，否则慢RPC反复超时会永远停在同页；缺回执保留该记录以便重试。游标包含RPC与request identity、创建签名；找到可信终态清游标，遍历到创建边界后下一次回到head以发现新事件。520条历史跨两次check与runtime重建、missing receipt重试回归已通过；内存游标不宣称跨浏览器重载持久化，重载仍从head有界扫描，durable pending继续可恢复。R017“执行后根本没有Removed”的协议/keeper证据仍未闭合，不能用分页替代，见[本轮修复](trd-116-review-findings.md#p2-verification-20261203)。

**同日新增反证：续查进度不能饿死新head。** 仅在到达创建边界后重置仍不足：较新失败尝试F已保存为cursor，旧创建C的详情持续null时，每次check都停在C；后来产生且完整可读的keeper终态K位于F之前，始终不被查询。真实tracker／runtime／durable的完成和取消反例均保留pending且无终态刷新；健康及旧详情恢复对照有效，见[R049](trd-116-review-findings.md#r049--旧回执缺失时历史游标饿死后来新增的keeper终态)。设计和验证需同时覆盖旧历史有界续查与缺口期间新事件出现，不能用“最终会回到head”的假设代替进度保证；不通过无条件丢游标、清unknown pending或增加页数掩盖。该结论来自116新增tracker，不重报3337；原分页保护与可信事件校验继续保留，生产触发频率未核验。 后续 R049 已以最小条件重置闭合：只在 receipt/meta 缺失、旧扫描无法推进时删该 cursor，下次重查 head；预算耗尽仍保留进度，不新增固定 head 窗口或双扫描状态。永久回归同时验证旧 receipt 始终缺失，以及新 K 自身位于 520 条记录之后仍可续查，完成／取消后清 pending 并刷新一次；这是恢复／反馈保护，不是任意 RPC 缺口均可跨越的保证。

**固定大小地址历史不是完整终态证据（2026-12-03，TRD-116第五轮）：** getSignaturesForAddress最新20条包含失败/无关引用，可信完成事件可落到下一页；每次从同一页开始，durable pending和Check status就可能永久无法前进。必须沿请求创建边界/游标有界续查并保留进度，区分未查完与未执行，不能只增大常量或因账户消失清pending。真实runtime对照在首页完成、事件被20条较新失败记录覆盖后两次检查仍pending，见[R014](trd-116-review-findings.md#r014)。可信program/authority/identity与成功tx检查继续保留；此证据不替代实际多步sender部分成功恢复。

**终态事实与交易回执分别贯通（2026-12-02，TRD-116第三轮）：** 创建请求与keeper执行/取消是同一用户动作的不同交易。tracker已返回keeper签名，不证明最终链接使用它；检查清pending时保存的terminalSignature、controller和唯一交易链接。实际completed/cancelled两类探针均证明状态正确却仍链接创建交易；按阶段保留两种签名事实，终态可直接核对执行/归还，创建证据仍可追溯。后续R010修复分别保存keeper和creation签名，完成/取消A≠B、换池/new pending/new review及真实Button href对照通过；阶段正确不能替代链接正确。此例限定为P3反馈，不升格成终态判断或签名安全缺陷；见[R010](trd-116-review-findings.md#r010)。

**状态封装与异步契约分别核对（2026-12-01，独立重构）：** class 汇总字段与操作，仍须明确实例、owner/network、缓存可信范围及清理时机；模块单例不自动成为跨 tab 锁，单次 progress 不应全局化。新 watcher 由 onUpdate 改为单一 outcome，最终 `cdfbc5b287` 又修正 sleepWithSignal 的 AbortError 及终态/slot guard，说明重构自身也需逐消费者检查 await、resolve/reject、取消和迟到结果。不要按“只是移动”豁免行为验证；原共享 session/lock/store 多来自 Divhead 前轮 `3ded93847e`，此次封装不能全归因于 Kenny 初稿。证据见[异步与归因](solana-trading-dependencies.md#独立重构与统一实现的差异2026-12-01)。

**运行态与缓存绑定必须显式（2026-12-01，TRD-116实施）：** 从reconcile结果持久化时只选择submission契约字段，避免附带的bigint slot/瞬时status破坏准备恢复；测试需真的读回storage并重建消费者。异步操作保存Hook的bound mutate闭包，不证明它仍绑定旧owner：Hook内部key可随钱包切换更新；按owner/来源固定key，并验证完成后最终消费者的新鲜度。资金预算按实际创建账户的指令归属分配rent，首次引用账户地址可能只是把request当ATA authority，不能据此认为该rent已花费。见[实施记录](issues/TRD-116.md#磁盘恢复后的实施进展2026-12-01未完成验收)。


**RPC 数值解码与诊断不能遮蔽错误（2026-12-04，TRD-158 实测）：** Kit 的真实 simulation 响应会把 InstructionError / Custom 数字升为 bigint；普通数字 mock 不能覆盖该边界。归因前急切 JSON.stringify(err) 会先抛序列化异常，丢失可信 System transfer 不足证据。原始 error/logs 保留给分类器，诊断单独安全转换 bigint；使用真实 RPC decoder 复现并反证无 System 证据时不误报 SOL。实际钱包账户须从用户当前连接读取，本地 mnemonic 配置地址与扩展所选账户不等同；先核对 owner/fee payer 条件，不能只凭余额建议充值。见 [TRD-158 恢复验收](issues/TRD-158.md#恢复浏览器验收与-bigint-错误修复2026-12-04)。

**零 SOL 新账户需要付款账户证据（2026-12-07，TRD-158）：** 已持有 USDC 的 ATA 不代表原生钱包账户已存在；实测账户 null 时模拟可能返回 InvalidAccountForFee。该码也可对应无效 owner，不能全局改成不足。现有签前 sender 仅在模糊 fee-payer 错误且 message fee>0 时补查已校验的 payer，使用同 RPC、confirmed、max(simulation slot, 原 floor)、超时及 slot 重试；完整响应的显式 null 或合法空 System 零余额才归因不足，未知/非 System/有资金继续原错误。保留原始 error/logs 到通知诊断，正常成功不新增读取，不将后来的零余额盲目用于已广播交易归因。原实现回归失败、修复后分类/slot/签名与广播0次/诊断出口均通过；后续用户以新零 SOL 钱包截图及明确无签名弹窗的确认完成本例手测，不扩大为整单验收，见 [TRD-158 修复](issues/TRD-158.md#零-sol-新账户提示修复2026-12-07)。

**2026-12-08 Divhead review反例核验补充：** 签前零payer样本通过不覆盖wallet prompt期间余额归零；signed simulation与确定preflight的AccountNotFound/InvalidAccountForFee也需按可信账户证据处理，未知广播仍不可据后来余额重分类。不能把仅provider的放行测成TradeBox完整可交易：shared getIncreaseError和Max输入仍按native余额，sender可复用WSOL却被更早拦截。恢复数据含confirmedSignatures也不代表用户可查看：classifier只选failed、组件只取最后签名，实际重载checkpoint→checkPending→通知DOM需核对全部交易链接，原测试期待仅failed应被独立契约反证。reserve的依赖还须按动作语义判定，hasPosition无需user创建rent时，user查询unknown/error不应使Max失效。四项真实反例见 [TRD-158独立核验](issues/TRD-158.md#divhead-四条意见独立核验2026-12-08)；不能用相邻正常样本或旧suite绿否定它们。 修复 `98e442c967`：共用selector把可复用WSOL送到早期validation和Max，但费用仍比较native；原payer证据核验复用到签后两入口，保持不明广播pending；分类保留所有交易签名并由共享TransactionStatus展示全部链接；hasPosition仅解除无关user读取。每项先核对EVM真实对应，复用公式/展示、保留Solana专属证据；新增4个回归it沿用现有fixture，实际sender写入checkpoint再恢复，不用手工seed代替。8文件353通过，最终细化相关3文件207通过，仍保留测试预算偏差及release/实链边界，见[串行修复](issues/TRD-158.md#divhead-四条意见串行修复与复审2026-12-08)。

同日深度review补充：错误对象新增raw failure字段不等于诊断可用。TRD-158新增typed不足包装后，外层transaction error→typed error→RPC error超过现有parseError深度，最终toast只取顶层message、metrics不读新字段，受控真实sender和生产metrics事件构造验证原始证据丢失。后续修复接现有ErrorLike.data并保留用户主文案，不全局扩大EVM parser；诊断转字符串须显式读Error非枚举message/cause、处理bigint/循环并限制长度，不能只spread Error。实际sender三阶段、parser/debug和生产metrics sink均核到证据，预算拒绝数值也要到出口；复用RPC helper另须保留caller RPC及已知fee/rent无需查日志的短路。修复证据见[逐项修复](trd-158-review-findings.md#逐项决策与修复2026-12-04)，原反例见[R008](trd-158-review-findings.md#r008对象保留不等于诊断保留)。

同日验收补充：共用失败契约从 generic error 改为携带失败签名后，除了 sender/classifier 新测试，还需运行原 Hook 的 pending 查回消费者。TRD-158 补测发现旧用例仍断言 signatures=[]；按需求保留签名并断言 generic Custom(1) 的 insufficientSol=false，不能为旧测试绿而恢复丢证据行为。真实钱包重复弹窗按链上签名与具体诊断判断，聊天确认序号不等于链上交易序号；本轮 SL 过期与撤单120秒超时均无成功广播，重建后成功，未放宽保护。见[本地验收收尾](issues/TRD-158.md#本地自动化与授权实链验收收尾2026-12-04最新)。

**交易运行状态的所有权（2026-11-30，#3337复盘）：** 复用同一hook不等于共享状态，内部useRef/useState仍按实例隔离。提交资格按实际竞争资源共享；原生钱包会话、交易跟踪、表单与toast生命周期分别判断。`3ded938`先acquire再显示通知/请求钱包，remount不终止有效会话交易，关toast不终止成交刷新，切owner/network即废弃旧会话（包括切回）；其module锁不证明跨tab互斥，此版本owner/network也不证明同地址换connector已覆盖。`0bcff1f`/`aeda7f1`/`799ef32`分别处理有证据的过期、同签名字节重发、首次广播前重签、钱包无响应及迟到签名；未知广播先对账，不靠时间到或RPC失败断言未执行。数值超时为该实现参数，旧存储记录的兼容策略另行核对。见[系统复盘](solana-trading-dependencies.md#divhead-交易链路修改的系统复盘2026-11-30)。

**2026-12-04 Pools 通知补充：** 复用EVM通知外壳／状态行即可保持统一反馈，协议状态仍由既有owner提供，不为展示再建查单工作流。通知生命周期还包含排队未挂载阶段：仅由组件订阅时，旧请求先完成、随后新操作覆盖owner状态，迟挂载通知会误显示发送中。按请求绑定展示快照，从创建时订阅并在关闭时解除展示订阅；会话失效隐藏旧通知，不能清durable pending或终止余额刷新。终态签名与error也须核对request身份，不能仅凭owner最新stage。实际ToastContainer的排队反例先失败后通过；关闭、同地址换连接器／切网及恢复表验证pending保留，详见[116通知接入](issues/TRD-116.md#复用-evm-交易通知2026-12-04)。

**部分成功须可恢复到同一事实（2026-11-30，#3337）：** 多笔交易返回已确认步骤/entry及保留签名，不用boolean抹掉TP成功SL失败、新单成功旧撤单失败。持久化前序与当前准备交易各自的wrap事实，已确认资产变化不因后续失败回滚；查旧交易不等于当前新动作完成，origin决定对应弹窗能否关闭。未知附加UI来源不能阻断核心状态查询，核心签名/金额损坏仍拒绝。通知用同一证据分类prepared/unknown/failed，给本地化动作与交易链接，原始错误另保留诊断。来源`a924bf7`/`9932aeb`/`b4c57ab`/`9101434`，见[恢复与测试边界](solana-trading-dependencies.md#divhead-交易链路修改的系统复盘2026-11-30)。 2026-12-03在R028复核中已补实际sender串联：真实SDK指令拆为独立prepare/request、真实本地签名，首笔确认后七种拒签/链上失败/preflight/过期/存储失败，再新建runtime，核验confirmedSignatures/wrappedLamports/未知字段清除及ack前阻断。受控组合通过，未宣称真实广播/页面重载/keeper验收，R017另保留；见[本轮评估](trd-116-review-findings.md#p3-verification-20261203)。 **2026-12-03 TRD-158 实施补证：** prepared 是已发生效果，insufficient SOL 是失败原因，两者不能靠调换单一 failure 枚举优先级互相覆盖；否则通知正确文案可能破坏 Pay/WSOL 恢复。保留 prepared 分支，独立传原因，并在 unknown 降级时同时清原因；sender 本地签名链与最终通知 DOM 分别反证。确认失败后查日志也应先停止重发，诊断超时不能赢过确定失败。见 [TRD-158 实施账本](issues/TRD-158.md#实施与-draft-交付2026-12-03)。

**项目判断：** UI 可见性、请求启停、业务状态归属及在途任务存活分别决定。隐藏入口不等于关闭所有入口；CSS 隐藏或丢弃 Hook 返回值仍可能请求。暂停新读取不应无条件销毁在途交易 watcher，关闭整页也可能误伤网络中立设置。


**2026-12-08 Pools 单笔范围补充：** 上述部分成功保护以生产可达多步骤为前提；手工拆分 SDK 指令的测试不能反证当前 builder 会返回多笔。TRD-116 固定 SDK 五类生产调用在 1636 组真实构建均为单笔后，新建流程改为构建边界明确限制一笔，保留单笔内部账户准备／wrap 和签前签后检查，删除累计签名／后续预算；SDK 通用分组仍不承诺永远单笔，超范围必须拒绝而非只取第一笔。已写入旧 prepare／前序 wrap 是独立历史事实，仍保留最小查证及明确 acknowledge，不能随新建路径删除而丢失。固定 WASM、guard 移除反证、原生余额临界及旧记录重载组合见[问题3实施](issues/TRD-116.md#divhead-问题3已实施单笔原子请求2026-12-08当前接续入口)。该收敛不推广到仍有真实多步骤的订单或 EVM 授权。

**确定拒绝与广播不确定性（2026-11-20）：** [#3315 当前 head review](issues/FESOL-56.md#pr-3315-当前-head-独立-review2026-11-20) 复现：签名前 simulation 成功后，发送 RPC 的 preflight 仍可能明确拒绝；若所有 send 错误一律保留持久化签名，从未广播的签名将始终无 history，使后续提交永久阻塞。应区分明确未广播与超时/断连，前者只清理匹配本次签名的 pending，后者继续 reconcile；不能用通用 catch 清空来破坏防重复保护。反例应覆盖实际 SDK 错误类型、null history、下一次提交和持久化恢复；已在原需求线修复：使用 SDK 的明确 `-32002` 类型判断并比较持久化签名；回归覆盖拒绝后重提及并发替换记录，临时补验保留先前成功 preparation 签名，见[修复记录](issues/FESOL-56.md#pr-3315-p2-修复2026-11-20)。

**共享 TradeBox 的链边界（2026-11-19）：** [TP/SL 输入异常](issues/FESOL-19.md#tpsl-输入触发-evm-payload-异常2026-11-19)证明，渲染后替换 submit state 不能阻止之前无条件执行的 EVM payload Hook。Solana networkId 与兼容保留的 EVM chainId 并存时，须在实际构建边界隔离链专用 payload；共享计算仍可复用。回归需包含已连接账户及有效 TP/SL entries，单测最终 Solana intent builder 不能覆盖共享渲染路径。 同类入口核查需区分显式链隔离、依赖缺少 gas/fee 的隐式短路、以及实际可达的 builder；不要把每个 EVM Hook 调用或通用字符串 key 都判成缺陷。已有 preview 哈希修复不能替代对 payload 消费者的回归。 本轮修复回归在真实 Hook 上覆盖 networkId 单独变化及 EVM 切回，并用有费用的 gmsol 主订单反例证明隔离不依赖缺省数据；已通过 Kenny 钱包会话的有效 BTC/DOGE TP/SL 输入验收，见[交付记录](issues/FESOL-19.md#tpsl-链边界修复已交付2026-11-19)。

**GMTrade pending 退出入口（2026-11-16）：** Sulliven 的 [旧前端 #1095](https://github.com/gmsol-labs/gmx-solana-interface/pull/1095) 将价格不可用与关联市价单 pending 拆为独立条件：两者都锁定一般操作，但仅价格不可用禁用 Close，且表格/卡片保持一致。不要把所有状态合成整行 `pointer-events-none` 而误封退出入口；遍历订单时也不要让后遇到的普通订单覆盖先前发现的 pending。核验正常/pending/价格不可用/两者同时存在，逐一检查 Close、编辑抵押、TP/SL 与大小屏。此为旧项目前端设计证据，不自动作为新 GMX 产品规则，也不证明 Keeper 执行或交易已通过；[本次调查与证据边界](gmtrade-eur-pending-investigation.md#后续修复pr-1095)。

同 PR 的 CR 补充：`pointer-events-none` 只阻断指针命中，原生 button 仍可经 Tab + Enter/Space 激活。业务禁用条件须传到 Button 的 `disabled` 或 handler guard；父级置灰不能替代语义禁用。不要把“弹窗可打开”的代码证据扩大为“交易最终校验可绕过”。

**证据：** #3120 的[dropdown 外仍有铅笔入口](https://github.com/gmx-io/gmx-interface/pull/3120#discussion_r4336793693)、[设置页与 Hook](https://github.com/gmx-io/gmx-interface/pull/3120#discussion_r4336793730)，#3110 的[未使用结果仍启动 RPC](https://github.com/gmx-io/gmx-interface/pull/3110#discussion_r4358191016)。#3193 先修 [pending 状态归属](https://github.com/gmx-io/gmx-interface/pull/3193#discussion_r4466217380)，又修[旧 promise 引用已卸载 poller 回调](https://github.com/gmx-io/gmx-interface/pull/3193#discussion_r4469286763)。这些是历史 review，不证明当前所有分支已通过。

**有区分力的核验：** 对受影响部分列明入口、请求、state owner、异步回调和销毁时机；按需验证 flag off/on、刷新/站内切换、单链/双钱包、在途成功/失败/超时与卸载。不要把所有组合变成每个任务的固定门禁。历史切片延期不等于永久免做，后续范围以当前 Linear 与最终决定为准。

**2026-11-17 中央 RPC 接续：** #3190 新 registry 仅管理 Solana 选择事件及 lazy init；EVM 的 start/stop 属于 RpcTrackersRegistry.syncTracking，不能因 registerRpcTracker 不再自动启动 EVM 就重复添加 owner。接续中央实现时应撤掉已被替代的本地 hook，同时核验当前 tab/flag、切换后延迟初始化、清理和 EVM 切回；保留仍在使用的 watcher，而非按名称批量删 tracking。

## RL-05 验证必须能区分错误

**不能按mock数量误判测试价值（2026-12-03，TRD-116 R042）：** 先追实际断言及状态链：SolanaLiquidityBox虽mock外层输入，仍使用真实PWA blocker和update decision，验证阻断、offer及clear/unmount，应保留；PoolsTimeRange仅少量范围的多mock页面接线，按volume与收益删去。review结论须允许部分误判被反证，不将一项低价值测试扩成整组删除，见[逐项评估](trd-116-review-findings.md#open-verification-20261203)。

**拒绝原因与副作用一起固定（2026-12-01，`9c1d92074c`）：** 合法真实 WASM/LUT 输入逐项变异后断言具体错误和拒绝顺序，并核对 prompt/广播、pending 保存与读回、其他流记录、准备已成功结果；宽泛 toThrow 可能只命中不相关前置错误。刷新测试断言实际 hook 最终数据和请求 slot，不能用 mutate 调用代替。测试按行为放进所属模块，有限共享真实 fixture；不照搬整套矩阵或 mock 调用顺序，不按搬迁增删行数推断覆盖增强/丢失。新分支保留合同 types/hash/真实事件证据，拆文件未证明性能提升。依据与未执行边界见[测试差异](solana-trading-dependencies.md#独立重构与统一实现的差异2026-12-01)。

**失败必须命中预期原因（2026-11-30，#3337）：** `f3db53c`用合法真实WASM/LUT计划为基线，逐项变异并断言具体守卫，避免宽泛toThrow因不相关前置错误通过；断言守卫缺失时应能失败，不能把本轮静态读取说成已重跑证明原例假阳性。验证跨层最终结果及失败顺序：双入口/迟到签名、部分成功映射、freshness可见、显示值回写，按影响选少量有效用例。新修复及新测试也要审查；`fc3d255`删除60秒追赶超时报错专例，`ac4c880`/`8b7dbfc`无随提交测试，本轮已查suite未发现对应UI专例；不可拿旧覆盖或其他纯函数测试冒充。见[源码证据与缺口](solana-trading-dependencies.md#测试证据与仍需保留的缺口)。

**交易金额展示精度（2026-11-27，TRD-116 真实验收）：** 不凭组件的displayDecimals参数判断保留精度。AmountHumanValue内部formatAmountHumanParts先走默认4位formatAmount，再补6位，会把0.000669098显示成0.000700、微额费用显示为0；minimum显示同样受影响。Solana池表单/确认使用显式token decimals直接格式化bigint，unknown保持unknown，并以实际渲染测试核对输出、minimum及1 atom费用；不要为局部问题修改所有共享/EVM显示。来源：[TRD-116](issues/TRD-116.md#gm-取出完成与金额精度修复2026-11-27)，业务提交1c8a1f975d。

**2026-11-26 只读样本与验收边界：** [TRD-157](issues/TRD-157.md#测试协作经验2026-11-26) 中，可实施不等于已验收；单测证明 fixture 下的逻辑，真实 RPC 数据回放证明该样本的数据链路，均不能自动扩大为页面、钱包或未取得的特殊账户验收。缺少罕见样本时，先明确现有证据与缺口，再由验收负责人决定是否接受当前测试依据，不自行宣称“单测就够”。公共 owner 地址可用于只读校验，不代表能连接或控制该钱包。挑选样本须确认它经过实际 Store/season/索引/vault 等筛选后能到达目标分支；程序扫描的零结果仅覆盖所记录网络、布局、slot 和现存账户，不能推断历史或其他部署不存在该状态。

**TRD-116第十轮具体裁剪（2026-12-03）：** mock Button/Modal配手填review状态，只断言onReview/onConfirm回调次数的it不能替代真实controller review→prepare→confirm保护；按现行测试准入删前者，保留后者及真实小额/unknown渲染。不能因一个冗余it就按行数删除WASM/字节回归，来源见[R023](trd-116-review-findings.md#r023)。

**要保护的判断：** 通过的测试要能说明目标行为。先问“旧实现或缺少该 guard 时，这个输入是否仍通过？”对关键保护可定向做反例验证，不要求普遍 mutation testing，不以 mock 调用次数或样例数量代替业务结果。

**证据：** [#3201 guard 缺失仍通过](https://github.com/gmx-io/gmx-interface/pull/3201#discussion_r4483355273)；[#3110 旧会话没有 picked 记录](https://github.com/gmx-io/gmx-interface/pull/3110#discussion_r4324738579)，新 preview 会话无法覆盖；[#3138 NEAR 两链精度不同](https://github.com/gmx-io/gmx-interface/pull/3138#discussion_r4375833519)，可区分精度来源。#3068 的 [worker 入口](https://github.com/gmx-io/gmx-interface/pull/3068#discussion_r4259921377)与 [bootstrap 缺失](https://github.com/gmx-io/gmx-interface/pull/3068#discussion_r4259921402)说明保护工具也要有失败反例。

**应用与边界：** 选择有差异的真实配置、恢复状态、精度或账户类型，再断言可观察结果。历史 FESOL-42 用 MegaETH→Phantom 区别 settlement 行为，这是当时验收条件，不是永久指定网络。生命周期问题注意实际生产构建与 StrictMode 差别；仍按上游测试准入和当前授权选择必要验证，不为简单改动镜像实现写测试。

**2026-11-17 结果复用自审：** 核对测试配置应读取实际入口（本项目 Vitest 使用 vite.config.ts），不能把两边同名文件均不存在当作 identity。源码相同不保证发现范围、alias/project 路径或构建配置相同；记录已知差异，并让交付目录执行必要的实际检查，不把其他目录结果改写成自己执行。

**2026-11-18 下单异常与归因边界：** TRD-136 playground 的通用 `Order request failed` 丢掉原始异常，当前 LUT 状态虽能证明准备链路存在确定阻断，却不能证明用户过去每次同文案失败均由它触发。用户明确版本升级前已发生下单错误，不能用本轮操作顺序编造故障发生顺序。通知应保留具体错误原因，同时保持失败/广播未知/成交取消的区别及交易链接；验证实际渲染和未知状态保护，不以补充文案证明下单已恢复。对应修复接回 TRD-78 原开发线，详见 [TRD-136](issues/TRD-136.md)。

**2026-11-18 钱包消息差异必须实测：** TRD-136 原生 Phantom 签名返回时附加8条 Lighthouse 断言；原9条业务/费用指令、账户权限、blockhash均保留，却被逐字节message保护拒绝。诊断应在原签名边界捕获message并按真实账户地址/指令data比较，不把签名新增、优先费调整或独立Privy CSP错误当已证根因。兼容须保留原交易语义与权限保护，不能删除校验或仅按Lighthouse程序ID允许其全部指令；其程序也包含MemoryWrite/MemoryClose。 本轮实现另确认：WASM与Kit重编译可改变static account索引顺序，比较应基于真实地址/全局角色及原指令顺序，不能要求索引相等；Borsh枚举使用ordinal，不按Rust repr数值推断。带新增断言的实际签名交易需在广播前再次sigVerify模拟。具体证据和修复归属见[TRD-136](issues/TRD-136.md#phantom-返回消息差异已实测定位2026-11-18)。 最终验收应证明失败路径实际被覆盖：本次链上开仓回执含8条成功的Lighthouse断言，结合请求/keeper两笔finalized成功、Order filled、刷新后仓位恢复与无剩余订单，才确认本次问题闭环；普通签名成功或仅Order request sent不足。该样本不证明全部钱包/交易类型通过，也未证明上午到晚间首次触发钱包断言的原因。

**2026-12-01 Pools接续补充：** 复用新版交易基础时，检查旧需求线是否仍复制钱包返回校验；只把通用发送层改为共享并不足够。Lighthouse只读断言及消息一致性在`lib/solana`共用，订单/Pools保留各自协议解码、LUT和资金约束。以原有真实交易篡改/断言测试验证两条消费者，不能靠删除重复代码推断保护仍在。来源：[TRD-116第三版自审](issues/TRD-116.md#第三版自审修正与验收缺口2026-12-01)，`b8901f10b5`；仍缺新线浏览器/钱包验收，不扩大为线上结论。

**报价全平与签名全仓意图必须分开（2026-12-23，TRD-413/Qwinn）：** 部分输入的触发报价可因剩余仓位风险递归变整仓，并同步改size/collateral；不能把amounts.isFullClose直接编码persistent Max，也不能只去掉Max却保留整仓collateral。Solana表单→batch必须原样保留正常partial报价的size和扣除亏损/费用后的withdrawal；仅当报价把手输partial提升为full时恢复输入尺寸并将withdrawal置0，沿用既有dust规则。不要按原collateral比例重算保证金：首轮方案和测试预期忽略亏损/费用，已被Qwinn后续fork反馈证伪；既有成功测试不等于财务预期正确。预览保留报价与风险；通过真实表单到未签名WASM字节验证，实际program/keeper执行另验。固定单覆盖当前仓位只代表当前覆盖，展示可区分persistent sentinel，但不要全局改变参与编辑/替换的full-close helper。atomic最终guard须由真实build+validator回归保护，mapBatch/encoder测试不覆盖后续guard；删除条件必须让回归按目标错误失败。见[三条反馈修复](issues/TRD-413.md#qwinn-三条反馈已逐项修复并交付2026-12-23)。 12月25日Qwinn新复现部分单仅改价后stored withdrawal失配：新的产品决定为所有新建Solana TP/SL存0，报价强制Keep leverage关闭且隐藏开关；前文“保留正常partial提取额”仅适用于此前方案，不再适用于这类新订单。市价减仓/EVM仍保留既有语义，旧非零订单另处理，显示/quote/native须一起变更。

## RL-06 原生单位与计算顺序

**幂等准备指令数不等于新增账户租金（2026-12-29，TRD-464）：** 用 pinned WASM/validator 核对显示费用时，同一 escrow ATA 可能重复出现三次准备指令，按唯一地址核对实际可能新增的账户。已有仓位的撤出仍可能带 prepare_user，但其 user 已经存在，不应因此报价新 user/position rent；也不能把原生入金 Max 的资金保留值直接当撤出费用。测试同时涵盖 pure/mixed 池、已有账户与 loading/error，独立区分估算与实际签名时资金检查。见 [TRD-464 Draft PR](issues/TRD-464.md)。

**同一修复的独立入口须各有能失败的证据（2026-12-23，TRD-413复审）：** modal、附单和直接update测试均通过，不证明独立TradeBox也保留全仓意图。只撤回该入口的full-close条件，10个相关文件310项仍绿；真实form→batch→canonical→native探针才在固定金额与最大值处失败。沿既有Qwinn #3440“撤回真实payload修复仍绿”的教训，优先扩展既有入口回归，不堆无区分力的相邻成功样本；缺口记录为[原问题表R05](trd-413-review-findings.md#问题记录表)，当前产品代码正确与缺少回归保护分别报告。

**先核对 sentinel 的生产者与空状态消费者（2026-12-22，TRD-413）：** 官方gmx-api已把原生u128Max映射到MaxUint256，前端再兼容scaled-u128Max没有当前契约依据；新fixture也必须来自真实API形状，不能以自造输入证明第二套normalizer必要。共享显示helper支持无position不等于所有caller都使用：OrdersModal先走无position数值fallback，仍把sentinel显示为巨额金额。沿生产者→mapper→各个最终展示入口核对，语义标记识别应早于依赖position的数值回退。见[综合自审R02/R03](trd-413-review-findings.md#问题记录表)。 随后删除无依据read normalizer，将唯一write helper就近私有化；展示在position回退前识别full-close，并以实际组件覆盖桌面/移动的position有→无及finite对照。

**历史仓位余额差不等于成交的主动抵押变动（2026-12-15，#3468）：** 遇到 before/after collateral 与 GMX 的订单抵押字段，先沿协议拆出实际入金或提取、费用、结算输出和净状态变化。GMSOL 增仓从本次抵押增量扣费再更新余额，零入金加仓也可导致余额下降。把状态差写入 `initialCollateralDeltaAmount` 会让共享 Size tooltip 显示负 Margin delta，同时 Fees 另列同笔费用。用零入金且实际扣费的反例串联 mapper 与最终 formatter，清算另用真实输出字段检验。见 [#3468 问题表 R22](pr-3468-review-findings.md#问题记录表)。

**有符号显示值与非负金额转换分开（2026-12-04，TRD-116）：** 共享费用展示把负price impact的USD20直接传给 `gmsolUsdToAppUsd`，用户输入金额即因非负assert抛错、整页进入ErrorBoundary。复用单位函数前核对sign契约；对PnL／impact等有符号量，在caller先转换绝对值再恢复符号，保留原金额函数的非负／范围校验。不要通过放宽公共helper、吞异常或归零负值掩盖缺陷。补充实际报错负值、0、正值的回归并检查消费者的负影响提醒；本会话按用户要求仅写入、未运行，最终统一验证，详见[输入崩溃记录](issues/TRD-116.md#输入金额崩溃修复验证仍延期2026-12-04)。

**正数输入还须检查原生输出与最小接收（2026-12-02，TRD-116第三轮）：** 真实固定WASM中1atom GM存入已存在GLV可舍入出0 GLV，SDK计划仍可编码min_receive_amount=0并含执行费；“输入>0”和“quote对象存在”不能证明动作有有效输出。按动作在quote/最终review/签名前重算处保持同一约束，并对照固定程序是否也接受0≥0；不能假定链上一定替UI拒绝。区分零预期输出、正1atom但滑点后minimum为0、刚够正数及正常数值，不硬加USD门槛，也不误禁合法单边取出的另一侧0。两段动态证据与未广播边界见[R011](trd-116-review-findings.md#r011)。 第五轮同一固定fixture的1atom GM/GLV取出也得到两侧输出/minimum均0，真实unsigned计划仍通过并含执行费；独立GM controller仍canReview。检查应覆盖withdrawal两侧合计有效输出，同时保留合法单边取出，不能仅修GLV deposit分支；未推断GLV中间舍入后的keeper结果或实际burn。

**显示归一化不可直接反写协议值（2026-11-30，#3337）：** `a924bf7`的unlimited price已经过API/共享mapper的decimals变换，不能只与手填EVM常量做相等比较；`8b7dbfc`只改价格时保留原sizeDeltaUsd/full-close sentinel，避免显示用仓位大小覆盖“全仓”语义。沿API→mapper→display→editor→builder追有限值、无限值、0、未指定和未修改；只改一字段时断言其他字段的存储含义保留，用真实转换输入验证。见[值语义复盘](solana-trading-dependencies.md#divhead-交易链路修改的系统复盘2026-11-30)。

**要保护的行为：** BigInt 只保证整数表示，不能证明与协议的量化、舍入顺序或单位一致。金融计算先标明输入/中间量/输出单位、舍入方向、执行顺序及固定参考版本，再验证边界；不能一律到最后才截断。

**证据：** Divhead 的[直接提交 916eb3594a](https://github.com/gmx-io/gmx-interface/commit/916eb3594a5ba0ec39a232f71127b4753cf378e7)调整中间 USD 量化与原生价格截断；[7ac6b41594](https://github.com/gmx-io/gmx-interface/commit/7ac6b41594d88b49981672416161cea40e79417a)处理原子单位边界、部分 PnL、impact cap 并区分 EVM；[1e4d3350bc](https://github.com/gmx-io/gmx-interface/commit/1e4d3350bc79f15f53fdc1d3ac8d9544c6e20a86)整理数值与类型组织。它们是历史修复证据，不能直接证明当前部署兼容。

**有区分力的核验：** 按改动选择 ±1 atom、正负 PnL、阈值两侧、不同精度、partial close 等输入，对照锁定版本的链上/原生 reference；保留受影响的 EVM 对照。不能把某公式的具体舍入方向推广到全部协议，源码测试也不能冒充真实 SDK/WASM 或链上验收。

## RL-07 最终取舍与修复闭合

**按演进归因并审修复本身（2026-11-30，#3337）：** reviewer直接提交既是学习来源也需核对父链与最终消费者；`fc3d255`纠正本批`aeda7f1`的processed停止重发，`9101434`纠正`b4c57ab`新增origin严格解析，不能全算Kenny原始缺陷，也不能因此跳过后续回归。逐条区分原始遗漏、修复引入边界、上游整合及接口/注释整理；小改动也复核相邻语义和已删测试。正文记录技术证据，不推测当时赶工或规划；owner-close、代理部署、四钱包等未证闭环仍保留。见[完整归因](solana-trading-dependencies.md#范围与归因边界)。

**执行判断：** review 意见会演进，先核实最终要求与理由，不能只记第一条评论。修复要覆盖原始问题全链，并确认没有破坏共享调用方；后续相关修改还要保留已确认行为。最终 PR 的差异、依赖、历史和正文应对应真实交付目标。

**证据：** #3138 [keeper Hook 建议撤回](https://github.com/gmx-io/gmx-interface/pull/3138#discussion_r4414811590)，[安全 kill switch 撤回早期批准](https://github.com/gmx-io/gmx-interface/pull/3138#pullrequestreview-5783812883)：同一 endpoint 的 banner 与签名前检查可能需要不同 timeout、fallback 和 stale 策略。#3201 [共享 setter 修复后 EVM 回归](https://github.com/gmx-io/gmx-interface/pull/3201#discussion_r4519631690)说明不能只测 Solana guard。RL-03 的过滤重引入则要求复核后续 diff。

**参数进入共享hook不等于所有分支消费（2026-12-03，TRD-116第十六轮）：** maxPrice修复只传给GM分支，GLV仍用minPrice换算CAP而TVL/Buyable用maxPrice；新增参数和GM回归均存在，GLV展示仍可矛盾。沿分派→helper默认→最终DOM枚举相邻消费者，覆盖非零价差和equal-price对照，保留EVM原政策。证据与显示政策边界见[R008](trd-116-review-findings.md#r008)。同根遗漏重开原编号，不能因上一修复“已闭合”跳过分支，也不把展示美元政策不一致夸大为链上数量上限错误。 同日修复让GLV分派显式消费现有价格选择，helper默认保留minPrice；正价差／USD与数量cap／零cap／equal-price／EVM对照通过，回归在恢复旧分支策略时数值及DOM断言确实失败。

**核验边界：** resolved/outdated、空 approve、作者回复“fixed”、最终合并均不是当前行为通过证明。#3201/#3223 的相同反馈可能来自继承代码，不能直接计作两次独立犯错。不要因此自动 squash/rebase/强推，也不擅自发评论、请求 reviewer 或合并。

本轮应用：[四PR复审](solana-trading-dependencies.md#基于-review-经验的四-pr-复审2026-11-15)发现个人知识与PR描述已更新，但随产品交付的README仍保留旧体积限制。修复闭合应检查实际消费者及公开技术说明，历史证据标明原版本/日期，避免将已解决的问题继续列为当前阻碍；不能只检查开发分支或个人文档。

2026-11-17 在 #3201 应用：旧前置 Provider/fixture 可能在 merge 中无冲突地保留；解决冲突文件还不够，应对最终 release diff 按归属逐项核验，清除已被上游替代的残留。仅保留 11 个需求文件，另以真实 Hook/SWR 的有效反例验证 listing null key；细节见 [TRD-63 接续](issues/FESOL-15.md#上游冲突处理2026-11-17)。

2026-11-19 用户纠正交付入口：业务 PR 应在上游仓库建立需求分支并向 release 提交，不用 fork。遇到 fork 报告写权限失败，先核对 head/base 仓库和实际协作流程，不能默认把适配 fork CI 列为需求工作；本轮已修正规则和工具默认 remote，并将 TRD-77 迁移至上游 #3314。历史 fork 兼容方案仅适用于确实需要接收 fork 的共享 CI。 用户随后重申这是基本研发流程：所有分支重建（含 release 交付、迁移、补签）均保留原 commit，不因独立交付而默认 squash；所有新 commit 显式 GPG 签名并核验。工具也必须显式传入签名参数，不能只依赖本地 commit.gpgsign 配置；本轮修正了 agent-workflow 的 merge/cherry-pick 入口，显式 OpenPGP 签名并 verify-commit；15 项工具回归通过，使用隔离的临时 GPG 密钥覆盖关闭自动签名后的 merge/转移签名，以及签名失败保留 pending/不生成未签名提交。本轮25/31/46/26个commit逐个核对并迁移，TRD-77恢复原5个加release同步。签名改变父节点会连带改变后续SHA和使旧签名失效，按有序父节点映射重签，逐提交 tree/message 与最终树一致才可复用内容验证。

**2026-11-24 历史去重反例：** 稳定patch-id也包含周边context，不能把“没有同patch-id组”解释为没有重复实现。3337全量复查发现两份Phantom Lighthouse修复新增/删除逐行相同、新文件blob相同，但sender import和测试context不同，patch-id未归为一组。候选发现应补充按路径的新增/删除内容比对，再验证父链、上下文和后续演进；不能仅凭归一化文本直接drop。共享前置重建仍须核对最终tree/diff、适用merge、下游及新签名，见[复审记录](solana-trading-dependencies.md#88commit全量历史与整理工作复审2026-11-24)。

同日最终tree预演补充：无整条重复组时仍可存在release行为“先删除再恢复”、混合commit中的重复hunk及locale补丁包含关系。merge第二侧有独有commit也不自动证明有独有实现；3337的6fb第二侧仅独有719这一merge，719的所有业务祖先已由第一侧保留，最终tree相等时可作为冗余拓扑候选。须实际核对独有集合、剩余可达性与完整tree/diff，不按merge标题或parent可达单一条件删除。当前88→81预演及实施边界见[最终代码不变预演](solana-trading-dependencies.md#以最终代码不变为准的清理预演2026-11-24)。

2026-11-17 playground/#3288：fork组件测试的Pages/comment 403应在权限步骤按same-repository条件处理，保留测试、artifact及测试失败门禁；不要把整项workflow跳过或改成忽略失败。本轮修复后远端组件workflow成功。部署SDK验证需读取entry实际引用的hash路径并核对WASM摘要；SPA对不存在路径也可能返回HTML200，单独HTTP状态不能证明产物存在。见[TRD-136持续实验分支](issues/TRD-136.md#持续实验分支交付2026-11-17)。

2026-11-17 在 #3201 验收补齐：金融数据页面对照先区分 selector 按 index 聚合与 header 按选中池展示，并记录 API/价格采集时间；实际 OI/volume 变化不能当成计算回归。真实响应经过生产 parser/compose/格式化路径能验证技术一致性，不能代替金融语义批准或独立链上 reference。PR描述编辑也可能触发edited CI，终态报告需区分已完成检查与同head的新任务。CI 公共接口超时须保留首次失败和重跑结果，本地重跑通过不能写成远端全绿；[本次证据](issues/FESOL-15.md#自动验收补齐2026-11-17)。

## 日常增量维护

2026-11-24 用户纠正测试范围：#3337局部冲突处理中，Agent默认在统一线及两个下游分别跑全量，且在核对Vitest收集规则前启动套件，增加重复等待。下游运行器改动确有广泛影响，但不能据此证明此前全部全量必要。后续按[测试范围与执行确认](coding-and-self-review.md#测试范围与执行确认)选择单用例/相关集合，主动全量先获确认；多目标复用有效结果，失败先定位再重跑。根规则、启动卡、交付skill及交付差异复验入口已同步，不用增加新门禁或独立复盘文档。

2026-11-24 TRD-136/playground接入TRD-166测试分组：Vitest项目`extends: true`会合并父级`include`数组；父级已有全量include时，给shared项目单独配置标记文件列表仍会收集全量测试，造成mock跨文件污染。应将全量include放入isolated项目，shared项目仅列显式标记文件，并用`vitest list --filesOnly --json`确认每文件仅归属一个项目。新增mock/组件/时间状态的下游测试须重新判断隔离要求，不能机械继承纯函数版本的共享标记。详见[冲突处理记录](solana-trading-dependencies.md#3337-冲突定位2026-11-24)。

2026-11-17 #3201补充：不能把“未获reviewer最终批准”推导成“缺少产品选择”。先读reviewer原话并核对既有合并规则：Divhead明确解释GMX公式较旧版低且要求写字段表；表已补后应收敛为普通review验收。旧前端还同时保留不同selector/helper，追当前消费者再找后端公式，避免用同名helper或数值巧合解释历史行为。[证据与对先前阻塞判断的修正](issues/FESOL-15.md#ac2-口径调查结论2026-11-17)。

以下信号触发 Agent 主动判断是否更新：新 review/作者回复/reviewer 直接提交；用户纠正；自审发现；调试确认的根因；与既有规则冲突；后续修改撤销历史修复；新消费者使旧结论失效。发现依赖查询或收到信号，没有后台监听，不承诺实时吸收所有 PR。

- **先落事实，再提炼。** 具体经历进原 issue，记录原问题、最终取舍、实际处理和验证边界。跨任务可复用时更新本页对应 RL 条目；新问题族才新增稳定编号，索引补组件/符号关键词。一次猜测只作待确认线索，不能升为团队偏好。
- **保留最小判断链。** 写适用场景、保护行为、错误原因、反例输入、来源/版本及失效条件即可，不要求长模板。标清明确规范、案例支持的倾向、版本事实或待议提案；另标历史发生、作者声称修复、reviewer 确认、静态读取或实际行为验证，不混为一个“已解决”。
- **已有规则覆盖时修入口。** 补充案例、检索词或适用条件，不复制上游全文。建议撤回/契约更新时修改原条目，旧结论保留日期和被替代缘由；代码已自动保护、上游已吸收时撤掉无效人工步骤，保留必要证据索引。
- **再次发生时定位失效环节。** 是未检索到、条件误用、反例无区分力、未审最终组合，还是新契约？修正同一条目与入口；同源继承问题先追提交，避免重复归因。不能只再加一篇复盘。
- **自然节点收尾。** issue 链接通用条目，note 只保留当前取舍与链接；按[知识收尾](documentation-maintenance.md#沉淀收尾与自动推送)检查、提交、必要回流并推送个人基础。旧任务通过基础目录读最新经验，不整支合入个人基础或把知识带入业务 PR。

## 如何观察效果

下一次相关开发或 review 修复，在原 issue 简记经验是否提前改变方案、选中了有效反例、保护了旧行为；没有影响或仍漏掉时写具体原因并改入口，无需为每项写“已阅读”。不按评论数、resolved 比例、代码行数或测试数打分，也不增加品味门禁。

启用时仅做文档路径演练：余额过滤可定位 RL-03→RL-05→规范冲突；Provider 切网可定位 RL-04→RL-02；review 修复与跨会话恢复可定位 RL-07→日常维护→个人基础入口。这验证检索与维护路径，不是业务运行验证；实际收益仍需后续真实任务检验。
