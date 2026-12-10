# #3337 增量实现与可维护性审查

2026-12-10 · **需修改** · 审查版本 `711ee29b3e`

最值得精简的是付款准备成本的输入、失败归因的职责和批量发送分支。先修复已复现的契约问题和 CI，再处理局部重复。以下方案以复用现有交易、验证、通知和刷新入口为前提。

## 范围与需求

基线是 Divhead 的 `5ef58eead9`。以远端 `711ee29b3e` 的最终源码核对之后的 21 条 Kenny 提交，包括 12 条 TRD-158 实现与跟进、6 条 QA 跟进和 3 条 release 合并。21 条提交的本地 GPG 核验全部为 `G`。目标 release 为 `aec4960c1d`。Sulliven 的 `de516f1e92` 在其中改变共享发送与通知契约，作为相邻依赖复核并单独归因。本地 `0c4f40b4db` 只作为通知样式候选参考。临时探针使用隔离 worktree，业务和 GitHub PR 只读。[PR #3337](https://github.com/gmx-io/gmx-interface/pull/3337) · [批量签名提交](https://github.com/gmx-io/gmx-interface/commit/de516f1e92)

- TRD-72 要求每笔在签名前验证并模拟，签名返回后验证钱包消息，发送前保持 kill switch 和身份检查。TRD-158 在现有 sender 上补错误归因、准备恢复和资金预估细节。[TRD-72](https://linear.app/gmx-io/issue/TRD-72) · [TRD-158](https://linear.app/gmx-io/issue/TRD-158) · [实施 PR #3424](https://github.com/gmx-io/gmx-interface/pull/3424)
- TRD-78 要求请求提交和 keeper 执行分别呈现，缺少证据时保留未知，同时继续账户刷新。问题 7 的专属分币规则已撤回，市价平仓回到共用交互。[TRD-78](https://linear.app/gmx-io/issue/TRD-78) · [TRD-101](https://linear.app/gmx-io/issue/TRD-101) · [QA 问题 7 的最终决定](https://github.com/gmx-io/gmx-interface/pull/3337#issuecomment-7589914649)

## 需要修改

2026-12-10 已在统一交易本地分支更新两处测试，恢复签名断言提交为 `a4e232c78d`，退出价夹具提交为 `d818986aca`。签名消息的单次编码优化提交为 `323bb8c621`。合计 8 个定向文件、244 项全部通过，App 和 Landing 类型检查及改动文件 ESLint 通过。生产文件只有两处既有批签格式差异，本次改动符合格式化结果。业务提交保存在本地。

### P2 · 两处旧测试仍持有已经变更的契约

**恢复签名。** `f2c54f3ddc` 按 Divhead 意见保留已确认准备签名和失败订单签名。真正的恢复入口已返回两条签名，但 `useGmsolOrderTransactions.spec.tsx` 的旧记录矩阵第 2、8 行仍只期待失败签名。早先 `9515816dec` 更新的是另一个断言。只把这两行改为 `[setup, orders]`，保留准备金额和未知状态预期。[旧矩阵](https://github.com/gmx-io/gmx-interface/blob/711ee29b3e/src/domain/gmsol/transactions/__tests__/useGmsolOrderTransactions.spec.tsx#L334-L354) · [Divhead 原意见](https://github.com/gmx-io/gmx-interface/pull/3424#discussion_r4825094526)

**成交价夹具。** TRD-243 合入后，`ExitPriceRow` 用净冲击 USD 除以平仓数量得到每个币的价格偏移。旧测试只注入百分比，且没有提供精度和平仓数量，导致 UI 以零偏移显示。最小方案是接受当前共用计算，夹具输入净冲击 −$2、平仓 2 BTC、BTC 8 位精度，保留独立的 $99/$101、有限价格与 sentinel 断言。隔离版只改上述两个测试文件后，29/29 通过。生产逻辑无需恢复旧百分比实现。[共用价格行](https://github.com/gmx-io/gmx-interface/blob/711ee29b3e/src/components/ExitPriceRow/ExitPriceRow.tsx#L14-L35) · [旧价格测试](https://github.com/gmx-io/gmx-interface/blob/711ee29b3e/src/components/TradeBox/__tests__/TradeBoxAdvancedPrices.spec.tsx#L31-L63)

### P2 · 独立批量命令复用了同一交易计划的准备恢复语义

单计划的 `hasOnlyPreparationConfirmed` 假设「有已确认签名且没有创建订单的 tracking request」代表只有准备动作完成。这个假设依赖当前错误属于同一个计划。独立批量发送把多条命令的签名放进同一个 progress，失败时再把整份错误交给所有剩余通知步骤。先撤单成功、第二笔签名过期时，已确认撤单会被归成“账户已准备，请重新下单”。用真实通知 store 和 `ToastContainer` 输入两个撤单步骤，已复现这段错误文案。归因是 `de516f1e92` 扩大了已有错误类型的使用范围。[准备判定](https://github.com/gmx-io/gmx-interface/blob/711ee29b3e/src/domain/gmsol/transactions/errors.ts#L112-L118) · [批量错误构造](https://github.com/gmx-io/gmx-interface/blob/711ee29b3e/src/domain/gmsol/transactions/sendOrderTransactions.ts#L1054-L1075) · [通知分派](https://github.com/gmx-io/gmx-interface/blob/711ee29b3e/src/domain/gmsol/transactions/sendGmsolOrderTxn.ts#L353-L363)

用已有的每步成功结果保留已完成动作，用当前失败步骤的交易证据供现有错误分类消费。未执行的后续步骤根据批次停止显示，避免再次套用同一份订单、签名和准备事实。优先让已有 `results` 和失败结果表达实际消费契约。当前 `failedIndex` 只有测试读取，生产从 `results.length` 定位失败步骤，而且准备阶段出错时返回的索引默认是 0。采用一个真实索引或删除无人消费的字段后，能减少状态同步点。保留归属明确的失败签名、已确认结果和 pending 持久化。补真实 sender 到通知的组合用例，覆盖先撤单成功再过期、同一计划先 wrap 再失败，以及未知广播。

### P2 · 分组批量签名提前请求依赖前序准备的签名

批量分组路径通过 `prepareDeferredGmsolPlanTransaction` 做静态校验，却发出 `simulated` 进度。完整的模拟在钱包已经返回全部签名、前序组已确认之后才运行。原批签测试增加两个断言后通过：钱包批签回调前实际只执行一次 RPC 模拟，两组完成后共两次。该行为与 TRD-72 的逐笔签名前模拟要求有直接差异。当前代码仍在广播前验证并模拟后组，本轮证据只覆盖签名顺序。归因同样是相邻的 `de516f1e92`。[延迟准备](https://github.com/gmx-io/gmx-interface/blob/711ee29b3e/src/domain/gmsol/transactions/sendOrderTransactions.ts#L343-L378) · [批签与补做模拟](https://github.com/gmx-io/gmx-interface/blob/711ee29b3e/src/domain/gmsol/transactions/sendOrderTransactions.ts#L851-L904)

最小方案是让依赖前组链上状态的计划走现成的顺序签名路径。每组开始前已有 blockhash 刷新、完整签前检查和会话校验。保留独立订单的批量签名来满足 QA 的一次授权体验。这样可删除延迟准备函数和分组批签专属分支。若产品选择让依赖组也一次签完，需要先确认明确的签名前校验契约，以及准备完成后后组过期时如何呈现真实结果。保留余额、LUT、签名完整性和每次广播前检查。

## 局部精简机会

签名前检查已移除未消费的 `networkFee` 和 `simulatedWalletBalance` 返回字段，提交为 `124b26d06c`。恢复测试复用已有的分类结果检查准备金额，移除了测试专用导出，提交为 `0ecb150195`。3 个定向文件、165 项全部通过，App 和 Landing 类型检查及改动文件 ESLint 通过。两笔业务提交已签名并保存在本地。

2026-12-10 已在统一交易本地分支实施下列前两项。GPG 签名提交为 `a31d9df38c` 和 `e73f01aa79`。主应用与 Landing 类型检查、改动文件 ESLint 和 Prettier 通过。7 个定向文件中 241 项通过，历史恢复矩阵第 2、8 行仍因期待单签名而失败，和审查基线一致。业务提交保存在本地。

### P3 · Max 的准备成本应接收「是否需要 user rent」

`58c4357c` 引入 `needsUserAccountLookup` 和 `hasUser`，调用方先判断 lookup 是否影响预算，再把 `undefined` 规约成 `false` 传给 `getGmsolIncreaseSolCosts`。单一消费者内，预算函数最后再用 `hasPosition` 忽略它。现在运行正确，但需要同时读两处才能确认已有仓位无需 user rent。把输入改为明确的 `userAccountRentNeeded`，provider 负责决定已知、未知和错误，费用函数只消费预算事实。保留 new position 的 lookup 门槛、已有仓位时 Max 可用、余额和 rent 错误仍阻断。隔离候选与 sender/cost/provider 的定向验证合计 167 项通过，其中包含上一条的批签顺序探针。[Max 预算入口](https://github.com/gmx-io/gmx-interface/blob/711ee29b3e/src/domain/gmsol/orderActions/GmsolOrderTxnSenderProvider.tsx#L545-L570) · [成本函数](https://github.com/gmx-io/gmx-interface/blob/711ee29b3e/src/domain/gmsol/transactions/solReserve.ts#L68-L105) · [Divhead 原意见](https://github.com/gmx-io/gmx-interface/pull/3424#discussion_r4825094542)

### P3 · 分类器承担了展示层才知道的 Pay 切换状态

`classifyOrderFailure(error, isPaySetToWsol)` 的生产调用固定传 `false`。通知 store 在它返回 `prepared` 后，核对 origin、正数 wrap 金额和实际回调结果，然后改为 `paySetToWsol`。测试中的 `true` 走另一条展示判定分支，真实用户流程不会走它。移除分类器的这个参数，让 store 继续拥有实际 Pay 切换。生产零个 `true` 调用已核对。迁移测试时保留该行为的通知集成断言以及 unknown 不切 Pay 的对照。[分类器](https://github.com/gmx-io/gmx-interface/blob/711ee29b3e/src/domain/gmsol/orderTracking/classifyOrderFailure.ts#L19-L60) · [真实 Pay 切换](https://github.com/gmx-io/gmx-interface/blob/711ee29b3e/src/domain/gmsol/orderTracking/GmsolOrderNotificationStore.tsx#L235-L257)

### P3 · 错误诊断可以少传一套消息和费用上下文

已复用 `throwIfGmsolPayerHasNoSol` 覆盖 unsigned、signed 和 definitive preflight，符合 Divhead 意见。当前 signed 路径把同一份 `signed.messageBytes` 编成 base64 两次。把该值在 `broadcastAndConfirmAttempt` 构造一次，供两处诊断共用。unsigned 已并行读当前和后续消息费，一旦模拟返回更高 slot，诊断会以新 slot 重新走 fee cache。能否复用已读 fee 作为同一消息的正数证据，需先验证已过期 hash 和不同 slot 的失败语义。可先只做单次编码。保留新鲜付款人账户证据、正数费用要求，及确定拒绝与未知广播的分界。[签名前诊断](https://github.com/gmx-io/gmx-interface/blob/711ee29b3e/src/domain/gmsol/transactions/sendOrderTransactions.ts#L204-L243) · [signed 诊断与广播](https://github.com/gmx-io/gmx-interface/blob/711ee29b3e/src/domain/gmsol/transactions/sendOrderTransactions.ts#L713-L759) · [Divhead 原意见](https://github.com/gmx-io/gmx-interface/pull/3424#discussion_r4825094510)

### 可选 · 收敛 WSOL 资格的交界处

当前 TradeBox 的 `selectTradeboxReusableWrappedTokenBalance` 同时供 validation 和 Max，已消除原来两个入口对余额的分歧。sender 从实际 order action 判定 atomic native increase，再从可信钱包余额构造交易。两处分别拥有表单预览和实际计划，不宜让 selector 依赖 sender 或让 sender 信任 UI 的余额。可在后续需求扩大时，以现有 order action 为真正的 eligibility 来源并使用纯规则作对照。当前先保留隔离，只审定这两处允许的场景和边界。已有 selector/Max 测试覆盖 0.2 SOL、1 WSOL、支付 0.5 SOL，native fee 仍从 SOL 预留。[TradeBox 资格](https://github.com/gmx-io/gmx-interface/blob/711ee29b3e/src/context/SyntheticsStateContext/selectors/tradeboxSelectors/index.ts#L2201-L2216) · [实际发送准备](https://github.com/gmx-io/gmx-interface/blob/711ee29b3e/src/domain/gmsol/transactions/sendOrderTransactions.ts#L89-L114) · [Divhead 原意见](https://github.com/gmx-io/gmx-interface/pull/3424#discussion_r4825094495)

## 历史保护与消费者

| 经验 | 当前触发 | 最终消费者 | 证据和结论 |
| --- | --- | --- | --- |
| RL-03，资金用途各自判定 | Native SOL 加仓附 TP/SL，或已有仓位追加保证金 | TradeBox validation、Max、真实签前余额检查 | 已有回归覆盖 WSOL 仅用于抵押品、已有仓位忽略无关 PDA 错误。签前成本、ATA 租金抵扣、Max 上界是各自的事实，保留分工。 |
| RL-04，已发生准备与未知广播独立 | 先准备钱包，下一笔失败或重载 | pending 恢复、错误卡片、Pay 选择 | 恢复结果保留准备与失败签名。两处旧测试与目标行为不一致，临时改断言后通过。unknown 仍由持久化签名阻断新单。独立批次复用了单计划的证据，需修改。 |
| RL-05，测试必须区分阶段 | 带依赖的分组批签 | 钱包授权和后续广播校验 | 事件名与真实 RPC 调用顺序分离，探针确认后组在批签后才模拟。需修正签名阶段。 |
| RL-01，复用同一 owner 及有界兼容 | keeper v1 回执和失败回执诊断 | SDK RPC transport、订单事件 decoder、toast、账户刷新 | 共用 `fetchSolanaTransaction` 并保留诊断 caller 的 RPC/timeout。真实 v0 创建和 v1 keeper fixture 已覆盖最终结果及 slot。未来版本限制与签名消息边界应保留。 |
| RL-02/04，刷新携带事实与身份 | keeper 完成、旧账户返回、用户关闭 toast | scoped refresh、账户 hook、交易入口 | 真实回执 replay 断言 refresh 使用 execution slot，旧会话失效和关闭后的追踪覆盖存在。本轮未重做旧 RPC 值迟到并贯穿最终交易按钮的演练，该证据保留开放。 |
| RL-07，核对最终组合 | TRD-243 合并、TRD-158 签名保留、Solana QA 交互撤回 | Shared ExitPriceRow、历史恢复矩阵、共用平仓弹窗 | 3 条断言已复现。只更新 fixture/预期后通过。开关专属改动已撤回，保留共用行为。 |

这轮保留三个已形成的复用接缝。准备成本在 validator 与剩余预算之间复用每项成本函数。回执诊断与生命周期读取共用 RPC helper。通知复用 `TransactionStatus`，允许多个 explorer 链接，但保持 EVM 旧调用的单链接入参。之前 TRD-158 问题清单的费用和错误精简建议按原编号接续。历史 TRD-116 的单交易删减依赖其实际构建范围，应用到本 PR 时仅用于审查哪些步骤确实依赖前序状态。[RL 经验](review-lessons.md#按改动检索) · [TRD-158 历史发现](trd-158-review-findings.md) · [交易链路复盘](solana-trading-dependencies.md)

## 验证与收敛

- PR `711ee29b3e` 无合并冲突。GitHub 的 type/lint/tests 作业在单测阶段失败 3 项，另 6 项检查通过。隔离源码复跑 6 个相关文件，213 通过、3 失败。隔离 worktree 共享同锁文件依赖，Vite 临时增加读取依赖路径许可，生产源文件与 PR 相同。[GitHub 失败日志](https://github.com/gmx-io/gmx-interface/actions/runs/48572345313/job/149243497037)
- 只改测试夹具和预期的对照 29/29 通过。Max 候选与批签顺序探针合计 167/167 通过。批次撤单经过既有真实渲染入口复现错误准备文案，独立验证可用于后续修复。
- 推荐顺序为 CI 夹具修复、复核 Sulliven 相邻批签契约并修复两处状态问题、最后收敛局部接口。Kenny 的局部实现可先做 Max、分类器和重复消息编码。批签改动由 Sulliven 一起确认，TRD-72 的签名前要求由 Divhead 确认。浏览器真实钱包、短暂余额变化、实际 keeper/刷新组合与新 head CI 仍是验收边界。本轮没有新增产品提交。
