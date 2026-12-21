# FESOL-56 — 交易构建、校验与发送的前置梳理

## #3463 维护状态复核（2026-12-21）

只读核对 [#3463](https://github.com/gmx-io/gmx-interface/pull/3463) head `f289dffa8d`：Open、非 Draft、无合并冲突，七项检查全部成功；当前 REVIEW_REQUIRED/BLOCKED，旧批准已失效，无新增人工 review 或行内线程。钱包恢复及测试去重的回复已在 PR，不将旧批准或旧 QA 钱包样本扩大为当前组合的新验收。本轮未改业务、PR 或运行测试。

## #3463 同步 release 与改单冲突（2026-12-18）

将远端 release `03f8cd0d41`（[#3440 / TRD-306](https://github.com/gmx-io/gmx-interface/pull/3440) 合入点）合入 [#3463](https://github.com/gmx-io/gmx-interface/pull/3463) 的 `6b67a235a3`，签名合并提交为 `f289dffa8d`。保留原有十个提交。OrderEditor 沿用 release 的减仓 Close 数量派生，只在 Solana 限价增仓保留打开时的精确数量。改单测试保留双方用例，共享 fixture 同时支持仓位延迟加载和离线限价增仓。

在最终交付目录上 8 个定向 Vitest 文件 164 项通过，冲突文件的 ESLint、Prettier 和相对 release 的 diff 检查通过。GitHub 确认签名有效且无合并冲突，更新使 Divhead 对旧 head 的审批被撤销。合并版本的 CI 见 [#3463 检查](https://github.com/gmx-io/gmx-interface/pull/3463/checks)，真实钱包复测证据仍对应下文的 #3469 QA 预览。

## #3463 DOGE/USD 真实钱包刷新复测（2026-12-15）

Kenny 在 [#3469 的固定 QA 预览 `20b2949`](https://5d26ae2e.gmx-interface.pages.dev/trade) 用真实 Solana 钱包复测 DOGE/USD。刷新后截图显示 `Previous order request`，`Order request sent` 和 `Order filled` 均为绿勾。Kenny 核对后确认提示链接对应同一笔提交。这确认了刷新后找回原交易并显示成交。刷新前是否仍在等待结果、刷新后是否再次出现钱包签名请求，两项未单独确认。对应 [Divhead 的复测反馈](https://github.com/gmx-io/gmx-interface/pull/3463#pullrequestreview-6347676934)。

## #3463 订单编辑器测试去重（2026-12-15）

按 [Divhead 的非阻塞反馈](https://github.com/gmx-io/gmx-interface/pull/3463#pullrequestreview-6347890248) 精简 hook 测试。界面回归覆盖精确数量的舍入显示及仅改价时省略数量更新。Hook 保留清空输入、关闭重开恢复原始精确数量、显式改为 99.50 并仅提交数量变更。Hook 单独运行时显式填入与订单相同的触发价，模拟表单初始化。原开发分支提交 `2c3c8c8078` 的两个定向文件共 25 项通过，签名交付提交为 `29956d03db`。组合构建上的真实钱包恢复属于独立验收。

## #3463 实现品味与回归覆盖复核（2026-12-15）

按 Kenny 要求审查 `839bee3125` 相对 #3337 合入点的三项后续改动。结论需修改。自动恢复优先收敛到真实签名读取与既有 lease，表单归属参数留在手动入口，通知复用既有终态分类与 watcher。Size 精确值沿用打开快照。问题表沿用 R02、R10、R12、R15，新增 R16。移除钱包就绪依赖的反证令同挂载探针失败，原重挂载用例仍通过，未发现当前代码在受控转换上失败。见[问题记录表与验证](../pr-3463-review-findings.md#实现品味与回归可辨识性复核2026-12-15)。

## Draft PR #3463 基于 release 重建（2026-12-14）

按 Kenny 确认，以 #3337 已合入后的最新 release `2155cc0ee81a0b14128288bd3e03ac41dd0ca8a1` 重建同一 Draft PR #3463。将原 5 个修复提交分别 cherry-pick 到新分支，保留提交粒度、顺序及消息，通过 `--force-with-lease` 更新远端 `codex/solana-limit-order-size-display`。新 head 为 `839bee312534e7d709f8bfe9203adb123b145239`，5 个提交均经 GitHub 验签。新旧 PR 内容 tree 完全相同，SHA `a25ddabd22ff6404ea09166cb244b197898a6fe7`。PR 仍 OPEN / DRAFT，base 为 `release`。

重建分支 worktree 为 `/Users/kenny/.codex/worktrees/solana-followup-release-rebuild/gmx-interface`，当前 clean。新 head 的 Audit、主测试流水线、Playwright Component Tests、SDK standalone build、回归类型与单元测试及两个 Cloudflare 部署检查均通过。本地未在重建 checkout 重跑测试，因为没有 `node_modules`。可复用相同 tree 上此前的 507 项定向测试及 App / Landing 类型、ESLint、Prettier、diff 检查通过结果。真实钱包自动恢复验收仍待复测。

## #3337 合并签名阻塞（2026-12-14）

[PR #3337](https://github.com/gmx-io/gmx-interface/pull/3337) 当前 head 为 `21d7e59dd6`，目标为 `release`。GitHub 显示已批准、无内容冲突、已返回的 7 项检查均通过，合并仍为 BLOCKED，截图提示提交必须有已验证签名。分页读取 GitHub 提交验证结果，154 条中 151 条为 `valid`，其余三条为 `unsigned`。

三条是 Divhead 为重触发 Pages 预览添加的空提交，tree 均与首条的父提交 `b8f11f9e13` 一致。依次为 [4ebaeec285](https://github.com/gmx-io/gmx-interface/commit/4ebaeec285d4995532ab3e7dbcf01c0b5248bccf)、[5bab0a9bac](https://github.com/gmx-io/gmx-interface/commit/5bab0a9baca7cf7f6b4562e4ed1c7863bff8bc94)、[8b924c795d](https://github.com/gmx-io/gmx-interface/commit/8b924c795dd78b2295b649fd40ab12079f54a285)，经 [#3424](https://github.com/gmx-io/gmx-interface/pull/3424) 的 merge commit `ad49faba4a` 进入 #3337。当前 API 访问未返回签名保护规则明细。

若获授权处理，先备份旧 head，再保留提交拆分、顺序、信息及合并关系，补签并核对逐提交 tree、最终 tree 及 GitHub 验签。现有 [Draft #3463](https://github.com/gmx-io/gmx-interface/pull/3463) 以该源分支为 base，更新历史前需考虑它的祖先和 diff。此轮只核查，业务分支未改动。

同日 Kenny 授权只更新 #3337。保留原 head `21d7e59dd6` 的本地备份，从历史移除三条空提交，用新父提交重建并签名，核对每条 tree、作者、提交信息与合并关系。以旧 head 为 lease 强推到 `bac6cb8af5`。新旧最终 tree 均为 `46c726701c0369c71f4885aeaf278116b8ab6032`。GitHub 回读 151 个提交全部 Verified，合并从 BLOCKED 变为 UNSTABLE，仍为 APPROVED，CI 重新运行。

#3463 的远端 head 仍为 `09e19ab680`。GitHub 已切换到新 base，显示 149 个变更文件，原增量为 12 个。已在本地准备 `508d558834`，其最终 tree 和相对新 #3337 的增量均与原版一致，更新该远端分支仍待授权。

2026-12-14 按 Kenny 指令创建 [Draft PR #3463](https://github.com/gmx-io/gmx-interface/pull/3463)，目标为 #3337 源分支 `solana-trading-integration-trd-72`（`21d7e59dd6`）。差异仅包含 Size、微额 Funding received、刷新后交易状态自动查证三项签名修复，head 为 `b1f3931fe7`。合并前组合定向检查共 18 文件 482 项通过，App / Landing 类型及 diff 文件 lint、Prettier 通过，自动查证的真实钱包复测待确认。

同日完成 [#3463 增量自检与问题表](../pr-3463-review-findings.md)。结论需修改。自动恢复会显示发送中的 toast，同一钱包会话重挂载可重复查证，缺标记的旧记录使用当前表单模式推断，确认后还会等待账户刷新。另记录两个验证缺口和一个舍入需求边界。后续复审沿用表内编号。 修订已推送到 #3463 的 `09e19ab680`，R01、R02、R03、R05 复审通过，组合定向检查 507 项通过。

同日按 `gmx-pr-self-review` 对当前 head `09e19ab68084c3879635cd82085428d5c5ec3c0e` 做目标深度复审，仅审 #3463 相对 #3337 的增量。复用该 head 已完成的 507 项定向测试、类型、lint、format 与 diff 结果，不重复运行。R01、R02、R03、R05 复审保持通过；R04 确认查证后仍同步等待账户刷新，R06 为 stacked base 未触发常规测试 CI 的验证缺口，继续沿用原编号。R07 依用户确认的现行两位显示规则保留为非缺陷边界。GitHub 当前无人工 review/inline comment。两个 Cloudflare 预览成功不代表常规 CI 或真实钱包恢复验收。PR 保持 Draft，未发外部 review/comment；完整证据与需求边界见[问题记录表](../pr-3463-review-findings.md)。

2026-12-14 后续调查确认 Tano 的第 1 条个人 Trades 历史反馈已有对应需求 [TRD-89](TRD-89.md)，该记录补齐前端关闭查询的原因、现有 SQD 证据与 INF-155 边界。

## Tano 的签名后无交易反馈调查（2026-12-14）

Kenny 确认第 2 条暂不修复。原反馈仅出现一次，后续未复现，且难以取得当事人的日志与现场。钱包会话中断是经测试验证的可能路径，Tano 原单的根因仍未确认。诊断埋点与补发提示均停留在方案讨论。已核对独立分支及工作区，本条没有已落地的业务改动或残留的临时测试。

按 Tano 聊天记录，仅一次报告签名后未见发送及 toast，后续未复现。核对 [#3337](https://github.com/gmx-io/gmx-interface/pull/3337) `21d7e59dd6`。签名为本地钱包操作，返回后还有签名字节、blockhash 和发送前交易开关、钱包会话检查。一般失败在同一会话会更新已有 toast。签名期间 owner 暂时丢失或切换网络会重建会话，同一地址重新出现也不会使旧会话恢复。会话失效时发送前保护拒绝广播，通知 store 会撤下旧 toast，晚到 Error 仅记诊断。这条机制能解释两个现象，当时没有钱包事件或交易证据可把 Tano 的原单归到该路径。普通同地址钱包列表刷新不会重建会话。

相关 8 项定向检查通过：实际发送器用有效签名验证钱包变化后零广播，以及拒签、过期和签名异常等对照。保留真实通知 store / ToastContainer 的临时探针验证，同一会话渲染失败，断开并重新发布相同地址后旧失败只报 `solana.order`，页面无 toast。已清除临时探针，无业务改动。后续如取得钱包地址、时间、订单类型或请求证据，可按 `Sending`/ `Sent` 与错误事件区分钱包返回、RPC 已接收或结果不明；若是已接收但没展示，再查 `solana.orderCallback` 和通知渲染。Tano 同时报告的 Solana API 503 时间未对齐，发送前交易开关实际读取 Arbitrum keeper，不能将两条观察合并归因。

## Tano 的刷新后交易状态恢复反馈（2026-12-14）

核对 [#3337](https://github.com/gmx-io/gmx-interface/pull/3337) head `21d7e59dd6` 和独立开发线。发送前按 owner 记录签名，原页面拿到交易确认后清除。如果刷新打断这一步，provider 挂载只读存储并显示 Check transaction status，RPC 签名查证由用户点按触发，账户轮询和 keeper 成交不会清除该记录。历史入口是 `9e396a6984` 的未知提交保护和 `0014f76d99` 的手动恢复，统一 sender 在 `58669046a4` 延续了此行为。状态按钮查的是原提交签名，成交另外由 keeper 回执跟踪。

用真实 sender provider、TradeBox 按钮逻辑与本地 checkpoint 模拟页面重载，仅 mock 外部服务，将 RPC 预设为原签名已确认。挂载后零状态查询、按钮仍显示；点击后一次 RPC 查证、清除记录、按钮解除，零签名和零广播。临时探针 1 项通过后清理。当前手动恢复属于防重复提交设计，恢复后缺少自动查证属于前端体验缺口。Tano 原交易没有签名和时间顺序证据，本轮未做主网重现或业务修改。

在独立分支 `codex/solana-limit-order-size-display` 签名提交 `b1f3931fe7`。Solana 交易页对恢复连接的钱包自动执行一次现有只读交易查证，已确认时清除原记录并沿用账户刷新与成交跟踪，RPC 失败或仅有 processed 时留给手动查证。原有提交或状态查证正在进行时由该操作收尾，钱包切换维持原会话保护。15 个相关文件 454 项通过，覆盖自动恢复、无终态、RPC 失败、换钱包和零签名/广播。App / Landing 类型检查及改动文件 ESLint、Prettier 通过，[本地交易页](http://localhost:3037/trade) 已加载改动，待真单手工复测。

## Tano 的微额 Funding received 显示（2026-12-14）

Kenny 在本地 SOL/USD 多仓的全平预览确认原格式为 `2.00e-9 WSOL (< $0.01)`。在独立分支 `codex/solana-limit-order-size-display` 签名提交 `4a037759ab`，限定 Funding received 行对小于 `0.000001` 的正数代币数量显示阈值，保留原始代币金额与美元估值。现有资金费分配测试和临时组件探针共 3 项通过，覆盖 2 个 WSOL 最小单位、无报价、阈值边界、零金额和其他余额展示；App / Landing 类型检查及改动文件 ESLint、Prettier 通过。

Kenny 确认平仓预览中的 `< 0.000001 WSOL (< $0.01)` 验收通过。临时数据 mock 已移除，[本地交易页](http://localhost:3037/trade) 返回 HTTP 200，Vite 提供的仓位模块已恢复读取真实仓位，独立开发分支工作区干净。

## Tano 的改单 Size 精度反馈（2026-12-14）

Kenny 在 #3337 `21d7e59dd6` 本地交易页复现。BTC Long 限价开仓单在订单列表显示 `+$9.99`，编辑弹窗刚打开时显示 `9.99199525710186596 USD`。对照 [release 的 EVM 编辑器](https://github.com/gmx-io/gmx-interface/blob/a17fe0ec8fe9956e1bb46832d7fe99c63ceab0c4/src/components/OrderEditor/OrderEditor.tsx#L931) 和 [#3337 的编辑器](https://github.com/gmx-io/gmx-interface/blob/21d7e59dd6b5f3cd65d6b8fb0708333090412965/src/components/OrderEditor/OrderEditor.tsx#L889)，两边都调用未指定展示位数的 `formatAmountFree` 回填金额，列表通过 `UsdValue` 默认按两位小数展示。EVM 实单页面未复测。

已具备前端修复条件。可对 Solana 限价开仓单的初始展示复用列表的美元精度规则，用户编辑 Size 后再解析输入。当前 selector 直接解析输入并将结果传入改单批次，仅格式化输入会让只改限价也改动 Size。已有 Solana [触发价输入](https://github.com/gmx-io/gmx-interface/blob/21d7e59dd6b5f3cd65d6b8fb0708333090412965/src/domain/synthetics/orders/triggerPriceInput.ts#L25) 提供保留未编辑精确值的参考。验收需覆盖初始显示与列表一致、未编辑不产生改 Size、主动编辑按输入更新。此轮为可实施性核验。

随后在独立开发分支 `codex/solana-limit-order-size-display` 本地实现并签名提交 `0ee042e1a9`，以 #3337 当前 head 为依赖。Solana 限价开仓的 Size 回填使用两位美元小数，原始金额保存在订单编辑会话内供计算与提交，用户输入金额时清除保存值。两个定向测试文件 27 项通过，覆盖只改限价时更新指令省略 Size、主动改金额、重开清理旧草稿及 EVM 限价换币回归。SDK 重建后 App 和 Landing 类型检查通过，改动文件 ESLint、Prettier 与 diff 检查通过。Vite 仍运行在 [本地交易页](http://localhost:3037/trade)，原订单弹窗可供手工复测。

## TRD-72 / #3337 合并安排与上线反馈（2026-12-14）

[TRD-72](https://linear.app/gmx-io/issue/TRD-72/build-check-and-send-solana-order-transactions-with-the-gmsol-sdk) 为 Ready to Merge。[PR #3337](https://github.com/gmx-io/gmx-interface/pull/3337) 的 head 为 `21d7e59dd6`，Divhead 已批准，7 项检查通过，GitHub 仍显示 Open / Blocked，未实际合入 release。用户提供的聊天截图中，Divhead 表示会合入这条大 PR，之后的修复另开 PR，Kenny 同意。

Tano 报告 Solana 核心交易和资金操作手测通过，确认 Rainer 第 1、2、6、8 项已修复，并验证 EVM Classic、Express、One-Click 在开关两态均可用。Tano 标为上线前紧急的是 8 笔成交后 Trades 页签仍显示 “No trades yet”。当前 head 的 [交易历史 hook](https://github.com/gmx-io/gmx-interface/blob/21d7e59dd6b5f3cd65d6b8fb0708333090412965/src/domain/synthetics/tradeHistory/useTradeHistory.ts#L132-L150) 使用 Subsquid 客户端作为查询条件，[Solana 模式下客户端直接返回空](https://github.com/gmx-io/gmx-interface/blob/21d7e59dd6b5f3cd65d6b8fb0708333090412965/src/lib/indexers/clients.ts#L46-L50)，前端仍需接入数据源。[INF-155](https://linear.app/gmx-io/issue/INF-155/index-gmtrade-tradeevent-on-envio) 是 Ethan CC 负责的 Envio `TradeEvent` 索引与 GraphQL 查询工作，状态 In Review，[对应 PR](https://github.com/gmx-io/gmx-envio/pull/40) 尚未合并。最终数据源及前端跟进任务归属待确认。

其他待跟进反馈是一次签名后未见发送或通知且未能复现、发送中刷新后订单已成交但仍显示 “Check transaction status”、`solana.gmxapi.io` 间歇返回 503 并短时影响交易，以及编辑订单金额和微额 funding 的显示精度差异。以上为 Tano 的测试观察。

2026-12-10 以 Divhead 的 `5ef58eead9` 为基线对 #3337 的 `711ee29b3e` 完成[维护性增量审查](../pr-3337-maintainability-review.md)，记录了组合 CI、批量签名与错误归因、Max 和通知接口精简的证据及次序。

## #3337 与 release 的 Paxos 冲突方案（2026-12-10）

已在 #3337 交付分支合入 release `aec4960c1d`，按下述方案解决冲突并推送 GPG 签名提交 [`e57b1eded4`](https://github.com/gmx-io/gmx-interface/commit/e57b1eded4)。GitHub 确认 `MERGEABLE`。合并后的定向测试共 14 文件 189 项通过，包含 Paxos、TradeBox 和图表市场筛选。App 和 Landing 类型、SDK 构建、10 套语言目录编译及冲突文件 ESLint、Prettier 通过。CI 已触发，浏览器与真实钱包复测仍待完成。

用 #3337 `f88c6a776c` 与远端 release `aec4960c1d` 模拟合并。`useTradeboxPaxosRoute.tsx` 只有 `useTransitApprovalProposal` 的 `isEnabled` 一处冲突。方案为 `enabled && isSmartWallet && step === "idle" && activePaxosRoute !== undefined`，同时保留 [#3337 的网络能力开关](https://github.com/gmx-io/gmx-interface/commit/58669046a4)和 [LP-59 的路由条件](https://github.com/gmx-io/gmx-interface/commit/f6eae97894)。真实调用方使用 `networkFeatures.swap`，Solana 为 `false`，EVM 为 `true`。合并结果保留 [#3426](https://github.com/gmx-io/gmx-interface/pull/3426) 的 price 轮询、提交时请求 quote、`stationAddress` 与提案键一致、以及 token 数据重载时保留路线。已在内存中应用拟议表达式并对比 release 的完整 hook，剩余差异均为网络隔离；检查 16 种条件组合。具备实施条件。业务分支尚未合并，待实际合并结果验证 TradeBox 类型及 Solana、EVM Instant、Paxos 智能钱包待审批与路线恢复。

## #3337 QA 收尾状态（2026-12-10）

核对 [PR #3337](https://github.com/gmx-io/gmx-interface/pull/3337) 的评论与最新 head `f88c6a776c`。[固定版预览](https://fe156e53.gmx-interface.pages.dev/trade)已部署。问题 1、2、6、7、8 的代码修复均在该 head。问题 1 有 Kenny 手测确认单笔通知能进入成交终态，原 QA 场景和自动消失仍待确认。问题 2 的[批量签名修复](https://github.com/gmx-io/gmx-interface/commit/de516f1e92)及问题 6 的[过期结束修复](https://github.com/gmx-io/gmx-interface/commit/b18513b97b)需用真实钱包分别复测。问题 7 待复测 WBTC-USDC 平仓分币选项，问题 8 待复测真实市价成交的通知样式。PR 评论中尚无 Rainer 对新版的复测结论，GitHub 显示与 release 冲突。

问题 3 的 `Market` 是[共用订单标签](https://github.com/gmx-io/gmx-interface/pull/3337#issuecomment-7521489867)。问题 4 的[换池选择不同保证金币种](https://github.com/gmx-io/gmx-interface/pull/3337#issuecomment-7553794249)与固定 WBTC 保证金后用 SOL 或 USDC 支付是两个场景，后者仍需交易流程接入 Solana Swap，PR 评论中有[后续跟进建议](https://github.com/gmx-io/gmx-interface/pull/3337#issuecomment-7521395236)。问题 5 的短录屏显示关闭 TP/SL 表单后回到订单列表，沿用[共用弹窗交互](https://github.com/gmx-io/gmx-interface/pull/3337#issuecomment-7521179305)。这些说明已回复在 PR，未看到 QA 明确确认关闭。

## QA 问题 7 的平仓分开收款开关（2026-12-10）

按 Kenny 决定，已在 [#3337](https://github.com/gmx-io/gmx-interface/pull/3337) 用签名提交 [`711ee29b3e`](https://github.com/gmx-io/gmx-interface/commit/711ee29b3ecf0a912e5d6fdac37d46e9483318aa) 完整撤回 `f88c6a776c`。已核对两个文件与该提交前的版本逐字一致。前端 88 项、SDK 23 项定向测试及 App、Landing 类型检查通过。已在 [GitHub 回复](https://github.com/gmx-io/gmx-interface/pull/3337#issuecomment-7589914649) 说明 EVM 既有行为和对齐原因。问题 8 的本地验收提交留在本地。

EVM parity 复核：release `aec4960c1d` 沿用 [FEDEV-3460 / #2500](https://github.com/gmx-io/gmx-interface/pull/2500) 的开关规则，仅要求分开收款预览有两种非零币种。EVM SDK 市价全平定向用例验证，BTC 盈利币池超过上限时，默认换币回退与明确 NoSwap 的两种币及各自数量完全一致，原开关显示条件仍为 true。原 PR 记录支持选择 NoSwap，未找到明确要求在两种报价相同时继续显示开关的设计说明。第 7 条可按 EVM 既有行为解释；Solana 专属报价比较属于 UI 改进。严格迁移对齐目标下优先沿用 EVM 规则；若决定隐藏，适合作为跨链共用的产品决策。原 QA 单的具体当时报价原因仍未知。定向用例已移除，业务提交未改。

Kenny 的实际页面截图已覆盖市价全平的两条 UI 验收路径。亏损时（PnL -$0.03）仅预览 9.95 USDC，开关隐藏。浮盈时同一笔 19.98 USD BTC 多仓的开关可见，关闭预览 10.08 USDC，打开预览 0.000001700 WBTC 与 9.98 USDC。两张浮盈截图的 PnL 分别为 +$0.13 和 +$0.08，市场报价期间有变化，证据用于核对收款币种和开关交互。验收范围为弹窗报价。

[QA 截图](https://github.com/gmx-io/gmx-interface/pull/3337#issuecomment-7553841178)是 Solana WBTC-USDC 池、USDC 保证金的 BTC 多仓全平，指向 `Receive WBTC and USDC separately`。共用平仓在 [FEDEV-3460](https://github.com/gmx-io/gmx-interface/commit/f0c22e7e8f) 引入该开关，随后按 [NoSwap 报价能否给出两个非零币种](https://github.com/gmx-io/gmx-interface/commit/4d8158282c)决定显示。Solana 接入共用平仓后沿用该判断，并经 [共享发送器](https://github.com/gmx-io/gmx-interface/commit/58669046a4) 传递真实的减仓换币类型。

当前 #3337 的 `PositionSeller` 只检查开启 `NoSwap` 的报价能否分币，关闭时不比较默认报价是否同样分币，且 `Receive` 关闭态按选定单币渲染。默认 USDC 对应 `PnlTokenToCollateralToken`，开启对应 `NoSwap`，均进入指令的 `decrease_position_swap_type`。若内部收益换币失败，协议可保留原收益币并继续结算，共用报价也按分币输出。临时 SDK 定向检查覆盖 BTC 多仓全平、BTC 池余额超过上限的样例，两个模式的类型不同、两个非零输出逐项相同。已定位 UI 将两种报价等价时也展示开关的问题。原 QA 只有关闭态截图，P&L 小于一美分，无交易签名或当时池快照，具体触发原因仍待原单回放。业务代码维持本次只读调查现场。

历史回执补证。截图的钱包缩写和 WBTC-USDC 市场匹配到同一账户的两个 $5.99 多仓生命周期。[发帖前 22:06 的全平](https://solscan.io/tx/5ukb69HHV1KtDVUYSzUvWgFx1jhZoFPbEWkp1yPXmjbcCZbEHSVbnncs92x7tqUCH8jBJAuuiCJYNfoS38Mt36sy)执行时 PnL 约 -$0.00117，钱包到账 2.993126 USDC 和 0 WBTC。[发帖后 22:31 的全平](https://solscan.io/tx/2iENrgfwKUuhx241TTuLkqK1pQizEzyauxUugTCuNjHBeTgZ7SgmH8ZEp2vbmATu5jtJx5oHvfjz5guoYwA3VQap)为另一轮开平，内部换币成功，28 sats WBTC 换为 0.013899 USDC，最终到账 3.008304 USDC。两笔创建指令解码均为 `MarketDecrease` 和 `PnlTokenToCollateralToken`。这些回执没有提供开关开启的对照交易，池上限回退仅为独立复现场景。原截图报价时的略微正 PnL 与发帖前候选平仓的实际负 PnL 应分开，截图时的两态报价仍缺历史快照。

用户打开的预览 HTML 启动版本为 `de516f1e92`。在 Kenny Chrome 浏览器上打开了现有 $5.99 BTC 多仓的全平弹窗，页面当前市场为 USDC-USDC，预览约 3.15 USDC，未出现拆分开关，无法用现有仓位对照 QA 的 WBTC-USDC。现场回到仓位页，未提交交易。

问题 7 修复提交 [f88c6a776c](https://github.com/gmx-io/gmx-interface/commit/f88c6a776c) 已推送 [#3337](https://github.com/gmx-io/gmx-interface/pull/3337)。Solana 市价平仓复用现有报价入口计算默认与分币两种模式，按币种及最小单位金额比较到账，等价时隐藏开关。默认报价含所选币种以外的输出时，`Receive` 显示逐币种明细和原有选币入口。池上限回退与成功换币的两态报价检查、平仓和订单编辑相关用例共 71 项通过，App 与 Landing 类型检查及改动文件 ESLint、Prettier 通过。浏览器内 WBTC-USDC 场景待复测。

## QA 问题 8 的成功通知样式差异（2026-12-10）

本地验收提交 `0c4f40b4db` 将单笔市价单的绿色样式提前到通知创建，并对齐发送阶段的第二行占位。真实 ToastContainer 覆盖发送、确认、keeper 成交的同一卡片及失败转红，两个定向文件共 29 项通过。App 和 Landing 类型、改动文件 ESLint 与 WASM 构建通过。交付 worktree 的本地 Vite 在 [交易页](http://localhost:3037/trade) 提供验收，HTTP 200。业务提交留在本地供用户验收。

Kenny 后续截图补齐发送中和已发送等待 keeper 的状态。基于 #3337 `e57b1eded4` 对照源码，EVM 在 `setPendingOrder` 调用 `helperToast.success` 创建绿色外层，订单发送和执行行独立显示真实状态。Solana 的 `begin` 调用 `helperToast.info` 创建默认外层，`confirm/settle` 仅更新状态行。前轮修复将外层切换限制在单笔已成交，遗漏了发送中及待执行。两边市价单第二行的显示时机也不同，EVM 在有订单数据时即可显示 muted 的等待行，Solana 在 submission 为 submitted 后才渲染。后续按同阶段核对外层与行布局，保留错误态、真实回执语义和会话/关闭行为。本轮仅完成根因核查。

[Rainer 的截图](https://github.com/gmx-io/gmx-interface/pull/3337#issuecomment-7554909129)展示 Arbitrum 上的 BTC 市价减仓成功通知，标题、关闭图标和底边为绿色，卡片为深绿色，`Order request sent` 和 `Order filled` 各有一个绿勾及 `View` 链接。

对照 [release 的 EVM 通知入口](https://github.com/gmx-io/gmx-interface/blob/6366795e1fbef18edaab80beb0d91bdf803dd2f0/src/context/SyntheticsEvents/SyntheticsEventsProvider.tsx#L1030-L1041)和 [#3337 的 Solana 通知入口](https://github.com/gmx-io/gmx-interface/blob/de516f1e92d47423a1e42f0c2d950227702c4708/src/domain/gmsol/orderTracking/GmsolOrderNotificationStore.tsx#L153-L159)，EVM 以 `helperToast.success` 创建卡片，Solana 以 `helperToast.info` 创建默认卡片。[Solana 通知组件](https://github.com/gmx-io/gmx-interface/blob/de516f1e92d47423a1e42f0c2d950227702c4708/src/components/StatusNotification/SolanaOrderStatusNotification.tsx#L61-L78)在成交后将成交行设为 `success`，整张卡片只在错误时切换类型。单笔市价单的两行状态文案、绿勾和链接形式一致。差异已定位到卡片的背景、标题、关闭图标和底边配色，待处理。当前结论基于截图与源码，原评论只附 EVM 图，Solana 同场景待并排复测。

Kenny 随后提供 Solana BTC 市价减仓截图，确认两行均已显示绿勾及 `View`，外层仍是默认深蓝色。拟在 `SolanaOrderStatusNotification` 的现有 toast 类型更新逻辑里，为单笔市价单确认成交后以同一个 `toastId` 切换到 `success`，复用[共用成功卡片样式](https://github.com/gmx-io/gmx-interface/blob/de516f1e92d47423a1e42f0c2d950227702c4708/src/styles/_toasts.scss#L79-L91)。失败优先使用现有错误类型，等待执行、未知、主动取消和批量部分成功沿用当前反馈。验收覆盖市价开仓及减仓的等待到成交、失败及用户关闭后迟到的回执。此轮为方案核对，待实施与复测。

实施完成于 `d302a7318f` 和 `eb00662e09`。单笔订单确认提交并收到 keeper 成交后，以同一 `toastId` 立即应用共用成功样式。覆盖已关闭卡片和 Toastify 默认延迟更新的竞争窗口，成交前的等待、取消、未知与多订单展示沿用既有状态逻辑。受控开仓和减仓在原实现因缺失成功样式更新而失败，首轮修复后 3 个文件共 43 例通过。最终修复的真实 ToastContainer DOM 检查验证同一张卡片切换成功类、已关闭卡片保持关闭，与现有相关测试合计 29 例通过。真实 Solana 市价单的页面外观待 QA 复测。

## QA问题6：延迟确认后的二次签名现象与结论（2026-12-09）

状态：**用户已复现，修复已实施，待真实钱包复测。** 已通过业务分支签名提交 [b18513b97b](https://github.com/gmx-io/gmx-interface/commit/b18513b97bd9fbc98839640fd0b646e5424e6a95) 更新 #3337。

来源：[Rainer原QA评论](https://github.com/gmx-io/gmx-interface/pull/3337#issuecomment-7520537088)指出签名弹窗出现后等几分钟再确认，会再次出现签名弹窗。用户随后亲自分段等待复现：

| 等待情况（用户估计） | 用户观察 |
| --- | --- |
| 约一分钟以内确认 | 不再弹出第二次签名 |
| 约一分钟之后、尚未出现timeout时确认 | 实际订单未发送，随后再次弹出签名 |
| 约两分钟之后 | 出现timeout错误；此后在钱包确认，也不会再弹第二次签名 |

时间均为用户凭感觉估计，不是精确计时结果；没有本轮URL/head、钱包版本、signature或区块高度记录，不能宣称精确60秒与120秒实测阈值，也未绑定Rainer原始操作。

探索结论：修复前的 `fe7e9375f9` 有两套不同机制。交易有效性按区块高度判断，不是固定一分钟；签名结果返回时若已过期，既有流程会重新请求一次签名。钱包请求另有明确120000ms等待超时，超时先发生时，晚到签名不会继续原流程。用户三个阶段与这两个机制吻合。此前定向测试已覆盖过期后二次提示、第二次过期不发送以及超时后晚到签名不发送；这些是原实现行为证据，不是修复验证。

问题性质：已确认交互存在困惑——用户确认一次后又收到未说明原因的第二次授权请求；当前证据不支持将其描述为重复下单或资金损失。应区分重新授权与同一请求的网络重发，也应区分尚未提交与已经提交但结果未知。

EVM对照为静态源码核对：Classic经钱包发送接口请求一次签名/发送，不采用Solana recent-blockhash的短有效期；Express重试提交同一份已签数据，不在这段重试中重新签名；1CT授权失效有明确提示及用户触发的Re-sign/Re-enable入口。该对照不是各钱包或全部EVM异常场景的实测保证。

实施沿用用户确认的交互。钱包返回有效签名后，若已超过区块高度有效期，发送器在创建 pending 记录和广播前结束本次请求。通知显示「交易已过期，未发送。请重试。」用户再次提交时重新构建并签名。120 秒的钱包等待超时、已广播交易的对账、后续交易组开始前更新 blockhash 均沿用原流程。若账户准备已确认，仍展示准备交易及原有 WSOL 重用提示。

| 触发 | 最终效果与验证 |
| --- | --- |
| 签名返回时交易过期 | 旧代码回归出现两次钱包请求，修复后仅一次。无 blockhash 自动刷新、广播或 pending 记录。通知组件测试确认显示未发送及重试文案。 |
| 账户准备先确认，后续订单签名过期 | 发送器保留准备签名，过期步骤无广播及 pending。现有恢复状态保留 WSOL 与准备链接。 |
| 钱包等待超时后返回签名 | 既有 120 秒测试验证迟到签名无广播。已广播失败和未知结果仍按原逻辑判定。 |

6 个定向文件共 200 例，198 通过。历史 pending 对账 suite 的 row 2/8 预期只显示失败签名，实际还保留已确认准备签名；使用修复前的发送器及错误分类复现相同失败。App 和 Landing 类型、改动源码 ESLint/Prettier、10 套语言目录提取与编译、生产 Vite 构建均通过。真实钱包复测及与 release 合并后的整体验收仍待完成。

12 月 9 日群聊补证：Rainer 确认大视频反馈的是弹两次签名，并明确不同意将他的操作直接归因于 blockhash 过期。他提出价格变化后重建交易的可能性。其 GMTrade 截图显示 `Failed to create order`，仅记录对照表现。已核对 [#3337 的 b18513b97b](https://github.com/gmx-io/gmx-interface/commit/b18513b97bd9fbc98839640fd0b646e5424e6a95)，正常提交使用构建好的交易，钱包返回后核对签名与有效期，未发现报价变化自动重建同一笔交易并重签的路径。拆分的准备与订单步骤各自仍可触发签名。原视频两次钱包请求对应的步骤和区块高度待核实，因此记录为同一反馈现象、原样例原因与新版复测仍开放。[当前交易预览](https://c49d0ca4.gmx-interface.pages.dev/trade) 对应上述提交，Cloudflare 显示部署成功。

原录屏逐段核对（12 月 9 日）。约 1:23 点击 BTC 市价开多，1:26 首次钱包弹窗，约 2:51 确认，等待约 85 秒。首次弹窗关闭后页面仍显示 Creating order，期间没有再次提交，约 2:54 自动弹出第二次钱包确认。两次显示相同的 4 USDC 和 SOL 扣款预估，期间 Orders 为空。约 3:02 取消第二次签名后才出现 Order request failed。该顺序与旧发送器在签名返回后发现 blockhash 过期、只更新 blockhash 并自动再签一次高度吻合。画面上的报价会变化，代码中这条自动重签路径只替换 blockhash。按现有证据判断 `b18513b97b` 覆盖该现象。录屏未显示区块高度、交易签名或完整构建标识，根因仍为高置信归因，真实钱包验收待复测。

## #3337同类兼容与状态问题定向核查（2026-12-09）

角色：用户要求核查是否仍有相似问题，按self-review/interface-review规范做只读专项核查，非完整PR重新认证。fresh fetch及GitHub确认当前head仍`fe7e9375f9`；本次只查回执读取、decoder、watcher/通知、签名过期与pending恢复相邻路径，没有改业务或扩大此前问题1修复授权。相关Solana/dev/tests规范及当前经验沿用同阶段已读版本。

结论：src实际Solana getTransaction集中在`lib/solana/rpc.ts`，getBlock仅生命周期同slot排序，均已允许1；未找到遗漏的v0-only回执入口。`validateTransaction.ts:88`限定compiled.version0的是本应用自己构建/签名的wire安全校验，并非keeper回执读取，不能为统一支持1而放宽。当前真实version1回执已在前轮完整重放成功，未发现另一个已证实的version1兼容故障。

已确认诊断缺口（建议P2跟进）：`readOrderLifecycle.ts:181`把除abort/403外的读取异常降为Incomplete lifecycle history；decoder的具体invalid reason也被reducer换为Unavailable transaction evidence；`watchSubmittedOrders`重试到限时返回undefined，store.catch又静默处理。因此将来出现不支持格式或非403永久RPC错误时，仍可能“已执行但前端无法确认”，具体原因无法到最终通知/日志。已修复的通知收尾避免永久loading，但不等于错误归因已补齐。建议保留结构化方法/版本/解码失败类别并适度诊断，不改fail-closed、不把未知当失败或允许重提。两个scratch使用合规历史fixture分别制造version2及-32601，证实具体错误被丢失；这是已证明的失败路径/可诊断性缺口，不代表线上已发生version2。

QA问题6对应路径：`sendOrderTransactions.ts:679-686`签名后发现blockheight超lastValidBlockHeight，会刷新blockhash并自动请求第二次签名；只有一次自动重试，二次过期不广播。`withSolanaWalletPromptTimeout`120秒未答时结束等待，晚到签名不广播。既有三个定向测试覆盖重新签名、第二次过期、晚到签名；本轮筛选与scratch合计6项通过/113项未选，不冒充全量。此路径能解释“等一段时间再签又弹一次”，但无QA当笔钱包/时间/区块证据，未认定其历史原单根因，亦未将安全重签策略本身判为重复下单缺陷。是否需提示或改为显式重试属于待讨论UX。

兼容风险而非已证实缺陷：固定`orderEventLayout.json`的IDL/CPI布局若发生不兼容变化，可导致unknown discriminator被跳过或字段解码invalid；当前真实执行事件与既有固定布局兼容，没有新程序事件格式不匹配证据。不能预先吞掉格式校验，也不能把未来外部变化写成当前线上bug。

Review ledger：

| 经验/规范 | 触发路径 | 最终消费者 | 证据与结论 |
| --- | --- | --- | --- |
| RPC参数与decoder共同契约 | keeper v1及全部transaction/block读取 | lifecycle/通知 | 新head入口已接续1；复用前轮真实回执成功证据，未发现遗漏 |
| 未知不等于失败 | incompatible receipt / permanent RPC→reader/reducer/watch | generic unknown notification | 两scratch证实诊断原因丢失；保留未知正确，但需完善可诊断性 |
| 签名前后expiry与幂等 | 用户延迟签名→刷新blockhash→第二prompt | broadcast/pending记录 | 原回归验证第二prompt前零广播、二次过期不发送、120秒晚到签名不发送；已保护安全，QA原单仍未绑定 |
| 固定ABI与外部演进分开 | pinned IDL→CPI decode | Order filled / canceled | 当前v1真实样本已兼容；未来升级风险不等于已证实缺陷 |

全部scratch已删除，业务checkout clean；未做浏览器/链上新交易、部署、Linear写入或PR评论。对诊断完善建议需修改；对QA6原单根因与当前新事件布局异常无新增实链证据。专项结论不扩大为完整PR APPROVE。

## 问题1为何曾正常后来失败：历史归因（2026-12-09）

用户追问此前测试正常为何后来失效。Git祖先核对：统一PR继承的最初生命周期提交`295579ab52`（作者日期2026-11-13 18:39 CST）已在readOrderLifecycle固定getTransaction/getBlock `maxSupportedTransactionVersion:0`，decoder只认legacy/0/0n，普通读取异常转unresolved。`1aa4a4862d`（2026-12-01 03:39 CST）只是把相同0限制抽入fetchSolanaTransaction；不是此轮重构首次引入版本限制。通知自动关闭条件在`3ded93847e`（2026-11-26 06:04 CST）引入时已遗漏追踪结束但未知的场景，后续沿用。

历史正常有直接证据：11月16日13:59:23 CST用户首笔BTC多仓keeper `xeorcRC2DRL77KdCNh77et7VNRyDsxaEA1zf5AKL4P18PSXYDxgw22Hs1jDr9dszZvt76btYbkaAfx1JVggWN6U`，slot470022896，历史页面明确两阶段绿色完成；本轮经当前GMX RPC重新读取仍version0/err=null。11月24日17:18:05 CST的DOGE keeper `5K1HcsSSFsXq2t2fzeqgM4JyTMiPMYMtQimPTuBwNxfvy4MhECrG64mVLTYeCKcoCyaHtCwbnmSDkKh3SDb7FhvW`，slot473291313，本轮重读也version0/err=null。12月9日08:44:19 CST的故障样本slot479198497为version1；同订单的创建交易仍version0。故先前能绿与如今卡住并不矛盾：原有版本边界未变，观察到的keeper回执输入已超出其支持范围。

另有独立历史故障：11月24日正式3337预览GMX proxy拒绝getTransaction/getSignaturesForAddress/getBlock（403/-32004），而同源码playground直连Alchemy能显示Order filled；同日真实开/平仓事件重放均executed/closed。这是运行环境方法权限差异，不是本轮-32015版本不支持；证据见[原取证](../solana-trading-dependencies.md#市价单已成交但通知未确认的线上定位2026-11-24)。不能将过去每次同表象都归为version1。

目前只能确认上述样本间格式差异，未调查keeper发布/validator升级/代理上游版本记录，不知道精确切换日期、谁部署或为何采用version1，也不能宣称全网或所有keeper均切换。工程侧缺口为：读取和解析支持范围仍停留v0，原永久fixtures全为v0，缺少不支持版本的明确诊断与未知通知收尾；单测全绿未覆盖新增外部格式。已补真实v0创建/v1执行组合和未知通知回归，仍不等于主动监测所有外部版本变化。本轮只读历史/公开回执，不改产品、部署、Linear或外发评论。

## #3337 问题1用户手测确认（2026-12-09）

用户在修复交付后明确反馈“现在看起来好了，第二个通知能结束了，而不是一直 loading”，并提供截图：增加DOGE做多仓位+$4.00，第一阶段“订单请求已发送”和第二阶段“订单已成交”均为绿色勾选，各有查看入口。可确认本次用户实际操作的执行通知已进入成交终态，不再持续loading；这是用户手测报告与截图证据，不是Agent重新下单。截图未提供预览URL/head、交易signature或通知随后自动消失过程，不扩大为该版本所有交易、超时未知分支或自动关闭时长均已实测通过。问题1状态接续为“已修复，用户确认本例执行通知通过”；问题2/6及完整PR验收边界不变。

## #3337 问题1修复交付（2026-12-09）

角色：按用户明确授权实施、定向验证及修复复审。当前统一开发/交付现场沿用 `solana-trading-integration-trd-72` / `/Volumes/kenny/gmx/gmx-interface-trading-integration`（11月23日接续已明确原四线不再独立开发）；先clean核对并fast-forward到远端 `ad49faba4a`，没有重建业务线或带入个人基础。产品提交 [fe7e9375f915ba101334b7ac412c529f7d212f0d](https://github.com/gmx-io/gmx-interface/commit/fe7e9375f915ba101334b7ac412c529f7d212f0d)，显式GPG签名、本地验为G，已推送origin并回读确认同一 [PR #3337](https://github.com/gmx-io/gmx-interface/pull/3337) head及正文。未改变既有非Draft状态、请求reviewer、合并或改Linear；实时TRD-72已为In Test。

修改：保留Kit默认request/response transformer、默认transport及同一RPC tracker，通过Kit公开`createRpc/createSolanaRpcApi`补充version1只读transaction/block-signatures overload，不使用`as 0`、any或单独fetch绕过原客户端；不升级依赖，不改变构建/签名/广播版本。`fetchSolanaTransaction`及生命周期block-signatures读接受1，decoder显式接受1/1n且仍拒绝未来2。追踪结束仍unresolved的已提交通知采用既有7秒关闭策略，保留结果未知提示与原交易链接，不报告成功/失败，不清pending或发起重试。

真实样本已进一步闭合：取回上述订单的version0创建与version1执行回执，永久fixture只保留slot/version、transaction、err/innerInstructions/loadedAddresses；同一真实RPC变换→creation识别→watcher→decoder→reducer→通知store链确认execution=executed、executionSignature为实际keeper签名，并按479198497刷新该owner账户。此结果补足下方诊断阶段“尚未完整事件关联”的边界，但仍未绑定Rainer历史QA原单。

验证：11相关文件268项通过（RPC tracker、交易错误归因、orderTracking、sender及sendOrderTransactions）；App/landing类型、7个变更源码lint零warning、9文件格式、diff检查通过；生产Vite构建通过（1m12s，命令级8GiB，SDK/WASM未改并复用现有产物）。两条新增回归先在修复上通过，再反跑旧RPC0/decoder/通知条件，分别因execution unresolved/isTracking=true及无dismiss失败；恢复修复后全量相关集合通过。没有本地全仓测试。误用仓库`yarn prettier`全仓脚本产生的8项无关格式变化已依据操作前clean与HEAD精确撤回，最终业务diff仅9文件（含2真实回执fixtures），无其他代码改动。

修复复审ledger（仅本次delta，非完整PR重新认证）：

| 经验/规范 | 当前触发路径 | 最终消费者/效果 | 证据与结论 |
| --- | --- | --- | --- |
| 回执版本属于RPC/decoder共同契约 | keeper v1→同一Kit client→decoder | watcher识别同单执行，store终态 | 真实v0创建/v1执行fixture经真实变换/decoder/reducer成功；旧限制反例失败，已保护 |
| 提交确认不等于成交 | receipt scope及CPI→reducer | Order filled和执行slot刷新 | 保留signature/slot/program/store/order/account-index/event-envelope检查，原未来版本拒绝用例改为2；268相关集合通过，已保护 |
| 未知不等于失败/可重提 | tracker无终态→isTracking=false→通知 | 提示结果未知、原链接、7秒关闭 | fake timer反例旧条件不关闭，修复后关闭且不refresh；未触及pending/submitter，已保护 |
| session及数据floor不回退 | owner/network变化与执行终态 | 跨钱包通知/后续账户读取 | 原session取消、卸载、late回执及slot-floor集合通过；新真实回执刷新floor=479198497，已保护 |
| release组合与现场验收分开 | 新head对最新release | 合入与真实页面交易验收 | PR仍CONFLICTING；Pages新head构建中，未做新版本签名/广播或browser验收，未闭合 |

结论：本修复delta可供人工review；完整PR仍需release冲突解决及组合复验，不能称发布/QA验收完成。原固定预览`f3a16343`不会随push更新；新部署成功及Rainer复测待确认。问题2/6不在本轮范围。

## #3337 问题1：实际页面订单追踪诊断（2026-12-09）

角色：只读浏览器与链上回执诊断。用户指定已打开的 Kenny Chrome 页面 [f3a16343/trade](https://f3a16343.gmx-interface.pages.dev/trade)。原生窗口标题确认 kenny，未新开浏览器、刷新页面、签名或广播；仅切换列表、读取 DevTools、执行只读 fetch。页面观察时无通知、无开放持仓/订单，交易历史为空，`gmsol-pending-submissions` 为 `{}`；这些事实不能证明历史 QA 那笔交易的状态。

**本次发现的实际追踪失败：** Network 中 `readOrderLifecycle.ts:40` 持续查询订单 `HK74ehezJehW8JkB2crzr34NZTwdFiy2aVLwMf4LoTrW`，`getSignaturesForAddress` 返回两笔 finalized / err=null：创建候选 `mcRoqaNMYjQLVGVzmiwpFBRHVkP5fpYRbv4XRbw2WmNrQ39GQAPMbsdGYNaxKqe71QmAU7TykbmEQnT8JUFpVFR`（slot 479198485）及后续 `3e98QVuuoUPiYWEcKjejhZPbrnSZigJ91yE2vjLkfNK5H4arfKeeFt1ZFwf8VKHL3Xq2yxjS9qVcVVaa8opRcqJQ`（slot 479198497）。后者用同一页面 RPC、`getTransaction` / `maxSupportedTransactionVersion:0` 返回 `-32015`，明确提示交易 version 1 不支持；仅在只读诊断请求改为 1 后返回 version=1 / err=null，日志含 `ExecuteIncreaseOrSwapOrderV2` 和 `CloseOrderV2`。因此已排除仅凭提交确认推断成交的旧证据不足，实际看到后续成功执行指令；尚未完整解码并比对该回执所有订单事件，不把它冒充历史 QA 原单的完整成交证明。

RPC 实际地址 `https://rpc.gmx.io/solana/dev`，`getGenesisHash` 返回 Mainnet `5eykt4UsFv8P8NJdTREpY1vzqKqZKvdpKuc147dw2N9d`，不能因路径含 dev 判为 Devnet。

**部署源码核对：** 实际加载 `/assets/rpc-Bixl9NH-.js.map` 的 `../../src/lib/solana/rpc.ts:157` 固定 `maxSupportedTransactionVersion: 0`；`/assets/GmsolSyntheticsStateProvider-B1aLFS_c.js.map` 中 `decodeOrderEvents.ts:199` 只接受 legacy/0/0n，即使放宽 RPC 参数，解析器仍会拒绝 version 1。相同 map 的通知 `isCompleted` 仅认失败或已提交且无需追踪/已有 execution 终态，未包含追踪结束但 unresolved。

本地现有交易目录 `5f06b9af62` 核对后续链：`readOrderLifecycle` 普通读取异常被转换为不完整历史；`watchSubmittedOrders` 继续约2秒重试，最多5分钟；store 对 undefined outcome 不更新 execution，finally 只清 `isTracking`；通知从 Fulfilling 改成 outcome not confirmed，但 `isCompleted=false` 导致无自动关闭。根因是 **version 1 回执不被读取/解析 + 未知结果通知没有收尾条件**。不能只加关闭定时器掩盖执行识别失败，也不能只把 RPC 0 改1而跳过事件解码契约、真实回执和版本边界验证。

本轮未修业务、未新增产品测试、未修改 Linear/PR 评论或链上状态。Kenny Chrome 保留原页面与 DevTools，恢复 Positions tab，Network recording 已恢复。历史 QA 12月8日那笔是否同原因仍需其 signature；本结论证明当前页面真实追踪链存在这一故障，不扩大为所有通知问题唯一根因。

## #3337 最新测试反馈根因核对（2026-12-08晚间）

角色：问题诊断；固定 PR head `5f06b9af625e4f865186cc5fedd3d44d6abf01be`，逐张核对 Rainer 的6张截图与10.67秒视频。来源：[文字反馈](https://github.com/gmx-io/gmx-interface/pull/3337#issuecomment-7520154271)、[视频](https://github.com/gmx-io/gmx-interface/pull/3337#issuecomment-7520272191)。未改业务、签名广播或发布评论。

| 反馈 | 核对结论与根因 |
| --- | --- |
| Fulfilling通知不关闭 | 截图只能证明请求已发送，不能证明keeper已成交；订单仍在Orders中。确认存在终态缺口：`watchSubmittedOrders`超时/读失败可返回undefined；通知store仅将isTracking改false，execution仍unresolved；`SolanaOrderStatusNotification`完成条件不含追踪结束，提示切换为outcome not confirmed后仍永久保留。隔离测试复现追踪结束再推进10分钟仍未dismiss。原订单是否已成交但漏识别，缺创建/执行signature，不能归因RPC/keeper/decoder。 |
| 已有持仓TP/SL两次签名 | `pairTriggerSteps`按TP/SL分别返回step，sender逐step调用submit/signTransaction；底层非atomic create只接受一单，atomic又强制第一单为increase。是已实现能力限制，需支持已有position的双trigger批量构建与校验，不能只合并UI提示或取消校验。 |
| Market Decrease只显示Market | `OrderItemTypeLabel`使用`getNameByOrderType`，该函数将MarketSwap/Increase/Decrease统一为Market；订单size仍为负。显示差异真实，但不是订单kind映射错误；与本PR已包含的release d5a00deb04行为相同。是否改成完整标签属于共用UI语义选择。 |
| WBTC池无法以SOL/USDC支付 | `selectTradeboxMarginPayTokens/getNoSwapPayTokens`仅保留collateral及其native/wrapped对应项；底层builder强制空swapPath且payToken==collateralToken。截图表现与代码一致，是routed swap未接入的功能差距；不能只放开selector。 |
| 视频持仓管理异常 | Set TP/SL直接打开add表单，点击X却显示空订单列表，再点X才关闭。`handleAddFormVisibilityChange(false)`清除addFormSource却调用setIsVisible(true)，关闭与Back落同一列表。隔离组件测试复现；此共用行为在已包含的release基线也存在。视频未输入/提交，不证明其它持仓管理或交易失败。 |

验证：当前PR worktree现有4个相关suite共56项通过；额外2个scratch分别确认通知追踪结束不关闭、直接TP/SL表单X返回列表，2项通过，随后移除scratch并恢复业务checkout clean。上述结果为局部源码/隔离React验证，不是钱包/链上复现或完整PR审查。最新远端release已到`6366795e1f`，本轮未构建其与PR的新组合，不将已包含基线比较冒充当前merge-result验收。

## #3337 冲突解决实施（2026-12-08）

角色：按用户授权实施并更新原 PR。沿现有开发/交付同一分支，用两个 GPG 签名普通 merge 解决十语言目录冲突并接续实施期间新增 release；最终 head `5f06b9af625e4f865186cc5fedd3d44d6abf01be`，已包含 release `d5a00deb04`，保留原历史、没有强推或混入 #3424。最终目录 50 files / 1125 项定向测试、类型、相关 lint/格式、SDK/生产构建与十语言编译通过；不是本地全量测试或真实钱包验收。合并、自审保护、PR 范围修正和远端状态见[实施记录](../solana-trading-dependencies.md#3337-冲突解决实施2026-12-08)，下方只读预演与冲突状态为实施前历史。

## #3337 冲突方案分析（2026-12-08）

角色：只读方案分析。固定3337 `5ef58eead9`与最新release `9be7c8fb79`，merge-tree仅10个locale文件各7块冲突；临时保留双侧条目后，Lingui提取/编译及翻译保留核验通过。推荐原PR普通merge release、重建locale并定向复验共享交易/SDK/路由，保留历史与3424独立范围；未正式合并、提交业务或推送PR，故线上仍冲突。现场、候选tree、验证及实施边界见[冲突预演](../solana-trading-dependencies.md#3337-当前冲突方案预演2026-12-08)。

## #3337 当前状态回顾（2026-12-08）

角色：只读查询。TRD-72 仍 Kenny / In Review，正文、关系与空评论已刷新；统一 #3337 `5ef58eead9`七项检查成功，但仍 OPEN / Ready / CONFLICTING / REVIEW_REQUIRED、无正式 review。独立重构已进入当前 PR，最新101要求真实钱包验收，不沿用12月1日暂缓安排。完整范围、release差集与验收缺口见[统一现状](../solana-trading-dependencies.md#3337-与对应需求现状核验2026-12-08)；本轮未跑测试或签名交易。

## 项目现状核验（2026-12-03晚间）

当前编号TRD-72，角色：只读进度调查。#3337现`5ef58eead9`、OPEN/REVIEW_REQUIRED，无正式review/inline，七项检查SUCCESS；TRD-101明确Reflectiv使用12月3日新preview验真实钱包，Kenny独立核对size-only edit精度、原子TP/SL和pending恢复不重提。撤掉旧head AccountDashboard失败和“全面等重构再测”的当前判断。GitHub现报告冲突；实际release已到`891cc0d0bd`，比报告同步的`8d7bff4ce8`多24条commit，最终组合未验证。本轮读provider、保证金builder及发送/生命周期源码，没有新跑测试、钱包或改业务。保证金已由最新101明确在3337验收，旧PR正文独立交付描述已落后；不据此宣称完整83AC通过。详细证据与边界见[本轮报告](../solana-progress-2026-12-03.md)。

## 独立重构经验吸收（2026-12-01）

本轮角色：原实现与统一整合的深入复盘。固定 #3337 `8b7dbfc26c` 与重构 `cdfbc5b287`，排除保证金提交后核对 22 条 Divhead 提交；补充发送分层、单次 progress、状态 class、按动作构建、ABI/校验边界及失败副作用测试经验。修正此前将 class/测试位置泛称风格的判断，区分原实现、Divhead 前轮修复和本轮整理归属。完整源码证据、归因与下一次开发判断见[独立重构复盘](../solana-trading-dependencies.md#独立重构与统一实现的差异2026-12-01)，经验已进入现有编码/自审入口。仅静态分析与文档检查，未运行业务测试或钱包验收、未改产品和外部状态。

## 最新进度核验（2026-12-01）

当前编号 TRD-72，沿用历史记录。实时核对 #3337、release compare、GitHub 检查/review/评论及 Linear 正文/关系/评论：head 仍 `8b7dbfc26c`、六项检查全绿，但与 release 冲突、仍需 review；release 独有提交从用户引用的 27 条增至 33 条。TRD-72 仍 In Review，未发现新增钱包完整验收证据。具体差集、已有 playground 测试陈述与剩余验收边界见[本轮进度核验](../solana-trading-dependencies.md#3337-最新进度核验2026-12-01)。本轮仅查询与知识更新，未改业务、同步分支、测试或发送交易。

## Divhead 修改的系统经验吸收（2026-11-30）

角色：原实现与统一整合的复盘。核对#3337 `8b7dbfc26c`、Divhead后续22条非merge/4条merge及早期SDK/LUT/native SOL前因；本需求重点为协议效果边界、全计划资金、发送/过期证据、部分准备恢复及测试有效性。逐项来源、我们应提前识别的遗漏、修复本身的后续纠偏和现有测试缺口见[系统复盘](../solana-trading-dependencies.md#divhead-交易链路修改的系统复盘2026-11-30)，通用判断已进入现有review经验和编码自审入口。仅源码与测试断言阅读，未跑业务测试/钱包验收、未改业务或外部状态。

## Divhead 后续改动归因（2026-11-26）

2026-11-30接续：远端已至 `8b7dbfc26c`，比下述记录新增8条实际修改和1条release merge，涉及重发/索引竞态、市场局部阻断、钱包忙碌及准备恢复、TP/SL加载与只改价格的数量保护。详见[增量接续](../solana-trading-dependencies.md#divhead-后续增量接续2026-11-30)；未运行新测试或钱包验收。

角色：只读增量分析。统一 #3337 从 `be9ca46ecb` 至 `32dde58aa7` 新增 Divhead 14条非 merge 和4条 merge，涉及限价 TP/SL 限制、发送恢复、共享通知/提交器、输入/改单撤单及索引追赶；对应行为、证据和验证边界见[统一归因记录](../solana-trading-dependencies.md#divhead-后续改动归因2026-11-26)。未运行新测试/钱包验收，不能沿用旧 head 的全绿结论。

## 状态与增量核验（2026-11-25）

实时 Linear 仍 In Review；统一 #3337 已 Ready，head `be9ca46ecb`，六项 CI 全绿、尚无正式 review。相对上轮审查仅 RPC 配置变量重命名，历史方法 403 与终态关闭缺口仍未消除；本轮未重跑业务测试或交易验收。版本、责任与范围见[统一现状复核](../solana-trading-dependencies.md#pr-与关联需求现状复核2026-11-25)。

## 统一PR审查（2026-11-24）

参与角色：review。按gmx-prompts审查#3337 `aa9d17d129`，确认Solana平仓/改单被无关EVM多扩展链冲突阻断的P2；未改业务。79项定向测试通过，固定IDL/线上API局部核验与未验收边界见[审查记录](../solana-trading-dependencies.md#gmx-prompts审查33372026-11-24)。未发布外部review，不表示本issue全部AC完成。

## 统一交易交付（2026-11-23）

参与角色：统一整合实施。现已纳入[Draft #3337](https://github.com/gmx-io/gmx-interface/pull/3337)，共享分支`solana-trading-integration-trd-72`，后续Kenny/Sulliven整合修改在该分支继续；原PR由用户手动关闭，TRD-83独立。来源、保留的历史/保护行为、实际验证与钱包验收边界统一维护在[整合交付记录](../solana-trading-dependencies.md#四交易pr统一交付2026-11-23)。本记录不表示原需求全部AC已通过。


## 四PR整合条件评估（2026-11-23）

本轮只读评估Kenny承担整合的条件：现有PR及开发现场可接续，最终PR归属/旧PR收口需对齐，钱包与运行条件待实测。78与84的17个生命周期/通知/sender文件blob一致，不能以缺少merge节点认定漏代码。依据及边界见[整合评估](../solana-trading-dependencies.md#四交易pr整合实施条件评估2026-11-23)。未实施业务或修改外部状态。

## 五需求晚间核查（2026-11-23）

参与角色：只读依赖调研。TRD-72现In Review，#3315仍fac83d15bd、Ready/无review；release新增3321共享SDK费用修正可同步。完整主网AC仍独立待验收。 版本、证据与验证边界见[统一增量核查](../solana-trading-dependencies.md#五需求晚间增量核查2026-11-23-2130-cst)。本轮未修改业务或外部状态。

## 五需求前置复核（2026-11-23）

本轮以依赖调研角色核对实时Linear/PR/checks与关键源码：自有修复传播和冲突处理已完成，当前checks全成功，无需重复接入未变前置。后续重点是84作者原线同步及Receive接缝、107部署后性能/恢复、108真实刷新闭环与109剩余参考钱包/flags；同时更正3273为ticker类型修正。具体版本、跟进归属、可更新状态与未验证边界见[统一复核](../solana-trading-dependencies.md#五需求前置跟进复核2026-11-23-0934-cst)。未修改业务或外部状态。

## 五需求现状核查（2026-11-22）

本轮刷新Linear、当前PR/checks/review及直接前置，确认77已合并但Linear仍In Progress、72新增原生SOL/WSOL原子资金修复尚未进入78/70/playground，以及70/playground当前与release冲突。最新用户自填配置部署未复验RPC，不沿用旧403为当前结论。各需求版本、剩余事项和证据边界见[统一核查](../solana-trading-dependencies.md#五需求最新现状复核2026-11-22)。未修改业务或外部状态。

## 前置接续部署（2026-11-20 深夜）

本需求相关交易线已接续3195网络保护、72 preflight pending修复及release通知变更，并集成136/playground部署。实际版本、各目录检查及Alchemy应用未启用主网造成的页面验收阻碍见[136接续记录](TRD-136.md#前置更新与-playground-接续2026-11-20-深夜)。没有修改他人PR或Linear，未把构建/部署通过扩大为钱包与金融验收。

## 最新状态核查（2026-11-20 17:44 CST）

本轮只读重查五条Linear及当前PR/checks/review：五PR当前检查均成功、77/72 Ready而其余Draft，均未合并。72最新preflight拒绝清理修复已过CI，但尚未进入78/70/136/playground实际sender源码；正式冻结LUT及此前unsigned atomic模拟已接续，完整链上/金融/四钱包验收仍未完成。版本与边界见[统一核查](../solana-trading-dependencies.md#五需求最新现状复核2026-11-20-1744-cst)。本次未改业务或外部状态。

## PR #3315 P2 修复（2026-11-20）

用户授权修复后，沿原 development 实施并精确 cherry-pick 到原 delivery；开发提交 `a2622449a3`、交付提交 `b280eadf75`，两者 GPG 验证均为 G，三份交易模块文件内容一致。仅捕获 `sendTransaction().send()` 返回的实际 Solana `-32002` preflight failure，清理匹配本次签名的持久化记录并移除本次 `pendingSignature`；并发替换记录不清理，超时/断连继续 reconcile，前序已确认 preparation 签名保留。未改变依赖、WASM、LUT、订单构建或钱包校验。

回归使用既有真实 WASM/Ed25519 fixture 和安装版 SDK 的错误转换；修复前失败、修复后验证 pending 清理、reconcile 恢复和下一次提交成功，以及被另一笔签名替换时保留记录。新增一个表驱动测试；另以临时用例验证先前 preparation 成功而后续发送被拒绝时仍保留成功签名，临时源不进入产品提交。开发目录全量前端 **3511 passed / 1 skipped**、交易与 hook **21 passed**、app/landing types、修改文件 ESLint/Prettier 与 diff 检查通过。

交付目录全量前端 **3511 passed / 1 skipped**、app/landing types、修改文件 ESLint/Prettier 与 diff 检查也通过。开发分支已备份推送 `my-gmx`，交付分支已推送 `origin` 并更新原 [#3315](https://github.com/gmx-io/gmx-interface/pull/3315) 的 Summary/Validation；保留用户设置的 Ready 状态。GitHub 确认新交付提交签名 `verified=true / valid`；新 head 的远端 CI 仍在进行，本地通过不替代 CI 完成。

本次仅修复发送失败的状态生命周期；下方 review 是修复前版本的历史证据。未新增部署、钱包签名或主网交易验收，完整钱包/订单 AC 继续按既有边界处理。

## PR #3315 当前 head 独立 review（2026-11-20）

角色：只读审查，未修改业务、提交 GitHub review、Linear 或发送交易。按 gmx-prompts 的 interface review/Solana 规范和 RL-04/05/07 检查 `15f50b87d2`；实时 release `1cd20c1a5a` 的无提交合并结果 tree 与 head 完全一致。上游规范 main 为 `7c5a4aff`，本地 `6e001536` 的本次 review/Solana/编码规则与其无差异；gmx-solana main 为 `d81a3e69`，按产物固定 revision `7fe40082` 逐项核对五种允许指令的 discriminator 和 account order，全部一致。API main `678fc2e8` 仅通过远端 ref 阅读，保留固定 checkout。

**NEEDS CHANGES：P2，明确的 RPC preflight rejection 留下永久 pending 锁。** [sendOrderTransactions.ts:225](https://github.com/gmx-io/gmx-interface/blob/15f50b87d2ac4cc38b3e2bc9bf315a35d86d71af/src/domain/gmsol/transactions/sendOrderTransactions.ts#L225) 在发送前保存签名，但 `sendTransaction(skipPreflight:false)` 返回明确 `-32002` 时不撤销本次记录；`reconcileGmsolSubmission` 对从未广播的签名持续读到 null 并抛错，sender 与 hook 都在下一次签名前阻断，localStorage 令刷新也无法恢复。真实 WASM/Ed25519 签名及安装版 `@solana/errors` 的 `getSolanaErrorFromJsonRpcError` 构造真实错误，受控 RPC 复现记录仍在、reconcile 拒绝、再次 submit 不再签名。首次期望清理的反例失败，再以实际错误类确认行为通过。建议仅对确定未广播的错误清理匹配的本次签名；超时、断连等不确定结果继续保留并 reconcile，不能在通用 catch 清空所有 pending。

新增本轮验证：前端受影响 12 suites/125 tests、SDK 3 suites/36 tests、app/landing `tscheck:ci`、SDK `build:types`、固定 WASM 构建校验均通过。临时复现不进入产品测试；日志保存在本机 `/tmp/pr3315-*`，反例源为 `/tmp/pr3315-review3315.scratch.spec.ts`。当前 PR 全部返回 checks 成功且 inline comments/reviews 为空；CI 成功不覆盖新增失败分支。

使用 Kenny Chrome 原生窗口访问当前不可变 production preview `72c1d7d2.gmx-interface.pages.dev`：flag off EVM 交易页可加载，flag on 可站内切入 Solana 并刷新；Solana `/rpc-debug` 显示 Alchemy、有效 slot 和正常 tracker。未采集完整跨 worker 请求计数、console/storage telemetry 矩阵，未重跑全量前端/SDK或应用生产构建，不把页面 smoke 当交易验收。公开 API `/v1/markets/config` 返回 67 条，测试地址 `/v1/orders` 返回空数组，仅证明基础路由可达，未以空结果证明新订单字段部署。

Linear TRD-72 当前 mainnet AC 仍待：远价 limit→edit→cancel、带冻结 LUT 的原子 increase+TP/SL 落链，及 Phantom/Solflare/OKX/TokenPocket 各自签名落链。真实 WASM 恶意指令/receiver 拦截已在本轮单测验证；真实钱包和落链没有本轮新增证据，历史 unsigned 模拟及旧部署 Phantom 开平仓不替代当前 head 验收。

## 冻结 LUT 前置已到位（2026-11-20）

根据用户群聊补充实时核实：#3325已合入release，当前72 `c59c5fc672`已使用两张新冻结表；CLI确认authority=null、active、73/155地址与旧表同序。此前“109未提供可信资源”判断已过期；下游78/70/playground仍旧配置，真实交易矩阵仍未完成。见[统一更正](../solana-trading-dependencies.md#群聊补充后的-lut-状态更正2026-11-20)。

## 五需求现状复核（2026-11-20）

本轮只读核对五条 Linear 正文/关系/空评论与对应上游 PR/head/checks/review。当前状态、Divhead 新增72原子订单准备拆分提交及尚未进入下游历史、78报告发布失败边界，见[统一核查](../solana-trading-dependencies.md#五需求当前状态复核2026-11-20)。未改业务、外部状态、部署或交易；既定暂缓及未完成验收范围继续有效。

## 当前 PR 剩余依赖评估（2026-11-19 15:21 北京时间）

用户明确 #3315 Ready 为本人主动调整；Ready 不证明依赖满足。角色为只读依赖分析，实时读取72及100/71/109/98/127/97/86正文/关系，109/98/100评论均空；刷新5条直接前置PR及代码，不修改PR/Linear或业务。72 head仍 `b5c1bc3f78`，release为 `2c107c63a1`。此前五条比较中的Ready仅为观察，不是本需求就绪凭据。

代码已集成但上游尚未合入的前置：TRD-100 [#3287](https://github.com/gmx-io/gmx-interface/pull/3287) `24e983c4c4`（Ready；Linear In Review）、TRD-98 [#3195](https://github.com/gmx-io/gmx-interface/pull/3195) `372e7ff471`（Ready；In Test）、GMX WASM TRD-77 [#3314](https://github.com/gmx-io/gmx-interface/pull/3314) `161e89e4a4`（Ready）、费用解析 [#3205](https://github.com/gmx-io/gmx-interface/pull/3205) `baed302cb0`（Ready）、订单字段 [#3207](https://github.com/gmx-io/gmx-interface/pull/3207) `6bb15c691f`（Draft）。当前返回checks均成功，3207仅有两项Pages检查，不能说已通过完整测试。#3207自身stack在#3205。72正文仍写旧#3259，应指向替代#3314。

逐文件blob核对：3287转换实现/测试相同，index仅export位置不同；3195的27份非翻译文件全部相同；3314的18文件全部相同；3205生产parser/types三文件相同，suite有整合差异；3207三文件相同，72另加共享Order.solana和compose透传。这些是已集成证据，不是已审查合入。orderInputs直接import单位转换，transaction hook直接import余额key与RPC，builder依赖固定WASM；orderContext直接要求orderAccount/rentReceiver/escrowTokens/actionState，故编辑/取消消费3207。3205是共享Provider费用读取依赖，不能等同所有低层builder必须等待GT VIP UI。

最明确的正式运行阻碍为TRD-109（Divhead，Todo，无评论）：72仍配置两张provisional表且expected-authority map为空；prepare通过fetchGmsolLookupTables装载并执行trust gate。当天既有CLI已确认两表active但有第三方authority（见[FESOL-71](FESOL-71.md#正式配置-lut-链上复核2026-11-19)），本轮未再次读取链上，不声称最新slot状态。需提供冻结证明或可独立核实GMX归属的替代表、authority与覆盖，72再接配置并测实际组合/模拟。playground无LUT市价成功不等于正式配置可发送；最新无LUT1260bytes原子TP+SL仍被1232上限拦截，不能承诺仅冻结/复制表自然解决所有组合。

已具备的基础：71懒加载/交易开关、97钱包、86价格与127 RPC资源的Linear均Done；钱包#3110与价格#3138在线确认为MERGED。72当前代码确实消费wallet session、GMX RPC及每次send前fresh trading flag，未发现需要等待70/78才能实现低层sender。70/78是下游消费者；完整共享UI及execution toast验收会组合使用它们，非倒置为72代码前置。Linear77 blockedBy72指新产物需重跑72主网流程，而72实现已使用77产物，构建与消费验收须分别判断。

仍需真实主网验收：带可信LUT的limit/edit/cancel、increase+TP/SL单交易落链，以及Phantom/Solflare/OKX/TokenPocket各自真实签名落链；历史unsigned模拟和Phantom无LUT开平样本不替代它们。共享API的market/account/fee数据、confirmed-slot freshness、GMX RPC、keeper与solanaTrading开关须在目标preview重新确认，本轮未测在线服务或flag，不称当前连续健康。官方API已部署属于既有证据，不再笼统说等待API开发；稳定性与同快照金融数值核验仍另算。优先推进109资源和100/98/77前置review，3205/3207协调合入；实现review可并行进行，正式合并需先收敛来源/基线并完成约定验收。未执行构建、浏览器、签名或广播。

## 下一条 Draft review 建议（2026-11-19 14:24 北京时间）

角色：只读就绪比较，用户询问本人 Draft 下一条适合提交 review 的需求。限定现有五条与直接前置，复用本阶段15项协调表调查，补读72/78/70/77/109/100/98实时正文、关系和全部评论；查询五PR当前head、diff文件、review/checks及72/78/70全部review threads（均空），核对线上release `0bc6c2ba2d` 与本地对应commit。未转换Ready、请求review、改Linear或实施业务。

首选TRD-72 [#3315](https://github.com/gmx-io/gmx-interface/pull/3315) `b5c1bc3f78`：Draft、MERGEABLE、最新7项检查全成功，无现有review/threads；是78与70共享交易基础。实际核对builder/validator/sender/README：固定真实WASM、atomic重编译/1232-byte拒绝、签名前校验、LUT信任及会话/新鲜开关边界已有实现。当前diff97文件含未合前置，并非纯独立transaction diff；#3287、#3195、#3205/#3207、#3314应明确来源和审查边界。PR正文仍引用旧#3259，应在正式送审准备时更正为#3314。

这是优先进入实现review的建议，不是可合并/AC完成判断。TRD109仍Todo且无新评论；未刷新链上LUT authority。最新无LUT playground原子TP+SL1260bytes反馈、可信生产LUT、四钱包/limit/edit/cancel/atomic完整落链矩阵仍未收口；历史Phantom开平仓仅固定组合证据。若团队只接受全部AC完成后转Ready，则目前无下一条满足该标准，应先收口72验收。

备选：78/#3316 `164102b83c`依赖72，组件job报告发布失败（非测试断言失败），其余最新检查成功；70/#3317 `2bc3392a65`最新检查已全成功，但支付币转换、最大杠杆一致性、完整独立金融对照及GT Rewards仍暂缓，且原子TP/SL依赖72/LUT，故排后。136/#3318 `2b53b1933e`最新检查全成功，但持续实验/联调载体按约定保持Draft；77/#3314已非Draft，不再列下一条候选。本轮仅状态与关键路径核验，不代表完整代码review或新增链上/浏览器验收。

## Playground 原子 TP/SL 超限反馈（2026-11-19）

用户实测BTC市价开仓附TP+SL在当前无LUT playground构建为1260bytes，比1232上限多28bytes，builder在签名前拦截，未提交订单。是资源/环境能力限制，与TRD-70输入崩溃修复不同；根因链路、历史样本边界及下一步unsigned测量见[TRD-136记录](TRD-136.md#用户实测附带-tpsl-交易超限2026-11-19)。本轮仅源码与截图定位，未查新链上表状态、修改代码或发交易。


## 开仓后同步警告修复（2026-11-19）

TRD-72 原线分离正常账户同步与真实刷新错误，TRD-70 保持同步期间下单禁用；同一修复已接续本需求原development/delivery并推送既有上游PR。具体提交、各目录验证及playground部署结果见[统一修复记录](TRD-136.md#开仓后同步警告修复交付2026-11-19)。本轮未执行新交易，不扩大原需求金融或钱包验收。

## 五需求最新状态复核（2026-11-19 10:27 CST）

本轮只读复核 Linear 正文/关系/评论与当前上游 PR/checks/review。状态、#3314 已转 Ready 事件、#3316/#3317 组件测试286 passed但报告发布 gh-pages 非快进失败，以及验收边界见[统一核查](../solana-trading-dependencies.md#五需求实时状态复核2026-11-19-1027-cst)。未改业务、PR/Linear 状态、CI、部署或钱包。

## 保留多提交的上游 PR 迁移（2026-11-19）

原 fork #3258 已迁移为上游仓库内 Draft [#3315](https://github.com/gmx-io/gmx-interface/pull/3315)，原 PR 已关闭。原 25 个 commit 的拆分、顺序、message、逐提交 tree 与 merge 父节点映射均保留；所有 PR commit 经 GitHub 验证为有效 GPG 签名。新 head `c1473bbee4`，最终 tree 与原 `05a48d0a97` 一致，未新增业务修改或同步 release。旧历史备份于本地 refs/backup/pr-3258-before-gpg-migration，commit 映射与远端验证快照留忽略目录 .local/pr-upstream-migration。交付 registry 已绑定上游 origin/新 PR；普通需求 development 未改，playground 因原 26 个提交全签名，保持 SHA 不变。已有同源码测试证据可复用，本轮只验证历史/内容/签名，不声称新 PR CI 已结束，也不重新执行钱包或交易。完整批次见[迁移结果](../solana-trading-dependencies.md#保留多提交的上游-pr-迁移完成2026-11-19)。

## TRD-72 正式平仓消费证据（2026-11-19）

原修复集成后的playground ca6fa8f824/4f3109d8完成用户签名的BTC多仓100%平仓：请求与keeper均finalized成功，8条Lighthouse断言成功，到账9.515259USDC，Order filled、空仓及刷新后余额得到核验。公网API首次stale503后恢复，minContextSlot以keeper471002042为floor返回471002755、0仓位/0订单。实际部署WASM下载hash仍为固定e82184ca…b46c840。具体回执与边界归[TRD-136](TRD-136.md#正式平仓到账与刷新闭环2026-11-19)。这是一种钱包/一个市价平仓样本，不扩大为完整AC；原暂缓范围不变。

## 五需求目标实施接续（2026-11-18 深夜）

TRD-72接入地址key，既有Lighthouse保护保留。 已同步release `38b1503444`。具体提交、验证、推送与剩余金融/LUT验收见[统一实施记录](../solana-trading-dependencies.md#五需求跟进实施2026-11-18-深夜)。目标持续active，修复交付不等于完整主网矩阵完成。

## 上游与后续核查（2026-11-18 23:12 CST）

当前TRD-72；原Draft #3258 `b0fae7d1f2` 无新review，Lighthouse修复已在136/playground，但78/70原开发与交付sender仍旧逐字节比较，需要按原线精确接续并保留tracking。余额#3195地址key小补丁也未接入；正式API已出gmsol标记，可信LUT与完整矩阵仍独立验收。只读证据及边界见[统一核查](../solana-trading-dependencies.md#四需求与-trd-136-最新跟进核查2026-11-18-2312-cst)。

## TRD-72 Lighthouse 兼容修复交付（2026-11-18 晚间）

原 development `2155ca121f`、原 delivery `b0fae7d1f2` 已签名、验证并推送，更新同一 Draft #3258。受限接受 Phantom 追加的两类 Lighthouse 断言，保留原交易语义、权限/费用/LUT保护和签名，并在发送前对最终交易验证签名及模拟。development完整前端3457 passed/1既有skip；delivery自身types/lint及18交易测试通过。TRD-136/playground集成及线上验收进度见[本轮实施](TRD-136.md#lighthouse-兼容修复实施2026-11-18-晚间)，本次Phantom带8条Lighthouse断言的真实市价开仓、keeper成交及刷新已通过，见[最终链上与页面证据](TRD-136.md#lighthouse-真实开仓与刷新验收通过2026-11-18-晚间)；不扩大为全部钱包/交易动作验收。下方“未改业务”为先前定位阶段的历史状态。

## TRD-72 Phantom 签名兼容缺口（2026-11-18）

在 TRD-136 playground 实测 Phantom 返回时附加8条 Lighthouse 断言，原业务指令/账户权限、blockhash与费用未变；message827→1109bytes触发本人#3258的严格一致性检查，广播前失败。属原交易需求兼容缺口，未改业务。受限兼容方案、现场恢复与证据边界见[实测定位](TRD-136.md#phantom-返回消息差异已实测定位2026-11-18)；后续修复沿原开发/交付线，不在playground单独绕过保护。

## 正式替代实施（2026-11-17）

TRD-72 原开发线作为实现源，依次接入最新 #3190/#3195/#3205/#3207；保留 orderInfo.solana、账户/slot/交易保护，删除已被正式 registry 替代的重复 RPC hook。 验证和推送收尾状态以[统一实施记录](../solana-trading-dependencies.md#trd-136-正式替代实施2026-11-17)为准。

## 五需求前置接续实施完成（2026-11-17 晚间）

已授权并接续原开发/交付线最新release、保留SDK双侧导出；最终API2.9.3隔离验证已通过，原4条交付实际目录验证、普通推送及Draft正文更新已完成。真实交易/退出等暂缓边界不变。版本、证据及当前未完成项见[统一实施记录](../solana-trading-dependencies.md#五需求前置接续实施完成2026-11-17-晚间)。

## 五需求晚间前置核验（2026-11-17）

当前release新增63/80和SDK2.9.3，TRD100单位实现无需重做，新PR3287冲突待review；建议原线接续并保留交易保护。 角色为只读依赖调研，来源与验证边界见[统一核验](../solana-trading-dependencies.md#五需求晚间前置核验2026-11-17)。

## 四条批次状态复核（2026-11-17）

只读核对当前 Linear、原 Draft PR 和最终 head CI；最新 release 冲突与 CI 收尾结果见[统一复核](../solana-trading-dependencies.md#四条批次状态复核2026-11-17)。本轮未改业务或执行交易，既有验收边界保留。

## 上游跟进实施（2026-11-17）

TRD-72 原线已同步 release `7868f48f3e`，精确对齐 TRD-100/#3243 的两个等值常量（原提交 `7fda907550`），保留全部数学导出及转换保护。原 development 类型与完整前端回归3448 passed/1 skipped、SDK定向41 passed；原 delivery `153536c592` 已完成自身SDK rebuild/types/full suite（3448 passed/1 skipped），已推送同一 Draft #3258，标题/正文接续TRD编号。Provider合并后PR范围收敛为95文件。 统一来源、交付版本、验证和外部剩余项见[五需求跟进实施](../solana-trading-dependencies.md#五需求跟进实施2026-11-17)。

## 前置增量核验（2026-11-17）

当前TRD-72为In Review；65合入、100新head已无冲突；98/63/113冲突及可信LUT仍待跟进。新API值得隔离核验，未把候选代码/CI等同运行或主网验收。 统一证据、版本及跟进建议见[五需求依赖核验](../solana-trading-dependencies.md#五需求前置增量核验2026-11-17)。

## Review 经验复审（2026-11-15）

已先核对原development与远端Draft的成果同步，再按新review经验审查。最新版本、发现/修复、定向验证与运行边界统一见[四PR复审](../solana-trading-dependencies.md#基于-review-经验的四-pr-复审2026-11-15)。本轮未确认新的P0/P1/P2代码问题；56/20/19已补齐过期交易README并推送原PR，72产物无需改动。以下剩余验收/暂缓项继续有效，不据复审通过修改需求状态。

## 剩余事项与恢复条件（2026-11-15）

基于本日目标收尾的已核验证据整理，未新增远端调查。本节作为下一次接续入口，优先于下方历史候选与旧阻碍。

| 待完成事项 | 恢复条件与下一步 | 完成证据 |
| --- | --- | --- |
| 可信LUT接入与最终交易资源复验 | 71提供可核验资源后，按[共同条件](../solana-trading-dependencies.md#四需求剩余事项与恢复条件2026-11-15)核实信任来源、内容及账户解析；生产gate不得绕过 | 最终可信表上的builder/validator、1232-byte与compute检查及模拟结果 |
| 真实钱包交易流程 | 资源、交易开关、余额/费用/数据就绪且获操作授权后，按既有56验收范围覆盖四钱包、直接增减仓、市价/限价、TP/SL、修改/取消、缺账户准备与native SOL | 逐项签名/链上receipt、状态刷新、拒签/失败/未知状态恢复记录；unsigned simulation不能替代 |
| 真实数据与最终交付 | API rollout及前置合并后，仅复验受影响的费用/余额/账户freshness与参数链；精确整理原#3258差异 | 实际交付目录检查、最终head CI和review收口；保持Draft直至另行授权 |

有限价格BTC/USDC三订单1255→1204 bytes及slot469599277模拟已经完成，不再列为未修复阻碍；最终可信表或订单组合变化后仍检查体积。开发 `1b236e12da`，交付 `7a47de7b90`。


## 四 PR 目标执行（2026-11-15）

实现零minOutput紧凑编码、严格等价验证，有限价格三订单1255→1204 bytes；当前主网无签名模拟err=null，三个订单账户均返回。 完整版本、验证与外部条件见[统一执行结果](../solana-trading-dependencies.md#四-pr-目标执行结果2026-11-15)。本节优先于下方历史1255-byte限制及候选。


## 上游刷新与证据边界（2026-11-14）

本轮新增事实、契约适配、交付及验收结果见[四需求统一记录](../solana-trading-dependencies.md#四需求上游刷新2026-11-14)，优先于下方历史状态。Linear目标访问返回Entity not found，不能据历史正文或评论判定本轮实时状态；GitHub、源码及部署按统一记录分别核验。


## 五条内部依赖同步收尾（2026-11-13）

已在原development消费72正式18文件补丁并独立验证，再精确转入原delivery；Draft #3258现head `0091a24556`。两目录各3435 passed/1 skip、types和production build通过。 完整版本矩阵、验证边界和已保留的依赖顺序见[统一记录](../solana-trading-dependencies.md#五条内部同步结果2026-11-13用户限定不处理外部依赖)。用户本轮明确暂不处理五条之外的依赖；不将本次内部同步视为完整需求验收。

## 交易链路依赖统一核验（2026-11-13 16:16）

本轮参与跨需求依赖分析，核对实际集成版本、PR堆叠和merge-tree预检。新增结论、责任边界与跟进顺序统一见[交易链路依赖审计](../solana-trading-dependencies.md)，不将预检当作实际合并或组合测试通过。

## 当前状态复核（2026-11-13 16:08，Asia/Shanghai）

角色：只读状态与依赖调研。实时查询正文、双向关系、评论、关联 PR checks，并对照既有实施记录；本节优先于下方历史状态。

实时 Linear 为 Review、kenny，无评论；GitHub #3258 仍 OPEN/Draft，head `b2fdb4c745`，无已提交 review。Audit、常规 lint/types/tests、SDK standalone 均 SUCCESS；组件 job FAILURE 沿用已核实的报告发布/评论 403 边界，不是新增用例失败。本轮没有重跑测试、查询 LUT 链上状态或签名广播。核心交易构建/校验/发送与 slot floor 修复已交付 PR，四钱包与主网落链仍未验收。71 实时仍 Todo、Divhead、无评论或新地址。19/20 已接入后续安全修复和 72 新 WASM，不能再沿用旧段落称下游未同步；56 原 PR 自身仍不因此视为升级新版 WASM。

更新：2026-11-13（Asia/Shanghai）。角色：依赖调研、实现与验收。核心交易能力已实施，完整主网验收未完成；下方初始调研及各阶段结果按时间保留，不将旧观察视为当前状态。

## 最新依赖同步：FESOL-57

2026-11-13 已在 `solana-order-transactions-fesol-56` 合并 #3242 最新 head `f16deff8a71516bd987a17334f218ed08c1fa9bd`，merge commit `b7ee2e27f1e98737db99d70e302eba79264bcfb3`；无冲突，保留 FESOL-92 units 导出。SDK 全量 64 文件/952 tests passed，原始 BTC dust 输入独立复验通过（不再除零），FESOL-56 交易/钱包/LUT 定向 4 文件/12 tests passed；变更文件 lint/format、SDK types/CJS/ESM 产物重建、主应用与 landing 类型检查通过。日志 `/tmp/fesol56-sync57-{sdk-tests,dust,transactions,sdk-build,lint,format,types}.log`。未重新进行 UI、主网模拟、真实钱包签名/广播或 Rust reference 对比；受信任 LUT 与四钱包/keeper 验收仍待完成。完整同步证据见 [FESOL-57](FESOL-57.md)。

## 初始需求与依赖调查
需求：[FESOL-56](https://linear.app/gmx-io/issue/FESOL-56)。Linear 实时抓取自 2026-11-13 00:03 起；GitHub 同轮核验。个人基础 `solana-integration`；本轮已提交依赖知识并创建独立开发 worktree。

## 判断与执行边界

可以开始不依赖线上环境的 ABI 核验、构建器与确定性指令校验工作；不能据此宣称前置全部完成或进行完整主网验收。FESOL-92 是明确要求先合并的 SDK 单位转换成果；FESOL-57 提供 keeper fee 等语义，影响费用校验与金融集成，但不是所有构建/校验开发的统一开工门槛。不要重写这两项已有实现。

FESOL-56 范围含 market/limit increase、market decrease、TP/SL、原子 increase+TP/SL、update/cancel、缺失 position account 的准备，以及每次签名前模拟/指令账户校验、Privy Solana 签名、发送前 fresh flag、RPC 发送确认。FESOL-19/20/59 是下游或消费方，不是应全部等完的前置。

## 当前依赖与 PR

远端 release 本轮观察 SHA：`24cd9b16d65b1ed4daae4c90c81c253588e8938d`。通过 GitHub API 读取远端树与 PR diff，该 release 已是个人基础与开发分支的祖先，无需额外 release merge。

| 依赖 | 观察结果 | 对 56 的影响 |
| --- | --- | --- |
| FESOL-92 | Review，Sulliven；[UI#3243](https://github.com/gmx-io/gmx-interface/pull/3243)，OPEN、非 Draft、head `5e081e5ab140ba41d8f816c317b8361bf5a8787c`；当前检查全成功，REVIEW_REQUIRED，无已提交 review | 复用单位/精度/舍入/range helpers；需求要求 SDK-only PR 先合并 |
| FESOL-57 | Review，Rainer；[UI#3242](https://github.com/gmx-io/gmx-interface/pull/3242)，OPEN、非 Draft、head `6d3ed92ca64129cb4d5ab8d26a9c1baff6563802`；REVIEW_REQUIRED，无已提交 review；常规 lint/type/tests、SDK standalone build、预览成功，组件 job 失败 | `getGmsolExecutionFee` 区分至少 300,000 lamports 的 keeper max、可退 rent；网络费另计。金融数学在共享 SDK，以数据字段启用；不应私自复制到 56 |
| FESOL-51 / 89 / 96 | 51 Review，89/96 Execution；[UI#3195](https://github.com/gmx-io/gmx-interface/pull/3195) 同时包含余额 reader/hook，head `2495be2`，checks 成功但 CHANGES_REQUESTED；[UI#3190](https://github.com/gmx-io/gmx-interface/pull/3190) 为重叠 Draft、组件 job 失败 | RPC、原始 SOL/ATA 余额及确认后 mutate 的集成依赖；沿用 109 中收敛到 3195 的方向，不维护两套 reader |
| FESOL-71 | Todo，Divhead；本轮正文无评论，无已核实交付证据 | 开发者自有小额钱包、参考 TP/SL position/limit order、ALT frozen 或 GMX-owned 替代、solanaTrading true；主网验收仍需核实这些条件 |
| FESOL-42 | Done；[UI#3110](https://github.com/gmx-io/gmx-interface/pull/3110) 已合并；远端 release 有 Solana session 模块 | 连接基础已有；四钱包实际带 ALT 交易签名/落链仍由 56 验收 |
| FESOL-50 | Release；[UI#3138](https://github.com/gmx-io/gmx-interface/pull/3138) 2026-11-05 合并至 release；远端有 oracle fetcher | 复用价格与 mint 映射，不等另一个同功能 PR |
| FESOL-55 | Done；[UI#3082](https://github.com/gmx-io/gmx-interface/pull/3082) 已合并；远端有 loader/fresh trading flag | WASM 基础已有，实际每条签名/发送路径的接入仍由 56 完成；历史验收材料为 partial，不冒充本轮运行验证 |
| FESOL-60 | Done；评论明确复用 src/config/rpc.ts 中已有 Alchemy keys | 不申请新 key/替代 RPC；本轮未实测当前目标环境 CORS、模拟或发送能力。3195 后续 review 已确认开发 key 可用，不能沿用其早期描述断言 key 仍坏 |
| FESOL-49 | Done；配置有 provisional lookup tables | 源码注释说 2026-10-20 两张表仍有 authority，仅历史观察，当前 authority 需重新链上核验 |
| FESOL-72 | Execution，kenny；按编号搜索未发现专门 PR | 图上是 56 blocks 72，不能反解为必须先完成 72 才能写 56；但最终 GMX artifact/版本/hash 和替换后流程复验属于公开发布条件。正文 v0.10.0 与 57 的 deployed 8af1e70c/0.11.0 参考目标需协调 |

## 新发现与可接续核验

- 3242 和 3243 都从无文件状态新增 `sdk/src/utils/gmsol/index.ts`，分别放数学 helper 和 units re-export。两项成果整合存在 add/add 冲突，必须保留双方导出；本轮已解决实际冲突并保留双方导出，组合 SDK 测试通过。
- 3242 的组件 job [日志](https://github.com/gmx-io/gmx-interface/actions/runs/43032469754/job/130562748858) 显示 Ubuntu 软件源 DNS 失败，Playwright 浏览器依赖安装退出 100，随后没有报告目录且 gh-pages 发布失败。不能把自动评论的 “Some tests failed” 当作数学/组件断言失败证据；该 job 仍未通过，需重跑。
- 3242 变更文件不含 Rust generator、reference JSON 或完整 harness；Rainer 通过 [PR 评论附件](https://github.com/gmx-io/gmx-interface/pull/3242#issuecomment-6798273490) 提供 `fesol57_harness.zip`。57 正文要求 generator/JSON 进入 PR；可复现测试如何纳入版本控制仍需 review 确认。本轮未下载该附件与本地 zip 作同一性比较。
- `@gmsol-labs/gmsol-sdk` 当前固定 `0.9.0-test.2`，本地声明含 create/update/close 及 TransactionGroup，但接口存在不证明支持所有 ABI/原子组合。`TransactionGroup.serialize()` 是嵌套数组，必须验证实际交易数、账户顺序和 size，不能把一个 group 当一笔原子交易。需要钉住 blockhash、nonce、metadata/hints、callback/referrer、账户存在性与 LUT 内容后做 builder 正例和恶意变体。
- [FESOL-112](https://linear.app/gmx-io/issue/FESOL-112) 本轮为 Todo；按编号未发现专门 API PR。它消费已发布 57 SDK，并在索引部署上做金融和 minContextSlot 核验；属于整合金融验收依赖，不是纯 builder/validator 开工前置。[UI#3193](https://github.com/gmx-io/gmx-interface/pull/3193) 数据基础仍 OPEN、REVIEW_REQUIRED、checks 成功，影响后续真实 UI 数据/刷新集成。未对 API indexed rollout 作本轮工程验收。

## 用户提供的测试包

已静态读取 `/Users/kenny/Downloads/gmsol_test.zip` 的 README、入口、测试引用、Cargo pin 与 JSON 元数据；已执行 SDK 对比测试和组合构建；未重算 Rust、抓取链上快照或交易。

- 固定 Rust commit `8af1e70c0c0b6ff9d6b41ba4997910588fbcec28`；12 个真实 position（10 市场，capture 2026-11-11T09:50:13Z）加 21 人工场景。真实 inputs SHA-256 `6c901b5b5fabb7e864b55015d4987088d3d08ef222428d85e90290b92d42266c` 与 expected.inputSha256 一致。
- 比较指定 checkout 的 SDK TS 源码，不要求单独 SDK build。默认用已保存 inputs 重跑 Rust 并核对 expected 后再比 SDK；不必先重新抓取链上快照。`--skip-rust` 仅比保存结果，不能称作本次 Rust 重算。
- 包含非零折扣及 increase/decrease 人工场景，超出 Divhead 最早仅 open-position/zero-discount harness 的范围。在 3242 原 head 和组合分支分别以 `--skip-rust` 运行，均 38 项通过；这是保存的 Rust expected 对比，不是本轮重算 Rust。
- 不覆盖指令/账户 allowlist、模拟、四钱包签名、广播、keeper 实际执行；不能作为 56 主网验收。默认不进入常规 SDK/frontend 测试命令。没有核验当前链上部署仍为该 Rust commit。

## 建议顺序

优先推动 3243 review/合并，核验 3242 的费用契约与独立参考证据、重跑 CI 并 review；同步收敛余额到 3195，并让 71 准备运行条件。56 可先做当前 pinned ABI 与原子性验证、构建及确定性指令/账户校验，依赖成果稳定后接上真实费用/余额/RPC/签名/flag。主网验收最后核实版本、ALT、钱包与开关，并按授权执行；最终产物替换后的必要复验不可省略。

## 2026-11-13 开发分支准备结果

- worktree：`/Volumes/kenny/gmx/gmx-interface-fesol-56`；分支 `solana-order-transactions-fesol-56`；HEAD `bac31f3a06`。基线 `8a3a2ad6d66479e009e4ddafabe07c212b50ab92`；release `24cd9b16d65b1ed4daae4c90c81c253588e8938d` 已包含。
- 按顺序 merge UI#3243（92）、#3242（57）、#3195（51/89/96）、#3193（52）、#3205（113 fee fields）、#3207（113 order fields）。后两项是 stacked API 字段补齐，避免 56 重复定义订单/折扣契约。没有 merge 重叠 #3190 或下游 positions/charts/selector UI PR。
- 冲突解决保留 gmsol 数学与 units 导出、Solana RPC tracker 注册与新 EVM syncTracking 生命周期、最新 API 严格字段 reader 和 Solana order composition。两个旧 stacked 测试的 SDK 构造参数 `networkId` 改回当前 `chainId`（上下文仍支持 networkId），初次 2 项失败随后全通过。
- 用户授权本次分支准备的提交命令临时不签名，不修改长期签名配置。用户另明确长期授权本仓库开发验证构建（含 SDK/WASM），已更新 AGENTS.md。
- 没有推送、创建 PR、发布 review 或修改 Linear；没有修复下面的业务缺陷，以便依赖作者和 56 实施阶段清楚区分归属。

### 审查发现：已复现缺陷

**P2 / UI#3242：正数 dust increase 可导致价格预览除零。** `sdk/src/utils/prices/utils.ts:201–217` 的 gmsol 分支把 USD 换成原始 token amount 后直接用 `size` 作除数。使用仓库 BTC 的 8 位精度、价格 $100,000、size $0.0001、零 impact、long increase 时，baseSize/size 均为 0，抛出 Division by zero；同输入非 gmsol 路径不抛。调用路径为 `sdk/src/utils/trade/increase.ts` 的共享 increase 计算调用 getAcceptablePriceInfo。应处理正数金额舍入为 0 的无效预览，沿用统一校验反馈，不通过随意调整单位/伪造价格兜底。临时复现 2 项通过（含下述 sentinel）；scratch 已移出源码，没有作为产品修复提交。当前线上 tradeMath 尚未启用，因此不能声称现有生产页已发生该崩溃。

### 审查发现：组合契约缺口（区别于原 PR 独立范围内的回归）

1. **余额没有接入统一 TokensData。** #3195 提供 reader/hook，当前只接钱包资产展示；#3193 的 `src/domain/gmsol/tokens/buildGmsolTokensData.ts:17` 只组合 token/prices，provider 未消费 useSolanaBalances。共享 `trade/utils/validation.ts:400` 把 undefined balance 当 0，因此有余额的钱包仍可能被交易校验拒绝。56/消费 UI 需让统一状态消费已有 hook，并复用该缓存做确认后 mutate，不能再平行维护一套余额。
2. **update/cancel 所需的订单账户上下文被丢弃。** #3207 已解析字段，但 `composeGmsolOrdersInfo.ts:14–20` 删除 actionState/orderAccount/positionAccount/rentReceiver，后续 EVM mapper 也没有保留 Solana typed metadata 的契约。既有 review 中作者明确表示当时没有 reader；这是显示范围的有意裁剪，56 成为新消费者后需扩展统一 OrderInfo 或关联 typed metadata，不能假定解析成功即 UI 可用，也不建议交易时临时另建平行状态。
3. **数学启用与 fee discount 参数未接通。** 只读查询 `https://solana.gmxapi.io/v1/markets/config` 的 67 项均无 tradeMath；FESOL-112 仍 Todo。provider:322 把 orderFeeDiscountFactor 写入 proDiscountFactor，而 57 的 gmsol fee 分支读取单独的 feeDiscountFactor（`sdk/src/utils/fees/index.ts:54–56`），src 的消费链未传该新参数。需联动 API rollout 与统一计算参数；不要在 UI 单独强开 tradeMath 来掩盖 API 未部署，也不要把“今天未启用新数学”当成新数学可用。
4. **无限 acceptable price 哨兵需要 builder 语义适配。** `sdk/src/utils/trade/increase.ts:896–897` 的 long limit/stop 分支可能返回 maxUint256；92 的 `appTokenPriceToGmsolUnitPrice` 严格 u128 检查拒绝它（复现通过）。92 的范围检查本身正确；56 应按固定协议 ABI 表达 unlimited/optional bound，不能机械转换 EVM 哨兵或删除检查。具体表达需对 pinned SDK/链上版本核实。
5. **参考测试尚未版本化进 #3242。** 用户 zip 的保存基准对比 38 项通过，但 PR 没有完整 generator/reference JSON，附件不能替代持续回归。建议作者将可重算工具和固定版本样本纳入 PR/CI。组件 job 的失败是 apt DNS/Playwright 安装问题，不能报告为数学断言失败；仍需重跑。

### 验证与边界

目标 worktree 独立 immutable install（root、SDK，skip-build）完成，未复用其他 checkout 的 node_modules。SDK 全量 63 文件、948 tests 通过；Rainer zip 对组合分支 38 tests 通过（skip-rust）；BTC dust/sentinel 2 项复现通过。SDK 受管理 prebuild/types/CJS/ESM 构建通过，WASM hash 保护的 Vite bundle 构建通过。根主应用与 landing 类型检查通过；完整前端 335 文件通过、1 文件跳过，3,414 tests 通过、1 既有跳过。页面首轮 1 通过、1 失败：flag-off 用例 15 秒内未出现网络选择器，snapshot 仅 loading；独立复验两项全部通过（0 skipped/flaky/unexpected），未修改测试，两个运行的 owned Vite 端口均释放。首轮超时原因未证实，不能归因特定 PR。

原始日志保留本机 `/tmp/fesol56-{sdk-tests-final,harness-combined,repro-final,sdk-build,wasm-build,frontend-tests,root-types,browser,browser-final}.log`；SDK 构建收据在目标 `.local/acceptance/sdk-artifacts/build-WjPJEi/`。这些是本机证据，非已提交可移植测试材料。未执行真实钱包/ALT 签名、模拟发送、广播、keeper 验收；FESOL-71/72 的条件与部署版本仍须单独核实。

页面复验报告：目标 `.local/acceptance/solana-browser/managed-lzlRi8/report.json`；首轮失败：`managed-gn64M8/report.json`，均保留截图/trace 与日志。后续若复发，优先定位加载阶段，不能用这两项基础冒烟替代交易 UI 验收。

## 2026-11-13 实施进行中

业务现场仍为 `/Volumes/kenny/gmx/gmx-interface-fesol-56` 的 `solana-order-transactions-fesol-56`；基础目录维持 `solana-integration`，没有把业务改动写入基础。已实现但尚未提交：固定 WASM ABI 的 create/update/cancel、prepare position、原子增仓加 TP/SL 单笔重编译、完整指令/账户校验、模拟/签名/发送边界、Privy Solana 签名桥接及确认后刷新统一缓存。Order.solana 保留原 API 订单账户上下文，解决显示 mapper 丢失问题。

固定外部 SDK 为 `@gmsol-labs/gmsol-sdk@0.9.0-test.2`，ABI 对照协议仓库 v0.9.0（c6778dc9）。该版本高级 create API 内部生成 nonce，默认 keeper fee 300000 lamports，不暴露显式 nonce/自定义 execution fee；禁止误称支持。回调、swap remaining accounts、Token-2022 尚未扩展 allowlist，明确拒绝并留 TODO。WASM TransactionGroup 不等于 atomic；原子组合只有在单笔 v0、1232 bytes/1.4M CU 限制内才接受。

真实 WASM 正例已覆盖五种订单双向及 update/cancel、native wrapping、LUT 原子组合；恶意指令/接收人/金额/截断/LUT、实际 Ed25519 本地签名和发送边界的定向测试在补充中，尚不作为最终全量通过记录。SDK 新 Order 字段生成构建通过；root 类型检查曾通过，后续安全修正仍需最终复验。

用户已解锁现有 kenny Chrome 的 Phantom；只操作该窗口，禁止 Chrome DevTools/Playwright 或新 automation profile。当前本任务 Vite 为目标目录 127.0.0.1:3016。主网四钱包/交易/keeper 验收尚未完成，不能用本地签名测试冒充。FESOL-19/20 负责完整下单 UI/回执，本需求提供可消费适配器，不新增平行产品页面。

### 实施与实际验收结果（2026-11-13）

- 固定 WASM 构建覆盖 market/limit increase、market decrease、TP/SL、update/cancel，prepare user/position/ATA、精确 SOL wrapping，最多一笔增仓加一 TP/一 SL。原子组合重编译为单笔 v0，去除完全相同的幂等准备指令，严格保持用户价格/金额意图。最多 1232 bytes、1.4M CU；超限明确拒绝，不降级成多笔伪原子。
- 全部交易/指令/参数/账户/nonce-PDA/LUT 解析、payer/owner/receiver/rentReceiver、回调拒绝和具体 ABI 均做确定性校验；签名前真实 RPC 模拟、费用和余额检查；Privy Solana 只签字节，验证消息不变及真实 Ed25519 签名，签名前及每次广播前实时 flag/session/blockheight 再检。确认刷新统一余额、订单、仓位缓存，并传 minContextSlot；已确认链上成功与 API 刷新失败分开返回。
- 多笔动作只检查当前交易的 keeper/wrap 预留，避免之前准备步骤花费后仍要求整计划预算。`GmsolTransactionError` 保存已接收的 signatures 和可能已广播的 pendingSignature；send RPC 超时也必须先查签名，不自动重试下单。
- 订单 metadata 以可选 `Order.solana` 保留，update 校验原 order kind/side 与已知 market decimals；修正 update minOutput：增仓为 token 原始单位，减仓为 app USD。已有 57 dust 预览、统一余额与 discount/math rollout 缺口仍按上文归属，不能因 builder 完成而视为解决。
- 现有 kenny Chrome/Phantom 连接成功，Solana 共享页行情/钱包头部正常；钱包选择弹窗列出 Phantom/Solflare/OKX/TokenPocket。联调发现 Privy useSignTransaction 每 render 返回新函数，已用 ref 避免会话发布 effect 循环，并有回归测试。共享 trade 按钮仍显示“连接钱包”是下游 FESOL-19 的消费/统一状态接入缺口，本次没有伪造完整下单 UI 已验收。
- 真实 GMX RPC mainnet genesis 正确，实时 solanaTrading=true。两个配置 LUT 分别 73/155 个地址，authorityOption 均 1、active，**仍可变**；生产 prepare 明确拒绝“Trading requires frozen lookup tables”。FESOL-71 须提供冻结表/GMX 审查后的冻结副本，且核验内容对所需市场和原子组合的覆盖。
- 为覆盖实际协议执行，仅在忽略的本地只读验收工具中用现有可变 LUT 的快照做诊断模拟；没有签名或广播，也未放宽生产入口。连接 Phantom 的公开 account 上，BTC/USDC limit increase 成功（807 bytes，网络费估算 45000 lamports）；increase+TP 成功（1044 bytes/55000）；increase+TP+SL 成功（1221 bytes/65000），最后确认模拟 slot=468611155。后两例 TP/SL 使用明确 unlimited acceptable price（协议 None），不是自动修改有限边界。
- 相同 3 单均指定有限 acceptable price 时为 1255 bytes，超过 1232，安全拒绝。不能为追求塞进单笔而静默删用户边界；FESOL-71 还需更完善的 LUT 覆盖。冻结现有内容本身不证明所有输入能原子发送。
- 全量 frontend 337 文件通过、1 既有文件跳过；3423 tests passed、1 既有 skipped。最后安全/会话修正后定向 4 文件/12 tests passed；root+landing typecheck、变更 ESLint、Prettier 与 git diff --check 均通过（退出码已核对）。首次 production app build 在 render chunks 达默认 Node heap 上限；以命令级 8 GiB heap 重试成功，含 hash 保护的 WASM bundle 与 Solana 生产模块隔离检查。

当前业务说明及 TODO 在需求分支 `src/domain/gmsol/transactions/README.md`。未完成主网广播/keeper 和四钱包真实 LUT 签名验收；固定 SDK 高层 create 不暴露显式 nonce/自定义 execution fee；callback/swap/Token-2022 均拒绝而非推测性兜底；FESOL-19/20 消费 UI/回执与 FESOL-112 数学部署仍需继续。这些是明确范围/条件限制，不声称 FESOL-56 所有验收项已通过。

本轮可复用日志：`/tmp/fesol56-implementation-full-tests.log`、`/tmp/fesol56-final-targeted.log`、`/tmp/fesol56-final-{root-types,landing-types,lint,format}.log`；首次 OOM `/tmp/fesol56-final-app-build.log`，8 GiB 重试 `/tmp/fesol56-final-app-build-8gb.log`。忽略的本地浏览器验收工具在目标 `.local/fesol56/`，使用 native CUA 操作原窗口；不可把诊断绕过冻结检查误当作生产准备通过。


收尾：业务提交 `a8733143f47230d996303d174b2ca9dcaf0b1c87`（Build and validate Solana order transactions FESOL-56），需求 worktree clean；本地目标绑定更新至此 HEAD。基础 issue 记录独立提交，业务没有整支回流个人基础。原 kenny Chrome 标签页留回 `http://127.0.0.1:3016/trade`；本任务 Vite 保留供用户检查，未创建新的浏览器/profile。没有 push、PR、Linear 修改或外部 review。主网生产验收未全部通过，TODO 条件如上；本轮完成可独立实施与验证的最大范围。


### 继续验收与收尾修正（2026-11-13）

- 增补真实无签名 compound simulation：create+update 897 bytes/slot 468614384，返回协议 Order 2472 bytes，按 pinned ABI offset 2184 读取 size_delta_value=2000000000000000000000（20 USD）；create+cancel 869 bytes/slot 468614384、create+update+cancel 959 bytes/slot 468614385 均成功，返回 System Program owner、lamports=0、dataLength=0。诊断组合由各自 builder+validator 通过的动作拼接，不是产品新增动作；不等价于分别落链及索引已确认。
- 缺失 user/position 真实模拟成功（slot 468617037）：随机临时 owner/user/position 预先查询均不存在；诊断交易用已有钱包在模拟中提供资金，并接生产 builder 的 native SOL limit order。1004 bytes、120254 CU，返回协议拥有的 user 520 bytes/position 680 bytes。未持久保存临时私钥、未签名、未广播；生产 allowlist 未加入任意资金转移。
- 修正异步生命周期：组件卸载后禁止开始 submit、prepare 完成后的签名及广播；发送过程的 live wallet getter 同时要求 owning flow mounted，已广播交易仍继续查询并刷新缓存。新回归测试覆盖 preparation 尚未完成时卸载，不触发 sign/send。
- 重新实时读取 FESOL-71：Todo，updatedAt 2026-11-03T15:43:51.287Z，无评论/替代地址。正文要求各开发者自有钱包、第三方表未冻结则用 GMX-owned copies，并没有要求 GMX-owned copies 必须冻结。前一阶段规则只允许 frozen 过严，已改为 frozen 或配置中逐表登记的已核实 GMX authority；`GMSOL_LOOKUP_TABLE_AUTHORITIES` 当前为空，不把现有第三方 authority 当作 GMX。再次在现有 Chrome 真实读取，仍拒绝当前表，错误为 Trading requires frozen or reviewed GMX-owned lookup tables。
- 最后修正的 5 文件/14 tests 通过，root typecheck、变更 lint、format/diff 检查通过，生产 build（命令级 8 GiB heap）通过。复用上一阶段全量 3423 passed/1既有skip及 landing 类型检查，未宣称全量在新增修正后重跑。日志 `/tmp/fesol56-trust-{tests,types,lint,build}.log`、`/tmp/fesol56-continuation-format.log`。
- 完整验收仍有未完成项：受信任 LUT provisioning、四钱包真实 LUT 签名与落链、keeper 执行；不绕过生产 trust gate，不擅自创建链上 LUT/消耗钱包余额。继续条件及产品限制仍在业务 README。基础目录同时出现其他 progress/AGENTS 文档改动，未纳入本任务提交。


### 最后一轮独立完善（2026-11-13）

本轮目标是在用户协调 FESOL-71 前，完成不依赖真实签名/广播的最后一轮实现、审查与验收。沿用既有 FESOL-56 目标；目标工具拒绝为未完成旧目标新建另一目标，原目标仍 blocked，不能把本轮完成冒充整个 issue 正式验收完成。

- 实际修复：`prepareGmsolOrderTransactions` 在等待 LUT/blockhash RPC 前 `structuredClone` 原始 action，防止调用方在等待期间修改金额等输入，改变用户原本要求准备的订单。新增回归通过真实 WASM 构建和 validator 验证保持原金额。
- 增补真实 SDK 数学→92 单位→WASM 指令解码测试：五种订单×双向、价格向更严格方向舍入、trigger 方向、token/USD minOutput、limit 无限哨兵；签名拒绝、签名后切钱包、签名前后过期、无效 Ed25519、无法估费均不广播；确认超时保留 accepted/pending signature；前置准备已确认但后续订单拒签时保留已确认结果。
- 原子包大小独立诊断：现有表快照 slot 468760972，有限保护 increase+TP+SL 仍 1255 bytes，13 static accounts、仅一条 prepare_position、三条 create_order_v2。检查 store/marketToken/indexToken/longToken/shortToken/market PDA/eventAuthority/storeWallet 都已在表中；“缺少这些固定地址”与“重复 prepare_position”假设均不成立，实验去重修改及诊断错误输出已撤掉。复制/冻结相同表不会自动解决该例；这是 56 仍需优化或明确支持范围的限制，不能全部归给 71，也不能去掉价格保护或拆单掩盖。
- 原生操作现有 kenny Chrome：生产 trust gate 在 2026-11-13T02:36:33Z 再次拒绝当前表；Phantom 连接可用，OKX 扩展在 onboarding、未配置钱包，Solflare/TokenPocket 未安装。未创建/导入钱包、接受条款、签名、广播或创建 LUT。本轮自行启动的 Vite 来自需求 worktree，127.0.0.1:3016；并未重启未知 API 服务。
- 需求边界复核：最新 56 正文要求四钱包真实 LUT 签名落链、limit/edit/cancel/atomic，以及签名前校验；caller nonce/custom keeper fee/callback/routed swap/Token-2022 不是正文硬性未完成项，作为固定接口限制说明。19 页面、20 索引状态、59 操作 UI、112 数学部署属于各自需求；keeper 执行是另行集成验证，不混入 56 自身未实现项。业务 README 已改成验收矩阵、明确 TODO 与真实验收步骤。

协调 FESOL-71 时需要：主网表地址、逐表 authority 及 GMX 归属核验依据、active/frozen 状态、市场覆盖；owned copy 不强制冻结。交付后 56 更新配置并验证，不以只拷贝表代替包大小检查。真实验收还需要各钱包已配置、选定账户及小额预算/交易授权，按 README 分别记录签名、slot、钱包版本、表身份与落链结果。


最终稳定源码提交 `722d1cdbaa`（`Harden order intent preparation and verify transaction boundaries FESOL-56`），需求 worktree clean。实验 builder 修改全部撤回后重新跑完整前端：339 文件通过、1 文件跳过，3431 tests 通过、1 既有跳过；`yarn tscheck`（主应用+landing）、变更 ESLint/Prettier/diff 均通过；8 GiB 命令级 heap 的 `yarn build-app`（含 pinned WASM）通过。日志 `/tmp/fesol56-final-stable-{tests,types,lint,format,build}.log`。SDK 本轮未改，复用上一轮最新 57 集成后全量 952 passed，不声称本轮重跑 SDK/Rust。5 个新增行为测试纳入现有实际 WASM suite，属于原需求交易安全/数学组合验收切片，不是只给两行修复添加的分支镜像测试。

将账户准备移到独立前置交易、仅让三个订单原子落链是后续可评估的包大小优化方向；当前 validator 要求 atomic plan 只有一笔交易，改变该策略还需重新证明账户准备、每次签名前校验、部分成功和费用/有效期边界。本轮不未经验证自动启用该策略。56 最新正文明确允许在支持限度外显式失败，因此保留明确限制与 TODO，仍尽量实现并验证支持范围。

本轮没有真实钱包签名、广播、链上 LUT 写入、Linear 更新、外部评论或创建 PR。业务提交仅本地保存；个人知识按自动沉淀规则提交并推送 my-gmx。原 FESOL-56 全量目标保持未完成：等待受信任 LUT、四钱包实际签名落链和原子包限制收敛，不能将已通过的无签名模拟当作这些正式验收。


### Draft PR 交付准备（2026-11-13）

用户明确要求向 release 创建 Draft PR，并进一步授权本次 Draft 带必要的未合并前置代码、剥离个人基础设施、在正文列清依赖。交付目录 `gmx-interface-fesol-56-release`，分支 `solana-order-transactions-release-fesol-56`，从实时 release `e471428074` 重建。转入此前依赖 merge 的 first-parent 产品差异（92/57/51/52/113）、SDK constructor 测试修正、57 最新 f16deff8，以及 56 三个业务提交；未带 AGENTS/docs 知识、个人 scripts/tools、package 管理脚本或 Vite 个人测试配置。172 文件，包含前置范围，不能称为纯 56 独立可合并 PR。

实时上游 #3242/#3243/#3195/#3193/#3205/#3207 均 OPEN。#3193 当前 head `258e4da6abafc75c683983993544f4eb9c1a8abc` 比集成的 `732b4a1322` 新，本次保留已测试集成版本，PR 明列这一边界。56 Execution、71 Todo，正文及评论无新替代 LUT 地址。重建唯一冲突在 indexers/utils：保留最新 release 的 IndexerKey（不恢复已移除的 stats），同时保留依赖的 getConfiguredIndexerUrl；一处依赖格式修正。新目录 SDK 安装/构建完成，SDK 952 passed、前端 3431 passed/1既有skip、app+landing types、变更 ESLint/Prettier/diff 通过。生产 app/WASM build（8 GiB heap）也通过；最终发布结果待补。

最终交付 GPG 签名实际失败（口令输入界面不可用），未禁用长期签名配置、未绕过最终 PR 签名规则。已向用户请求本次 Draft 命令级不签名例外或自行解锁；答复到达前不创建无签名交付提交、不推送。


Draft 发布完成：用户明确允许本次最终 Draft PR 提交命令级不签名，提交 `76e9486b96cbfe9d6316996f786701181241f4de` 已推送 my-gmx-pr。[UI#3258](https://github.com/gmx-io/gmx-interface/pull/3258) 实际核验 OPEN、isDraft=true、base=release、head=solana-order-transactions-release-fesol-56，无 reviewRequests；创建后 GitHub CI 已启动、当时仍运行中，不宣称已通过。PR 正文包含所有依赖版本、交付目录实际测试、LUT/1255-byte/四钱包/preview 未完成边界。后续业务修复唯一现场为登记 delivery `gmx-interface-fesol-56-release`，旧开发分支保留作历史，不再双线修改。原整体实施/正式验收目标仍未完成。


### gmx-prompts 标准 PR Review（2026-11-13）

review 角色；目标 [UI#3258](https://github.com/gmx-io/gmx-interface/pull/3258)，head `76e9486b96cbfe9d6316996f786701181241f4de`、最新 release/base `e4714280749c00a90468abdde3060aae619717e7`。采用 gmx-prompts `72041619ae` 的 gmx-interface-review、review-rules、runtime-checks 与 reviewer-map，按 T3 处理资金/签名改动。当前 HEAD 已包含最新 base，直接审查登记 delivery 即当前合并结果。手工执行通用正确性、安全、数值除法、交易步骤、guard、值语义及状态生命周期检查；没有可调用的 `/code-review`、`/security-review` 命令，不宣称调用过。未修改业务代码、未发布 GitHub review/comment、未修改 Linear。

**结论 NEEDS CHANGES；确认一项 P2 缺陷：** `src/domain/gmsol/useGmsolAccountData.ts:90-102` 在确认交易后以全局 SWR mutate 写入普通 positions/orders 数组，但相同 key 的消费者 `useSWRWithFreshness` 实际缓存协议是 `{ value, fetchedAt }`，读出 `data?.value`。因此成功的 slot-aware 请求会令已挂载 hook 的数据变为 undefined，同时 isLoading=false、error=undefined；订单/仓位不能立即正确反映已确认结果，通常等下一次成功定时请求（orders 5s、positions 15s）恢复。不是 FESOL-71 的前置缺失，也不是 FESOL-57 数学问题。

用真实 SWR、真实 useGmsolOrders 与实际 refresh 方法复现，仅 mock SDK 网络响应：slot1 的 before 列表正常，slot2 的 after 列表刷新后 data undefined/isLoading false/error undefined。scratch 1 test passed；日志 `/tmp/fesol56-review-repro.log`，测试源码已移至 `/tmp/fesol56-review-repro.spec.tsx`，delivery 恢复 clean。建议使主动 mutation 遵守 freshness envelope 或统一 freshness-aware 的刷新入口，保留 minContextSlot/旧 slot 拒绝机制，并补实际 hook 的确认后数据回归（不能只断言 mutate 被调用）。本次 review 未修复。

核对 pinned Solana protocol v0.9.0/c6778dc9 的 order 指令及状态语义、当前 gmx-api main `cf9fe279ac1dd5a852783a1e7404e16f92378820` 的 order/snapshot 处理。原子 1255-byte 限制、LUT trust、四钱包实际落链是 PR 已披露边界，未包装成新发现。`toGmsolUpdateParams` 不支持恢复无限价的限制已明列；其“ABI 不能清空”解释需谨慎，协议 Some(0/u128MAX) 是数值，不因 Option 就证明协议本身无能力；本次不把已声明支持范围当新缺陷。#3193 最新 head 的差异为共享 SDK provider 迁移，PR 已披露集成旧版本，未确认新的阻断缺陷。

验证复用相同 delivery 源码、依赖和配置的完整结果：SDK 952 passed，frontend 3431 passed/1 既有 skip，app+landing 类型检查、变更 lint/format、生产 build 通过；本次新增运行上述实际 SWR 复现。现有 kenny Chrome 原生操作本次 3017 生产构建预览：Solana DOGE 行情/图表加载，切 Arbitrum 后返回 Solana，再 reload 能恢复行情。未新增浏览器/profile，未签名广播；结束已关闭自己创建的预览 tab、停止自己启动的 preview，原3016现场未动。未完成 flag off/on 完整组合、逐 host 请求计数、console/storage 审计，不将页面可见正常等同于这些检查通过。

实时公开 `https://solana.gmxapi.io/v1/markets/config` 返回数组，未含 tradeMath；这是已知数学 rollout 边界，不能以本地数学测试证明线上已启用。正式验收：五种订单/方向/单位与价格舍入有自动化证据；create/update/cancel 与支持范围内 atomic 有既有无签名 mainnet 模拟证据；确认后共享缓存要求本次失败；受信任 LUT、四钱包真实 LUT 签名及落链仍不可完成验收，keeper 属后续集成检查。不能 APPROVE 或声称 issue 全部完成。

GitHub CI 本轮读取：Audit、SDK standalone build SUCCESS；Linting/Type Checking/Tests 仍 IN_PROGRESS；Component Tests job FAILURE，但失败日志是 Deploy report to GitHub Pages 与 Post report link 的403权限错误，报告正文明确 All tests passed。这是报告发布权限问题，不冒充组件用例失败，也不宣称总 CI 全绿。日志 `/tmp/fesol56-review-component-ci.log`。人工复核优先接缝：实际钱包→签名字节校验→广播/超时对账→slot快照→共享页面；同时复核 FESOL-57 math 字段部署与 feeDiscountFactor 下游接线、FESOL-71 表归属/覆盖与原子包大小。这些风险导航不等同于新增已证实缺陷。


### PR 后缓存修复与开发验证流程调整（2026-11-13）

用户明确修正长期流程：已有基于 solana-integration 的需求开发分支时，后续 review 修复先在原 development 实施并验收，再精确转入现有 delivery、复验并更新同一 PR。此前“delivery 是唯一业务修复现场”的约定被本次新指令替代，保留历史记录但不再据此阻止回原开发分支；AGENTS、日常流程、交付 skill 和索引均已同步。development 是实现验证现场，delivery 是 PR 发布版本，不在两处独立维护同一修复。

本次先在原 `gmx-interface-fesol-56` / `solana-order-transactions-fesol-56` 修复确认后缓存 envelope：positions/orders 均写入 `{ value: 已校验 slot 的数据, fetchedAt: Date.now() }`，保留 minContextSlot、旧 slot 拒绝和请求失败抛出行为。新增真实 SWR/hook 回归覆盖成功、旧 slot、失败保留数据；修复前 2 failed/1 passed，修复后相关 3 suites/10 tests passed；完整 frontend 3434 passed/1 既有 skip，app+landing tscheck、变更 ESLint/Prettier/diff 通过。开发提交 `ccbde8e995ea6ca32972a626f4cc1b896d8edbef`。仅两个业务文件转入原 delivery，正在实际交付目录复验，尚不宣称 PR 已更新。日志 `/tmp/fesol56-cache-{before,dev-targeted,dev-tests,dev-types,dev-lint,dev-format}.log`。本次不涉及 UI 布局、交易编码或 SDK 改动，以真实 hook 的状态验收为直接证据，不以钱包操作或页面可加载冒充此缺陷验证。


交付目录同样 frontend 3434 passed/1 既有 skip（340 files passed/1 skipped）、app+landing tscheck、变更 ESLint/Prettier/diff 通过；工具过时提示已改成 development 验证后转入既有 delivery，适用 agent-workflow 单项 13 tests passed。交付提交尝试 GPG 签名失败（pinentry curses 无可用 tty/界面，No such file or directory），未关闭长期配置。已准备 PR 英文正文增量与验证结果，等待本次签名例外或用户解锁后完成 commit/push；不将已验证/暂存冒充已更新 PR。日志 `/tmp/fesol56-cache-delivery-{tests,types,lint,format}.log`、`/tmp/fesol56-cache-workflow-tests.log`。


最终发布：用户明确允许本次修复交付提交命令级不签名，`89c9fc73a5df1d3717fcb49fa8a4dddabfc42f4b` 已推送 my-gmx-pr，原开发提交 `ccbde8e995` 已备份 my-gmx；PR #3258 正文已更新缓存修复与本轮真实验证结果，保持 Draft/release，无新增 reviewer 请求。开发→交付转入仅两个业务文件，无冲突，无个人基础设施。两处实际目录检查通过且已 clean；后续业务修复继续遵循本节新流程，旧“唯一 delivery 修复现场”不再适用。本轮缓存缺陷已关闭，不将其等同于 FESOL-56 全部真实钱包验收完成；FESOL-71、四钱包签名落链与已披露原子包边界仍保留。新 head 的 GitHub CI 刚启动，不宣称全部通过；生产构建复用缓存修复前结果，未重跑 SDK 或交易编码构建。

### 当前 head 再审（2026-11-13）

用户再次要求按 gmx-prompts 审查 #3258。核实 head `89c9fc73a5`、实时 release `e471428074`，后者已是 head 祖先，delivery 就是当前合并结果；173 文件、8892 additions/804 deletions。规范 `gmx-prompts@72041619ae` 已 fetch 确认最新。按 T3 执行交易/签名安全、除法、交易步骤、guard/值语义及异步生命周期检查；通用 `/code-review`、`/security-review` 命令不可调用，使用手工等价检查，不宣称运行过这些命令。GitHub inline comments/reviews 均为空。原 freshness envelope 缺陷已修复，本次不重复报告。

**NEEDS CHANGES：新增 P2，确认 slot 下限在刷新失败后丢失。** `src/domain/gmsol/useGmsolAccountData.ts:86` 仅把确认 slot 传给一次强制请求；`acceptedGmsolSlots` 只在请求成功后更新，普通 `fetchOrders/fetchPositions` 不带下限。真实 SWR/hook scratch 复现：先接受 slot 1，slot 3 确认后强制刷新抛错，随后普通 revalidation 接受 slot 2 的订单/仓位并显示 `isLoading=false/error=undefined`。这是已知交易之后的过时快照被重新标成 fresh，可能遗漏刚建订单或显示刚取消订单。应在收到确认时独立保存 host/owner/request 的最高 required slot；所有后续读取携带并校验该下限，失败保留旧数据与过期/错误状态，直到至少追上确认 slot。新增用例应覆盖“确认后首次刷新失败→普通轮询较旧→追上后恢复”，不能只测试已经成功接受高 slot 后拒绝低 slot。

当前 API main `cf9fe279ac` 源码确认该场景可达：`orderSnapshot.ts` 的带下限请求追不上时返回 503/SLOT_NOT_REACHED，不带下限则可返回当前较旧但未过期快照；不是假定后端违反 minContextSlot。本次安全快进干净的 gmx-api main 到该版本，主仓库 gitlink 差异未暂存/提交。gmx-solana 已 fetch，固定 v0.9.0/c6778dc9 的五个允许指令 discriminator/account order 与 PR ABI 逐项比较一致；未将本地源码等同于部署验收。公开 markets/config 实测 67 个市场、均有两个 minimum 字段，但没有 `tradeMath: gmsol`；数学 rollout 仍需单独核验。

新增验证：相关现有测试 19 passed，scratch 新行为断言 1 failed（预期揭示上述缺陷）；仅 mock SDK 网络响应，使用实际 SWR、freshness hook、账户 hook。scratch 已移到 `/tmp/pr3258-review.spec.tsx`，日志 `/tmp/pr3258-review-tests.log`，业务 checkout 恢复 clean，未修改实现。相同 head 原全量 frontend 3434 passed/1 skip、SDK 952 passed、types/lint 结果复用，不宣称本次重跑全量。本次当前 head 的 production app/WASM build 实际重跑通过，日志 `/tmp/pr3258-review-build.log`。

使用现有 kenny Chrome 原生窗口，在本轮自行启动的 3017 production preview 验证 Solana DOGE 行情/图表、flag off 回 Arbitrum及 reload 后 BTC 行情、flag on 恢复 Solana及 reload。结束恢复原 flag-on/Solana 状态、关闭本轮新 tab、停止本轮 preview，没有连接新浏览器/profile、签名或广播。未执行逐 host 请求计数、console/storage/第三方调用审计，不称完整 runtime 全部通过。FESOL-56 实时正文/评论已核对：unexpected-instruction/receiver 有自动化证据，四钱包实际 LUT 签名与主网 limit/edit/cancel/atomic landing 仍未验收；LUT trust 和有限价 atomic 1255-byte 限制已披露，不包装成新增发现。CI 本次最后读取 Audit/SDK build SUCCESS，root tests/type/lint 与 component checks 仍运行中。未发布 GitHub review/comment，未改 Linear。

### 确认 slot 下限修复（2026-11-13）

用户核实缺陷及前端独立实施条件后明确要求修复。沿用原 development → 既有 delivery 流程；Linear 56 正文/状态及 PR head/base 已刷新，无影响本修复的变化。新增 `GmsolAccountSlotTracker` 将 accepted snapshot slot 与 required confirmation slot 分开维护，按 API host、owner 和 positions/orders 隔离。在发起确认后刷新前即保存最高 required slot；强制刷新、普通轮询与重试统一带 `max(accepted, required)`，响应落地时再按最新 required slot 检查，防止飞行中的旧请求跨越更新后的确认下限。通过 `useSyncExternalStore` 在 required 尚未满足时经现有 error 通道保留旧数据和待追赶状态，追上后恢复；不改 SDK、交易编码、钱包签名或广播逻辑。

原开发目录提交 `5ba8eaf32775df9378cd01b609a161c47a6d038c`（Retain confirmation slot floors across failed account refreshes FESOL-56）已备份 my-gmx，且现场 clean。只新增一条实际 SWR/hook 回归，覆盖首次刷新失败、较早确认不降低下限、普通轮询拒绝旧快照和最终追上恢复；修复前失败、修复后相关 3 suites/11 tests 通过。两个临时 tracker 检查验证跨 host/owner/request 隔离及更高确认到达时拒绝在途旧响应，已通过并移到 `/tmp/fesol56-slot-tracker.scratch.spec.ts`，不随 PR 交付。

4 个文件精确转入 delivery，无冲突，与开发提交逐字节一致。两个实际目录各自全量 frontend 3435 passed/1 既有 skip（340 files passed/1 skipped）、app+landing tscheck、变更 ESLint/Prettier/diff 检查通过；delivery 生产 app/WASM build（命令级 8 GiB heap）也通过。SDK 未改，复用此前 SDK 952 passed，不声称本轮重跑。日志 `/tmp/fesol56-slot-{dev,delivery}-{tests,types,lint,format}.log`、`/tmp/fesol56-slot-dev-targeted.log`、`/tmp/fesol56-slot-delivery-build.log`。误用 package 的 `yarn prettier` 写入 5 个无关格式变化后已精确撤回，最终仅上述 4 文件；后续检查直接调用 Prettier 二进制。本轮无浏览器/钱包操作，不把 hook 和生产构建验证冒充四钱包主网验收。

最终 delivery 的 `git commit -S` 失败：pinentry curses 显示 `not a tty`，GPG 报 `signing failed: No such file or directory`。本次没有复用前一次单次不签名例外、未关闭长期签名配置；4 文件已验证并保持暂存，delivery HEAD/远端 PR 仍为 `89c9fc73a5`，尚未更新 PR。英文 PR 正文已准备在 `/tmp/fesol56-slot-pr-body.md`，补充本修复、两目录实际全量验证和新生产构建结果。待本次命令级不签名例外或用户恢复签名后完成交付 commit/push、更新同一 Draft PR 并登记；知识沉淀独立保存到个人基础。LUT、四钱包主网落链及有限价 atomic 大小边界仍未解除。


最终发布：用户本轮明确临时允许不使用 GPG 签名提交 PR，并要求后续重新规划更好的签名流程；本次仅使用命令级 `git -c commit.gpgsign=false`，未修改长期配置，也不将其解释为后续免签授权。交付提交 `b2fdb4c74543c31523a845eae7ee1cd27356822a` 已推送 `my-gmx-pr`，同一 PR #3258 英文正文已更新修复和真实验证结果；远端 head 已核对，仍为 Draft/release。delivery 工作区 clean，提交内容就是此前已通过全部检查的四文件暂存内容，未因提交重跑相同测试。新 head 的 GitHub CI 已启动（Audit/component/root tests 运行中，SDK build 排队），尚不宣称通过。本轮确认 slot 缺陷已修复并发布到 PR，既有前置依赖、LUT、四钱包真实签名落链及有限价 atomic 包大小边界不变。后续签名流程重新规划待单独展开，本次不自行更改安全或审批规则。


参考仓库现场收尾：用户要求妥善处理 review 遗留的 `gmx-api` gitlink 差异。按参考仓库文档的固定 checkout 规则，核对其无本地文件改动、无其他 worktree，且未发现 cwd 位于该目录下的进程后，将该目录 detached 到父仓库已记录的 `b86956df00902e44e0295827d651b206a6153942`。已核验的 `cf9fe279ac1dd5a852783a1e7404e16f92378820` 继续保存在子仓库本地 `main` 分支，可用 `git show main:PATH` 查阅；没有 reset 分支、删除提交或提交父仓库指针升级。此前建议长期保留该未提交差异不符合已有固定 checkout 规则，以本次收尾为准。主仓库与子仓库均已恢复干净状态；本次只是参考源码现场整理，不变更已发布的前端 PR，也不涉及运行服务或消费者升级。


### FESOL-72 新版 WASM 的跨任务兼容验证（2026-11-13）

72 开发分支已集成 56 delivery `b2fdb4c745`，将 SDK 接入目标更新为用户确认的 GMX 自建 `0.11.0-beta.1`。在 72 现场使用用户指定 Phantom 的公开账户，最终 WASM 的创建/修改/取消、显式 unlimited decrease bounds 的 BTC TP/SL 原子组合，以及缺失 user/position 准备，共八项真实 Mainnet 无签名模拟成功；详见 [FESOL-72](FESOL-72.md) 的源码 hash、slot、结果和边界。finite-bound 三单组合仍需 1255 bytes 被拒，两张表仍可变且未受信。此证据属于 72 的开发组合，不代表 56 原分支/PR 已升级 pin、已签名落链或已完成四钱包验收；未修改 56 业务现场。

## FESOL-52 共享 Provider 关联接入（2026-11-13）

用户授权的52依赖整合覆盖本需求。原始52 head `258e4da6ab`的消费、共享SDK传递、确认slot/freshness保护及通知组合统一记录于[依赖审计](../solana-trading-dependencies.md#fesol-52-最新依赖接入2026-11-13)。沿用原development现场，未另起并行实现或覆盖下游扩展。本次不补签名/广播证据，不解除已有外部验收条件。

## 2026-11-13 独立开发切片实施

角色：实现：签名持久化恢复及atomic编码归因。实施、版本、行为证据与剩余边界见[统一记录](../solana-trading-dependencies.md#独立开发切片实施结果2026-11-13)。未进行真实钱包签名/广播，既有外部验收条件未解除。

## 2026-11-13 Draft最新状态核对

角色：交付就绪分析。已有Draft #3258仍为head `11da18dfb7`，恢复补丁已包含，无遗漏业务提交。最新Component workflow `43408278858`失败日志已核实为报告发布/评论403，报告All tests passed；其余检查及新release基线影响见[Draft核对](../solana-trading-dependencies.md#draft交付就绪核对2026-11-13)。未修改业务/PR，未将主网验收等待当作Draft提交前置。


## 2026-11-14 独立推进收尾

最终CI、19交付组合的原生Chrome未连接钱包回归与56固定WASM原子体积归因已完成，详见[三项收尾](../solana-trading-dependencies.md#独立推进三项收尾2026-11-14)。四PR关键代码检查通过；组件报告403，56另有1 flaky重试通过。未确认需新增业务修复的问题，HEAD未变。原子组合仍1255/1232 bytes，假设单表1221不代表真实LUT可用。71/112及真实钱包验收未解除；72版本已由用户确认。既有Draft正文已更新，未转正式review。

## 上游接续实施（2026-11-20）

本轮参与角色：Kenny 自有需求上游接续、冲突修复与组合验证。详见[本轮实施证据](../solana-trading-dependencies.md#五需求上游接续实施2026-11-20)。先在原开发线实现，精确接续现有交付PR；未修改Linear状态或代发协作消息。


## 五需求前置接续与最新 playground（2026-11-22）

原TRD-72开发线签名merge `fac83d15bd`（包含 `0891747ffc` 原生SOL/WSOL原子TP/SL修复及正式release），开发 `c92c296f59`；交付从999b安全fast-forward到现有上游fac。开发完整前端3509 passed/1 skipped、SDK与app/landing types通过；实际交付101项Solana测试、SDK和types通过。源码匹配，原Lighthouse与pending保护保留。已推送个人开发线、更新原3315正文，不改变Ready状态。

余额3195最终tree与原接入版完全相同，不重复搬运；77固定WASM不变。详细共同证据与外部验收边界见[本轮依赖审计](../solana-trading-dependencies.md#前置接续与-playground-更新2026-11-22已部署)。本轮未修改他人PR/Linear，未签名广播交易；部署成功不扩大真实钱包/原子TP-SL/金融参考/负载验收。

2026-12-15 对 release Draft [#3463](https://github.com/gmx-io/gmx-interface/pull/3463) 固定 head `839bee3125` 深度复审，结论需修改。R04 已确认签名仍等待账户刷新，R08 证实自动恢复旧包 SOL 准备可把当前 TradeBox Pay 切为 WSOL，R09 证实该准备分支清原记录时未触发账户同步。原堆叠 CI 缺口 R06 已关闭。9 个定向文件 242 项通过，真实钱包仍待验收。见[更新后的问题表](../pr-3463-review-findings.md#release-交付分支深度复审2026-12-15)。

2026-12-15 继续复核 #3463 的维护性。R10 统一 Size 的冻结初值，R11 合并 UI 测试的两次 lease 包装，R12 减少自动查证对手动提交参数的依赖。R02 补证 acquire 与 RPC 之间签名替换后，同会话会重复读取新签名。临时原型分别通过 36 项和 81 项，业务分支无修改。见[维护性专项](../pr-3463-review-findings.md#维护性与精简复审2026-12-15)。

2026-12-15 补审 release Draft #3463 的最终消费者。同一 head `839bee3125` 新证实 R13（过期复查已观察到 confirmed，自动恢复仍留 pending）、R14（自动清过期记录后通知无原签名链接）、R15（旧签名后台结果主动关闭其他 toast）。既有 R02、R04、R08–R12 各用原编号。固定 head 的四个定向文件 81 项通过，包括三个刻意复现问题的临时探针。保留真实钱包恢复验收缺口。见[问题记录表与补审证据](../pr-3463-review-findings.md#最终消费者补审2026-12-15)。

2026-12-15 完成 TRD-72 的 [#3463](https://github.com/gmx-io/gmx-interface/pull/3463) 逐项修复评估。R02、R05、R08–R16 已实施，R01、R03、R06、R07 沿用既有决策。R04 暂缓以保留交易恢复和账户刷新之间的下单保护。签名提交、逐项真实性、影响、成本及验证边界见 [R01–R16 实施记录](../pr-3463-review-findings.md#r01r16-逐项实施判断)。
