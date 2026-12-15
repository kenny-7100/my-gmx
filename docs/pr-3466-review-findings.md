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
| R001 | 行为差异 · 高 | 新增的 routed limit 用创建时的实时报价计算 `min_output`，与指数限价同时约束后续执行。SOL→USDC 支付 BTC 限价单时，BTC 已达到触发条件，SOL 的兑换价值仍可能独立跌破该下限。协议在入场执行时对兑换后的抵押币数量校验；GMTrade 的 Market/Limit Increase builder 均传 swap path，未设置 min output。当前用户实测的限价证据仅到挂单。 [TRD-70 金额来源](https://github.com/gmx-io/gmx-interface/blob/dc322697/src/context/SyntheticsStateContext/selectors/transactionsSelectors/tradeBoxOrdersSelectors.ts#L200) · [应用滑点](https://github.com/gmx-io/gmx-interface/blob/dc322697/src/domain/gmsol/tradebox/buildTradeboxOrderAction.ts#L113) · [GMTrade 限价构造](https://github.com/gmsol-labs/gmx-solana-interface/blob/1fa49d5bc4c5defc5f17ffc163e1beeee8407df7/app/src/components/TradeBoxNew/utils/execOrderNew.ts#L403) · [协议到账校验参考](https://github.com/gmsol-labs/gmx-solana/blob/15bedeb8be949184e248bd502a2d46b154176e0b/programs/store/src/ops/order.rs#L1805) | 明确限价入场兑换下限的产品规则及资金保护。若保留创建时的下限，界面明确说明独立的成交条件并确认挂单后可调整或撤销重建的处理方式。用相同指数触发条件、兑换输出分别高于和低于阈值的样本核对 keeper 结果与反馈。 | 源码语义已核实，线上发生频率和产品选择待确认 |
| R002 | 交付 · 高 | #3466 继承 #3377 旧 `a622b1bf`，上游当前为 `95d28ccd`。直接合并两 head 有 13 个冲突文件，会把上游修订和自有改动混在同一 diff。只读预演 `release + 95d28ccd` 无冲突，将 `43ac0737..fd13af18` 用临时 index 三方应用也干净。 [#3377 当前讨论](https://github.com/gmx-io/gmx-interface/pull/3377) | 上游进入 release 后按正式版本保留 TRD-70 三个自有提交，验签并核对自有 diff 和最终组合。无需把上游 13 处冲突逐一算成新问题。检查新 head 的 build/CI 和业务路径。 | 最终组合待构建和验收 |
| R003 | 维护性 · 中 | Provider 每个市场快照建一次路由，`useTradeboxState` 在支付币、抵押币、市场数据等依赖变化后动态加载同一模块并再建图，再次计算候选。展示 selector 用 Provider 的路由、标准 selector 参数和自己的筛选；已选择支付币的保留与输入清空由另一份策略决定。当前测试只立即断言原值，异步 effect 未实际完成时也可能通过。无已测用户可感知的性能结论。 [Provider](https://github.com/gmx-io/gmx-interface/blob/dc322697/src/domain/gmsol/GmsolSyntheticsStateProvider.tsx#L186) · [状态 effect](https://github.com/gmx-io/gmx-interface/blob/dc322697/src/domain/synthetics/trade/useTradeboxState.ts#L716) · [显示候选](https://github.com/gmx-io/gmx-interface/blob/dc322697/src/context/SyntheticsStateContext/selectors/tradeboxSelectors/index.ts#L600) | 沿现有 Solana provider 注入已计算路由，候选和 fallback 复用同一个资格判断。合并同币及 SOL/WSOL 的重复判断并清理无生产调用的 `getNoSwapPayTokens`。以可路由→不可路由、缺数据→恢复、抵押切换及卸载为样本，等待 effect 实际完成后核对 selector 和表单。 | 已确认重复职责，待修改 |
| R004 | 死分支和错误交付说明 · 中 | 新增 routed EditCollateral 参数及透传无可达使用方。PositionEditor 的转换入口来自 Arbitrum USDG，`buildEditCollateralOrderBatch` 在 gmsol 与 swap 同时出现时先返回，新增 `gmsol && swap` 字段不可达。即便以后移除该门，普通 swap 把输入 token 数量和输出 token 数量分别保存，Solana step 却要求它们相等，且 routed deposit 会经过严格固定账户数的 deposit decoder。当前 scope 根据 GMTrade 保留原币种，说明文档称编辑也沿用同一支付币路由容易误导。 [batch](https://github.com/gmx-io/gmx-interface/blob/dc322697/src/domain/synthetics/orders/positionOrderBatches.ts#L159) · [step](https://github.com/gmx-io/gmx-interface/blob/dc322697/src/domain/gmsol/orderActions/buildGmsolOrderSteps.ts#L409) · [deposit decoder](https://github.com/gmx-io/gmx-interface/blob/dc322697/src/domain/gmsol/transactions/buildOrderTransactions.ts#L155) | 移除本 PR 的 routed deposit 参数和透传，保留实际 SOL/WSOL 存取行为，以及 EVM USDG 路径。文档写明编辑保证金适用的币种规则。 | 已确认，待修改 |
| R005 | 可解释性 · 中 | Routed increase 签入链上最低到账，但 TradeBox 的 Minimum receive 行仅对 Swap 显示。用户看到支付、仓位规模和预览，无法从这个入口核对限制 keeper 执行的实际抵押币数量。限价处理与 R001 共用产品决策，此条负责展示契约，后续不再按 Long/Short 或各 token 重报。 [Minimum receive 行](https://github.com/gmx-io/gmx-interface/blob/dc322697/src/components/TradeBox/TradeBoxRows/MinReceiveRow.tsx#L14) | 若该门保留，从与订单同一经过滑点的值显示适用的最低抵押品到账量及币种。用 6/8/9 位小数和 1 个最小单位的差分对照可见值与未签名指令。 | 已确认展示缺口，最终文案与 R001 联动 |
| R006 | 验证缺口 · 中 | 已有一跳 routed TP/SL builder 样本只用 SPL USDC 支付。补做的 Long/Short 原生 SOL 两跳、WSOL 初始余额 0 的离线组包均成功，仍缺用户场景的足额模拟与 keeper 成交，以及第一笔准备交易成功、第二笔拒签或未知、重载后原金额续做的实际 sender 串联证据。之前用户场景 4 是已观察到的余额预检拒绝。 [现有原子样本](https://github.com/gmx-io/gmx-interface/blob/dc322697/src/domain/gmsol/transactions/__tests__/buildOrderTransactions.spec.ts#L125) · [拆组规则](https://github.com/gmx-io/gmx-interface/blob/dc322697/src/domain/gmsol/transactions/buildOrderTransactions.ts#L421) | 用真实 sender 和无资金 fixture 串联准备确认、拒签、重挂载与重试，断言 WSOL 不重复包装、三笔订单一起创建、pending 保留正确签名和三账户。足额场景的真实请求及成交按既有手工验收流程补证。 | 证据未闭合 |
| R007 | 测试质量 · 低 | 自有差异约新增 259 行测试、234 行生产 TS。新增 `getSwapPayTokens` 用例把 `hasSwapPath` mock 为真，只证明直付与被 mock 为有路径的两项穿过滤器，不会暴露共享 selector 或异步 fallback 选错。路由和 sender 资金路径的测试有独立价值。 [现有筛选测试](https://github.com/gmx-io/gmx-interface/blob/dc322697/src/context/SyntheticsStateContext/selectors/tradeboxSelectors/index.spec.ts#L27) | 与 R003 同一修复时，把低风险 helper 测试替换成实际 selector 或 hook 的有效反例，保留数量、编码、恢复等高风险证据。 | 已确认低判别力，依附 R003 实施 |
| R008 | PR 证据及关键设计输入 · 中 | PR 正文仍说所有真实签名、广播和 keeper 执行待验，与用户截图中的 routed Short Market 成交、routed Limit Long 创建、直接 USDC 支付成功不一致。也未记录有资金影响的限价 swap 最低到账选择、最新上游范围及 TP/SL 的余额阻断。当前 GitHub 无正式 review 记录，无法从现有记录确认此决策已由技术负责人审阅。 [PR 正文与讨论](https://github.com/gmx-io/gmx-interface/pull/3466) | 在后续有授权的 PR 更新中写入手测边界及已确认决策，引用问题表与新组合 CI。Divhead 熟悉 gmsol 交易链路，qwinndev 与 timgmxio 熟悉共享 TradeBox 和 SDK。产品约定由任务负责人确认。 | 交付记录待更新 |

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
