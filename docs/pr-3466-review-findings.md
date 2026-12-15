# PR #3466 深度自检与问题记录

## 目标与版本

审查 TRD-70 的支付币兑换保证金币改动。以 Linear 和 GMTrade 实际交易入口校准范围，追踪 TradeBox 输入、路由报价、金额及费用、未签名指令、签名与恢复、订单反馈。用历史 review 反例核对最终消费者，保留可追踪、按根因去重的问题表。

- 2026-12-15。审查对象为 [Draft #3466](https://github.com/gmx-io/gmx-interface/pull/3466) 的 `dc322697`，base 为 `release@513030bf`。风险 T3。用 `43ac0737..fd13af18` 提取三个 TRD-70 提交 `4b3c7ba4`、`ba56166e`、`fd13af18`，共 24 个文件，504 增、90 删。三提交与同步 release 的 merge commit 均验签通过。#3377 自身的 Swap/Wrap 差异和 release 的 #3370 不计入问题归属。
- [TRD-70](https://linear.app/gmx-io/issue/TRD-70/adapt-perp-order-entry) 为 Ready to Merge，负责人 Kenny，本轮无 Linear 评论。业务审查范围为市价、限价开仓与加仓，沿用市价附带 TP/SL、已有仓位 TP/SL 和保证金编辑既有能力。[TRD-324](https://linear.app/gmx-io/issue/TRD-324/support-attached-tpsl-on-solana-limit-entries) 明确延期了限价入场附带 TP/SL。
- GMTrade 以官方 main `1fa49d5bc` 核对。TradeBoxNew 的市价、限价 Increase 使用支付币与兑换路径。实际仓位行的 EditCollateral 仍使用仓位保证金币和 SOL/WSOL 规则。完整来源见 [FESOL-19 实施条件](issues/FESOL-19.md#支付币兑换保证金币的实施条件2026-12-14)。历史 #3337 的最大杠杆、k 币单位、GT Rewards、通知等只核对本次新增路径是否影响既有契约。
- 当前就绪结论 **需修改，且最终交付组合的验证待补**。#3466 当前无人工 review 或 inline comments。#3377 的 Divhead 意见按原讨论保留，后续补证或复审更新下表原编号。

## 问题表

| ID | 类别与优先级 | 触发、影响与证据 | 最小处理与关闭证据 | 状态 |
| --- | --- | --- | --- | --- |
| R001 | 行为差异 · 高 | 新增的 routed limit 用创建时的实时报价计算 `min_output`，与指数限价同时约束后续执行。SOL→USDC 支付 BTC 限价单时，BTC 已达到触发条件，SOL 的兑换价值仍可能独立跌破该下限。协议在入场执行时对兑换后的抵押币数量校验；GMTrade 的 Market/Limit Increase builder 均传 swap path，未设置 min output。当前用户实测的限价证据仅到挂单。 [TRD-70 金额来源](https://github.com/gmx-io/gmx-interface/blob/dc322697/src/context/SyntheticsStateContext/selectors/transactionsSelectors/tradeBoxOrdersSelectors.ts#L200) · [应用滑点](https://github.com/gmx-io/gmx-interface/blob/dc322697/src/domain/gmsol/tradebox/buildTradeboxOrderAction.ts#L113) · [GMTrade 限价构造](https://github.com/gmsol-labs/gmx-solana-interface/blob/1fa49d5bc4c5defc5f17ffc163e1beeee8407df7/app/src/components/TradeBoxNew/utils/execOrderNew.ts#L403) · [协议到账校验参考](https://github.com/gmsol-labs/gmx-solana/blob/15bedeb8be949184e248bd502a2d46b154176e0b/programs/store/src/ops/order.rs#L1805) **新增反例。** SOL/USD [USDC-USDC] 使用 BONK 的 WSOL/USDC 池，付 1 SOL，现价 $100、Limit Long 触发价 $80。零换汇费和零冲击对照下，生产 SDK 触发预览的抵押品不超过 80 USDC，生产 action 却写入 100 USDC 的 `min_output`；按触发价重算同一路径正好只出 80 USDC。Limit 的共有参数把滑点设为零。固定协议先换汇再对 gross collateral 做 `>= min_output` 校验，故该场景在 $80 时不具备执行条件。 [滑点入口](https://github.com/gmx-io/gmx-interface/blob/dc32269737/src/context/SyntheticsStateContext/selectors/transactionsSelectors/tradeBoxOrdersSelectors.ts#L113) · [固定协议执行](https://github.com/gmsol-labs/gmx-solana/blob/7fe4008292ffc09061f3a733ad9b5cd2e6235fa8/programs/store/src/ops/order.rs#L1805) | 明确限价入场兑换下限的产品规则及资金保护。先确定触发价口径、滑点与 gross 输出 owner，再检查 Pay/Size 两种驱动进入同一 ABI。若保留创建时的下限，界面明确说明独立的成交条件并确认挂单后可调整或撤销重建的处理方式。用相同指数触发条件、兑换输出分别高于和低于阈值的样本核对 keeper 结果与反馈。 | 受控数值反例已复现，产品选择及实链结果待闭合 |
| R002 | 交付 · 高 | #3466 继承 #3377 旧 `a622b1bf`，上一轮上游为 `95d28ccd`。直接合并两 head 有 13 个冲突文件，会把上游修订和自有改动混在同一 diff。只读预演 `release + 95d28ccd` 无冲突，将 `43ac0737..fd13af18` 用临时 index 三方应用也干净。 [#3377 当前讨论](https://github.com/gmx-io/gmx-interface/pull/3377) **更新。** 当前 #3377 head 为 `47bc8bb2`，当前 #3466 的普通合并预演仍有 13 个冲突文件。使用 #3466 实际吸收的 `a622b1bf0b` 作语义共同基线得到本地候选 tree `d189137ecf573ecebd9b3a0d5ed0bcd0507a97d5`，只吸收 #3377 后续 8 个文件的差异。十个包含 Swap、Wrap、通知及路由付款的定向套件 331 项通过。 | 上游进入 release 后按正式版本保留 TRD-70 三个自有提交，验签并核对自有 diff 和最终组合。无需把上游 13 处冲突逐一算成新问题。检查新 head 的 build/CI 和业务路径。 | 候选组合已测，正式交付 head、CI 和运行态待证 |
| R003 | 维护性 · 中 | Provider 每个市场快照建一次路由，`useTradeboxState` 在支付币、抵押币、市场数据等依赖变化后动态加载同一模块并再建图，再次计算候选。展示 selector 用 Provider 的路由、标准 selector 参数和自己的筛选；已选择支付币的保留与输入清空由另一份策略决定。当前测试只立即断言原值，异步 effect 未实际完成时也可能通过。无已测用户可感知的性能结论。 [Provider](https://github.com/gmx-io/gmx-interface/blob/dc322697/src/domain/gmsol/GmsolSyntheticsStateProvider.tsx#L186) · [状态 effect](https://github.com/gmx-io/gmx-interface/blob/dc322697/src/domain/synthetics/trade/useTradeboxState.ts#L716) · [显示候选](https://github.com/gmx-io/gmx-interface/blob/dc322697/src/context/SyntheticsStateContext/selectors/tradeboxSelectors/index.ts#L600) **新增反例。** 真实 TradeBox state hook 在完整快照中选 SOL 并输入 0.12，下一份快照仅缺中间兑换池、目标纯 USDC 池仍在。等待异步 effect 后，Pay 变为 USDC 且输入为空。恢复完整路由后仍维持改写后的状态。暂缺路由应关闭当前交易资格并保留输入。 [#3292 的实时刷新反馈](https://github.com/gmx-io/gmx-interface/pull/3292#discussion_r4615490315) | 沿现有 Solana provider 注入已计算路由，候选和 fallback 复用同一个资格判断。合并同币及 SOL/WSOL 的重复判断并清理无生产调用的 `getNoSwapPayTokens`。以可路由→不可路由、缺数据→恢复、抵押切换及卸载为样本，等待 effect 实际完成后核对 selector 和表单。 | 重复职责和输入丢失均已复现，待修改 |
| R004 | 死分支和错误交付说明 · 中 | 新增 routed EditCollateral 参数及透传无可达使用方。PositionEditor 的转换入口来自 Arbitrum USDG，`buildEditCollateralOrderBatch` 在 gmsol 与 swap 同时出现时先返回，新增 `gmsol && swap` 字段不可达。即便以后移除该门，普通 swap 把输入 token 数量和输出 token 数量分别保存，Solana step 却要求它们相等，且 routed deposit 会经过严格固定账户数的 deposit decoder。当前 scope 根据 GMTrade 保留原币种，说明文档称编辑也沿用同一支付币路由容易误导。 [batch](https://github.com/gmx-io/gmx-interface/blob/dc322697/src/domain/synthetics/orders/positionOrderBatches.ts#L159) · [step](https://github.com/gmx-io/gmx-interface/blob/dc322697/src/domain/gmsol/orderActions/buildGmsolOrderSteps.ts#L409) · [deposit decoder](https://github.com/gmx-io/gmx-interface/blob/dc322697/src/domain/gmsol/transactions/buildOrderTransactions.ts#L155) | 移除本 PR 的 routed deposit 参数和透传，保留实际 SOL/WSOL 存取行为，以及 EVM USDG 路径。文档写明编辑保证金适用的币种规则。 | 已确认，待修改 |
| R005 | 可解释性 · 中 | Routed increase 签入链上最低到账，但 TradeBox 的 Minimum receive 行仅对 Swap 显示。用户看到支付、仓位规模和预览，无法从这个入口核对限制 keeper 执行的实际抵押币数量。限价处理与 R001 共用产品决策，此条负责展示契约，后续不再按 Long/Short 或各 token 重报。 [Minimum receive 行](https://github.com/gmx-io/gmx-interface/blob/dc322697/src/components/TradeBox/TradeBoxRows/MinReceiveRow.tsx#L14) | 若该门保留，从与订单同一经过滑点的值显示适用的最低抵押品到账量及币种。用 6/8/9 位小数和 1 个最小单位的差分对照可见值与未签名指令。 | 已确认展示缺口，最终文案与 R001 联动 |
| R006 | 验证缺口 · 中 | 已有一跳 routed TP/SL builder 样本只用 SPL USDC 支付。补做的 Long/Short 原生 SOL 两跳、WSOL 初始余额 0 的离线组包均成功，仍缺用户场景的足额模拟与 keeper 成交，以及第一笔准备交易成功、第二笔拒签或未知、重载后原金额续做的实际 sender 串联证据。之前用户场景 4 是已观察到的余额预检拒绝。 [现有原子样本](https://github.com/gmx-io/gmx-interface/blob/dc322697/src/domain/gmsol/transactions/__tests__/buildOrderTransactions.spec.ts#L125) · [拆组规则](https://github.com/gmx-io/gmx-interface/blob/dc322697/src/domain/gmsol/transactions/buildOrderTransactions.ts#L421) | 用真实 sender 和无资金 fixture 串联准备确认、拒签、重挂载与重试，断言 WSOL 不重复包装、三笔订单一起创建、pending 保留正确签名和三账户。足额场景的真实请求及成交按既有手工验收流程补证。 | 证据未闭合 |
| R007 | 测试质量 · 低 | 自有差异约新增 259 行测试、234 行生产 TS。新增 `getSwapPayTokens` 用例把 `hasSwapPath` mock 为真，只证明直付与被 mock 为有路径的两项穿过滤器，不会暴露共享 selector 或异步 fallback 选错。路由和 sender 资金路径的测试有独立价值。 [现有筛选测试](https://github.com/gmx-io/gmx-interface/blob/dc322697/src/context/SyntheticsStateContext/selectors/tradeboxSelectors/index.spec.ts#L27) | 与 R003 同一修复时，把低风险 helper 测试替换成实际 selector 或 hook 的有效反例，保留数量、编码、恢复等高风险证据。 | 已确认低判别力，依附 R003 实施 |
| R008 | PR 证据及关键设计输入 · 中 | PR 正文仍说所有真实签名、广播和 keeper 执行待验，与用户截图中的 routed Short Market 成交、routed Limit Long 创建、直接 USDC 支付成功不一致。也未记录有资金影响的限价 swap 最低到账选择、最新上游范围及 TP/SL 的余额阻断。当前 GitHub 无正式 review 记录，无法从现有记录确认此决策已由技术负责人审阅。 [PR 正文与讨论](https://github.com/gmx-io/gmx-interface/pull/3466) | 在后续有授权的 PR 更新中写入手测边界及已确认决策，引用问题表与新组合 CI。Divhead 熟悉 gmsol 交易链路，qwinndev 与 timgmxio 熟悉共享 TradeBox 和 SDK。产品约定由任务负责人确认。 | 交付记录待更新 |
| R009 | 已复现缺陷 · 中 | Max 把支付币加入钱包 ATA 涉及的 mint 集合后，用该集合的大小推断池是否为单币池。BTC/USD USDC-USDC 用 SOL 支付时，WSOL 使池被误作双币池计费。已准备钱包账户的受控 provider fixture 中，预留增量应为一个支付 escrow 的 2,039,280 lamports，实测已有仓位为 4,078,560，新仓位为 6,117,840。影响 Max 展示和可填金额。 [Max 计算](https://github.com/gmx-io/gmx-interface/blob/dc322697/src/domain/gmsol/orderActions/GmsolOrderTxnSenderProvider.tsx#L641) · [成本消费者](https://github.com/gmx-io/gmx-interface/blob/dc322697/src/domain/gmsol/transactions/solReserve.ts#L92) 本轮独立复验同一现象通过，Submit 仍交由实际消息检查；影响限于 Max 预留。 | 用已有 `marketMints` 判池类型，合并后的钱包 mint 集合仅统计缺失 ATA，额外支付 escrow 仍单独计一次。临时副本只改池类型的取值，两组反例通过。补验有 TP/SL 的订单数变化和缺失钱包 ATA。 | 已复现并验证最小候选，待修 |
| R010 | 协议规则重复 · 中 | `buildGmsolIncreaseOrder` 自行遍历路由，和 `assertGmsolTokenSwapPath` 重复判断连通性及终点，但前者缺少后者的跳数、重复市场、单币池和 token program 限制。交易 builder 调用严格检查后还重新查找已验证的市场组装 WASM hints。换校验规则时容易只改一层，导致预览放行后才拒绝构造。 [TradeBox 路径遍历](https://github.com/gmx-io/gmx-interface/blob/dc322697/src/domain/gmsol/tradebox/buildTradeboxOrderAction.ts#L80) · [协议路径检查](https://github.com/gmx-io/gmx-interface/blob/dc322697/src/domain/gmsol/transactions/orderInputs.ts#L87) · [WASM hints](https://github.com/gmx-io/gmx-interface/blob/dc322697/src/domain/gmsol/transactions/buildOrderTransactions.ts#L259) | 在现有协议纯函数内一次解析并返回有序市场，预览适配映射到原 `swapPath` 错误，builder 消费验证结果生成 hints。保留以实时市场判断启用状态、签前独立核对交易账户的两层职责。使用有效一跳/两跳及失效路径核对拒绝时机和 WASM payload。 | 已核实重叠与规则差异，候选为源码设计 |
| R011 | 共享类型语义 · 中 | `IncreasePositionOrderParams.minOutputAmount` 实际保存滑点前的预期抵押币数量，Solana TradeBox 再应用滑点。字段名及注释却声明为最低到账，容易让调用者重复应用滑点。EVM encoder 明确传 0，无法履行这个新增共享字段描述的语义。删掉 R004 的不可达参数后，剩下的生产消费点只有 Solana TradeBox create step。 [SDK 类型与 EVM encoder](https://github.com/gmx-io/gmx-interface/blob/dc322697/sdk/src/utils/orderTransactions/utils.ts#L200) · [订单草稿映射](https://github.com/gmx-io/gmx-interface/blob/dc322697/src/domain/synthetics/orders/tradeboxOrderBatch.ts#L22) · [Solana 滑点](https://github.com/gmx-io/gmx-interface/blob/dc322697/src/domain/gmsol/tradebox/buildTradeboxOrderAction.ts#L115) | 在现有 app order batch 边界表达 `expectedCollateralAmount` 或一次计算的最终下限，挑选一处明确负责滑点，保留共享 batch 与 sender 流程。按最终 R001 决定及 R005 展示消费选择字段语义，断言 EVM payload 与原结果一致。 | 已核实字段契约，待修改 |
| R012 | 交易校验一致性 · 低 | routed increase 在同一个 validator 内复制 standalone swap 已有的尾随市场账户检查，包括长度、顺序、PDA 及非签名权限。两个分支承载同一 ABI 规则。另有多个调用点各自传 `allowExtraAccounts`，上一轮签后修复已证明漏接一个调用点会报错。 [两个校验分支](https://github.com/gmx-io/gmx-interface/blob/dc322697/src/domain/gmsol/transactions/validateTransaction.ts#L604) · [decoder](https://github.com/gmx-io/gmx-interface/blob/dc322697/src/domain/gmsol/transactions/decodeInstruction.ts#L95) | 先收敛 validator 内同形的账户检查，两个分支继续独立构建期望账户与校验业务字段。解析选项是否改为由指令类型表达须单独核对所有调用点及严格默认行为，保留独立签前校验与广播前订单记录。 | 已确认重复 ABI 检查，局部优化 |
| R013 | 签名前模拟 · 中 | **两跳 SOL 付款配双 TP/SL 可走已有的分组批签。** 固定 WASM、冻结布局 fixture、WSOL 余额 0 产出两笔 694／1,213 bytes，三个订单同属第二笔。运行真实 sender、测试钥匙和受控 RPC，`signAllTransactions` 收到两笔时只有一笔完成模拟，广播次数为零。两笔模拟和广播最终均完成。第二组只过静态校验就跟第一组一起请求签名，完整模拟在第一组确认后、第二组广播前补做。该条延续 [#3337 的签名前模拟问题](pr-3337-maintainability-review.md#p2--分组批量签名提前请求依赖前序准备的签名)；本 PR 新增的是该路由组合触达已有 sender。无证据表明未模拟的交易已广播。 [分组顺序](https://github.com/gmx-io/gmx-interface/blob/dc32269737/src/domain/gmsol/transactions/sendOrderTransactions.ts#L849) | 与 [TRD-72](https://linear.app/gmx-io/issue/TRD-72) 核实签名前模拟契约。依赖准备结果的组可复用已有顺序签名，独立批量命令保留批签。验收真正拆组的路由，覆盖准备确认后拒签、广播未知、重载继续、签名与已换 WSOL 的归属，禁止重复支付准备成本。 | 受控 sender 已复现，继承问题扩展到新路径 |
| R014 | 构造耦合 · 低 | 附带 TP/SL 从 `...primary` 起步，清掉主单的支付 mint、原生 SOL 标志、最小到账与路由。本 PR 增加路由后又补了 `swapPath: []`。独立 TP/SL 已逐项构造同样的减仓指令。现有 routed 原子组包用手工预制 TP/SL 绕过此映射。临时用正式映射生成子单后，当前实现的三条指令路由长度为 `[1n, 0n, 0n]`。仅移除附带子单的路由清空，builder 实际拒绝。 [附带子单](https://github.com/gmx-io/gmx-interface/blob/dc32269737/src/domain/gmsol/tradebox/buildTradeboxOrderAction.ts#L133) · [独立 TP/SL](https://github.com/gmx-io/gmx-interface/blob/dc32269737/src/domain/gmsol/tradebox/buildTradeboxOrderAction.ts#L244) · [现有原子测试](https://github.com/gmx-io/gmx-interface/blob/dc32269737/src/domain/gmsol/transactions/__tests__/buildOrderTransactions.spec.ts#L125) | 在同一文件用一个私有减仓参数构造函数，显式读取 market、collateral、index precision 和 side，再由 TP/SL 金额填充其余字段。附带入口保留子单规模上限，独立入口保留已有仓位和价格门；已有原子分组和 validator 继续消费同一订单类型。在现有用例中用正式映射生成两个子单，断言三笔路由长度。 | 当前行为正确，构造可局部精简 |

## 历史经验与不变量

| 经验或规范 | 当前触发路径 | 最终消费者或外部效果 | 证据与结论 |
| --- | --- | --- | --- |
| RL-01、TRD-116 R048，重复状态事实应由实际 owner 提供 | Provider 市场快照 → 路由图 → pay selector，同时由 TradeBox state effect 再构造 | Margin 下拉选项、保留所选支付币、重置用户输入 | 需修改。R003 给出两套消费者和最小收敛点。普通网络切换测试通过，路由丢失再恢复缺专门反例。 |
| RL-02/RL-06、GMTrade 与 pinned WASM，核对数值含义与独立消费者 | 支付币原子单位 → 路由输出抵押币原子单位 → 下限 → WASM 与订单 API | 输入托管金额、keeper 到账校验、限价挂单读回和编辑 | 部分已保护。一跳/两跳的无签名 builder 解码到正 min output，API 源码区分 Increase 的 token amount 和 Decrease 的 USD。默认限价门及界面披露见 R001/R005，真实同输入模拟对照未闭合。 |
| RL-03、#3337 交易复盘，按用途限定资格 | Market/Limit 设置 → draft guard → create step → validator | 独立 limit 允许路由，限价附带触发继续禁用，同币行为保留 | 已保护。真实 TradeBox batch 输入对空 path、零输出做反例，create steps 回归通过。TRD-324 保留，不另报范围缺陷。 |
| RL-04、TRD-158 与 #3377 Divhead，区分准备、广播和执行 | owner / WSOL 快照 → 签前模拟和剩余 reserve → 钱包消息 → pending 记录 → 确认及 keeper | 避免低余额签名、重复 wrapping、错报终态 | 部分已保护。既有 sender 覆盖低余额和准备恢复，routed 单订单的真实 sender fixture 断言 pending order address。两跳加 TP/SL 的联合恢复缺口见 R006。#3377 自身 open comments 无重复登记。 |
| RL-05/RL-07，评价真实发布组合及失败反例 | 固定 PR head、本地测试、依赖变更、另一棵只读组合树 | 人工 review 所见 diff 与最终 release 代码 | 已保护当前证据归属。当前 CI 7 项通过，最新依赖的三方干净应用只证明文本组合，R002 保留。 |

## 验收矩阵与审查导航

| 样本 | 当前证据 | 剩余 |
| --- | --- | --- |
| SOL→USDC Short Market，BTC/USD USDC-USDC | Kenny 截图显示 Order request sent、Order filled、2.21 USDC 抵押、约 22.07 USD 仓位。 | 未取得签名链接复读。 |
| SOL→USDC Long Limit | Kenny 截图显示约 22.08 USD 挂单。 | 未触发成交。前后截图的表单价来自不同提交时刻或输入，最终输入未确认，不能作为价格显示 bug。 |
| 同币 USDC 支付/USDC 抵押 | Kenny 手工确认通过。 | EVM 同类路径由定向源码及测试核对，本轮未做浏览器提交。 |
| 路由市价附 TP/SL | Kenny 的原生 SOL Short 组合在签前余额预检阻断，模拟余额差 0.021553167 SOL。离线原生 SOL 两跳 Long/Short 组包通过。 | 余额充足时的签名、keeper 与组合恢复见 R006。截图中 SL 48,000 高于所示 Short 强平价约 47,697，后续需把测试止损放在强平之前来验证实际保护。 |
| 已有仓位加仓、交易开关、网络/钱包切换 | 定向 suite 含持仓 create steps、EVM/Solana 状态切换、钱包/开关与 sender 生命周期。 | 已有仓位的长短方向同市场加仓、完整浏览器 flag-off 冷启动及真实环境 owner 切换未做。 |
| 订单编辑、取消和 API 单位 | 查当前 API 源码确认原子金额及 swapPath 映射，已有 order context 和 sender 测试可作为基础。 | 线上 routed 限价挂单读回后真实改单、撤单与 refund 未验收。 |

人工审查可先看 TradeBox amount selector 到 `buildGmsolIncreaseOrder` 的支付、抵押、价格及 min-output；再看 `buildOrderTransactions` 到 `validateTransaction` 的路径账户顺序、token program、字节数和原子边界；最后看 sender 预检与恢复、订单 API 及 TradeBox 消费者。所有权工具确认相关目录 CODEOWNERS 为 `@gmx-io/gmx-interface-devs`，Sulliven 为依赖作者，Divhead 为交易链路活跃 reviewer。当前读到的人工讨论没有明确对 R001 策略的确认。

去重记录。灰按钮和签名后 `Unexpected instruction account count` 已分别由 `ba56166e` 和 `fd13af18` 修复。后者的记录动作位于 RPC 广播之前，旧错误发生在钱包签名之后。场景 4 的余额预检符合现有资金守卫，暂归 R006 样本。#3377 的 Wrap Max、Swap 费和 rent 预留、链接 token、keeper 终态等人审条目保留原讨论。限价附 TP/SL 由 TRD-324 跟踪。

## 验证记录

- 在 `dc322697` 用 8 GiB Node 运行 11 个定向 Vitest 文件，342 项通过。覆盖 TradeBox batch/状态/筛选、SDK 金额消费者、订单 intent/provider、交易 builder/转换/sender 和准备成本。GitHub 7 项检查均通过，含类型、Lint、组件、regression、SDK 与两项 Pages。
- 临时反例复用 `orderFixtures` 和 pinned WASM，BTC WBTC-WBTC、原生 SOL 经 WSOL-USDC 和 WBTC-USDC 两跳、Long/Short、主单加 TP 和 SL、`wrappedSolBalance: 0n`，断言三订单地址且每笔不超过 1232 bytes，两用例通过。初版误走固定 `wrappedSolBalance: undefined` 的 fixture，得到 Invalid wrapped SOL snapshot，改用生产 builder 显式快照后通过。使用合成 frozen-table 布局，证据限于无签名构造与应用 validator。临时用例已清理。
- 最新 #3377 依赖组合通过隔离 Git index 重放检查。该树未启动应用或运行 CI。当前工作区的本地验收服务未被替换。本轮未操作钱包、签名、广播或部署。业务 PR 无代码和状态变化。

## 维护性与架构复审（2026-12-15）

目标为在 `dc322697` 上复用既有 TradeBox、订单批次、sender 与签名前校验，寻找能缩短实现并保留现有行为的改动。重新确认 release `513030bf`、Draft head 及空人工评论，自有范围仍为 `43ac0737..fd13af18`。Codex 目标面板的创建入口仍不可用，沿用本记录作为本轮目标和完成证据。

本轮新增 R009–R012。R003 的最小落点是 Solana provider 已计算的路由，通过 `useTradeboxState` 的既有输入传入，候选与 fallback 复用同一资格判断。需要确认标准路由 selector 参数及加载/恢复语义一致。可去掉动态加载、取消标志与重新建图的整段流程，候选未改到业务分支。R004 直接删掉不可达的 routed deposit 透传。R007 用真实消费者的可失效样本替换浅层 helper 测试。这三项沿用原编号，R001/R005 的产品与展示口径仍开放。

| 经验 | 本轮实际检查 | 消费者与结论 |
| --- | --- | --- |
| RL-01、TRD-116 R048，派生事实复用原 owner | Provider、TradeBox hook 和候选 selector 各自读取的 markets/routing；逐项核对初始化和恢复职责 | R003 保留，优先移除第二份建图。独立保留下拉选择和表单重置各自的 UI 职责。 |
| RL-01、TRD-158 R005/R012/R013 与 #3377 费用 review，避免混用不同成本事实 | 比较钱包缺失 ATA、仓位池抵押 mint 集合、订单 escrow 及 position-cut escrow；使用真实 provider 做差分 | R009 的原实现两例失败，候选两例通过。Max 保持保守估算，签前实际模拟保持发送依据。 |
| RL-03/RL-06、#3337 复盘，保留资格和协议校验的独立职责 | 逐层比较市场可用性、路径结构、WASM hints、尾随账户与广播记录 | R010/R012。复用纯校验规则与解析结果，保留实时市场门、签前按字节核验、签后持久化。 |
| RL-01/RL-05、TRD-158 精简复盘，字段对应实际消费者并用反例取证 | 从 TradeBox selector 追到共享参数、EVM encoder、Solana step，核对滑点前后单位 | R011。移除死的保证金编辑消费后，实际消费者仍需明确字段语义。保留原始批次与 EVM 编码链。 |

在当前 head 重跑 11 个定向文件，343 项通过，包含 TradeBox batch、状态、费用 provider、路由输入、WASM builder、订单步骤、准备费用及 sender。临时费用探针使用初始化的 USDC/WSOL 钱包 ATA，以单币池配置对照已有/新仓位。当前代码两项失败，临时副本仅把 `isPureMarket` 改取 `marketMints` 后两项通过，临时文件已清理。其他减法为源码验证的方案，尚未做修改后回归或运行态测量。产品分支仍是干净的 `dc322697`，已有就绪结论继续为需修改。无新增真实钱包或 keeper 验收。
## 深度反证与最终组合复查（2026-12-15）

本轮保持 `dc32269737` 和 release `513030bf3b`，新增 R013，已有问题沿用 R001–R012。当前 GitHub merge ref `50efbaa556` 与 head 的源码树一致，全部七类检查成功，正式付款提交获签名验证。当前 head 七个定向套件 286 项通过，另有六项临时探针通过，其中反例通过表示复现当前行为。#3377 最新 `47bc8bb2` 的只读候选树另跑十个定向套件 331 项。范围包含新增付款路径、既有 EVM 对照，以及 #3377 后续修复触及的 Swap、Wrap 与通知。候选树的 Yarn 依赖沿用当前 head 已安装锁定依赖，使用临时目录中的本地副本运行。GitHub 未产生新的人工 review 或讨论。

| 反证或历史保护 | 真实消费者及证据 |
| --- | --- |
| RL-05 / RL-06，触发价与现货需有独立金额预期 | R001 从真实 SDK increase 金额到 action，并用实际换汇计算复算 80 USDC。固定协议按 gross token 原子单位检查是否达到 100 USDC。以前只验证正数 min output 或能挂单，无法发现这个数值冲突。 |
| RL-02 / RL-04，临时缺失与确认不支持，避免异步刷新覆盖输入 | R003 用实际 state hook 完成完整 → 缺中间池 → 恢复，观察 Pay、输入和恢复后仍持有替代币。R007 对测试辨别力的结论沿用。 |
| TRD-158 费用复盘，按账户和市场的不同 owner 解读预算 | R009 已存在／新仓位的额外预留分别是 2／3 个 ATA。两次复审的夹具独立，均得到同一结果。 |
| #3337 签名顺序与 #3424 准备签名复盘 | 两跳原生 SOL、WBTC 纯币目标池、两个 sidecars 在固定 WASM 和冻结 LUT 布局夹具下得到 694／1,213 bytes 两笔，三条订单留在第二笔。R013 检查签名前的模拟顺序，R006 保留部分成功与重载的端到端验证缺口。 |
| RL-07，最终集成要保留对侧修复 | 正式 Git 历史普通合并仍有冲突，语义基线候选先通过 331 项。费用、未知账户、Swap/Wrap 和 keeper watcher 的原问题留在 [#3377](https://github.com/gmx-io/gmx-interface/pull/3377)。 |

本轮再次读 [TRD-324](https://linear.app/gmx-io/issue/TRD-324/support-attached-tpsl-on-solana-limit-entries)，已明确延后 Limit + TP/SL，属于已确认范围决定。临时试验确实得到现有拒绝，继续沿 TRD-324 跟踪。当前可核实的手工签名、挂单与市价成交证据继续按上表保留，没有扩大到 routed limit 触发、足额 market + sidecars 或部署 API 的改单、取消和余额复读。本轮未操作真实钱包、部署或广播。当前浏览器 flag-off 冷启动、owner 切换和外部 keeper 验收仍沿已有证据矩阵。

Ownership 使用 `513030bf3b` 和 90 天历史核对。Divhead 在交易路径有 40/72、orderActions 有 11/18 条提交，并审过 #3377。Qwinn 在 TradeBox 有 74/150、SDK orderTransactions 有 6/15 条提交。Tim 的 #3440 与共享 TradeBox 有交集。Sulliven 为依赖作者。R008 继续记录待确认的独立技术审查与决定。

## 第四轮维护性与架构复查（2026-12-15）

审查判断 **需修改**。以 #3466 `dc32269737`、release `513030bf3b` 为准。比较实际已合入 #3377 的 `43ac0737` 与同步 release 前的 `fd13af18`，共三个自有提交、24 个代码与测试文件、1 个随 PR 提交的需求文档。release merge 无额外冲突解决差异。GitHub 当前仍为 Draft，七类 checks 成功，暂无人工 review 或行内评论。四笔自有提交（含同步 merge）的 GPG 签名在本地有效。[#3466](https://github.com/gmx-io/gmx-interface/pull/3466) · [TRD-70](https://linear.app/gmx-io/issue/TRD-70)

- **R003 / R007 · 路由只在已有 Solana provider 构造。** `GmsolSyntheticsStateProvider` 在调用共享 state hook 前已持有 `swapRouting`，可从现有参数对象注入。让表单资格复用同一份候选逻辑，保留实际金额报价作为下单依据。当前 fallback 每次依赖变化会重新加载入口、建图再筛选。已选币在实时路由暂缺时，按钮沿 draft guard 关闭并保留金额，等待恢复或用户明确换币。保留首次默认选择及真实换币清空。无需增加 React state、缓存或第二个 loader。[Provider](https://github.com/gmx-io/gmx-interface/blob/dc32269737/src/domain/gmsol/GmsolSyntheticsStateProvider.tsx#L186) · [共享 hook 入口](https://github.com/gmx-io/gmx-interface/blob/dc32269737/src/domain/gmsol/GmsolSyntheticsStateProvider.tsx#L286)
- **R004 / R011 · 先删不可达入口，再改金额契约。** 删除 routed deposit 的字段、参数和透传后，路由输出的唯一新增生产消费者是 TradeBox create step。保留已有共享批次和两链各自的编码。按 R001 的限价规则决定在 app 侧传报价还是最终下限，字段命名对应真实滑点位置，R005 的 UI 直接读同一个最终值。改单路径另有真实约束，Solana update 要求 `minOutputAmount` 等于原单储存值。当前普通改单不能借触发价更新顺手改旧下限，沿用 R001 的产品决策范围。[共享批次](https://github.com/gmx-io/gmx-interface/blob/dc32269737/src/domain/synthetics/orders/tradeboxOrderBatch.ts#L18) · [改单约束](https://github.com/gmx-io/gmx-interface/blob/dc32269737/src/domain/gmsol/orderActions/buildGmsolOrderSteps.ts#L240)
- **R009 · Max 的 Increase 只需额外读取 Pay mint。** 现有 `swapTokenAddresses` 是独立 Swap 的 from/to 元组。#3466 把 Increase 也塞入该接口，但目标抵押 mint 已属于该仓位池的 long/short 集合，追加一次对缺失钱包 ATA 统计没有贡献。用明确的 Pay 地址作为 Increase 输入并归一化一次，池类型从 long/short 判断，缺失钱包 ATA 与额外订单 escrow 各按实际账户集合计算。复用现有 reserve 接口和 SOL/WSOL 转换即可。该减法属于 R009 的修正范围，静态核对了 TradeBox、PositionEditor 和 EVM sender 入口。[Max 入口](https://github.com/gmx-io/gmx-interface/blob/dc32269737/src/components/TradeBox/TradeBox.tsx#L345) · [共享参数](https://github.com/gmx-io/gmx-interface/blob/dc32269737/src/domain/synthetics/orders/orderTxnSender.ts#L46) · [费用消费者](https://github.com/gmx-io/gmx-interface/blob/dc32269737/src/domain/gmsol/orderActions/GmsolOrderTxnSenderProvider.tsx#L620)
- **R010 / R012 · 共用规则，保留独立的验证证据。** 路径解析单次循环返回有序市场，WASM hints 直接消费这个结果，去掉 builder 中验证后的二次查找和断言。实时市场是否可用仍由 step 检查。两类交易可共用 validator 中尾随市场账户的长度、顺序及角色比较，期望值仍分别由各自订单生成。独立 Swap 要求末跳就是订单市场，Increase 的仓位市场可以不同。继续由签前 validator 独立核对实际指令，签后记录仍消费解码出的订单 PDA。[路径规则](https://github.com/gmx-io/gmx-interface/blob/dc32269737/src/domain/gmsol/transactions/orderInputs.ts#L87) · [已验证市场仍重复 lookup](https://github.com/gmx-io/gmx-interface/blob/dc32269737/src/domain/gmsol/transactions/buildOrderTransactions.ts#L234) · [两处 ABI 检查](https://github.com/gmx-io/gmx-interface/blob/dc32269737/src/domain/gmsol/transactions/validateTransaction.ts#L605)
- **R014 · 共用 TP/SL 的减仓参数构造。** 同类减仓 payload 保持一个定义，有效性判断分别留在附带和独立入口。新增问题只针对 routed 主单新增字段触发的构造耦合。R006 仍记录完整 sender 恢复证据，R013 仍记录两组交易的模拟与签名先后。

R002 更新为 [#3377](https://github.com/gmx-io/gmx-interface/pull/3377) `557e2af69d`。直接合并两个 PR head 报 15 个冲突文件。以实际吸收的 #3377 head `a622b1bf0b` 作语义共同基线，得到无文本冲突的候选 tree `ac5375053e3006c88bf434f0ad1d648233625b1f`，相较 #3466 head 仅包含新上游的 12 个文件差异。候选 SHA 固定后，用档案快照及当前目标已安装的同锁依赖和固定 WASM，跑过 10 个定向文件、331 项测试，范围包括 TradeBox、费用、交易构造、sender 和 #3377 本次变更涉及的 Swap/Wrap 通知。首次 Vite 运行因档案没有 Git HEAD 中止，第二次用已审 head 的时间戳显式设定 PWA generation，业务源未变。原始 PR tree 及本轮候选差异的 whitespace 检查通过。最终 release 交付版本、真实钱包、链上 keeper 和重载组合仍沿 R002 / R006 跟踪。

R014 的临时用例把生产子单映射接入固定 WASM，不改合成交易和费用夹具。当前实现通过，删除 `swapPath: []` 后以 `Only increase orders may swap their pay token` 失败。再将两处子单 payload 收敛到一个私有构造函数后，TradeBox batch、GMSOL create steps 和 WASM builder 共 3 个文件、79 项通过。候选精简只验证在隔离目录，正式 PR 代码未提交此改动。此例应用 [#3337 维护性复盘](pr-3337-maintainability-review.md#局部精简机会) 的职责约束，并以 RL-05 的可失败标准核对实际产物。

## 逐项取舍与实施（2026-12-15）

目标登记在本地 TRD-70 task，沿用同一 Draft PR。下表接续原编号，保留此前各轮的历史证据。成本按改动和验证范围判断。

| ID | 影响及搁置代价 | 成本、风险与收益 | 本轮决定 |
| --- | --- | --- | --- |
| R001 | 已复现。当前报价下限可以让达到指数触发价的限价单无法执行。 | 中。删掉限价入口的现货报价约束，符合既定 GMTrade 对照。未来换汇仍受实际市场条件与协议校验影响，创建时的兑换价格不构成成交承诺。 | 实施。限价提交无独立抵押币下限，市价保留滑点保护。已建订单的原始参数继续按改单契约读取。 |
| R002 | 依赖版本确实不同。过早重复集成可能增加冲突和 review 噪音。 | 中高。最新 #3377 仍开放，候选已测试。最终交付树随正式合并方式变化。 | 延后。保留已验候选，待 #3377 进入 release 后核对正式差异和 CI。 |
| R003 | 已复现。暂缺路由时会重写支付币、清掉输入。 | 低至中。删除二次建图、动态导入和异步写回。保留在 token 快照仍可识别的已选币，下单资格随实际报价变化。风险集中在首次默认币和网络切换。 | 实施。缺路由时保留金额，初始无支付币时用直接支付币种，验证快照恢复。 |
| R004 | 已确认死代码。继续保留会让下一位维护者误以为抵押品编辑支持路由。 | 低。可沿原 builder 删参数和纯 Solana 死分支，风险由既有 SOL/WSOL 和 EVM 保证金用例检验。 | 实施。同步修正文档。 |
| R005 | 已确认。市价订单携带的最低抵押币到账此前无法在清单核对。 | 低。复用现有 Minimum receive 行，读和交易相同的最终值，精度按抵押币单位格式化。 | 实施。限价无独立下限，市价展示。 |
| R006 | 真实足额 TP/SL 和拆组后的完整恢复证据仍缺。 | 中高。真实资金验收需要人工签名，受控组包覆盖不了 keeper。扩大 sender 改动不能替代证据。 | 保留验证项。用正式子单构造验证固定 WASM 原子边界，足额与重载联动仍待补。 |
| R007 | 原 helper 只验证模拟返回为真时能入选。 | 低。移除该测试，把预算给实际 TradeBox batch 的缺路由反例和表单快照回归。 | 实施，接续 R003。 |
| R008 | PR 的历史手测、当前证据与依赖状态应能直接看懂。 | 低。可更新正文，明确此前手测对应原 head，以及本轮新增离线结果。 | 更新现有 Draft 正文。 |
| R009 | 已复现。把单币池算成双币池导致 Max 偏低。 | 低。池类型读池本身，Increase 只传额外支付币。已建仓位和新仓位分别用 provider 覆盖。 | 实施，保留签前精确模拟为发送依据。 |
| R010 | 已确认。多份静态路径规则有不同限制，增加维护和出错成本。 | 低至中。共用现有路径函数并复用它返回的市场，实时市场启用、WASM 及签前角色检查仍各管一层。 | 实施于 TRD-70 消费方。#3377 单独 Swap 的 builder 仍由上游维护。 |
| R011 | 已确认。共享 SDK 字段文案承诺最终下限，实际传入滑点前报价。 | 低。把最终值留在现有 app batch 类型，由同一个 selector 计算并供显示使用，EVM encoder 无新参数。 | 实施，与 R001/R005 联动。 |
| R012 | 已确认两处重复 ABI 比较。搁置会增加日后改路径账户规则时漏改一处的概率。 | 低。只提炼同一个 validator 内的比较，保持顺序、数量、去签名角色与错误保护。 | 实施同形比较。推迟改动通用 decoder 的解析策略。 |
| R013 | 已在受控 sender 复现第二组先签后模拟。当前仍在第二组广播前检查。 | 中高。改变公共 sender 会影响钱包弹窗、准备确认、拒签、有效期和重载恢复，需要 TRD-72 范围的证据。仅关本入口的批签会令不同入口形成两种流程。 | 延后至既有 TRD-72 条目。当前 PR 保留来源及验证边界。 |
| R014 | 行为当前正确。继承整个主单再清字段容易漏掉未来新增的支付约束。 | 低。附带和独立入口共用文件内构造函数，分别保留资格检查，用实际子单映射断言 ABI 中三订单的路由长度。 | 实施，子单只继承市场、抵押币、精度和方向。 |

交付提交 `5781adbc59` 已 GPG 签名并推送到 #3466。本轮业务 TS/TSX 163 增、200 删，净少 37 行。11 个定向套件共 340 项通过，变更 ESLint、Prettier 与 Git whitespace 检查通过。Trade 和 SDK 入口在原验收服务返回 HTTP 200。本轮未运行真实签名、广播或 keeper。正式依赖组合、足额成交及公共 sender 时序仍按 R002/R006/R013 跟踪。
