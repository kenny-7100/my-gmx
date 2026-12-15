# Draft PR #3463 增量自检与问题记录

**2026-12-15 实施后状态。** R02、R05、R08–R16 已实施，R04 暂缓。R01、R03、R06、R07 沿用既有处理。现行结论与验证见 [R01–R16 逐项实施判断](#r01r16-逐项实施判断)。

**实施前复审（2026-12-15）。** 审查对象是 [Draft PR #3463](https://github.com/gmx-io/gmx-interface/pull/3463)，head `839bee312534e7d709f8bfe9203adb123b145239`，GitHub base `2155cc0ee81a0b14128288bd3e03ac41dd0ca8a1`。按 TRD-72 的 QA 后续范围核对五个签名提交、12 个文件及三项反馈。R02 的跨标签签名替换边界、R04、R08 和新证实的 R13 优先处理。R14、R15 是自动恢复暴露的通知问题。R06 的 CI 缺口已关闭，真实钱包恢复仍待验收。原编号及历史复审保留。

## 问题记录表

编号按根因固定。有新证据时更新原行。相同触发条件或同一缺口在后续复审沿用原编号。

| 编号 | 优先级与状态 | 发现与证据 | 最小修正或收口条件 |
| --- | --- | --- | --- |
| R01 | P2 · 已修复 | **页面只是查签名，却自动提示正在发送订单。** #3463 在页面恢复时调用现有手动路径，`checkRecord` 在 RPC 返回前发 `Submitted`，通知 store 进入 `sending`。Trading 按钮显示 “Checking transaction status…”，同时 toast 显示 “Sending order request…”。挂起 status RPC 的探针确认通知状态为 `sending`，签名及广播均为零。用户无需操作即可遇到相互矛盾的提示。旧路径同样复用这类通知，#3463 新增的是页面主动触发。证据见 [自动入口](https://github.com/gmx-io/gmx-interface/blob/b1f3931fe749e4c8c5320469a65216abbfc826cb/src/domain/gmsol/orderActions/GmsolOrderTxnSenderProvider.tsx#L426)、[事件来源](https://github.com/gmx-io/gmx-interface/blob/b1f3931fe749e4c8c5320469a65216abbfc826cb/src/domain/gmsol/transactions/sendGmsolOrderTxn.ts#L158) 和 [通知文案](https://github.com/gmx-io/gmx-interface/blob/b1f3931fe749e4c8c5320469a65216abbfc826cb/src/components/StatusNotification/SolanaOrderStatusNotification.tsx#L36)。 | 自动查证等待期沿用按钮的 Checking 状态，终态再复用既有通知。若需要进度 toast，则明确显示正在查证。保留终态错误、原签名和 keeper 跟踪。断言悬挂 RPC 时不会出现发送提示。 **复审** 自动等待期只有检查按钮显示进度，现有 toast 在结果返回时创建。挂起 RPC 时无 toast，确认后通知保留原签名和跟踪标记。 |
| R02 | P2 · 已修复 | **去重仅存于组件实例，同一钱包会话重挂载会再次自动请求。** 模拟原签名始终为 `processed`，第一次自动检查后卸载再挂载交易页 provider，`ActiveSolanaSession` 对象和签名均相同，实际发了两次 RPC。应用的 provider 属于 Solana Trade 路由，路由离开再返回可重建实例。若 RPC 频繁失败，重复进页面会反复带来按钮等待及未知状态通知。证据见 [实例 ref](https://github.com/gmx-io/gmx-interface/blob/b1f3931fe749e4c8c5320469a65216abbfc826cb/src/domain/gmsol/orderActions/GmsolOrderTxnSenderProvider.tsx#L407) 和 [路由挂载](https://github.com/gmx-io/gmx-interface/blob/b1f3931fe749e4c8c5320469a65216abbfc826cb/src/App/MainRoutes.tsx#L138)。 | 若保留「钱包恢复后一次」契约，让尝试记录跟随钱包会话及签名，而非路由实例。仍可手动重试，新会话可重新检查。用同一会话和签名的重挂载做反例。 **复审** 持有查证 lease 后按钱包会话与签名记录自动查询。同一会话重挂载只查询一次，手动入口仍可重试。 **维护性复审**：外层用读到的 A 记 WeakMap，查证层会重读存储。探针在 acquire 与查证间把 A 换成 B，首轮实际查 B；B 为 processed 后同一会话重挂载，B 被查第二次，记录仍在且无签名/广播。线上频率未知。应在真正读取并查证签名的边界核对同一记录，沿用同签名去重及手动重试。 **状态归属补证** 裸模块级 WeakMap 是新增的跨路由可变状态，现行代码规范要求封装。可放入已管理 session 和 lease 的 GmsolOrderSubmitter，登记动作与 reconciliation 的实际读记录相邻。保留 WeakMap 的会话释放语义。现有 onChecking 捕获异常后仍继续查 RPC，不能靠在通知 observer 里抛异常跳过去重。用明确的跳过结果保留静默退出和手动重试。 [现有 lease owner](https://github.com/gmx-io/gmx-interface/blob/839bee3125/src/domain/gmsol/transactions/GmsolOrderSubmitter.ts#L56-L134) · [观察回调的容错](https://github.com/gmx-io/gmx-interface/blob/839bee3125/src/domain/gmsol/transactions/pendingSubmission.ts#L82-L96) |
| R03 | P2 · 已修复 | **缺少 `trackExecution` 的旧记录会从当前 TradeBox 模式推断原交易。** 同一条旧 TradeBox 记录，只切当前 Market / Limit 模式，自动恢复得到不同的 `trackExecution`。刷新后的当前模式并非旧交易的证据。可能漏掉旧市价单的 keeper 跟踪，或对旧限价记录启动无关跟踪。当前版本写入的显式 true/false 有优先级。证据见 [推断规则](https://github.com/gmx-io/gmx-interface/blob/b1f3931fe749e4c8c5320469a65216abbfc826cb/src/domain/gmsol/orderActions/GmsolOrderTxnSenderProvider.tsx#L394)、[消费方](https://github.com/gmx-io/gmx-interface/blob/b1f3931fe749e4c8c5320469a65216abbfc826cb/src/domain/gmsol/transactions/sendGmsolOrderTxn.ts#L152)。 | 自动查证使用落盘标记。无法证实旧交易类型时只恢复提交状态，保留手动入口原有兼容语义。若要求自动恢复旧单的 keeper 跟踪，应从旧单可验证证据推断。 **复审** 自动恢复只消费持久化标记。Market 表单下验证缺失、false、true 三种记录。既有手动模式兼容测试通过。 |
| R04 | P2 · 暂缓 | **签名已确认时，按钮仍被账户刷新占住。** 旧手动流程先 await 余额和账户刷新，再清 checkpoint。自动路径沿用它，用户打开页面即进入阻塞。探针返回 confirmed 并挂起刷新，看到 checkpoint 仍在且 `isChecking=true`。SDK HTTP 默认超时 30 秒。刷新成功时这段等待短，API 慢或失败时，链上查证已完成但用户仍等待。证据见 [恢复顺序](https://github.com/gmx-io/gmx-interface/blob/b1f3931fe749e4c8c5320469a65216abbfc826cb/src/domain/gmsol/transactions/GmsolOrderSubmitter.ts#L307)、[账户 slot floor](https://github.com/gmx-io/gmx-interface/blob/b1f3931fe749e4c8c5320469a65216abbfc826cb/src/domain/gmsol/useGmsolAccountData.ts#L94)。 | 若预期确认后直接解除查证状态，保留 slot floor 和账户 syncing 门控，再让交易签名终态与刷新完成各自独立。若接受同一段等待，应明确状态文案并验收慢刷新和错误恢复。单独提前清 checkpoint 会留下旧快照资格问题。 **当前复审** 在 release head 上使用真实 provider、checkpoint、通知 store 与共享按钮逻辑，确认 slot 73 后挂起账户刷新。按钮仍禁用，原签名保留且无通知。拒绝刷新后，按钮解除并显示原签名已提交。该反例证明查证与刷新耦合，失败刷新后的实际账户快照资格仍需复验。 |
| R05 | P3 · Size 与 Funding 回归已补齐 | **Size 的正式测试跳过了产品入口。** 测试直接传 bigint 给 setter，随后验证精确金额和构建结果。删除 `OrderEditor` 中 Solana 限价专用的初始化分支，现有新增测试仍会经过同一个 setter 调用。它保护价格改单精度，无法防止实际弹窗恢复显示长小数。Funding 的 DOM 边界曾用临时组件探针验证，已无长期自动消费者检查。两者目前仍有行为证据，本行记录的是回归保护范围。见 [测试入口](https://github.com/gmx-io/gmx-interface/blob/b1f3931fe749e4c8c5320469a65216abbfc826cb/src/components/OrderEditor/OrderEditor.orderBatch.spec.tsx#L115) 与 [生产入口](https://github.com/gmx-io/gmx-interface/blob/b1f3931fe749e4c8c5320469a65216abbfc826cb/src/components/OrderEditor/OrderEditor.tsx#L889)。 | 扩充现有编辑器集成夹具的限价开仓样本，从实际打开弹窗开始验证显示以及只改价格的未签名指令；优先保留能在回归时失败的单条用例。Funding 已有本地视觉验收，后续按测试准入决定是否固化边界检查。 **复审** 使用既有订单 fixture 渲染真实 OrderEditorContainer，打开限价开仓单，断言 100.00 USD 初值，只改限价时观察到出站更新省略 Size，钱包提示为零。 **当前复审** 对生产 FundingPayoutRow 加临时 DOM 反例，有/无报价、同币合计达到阈值、零值及共享余额默认格式均已核对。测试已清理，长期 Funding 回归仍沿用本编号。 |
| R06 | 原 P2 · 堆叠 CI 缺口已关闭 | #3463 已重建到 release。当前 head 的 Audit、标准 Lint/Type Checking/Tests、SDK standalone、回归、组件测试、两个 Pages 全部成功。GitHub merge ref 的 tree 与当前 head 相同。 | 实际 release tip 已前移至 `513030bf3b`，较服务端这次 merge ref 的 base 多 #3370。用 `merge-tree` 预演当前 release，无冲突，核对其唯一附带的五个样式文件。浏览器与实际钱包恢复仍是独立验收证据。 [当前 Checks](https://github.com/gmx-io/gmx-interface/pull/3463/checks) |
| R07 | P3 · 沿用 GMX 列表舍入 | **两位小数与 Tano 原始例子的舍入方向有差异。** 当前 GMX 列表真实格式化与弹窗均把 `5.995217413183695418` 显示成 `6.00`。Tano 举的是 `5.99`，用户随后要求与现行 EVM 一致，并复现 `9.99199525710186596 → 9.99`。前者是对原反馈样例的差异，已有证据支持「跟现行列表舍入」这一选择。列表另有 `< $0.01` 阈值，输入框是可编辑数字，亚分订单可达性未证明，此处不按产品缺陷计。见 [订单列表](https://github.com/gmx-io/gmx-interface/blob/b1f3931fe749e4c8c5320469a65216abbfc826cb/src/components/OrderItem/OrderItem.tsx#L354)。 | 在 review 中明确以当前订单列表规则为准。只有产品明确要求截断时才改变舍入规则，并重新对照两处显示和精确提交。 |
| R08 | P2 · 已修复 | 自动恢复走与手动查证相同的回调。旧 TradeBox 的已确认包 SOL 准备记录到达时，通知 store 按 origin 调用当前挂载表单的 wrapped Pay handler。当前表单使用原生 SOL 且抵押币为 WSOL 时，用户未点任何按钮，Pay 仍会被改为 WSOL。当前 handler 能检查币种是否兼容，但记录没有绑定当前草稿。 | 受控迟到反例先确认新表单显示 SOL、查证挂起，解析确认后直接观察 Pay 变成 WSOL、通知切到 `paySetToWsol`，零签名与广播。自动路径只恢复事实、展示已包金额及签名；手动查证与同次活动提交保留已有切换体验。 [自动入口](https://github.com/gmx-io/gmx-interface/blob/839bee3125/src/domain/gmsol/orderActions/GmsolOrderTxnSenderProvider.tsx#L407) · [通知触发表单更新](https://github.com/gmx-io/gmx-interface/blob/839bee3125/src/domain/gmsol/orderTracking/GmsolOrderNotificationStore.tsx#L235) · [Pay 消费](https://github.com/gmx-io/gmx-interface/blob/839bee3125/src/components/TradeBox/hooks/useTradeboxNativePayWrapped.ts#L17) |
| R09 | P3 · 已接入刷新，实机待验 | 已确认的准备交易在恢复时先清 checkpoint 并返回准备成功的分类，跳过正常确认分支的 slot 同步。#3337 已有此手动分支，#3463 使它在进入页面时自动运行。一旦余额或 ATA 已变，表单资格仍可能短暂依赖本来的读取时序。与 R04 的普通订单等待方向不同。 | 同一 provider 探针验证已确认准备签名可见且 checkpoint 清除，账户刷新 hook 调用为零。尚未证明生产余额过期持续多久、重复准备或真实发送失败。复用准备确认的账户数据同步；保留“仅准备完成”文案和签名，区分真正确认的订单，并让相应按钮等所需数据再可用。 [准备终态提前返回](https://github.com/gmx-io/gmx-interface/blob/839bee3125/src/domain/gmsol/transactions/GmsolOrderSubmitter.ts#L288-L321) · [确认后账户刷新](https://github.com/gmx-io/gmx-interface/blob/839bee3125/src/domain/gmsol/orderActions/GmsolOrderTxnSenderProvider.tsx#L157-L177) |
| R10 | P3 · 已统一草稿快照 | 同一订单打开时，`OrderEditorDraft.initial.sizeDeltaUsd` 已冻结原始 Size。PR 又从显示组件读取 live order，在 `sizeInput.storedSizeUsd` 留第二份 bigint。builder 用第一份判断外部变更，费用、杠杆和出站金额经 selector 用第二份。维护者需要同步两份初始化与清理合同。 | 复用当前订单与 session 已绑定的打开快照，Size state 只存输入字符串。用 undefined 表示未编辑，显式清空仍为短路的空字符串。只在 Solana 限价增仓用快照初值，EVM 和 TP/SL 继续用原输入路径。临时原型验证 36 项，包括真实弹窗、只改价不改 Size、手输、清空和重开。生产代码体量基本持平，收益是单一金额来源。 [草稿快照](https://github.com/gmx-io/gmx-interface/blob/839bee3125/src/domain/synthetics/orders/useOrderEditorState.ts#L125) · [第二份状态](https://github.com/gmx-io/gmx-interface/blob/839bee3125/src/domain/synthetics/orders/useOrderEditorState.ts#L50) · [外部改单守卫](https://github.com/gmx-io/gmx-interface/blob/839bee3125/src/domain/gmsol/orderActions/buildGmsolOrderSteps.ts#L225) **相邻消费点** 编辑器已有精确的 sizeDeltaUsd selector，渲染末尾却再次 parse 文本，只供 Close 的 USD 副值和 Max 高亮。当前没有观察到限价 UI 原值丢失，因为这两个消费仅在减仓分支有显示效果。实施单快照时可顺手让这两个消费复用 selector，以零值保留原有无效输入表现。保留 TP/SL 和 Max 对照。 [精确 selector 消费](https://github.com/gmx-io/gmx-interface/blob/839bee3125/src/components/OrderEditor/OrderEditor.tsx#L216) · [二次解析与 Close 消费](https://github.com/gmx-io/gmx-interface/blob/839bee3125/src/components/OrderEditor/OrderEditor.tsx#L964-L1052) |
| R11 | P3 · 已精简 fixture | 限价增仓 UI 用例与共享 fixture 分别包装同一 `gmsolOrderSubmitter.acquire`。外层注入拒绝，内层保存出站参数，清理再分别恢复。测试依赖模块级包装顺序，后续 fixture 生命周期改动会影响这条断言。 | 让 fixture 在同一个观察点完成收集与离线终止，现有组件测试 story 默认继续委托。原型测试净减 13 行，仍经过真实弹窗、lease 和生产构建，断言出站 update 无 Size、钱包提示为零。R05 保留真实消费者回归覆盖的原结论。 [fixture 包装](https://github.com/gmx-io/gmx-interface/blob/839bee3125/src/domain/gmsol/orderActions/__tests__/GmsolOrderEditorFixture.tsx#L99-L130) · [用例包装](https://github.com/gmx-io/gmx-interface/blob/839bee3125/src/components/OrderEditor/__tests__/OrderEditorLimitIncrease.spec.tsx#L23-L45) |
| R12 | P3 · 已精简自动入口 | 自动恢复在 Provider 读取 pending，并用原 origin/target 组装只为手动关闭弹窗服务的参数，还要读取当前 TradeBox legacy 模式。随后底层重新选择实际记录，通知 ctx 使用实际记录的 origin，自动调用方也不消费 modal ownership 结果。这样只读恢复会携带无消费者的当前表单参数。 | 给已有 check 入口的自动模式只传 lease 与通知依赖，手动入口保留 origin/target 和旧模式兼容。原型生产净减 5 行，81 项定向通过。保留 R02 的真实签名去重，R08 的表单副作用仍须明确禁用。两项根因分别在原编号，接口清理可随 R08 一起落地。 [Provider 组装](https://github.com/gmx-io/gmx-interface/blob/839bee3125/src/domain/gmsol/orderActions/GmsolOrderTxnSenderProvider.tsx#L387-L433) · [查证结果归属](https://github.com/gmx-io/gmx-interface/blob/839bee3125/src/domain/gmsol/transactions/sendGmsolOrderTxn.ts#L183-L218) **接口取舍** 自动调用只需要会话资格、lease、通知和安全诊断。表单 target 与 legacy 值可留在手动适配层。R02 收口后，Provider 可以一并删掉查 pending 和 holder 的预检，只在就绪后调用入口，Check 层复用 lease 的忙碌和 session 判定。保留 Provider ref 用于一次挂载触发控制，并用 R16 保护钱包就绪转换。 |
| R13 | P2 · 已修复 | 第一次签名查询返回 null，finalized block height 超过记录的 last valid height，过期复查对同一签名已经返回 confirmed。过期函数只返回 false，reconciliation 继续读第一次的空结果。最终通知为 unknown，checkpoint 保留，按钮仍要求点 Check transaction status。探针观察两次 RPC 后就呈现 unknown，手动第三次查询才清记录，零签名与广播。该缺口来自原状态分类，#3463 的每会话只自动查一次让它直接阻断刷新自动恢复的目标。 | 在状态查询边界保留并消费后一次响应的 status 和 context。确认、已确认链上失败、仍未确认、已过期分别处理。仅在 finalized 条件成立且足够新的查询仍为空时判过期。保持手动重试和 R02 同一实际签名去重。 [两次读取间的过期复查](https://github.com/gmx-io/gmx-interface/blob/839bee3125/src/lib/solana/transactionExpiry.ts#L22-L38) · [实际消费](https://github.com/gmx-io/gmx-interface/blob/839bee3125/src/domain/gmsol/transactions/pendingSubmission.ts#L98-L115) |
| R14 | P3 · 已修复 | finalized 高度已过、足够新的二次读取仍为空，自动恢复清 checkpoint 并发出 expired。错误携带原签名，通知分类没有消费 expiredSignature，最终通知 store 的 signatures 为空，用户失去这次恢复对象的浏览器链接。既有分类测试显式锁定空列表。这个手动恢复已有的追溯缺口被扩大到页面自动清理。 | 保留 expired 终态与原签名。与已确认的准备签名并列保留，按签名去重。避免把过期签名放入 pending 或 confirmed 导致状态误判，保留准备和失败双链接。 [过期并清记录](https://github.com/gmx-io/gmx-interface/blob/839bee3125/src/domain/gmsol/transactions/GmsolOrderSubmitter.ts#L277-L286) · [分类](https://github.com/gmx-io/gmx-interface/blob/839bee3125/src/domain/gmsol/orderTracking/classifyOrderFailure.ts#L19-L32) · [链接消费](https://github.com/gmx-io/gmx-interface/blob/839bee3125/src/components/StatusNotification/SolanaOrderStatusNotification.tsx#L89-L112) |
| R15 | P3 · 已修复，浏览器待验 | 延迟自动查证 RPC，在等待中显示一条独立通知，再返回旧签名 confirmed。真实回调、通知 store 和 helper 在创建恢复结果前调用一次无参数 toast.dismiss()，因此会关闭当前其他通知。探针捕获 React Toastify 的调用边界，未在真实浏览器观察动画。手动提交流程的全局替换规则被后台结果触发。 | 自动恢复沿用现有终态和 keeper 逻辑，通知展示只操作自身标识，并明确单通知容器里的排队或替换行为。保留显式下单通知的既有体验。 [后台结果创建通知](https://github.com/gmx-io/gmx-interface/blob/839bee3125/src/domain/gmsol/transactions/sendGmsolOrderTxn.ts#L161-L176) · [共用 store](https://github.com/gmx-io/gmx-interface/blob/839bee3125/src/domain/gmsol/orderTracking/GmsolOrderNotificationStore.tsx#L151-L158) · [全局清理](https://github.com/gmx-io/gmx-interface/blob/839bee3125/src/lib/helperToast.tsx#L57-L60) **通知结构** 终态当前必须先伪发 Submitted，才能由 store 建出 sending 和待结算的 stepKey，成功和失败出口各重复一次。修 R15 时让恢复结果直接驱动现有分类、通知结算和 watcher，保留发送入口原有事件及 pendingSteps。这样同时删除恢复侧的两处伪 Submitted，R01 继续约束等待期间不显示 sending，R08 保留交互副作用边界。 [重复事件](https://github.com/gmx-io/gmx-interface/blob/839bee3125/src/domain/gmsol/transactions/sendGmsolOrderTxn.ts#L160-L179) · [通知 step 消费](https://github.com/gmx-io/gmx-interface/blob/839bee3125/src/domain/gmsol/orderTracking/GmsolOrderNotificationStore.tsx#L125-L225) |
| R16 | P3 · 已补齐同挂载回归 | **钱包就绪测试只证明了重新挂载。** 用例先挂载 isRestoring=true，随后卸载并以 false 重挂。临时从生产 effect 的依赖里移除 isWalletReady，原用例仍通过。补充的同一 Provider、同一 session 探针在原 head 通过，在变异版本不能进入 checking，证明原用例保护不到恢复转换。当前生产代码在这条受控转换上通过。 | 用同一套 mount fixture 更新 wallet context 并 rerender，替换原用例的卸载和重挂，保留未就绪零请求、就绪后一次查证、原签名终态与零签名/广播断言。R02 的路由重挂载用例继续保护另一条生命周期。 [现有用例](https://github.com/gmx-io/gmx-interface/blob/839bee3125/src/domain/gmsol/orderActions/__tests__/GmsolOrderTxnSenderProvider.spec.tsx#L275-L302) · [恢复 effect](https://github.com/gmx-io/gmx-interface/blob/839bee3125/src/domain/gmsol/orderActions/GmsolOrderTxnSenderProvider.tsx#L407-L433) |

## 历史经验与本次反证

| 经验或规范 | 当前触发 | 最终消费者 | 结论 |
| --- | --- | --- | --- |
| RL-04 会话和持久状态，#3424 恢复需携带准备签名 | 旧签名查询期间切换钱包，同一钱包的另一 tab 写入新签名，或发送 lease 正在持有 | pending 记录、查证按钮、发送资格 | 已保护。正式测试覆盖旧钱包迟到，临时探针覆盖其他 tab 新签名保留和活跃 lease 不接管。无签名、无广播。多笔准备恢复沿用既有链路，当前未重新走实际发送到重载。 |
| RL-02 区分链上事实、账户同步与有界等待 | 已 confirmed、余额和订单刷新仍挂起 | 查证按钮、账户快照及下单资格 | 已证实等待耦合，R04。历史 slot floor 通过 `refreshGmsolAccountDataAfterTransaction` 消费。复用已有门控，不能用旧快照替代新事实。 |
| RL-04 阶段文案和输入归属 | 自动恢复和缺字段旧交易 | toast、keeper watcher | R01 与 R03 已复现。已保存的明确 tracking 标记优先，当前表单只能说明当前输入。R02 记录的是同会话重挂载导致重复 RPC，与文案根因各自独立。 |
| RL-05 用真实消费者和独立金额预期 | 两位小数初值、仅改价格、手改 Size、两币合并后恰好达到 funding 阈值 | 编辑器 selector、订单构建、Funding row 和共享金额组件 | 精确金额链与 funding 边界已保护。用 `9.99199525710186596`、`5.995217413183695418`、WSOL 2/999/1000 个最小单位验证，另查无价格、零金额、同币合计及共用余额显示。真实编辑器入口的长期保护见 R05。 |
| RL-07 对照最终 diff、历史约束与 GitHub | 堆叠 base、共享 setter、签名历史和后续并发 PR | 合并树、EVM callers、最终 CI | 合并树与已测 head 一致，三个签名 GitHub 定义为 valid。EVM/TP-SL/Max 继续走字符串输入，Funding 的可选展示值由一处传入。测试工作流和真实钱包缺口见 R06。 |

## 验证及审查归属

- 已核对组合版本的 18 个文件 482 项定向测试、App / Landing 类型、ESLint、Prettier、diff 检查，以及本轮 9 项临时反例。对 R02、R04 等探针，测试通过表示成功复现该行为。临时文件已清理。
- 未做主网签名、广播、真实钱包状态恢复或全量测试。R03 只证明依赖当前模式，缺少旧记录在实际用户上的留存比例。R04 未重跑整条真实 RPC 和 API 延迟链。
- 生产唯一启用自动恢复的入口是 Solana Trade provider。测试夹具显式启用它来查恢复场景。现有共享 formatter override 只有 Funding 调用，当前无需额外引入通用数据层或改动 SDK。自动查证开关是否继续保留可随 R02 整理，无需独立问题。
- 参考了 Divhead 在 [#3424 的恢复签名与实际 UI 链路意见](https://github.com/gmx-io/gmx-interface/pull/3424#discussion_r4825094526)、[#3337 维护性复盘](pr-3337-maintainability-review.md)、[历史失败经验](review-lessons.md) 及 [#3292 对实时 quote 和用户意图的 review](https://github.com/gmx-io/gmx-interface/pull/3292#discussion_r4615490315)。未把历史 finding 重新编号。
- CODEOWNERS 指向 gmx-interface-devs。Ownership 报告以固定 base 历史、当前开放 PR 为输入，识别 Divhead、Sulliven 为 Solana 恢复路径候选，Qwinn 为共享数值组件候选。与钱包恢复相关的 [#3442](https://github.com/gmx-io/gmx-interface/pull/3442) 和改单相关的 [#3440](https://github.com/gmx-io/gmx-interface/pull/3440) 有路径交集，当前未进入 #3463 的目标树，合流时按受影响路径复核。未发送 review、请求 reviewer 或修改 PR 状态。

## 修复复审（2026-12-14）

[PR #3463](https://github.com/gmx-io/gmx-interface/pull/3463) head 为 `09e19ab680`，base 仍为 `21d7e59dd6`，五个签名提交均获 GitHub 验证。恢复修订为 `58b1754299`，编辑器回归为 `09e19ab680`。20 个相关测试文件 507 项、App / Landing 类型、ESLint、Prettier 和 diff 检查通过。按 Kenny 指令本轮仅实施 R01、R02、R03、R05。真实钱包自动恢复复测仍待确认。

## 当前 head 的深度复核（2026-12-14）

用户要求按 `gmx-pr-self-review` 对 #3463 做目标深度 review，并排除归属 #3337 的部分。当前 PR head 与前次修复复审的 `09e19ab680` 相同，故不重复执行已绑定此 SHA 的 507 项测试、类型检查、lint、format 和 diff 检查。重新核对 GitHub PR 元数据、全部 inline review threads、reviews 和普通评论，当前无人工 review；Cloudflare 两个预览部署成功，但不是常规测试 CI。远端目标分支与 PR head 的三项业务范围及五个提交均重新核实。

需求对照使用实时 TRD-72 与 Tano 相关反馈记录。#3463 增量只包含限价增仓 Size 显示精度、微额正 Funding received 显示阈值和钱包会话恢复后查证待处理签名。TRD-72 的交易构建、指令校验、真实主网四钱包验收等基础 AC 属于 #3337 整体基线，不据此重复报告为 #3463 缺陷。此增量也没有改变签名、广播、builder、Solana/RPC 配置或 EVM 交易路径。

当前 head 的增量审查结论如下。

- **R01、R02、R03、R05 复审保持已修复。** 自动查证在查询结果前不再创建“正在发送”toast；钱包 session/signature 维度抑制同会话路由重挂载重复 RPC；自动恢复只使用持久化 `trackExecution`，缺失时不猜测 keeper 类型；限价增仓 UI 测试从真实编辑器打开订单并断言两位小数及价格改单时未签名更新不携带 Size。对应固定 head 的 provider、sender 与 UI integration tests 已审阅。
- **R04 仍需收口。** 自动查证 RPC 已返回确认后，`checkPending` 仍同步等待账户刷新回调，刷新完成或超时后才返回并清除 pending checkpoint。因而按钮的 checking 状态仍可能覆盖账户 API 最长约 30 秒等待。它不造成重复签名或广播，但会延迟“查证已完成”反馈。若保持等待，应让刷新进度可辨认并验证失败/慢刷新后的资格和快照；若确认后释放查证状态，应保留 slot floor 及账户 freshness 门控。不要仅提前清 checkpoint。
- **R06 仍是目标验证缺口。** 工作流 `pull_request.branches` 只列 `master`、`release`、`release-*`，当前 PR base 是 #3337 的集成分支。GitHub 当前只展示两个 Pages 预览成功，不能据此称目标组合 CI 通过。已有固定 head 的 507 项定向检查可复用，但真实钱包自动恢复仍未验证。#3337 合入后应针对合并后的最终 head 收集标准检查并复测真实钱包恢复。
- **R07 不升级为缺陷。** Tano 原始示例提及 5.99 截断，但用户明确希望与现有 EVM 列表规则一致；当前格式化沿用该规则的两位小数舍入。无需重复提出截断偏好。亚分美元订单在编辑器输入上的可达性不属于已证实问题。

交易恢复账本沿“已保存签名 → 钱包 session → 自动查证 lease → RPC 查询 → 通知与 checkpoint → 最终按钮/keeper watcher”逐段复核。固定 head 测试覆盖钱包恢复等待、同 session 重挂载、不同钱包不误查、显式 true/false 与旧记录缺省标记。代码推理确认重复自动查询在 session/signature 范围内被抑制，手动入口仍能重试。未验证项是 RPC 查询失败后同一钱包会话不会自动再试，需用户手动触发；这符合“每 session/signature 自动查一次”的当前契约，且没有证据表明需求要求自动退避重试，因此不单列缺陷。没有进行真实钱包签名、广播或线上状态注入。

数值与消费者账本沿“限价原单精确 Size → 输入框两位展示 → selector 保留原始 bigint → 仅改价格的 update builder 省略 Size”复核。实际编辑器集成测试证明所示 100.00 USD 对应的原值在 price-only update 中被保留且不发送 size 字段，用户手动改 Size 后才输出新值。Funding 只对 `getFundingPayoutOutputs` 产生的正数输出做微额阈值格式化，USD 值和计算仍基于原始 bigint；共享 `AmountWithUsdBalance` 的可选标签默认不改变其他调用方。未发现对 EVM/TP-SL/Max 输入或共享余额显示的回归。

自审仍不等同需求全量验收。PR 保持 Draft，没有发布 GitHub review/comment、请求 reviewer、改 PR 状态、修改 Linear、签名、广播或部署。新增发现与待处理事项已合并进上方 R04、R06 原行，没有重复编号或新重复问题。

## Release 交付分支深度复审（2026-12-15）

本轮风险为 T2，恢复路径涉及共享下单资格和交易通知。只看 #3463 的 12 个文件与实际消费者，TRD-72 的合约指令和四钱包主网验收仍归 #3337。Linear 当前为 Ready to Merge；Tano 提到的 API 503、一次签名后缺反馈、个人成交列表均在该增量范围之外。

GitHub 当前 Draft，head `839bee312534e7d709f8bfe9203adb123b145239`，服务端 base `2155cc0ee81a0b14128288bd3e03ac41dd0ca8a1`。五个提交的 GitHub 签名均验证通过，旧版与新版逐提交 range-diff 等价，最终 tree 同为 `a25ddabd22ff6404ea09166cb244b197898a6fe7`。GitHub merge ref `eaa9bd8e7b5d652e568da847a6f46be6f79654de` 同 tree，全部七项 checks 成功，人工正式 review 和行内评论为零。另对远端实际 release tip `513030bf3b12a4227ba8afc00752283d9fda7323` 做只读合并预演，得 `6cc2035cc8833c02a8ea758f5bed00f5eec8da6d`，无冲突，只有 #3370 的五个共享样式文件相对已测树不同。逐个核对该变化涉及的 Size 列表和仓位入口；新预演树未单独跑浏览器或时序用例。#3440 与 #3442 仍开放，当前树未引入两者。 [PR](https://github.com/gmx-io/gmx-interface/pull/3463) · [Checks](https://github.com/gmx-io/gmx-interface/pull/3463/checks) · [TRD-72](https://linear.app/gmx-io/issue/TRD-72)

| 历史经验 | 当前路径和反例 | 最终消费者 | 结果 |
| --- | --- | --- | --- |
| RL-04、#3337 的状态归属、#3201 的当前输入意图 | 保存的准备签名属于旧页面；状态 RPC 挂起时，新 TradeBox 仍选 SOL；确认后通过通知 store 调当前注册的 Pay handler | 新表单实际文本从 SOL 变成 WSOL，通知为 `paySetToWsol` | 已证伪：session/owner 相同只能授权读取原签名，不能替代当前草稿身份。R08。 |
| RL-02、RL-05 交易事实与账户快照同步 | 普通订单确认 slot 73 后挂起/拒绝账户刷新；反向对照准备交易确认的提前返回 | 共享查证按钮、通知、待处理记录、账户读取 | R04 已证伪等待解耦，成功反馈延迟至刷新 settle。R09 已证实准备分支未刷新，生产快照与下一次操作资格的组合待验。 |
| RL-04、#3424 的可追溯 partial success | 发送器实际生成 checkpoint 后已确认 wrap、后一笔失败，再以旧记录恢复；另对自动模式做空结果、同 session 路由重挂载、切钱包晚返回、仅准备确认探针 | 签名列表、通知、pending 记录、广播入口 | 已保护已确认与失败签名的可追溯性。实际发送器 checkpoint 恢复、用户切换、只读检查均有测试。自动 provider 的准备探针使用预写 checkpoint，实机钱包刷新与新 slot 最终消费者未闭环。 |
| RL-05、#3201 的共享状态回归 | 真实编辑器打开 Solana 限价增仓，显示 100.00，改单事件仍使用精确值；主动改 Size 后使用新值；对照 EVM 字符串输入 | 输入框、selector、出站 update 参数 | 已保护。仅改单价省略 Size，手动输入走原解析。历史 R07 按 GMX 现有规则舍入。 |
| RL-01、RL-06 同一金额展示与真实值分离 | Funding DOM 受控 2 个最小单位、有/无价格、确切阈值、同币合计、零值与共享金额组件默认输出 | TradeBox、PositionSeller、PositionEditor 共用 Funding 行及标准余额组件 | 已保护。阈值只作用于正的 token label。恰好阈值沿用共享格式（WSOL 会补末尾零），USD 不用阈值重算。默认调用仍保持原格式。 |

本轮定向执行 **9 个文件、242 项**全通过，含 **6 个临时反例/对照**。其中三个通过表示复现 R04、R08、R09。现有发送器套件覆盖实际写 checkpoint 的部分成功及两条签名回读。旧配送目录无本地依赖，临时接入开发环境依赖并为 Vitest 配置 symlink 解析，SDK 依赖单独接入。首次发现测试依赖解析问题，处理后执行成功。Funding 探针首次将阈值处尾随零视为失败，按“数值相同且无不等号”修正断言后通过。临时探针和配置已清理，交付目录 clean。未执行全量、真实钱包、浏览器刷新或实链交易。

当前适合先修 R08，并明确 R04 的状态/账户同步取舍。R09 可沿同一恢复路径收口，保留部分成功的签名与现有手动体验。R01、R02、R03、R05 保持已修复状态，R06 关闭，R07 保留现有舍入规则。仅沉淀审查结果，未修改业务分支、发评论、请求 review 或更改 Draft 状态。

## 维护性与精简复审（2026-12-15）

同一 Draft head `839bee3125`，结论 **需修改**。新增 R10–R12，R02 补了新的签名替换反例。优先随 R08 收口自动恢复入口与副作用，保留唯一读路径、同 session/signature 去重、手动重试、部分成功双签名和新账户数据资格。测试包装可以独立缩减。Size 单一快照更易维护，但实际净行数基本持平，可以独立于两项功能修正。

| 经验 | 当前触发路径 | 最终消费者 | 证据与取舍 |
| --- | --- | --- | --- |
| RL-01、#3193 的重复实现意见 | 原始 Size 同时在打开快照与输入状态里保存 | Size 字段、校验及未签名修改参数 | 已证实两份状态。R10 原型保留同一快照供 builder 外部变更守卫使用，显式清空、手输和重开保留独立语义。Trigger price 有 visual multiplier、图表初值和不同订单种类，当前没有必要为两个字段引入通用金额表单。 |
| RL-04、RL-07、#3201 对当前表单身份的历史反馈 | Provider 检查会话、lease 再确认资格、旧记录晚到 | 只读恢复、手动关弹窗、当前表单 Pay、keeper watcher | 已证实自动入口携带无消费者的手动目标参数，另复现读 B 但登记 A。R12 原型精简入口，R02 要把实际所查签名与去重绑定，R08 要禁止旧记录改当前 Pay。Provider ref 与 WeakMap 不宜机械合并，前者防同挂载反复启动，后者跨重挂载。测试开关避免所有历史手动夹具意外触发自动请求，生产仅一个启用入口，可待明确挂载职责后再评估。 |
| RL-05、#3424 的真实链路及确认签名意见 | 真实 OrderEditorContainer 经 selector、builder 到提交 lease | 出站 action、钱包提示、旧记录对应链上签名 | 已证实 R11 可以只包装一次。直接 setter/batch 测试仍保护主动改金额、清空和重开，UI 用例保护真实初始化和 dispatch。移除重复包装不应把该断言降级为 mock selector。 |
| RL-01、显示/原始值分离 | Funding 有报价时走共享 AmountWithUsdBalance，无报价时只渲染代币数量 | TradeBox、PositionSeller、PositionEditor 与其他共享余额调用方 | 现有共享余额 override 只需少量代码，复用既有美元展示和布局。保持 Funding 负责阈值。底层 `toExponential: false` 对 2 个 WSOL 原子单位会显示零，无法替代当前阈值。阈值精度与字符串是同一规则，若就地精简可由 6 位生成同一阈值。继续使用 R05 的消费者覆盖，未另立问题。 |

`checkRecord` 的人工状态按钮、提交入口回退、批次内复查与自动恢复继续共用 reconciliation 和 lease。自动等待期间无 Sending toast，终态仍复用通知 store。避免为了消除一个布尔参数抽出平行 sender、扩大状态机或删掉手动兼容。R04/R09 收口时复用已存在的账户 slot 拦截机制，分别证明确认事实、账户同步和下一次操作资格。参考 [#3193 Divhead 总评](https://github.com/gmx-io/gmx-interface/pull/3193#pullrequestreview-5789044554) · [#3201 共享状态反例](https://github.com/gmx-io/gmx-interface/pull/3201#discussion_r4519631690) · [#3424 部分成功签名](https://github.com/gmx-io/gmx-interface/pull/3424#discussion_r4825094526)。

用固定 head 的临时源码副本和现有工作区依赖做了两个原型。R10+R11 为 3 文件 36 项，R12 为 3 文件 81 项，均通过。另在原 PR 的恢复代码上跑了 R02 单条反例，观察到 B 被读两次，其他 53 项按选择过滤。前次头部同版本 242 项证据继续适用。当前未提交原型，未运行浏览器、真实钱包或针对新代码的生产部署验证。已复核审查期间 PR head 和 Draft 状态保持一致。

## 最终消费者补审（2026-12-15）

本轮按 T2 审查共享数值和状态变更，对只读交易恢复按交易链路逐段检查。以当前 Linear TRD-72、Kenny 与 Tano 的三项原始反馈和 #3337 已合入源码为准。交易构建、签名和四钱包主网 AC 已归 #3337，待处理签名恢复、限价增仓初值和微额正 Funding 是 #3463 的新增审查范围。TRD-72 本次读取无评论。GitHub #3463 无人工 review 或行内意见。#3440、#3442 仍开放，当前组合未包含二者。 [TRD-72](https://linear.app/gmx-io/issue/TRD-72) · [反馈记录](issues/FESOL-56.md#tano-的刷新后交易状态恢复反馈2026-12-14) · [#3337](https://github.com/gmx-io/gmx-interface/pull/3337)

| 经验或规范 | 当前触发路径 | 最终消费者或外部效果 | 证据与结论 |
| --- | --- | --- | --- |
| RL-02、RL-05 用最新的可验证事实结算 | 首读缺失，finalized 后复查同签名得到确认 | pending 按钮、原签名 toast、账户刷新及后续 keeper 跟踪入口 | 已证伪，R13。现有保护会保留 checkpoint，且不会再次签名或发送。RPC 已知确认后仍要求人工查证。 |
| RL-04、Divhead #3424 的原签名追溯 | 初查与 finalized 复查均为空，证明过期并清 checkpoint | 已过期结果及浏览器链接 | 已证伪，R14。普通过期没有链接，已有的准备与链上失败双签名覆盖仍成立。 |
| RL-04、#3201 的当前交互状态 | 自动恢复晚到，当前已有独立通知或新草稿 | 全局 toast、TradeBox Pay | R15 证实调用全局 dismiss，R08 的 SOL→WSOL 副作用沿用原证据。恢复失败和成功均需保持交互归属。 |
| RL-02、#3193 的最终组合与账户事实 | 已确认后账户刷新挂起、已确认 prepare 提前返回、钱包切换 | slot floor、账户可用性、checking 按钮、签名与广播边界 | R04、R09 沿用原反例。旧钱包迟到保护与 manual retry 通过相关定向测试。真实余额或订单快照、账号切换及实机恢复未闭合。 |
| RL-01、RL-05 精确值与显示分离 | 限价增仓真实打开后改价、Funding 有价与无价、EVM 对照 | OrderEditor 出站 update、费率预览及共享余额 | Size 回归继续通过。Funding 的阈值和 USD 精确金额沿用同树 DOM 证据。新增源码核对表明 TradeBox 和 PositionSeller 的 SDK payout 与 PositionEditor 的直接 payout 均以 GMSOL 为条件，EVM 不进入阈值显示。 |

三个临时反例和原有编辑器及 sender 用例共四个文件 81 项在固定 head 通过。反例通过表示复现现象。使用有相同 yarn.lock 的现有依赖，Vitest 临时允许解析该路径，探针和临时配置已清理。并行核对了 GitHub 预演树 `a25ddabd22ff6404ea09166cb244b197898a6fe7`、五个提交有效 GPG 签名及通过的标准 CI。最新 release tip `513030bf3b12a4227ba8afc00752283d9fda7323` 的本地合并树为 `6cc2035cc8833c02a8ea758f5bed00f5eec8da6d`，无冲突，较 GitHub 预演只带入 #3370 的五个显示文件。在合并树的隔离副本重跑相同四个文件，81 项全部通过，三个新发现均在合并树复现。隔离副本已清理。没有启动全量测试、真实钱包或发送交易。 [CI 与预览](https://github.com/gmx-io/gmx-interface/pull/3463/checks)

## 实现品味与回归可辨识性复核（2026-12-15）

对照 TRD-72、原始三项 QA 反馈及 #3463 的最终差异。GitHub head 为 `839bee3125`，base `2155cc0ee8` 与 #3337 已合入的提交一致。审查范围为后续五个提交的 12 个文件。当前 Draft、七项 CI 检查通过，人工 review 与行内意见为零。此前问题表 R01–R15 均已核对。只新增 R16，状态归属、调用接口、数值来源与通知初始化分别补在 R02、R12、R10、R15。结论仍需修改。 [#3463](https://github.com/gmx-io/gmx-interface/pull/3463) · [#3337](https://github.com/gmx-io/gmx-interface/pull/3337) · [TRD-72](https://linear.app/gmx-io/issue/TRD-72)

| 经验或规范 | 当前路径 | 最终消费者 | 证据与取舍 |
| --- | --- | --- | --- |
| RL-04、#3193 的持久状态与在途回调归属、现行状态封装规范 | Provider 前置读 pending，sender 登记 WeakMap，reconciliation 重新选记录 | 实际请求签名、手动重试、同会话路由恢复 | R02 已有 A/B 替换反例。把资格和登记放在同一次实际读与查证的边界可去掉前置读。通知 observer 保持容错职责。 |
| RL-04、#3424 的部分成功双签名追溯 | 自动查证拼出手动表单参数，用 Submitted 初始化既有通知后才传终态 | 当前 Pay 草稿、其他通知、原签名链接、keeper | R08、R12、R14、R15 已证明影响或结构负担。保留现有 reconciliation、终态分类与 watcher，自动入口删除当前表单参数，自动通知沿用终态计算并按自己的标识展示。暂未验证该组合设计的实现。 |
| RL-01、RL-06、#3201 的共享输入保护 | 限价初值、精确 selector、组件二次 parse，Funding 的正数阈值与 USD 展示 | 费用/杠杆、实际改单、Close 的 USD/Max、共享金额行 | Size 采用 R10 单快照，保护手填、清空、重开、EVM/TP-SL 和 Max。Funding 保留本地阈值和已有金额组件的窄展示入口。把规则下沉到 SDK 或复制 USD 标记都会增加维护面。有价、无价、阈值等于边界与同币合计沿用同树的 DOM 证据。 |
| RL-05、#3201 的 guard 反证、#3193 的时序消费者 | 测试先卸载恢复中的实例，再挂载就绪实例 | pendingSubmission.isChecking、一次状态读取、最终 checkpoint | 当前 head 的原用例与同挂载探针均通过。移除 effect 的 isWalletReady 依赖后，原用例仍通过，新探针断言失败。R16 建议替换同目的用例，R02 保持单独的重挂载覆盖。 |

本轮在由固定 head 解包的隔离副本中使用同 yarn.lock 的现有依赖。配置接入后，原始源码定向 2/2 通过，变异源码原用例 1 通过、同挂载探针 1 按预期失败，每次过滤 52 项。证据限于受控钱包 context 和 RPC，实机刷新及现有账户快照仍沿用待验收记录。既有 R10–R12 原型结果保持原版证据。业务源码、PR 和 Linear 均未写入。

## R01–R16 逐项实施判断

2026-12-15。以审查 head `839bee3125` 和原始三项 QA 反馈为基准。行数按局部生产或测试修改量估算，重叠项共用改动。对已证实问题，分别判断修复带来的用户收益、涉及的共享行为和可接受的暂缓成本。

| ID | 真实性与影响 | 决定与最小方案 | 成本、风险收益和搁置代价 |
| --- | --- | --- | --- |
| R01 | 历史反例真实。当前自动等待阶段已无 Sending toast。 | 维持。保留自动与手动通知开始时点。 | 0 行，重做无新增收益。回归会误导用户认为再次发送。 |
| R02 | 真实。记录在 acquire 期间由 A 换成 B 时会重复查 B，并再次触发等待或通知。 | 修复。先快筛已处理记录，实际选定签名后再登记去重。保留手动重试和既有会话 WeakMap。 | 约 15–25 行，复用现有 lease 和 read。延后只影响跨标签替换边界，线上频率未知。 |
| R03 | 历史反例真实。当前自动策略已经只看持久化标记。 | 维持。自动入口不再接受旧表单模式，手动继续兼容。 | R12 共用，几行。保留两种入口的语义，避免误启 keeper 跟踪。 |
| R04 | 真实。确认后按钮受刷新等待约束，API 慢时体验不清晰。 | 暂缓状态拆分。保留同步顺序与 lease，后续若做须分别证明签名终态反馈和账户同步期间的下单资格。 | 至少约 30–60 行跨状态、文案和测试，先放开可能消费旧账户。搁置代价为等待期间仍显示 Checking。 |
| R05 | Size 入口已有真实覆盖，微额 Funding 缺长期 DOM 回归。 | 补一条 Funding 组件测试。保留真实编辑器和价格-only 的验证。 | 约 30 行测试，无生产变化。延期会失去直接检测科学计数法回归的证据。 |
| R06 | 堆叠 CI 缺口已由 release 交付解决。 | 维持现有目标与标准 CI。新 head 独立验证。 | 0 行。实机恢复继续是单独证据。 |
| R07 | 舍入差异真实，现行为已按用户要求与列表对齐。 | 保持两位舍入与原提交精度。 | 0 行。改变截断会分叉显示口径，因此不做。 |
| R08 | 真实。后台恢复旧 wrap 可能改动当前 Pay。 | 修复。自动结果仅展示准备状态和签名，手动仍保留既有 wrapped Pay 行为。 | 通知路径约 5–10 行，和 R15 共用自动标记。拖延可能改变用户当前币种选择。 |
| R09 | 同步调用缺失已证实，真实过期余额持续时间未知。 | 修复。确认 prepare 进入已有账户刷新，再清原 checkpoint，仍按仅准备完成分类。 | 在同一函数调整分支顺序，体量接近不变。准备恢复可能等待刷新，换取下一次交易前同步。RPC 或 API 失败仍按原保护和错误语义。 |
| R10 | 两份精确初值真实，当前未证实用户看到了不一致。 | 优化。显示与 selector 复用订单及会话已绑定的草稿快照。手输、清空、重开各有验证。 | 生产体量近似持平，减少状态来源。延后会保留两份清理与初始化规则。 |
| R11 | 测试多层包装真实，间接影响回归可信性。 | 优化。共享 fixture 同一入口采集请求与拦截离线提交。 | 测试约净减十余行。保留实际弹窗与出站 action，旧 story 沿用原委托。 |
| R12 | 自动入口无手动表单参数消费者。 | 优化。自动只传共享查证依赖，手动保留 target 和 legacy tracking。 | 与 R02 共用改动，删掉 Provider 的读与组装。延期会让后续恢复改动继续背负当前表单参数。 |
| R13 | 真实，直接令用户在已确认后仍须手动查。 | 修复。过期复查返回 status 和是否确定过期，恢复消费最新结果，既有广播轮询仍用 boolean 包装。 | 约 15–25 行，使用同一 RPC 和 finalized/context 保护。搁置会重复 Tano 的核心困扰。 |
| R14 | 真实，已清过期记录后通知找不到原签名。 | 修复。现有终态分类从 expired cause 取签名，保留准备签名、去重及失败标签。 | 约 4–8 行加更新既有断言，风险低。延后用户可能失去唯一可见的排查链接。 |
| R15 | 全局 dismiss 调用已复现，真实浏览器动画未测。 | 修复。后台恢复用现有 toast 标识进入容器队列，手动继续沿用原替换策略。 | 约 5–10 行，与 R08 共用标记。恢复通知可能稍后展示，现有通知得到保留。 |
| R16 | 真实测试缺口，当前产品在同挂载转换通过。 | 修正既有测试。同一 Provider 从恢复中转为 ready，保留单次 RPC、终态和无发送断言。 | 约 10–20 行有效测试，其他同会话重挂载用例仍保护不同场景。延期会错过依赖遗漏。 |

### 实施与验证

- 原需求线提交：`5d19b2a996`（交易恢复）、`f7fae3b97f`（编辑器与 Funding 回归）、`fc485276bf`（旧交易 Hook 过期签名回归）。[交付 PR #3463](https://github.com/gmx-io/gmx-interface/pull/3463) 对应提交为 `95f4d2b90b`、`97f6882c9a` 和 `45d4287700`，逐提交等价且均通过签名核验。
- 相对审查版本，生产代码 +106 / −73 行，测试与 fixture +172 / −62 行。R02/R12 共用同一恢复入口，R08/R15 共用通知路径，R10/R11 复用原编辑快照和离线 fixture。补充同次签名替换、过期复查、准备确认、通知保留和微额 Funding 的回归证据。
- 原需求线 10 个定向测试文件共 265 项通过，另通过旧交易 Hook 的 28 项回归。App TypeScript、变更文件 ESLint、Prettier 和 diff 空白检查通过。交付最终 head `45d4287700` 的 12 个定向测试文件共 301 项通过。相对当时 release `513030bf3b` 的合并预检通过，合并结果与交付分支之差为 #3370 的五个上游文件。
- R04 的已知代价是慢刷新期间继续显示 Checking。真实钱包恢复、真实账户刷新时延与浏览器通知队列仍待实测。
