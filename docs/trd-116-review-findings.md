# TRD-116 持续 Review 问题清单

本文件是 TRD-116 / [PR #3407](https://github.com/gmx-io/gmx-interface/pull/3407) 后续多轮 review 的统一问题落点。用户于2026-12-02要求先积累问题，最终统一解决；当前阶段继续review、补证和去重，不实施业务修复。完整任务历史与验证记录见[TRD-116](issues/TRD-116.md)。最新结论：**需修改（NEEDS CHANGES）**，共八项待统一处理：五项P2业务/合法边界问题、两项P3明确规范问题、一项P3显示口径一致性问题。

## 范围与维护方式

- 当前范围为TRD-116增量，排除属于#3337的实现；范围外依赖只记录影响及来源，不混入本任务缺陷。
- 后续发现继续追加到本文件，下一项从`R009`继续递增；同一根因补充原条目及新版本证据，不重复编号。编号在修复、撤回或重建分支后保留。
- 区分已证实缺陷、明确规范问题、证据缺口及可选建议。状态可用待统一处理、待补证、已修复待复审、已闭合、已撤回；改变判断时保留原因与对应版本。
- 统一修复时按条记录开发/交付commit、实际验证与复审结论；不能仅凭代码已改或其他测试通过标记闭合。每轮review在轮次记录追加实际head/base和新增/更新编号。
- 本文件维护问题正文及后续处理状态；issue记录保留阶段结论与验证历史，通过链接接续，避免两处同步维护同一问题。

## 问题总览

| 编号 | 问题 | 级别 | 类别 | 状态 |
| --- | --- | --- | --- | --- |
| [R001](#r001) | GLV账户源失败后已知持仓消失 | P2 | 已证实业务缺陷 | 待统一处理 |
| [R002](#r002) | Solana零cap被composition解释为零容量 | P2 | 已证实的合法配置边界错误 | 待统一处理 |
| [R003](#r003) | GLV与Market解码仍有内联ABI布局数字 | P3 | 明确规范不符合 | 待统一处理 |
| [R004](#r004) | slot tracker使用private methods | P3 | 明确规范不符合 | 待统一处理 |
| [R005](#r005) | 支付代币余额绕过已知确认slot下限 | P2 | 已证实的展示与review资格缺陷 | 待统一处理 |
| [R006](#r006) | 有价格的disabled GM持仓从列表与后备行同时消失 | P2 | 已证实业务缺陷 | 待统一处理 |
| [R007](#r007) | GLV backing composition未按vault实际持有份额加权 | P2 | 已证实的组合展示缺陷 | 待统一处理 |
| [R008](#r008) | GM composition CAP与Buyable使用不同价格口径 | P3 | 已证实的显示口径不一致 | 待统一处理 |

## 首轮来源与证据边界

发现日期：2026-12-02。审查PR head `b55e15ba108161e1a31ca815e5c66ea77a7e0305`，排除的前置#3337 head `58669046a411351e06c2c25af3d25a6490408553`。开发v3 head `53a1fab593af8db7b1c59e4eb5c9875186677d42`，与PR完整tree均为`65de68e0e7d588373d25667cee197e888d2a9fd2`。以下行号属于该版本，后续定位以模块/行为为准。

首轮既有定向测试20文件218项通过，但两项新反例在目标业务断言失败。完整经验应用账本、实际运行范围、日志及集成限制见[首轮复审](issues/TRD-116.md#当前-head-深度复审2026-12-02排除-3337)。临时探针已从业务目录移除；本机`/tmp`副本和日志可能被清理，不能作为唯一长期证据，下面保留可重建的失败序列及独立预期。

<a id="r001"></a>

## R001 — GLV账户源失败后已知持仓消失

**状态：待统一处理。级别：P2。类别：已证实业务缺陷。**

**P2，已证实：GLV账户源失败会移除已知持仓身份。** `useGmsolPoolData.ts:188`将GLV失败转为`glvs: []`；54/94行又以成功解码的glvs作为余额mint列表及progressive身份全集。健康GM保留，但两个GLV的正常行和UnavailablePoolHoldings后备行都失去输入。真实hook探针先加载wallet123/staked456 GLV，再仅令GLV账户源失败：GM wallet100保留、glvError明确，但GLV progressive项变undefined；经真实GmsolPoolsDataProvider/UnavailablePoolHoldings渲染，mint身份也不存在。页面仍有警告，不是静默显示零，但警告不能替代资产身份。最小修正：将已配置且已核验的mint身份/余额读取与估值账户可用性解耦；估值失败仍保留不可估值持仓，身份/余额未知时明确unknown、禁止交易，保留owner/floor隔离，不使用旧估值冒充新鲜。单个GLV账户解码失败当前还会使整个fetchGlvAccounts拒绝，两个GLV一起受影响。

失败序列：同一owner成功加载wallet123/staked456 GLV→仅GLV账户来源reject→GM余额仍为100且GLV error存在→GLV progressive项为undefined，真实GmsolPoolsDataProvider/UnavailablePoolHoldings渲染中没有该mint。来源读取被mock，hook、WASM及后备展示组件为真实实现；未向线上注入故障。

**关闭所需证据：** 覆盖同一owner健康加载→仅GLV账户源失败→恢复，断言GLV身份与可用的wallet/staked数量仍在降级展示；未知数量明确unknown，不能使用陈旧估值或放开交易。健康GM不被阻断；owner切换和slot floor保护继续有效。

<a id="r002"></a>

## R002 — Solana零cap被composition解释为零容量

**状态：待统一处理。级别：P2。类别：已证实的合法配置边界错误。**

**P2，合法配置边界已证实：composition误读Solana零cap。** `composeGlvs.ts:69`将原始maxValue/maxAmount直接放入共享GlvMarket；`useCompositionData.ts:94`调用EVM `getMaxUsdCapUsdInGmGlvMarket`取两cap的min，任一零即显示`TVL/$0`。固定协议`7fe4008292ff:programs/store/src/states/glv.rs`的validate_balance仅在对应cap>0时校验；零是该项不限制，getGlvMintable已正确实现这一点，composition未接续。探针修改真实fixture的首个constituent value-cap字节为0，经真实decoder和WASM compose，再走共享cap helper；amount cap为2,000,000 GM、独立$1价格时应为$2,000,000，实际0。两份原始fixture当前所有cap均正，未证实线上已出现零cap；这是合法协议配置下的显示错误，未证明错误签名或资金损失。最小修正是在Solana适配/容量owner统一此语义供composition消费，EVM保留原默认；两cap均零时明确表达不限制/协议上界，不伪造零容量。

失败序列：真实GLV fixture首个成员的value-cap字节置零，保留正amount cap→真实decoder/WASM compose→composition所用共享helper。amount cap为2,000,000 GM、独立$1价格，应得$2,000,000上限，实际0。固定协议依据：[GlvMarketConfig::validate_balance](https://github.com/gmsol-labs/gmx-solana/blob/7fe4008292ffc09061f3a733ad9b5cd2e6235fa8/programs/store/src/states/glv.rs#L629)。当前两份原始fixture所有cap均正，因此只确认合法配置边界，未确认当前线上触发。

**关闭所需证据：** 对amount cap/value cap分别为零、均为零及均为正的合法配置验证composition最终TVL/CAP；与固定协议的零值语义一致，并与容量headline口径协调。保留EVM默认行为，不把当前未观察到的线上配置写成已触发故障。

<a id="r003"></a>

## R003 — GLV与Market解码仍有内联ABI布局数字

**状态：待统一处理。级别：P3。类别：明确规范不符合。**

**P3，明确规范尾项：ABI具名化尚未覆盖整条116增量。** 前轮stakingAccounts与report两文件修复有效，但`decodeGlv.ts:20–48`的store/mint/count、成员字段、rebalance offsets仍内联，`fetchPoolAccounts.ts:35`仍内联Market store的216/248边界。按当前ABI规范在所属decoder具名并关联固定版本即可，不要求通用框架，未发现这些offset当前计算错误。不能把两个文件完成扩大为整PR结构规范全部闭合。

第二轮同根补证：新增文件[fetchVirtualInventories.ts](https://github.com/gmx-io/gmx-interface/blob/b55e15ba108161e1a31ca815e5c66ea77a7e0305/src/domain/gmsol/pools/fetchVirtualInventories.ts#L21)仍内联Market VI pubkey边界8920/8952、VI账户长度344、store字段40/72及版本字节8。合并在R003，不新增编号；此次确认的是具名布局规范尚未落实，未声称这些字节当前错误。具名化应在所属解码边界完成，不增加全仓ABI框架。

**关闭所需证据：** 在所属decoder内具名实际使用的字段offset/长度，关联固定协议定义；核对字段顺序、宽度和版本。保持既有合法解码、身份校验及异常拒绝语义，复用独立字节布局测试，不用生产常量反向生成测试预期。

<a id="r004"></a>

## R004 — slot tracker使用private methods

**状态：待统一处理。级别：P3。类别：明确规范不符合。**

**P3，明确规范尾项：新slot owner使用private methods。** `PoolHoldingsSlotTracker.ts:22–46`的key/notify/getState/load/persist与现行code-guidelines的“No Private Methods”冲突；字段私有不属于此问题。最小调整方法可见性，保留订阅绑定和floor行为。此项没有证明余额保护失效，优先级低于前两条业务问题。

**关闭所需证据：** 按现行规范调整方法可见性，保留私有字段、订阅绑定及floor语义；定向复验旧结果迟到、持久化失败、owner/RPC隔离与重挂载，不能因结构调整削弱数据保护。

<a id="r005"></a>

## R005 — 支付代币余额绕过已知确认slot下限

**状态：待统一处理。级别：P2。类别：已证实的展示与review资格缺陷。**

**位置与触发：** 新增[GmsolLiquidityController.tsx:65](https://github.com/gmx-io/gmx-interface/blob/b55e15ba108161e1a31ca815e5c66ea77a7e0305/src/domain/gmsol/pools/GmsolLiquidityController.tsx#L65)直接把useGmsolWalletBalances成功数据当作可花费余额；quoteReady（261行）只检查普通balances.error与LP pools.isStale，最终450行canReview未检查支付余额的slot资格。已实现的PoolHoldingsSlotTracker保护LP持仓，未传入这条支付代币读取链。既有余额hook的key仅networkId/owner，fetchSolanaBalances经SolanaRpcTracker.fetchAccounts读取confirmed账户，未传minContextSlot，并丢弃RPC context.slot。完成回调中的mutate会重新读取，但不会补上这个契约。应用有5秒全局刷新，问题不是完全不轮询。

**失败序列与独立预期：** 在同一有效owner下，真实fetchSolanaBalances/ATA推导/账户解码、真实SolanaRpcTracker.fetchAccounts、SWR及controller先读slot200、支付余额100。将真实pool tracker确认floor提高到300，控制LP上下文已追上；再主动刷新支付余额，RPC响应context.slot100、合法Token账户余额150。请求实际只有encoding/base64与commitment/confirmed，无minContextSlot；最终字段150、error undefined、canReview true。应当拒绝/撤销低于已知执行slot的可花费余额，保持unknown或明确同步状态，追上后恢复。探针仅替换getRpc返回的传输响应；钱包、报价和LP上下文受控，不含真实keeper或链上操作。

**影响与归属：** 交易确认后支付额可能回到交易前的较高值，Balance/Max及“可review”资格可以基于旧账户；LP已经追上不证明支付余额也追上。这是116新增消费者未把本任务已知floor传到底的缺陷，既有余额基础设施仅作必要契约定位，不将#3337本身重新列入审查。prepare仍重新检查资金账户且sender有模拟；本证据不证明旧余额能够绕过后续检查成功广播，也不证明资金损失。

**最小修正与关闭证据：** 为116支付余额提供owner/RPC范围的slot资格，使确认floor进入读取、接受结果和最终controller/Max/review判断；可复用现有持仓读取或扩展既有余额读取契约，不另造通用缓存/重试框架。验证confirmed/keeper floor产生后LP先追上、支付账户仍旧→旧结果迟到/普通轮询/主动刷新→支付账户追上；断言最终字段、同步/错误及canReview。保留owner/RPC隔离、真实零与未知区分；不能仅加一次mutate或只检查请求参数。

<a id="r006"></a>

## R006 — 有价格的disabled GM持仓从列表与后备行同时消失

**状态：待统一处理。级别：P2。类别：已证实业务缺陷。**

**位置与触发：** 116新Pools页面接入共享useFilterSortPools；其[178行](https://github.com/gmx-io/gmx-interface/blob/b55e15ba108161e1a31ca815e5c66ea77a7e0305/src/components/GmList/useFilterSortPools.tsx#L175)无条件排除isDisabled，默认排序的sortGmTokensDefault:31也提前排除。上游composeGmsolMarkets有意保留API仍返回的disabled market，新增composeMarketTokens能保留其wallet/staked及价格；但[GmsolPoolsDataProvider.tsx:52](https://github.com/gmx-io/gmx-interface/blob/b55e15ba108161e1a31ca815e5c66ea77a7e0305/src/domain/gmsol/pools/GmsolPoolsDataProvider.tsx#L52)只将无价格的正持仓交给UnavailablePoolHoldings。因此有价格且有持仓的disabled GM在正常列表与后备列表均无身份。

**失败序列与独立预期：** 使用真实useFilterSortPools、GmsolPoolsDataProvider、UnavailablePoolHoldings和共享context，控制selector/read model为已配置GM、wallet12、staked34、价格$1。all分类、无搜索、默认排序下先断言mint可见；只把同一市场isDisabled改为true，所有余额/价格保持不变。正常行消失，unavailableHoldings长度0，最终渲染不含该mint。应该保留已拥有资产的可发现身份和wallet/staked数量，并明确disabled/可用操作；禁止新存入与隐藏用户资产是不同条件。当前没有确认部署中已有该配置，证据覆盖合法API状态。

**影响与归属：** 违反116完整持仓展示要求，也命中#3193里Sulliven“disabled市场仍可能有仓位”的既有经验。共享过滤是继承代码，缺陷在116将新的Solana持仓读模型接入后未承接其展示语义；不是要求顺带修全量EVM列表。总Balance仍可能计入此资产，直达详情也未被此探针证明不可用，不能写成资产归零或无法取出。

**最小修正与关闭证据：** 在Solana列表/降级边界保留有wallet或staking持仓的disabled市场，只读身份/数量可以独立于可交易列表；不放开deposit，不全局删除EVM禁用筛选。验证enabled→disabled→恢复，wallet-only、staking-only、有价格/无价格、owner切换及默认/显式排序，最终可见身份不丢，不能以总额仍存在代替逐资产展示。

<a id="r007"></a>

## R007 — GLV backing composition未按vault实际持有份额加权

**状态：待统一处理。级别：P2。类别：已证实的组合展示缺陷。**

**位置与触发：** 新增composeGlvs:66–71正确提供成员gmBalance；116的PoolsDetailsContent:89直接接入共享useCompositionData。[useCompositionData.ts:104](https://github.com/gmx-io/gmx-interface/blob/b55e15ba108161e1a31ca815e5c66ea77a7e0305/src/components/MarketStats/hooks/useCompositionData.ts#L104)的backing分支逐一取得每个成员池全部long/short backing，再按token相加，全程未消费vault所持gmBalance或成员GM supply/价值权重。market图使用了gmBalance，但这不能保护另一个backing消费者；零持有成员也照样贡献整个池。

**失败序列与独立预期：** 用两个已配置、相同WSOL/USDC抵押的成员市场，各池总backing $1000、GM supply100、GM价$10；A池900/100，B池100/900。GLV仅持A池9 GM（$90）及B池1 GM（$10）。独立预期为WSOL $81+$1=$82、USDC $9+$9=$18，即82%/18%；真实useCompositionData与CompositionTable渲染50%/50%。在这个无PnL、同估值的简单合法样本中，无论按GM所有权份额还是持仓价值归一化都应得82/18，测试预期不依赖生产helper生成。没有证明当前线上恰好出现该比例。

**影响与归属：** 用户看到的是成员池整体分布，而非GLV实际backing；GLV调仓改变其GM权重时，backing图可能不随之变化，影响对流动性组合敞口的判断。算法是继承共享实现，本轮记录116新增Solana GLV消费者对当前composition需求的适用缺陷；不声称此次引入了EVM旧算法。未发现该图参与签名金额或链上结算。

**最小修正与关闭证据：** 在Solana适配/明确的composition策略中按实际持有GM份额或等价的持仓价值及各池backing比例聚合，处理零份额、未知supply/估值及舍入；优先保持共享渲染，不复制整套页面，也不未经评估改变EVM口径。验证9:1→1:9调仓、某成员零持有、单成员及USDC/USDC成员，最终图随真实权重变化；缺成员估值不能冒充完整100%敞口。

<a id="r008"></a>

## R008 — GM composition CAP与Buyable使用不同价格口径

**状态：待统一处理。级别：P3。类别：已证实的显示口径不一致。**

**位置与触发：** 116给getStrictestMaxPoolUsdForDeposit/getMintableMarketTokens增加显式maxPrice选项，保留EVM midpoint默认。[PoolsDetailsAbout.tsx:45](https://github.com/gmx-io/gmx-interface/blob/b55e15ba108161e1a31ca815e5c66ea77a7e0305/src/pages/PoolsDetails/PoolsDetailsAbout.tsx#L45)对Solana正确opt-in maxPrice；[useCompositionData.ts:157](https://github.com/gmx-io/gmx-interface/blob/b55e15ba108161e1a31ca815e5c66ea77a7e0305/src/components/MarketStats/hooks/useCompositionData.ts#L157)的GM TVL/CAP仍调用默认midPrice。同一详情两个容量展示未使用一致的价格政策，composition没有说明另取mark-to-market口径。

**反例与边界：** 合法受控min$1/max$3，long数量cap40、USD cap$1000、现存long10、short容量0。真实Solana maxPrice mintable路径返回Buyable $90，对应按该口径的cap $120；真实composition却显示CAP $80（40×mid$2）。探针直接走真实hook与CompositionTable，断言$120时实际$80。固定协议[liquidity.rs:61](https://github.com/gmsol-labs/gmx-solana/blob/7fe4008292ffc09061f3a733ad9b5cd2e6235fa8/crates/model/src/market/liquidity.rs#L61)确实以maximize=true校验deposit pool value；但amount cap本身是token数量，其美元标记可采用不同估值政策。因此此条只确认页面口径不一致，不把$80直接称为违反协议的token cap，也不据此声称误签名或资金损失。宽价格区间是放大区分度的合法样本，不是当前线上价格观测。

**最小修正与关闭证据：** 统一Solana容量政策在Buyable、tooltip及composition的消费；若composition有意展示midpoint估值，需明确标示与协议deposit容量的差别，使同页比较可解释。保留EVM默认行为。定向验证amount cap主导、USD cap主导、两侧不同价格及同抵押池；断言最终展示而不只测新增helper。此条与R002的GLV零cap sentinel不同根因，不合并也不重复计数。

## 独立保留的既有事项

[多步prepare部分成功后的失败与重载恢复验证](issues/TRD-116.md#第三项验证缺口延期接续2026-12-02用户决定)仍按此前用户决定延期，是尚未确认实现缺陷的证据缺口，不将它编号为已证实缺陷。#3337前置与release冲突/实际组合验证继续在issue交付记录维护。

## Review 轮次

| 轮次 | 日期 | 审查版本与范围 | 新增/更新 | 结果 |
| --- | --- | --- | --- | --- |
| 1 | 2026-12-02 | #3407 `b55e15ba10`，相对#3337 `58669046a4`的116增量 | 新增R001–R004 | 需修改；四项尚未修复 |
| 2 | 2026-12-02 | 同一head/tree；再次核验需求、PR、评论、协议及真实消费者 | 新增R005–R008；R003追加VI同根证据 | 需修改；合计八项待统一处理 |

2026-12-02：按用户要求将四项问题迁入本持续清单，后续多轮review继续在此累积，最终统一处理。此次只整理文档，未重新review源码、执行新业务测试或实施修复。

### 第二轮：最大深度只读审查的实际范围与证据

本轮按用户要求创建并执行review目标，使用gmx-pr-self-review及现行interface-review、architecture、Solana、tests规范。审查级别T3。目标仍为PR head b55e15ba108161e1a31ca815e5c66ea77a7e0305，排除#3337 head 58669046a411351e06c2c25af3d25a6490408553所属实现；二者相对差异112文件、11,512新增/385删除（含locale/fixture），23条增量commit本机签名均G。运行目录开发v3 head 53a1fab593af8db7b1c59e4eb5c9875186677d42与PR完整tree均为65de68e0e7d588373d25667cee197e888d2a9fd2。review问题落在116新增入口/消费者；继承的共享代码只沿这些入口核查适用语义，不把#3337基础能力重审一遍。

**需求核对：** 实时TRD-116正文updatedAt为2026-12-02T02:40:12.691Z，唯一评论仍为拆分子issue说明。当前池数据、估值/供给/组成/容量、wallet与经验证staking（含staking-only与多个账户）、配置GM及两类GLV、真实SQD GLV历史、共享桌面/移动页面和EVM保持是本次范围。历史APY/performance/GM history/fee earnings已分到TRD-269，Earn相关验收沿用既有延期决定；Shift已进入当前实现，不重提旧“缺Shift”问题。未修改Linear。

**版本与交付边界：** 开始/结束#3407和#3337的head未变；#3407仍OPEN Draft、CONFLICTING/DIRTY，无正式review及inline review comments，仅两个Cloudflare Pages检查SUCCESS。当前官方release经GitHub branch API及git ls-remote交叉核验为6d6adcab20f0ab5cd19754ed74c59623ef8bded7；PR API的base.sha/baseRefOid返回ad09005b59c15c6ad53b4aedfb195da14fa9a3d4，#3337返回5342ad8e1d564813f78a143d93c1a8d73c01cba4，不能把这些PR字段称为当前release tip。以实际远端release为集成目标；第一轮同head/release下的冲突核验继续有效，未merge、解决冲突或验证release组合。最新Pages目标为[app](https://022f312e.gmx-interface.pages.dev)/[home](https://c8717086.gmx-interface-home.pages.dev)，本轮未做预览浏览器/钱包验收。

协议定义按本任务固定SDK/Rust版本7fe4008292ffc09061f3a733ad9b5cd2e6235fa8核对；协议仓库本地固定checkout仍29d74d9942619182500a4fedec3ada52f418f2a2、clean，官方HEAD只读核实为d43f8af9a8f8770c6321309cd279d389b377650f，与前轮观察相同。本轮没有更新依赖、checkout或主项目gitlink。

**经验应用账本：** 复用/定向重读RL-01～07、#3337两轮失败/重构复盘及#3193/#3201的既有review反馈。不是以“读过”作为通过依据。

| 经验/规范 | 当前触发路径 | 最终消费者或外部效果 | 证据与结论 |
| --- | --- | --- | --- |
| RL-02、#3193 Divhead/Sulliven：失败、缺估值或disabled不等于资产消失 | 原始身份/已知mint→compose→正常筛选及后备筛选 | GM/GLV逐资产身份、wallet/staked展示 | **已证伪/需修改**：R001源失败；本轮R006仅切disabled即正常行与后备行同时消失 |
| RL-02/04：确认floor须抵达每个可花费读取入口 | keeper/confirmed→持久floor→LP读取；另一支付余额入口→普通RPC/SWR | LP余额与支付Balance/Max、error及canReview | **LP定向样本已保护，整链需修改**：保留前轮迟到/重挂载/storage/owner/RPC保护证据；本轮R005真实RPC读取链接受slot100低于floor300，字段150且canReview true |
| RL-02/06：同名字段、单个适配入口不等于所有协议消费者一致 | Solana零cap、成员gmBalance及价格端点→共享composition | GLV TVL/CAP、backing百分比、GM CAP与Buyable | **已证伪/需修改**：R002零sentinel；R007独立82/18实际50/50；R008同页mid/max政策不一致，限定为P3展示问题 |
| RL-03/04/05：用途资格、会话身份与交易意图分别验证 | wallet+staking总额与wallet-only支付；owner/connector/session、共享gate、显式确认、签名message | 总Balance、可花费额、签名前计划与两个入口互斥 | **已保护（既有定向样本）**：复用同tree的controller/selector/shared sender及wallet变异测试；静态核对原始plan和冻结review身份。未外推跨tab、所有钱包或线上所有路径 |
| RL-04/05：多个prepare步骤的事实须由实际sender恢复 | 第一步已确认→后一步拒签/失败/存储失败→重载 | 已确认资金、pending、重试与防重复支付 | **未闭合**：用户已明确延期的组合证据，未执行该场景；seeded恢复与单独失败测试不能代替它 |

结构单独核对状态owner/生命周期、单向层次、ABI数字、helper复用、测试独立预期与继承组件接缝。R003补充VI解码尾项，R004仍为明确规范问题；没有把“private字段”、必要订阅绑定、操作卸载后继续跟踪或新增class数量当作缺陷。GLV零cap、Shift removal字段按固定Rust核对，未把不存在的toMarket字段强加给事件。没有为简化重复helper建议放弃Token-2022或生命周期保护。

**实际验证：** 前轮同tree的20文件218项定向通过继续作为受限证据复用，不称为本轮重新运行。第二轮新增三个临时探针文件共四个用例，使用命令级NODE_OPTIONS=--max-old-space-size=8192及项目Yarn/Vitest执行；最终全部到达目标业务断言并失败（3文件/4失败，约9.74秒），用于证明R005–R008，不是通过的回归suite。

| 探针 | 真实消费者与受控边界 | 最终观测 |
| --- | --- | --- |
| collateralFreshness.review.scratch.spec.tsx | 真实ATA/Token账户解码、RPC批读取、余额hook/SWR、controller；getRpc传输响应、钱包/报价/LP上下文受控 | slot200/100→floor300→slot100/150；请求无minContextSlot；字段150、canReview true、无error |
| disabledHolding.review.scratch.spec.tsx | 真实useFilterSortPools、GmsolPoolsDataProvider及UnavailablePoolHoldings；selector/read model受控 | priced wallet12/staked34 GM从enabled切disabled；mint消失、fallback数量0 |
| compositionReaders.review.scratch.spec.tsx（两个用例） | 真实useCompositionData/CompositionTable及金融helper，合法受控市场模型 | 持仓9:1的backing实际50/50而非82/18；GM CAP实际80而非同页max政策120 |

composition探针最初遭遇Vitest export-star循环导致getPoolUsdWithoutPnl/isMarketInfo未初始化，属于harness失败，未计入发现。最终harness仅在barrel出口延迟委托真实SDK/utility函数，没有mock计算结果，之后才达到上表业务断言。首次错误使用pnpm被项目packageManager拒绝，改用项目固定Yarn；该工具错误不算业务失败。

最终探针源码保存在本机/tmp/trd116-round2-probes/，日志/tmp/trd116-round2-final-probes.log；三份临时文件已从开发目录移除，源码tree未变、业务工作区clean。上述每项均保存了输入、独立预期、失败路径和mock边界，可据此重建，不依赖临时文件永久存在。本轮未新增永久业务测试、运行全量suite、重新build、签名/广播或部署；纯文档收尾仅检查本次链接与diff。

**收敛判断：** 当前已有能在真实消费者失败的反例，应先处理R001–R008再复审，不适合给APPROVE。最高优先顺序为支付余额新鲜度、资产身份完整性、协议/组合展示，再处理规范尾项及P3口径一致性。新一轮修复必须保留本轮未失败的LP floor、staking/wallet分离、会话/签名/恢复保护，按各条关闭证据核对组合。外部集成冲突、延期的多步恢复与本轮未执行的真实页面/钱包仍是独立边界；深度review不能承诺人工review零新增问题。
