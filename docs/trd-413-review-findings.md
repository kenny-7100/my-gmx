# TRD-413 / #3524 综合自审问题表

**当前结论（2026-12-23）：需修改 / NEEDS CHANGES。** 当前 head `b71461d746`；R01–R04 已修复并复验，不重复报新问题。深审新增 R05（单独 TradeBox 全仓入口缺少有效回归）、R06（PR 验证说明落后于已有实资记录，低优先级）；后续品味专项新增 R07（测试重复断言可净删14行，低优先级、非阻断）；既有 keeper 实际全平证据缺口归 V01 持续跟踪，不计新增代码缺陷。未发现新的已证实产品代码错误。后文 12 月 22 日的 head、Draft 和初审结论是历史记录，最新复审与验证见 12 月 23 日章节。

审查日期：2026-12-22。对象：[Draft PR #3524](https://github.com/gmx-io/gmx-interface/pull/3524)，head `88b5d78e23706336adad03f823ea2014f09f9c97`，base release `bdc90bd99d18ebe53e4f5203249b21cdda25e4b0`。开始与结束版本一致。风险按 T3 处理：订单尺寸语义会进入真实 TP/SL 交易。

按用户截图中的两类 prompt 分两轮执行：第一轮审正确性、需求、失败场景和历史 review 保护；第二轮审品味、规范、架构、简明性、复用与冗余。使用现行融合自检及 frontend dev/review/Solana/tests/architecture/ownership 规范接续，不把历史 prompt 名称当成额外工具执行。合并为同一张问题表，同根不重复计数。初审结论：**需修改 / NEEDS CHANGES**。该阶段仅 review，未修改业务或向外发评论，PR 保持 Draft。后续逐项修复与当前结论见本文末尾。


## 深度复审执行目标（2026-12-23，已完成本轮可执行范围）

用户明确要求对照最新需求，以 gmx-pr-self-review 做当前可完成的最大程度深审，所有问题统一入本表且与 R01–R04 去重。目标 head `b71461d746cfbe69dfefe0a93ffc72a3af0ddf81`，PR base `bdc90bd99d18ebe53e4f5203249b21cdda25e4b0`；当前 release 在结束前另核对，版本定位使用既有 TRD-413 delivery；实际扩展验证在新建的隔离合并预演目录，不改原业务分支。完成条件：刷新 TRD-413/306/408 与 #3524/#3522 讨论；映射创建/附单/编辑/替换/读回/显示至原生编码和程序上限；用最高风险真实消费者反例验证 fixed/full、long/short、TP/SL、仓位变化、未加载/迟到结果及共享 EVM；审查规范/最小结构和测试是否有区分力；逐条保存发现/反证/既有修复状态、明确运行与未运行证据，最终给出 review 就绪结论。禁止用测试数或源码 cap 代替目标部署 keeper 成交；本轮不签名钱包、不广播、不改 Linear/PR、不发布外部 review。不默认全仓测试。


## 问题记录表

| 编号 | 类别 / 优先级 | 触发与实际结果 | 定位 / 归因 | 最小建议与状态 |
| --- | --- | --- | --- | --- |
| R01 | 已证实功能缺陷 / P2 | 旧固定 TP/SL 为当前仓位的 1 倍或 2 倍，触发价不变，用户明确点击 Max。订单计划已变为 MaxUint256，但错误 selector 分别返回 Enter a new amount or price / Enter a new size or price，禁止提交，无法只升级为持续全仓。 | `src/context/SyntheticsStateContext/selectors/orderEditorSelectors.ts:1034–1037` 的 hasSizeChange 仍排除 gmsol。本 PR 在 947–960 接回共享 Max，却未同步下游可提交判定；继承 guard 被本次新行为依赖。 | 让 Solana 的语义尺寸变化也参与 hasSizeChange；复用实际 update size selector。保留真正无变化拒绝，以及 fixed 的 price-only 不改 size。**历史反例；已修复于 ee3154d2eb，2026-12-23 复验通过。** |
| R02 | 已证实展示缺陷 / P2 | full-close 订单存在但 position 不存在时，在 OrdersModal 桌面和移动端显示 `> $1,000,000,000.00`，而非 Full position close。手工平仓后残留订单（autoCancel:false）或 position 暂缺均相关。 | `src/components/OrdersModal/TPSLOrdersList.tsx:250–261` 先走无 position 数值回退，后检查 sentinel。`SyntheticsPage.tsx:300–350,669–680` 可由无匹配 position 的 order 打开弹窗，故入口可达。属于共享继承缺陷，本 PR 扩大持续全仓 sentinel 使用后应覆盖；不是交易金额错误。 | 在无 position 回退之前识别精确全仓 sentinel，使用现有 helper 的可选 position size；保留 finite 回退。覆盖桌面/移动及 position 从有到无。**历史反例；已修复于 e7a668e4e5，2026-12-23 复验通过。** |
| R03 | 有证据的契约/简化问题 / 中 | 新读回 normalizer 识别 u128Max × 10^10；新 API fixture 也构造此值。但官方 API 的 main 和 release 已将原生 u128Max 转为 MaxUint256。当前没有证据证明需要额外兼容的生产者。 | `src/domain/gmsol/orders/orderSize.ts:16–20`、`composeGmsolOrdersInfo.ts:13–16`、`fullPositionClose.spec.ts:38`。真正 owner 为 gmx-api `src/domain/gmsol/orders/orderRecords.ts:55–57,91` 的 toGmxLimit；SDK parser 只是 BigInt(raw.sizeDeltaUsd)。 | 删除无消费者依据的读回归一化及 mapper 调用，fixture 使用真实 API MaxUint256，保留必要的写入 u128Max 转换。若确有旧服务契约，先提供版本/真实输出证据。**已清理于 a81ff27c31；2026-12-23 重读 API 契约一致。未声称正常 API 值曾被破坏。** |
| R04 | 既有可选简化 / Low | toGmsolUpdateParams 对同一 size 转换两次，分别用于校验与返回。 | `src/domain/gmsol/transactions/orderInputs.ts:147,150`；原 release 已两次调用旧转换，非两 PR 合并新增，前轮冗余检查已记录。 | 可计算一次局部 size 复用；无须跨 PR 重构。**已精简于 b71461d746，2026-12-23 复验通过；不重复计数。** |
| R05 | 测试保护缺口 / Medium | 在隔离合并树中仅将单独 TradeBox 的全仓条件改成恒 false，使新全仓 TP/SL 退回固定 USD；10 个相关正式文件 310 项仍全部绿。本轮独立真实消费者探针在共享 batch 尺寸断言失败，恢复代码后通过。当前产品实现正确，但未来撤掉关键转换会重新发生加仓后覆盖不足且该集合发现不了。 | `src/domain/synthetics/orders/tradeboxOrderBatch.ts:68–71`；已有 `buildGmsolCreateSteps.spec.ts:269–280` 只用 40 USD 有限金额，新 fullPositionClose suite 只覆盖 modal、直接 update 和 attached，未覆盖该单独入口。与 R01 的下游提交资格不同，不重复编号。 | **开放，建议补齐后复审。** 优先扩展现有单独 TradeBox it 为 full/finite 表格，断言真实表单 batch→canonical action→native size，保留 EVM 有限值对照；不新增通用 harness。可复用本轮探针。 |
| R06 | PR 验证证据说明过期 / Low | PR 的 Review and QA 仍声称没有新 browser/funded-wallet pass；但相同 b71461d746 的 12 月 22 日指定预览已有用户签名、API 读回及 Max 编辑验证。审查人无法从 PR 区分已完成创建/编辑与尚未完成 keeper 成交。 | 当前 PR body 的 `This draft has not had ... a new browser, funded-wallet, or keeper-execution pass`；对照本地 TRD-413 的实际验收记录。当前 PR 已非 Draft 也是历史文本，非产品缺陷。 | **开放，非代码阻断。** 准确补充预览 head/地址、创建→加仓→刷新、固定/Max/仅改价已验证范围；保留 keeper 真正全平、无 position 残留单实测、fixed 最终执行对照的未完成边界。不扩大为整体验收通过。本轮未擅自改远端正文。 |
| R07 | 可选测试精简 / Low，非阻断 | 新增fullPositionClose.spec.ts中，再次直接验证全仓识别、显示尺寸/无position回退和prepareInitialEntries模式；相同规则已由所属模块utils.spec覆盖。它们夹在API读回与实际update之间，增加跨模块测试维护，未来共享规则变化需同步改多处。 | `src/domain/gmsol/orderActions/__tests__/fullPositionClose.spec.ts:43–54,75`；对应owner为`domain/tpsl/__tests__/utils.spec.ts:25–64,99–147`及`domain/synthetics/sidecarOrders/__tests__/utils.spec.ts:30–41`。不是R05缺少入口回归，也不复报R03/R04。 | **可选开放。** 删5段直接helper断言及无用import，116→102行，保留create原生size、真实API mapper的Max身份、加仓后update、fixed/Max/越界/stale及attached编码。隔离候选6文件126项通过；撤回原生Max转换后精简suite的3项仍失败。只证明本轮核对的保护保留，不宣称所有删除都经穷尽证明。未应用到PR。 |
| V01 | 已有验收证据缺口 / 非新增 | 当前记录未提供本 head 在目标部署“加仓后由 keeper 触发并实际全平”的闭环成交证据；原需求 local fork 及本轮 WASM 编码只能支持实施，不能替代目标部署执行。 | 既有账本和真实页面验收节已记录；本轮重读 TRD-413 仍要求最终效果。 | **持续开放，沿用已有缺口。** 后续在独立授权环境核对目标程序及成交，补 TP/SL、多空和固定单对照；本轮不操作钱包/广播，也未重新读取昨日仓位，不能断言其当前是否仍在。 |

R01 既有测试只覆盖部分金额→Max 并检查 plan；新增直接 makeUpdate(Max) 的测试也绕过 editor error。此次使用真实 editor harness、selector 和 builder，合法输入下 plan 已正确而最终资格错误。R02 使用现有 OrdersModal harness 和真实 TPSLOrdersList 渲染，不用替代组件证明自身正确。两处均未修改生产实现以制造结果。

R03 独立契约证据：官方 gmx-api main `295f55af6754fa3a4b5c7a5d68f51c6cfb62429f`、release `d913ccc35dbb233eaa48fd00971f302f25bf8dfd` 均为 `value === U128_MAX ? MaxUint256 : toGmx(value)`；orderRecords.test.ts:116 与 solanaSdkParsers.test.ts:492–493 也期待最大 u256。只 fetch 核验，未移动本地固定 checkout `ad06a95a514588d45dff36aa457ac6395c6014d9` 或修改 gitlink。这纠正此前“API 返回 scaled u128Max，前端需归一化”的设计假设；此前把读写方向不同直接视为两者都必要，依据不足。没有将官方源码观察扩大成所有线上部署版本证明。

移除 R03 后，写转换若只由 orderInputs 使用，可就近私有定义；这属于局部可读性选择，不以文件数强迫拆合。

## 经验与 invariant 账本

| 经验/规范 | 当前触发路径 | 最终消费者或外部效果 | 证据与结论 |
| --- | --- | --- | --- |
| 提交入口保护，不能只测 payload | Max→update size→hasSizeChange→position order error | 编辑弹窗提交资格 | **已证伪/需修改：R01**，1 倍与 2 倍覆盖旧单均失败。 |
| RL-06 协议单位与 sentinel owner | API orderRecords→SDK BigInt→compose→orderInputs→WASM | 读回身份与原生 u128Max 指令 | 写入编码已保护；读回生产者契约已独立核实，**R03 需简化**。 |
| 显示值不回写存储，fixed 不静默升级 | fixed/full-close→price-only/Max→OrderBatch | 原有有限订单的授权尺寸、stale initial | **已保护**：复用正式编辑/sidecar/EVM 回归及此前真实 WASM 证据；不能由当前100%显示推断持续全仓。R01 是显式升级资格的独立遗漏。 |
| 财务计算使用实际仓位；语义值先于空状态 fallback | full-close→PnL/费用/错误→列表与弹窗 | 金额预览与无 position 展示 | 财务保护通过新定向探针，**R02 展示需修改**；主列表正确不能代表弹窗正确。 |
| 协议源码/编码不等于部署执行 | 原生最大值→程序 cap→keeper | 加仓后真实触发全部平仓 | **未闭合**：本版目标部署与 keeper 执行验收未做；作者既有 fork/live 证据不能替代新版本。 |

审查分别沿数值与单位、交易意图完整传递、上游改动与下游 guard 双向核对、sentinel/finite/未修改语义、多个展示入口追踪。状态覆盖包含 fixed→显式 Max、全仓→价格修改、加仓/缩仓、position 有→无、long/short 与 TP/SL、EVM 共享保护。不是所有排列都做了真实页面或链上执行。

## 验证证据与边界

- 复用同目标此前交付目录 18 文件 477 项定向测试、类型/SDK 构建/生产构建/修改文件 lint 与 format；本轮未重复全量测试或构建。
- 本轮新增临时深度探针 1 项通过：long/short × TP/SL × 1倍/3倍仓位，真实 API MaxUint256 读回、decrease 财务结果与实际尺寸对照、订单错误与剩余 margin 判断。
- 本轮反例 **4 项按预期失败**：R01 两项，R02 桌面/移动两项。失败是目标行为断言，非 import/setup 故障；被过滤的原用例不计通过。
- 运行均使用命令级 `NODE_OPTIONS=--max-old-space-size=8192` 和既有 Vitest 配置。临时测试已备份 `/tmp/explicitMaxUpgradeReview.scratch.spec.tsx`、`/tmp/orphanFullCloseReview.scratch.spec.tsx`、`/tmp/fullCloseDeepReview.scratch.spec.ts` 并从交付目录移除，分支干净，head 不变。失败 JSON 为 `/tmp/trd413-review-max-upgrade.json` 与 `/tmp/trd413-review-orphan.json`；深度探针日志 `/tmp/trd413-deep-review-probes.log`。这些是本机临时复现材料，非持久 CI 覆盖。
- 收尾 GitHub 7 项 checks 全通过，Open/Draft/Mergeable，无 human review。CI 现有覆盖不能推翻上述反例。未发 PR 评论或更改 Linear。
- TRD-412 / #3522 的 248 项组合测试、双向无冲突同 tree 证据沿用[原记录](issues/TRD-412.md#合并预演与验证)，此次不是 #3522 全面 review。R03 是 #3524 内部契约冗余，不是两个 PR 实现重复。
- 未做真实钱包、广播、本版浏览器交互或 keeper 触发执行；没有新增部署二进制对应证明。不把这些证据缺口归为已证实代码错误。

下一步先处理 R01/R02，并收敛 R03；修复后沿原开发线更新同一 PR，定向复验最终 guard、无 position 展示、真实 API 契约及相邻 fixed/EVM 保护，再判断 review 就绪。当前保持 Draft。

## 逐项处置决策与实施（2026-12-22）

用户授权依次判断每项真实性、真实影响、成本风险收益及正确简明方案，值得修复则实施。执行目标登记在 TRD-413 原任务 context；沿原 development 实施，不另建需求线，不修改他人 #3522。

| 顺序 | 真实性与真实影响 | 成本、风险与收益 | 决策及实施 |
| --- | --- | --- | --- |
| R01 | 真实。旧 fixed 为当前仓位的1倍/2倍时，明确 Max 的 plan 已正确，但最终错误 selector 拒绝提交，阻止升级持续全仓。 | 单处 guard 的局部修改，低成本；风险是将真实无变化误放行，需对照既有初始化/fixed/price-only/EVM 测试。收益是使本需求明确升级入口真正可用。 | **修复。** 移除 hasSizeChange 对 gmsol 的排除，继续复用 update size selector 与 !isTwap 保护。扩展既有一个 it，覆盖半仓/恰好覆盖/超额覆盖，断言 plan 和最终 error。开发提交 `1564e57a0d`。 |
| R02 | 真实。无 matching position 的订单可打开 OrdersModal，桌面/移动把全仓标记显示成巨额金额。影响用户理解，未发现改变交易编码。 | 调整已有判断顺序，低成本；共享组件需保留 finite fallback 和 EVM 正常展示，风险低。收益是避免错误金额，并保持全仓身份。 | **修复。** 在无 position 数值 fallback 前调用现有 full-close helper，position size 可选。不新增 UI 状态或文案。一个 table-loop it 覆盖桌面/移动、full/finite 与 position 有→无。开发提交 `b78232685d`。 |
| R03 | 真实存在无依据的兼容分支与失真 fixture；未证明现有正常 API 输出会被它破坏，不夸大成线上故障。API main/release 均已输出 MaxUint256。 | 删除分支与一个仅服务读写转换的小模块，成本低；风险是潜在未登记旧 API，但无该消费者证据，不为假设保留第二契约。收益是单一 owner、真实输入回归和更少维护面。 | **清理。** 删除 read normalizer；mapper恢复直接复制 API 值，fixture用MaxUint256；必要 write helper 收到唯一消费者 orderInputs 内部。开发提交 `7132560769`。 |
| R04 | 重复计算真实存在，无已知用户可见错误。原版已存在，非412/413组合造成。 | 一次局部绑定，极低成本；保持原验证顺序、undefined/零/有限/max 行为，风险极低。收益小但明确，不引入抽象。 | **精简。** 计算一次size，校验与返回复用；不新增测试，用现有输入/编码边界回归。开发提交 `ecec67980d`。 |

所有新提交均显式 GPG 签名并核验为 G。开发工作区干净。本轮没有跳过项，但不将 R03/R04 的维护收益混称为功能故障。

### 反例与修复验证

R01 扩展回归先在旧 guard 上于最终 error 断言失败，再通过修复；开发原生多 project 配置首轮重复运行同一文件，结果按唯一文件计数，不把58次执行说成58个独立用例。R02 新回归先在旧展示顺序上无法找到 Full position close，再在修复后通过。finite格式断言初版忽略了UsdValue的窄空格，修正为美元符号与数值之间允许空白，金额本身未放宽。两处反例日志分别为 `/tmp/trd413-r01-before.log`、`/tmp/trd413-r02-before.log`。

逐项修复后 R01 原文件29项、R02原文件22项通过；R03/R04每次相关2文件26项通过。最终组合在development显式选择 shared project，9个唯一文件152项全部通过（不与逐项结果相加）；涵盖editor、modal、真实API形状的full-close roundtrip、原生输入边界、receive mode、stored withdrawal、position-order errors、orders info、sidecar。日志/JSON `/tmp/trd413-fixes-dev-tests.{log,json}`。最终类型、交付目标验证与PR状态在下方补记，不把旧head成功计为新head通过。

### 修复复审账本

| 经验/规范 | 修复后的路径 | 最终消费者或效果 | 新head结论 |
| --- | --- | --- | --- |
| 同一语义贯穿计划与guard | Max→shared update size→hasSizeChange→error | 旧partial/covering fixed明确升级可提交，未编辑仍拒绝 | **已保护**，扩展原回归与既有初始化/no-change/price-only用例通过。 |
| 空position保持sentinel身份 | TPSLOrdersList先识别full-close，再finite fallback | 桌面/移动有→无仍语义显示，finite仍数值 | **已保护**，旧顺序反例失败，修复后full/finite对照通过。 |
| 生产者单一owner与原生单位 | gmx-api MaxUint256→mapper原样→orderInputs私有写转换 | API形状正确，TP/SL编码u128Max，finite边界不放宽 | **已保护**，官方生产者独立核对、真实输入回归和既有编码边界通过；未新增API部署依赖。 |
| 保留fixed授权与共享EVM | 原始存储size→price-only、receive、withdrawal、sidecar | 不静默迁移，EVM和普通size语义保持 | **已保护**，152项定向集合覆盖相邻消费者；R04只复用同一转换结果。 |
| 部署与keeper事实独立 | 编码→目标程序→keeper成交 | 本版加仓后的真实全平 | **未闭合**，本轮无真实钱包/广播/keeper验收，保持原限制，不算新增代码缺陷。 |

四项处置后未发现本轮范围内仍需修改的代码问题，可进入独立人工review；不表示需求已验收或允许合并。仍保持Draft，不请求reviewer，不修改Linear。建议需求状态继续In Review，未代改。

### 最终交付回读

最终delivery / PR head `b71461d746cfbe69dfefe0a93ffc72a3af0ddf81`，base仍为 `bdc90bd99d18ebe53e4f5203249b21cdda25e4b0`。四个修复commit保持拆分与顺序；delivery分别为R01 `ee3154d2eb`、R02 `e7a668e4e5`、R03 `a81ff27c31`、R04 `b71461d746`，与development逐路径一致，5个PR提交签名均G。开发已推my-gmx，交付已推origin并更新同一#3524正文，Open/Draft/Mergeable，无force push、转Ready、reviewer请求或merge。

交付目录当前head实际完成9文件152项测试、App/Landing类型和生产App/GMSOL构建（94秒）通过；修改路径与开发逐字相同，复用开发修改文件ESLint零warning/Prettier通过结果。日志为 `/tmp/trd413-fixes-delivery-{tests,types,build}.log`，测试JSON同前缀tests.json；开发lint/format日志为 `/tmp/trd413-fixes-dev-{lint,format}.log`。没有重跑全量，本轮未改SDK源码，先前SDK构建/真实WASM编码证据按未变输入复用，不称本轮重跑。

新head的GitHub checks已启动：回读Audit、lint/type/tests、component与regression尚pending，SDK standalone该次为skipping。**不沿用旧head的7项绿色作为新head成功。** 本轮可用成果为已修复并验证的Draft PR；CI最终状态与人工/链上验收仍须在后续节点核对。

## 修复后 EVM 复用回顾（2026-12-22）

用户要求再次确认优先参考/复用EVM以降低维护成本。只读复核PR head仍为 `b71461d746`，未新增业务修改。

| 项目 | EVM现有实现与当前复用 | 保留差异 / 判断 |
| --- | --- | --- |
| R01 Max与提交资格 | 两端同一OrderEditor、selectOrderEditorUpdateSizeDeltaUsd、getEditedOrderSizeDeltaUsd、getPositionOrderError。原release只绕过gmsol；当前删除转换及hasSizeChange两处排除，直接接回EVM已有算法。TRD-306既有测试区分明确Max、手输等额、fixed/full price-only。 | 没有另写Solana资格逻辑或镜像状态；本项是直接复用。 |
| R02 无position全仓显示 | 两端同一个TPSLOrdersList，复用isFullPositionCloseSizeDeltaUsd。OrderItem:337已有先识别全仓再显示金额的顺序，position size也可缺省；本修复与此一致。 | 原弹窗EVM本身也存在该共享遗漏，不能称照搬一个已正确的EVM弹窗；修复同时改善两端，无链分支。无需为几行不同展示结构再造组件。 |
| R03 API读回与写入 | SDK api.ts:350对sizeDeltaUsd仅BigInt；gmx-api已统一为MaxUint256。删除额外normalizer后mapper恢复release原样。EVM buildUpdateOrderMulticall直接传共享size；Solana在orderInputs边界转u128Max。 | 字段宽度/ABI不同，写转换必须保留；纯私有helper由create/update复用，有限值仍走现有单位转换。无需跨协议编码抽象。 |
| R04 一次转换 | 局部size供校验/返回复用，不产生第二策略。EVM无同样的u128换算需求。 | 属于本地简化，非借鉴某个EVM专属helper；不能为形式统一让EVM调用Solana编码器。 |

回顾发现一处需要准确表述的范围：既有独立TradeBox trigger在EVM仍签有限尺寸，本PR的 `p.tradeMath === "gmsol" && amounts.isFullClose` 保留该历史行为，仅让Solana独立trigger使用持续全仓。附加TP/SL、编辑及共享helper仍复用。此分支是已明确保留EVM行为的兼容边界，不在“多复用”请求中扩大产品语义去更改EVM；本轮没有发现值得新增重构的重复规则。

在同一delivery head补跑共享 `domain/tpsl/__tests__/utils.spec.ts` 与 `OrderEditor.orderBatch.spec.tsx`，2文件65项全部通过，覆盖共享Max/fixed/price-only及编辑器EVM行为。日志/JSON `/tmp/trd413-evm-reuse-review.{log,json}`。沿用此前152项与构建证据，未重复全量或新增业务提交。

## 真实页面验收受阻（2026-12-22）

已在用户指定bcf7cf07预览和Kenny Chrome核验：该部署对应当前b71461d746，Solana钱包已连接、页面仓位0/无未完成订单；刷新后仍报Page outdated。生产公开config实际要求UI2.5，PR与最新release内置均2.3，sender阻断，未绕过。附加TP/SL与报价仅完成未签名表单检查；创建/Max编辑/无position残留订单/加仓后keeper全平未能执行，不算验收通过。所有验收草稿已清空，无签名/广播/新增链上状态。详细观察与恢复条件见[issue记录](issues/TRD-413.md#指定预览真实浏览器验收2026-12-22)。

## 当前版本最大可执行深度复审（2026-12-23）

### 需求、版本与范围

通过官方 Linear MCP 重读 TRD-413 全文/1条评论/关系/PR、TRD-306 与 TRD-408 全文/评论及 TRD-412 全文/关系；413 当前 Kenny / In Review。核心需求仍为新建全仓保护单在后续加仓后按执行时全仓平仓，旧 fixed 不自动迁移。306 的 Max/仅改价/固定单保护与408的旧草稿问题均按自身边界对照，不顺带接管408（Qwinn / Todo），也不把412的未发送SL故障重复报为413缺陷。#3524 开始与收尾 head 均 `b71461d746cfbe69dfefe0a93ffc72a3af0ddf81`，base `bdc90bd99d18ebe53e4f5203249b21cdda25e4b0`，17文件/5个签名G提交；当前 Open/非Draft，REVIEW_REQUIRED，无人工review/inline线程，全部有效checks成功，重复任务skip另有成功对应。

fetch 后最新 release 为 `d60d38bcefd5a49fc0167f22096dfc2db7cb47dc`。GitHub merge ref `b17a4a0c` 仍以旧 base bdc90bd99d 生成，未把它冒充最新release组合。另建隔离目录 `/Users/kenny/.codex/worktrees/pr3524-deep-review/gmx-interface`，detached 当前PR head，仅在该目录以 `merge --no-commit --no-ff origin/release` 预演，无冲突；组合 index/tree 精确 `59007faecb59ba9208750978dc9f90861e83f183`，收尾tracked worktree与该index无额外差异。原开发/交付分支始终未改。依赖在该目录 APFS clone，根依赖/锁未变；SDK package版本与orderChanges导出随release更新，已使用组合源码重建SDK声明。没有把原目录构建结果称为此合并树构建通过。

### 实际执行与证据

1. **组合正式检查：13个唯一测试文件、446项通过。** isolated 10文件310项，shared 3文件136项。覆盖OrderEditor/OrdersModal、fullPositionClose、canonical create/update/sender、orderInputs、真实WASM transaction validator、order errors、TPSL utils/sidecar、TradeBox batch及sidecar刷新。两个project按marker分别执行，没有零收集算通过或重复计数。日志 `/tmp/pr3524-deep-merge-tests.log`、`/tmp/pr3524-deep-shared-tests.log`。
2. **4个临时文件、4项通过，表内多组合不扩大为it数。** (a) 单独TradeBox长短×TP/SL×full/finite，从真实共享参数到batch/canonical/native编码，且EVM分支保持有限数；(b) 固定0.5/1/2倍与full、仓位1/3倍、手输及Max保持正确存储意图，并拒绝旧initial覆盖新订单；(c) 真实useOrderEditorState+useCloseSizeInput+selector，订单先到/position后到→仓位增大仍使用当前尺寸，全仓保留sentinel、固定单仅改价保留原固定量；新订单尺寸替换时旧draft返回orderChanged；(d) 真实固定SHA WASM，长短×TP/SL的single create/update/atomic attached，独立读取指令精确u128Max且通过现有validator。无签名/广播，未用helper返回值代替全部字节证据。日志 `/tmp/pr3524-deep-{standalone,editor,live-editor,wire}.log`。两个复制既有editor文件仅运行新增过滤用例，29项skipped不计通过。
3. **R05有区分力核验。** 仅在隔离目录把 `p.tradeMath === "gmsol" && amounts.isFullClose` 改为 `false && amounts.isFullClose`。正式10文件310项仍通过；单独入口探针在max与当前金额断言失败。finally逐字恢复原合并源码，tree仍59007fae，原业务目录始终clean；日志 `/tmp/pr3524-deep-mutant-{existing,probe}.log`。只声称此相关集合缺保护，未声称全仓所有用例都经过变异验证。
4. **组合类型检查通过。** 组合目录重建SDK types后，App/Landing tsc noEmit通过。日志 `/tmp/pr3524-deep-sdktypes.log`、`/tmp/pr3524-deep-types.log`。本轮未新增生产build、全仓测试或浏览器/钱包运行；此前b71461d746的生产build证据仍限定原交付目录，不能冒充59007fae的build。
5. 全部临时源码已移到 `/tmp/pr3524-*.scratch.spec.ts*`，不交付为产品测试。合并预演保留于本任务专用目录供复核；未产生merge commit、push或改原PR。git diff/check和源码恢复检查通过。

### 独立契约与历史意见如何改变判断

- 官方程序main仍`32b2a3fbdf6c2911da66891eebaaa79576bd85d4`；重新读取需求固定`8af1e70c`的 `programs/store/src/ops/order.rs:2038` 与 `crates/model/src/action/decrease_position/mod.rs:145,221`：仅LimitDecrease/StopLossDecrease允许cap，且在财务计算前将请求size截为当前position。支持边界只对精确full sentinel开例外，市价及有限超额保护保留；这是源码合同，不是部署二进制对应证明。
- gmx-api main仍`295f55af6754fa3a4b5c7a5d68f51c6cfb62429f`，orderRecords.ts:55–57,91仍将u128Max映射MaxUint256。R03删除第二normalizer正确，未恢复兼容猜测。
- 实时复读Qwinn在[#3440 signed payload不可由mock/预览代替](https://github.com/gmx-io/gmx-interface/pull/3440#discussion_r4857625203)、[Max优先于保留fixed](https://github.com/gmx-io/gmx-interface/pull/3440#discussion_r4897213705)、[不能因接近全仓而把手输fixed变Max](https://github.com/gmx-io/gmx-interface/pull/3440#discussion_r4935905081)、[Solana初始化及no-op守卫须覆盖真实消费者](https://github.com/gmx-io/gmx-interface/pull/3440#discussion_r4945769066)的原始评论，及3337相关评论/直接修复记录。本轮分别落实为原R01复验、manual/Max与迟到position探针，以及R05关键转换撤回反证，不是只列引用。

### 本轮经验/规范账本

| 经验/规范 | 当前触发路径 | 最终消费者/外部效果 | 证据与结论 |
| --- | --- | --- | --- |
| RL-06 单位/sentinel及独立生产者 | API MaxUint256→shared→orderInputs→真实WASM→程序cap | 原生尺寸精确最大值，财务使用真实仓位 | **已保护至编码/源码**；独立API/程序和wire探针通过，V01部署成交仍开放 |
| RL-04 草稿身份与迟到事实 | 订单先到→position后到→仓位增大→selector；initial→新order快照 | 显示/请求原fixed/full含义，旧draft不能覆盖新order | **已保护**；同一真实hook实例的late-position/增长及orderChanged反例通过，未把重建两个state冒充所有异步情况 |
| RL-07 测试须能发现关键转换被撤掉 | 独立TradeBox form→neutral batch→canonical size | 未来退回fixed时CI应失败 | **需修改R05**；310正式项仍绿而新探针失败，不用数量替代保护 |
| 共享EVM/简明owner | 共用editor/helper/labels；Solana单一私有写转换 | EVM旧行为不变，fixed手输不静默升级 | **已保护**；13文件正式回归及专属EVM有限值对照通过；无新cache/class/镜像状态，无需为了形式统一抽跨协议编码层 |
| 证据与外部状态分离 | 钱包/页面历史记录→PR Review and QA | 人工review可辨已验证、未验证的具体范围 | **R06需更新文案，V01未闭合**；不替用户在外部改写或补验收结论 |

### 去重、反证与协作边界

R01显式Max资格、R02无position标签、R03冗余读转换、R04重复写转换均在当前实现保持闭合，不重新计为发现。查看AddTPSL对旧“覆盖当前仓位”的fixed单：whole-position表单提交会生成全仓标记，与单独OrderEditor仅改价不同；这是明确全仓表单的既有EVM共享语义，不能据此泛化成“所有price-only都保持fixed”再报自动迁移缺陷。有限金额接近仓位的标签沿用既定EVM规则，不重复提出文案偏好。没有发现两端平行状态、写转换重复owner、无消费者封装或应再抽象的代码品味问题；ABI宽度和边界检查各有职责，未因重复条件建议删除保护。

#3522当前仍`2ad78e7c`，413+412的merge-tree仍`3e159e8f8c79d35454bee4989aed3ba6b0608734`，双PR无文本冲突；412单独对最新release已有冲突，应由原负责人处理。旧248项组合结果按原记录限定版本复用，本轮没有再执行全部412组合或接管它的review。

ownership工具针对b71461d746/90天/52个近30天open PR：Solana路径候选Sulliven/Divhead，共享orders/editor有Qwinn/Tim，CODEOWNERS为gmx-interface-devs。工具首次Node22直接执行.ts和tsx模块判定失败；原脚本复制为临时.mts仅调整CLI启动入口后成功，未改插件或仓库工具。该报告用于review人选和交集定位；未据此声称这些人已同意实现，也未发送reviewer请求。Linear仅查询关联需求，不声称做完团队全部在途任务ownership调查。

最终：**需修改 / NEEDS CHANGES**，主要为R05关键入口的正式回归缺口；R06为低优先级交接准确性问题。未发现新的已证实生产功能缺陷；V01保留原验收边界。建议Linear继续In Review，未代改。审查目标在本轮可安全执行范围内完成，后续应按原开发线补R05、更新同一PR证据并复审受影响项；不因此自动修业务或声称需求全部验收。

## 实现品味专项复审目标与结果（2026-12-23，已完成）

本轮按用户明确要求聚焦可维护性、简洁性、职责与架构复用，接续同一b71461d746，不重复登记R01–R06/V01。判定标准：只有具体消费者、必要行为不变且维护收益明确的精简才作为建议；检查每条新分支/新helper/重复判断的owner与替代方案，测试代码同样检查重复与表达。优先复用前轮需求、契约、ownership及组合验证，不机械扩大测试。候选方案仅在隔离合并预演目录短暂试验并恢复，原产品分支保持只读；结论和反证统一记录本表。

### 品味专项结论与最小方案

本轮对象起止仍为#3524 `b71461d746`，base bdc90bd99d，线上无新人工review；复用同阶段TRD-413及关联需求/评论核验，不重新全量调研。再次逐项对照现行architecture的smallest sufficient design、code guidelines及测试政策，生产差异为61增/33删；未新增store/cache/class、协议模型、并行状态或外部依赖。**生产可维护性专项无新增阻断项，可请求人工review；只新增低优先级R07测试瘦身候选。** 总体深审的NEEDS CHANGES仍由原R05等未闭合项决定，不因为这一轮聚焦品味就清掉既有问题。

| 审查点 | 已有owner/复用 | 具体精简替代及反证 | 决定 |
| --- | --- | --- | --- |
| 全仓表示与协议转换 | shared FULL_POSITION_CLOSE_SIZE_DELTA_USD；orderInputs私有toGmsolOrderSize由create/update共用；API已有统一读回 | 删除helper会让create/update重复同一u128映射；把它提升SDK或另建服务会增大公共契约/依赖，现有消费者无此需要 | 保留当前私有小函数，不新增抽象。R03/R04既有精简已实现，不重复提出 |
| 两套看似相同的update字段筛选 | buildGmsolUpdateAction中size与trigger/acceptable price分别处理 | 合并回原pick会把Max当unlimited价格丢弃，R01/413能力失效；抽通用pick再加isUnlimited参数只是隐藏现有三行差异 | 保留size显式比较与价格筛选；仅重命名pick属于偏好，不独立记问题 |
| 多层full/finite检查 | canonical step审共享表单与position；buildGmsolAttachedTrigger审primary/trigger关联；assertCreateActionShape审可直接传入的atomic action；validator审最终字节 | 移除任一层需依赖上游必经假设；当前builder/validator存在独立调用。抽共享泛化validator会耦合不同类型/错误语义，未减少必要规则owner | 保留边界检查；不按相似条件或行数合并，更不替换成含DUST模糊阈值的展示helper |
| EVM/Solana共享UI、Max与payload | 同一editor/selectors、getEditedOrderSizeDeltaUsd、getPositionCloseSizeDeltaUsdForPayload；仅单独TradeBox传tradeMath | 去掉gmsol条件会顺带改变EVM独立trigger旧有限值；把它下移到getTriggerAmounts时已失去明确full意图，只能猜金额 | 当前分支必要；无需新flags/字段或另建Solana表单 |
| 附单构建的两端类似mapping | 两端共用buildTpSlCreateParams及payload helper，费用/合法txnType处理分别留各自入口 | 强合并两端mapper会引入executionFee/GMX Account/EVM update条件到Solana只接create的短循环，调用参数更多 | 保留最小局部映射；不是重复维护两套尺寸算法 |
| 测试的职责与代码量 | fullPositionClose负责协议集成；纯显示/识别/initial-entry规则已有owner suites | 当前再次直接调用3个共享helper，重复覆盖5段断言，既不追加真实UI消费者，也不补R05入口 | **R07可选精简**，给出实际候选与验证，非仅靠测试行数提出删除 |

两参私有toGmsolOrderSize符合现行code guidelines“3+参数用对象”的规则，不机械改成多行对象参数。保留精确Max比较；`isFullPositionCloseSizeDeltaUsd`还接受金额覆盖/接近当前仓位，不能为了复用将两者视作等价。新增helper本身只有当前协议wire职责，纯函数不套class。共享组件R02按先语义后finite回退的最小顺序修正已简明；不新增只转发的展示组件。

### R07精简试验与验证边界

在原隔离合并预演tree `59007faecb59ba9208750978dc9f90861e83f183`，临时将fullPositionClose.spec.ts从116行缩为102行，不改it数量或新增harness，未删除金融/原生编码、fixed/Max、stale和有限边界断言。删去的5段为isFullClosePositionOrder全仓与fixed结果、getPositionCloseSizeDeltaUsdForDisplay有/无position结果、prepareInitialEntries模式。sizeDeltaUsd真实API读回精确Max断言及增加后update结果仍在，因此没有把mapper合同保护一并删除。临时候选 `/tmp/pr3524-taste-slim-fullPositionClose.spec.ts`，精确diff `/tmp/pr3524-taste-slim.patch`，未暂存/推送到业务。

- 候选isolated实际4文件81项通过：fullPositionClose、buildGmsolCreateSteps、OrderEditor.orderBatch、OrdersModal；原命令还列了shared marker的sidecar utils，但未收集，未计为通过，随后按正确project执行。
- 候选shared owner suites实际2文件45项通过：tpsl/utils、sidecarOrders/utils。与上一条合计6个唯一文件126项，先前单跑tpsl36项是重复，未加总。
- 仅在临时候选期间撤回orderInputs的精确Max→u128Max转换，精简后的fullPositionClose三项全部失败，canonical返回prepare拒绝而非允许请求通过；这是目标编码移除导致u128范围拒绝，不是import/setup错误。说明当前被核对的核心编码修复仍受精简suite保护，不等于所有边界已穷尽变异。R05单独TradeBox缺口不因该试验关闭。
- 原测试和生产源码均在finally逐字恢复；收尾tracked worktree与预演index一致、tree仍59007fae，原delivery clean。日志`/tmp/pr3524-taste-slim-{isolated,shared-owners,mutation}.log`；未新跑全仓、生产build、类型或真实钱包，前轮同输入有效结果按原范围复用。

### 本轮去重与后续

R01–R04已修，不重开；R05仍是实际入口测试缺口，R06仍是验证正文过期，V01仍是最终keeper成交缺口。R07是不同的维护建议，非强制为了减少14行而阻止交付。建议后续修R05时顺手按所属职责裁去重复helper断言，用腾出的审查空间覆盖缺失入口，而不是新增另一份综合测试或重复harness。本轮没有发现值得实施的进一步生产重构，也没有为了凑发现将命名/布尔表达式偏好升级成问题。


## 冲突同步后的状态接续（2026-12-23）

Kenny 授权解决两个 PR 冲突，#3524 已更新到 `6e895b884e` / release `4403c448f6`，保留原 5 提交并新增签名 merge。R01–R04 未重开；**R06 已按历史预览版本和实际范围更新 PR 正文**，不再写从未有过 browser/funded-wallet pass。本轮交付 6 文件 170 项、App/Landing 类型与冲突文件检查通过，412+413 组合 9 文件 340 项通过。R05、可选 R07 与 V01 保留，未为解决文本冲突扩大修改范围。详细过程、组合身份和未验收边界见 [TRD-413](issues/TRD-413.md#冲突已解决并更新原-pr2026-12-23)。


## Qwinn 三条反馈修复后的复审（2026-12-23）

用户明确授权建立目标，要求一个问题一个 commit、正确简明易审查。先同步含已合并 TRD-412 的 release `44e378dc8c`，开发/交付分别新增签名 merge `cc987d5f3d` / `168ee6538a`；随后严格三个业务提交，原历史未改写，普通快进更新同一 #3524。

| 问题 | 最小方案与保护 | 开发 → 交付签名提交 |
| --- | --- | --- |
| Q1 部分输入被报价全平升级为无限单 | 已有 tpsl/sidecar 新增纯转换 getTpSlOrderAmounts，仅 Solana 表单→batch 使用；按输入/dust 定全仓，部分用原输入，Keep leverage 取原 collateral 比例/关闭为0，token尺寸复用SDK多空舍入helper。预览/风险提示保持报价，EVM直接返回原对象，不改变选单owner | `76cf0ff486` → `67f9398639` |
| Q2 fixed 与 persistent full 标签混同 | 展示专用 predicate 只给Solana精确Max标签，modal/OrderItem尺寸/PositionItemOrders共用；保留原 isFullClosePositionOrder 选单及 live-margin 逻辑，TWAP先收窄，EVM沿用原行为 | `ce3bcad7b0` → `b000461908` |
| Q3 atomic 最终guard无回归 | 扩展原 buildOrderTransactions 既有atomic用例，long/short真实固定WASM构建+validator+独立原生size解码u128Max；不改生产guard、不新建harness | `53cb249081` → `a9e9b5162c` |

三业务提交与同步merge本地均G，三个业务commit GitHub verified/valid。开发/交付最终 src/SDK/index 内容一致；未推送前为保留一个问题一个commit，将共享token舍入helper完善归入Q1、TWAP类型收窄归入Q2，旧本地历史保留backup refs，逐项message/顺序保留，最终只含这两处必要完善，无强推/改写已发布commit。

Q1真实表单新增一个表驱动回归：原实现手输$50在编码断言得到u128Max，目标失败；修复后long/short×TP/SL×Keep leverage on/off断言batch/canonical/native参数$50及250000000/0 collateral通过。既有默认全仓/Max、0/空输入及EVM路径保留。临时复制同一消费者测试接真实WASM构建和validator，最终delivery解码真实生成指令size与amount通过；只读无签名/广播，scratch已移出。Q2扩展既有desktop/mobile modal回归，fixed=position/fixed>position、加仓/无仓位及Max；旧标签在fixed覆盖时反例失败，修复通过；共享table保护EVM标签与原选单规则。Q3撤回最终guard的Max例外，新既有用例因Invalid atomic TP/SL intent失败，恢复后真实WASM整个42项通过。

交付9隔离文件360项、3共享文件66项，去重12文件426项通过，含已合入412的sender/recovery/callback组合。最后TWAP收窄后受影响utils 37项复验通过；不是额外计数。SDK声明、最终App/Landing类型、修改10文件ESLint零warning/Prettier/diff、生产App/GMSOL构建通过（96s，既有Rollup/大chunk警告）。初次类型发现TWAP不能直接访问marketInfo，已在Q2收窄并重跑通过。开发阶段与交付目标的证据边界如实区分，未启动本地全量。日志 /tmp/trd413-qwinn-*，临时native回归留/tmp，源码均干净。

自审：按现有domain转换owner和展示owner复用，没有新增缓存/state/effect/SDK或API契约；Q1输入→batch→native指令闭合，Q2仅labels不扩大business helper，Q3最终guard反证闭合。当前三条修复可供人工复审；没有发评论、Resolve线程、请求reviewer、批准或合并。PR head `a9e9b5162c`、MERGEABLE，新CI/预览启动未完成。正文已按最终方案重写并保持历史实资验收的版本边界。旧R05独立TradeBox正式回归缺口、可选R07及V01 keeper真实加仓后全平继续开放，不以Q3相邻guard回归替代。没有新浏览器、钱包或keeper验收。

## Q1 后续反馈重开与纠正（2026-12-23）

首轮比例保证金方案被后续fork反馈证伪，不能继续作为已闭合结论。已由独立签名commit `51af6d78e9`修正：正常quote原样保留，仅报价把partial提升为full时保留typed size并提取0保证金。前述Q2/Q3继续有效。失败→通过、427项组合回归、未签名WASM字节、自审ledger及真实执行边界统一见[最新接续](issues/TRD-413.md#qwinn-后续反馈正常报价与强制全平分流2026-12-23)，不重复维护正文。
