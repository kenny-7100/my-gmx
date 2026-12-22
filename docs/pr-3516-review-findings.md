# PR #3516 / TRD-429 深度自检与统一问题表

## 当前结论与审查边界

**R001 修复接续：** 用户随后授权实施；development `b6495d996c` 已精确转入同一 PR 的 delivery `3069a9c5fd`，两侧 tree 均为 `b93886d498abf3384af1cffd7b00ea98e9233894`。下文首轮/第二轮的“需修改”保留为历史判断；最新处理状态以文末修复复审为准，部署浏览器验收不沿用旧预览。

2026-12-22，只读审查 [PR #3516](https://github.com/gmx-io/gmx-interface/pull/3516) / [TRD-429](https://linear.app/gmx-io/issue/TRD-429)。风险 T2：改动共享开仓报价和校验优先级，会影响输入回填、报价展示与未签名订单生成；未修改 SDK、API、sender、生产开关或协议。当前结论为 **需修改（NEEDS CHANGES）**：R001 已在真实 TradeBox 组件的受控 fixture 中复现，建议先补齐主动清空的语义再复审。没有证据表明存在自动提交或资金损失。

本轮不修改业务代码，不发 GitHub / Linear 评论，不改变 PR 状态、reviewer 或部署。全部发现和排除结论按本表接续；同根反例回填原 ID，不因另一侧输入、另一方向或另一个验证层重新编号。历史 QA 来源及部署验收详见 [TRD-383](issues/TRD-383.md)，当前需求接续见 [TRD-429](issues/TRD-429.md)。

- head：`563e7431578610105226ef0e8b6227b6e63715f5`；tree `54a7daaa6a2df5ccf3297df5dd2b0a3e275ce507`。开发线最终 tree 相同。三个交付 commit 均为有效 GPG 签名，保留原拆分与顺序。
- GitHub baseRefOid：`ed223fde589db8d5c9911259b0540ab6631202b8`；另行 fetch 核对最新 `origin/release@7ab7fe7e8d1a57d2d1bc21c59f6b1fbef039171f`。不把旧 base 字段当作最新 release。
- 自有 diff：8 文件，149 增、5 删，5 个源文件及 3 个测试文件；无工作流、需求文档、依赖或 SDK 产物混入。
- 与最新 release 的只读合并预演无冲突，候选 tree `a4dd2d50a99d42cbe515bd508efac2502a692357`。已检查新增 Express 校验与本次限价 guard 的组合；候选组合的运行结果见下方验证记录。
- Linear：Kenny / Trading / Cycle 3 / In Review。需求包含原 QA 第 1、3 项；第 2 项网络费由 [TRD-420](https://linear.app/gmx-io/issue/TRD-420) / [#3520](https://github.com/gmx-io/gmx-interface/pull/3520) 负责。
- 审查开始时本 PR 无人工 review / inline comments；有 CI 和部署机器人信息。已有自动 CI 的 lint/type/tests、SDK publish parity、组件测试及回归类型/单测成功；重复的 skipped run 不计作通过。PR 已按此前授权处于 Ready for review，本轮结论不会自动改变其状态。

## 统一去重问题表

| ID | 类别 / 优先级 | 触发、证据和影响 | 归因与最小处理 | 当前状态 / 关闭条件 |
| --- | --- | --- | --- | --- |
| R001 | 已证实交互缺陷 / P2 中 | 杠杆联动开启，有效限价已有 Pay/Size → 改为方向无效限价 → 清空 Pay。Pay 为空而旧 Size 留存；仅 focus 旧 Size，再恢复有效价格，Pay 被重新计算为非零。真实 TradeBox fixture 中 `0.03 / 119.40 → 无效价 → 空 / 119.40 → focus Size → 有效价 → 0.033172966749631439 / 119.40`。有效价格下清空 Pay，双方均为空；对称清空 Size 后 focus Pay 再恢复价格，Size 从空复活到 `107.98`。输入主动清空意图会被陈旧派生值恢复，未证明自动提交。 | 本 PR 在 [报价 factory](https://github.com/gmx-io/gmx-interface/blob/563e743157/src/context/SyntheticsStateContext/selectors/tradeSelectors.ts#L305) 对全部方向无效限价返回 undefined；既有 [TradeBox 回填 effect](https://github.com/gmx-io/gmx-interface/blob/563e743157/src/components/TradeBox/TradeBox.tsx#L785) 只有有 quote 才同步另一侧，[focus handler](https://github.com/gmx-io/gmx-interface/blob/563e743157/src/components/TradeboxMarginFields/TradeboxMarginFields.tsx#L356) 又能改变计算来源。是新 guard 与既有 owner 的交互，不是 SDK 算术或输入组件自行造值。最小方向：在现有输入 owner 明确处理主动清空，保留非空输入在暂时报价缺失时的保护；不要恢复无效 quote、假造零 quote 或另建镜像状态。 | **已实施修复，部署复验待补。** 同一 ID 覆盖 Pay/Size 对称清空，不再拆“缺测试”一条。见文末 `3069a9c5fd` 的修复与真实组件回归证据；保留此前失败序列供追踪。 |
| R002 | 历史 QA / 已修复 | 原 QA 的错误方向限价把 Size 清空，且第一次修复后顶层显示 `Unable to calculate this order` 遮盖具体方向提示。两个阶段是本需求输入/错误链的历史，不能把旧部署现象当当前新增缺陷。 | `502af56090` 阻断无效 quote 回填；`563e743157` 允许既有 field validation 提供上下方向提示。底层 validation 测试不能代替最终 selector，曾发生的遗漏用于本轮消费者追踪。 | **当前 head 已修复。** Long/Short、直接/路由支付部署验收及本轮最终 selector / unsigned payload 矩阵通过；R001 是主动清空的新边界，不重开原 QA 的全量结论。 |
| R003 | 历史 QA / 已修复 | Solana Long/Short 帮助说明展示不支持的 Stop Market。 | `d82e599e59` 在 [TradeInfoIcon](https://github.com/gmx-io/gmx-interface/blob/563e743157/src/components/TradeInfoIcon/TradeInfoIcon.tsx#L37) 使用既有 `getNetworkFeatures(networkId).stopMarket`，与订单标签共用能力源；未新增 ABTest。 | **当前 head 已修复。** 固定预览 Long/Short 均无 Stop Market/TWAP；EVM 保留依据配置及共享渲染分支，EVM 真实钱包验收未执行。 |
| R004 | 已知集成交付跟进 / 非新增源代码缺陷 | [QA 组合 #3469](https://github.com/gmx-io/gmx-interface/pull/3469) 的 `5211bb60449a3dad46313c9fe7d6d439d6bf4dcc` 包含 `d82e599e59`，尚不包含最终 `563e743157`。组合环境可能仍见通用错误。 | 用 ancestor 检查确认，属于组合版本未同步；与 R002 同根行为，保留独立集成跟进，避免误称本 PR 修复失效或再实现一次。与此前 Divhead 要求同步最新支付修订并刷新 QA 组合的历史经验一致。 | **代码集成已完成，部署/浏览器复验待补。** 用户授权后 QA #3469 更新为 `92f6436956`，包含来源 `63ba960818` 的全部补丁；5 文件 25 项组合定向回归通过，详见文末。 |
| R005 | 可选维护性精简 / P3 非阻塞 | 两个新增 selector spec 都用同一 ETH market/state factory 验证限价场景；默认 token 与显式 ETH_TOKEN 相同。报价与最终错误断言应保留，但 imports、fixture 和场景组织无需分两份。原 34+30 行可合为格式化后 47 行、一个本地 factory 的场景表，候选 1 项测试通过，保留原 60/1000 Pay、Long/Short、gmsol/EVM、原错误价格、空/等号/有效恢复与 Market。 | 合并到 tradeboxSelectors 所属 __tests__，保留两个 selector 的直接断言，不抽全局 fixture 或新框架；底层 validation 测试继续保护独立合同。收益是场景与 fixture 一个维护点，不是按行数删除保护。 | **新增建议，未实施、不阻塞。** 组合分支确实存在，不能仅按 spec/it 数宣称强制违规。验证及取舍见本轮维护性复审。 |
| R006 | 独立继承缺陷 / Market graph Solana 适配 | 用户截图与 Kenny Chrome 当前 QA 页面均显示 Market graph 区域错误。原生 DevTools console 明确为 `TypeError: Cannot read properties of undefined (reading symbol)`，堆栈 `DebugMarketGraph-DAz9U7Ms.js:1:4156` / Array.map，随后被 ErrorBoundary 捕获。源码用 `getTokensMap(selectChainId)` 的 EVM SDK token map，再以当前 Solana from/to/route mint 直接取 `.symbol`，缺失 token 即崩溃（169/185/206 行）。 | QA head `92f6436956` 的 DebugMarketGraph/Chart 相对 release 没有 diff；不是 R001 或最终价格提示补丁引入。应独立处理 debug graph 的支持范围或接入当前网络真实 token/routing 数据，不能只给 symbol 空字符串掩盖错误路由。 | **新增定位，未修复，不归 #3516 AC。** 现场未取得不可变 build SHA，不把 branch URL 当 head 身份；已读运行堆栈并核对源码。未刷新/清缓存、改变 flag、签名或交易。切 Price 可避开此 debug tab；刷新仍可能恢复持久化 chart-tab。 |
| C001 | 候选已排除 | “共享 factory 破坏已有订单编辑”。 | 全局调用检索：factory 用于 TradeBox 主报价、其 nextPositionValues 和候选池费用探测；订单编辑有自己的报价链，不消费该新增 guard。 | 无当前证据，不报缺陷。 |
| C002 | 候选已排除 / 继承边界 | “限价等于 mark 也被禁止”“Long/Short 取价不一致”“StopMarket 会绕过 guard”。 | helper 用严格大于/小于，实际 Long max / Short min，与既有 validation 一致；spread/equality 定向验证。factory 限 `TradeMode.Limit`；`isLimit` 虽包含 StopMarket，但 Solana 功能不支持、模式规范化及 action 拒绝仍在，不把假设未来开放作为当前 bug。 | 不新增协议政策；当前 guard 不改等号、零/空值及 EVM 既有语义。 |
| C003 | 候选已排除 / 范围归属 | “网络费缺失”“应开放/关闭 Solana 总 ABTest”。 | 网络费属 TRD-420/#3520；本需求未包含总开关/生产发布策略，也未改配置。 | 不作为 #3516 新发现，不扩大本轮验收。 |
| C004 | 品味审查 / 不构成问题 | “三处 guard 重复”“测试应按行数压缩”“tooltip 应再加一个 prop”。 | 三层分别拥有 quote 可用性、通用错误优先级及字段错误，复用同一比较 helper；直接删除会恢复不同层面的失败。3 个测试 seam 各有不同消费者，不能机械按数量去掉。tooltip 复用现有 network feature，与唯一当前 JSX 消费者的上下文一致；没有必要额外状态/新配置/SDK 包装。 | 无具证据的强制生产代码简化项；本轮语义反例见下方。测试 fixture 的具体整合另记 R005，与直接删掉测试层级区分，不把个人偏好报成缺陷。 |

## R001 的反例与证据限制

定位链为 `input change / focus → tradebox state → makeSelectIncreasePositionAmounts → TradeBox.updateInputAmounts → DOM input`。当前 guard 把报价缺失用作保留输入的信号，但主动清空同样没有 quote；回填 effect 不再清另一侧。另一侧 focus 重新成为计算来源，于价格恢复时重算原本已清空的一侧。这与 RL-04 的“不可用不等于零”相邻，但不能用“始终保留旧值”替代用户清空语义。

本轮使用现有 `TradeBoxStory`、真实 TradeBox/输入 handler/effect/selector/SDK 数学，构造 routed 付款、USD Size、`tradeMath=gmsol` 的 ETH fixture；仅 mock CT 所需钱包/事件和网络副作用，不 mock 报价结果。它证明组件状态交互可达，**不是生产 Solana 地址/余额/RPC 的端到端复现**。测试没有真实签名、广播或创建订单。DOM teardown 出现 happy-dom fetch AbortError，发生于断言通过之后，独立记为 harness 噪音；不能据此称浏览器运行完全无异常或业务发送失败。

最小复核步骤：开启杠杆联动，在有效限价输入非零 Pay，等待 Size 派生；将 Long 限价改到 mark 上方（Short 对称在下方），主动清空 Pay；检查 Size 是否同时清空，再 focus Size 并恢复有效限价。期望清空意图保留，不能因为 focus 和价格变化重新引入旧派生订单金额。未改变当前真实钱包或预览数据。

## Review ledger：经验必须落到消费者

| 经验 / invariant | 当前触发路径 | 最终消费者或外部效果 | 证据与结论 |
| --- | --- | --- | --- |
| RL-04：quote unavailable ≠ 有效零值，用户编辑意图不能被旧派生值覆盖 | 价格有效→无效→主动清空→focus 另一侧→有效 | TradeBox 两侧实际 DOM input | **需修改**，R001；原价格错误不清空输入的保护成立，主动清空边界被证伪。 |
| RL-03/05：底层 helper 正确不代表最终入口正确 | quote absent → generic error → field validation → order error / button prerequisites | 最终 trade-type error 与 primary unsigned order；按钮仍保留公共/钱包/版本优先级 | **已保护**：Long/Short 反复无效/有效，focus 两侧、杠杆开/关、spread、跨 mark tick 均直接断言最终 selector；无效 quote 与 unsigned primary 都 undefined，恢复后有效。不是只断言 helper。 |
| RL-03：Solana 限制不能损坏共享 EVM | tradeMath 与订单模式分支，空值、等号 | EVM 原 quote / validation；Market quote | **已保护至源码和离线测试层**：永久回归包含 EVM 对照与 Market、空/等号；本轮附加矩阵覆盖 Market 和 spread。无 EVM 实资浏览器结论。 |
| RL-01/07：复用能力 owner，别只藏文案却另开动作入口 | networkId → getNetworkFeatures → Long/Short help / tabs → action guards | 帮助说明及受支持订单类型 | **已保护至本次范围**：唯一 JSX caller 与切网上下文核对，既有 Solana StopMarket false / EVM true；固定预览 Long/Short help 验收。没有开放 unsupported sender。 |
| Divhead 对 #3466 的范围、费用与组合版本意见 | 本 PR diff → release 已合入支付能力 → QA 组合 | 路由付款、费用显示、最终测试目标 | **组合未闭合**，R004；未混入 workflow/旧文档，未修改费用 mint 解析或 MarketSwap tracking，不把上游 fee bug 重报给本 PR。 |

未新增缓存、polling、持久 pending 或多步 sender；本轮没有把其他需求的 slot/重发/部分成功全矩阵机械套为门禁。对价格刷新则实际覆盖同一 trigger 随 mark 跨界失效与恢复，断言最终 quote、error 和 unsigned eligibility。

## 消费者与转换审查

| 受影响消费者 | undefined quote 时处理与恢复 | 证据等级 |
| --- | --- | --- |
| TradeBox 输入回填、Margin/Size 字段、USD/token 展示 | 不进行派生回填；保留非空输入，但主动清空有 R001。Size 的 USD 显示由现有转换 owner 维护 | 真实组件受控反例；原部署 USD Size 验收；未遍历全部显示单位组合 |
| nextPositionValues、AdvancedDisplayRows、liquidation/leverage preview | 可选 quote / next values，不用陈旧 quote 构造下一仓位；价格恢复后重新计算 | 逐消费者源码；主 selector 恢复矩阵 |
| available market options / related pool stats / pool warnings / liquidity | 缺 size 时退到现有“没有可用金额报价”的池流动性/费用展示；有 quote 后恢复金额相关探测。无新增自动提交 owner | 全部直接读取方源码；真实 DOGE 两池固定预览验收复用；不是全池压力测试 |
| primary order、transactions、min collateral output | quote 必需；undefined 会阻断 unsigned primary；gmsol minCollateralOutput 既有策略未改 | 真实最终 selector 矩阵；原 route/PnL 定向测试 |
| sidecar sizing / mock position | quote absent 时不构造 mock position；既有仓位和已填 sidecar 数据不是本 PR 新 state。Solana limit attached TP/SL 另有延期范围 | 源码与既有需求边界；未做新多订单签名验收 |
| acceptable price impact defaults/customization | quote 缺失时不跟随新建议；已有 tradebox changes 重置及恢复 owner 保留 | 源码，未新增绕过阈值保护 |
| manual size slider / Max / USDG conversion hooks | 可选 quote/fallback 分支逐一核对；新增 guard 不直接更改 Max 或 conversion sender。EVM USDG 不进入 gmsol guard | 源码，杠杆开/关 selector 矩阵；未覆盖 Solana 全部 slider 拖动手势 |
| tooltip | Long/Short 共享同一 network feature；Swap、position-seller 既有说明分支不因 stopMarket 增加而开放动作 | 源码及原固定预览，切网后 live 重新读取 networkId；无钱包交易 |

## 验证记录与剩余边界

已复用同一 head 的交付证据：5 文件 127 项定向用例、App/Landing 类型检查、改动 lint/格式/diff 成功；原固定预览 `d3593b65` 对 SOL 路由 Long/Short 两 DOGE 池、USDC 直接 Long、无效→有效恢复、Long/Short 帮助通过。原临时 `required-ui-version=2.3` 覆盖已删除，重新加载恢复过期阻断；没有带入 PR。已删除的覆盖不说明过期预览自动可发生产。

本轮新执行：

- `trd429Matrix.scratch.spec.ts`：1 个定向测试，真实 selectors / SDK 数学，32 个无效/有效循环样本，加 Long/Short × Pay/Size focus × 杠杆开关、bid/ask spread、等号、mark tick 及 Market 对照；无效时 primary unsigned order undefined，恢复时 OrderType=3。通过。
- `trd429Full.scratch.spec.tsx`：真实组件输入反例；本表记录的 pass 指“确认了当前错误行为”，不表示回归期望已满足。有效清空对照双方为空；对称清 Size、focus Pay、恢复价格后 Size 变为 `107.98`。在 head 与最新 release 候选组合均复现。
- 最新 release 候选 tree 在独立临时源码目录执行 **7 文件 120 项通过**：上述两项临时探针、永久 `solanaLimitPrice.spec.ts`、`invalidLimitError.spec.ts`、`validation.spec.ts`、`limitIncreaseSizeDrivenSwap.spec.ts`、`limitIncreaseFreshPosition.spec.ts`。不是全量，也不包含上一阶段 127 项的所有文件。断言通过后同样出现 happy-dom fetch teardown AbortError。准备过程曾因 Git 元数据、外部 symlink 的 worker 路径及 SDK 子目录依赖缺失而零用例退出；补齐隔离环境后实际执行成功，前面的零用例不算通过。

未运行主动全量；已有自动 CI 可复用。没有重新做生产构建、真实钱包签名、交易广播、keeper 成交或 funded EVM/主网验收。新增反例尚未在 Kenny Chrome 的真实 Solana mint 上手工重放，故资金/交易后果不外推。最终 release 组合不等于生产部署，QA 组合还存在 R004。

## 证据归档与 reviewer map

本机临时证据归档在 `/tmp/trd429-review-evidence-20261222/`：两份 scratch spec、组件状态 JSON、selector 矩阵 JSON、head/合并组合日志与 ownership 报告。业务 worktree 的临时 spec 已移除；这份 Markdown 中保留了继续处理所需的输入序列、数值、源码位置、断言范围与局限，不依赖临时路径永久存在。测试未交付到业务 PR，不把确认错误行为的探针作为未来回归测试直接保留。

Ownership 工具以 release `7ab7fe7e8d`、90 天 1471 个 commit 核对现有区域；CODEOWNERS 为 GMX Interface Devs。若后续安排人工 review，可优先请熟悉 validation/selectors 的 Qwinn，以及有支付/组合 review 上下文的 Divhead；tooltip 历史 owner 为 xhiroz。它们是协作建议，本轮未请求 reviewer。重叠 PR 中 #3512 同触 tooltip 但为 TWAP 文案，#3520 为网络费；不因路径重叠就宣称存在冲突，也不等待无关 PR 才修 R001。

结束时再次查询：PR head、远端 delivery 与 release 均未变化；PR 仍 Open / Ready，无人工 review。此结论只绑定上述版本，后续 head/release/需求变化按受影响部分增量复审。

## 后续复审入口

先处理 R001；保留原三提交和有效保护，不因它推翻已通过的 R002/R003，也不把 R004 误当源代码再修一遍。修复后在原开发线及登记 delivery 检查 delta、主动清空×focus×价格恢复、Long/Short 原保护与 unsigned primary 阻断，更新本表状态。若实现只改变输入 owner，无需重跑整个 Solana 发布矩阵。此表是统一问题源，不再平行建立第二套同 PR 记录。

## 第二轮维护性复审（2026-12-22）

按 Kenny 新目标聚焦可维护性、架构、复用和品味，接续同表。开始重新核对 Linear 完整 AC、PR 正文/diff/review 与远端 release：仍为 head `563e743157` / release `7ab7fe7e8d`，没有新增业务 diff 或人工 review。复用上一轮的 tree、合并组合、签名、CI、ownership 和消费者证据，不重跑整套功能验收。当前仍为 **需修改**，原因是既有 R001；本轮新增 **R005 一项非阻塞维护建议**，没有新增已证实的生产架构/规范阻塞项。

### 最小充分设计对照

| 简化方向 | 实际 owner / 契约证据 | 决定与问题归属 |
| --- | --- | --- |
| 合并两个 selector spec，保留关键断言 | 都是 ETH market；默认 Pay=1000 与显式 Pay=60 可在一个现有 factory 参数化 | **可行、可选，R005**。场景表格式化后 47 行，原两文件 64 行；无新 provider/mock。保留 quote 和最终错误两层断言，不删除低层保护 |
| 删除 outer unavailable fallback，全部交 getIncreaseError | 真实 gmsol overflow 使 quote undefined；最终 selector 给 `Unable to calculate this order`，相同缺报价字段进入原 getIncreaseError 给 `Enter an amount` | **拒绝直接删除，C004**。若要完全集中错误顺序，需显式携带 quote 状态，并重新核对 increase/decrease、missing-field、closing-pool 优先级；当前没有证明这比小分支更简单 |
| 把原完整价格校验一律移到 amount 前，删除新 Solana 分支 | 晚期 thresholdType 来自 quote，当前 guard 正是让 quote 缺失；EVM 空金额+方向错误价实际先返回 `Enter an amount` | **拒绝全局移动，C004**。不能为删分支改变明确要求保留的 EVM 顺序，也不能假设缺 quote 时仍有 thresholdType |
| 直接复用已有 getPositionOrderError | 真实编辑 validator 在 trigger=mark 时拒绝 Long/Short，新建 helper 允许等号；编辑还含 unchanged order、金额、类型、杠杆、保证金规则 | **合同不同，C002 补证**。不能让新建报价依赖编辑订单对象或构造模拟订单参数。getTriggerDecreaseOrderType 只分类减仓类型，getTriggerDecreaseMarkPriceError 也不是开仓校验 |
| 为三层调用再加 service、状态镜像或完整 error enum 流程 | 当前 pure helper 统一比较；factory 显式接参，不依赖 TradeBox 状态，供主报价、候选池和 next values 使用；错误留现有 validation | **无当前必要，C004**。三次调用同一函数不等于三份算法。新增通用 pipeline 会扩大本次修复；单为命名把 common.ts 函数搬到 prices.ts 也没有已证维护收益 |
| tooltip 传 isStopMarketAvailable prop，或重构 Long/Short 整段 JSX | 唯一 JSX caller 在当前 network 上下文，读取同一 feature owner，无独立配置/状态。isTwapAvailable 还承载调用方业务能力，不能机械类比 | **现状合理，C004**。prop 方案可成立，但要扩组件合同与 caller；没有证据要求迁移。两段 JSX 是继承布局，不为新增条件建设配置驱动渲染器 |
| 用最后好报价或独立输入快照修 R001 | 缺 quote 表示当前不可用；旧 quote 参与订单构造会混入旧事实。已有字段 handler/setter 就是输入 owner | **不新增镜像状态，沿 R001**。后续在原 owner 处理主动清空并区分联动/独立输入。本轮只定位，没有已验收补丁，不预估必然删行量 |

### 经验应用与反证

| 规范 / 经验 | 当前触发路径 | 最终消费者 | 证据与结论 |
| --- | --- | --- | --- |
| RL-01 / TRD-116 Divhead：真实 owner、输入与失败语义决定复用，不凭名称或删行数 | 新建/编辑价格校验、outer fallback / field validation | 报价资格、最终错误 | 编辑等号、EVM 优先级和真实 overflow 反例通过；排除改变合同的简化 |
| RL-01 / #3463：回归去重保留独有初始化和行为 | 两个 selector spec 相同 fixture 与恢复步骤 | quote 和最终错误 | R005 同时断言两层、保留两种 Pay 与原价格集合，1 项临时 test 通过；旧 failure-red 证据沿用，不冒充本轮重新 mutation |
| RL-04 / #3463：清空不能恢复默认值，不维护第二份输入事实 | R001 input → quote unavailable → focus 切来源 | DOM 输入、unsigned eligibility | 复用上轮反例，现有 setter 可承接处理，不增加上一有效 Size store；修复仍待实施 |
| RL-01 / #3337：规范作用于实际交付结构，不按 class/helper 数评分 | pure helper、context 组合、tooltip config | 共享报价与 UI | 没有新增可变状态，不要求 class；没有新增 lib→domain 或 SDK→UI 倒流，不为单函数加目录/转发层；继承且未扩大的依赖不当新缺陷 |
| Divhead #3466：业务与 workflow/知识拆开，组合含最终版本 | 本 PR 8 文件及 release 已有支付流程 | delivery / QA 组合 | 无依赖、工作流或 SDK 混入；R004 不因本轮维护性判断而关闭 |

本轮在原 head 的 delivery 执行两个 scratch spec：整合候选 **1 项通过**；合同反例 **3 项通过**（Long/Short 编辑等号、真实 overflow 最终错误 vs 字段错误、EVM 空金额优先级）。使用真实 helper/selector/SDK 数学及已有 fixture，没有 mock 配置、报价或 codec。47 行候选只支持测试组织精简，不证明性能提升、生产代码已减少、R001 已修复或形式化等价。没有新 source diff，不重复全量、构建或浏览器。

R005 的取舍：47 行候选把组合集中在一个 test，失败诊断粒度弱于原 it.each，不能据此认定它在所有维度更好。若实施，可在同文件保留两种行为测试名称、只共用 fixture；不要求照搬候选或达到 47 行。当前生产变更本身已较小，没有找到可在保留全部合同的同时安全大幅压缩它的证据。

临时证据接续于本机 `/tmp/trd429-review-evidence-20261222/maintainability/`；临时测试归档并移除，业务 checkout 恢复 clean。结束核对 head/release 未变。后续优先解决 R001；R005 可在相关测试整理时处理，不应先建设通用校验框架或大改 tooltip。

## R001 授权修复与复审（2026-12-22）

用户授权在当前 PR 实施 R001。先在已有 development 提交 `b6495d996c`，再签名 cherry-pick 为 delivery `3069a9c5fd`，没有重建/聚合原三个提交。最终两侧 tree 同为 `b93886d498abf3384af1cffd7b00ea98e9233894`；四个交付提交均 GPG 验证通过。与已 fetch 的 release `7ab7fe7e8d` 合并预演无冲突，候选 tree `df6df3e7ebfb34d0699ae488f32f8d835c7ef247`；此候选本轮未另建运行目录，不冒充已执行组合测试。

实现仅改 `TradeboxMarginFields` 的两个现有输入 handler：用户主动输入空字符串，且杠杆联动开启时，同步清空另一侧；独立输入不开启该操作。清空不依赖 quote 的存在，不恢复无效 quote、不增加上次报价/输入快照、不改 SDK、API、价格比较、方向提示或订单构造。回填仍由原 TradeBox owner 处理。共享 EVM 采用相同显式清空语义，正常有效报价下的对照通过；百分比 slider、Max 和程序化字段 setter 不会因此被当作手动清空。

新增一个 `TradeBoxLimitInputClear.spec.tsx` 回归文件、两个表驱动用例，使用现有 TradeBoxStory、真实 DOM handler/effect/selector 和 SDK 数学。覆盖 routed Long / direct Short、USD/token Size、两侧清空、focus 另一侧、无效→有效价格及联动/独立输入。将新增 handler 临时移除后，联动用例因旧 Size 留存而精确失败，独立对照仍通过；恢复后两个用例通过。最初尝试用 Long-only routed fixture 直接切 Short 时缺少可报价的初始化条件，后来改用已有 direct-pay seed 和有效金额，不以那次 setup 失败当作产品缺陷，也未将为排查暂改的 story 带入提交。

验证证据：

- development：7 文件 49 项定向测试通过，其中包括临时 EVM 有效价格表单对照；其余覆盖新 GMSOL 回归、输入同步、manual slider、Size 转换和原限价报价/错误 selector。EVM 对照与其他 scratch 已归档移除。
- delivery：实际执行新表单回归及两份既有 selector spec，3 文件 5 项通过。两边源码/SDK/依赖和 Vite 配置一致，复用 development 的相邻回归结果，不把其余 44 项称为 delivery 重跑。
- App `tsc --noEmit`、变更文件 ESLint/Prettier 和 diff check 通过。一次 tsc 正在收集 scratch 时将其移除，产生 TS6053；保留最终文件集后重跑通过，未隐藏该环境失误。未重建未变化的 SDK，也未声称具备新的 SDK receipt 或生产构建证据。
- full-form 测试仍有既有 happy-dom fetch teardown AbortError，个别网络拒绝/React 警告，断言与退出码通过；没有通过静默 console 或取消断言掩盖，不扩大为真实 Solana 地址/RPC/钱包验收。

当前源代码 **可交人工 review**，R001 状态为“已实施且定向回归通过，部署浏览器复验待补”。此前 `563e743` 的页面验收不能覆盖新 handler。R004 的 QA 组合未同步、R005 的可选测试整合保持原状态；本次授权仅更新同一 PR，未发布评论、修改 Linear、请求 reviewer、合并或手工部署。


## QA 组合补齐与 CI 用例拆分（2026-12-22）

用户要求更新 QA 集成。实时 #3469 仍为 `5211bb6044`，干净工作区与远端一致；以签名 merge `76cd3b9d91` 合入 #3516 `3069a9c5fd`，无冲突，保留 Trades 及 release 的已有成果。核对来源 #3516 CI 时发现 full-form 的两个聚合用例在默认5秒超时，470文件通过、仅新文件2项超时，不能继续称当前CI绿色。未提高timeout、削减断言或重跑全量；回原development将Long/Short×USD/token×联动/独立拆成8个独立表驱动场景。development `63c5ab2af7` → 签名delivery `63ba960818` → QA签名merge `92f6436956`。原两个PR分别更新，未只在QA留补丁。

拆分后development/实际delivery各8项通过；最终QA目录5文件25项通过，覆盖新表单、原价格quote/error、size-driven route和输入同步；变更source lint/diff通过。两次merge与来源新提交均GPG有效，工作区clean。R004代码集成已完成；新自动CI和Pages由push触发，当前不声称全绿，也未重跑既有393项或生产build。PR正文注明旧广覆盖基于旧组合。release零份额Solana入口保持原样，没有新增部署配置、钱包、签名或浏览器验收。固定预览需要绑定本次QA head后再验，branch URL本身不证明新构建已生效。


R006 需求/PR检索补证（2026-12-22）：Linear含归档按Solana market graph、DebugMarketGraph、graph crash及debug swap graph检索，GitHub按组件名/Market graph/相邻图表需求查询，未找到直接对应本次崩溃的issue或修复PR。已读取[TRD-85](https://linear.app/gmx-io/issue/TRD-85)正文，范围为Price/Depth，对应已合并[#3223](https://github.com/gmx-io/gmx-interface/pull/3223)，文件不含DebugMarketGraph；[TRD-91](https://linear.app/gmx-io/issue/TRD-91)为Net rate，对应已合并[#3362](https://github.com/gmx-io/gmx-interface/pull/3362)，也未改该组件。相邻Swap[#3377](https://github.com/gmx-io/gmx-interface/pull/3377)同样未改DebugMarketGraph。不能据此把调试图崩溃自动归给Rainer或Sulliven；当前仅原表R006本地记录，没有新建Linear。搜索未命中不是证明所有未索引评论都不存在。


R006 正式跟踪（2026-12-22）：按用户指令新建 [TRD-431 — Support Solana in the Market graph debug view](https://linear.app/gmx-io/issue/TRD-431)，Trading Cycle 4，Feature/Frontend，Todo，负责人待分配。按新增支持表达范围，非TRD-429修复；需求及接续见[TRD-431](issues/TRD-431.md)。此前“没有新建Linear”为历史状态。
