# TRD-413 / #3524 综合自审问题表

审查日期：2026-12-22。对象：[Draft PR #3524](https://github.com/gmx-io/gmx-interface/pull/3524)，head `88b5d78e23706336adad03f823ea2014f09f9c97`，base release `bdc90bd99d18ebe53e4f5203249b21cdda25e4b0`。开始与结束版本一致。风险按 T3 处理：订单尺寸语义会进入真实 TP/SL 交易。

按用户截图中的两类 prompt 分两轮执行：第一轮审正确性、需求、失败场景和历史 review 保护；第二轮审品味、规范、架构、简明性、复用与冗余。使用现行融合自检及 frontend dev/review/Solana/tests/architecture/ownership 规范接续，不把历史 prompt 名称当成额外工具执行。合并为同一张问题表，同根不重复计数。初审结论：**需修改 / NEEDS CHANGES**。该阶段仅 review，未修改业务或向外发评论，PR 保持 Draft。后续逐项修复与当前结论见本文末尾。

## 问题记录表

| 编号 | 类别 / 优先级 | 触发与实际结果 | 定位 / 归因 | 最小建议与状态 |
| --- | --- | --- | --- | --- |
| R01 | 已证实功能缺陷 / P2 | 旧固定 TP/SL 为当前仓位的 1 倍或 2 倍，触发价不变，用户明确点击 Max。订单计划已变为 MaxUint256，但错误 selector 分别返回 Enter a new amount or price / Enter a new size or price，禁止提交，无法只升级为持续全仓。 | `src/context/SyntheticsStateContext/selectors/orderEditorSelectors.ts:1034–1037` 的 hasSizeChange 仍排除 gmsol。本 PR 在 947–960 接回共享 Max，却未同步下游可提交判定；继承 guard 被本次新行为依赖。 | 让 Solana 的语义尺寸变化也参与 hasSizeChange；复用实际 update size selector。保留真正无变化拒绝，以及 fixed 的 price-only 不改 size。**需修改，2 个反例复现。** |
| R02 | 已证实展示缺陷 / P2 | full-close 订单存在但 position 不存在时，在 OrdersModal 桌面和移动端显示 `> $1,000,000,000.00`，而非 Full position close。手工平仓后残留订单（autoCancel:false）或 position 暂缺均相关。 | `src/components/OrdersModal/TPSLOrdersList.tsx:250–261` 先走无 position 数值回退，后检查 sentinel。`SyntheticsPage.tsx:300–350,669–680` 可由无匹配 position 的 order 打开弹窗，故入口可达。属于共享继承缺陷，本 PR 扩大持续全仓 sentinel 使用后应覆盖；不是交易金额错误。 | 在无 position 回退之前识别精确全仓 sentinel，使用现有 helper 的可选 position size；保留 finite 回退。覆盖桌面/移动及 position 从有到无。**需修改，2 个实际组件反例复现。** |
| R03 | 有证据的契约/简化问题 / 中 | 新读回 normalizer 识别 u128Max × 10^10；新 API fixture 也构造此值。但官方 API 的 main 和 release 已将原生 u128Max 转为 MaxUint256。当前没有证据证明需要额外兼容的生产者。 | `src/domain/gmsol/orders/orderSize.ts:16–20`、`composeGmsolOrdersInfo.ts:13–16`、`fullPositionClose.spec.ts:38`。真正 owner 为 gmx-api `src/domain/gmsol/orders/orderRecords.ts:55–57,91` 的 toGmxLimit；SDK parser 只是 BigInt(raw.sizeDeltaUsd)。 | 删除无消费者依据的读回归一化及 mapper 调用，fixture 使用真实 API MaxUint256，保留必要的写入 u128Max 转换。若确有旧服务契约，先提供版本/真实输出证据。**建议此次清理，不声称当前 MaxUint256 被它破坏。** |
| R04 | 既有可选简化 / Low | toGmsolUpdateParams 对同一 size 转换两次，分别用于校验与返回。 | `src/domain/gmsol/transactions/orderInputs.ts:147,150`；原 release 已两次调用旧转换，非两 PR 合并新增，前轮冗余检查已记录。 | 可计算一次局部 size 复用；无须跨 PR 重构。**非阻断，不作为新增发现重复计数。** |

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
